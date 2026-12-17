# Korrelate 2.0 v1.0.0

**First stable release of the unified Incident Intelligence & Verified Remediation Platform.**

**Tagline:** *From alert to verified recovery.*

**Repository:** https://github.com/gshnup/korrelate-v2  
**Live Portfolio Demo:** https://korrelate-v2.onrender.com ([`/console`](https://korrelate-v2.onrender.com/console))  
**License:** [MIT](../../LICENSE)

---

## Summary of Capabilities

### A. Unified Architecture

- **Two-Project Unification:** Consolidates the [original Korrelate](https://github.com/gshnup/korrelate) FastAPI/Prometheus/Loki/Ollama/Slack observability stack with [Autonomous Incident Remediation Loop](https://github.com/gshnup/autonomous-incident-remediation-loop) PyTorch DQN state encoding, Ansible remediation playbooks, verification loop, and Vagrant lab into internal package `incident_platform`.
- **Modular FastAPI Control Plane:** Provides `/api/v1/alerts/webhook` Alertmanager v4 ingestion (`202 Accepted` async acknowledgement), RBAC-protected `/api/v1/*` operational routes, OpenAPI schema (`/docs`), Prometheus metrics (`/metrics`), health/readiness probes (`/healthz`, `/readyz`), and memory-only `/console` Operator UI.
- **Shared Incident Lifecycle:** Persists every alert through `OBSERVE → DETECT → CORRELATE → INVESTIGATE → DECIDE → APPROVE → REMEDIATE → VERIFY → AUDIT` inside atomic transactions.
- **Durable Asynchronous Queue:** Supports `SQLite WAL` (local development/Compose demo) and `PostgreSQL 16` (`FOR UPDATE SKIP LOCKED`, connection-pool liveness checks, worker lease heartbeats, graceful lease release on `SIGTERM`, and dead-letter recovery for unsafe partial mutations).

### B. Incident Intelligence

- **Configurable Telemetry Collection:** Uses `config/metric_profiles.yaml` to query Prometheus metrics (`PromQL`) and Loki logs (`LogQL`) across application and infrastructure targets.
- **Grounded AI Investigation:** Integrates local `Ollama` (`mistral:7b`) diagnosis alongside `MockInvestigator` and `DisabledInvestigator` (`LLM_PROVIDER=disabled`).
- **Telemetry-Availability & Prompt-Injection Safeguards:** Missing, empty, or unreachable telemetry retains `EMPTY`, `UNAVAILABLE`, or `NOT_CONFIGURED` status (`is_unknown=True`), forcing low confidence (`evidence_grounded=False`) instead of fabricating healthy signals; untrusted log snippets are sanitized (`sanitize_text`) and delimited inside `<telemetry_data>` tags.

### C. Decision and Remediation Integrity

- **Authoritative Deterministic Policy:** `PolicyEngine` enforces target mapping, cooldown windows, per-target retry budgets, unknown-telemetry blocks, and a persisted global circuit breaker independently of LLM output.
- **Shadow-Only PyTorch DQN:** Retains the 12-feature PyTorch DQN purely in `disabled` or non-controlling `shadow` scoring mode (`torch.load(..., weights_only=True)` + SHA-256 verification), reflecting evaluation benchmarks (`7849.45` DQN reward vs. `7862.95` deterministic baseline).
- **RBAC & Bound Approvals:** Enforces `viewer` / `operator` / `admin` bearer roles and binds human decisions (`POST /api/v1/approvals/{approval_id}/decision`) via single-use approval nonces and SHA-256 `context_hash` matching incident, decision, action, and target host.
- **Controlled Ansible Execution & Recovery Verification:** `AnsibleExecutor` executes allowlisted playbooks (`create_subprocess_exec`, `shell=False`, inventory allowlist, per-host lock) while defaulting to `DRY_RUN=true`. `HealthVerifier` requires consecutive live healthy probe passes before marking `RECOVERED`.
- **Tamper-Evident Audit Chain:** Records every state transition in SHA-256 hash-chained `audit_events`, verified inside `REPEATABLE READ READ ONLY` transactions (`/api/v1/system/audit-verify`).

### D. Infrastructure & Persistence

- **Docker Compose Lab (`infra/docker-compose.yml`):** Full 9-service stack (Prometheus, Blackbox Exporter, Alertmanager, Loki, Grafana Alloy `v1.5.1`, provisioned 6-panel Grafana dashboard, `paymentservice` fault workload, isolated SSH target container, and optional WSL2 Ollama relay).
- **Kubernetes & Helm (`infra/k8s/charts/incident-platform/`):** Hardened non-root containers (`UID 10001`), `restricted` Pod Security Standard compatibility, `NetworkPolicy`, `PodDisruptionBudget`, TLS `Ingress` profile (`values-prod.yaml`), and local `kind` profile (`values-kind.yaml`).
- **Terraform AWS Configuration (`infra/terraform/`):** KMS-encrypted EKS control plane/worker nodes and private-subnet Multi-AZ RDS PostgreSQL (`rds.tf`) with `terraform test` mock-provider validation (`terraform apply` intentionally not executed).
- **Dual Storage & Online Backup/Restore:** Versioned schema migrations (`001`–`002`) plus verified gzip + SHA-256 manifest + pre-truncate audit-chain backup and restore across SQLite and PostgreSQL.

### E. Security & Supply Chain

- **Least-Privilege Runtime Identity:** `korrelate_runtime` PostgreSQL role operates with `NOSUPERUSER NOCREATEDB NOCREATEROLE` and zero `CREATE` privilege on schema `public` (up-to-date startups verify `schema_migrations` read-only without runtime DDL).
- **Credential & Origin Protection:** Supports salted `pbkdf2_sha256$` and `sha256$` token hashes, server-side revocation (`revoked_tokens`), token expiry, rightmost-untrusted proxy resolution, HSTS, strict CSP, `X-Frame-Options: DENY`, and fail-closed `APP_ENV=production` startup guards.
- **Supply-Chain Verification:** SHA-pinned GitHub Actions (`ci.yml`, `release.yml`), `pip-audit` + normalized OSV lockfile checks, Trivy `HIGH,CRITICAL` image/IaC gates (`0` fixable HIGH/CRITICAL findings), CycloneDX SBOM generation, `SHA256SUMS.txt`, and GitHub Actions build provenance attestation (`actions/attest-build-provenance`).

### F. Verification and Portfolio Deployment

- **Automated Test Suite & CI:** Verified `77/77` automated tests passing (`88.06%` line coverage) against live PostgreSQL 16 (expanded from `74/74` / `87.78%` at the production-readiness freeze and `75/75` at the Stage 2 Render Blueprint checkpoint), plus hosted GitHub Actions CI green on deployment commit `3d26d4c` ([run `50087474755`](https://github.com/gshnup/korrelate-v2/actions/runs/50087474755)).
- **Public Portfolio Deployment (`$0/month`):** Live on **Render Free** (Docker, Singapore) backed by **Neon PostgreSQL 16.16 Free** (`korrelate-v2-portfolio`, `aws-ap-southeast-1`) with verified external HTTPS lifecycle (`inc-9b18edd0cdf7` webhook acceptance, duplicate suppression, fail-closed escalation, audit-chain verification, and survival across controlled container restart `dep-dchvvd59fdbs73e45um0`).

---

## Important Portfolio Deployment Scope & Limitations

The publicly hosted instance (`https://korrelate-v2.onrender.com`) runs under a restricted, zero-cost safe configuration:

- **Active Safeguards:** `DRY_RUN=true`, `AUTO_REMEDIATE=false`, `LLM_PROVIDER=disabled`, `DQN_MODE=disabled`, `SLACK_ENABLED=false`, and `ENABLE_TEST_ENDPOINT=false`.
- **Inactive Components in Hosted Demo:** Local **Ollama/Mistral 7B** inference, **PyTorch DQN** weights, **live Slack webhook delivery**, **real Ansible SSH remediation**, and **AWS EKS/RDS** infrastructure are **not active** in the public free-tier instance.
- **Idle Sleep Behavior:** Render Free sleeps after 15 minutes without inbound HTTP requests (`~10–30s` cold wake), paired with Neon Free 5-minute compute scale-to-zero (`~1–2s` DB wake).
- **Non-SLA Boundary:** AWS infrastructure (`infra/terraform/`) has not been provisioned, and this public deployment is a portfolio demonstration rather than a production SLA service.
