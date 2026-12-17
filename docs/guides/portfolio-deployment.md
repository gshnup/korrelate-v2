# Korrelate 2.0 Zero-Cost Portfolio Deployment Guide (Render + Neon)

This guide covers deploying **Korrelate 2.0** (`incident_platform`) publicly at **$0/month** using a single **Render Free Docker Web Service** (`singapore`) paired with an external **Neon PostgreSQL Free** database (`ap-southeast-1`, Singapore).

> **Scope Distinction:** This configuration is for the **$0/month public portfolio demonstration** (`DRY_RUN=true`, `LLM_PROVIDER=disabled`, `SLACK_ENABLED=false`, verified live at [`https://korrelate-v2.onrender.com`](https://korrelate-v2.onrender.com)), **not** a production high-availability cluster. The full local observability lab (Prometheus, Alertmanager, Grafana Alloy, Loki, Grafana, WSL2 Ollama `mistral:7b`) remains available via `infra/docker-compose.yml` and local `kind`/Helm (`infra/k8s/`).

---

## 1. Platform Topology & Compatibility Summary

| Component | Target Host & Tier | Limits / Key Behavior |
|---|---|---|
| **Control Plane & Worker** | Render Web Service (`runtime: docker`, `plan: free`, `region: singapore`) | `512 MB` RAM, `0.1` CPU, binds `0.0.0.0:$PORT` (`10000`), sleeps after 15 minutes of inactivity |
| **Persistence & Job Queue** | Neon PostgreSQL Free (`ap-southeast-1`, Singapore) | `1 GB` project storage, `0.25 CU` (up to `2 CU` autoscale), `100 CU-hours/month`, scales to zero after 5 minutes idle |
| **Migrations** | `incident_platform.storage.migrations` | Run initially via **direct** Neon URL, or idempotently inside `PostgresStore.initialize()` at container boot |
| **AI Investigation** | `LLM_PROVIDER=disabled` (`DisabledInvestigator`) | Mistral 7B (`~4–5 GB`) cannot fit inside `512 MB`; `DQN_MODE=disabled` omits PyTorch (`0 MB` ML overhead) |
| **Safety & Remediation** | `DRY_RUN=true`, `AUTO_REMEDIATE=false`, `SLACK_ENABLED=false` | Zero external SSH/Ansible mutation and zero live Slack webhook delivery |

---

## 2. Create Neon PostgreSQL Free Project (`ap-southeast-1`)

1. Sign in to Neon and create a new **Free Tier** project:
   - **Region:** `Asia Pacific (Singapore) — aws-ap-southeast-1`
   - **PostgreSQL Version:** `16`
   - **Database Name:** e.g., `korrelate` (or Neon default `neondb`)
   - **Role:** dedicate a least-privilege application owner role for that database.
2. Collect both SSL-required connection strings from Neon (**never commit these to Git**):
   - **Direct Connection URL** (`DIRECT_DATABASE_URL`, hostname without `-pooler`, with `?sslmode=verify-full` or `?sslmode=require`)
   - **Pooled Connection URL** (hostname containing `-pooler.ap-southeast-1.aws.neon.tech`, with `?sslmode=verify-full` or `?sslmode=require`)
3. Apply initial schema migrations directly from your workstation before starting the web service:
   ```bash
   python -m incident_platform.storage.migrations status --backend postgres --database-url "$DIRECT_DATABASE_URL"
   python -m incident_platform.storage.migrations migrate --backend postgres --database-url "$DIRECT_DATABASE_URL"
   ```
   *(Direct connection avoids running first-time DDL through PgBouncer. On subsequent web startups, `PostgresStore.initialize()` sees versions `001` and `002` already applied and performs read-only version checks.)*

---

## 3. Generate Production Tokens Safely (Local Machine Only)

Never commit raw tokens or placeholder strings (`APP_ENV=production` fails closed on placeholders). Generate cryptographic secrets locally and store hashed digests in Render:

```bash
python -c "import secrets; print('RAW_WEBHOOK=', secrets.token_urlsafe(32))"
python -c "import secrets; print('RAW_ADMIN=', secrets.token_urlsafe(32))"
python -c "import secrets; print('RAW_VIEWER=', secrets.token_urlsafe(32))"
```

Hash them using the built-in helper before entering them into Render:

```bash
python -c "from incident_platform.security import hash_token_sha256, hash_token_pbkdf2; \
  print('WEBHOOK_AUTH_TOKEN=', hash_token_sha256('<RAW_WEBHOOK>')); \
  print('OPERATOR_TOKENS_JSON=', __import__('json').dumps({ \
    hash_token_pbkdf2('<RAW_ADMIN>'): {'principal': 'portfolio-admin', 'role': 'admin'}, \
    hash_token_sha256('<RAW_VIEWER>'): {'principal': 'portfolio-viewer', 'role': 'viewer'} \
  }))"
```

---

## 4. Deploy via Render Blueprint (`render.yaml`)

[`render.yaml`](../../render.yaml) configures:
- **Repository / Branch:** `https://github.com/gshnup/korrelate-v2` (`main`)
- **Runtime:** Docker (`./Dockerfile`, context `.`)
- **Plan / Region:** `free` / `singapore` (`$0/month`)
- **Health Check Path:** `/healthz`
- **Safe Production Defaults:** `APP_ENV=production`, `STORAGE_BACKEND=postgres`, `POSTGRES_POOL_MIN=1`, `POSTGRES_POOL_MAX=3`, `POSTGRES_CONNECT_TIMEOUT_SECONDS=15`, `INVESTIGATION_CONCURRENCY=1`, `ANSIBLE_INVENTORY_PATH=/app/config/compose_inventory.ini`, `LLM_PROVIDER=disabled`, `DRY_RUN=true`, `AUTO_REMEDIATE=false`, `SLACK_ENABLED=false`, `DQN_MODE=disabled`.

### Deployment Steps
1. In the Render Dashboard, choose **New -> Blueprint** and select `gshnup/korrelate-v2` (`main`), or create a **Docker Web Service** matching `render.yaml`.
2. When prompted for `sync: false` secrets in the Render Dashboard, set **only** these environment variables securely:
   - `DATABASE_URL` — Neon **Pooled** PostgreSQL connection URI using the restricted `korrelate_runtime` role (`NOSUPERUSER NOCREATEDB NOCREATEROLE`, without `CREATE` on `public`), ending with `?sslmode=verify-full&sslrootcert=/etc/ssl/certs/ca-certificates.crt&channel_binding=require` inside Linux containers
   - `WEBHOOK_AUTH_TOKEN` — hashed `sha256$...` digest generated in Section 3
   - `OPERATOR_TOKENS_JSON` — JSON map of hashed `pbkdf2_sha256$` / `sha256$` tokens and RBAC roles (`viewer`/`operator`/`admin`)
   - `SLACK_WEBHOOK_URL` — leave blank unless supplying a newly rotated Slack webhook with `SLACK_ENABLED=true`
3. Trigger deploy (first build installs `requirements-runtime.lock` inside `python:3.12-slim` and starts `uvicorn` bound to `0.0.0.0:$PORT`).

> **Note:** Render Free does **not** support `preDeployCommand`, persistent disks, or interactive SSH shell access, so `render.yaml` omits `preDeployCommand` and stores durable state exclusively in Neon PostgreSQL.

---

## 5. Health & Smoke Verification

Once Render shows the service live at `https://<your-service>.onrender.com`:

```bash
export APP_URL="https://<your-service>.onrender.com"

# 1. Public liveness & PostgreSQL readiness checks
curl -fsS "$APP_URL/healthz"
curl -fsS "$APP_URL/readyz"
# Confirm JSON shows: "product": "Korrelate 2.0", "storage_backend": "postgres", "db_ok": true, "dry_run": true

# 2. Verify Operator Console loads without leaked credentials
curl -fsSI "$APP_URL/console"

# 3. Verify fail-closed authentication
curl -i -sS "$APP_URL/api/v1/incidents"   # Expect HTTP 401
```

In a browser, open `https://<your-service>.onrender.com/console` and enter your raw `viewer` or `admin` token in memory to inspect incidents, worker queue depth, circuit breaker status, and SHA-256 audit-chain verification.

---

## 6. Free-Tier Behavior, Persistence & Troubleshooting

- **Idle Sleep & Cold Starts:** Render Free sleeps after 15 minutes of inactivity (~10–30s cold wake), and Neon Free scales to zero after 5 minutes of inactivity (~0.5–2s database cold wake). `POSTGRES_CONNECT_TIMEOUT_SECONDS=15` prevents false startup timeouts during simultaneous wake-ups.
- **Persistence Across Restarts:** Container restarts wipe `/tmp/backups` and `/data` (ephemeral filesystem), while all incidents, telemetry snapshots, decisions, approvals, worker jobs (`job_queue`), revoked tokens, and `audit_events` remain durable in Neon PostgreSQL.
- **Interrupted Workers:** On Render `SIGTERM` shutdown, `DurableWorkerPool.stop()` releases active `INVESTIGATE`/`VERIFY` leases back to `PENDING` cleanly; interrupted `EXECUTE` jobs (`max_attempts=1`) escalate rather than retrying blind mutations.
- **Missing External Prometheus/Loki/Ollama (`DRY_RUN`):** Without external Prometheus/Loki URLs unreachable inside the public web container, telemetry resolves cleanly (`UNAVAILABLE`), AI records `DISABLED` (`confidence="low"`), and `PolicyEngine` fails closed (`ESCALATE_HUMAN`) instead of guessing health from absent metrics.
- **If `/readyz` returns HTTP `503`:** Check `DATABASE_URL` SSL mode (`?sslmode=verify-full` / `require`), ensure Neon compute is not quota-exhausted (`100 CU-hours/mo`), and confirm Render logs do not show startup settings validation errors (placeholders or missing `OPERATOR_TOKENS_JSON`).

---

## 7. Teardown / Removal

To take down the zero-cost demonstration cleanly with zero residual charges:
1. **Render:** Service Settings -> **Suspend Web Service** (keeps config paused at \$0) or **Delete Web Service**.
2. **Neon:** Project Settings -> **Delete Project** (removes database and compute quota cleanly).
