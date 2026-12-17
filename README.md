<p align="left">
  <img src="docs/brand/logo.svg" alt="Korrelate 2.0 — From alert to verified recovery." width="420">
</p>

# Korrelate 2.0 — Incident Intelligence & Verified Remediation Platform

**From alert to verified recovery.**

[![CI Verification](https://github.com/gshnup/korrelate-v2/actions/workflows/ci.yml/badge.svg)](https://github.com/gshnup/korrelate-v2/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-0EA5E9.svg)](LICENSE)

Korrelate 2.0 is a modular incident intelligence and verified remediation platform that connects infrastructure observability, evidence-grounded AI diagnosis, deterministic fail-closed safety policies, RBAC-scoped human approval, least-privilege Ansible automation, and consecutive-poll recovery verification inside one hash-chained audit lifecycle.

```mermaid
flowchart LR
    OBS["OBSERVE - Prometheus, Blackbox, Alloy to Loki"] --> DET["DETECT - Alertmanager Webhook"]
    DET --> COR["CORRELATE - FastAPI 202 + Durable Queue"]
    COR --> INV["INVESTIGATE - Profiles + Delimited LLM"]
    INV --> DEC["DECIDE - Fail-Closed Policy + Shadow DQN"]
    DEC --> APP["APPROVE - Bound Single-Use Decision"]
    APP --> REM["REMEDIATE - DryRun or Allowlisted Ansible"]
    REM --> VER["VERIFY - Consecutive Health Polls"]
    VER --> AUD["AUDIT - Slack Fallback + Hash-Chained Log"]
```

**Core Lifecycle:** `OBSERVE → DETECT → CORRELATE → INVESTIGATE → DECIDE → APPROVE → REMEDIATE → VERIFY → AUDIT`

---

## Live Public Portfolio Demo (Free $0/month Restricted Deployment)

| Endpoint | URL |
|---|---|
| **Live Application & Readiness** | https://korrelate-v2.onrender.com · [`/healthz`](https://korrelate-v2.onrender.com/healthz) · [`/readyz`](https://korrelate-v2.onrender.com/readyz) |
| **Operator Console** | https://korrelate-v2.onrender.com/console *(read-only/operator memory-only bearer auth)* |

- **Verified Hosting & Persistence:** Deployed via [`render.yaml`](render.yaml) on **Render Free** (Docker, Singapore) backed by **Neon PostgreSQL 16.16 Free** (`aws-ap-southeast-1`, least-privilege `korrelate_runtime` runtime role, TLS `verify-full` + `channel_binding=require`) with passing hosted CI ([`ci.yml` run `50087474755`](https://github.com/gshnup/korrelate-v2/actions/runs/50087474755) on `3d26d4c`).
- **Synthetic Lifecycle & Restart Durability:** Verified end-to-end over HTTPS (TLSv1.3, HSTS/CSP, `viewer`/`operator`/`admin` RBAC): Alertmanager webhook ingestion -> deduplication (`inc-9b18edd0cdf7`) -> durable queue worker -> fail-closed `DisabledInvestigator` & `PolicyEngine` (`BLOCK_UNKNOWN_TELEMETRY_TARGET_UP` -> `ESCALATED`) -> SHA-256 hash-chained audit verification (`audit_chain_valid: true`) preserved across controlled Render container restart (`dep-dchvvd59fdbs73e45um0`).
- **Cold-Start Behaviour:** Render Free sleeps after **15 minutes** without HTTP traffic (`~10–30s` wake), and Neon Free scales to zero after **5 minutes** idle (`~1–2s` DB wake). Allow `~30s` on the first request after inactivity.
- **Hosted Scope vs. Full Local Environment:** The public demo enforces `DRY_RUN=true`, `AUTO_REMEDIATE=false`, `LLM_PROVIDER=disabled`, `DQN_MODE=disabled`, `SLACK_ENABLED=false`, and `ENABLE_TEST_ENDPOINT=false`. **Ollama/Mistral 7B**, **PyTorch DQN**, **live Slack delivery**, **real Ansible SSH remediation**, **Prometheus/Loki/Grafana**, and **AWS EKS/RDS** are **not active** in the Render deployment and remain part of the local Docker Compose, Kubernetes (`kind`), and validated Terraform workflows below.

---

## Unification of Two Independent Engineering Projects

Korrelate 2.0 (`github.com/gshnup/korrelate-v2`, internal Python package `incident_platform`) was engineered by unifying and hardening two standalone upstream repositories into a single coherent platform:

| Source Project | Original Contributions Carried Forward |
|---|---|
| **[Original Korrelate](https://github.com/gshnup/korrelate)** | FastAPI application foundation; Prometheus and Loki telemetry collection; incident ingestion and correlation; Ollama/Mistral investigation; Slack incident reporting; observability and infrastructure configuration |
| **[Autonomous Incident Remediation Loop](https://github.com/gshnup/autonomous-incident-remediation-loop)** | PyTorch DQN and 12-feature incident representation; training and evaluation environment (`ml/`); Ansible remediation playbooks; controlled execution and verification; Vagrant lab and infrastructure automation |

### What Changed in the Unified System

- **Shared Incident Lifecycle:** Replaced isolated alert scripts and RL experiments with one persistent state machine spanning `OBSERVE` through `VERIFY` and `AUDIT`.
- **Durable Asynchronous Processing:** Alertmanager webhooks commit inside atomic `SQLite WAL` (local demo) or `PostgreSQL` (`FOR UPDATE SKIP LOCKED`, production) transactions before returning `202 Accepted` (`< 5 ms` ACK) and dispatching lease-renewed worker jobs.
- **Unified Deterministic Decision Policies:** `PolicyEngine` arbitrates cooldowns, windowed retry budgets, unknown-telemetry fail-closed blocks, and a persisted global circuit breaker over every remediation candidate.
- **Authenticated Human Approval:** `OPERATOR_TOKENS_JSON` enforces `viewer` / `operator` / `admin` RBAC, token hashes (`sha256$` / `pbkdf2_sha256$`), server-side expiry/revocation, and SHA-256 context-bound single-use decisions (`POST /api/v1/approvals/{approval_id}/decision`).
- **Scoped Ansible Remediation:** `AnsibleExecutor` runs immutable packaged playbooks via `create_subprocess_exec` (`shell=False`, per-host lock, inventory allowlist) while defaulting safely to `DRY_RUN=true`.
- **Independent Recovery Verification:** `HealthVerifier` requires consecutive live Prometheus/Blackbox healthy probe passes before marking `RECOVERED`; `rc == 0` alone never counts as recovery.
- **Centralized Audit History & Observability:** Every transition writes to a SHA-256 hash-chained `audit_events` log alongside structured secret-redacted JSON logs, Grafana Alloy `v1.5.1` telemetry, and 6-panel Prometheus/Grafana dashboards.

### Why Experimental DQN Remains Shadow-Only

Experimental machine learning never controls production remediation in Korrelate 2.0:
- In seeded non-leaky evaluations ([`ml/eval_report.json`](ml/eval_report.json), `100` evaluation episodes), greedy PyTorch DQN scored `7849.45` mean reward (`99.78%` appropriate action rate, `0.03%` false restarts), scoring **below** the deterministic policy baseline (`7862.95` mean reward, `100.0%` appropriate action rate, `0.0%` false restarts).
- `DQN_MODE` therefore defaults to `disabled`, records strictly advisory predictions in `shadow` mode, validates external `AIOPS_TRUSTED_MODEL_SHA256`, and loads weights exclusively via `torch.load(..., weights_only=True)`.

---

## Key Engineering Guarantees

- **No Unfounded Zeroes or Inflated AI Confidence:** Unreachable or empty Prometheus/Loki series retain `EMPTY`, `UNAVAILABLE`, or `NOT_CONFIGURED` status (`is_unknown=True`), cap LLM confidence to `low` (`evidence_grounded=False`), and block restarts fail-closed.
- **Alert Severity != AI Confidence:** `/console`, `/api/v1/incidents`, Grafana panels, and Slack payloads keep alert `severity` (`critical`/`warning`/`info`) strictly distinct from LLM diagnosis `confidence`.
- **Prompt-Injection Defense:** Untrusted log lines strip ANSI/control bytes (`sanitize_text`) and wrap inside `<telemetry_data>` delimiters with untrusted-data instructions.
- **Bound Single-Use Execution:** `EXECUTE` queue items enforce `max_attempts=1` and check the global circuit breaker again right before execution so stale approvals cannot bypass an open breaker.

<p align="left">
  <img src="docs/assets/grafana-operations-recovery.png" alt="Korrelate 2.0 Six-Panel Grafana Dashboard" width="760">
</p>

See [docs/assets/README.md](docs/assets/README.md) for the live runtime screenshots and demo capture index.

---

## Quickstart (Fresh Clone — Local Docker Compose, Zero Cloud Cost)

### Windows 11 PowerShell

```powershell
git clone https://github.com/gshnup/korrelate-v2.git
cd korrelate-v2

# 1. Check Docker & tooling, create .env and .secrets/ safely (never prints secrets)
.\scripts\setup.ps1

# 2. Launch Compose stack in safe DRY_RUN=true mode + run synthetic outage demo
.\scripts\demo.ps1

# 3. Stop containers gracefully while preserving persistent volumes
.\scripts\stop.ps1
```

### Linux / WSL2 Bash

```bash
git clone https://github.com/gshnup/korrelate-v2.git
cd korrelate-v2

./scripts/setup.sh
./scripts/demo.sh
./scripts/stop.sh
```

Once running:
- **Korrelate 2.0 Operator Console:** `http://localhost:8000/console` *(enter token from `.secrets/operator_tokens.json` in memory)*
- **OpenAPI / Swagger UI:** `http://localhost:8000/docs`
- **Grafana Six-Panel Dashboard (`Korrelate 2.0 — Incident Intelligence & Verification Overview`):** `http://localhost:3000/d/incident-platform-ops`
- **Prometheus & Alertmanager:** `http://localhost:9090` · `http://localhost:9093`

### Local Python Development & Test Suite

```bash
python -m venv .venv
# Windows: .\.venv\Scripts\Activate.ps1
# Linux/macOS: source .venv/bin/activate
pip install -e ".[dev]"
pip install --extra-index-url https://download.pytorch.org/whl/cpu ".[ml]"
pytest --cov=incident_platform --cov-report=term-missing --cov-fail-under=80
```

### Local Kubernetes (`kind`) + Helm Profile

See [docs/guides/optional-k8s-vagrant-aws.md](docs/guides/optional-k8s-vagrant-aws.md) for deploying `infra/k8s/charts/incident-platform/` locally on `kind`, and [docs/guides/PRODUCTION_DEPLOYMENT.md](docs/guides/PRODUCTION_DEPLOYMENT.md) for the production PostgreSQL + `values-prod.yaml` profile.

---

## Feature & Validation Posture

Korrelate 2.0 separates **locally / CI-verified capabilities** from **not-yet-deployed cloud infrastructure**:

| Area | Honest Status | Verification Summary |
|---|---|---|
| **Public HTTPS Portfolio Deployment (Render Free + Neon Free)** | **VERIFIED LIVE** *(Singapore, \$0/mo)* | [`https://korrelate-v2.onrender.com`](https://korrelate-v2.onrender.com) ([`/console`](https://korrelate-v2.onrender.com/console), [`/readyz`](https://korrelate-v2.onrender.com/readyz)): TLS 1.3, RBAC (`viewer`/`operator`/`admin`), `korrelate_runtime` least-privilege Neon PostgreSQL `16.16`, Alertmanager dedup (`inc-9b18edd0cdf7`), `DRY_RUN=true`, `LLM_PROVIDER=disabled`, SHA-256 audit chain verified across controlled restart (`dep-dchvvd59fdbs73e45um0`) |
| **Control Plane, SQLite WAL & PostgreSQL `SKIP LOCKED`, Policy & Verifier** | **VERIFIED LIVE / CI** | Multi-service Compose stack, PostgreSQL 16 integration + migration + backup/restore drills verified in pytest and hosted GitHub Actions CI |
| **Hosted GitHub Actions CI & Release Packaging (`.github/workflows/ci.yml`, `release.yml`)** | **VERIFIED ON GITHUB** | Public repo `gshnup/korrelate-v2`; hosted `ruff`, `mypy`, `pytest` + Postgres + coverage, `pip-audit`/OSV, Helm/Compose/Terraform/Trivy IaC & image scans, and SBOM/provenance bundling passed |
| **Local Compose + WSL2 Ollama (`mistral:7b`) & Grafana Alloy Stack** | **VERIFIED LIVE** *(Local)* | Non-blocking webhooks, CPU `mistral:7b` investigations (`~152–244s`), mid-flight restart lease recovery, isolated SSH Ansible container restart, live UI captures |
| **Kubernetes (`kind` `v1.31.2`) + Helm Chart (`values-kind.yaml` / `values-prod.yaml`)** | **VERIFIED LIVE** *(Local `kind`)* | Deployed alongside `kube-prometheus-stack`, `loki`, and `alloy` under `restricted` PSS, PVC durability & PostgreSQL pool recovery across pod restarts |
| **Cloud AWS EKS + Multi-AZ RDS (`infra/terraform/`)** | **VALIDATED LOCALLY / CI — NOT DEPLOYED** | `terraform fmt -check`, `validate`, `terraform test` (`3/3` `mock_provider "aws"`), and `trivy config` (`0` HIGH/CRITICAL) pass; zero `terraform apply` or cloud deployment performed yet |
| **Slack Lifecycle Notifications (`SLACK_ENABLED=false`)** | **CREDENTIAL GATED / VERIFIED WITH MOCKS** | All 7 Block Kit lifecycle events, `429 Retry-After` retries, `404` fail-fast, and URL scrubbing tested via mocks/loopback; live Slack remains disabled until a new webhook is configured |
| **Vagrant 3-Node Topology (`infra/vagrant/`)** | **BLOCKED** *(Live VM Boot)* / **VALIDATED** *(Configs)* | `ruby -c`, `ansible-playbook --syntax-check`, `promtool`, `amtool`, and `yamllint` pass; live `vagrant up` blocked on host lacking Windows `vagrant.exe` & working `WSLInterop` |

### Public Portfolio Deployment Behaviour & Limitations (`$0/month`)

- **Cold-Start Behaviour (Render Free + Neon Free):** The Render Free Web Service sleeps automatically after **15 minutes without inbound HTTP traffic**; the first request after idle takes roughly **10–30 seconds** while the container starts, paired with up to **~1–2 seconds** if the Neon Free compute (`scale-to-zero` after 5 minutes idle) also wakes (`POSTGRES_CONNECT_TIMEOUT_SECONDS=15`).
- **Scope Exclusions on Free Tier:** To operate safely within `$0/month` (`512 MB` RAM / `150m` CPU) with zero external infrastructure mutation, the public Render deployment runs with `LLM_PROVIDER=disabled`, `DQN_MODE=disabled`, `DRY_RUN=true`, `AUTO_REMEDIATE=false`, `SLACK_ENABLED=false`, and `ENABLE_TEST_ENDPOINT=false`, omitting local Ollama `mistral:7b`, PyTorch DQN weights, live Ansible SSH targets, and AWS EKS/RDS provisioning. Telemetry is unreachable from the isolated Render container so `PolicyEngine` fails closed (`ESCALATE_HUMAN`), while the full stack runs locally via Docker Compose or `kind`.

See [docs/architecture/feature-status-matrix.md](docs/architecture/feature-status-matrix.md) and [docs/guides/portfolio-deployment.md](docs/guides/portfolio-deployment.md) for the complete breakdown.

---

## Documentation Map

- [ARCHITECTURE.md](ARCHITECTURE.md) — System architecture, lifecycle state machine & module map
- [docs/brand/identity.md](docs/brand/identity.md) — Korrelate 2.0 product identity, attribution & visual guidelines
- [docs/architecture/PRODUCTION_READINESS_GAP_ASSESSMENT.md](docs/architecture/PRODUCTION_READINESS_GAP_ASSESSMENT.md) — Production capability matrix & ADRs ([ADR-010..013](docs/architecture/adr/))
- [docs/architecture/THREAT_MODEL.md](docs/architecture/THREAT_MODEL.md) · [SECURITY.md](SECURITY.md) · [docs/architecture/security-and-safety.md](docs/architecture/security-and-safety.md) — RBAC, hashed tokens, proxy/TLS controls & safety policy
- [docs/guides/PRODUCTION_DEPLOYMENT.md](docs/guides/PRODUCTION_DEPLOYMENT.md) · [docs/guides/portfolio-deployment.md](docs/guides/portfolio-deployment.md) — Multi-AZ PostgreSQL Kubernetes profile & \$0 Render + Neon portfolio deployment guide
- [docs/operations/OPERATIONS_RUNBOOK.md](docs/operations/OPERATIONS_RUNBOOK.md) · [docs/operations/runbook.md](docs/operations/runbook.md) — SLOs, alert playbooks, token revocation & Day-2 operational commands
- [docs/operations/BACKUP_RESTORE.md](docs/operations/BACKUP_RESTORE.md) · [docs/guides/backup-and-recovery.md](docs/guides/backup-and-recovery.md) — Verified PostgreSQL & SQLite online backup/restore procedures
- [docs/development/developer-guide.md](docs/development/developer-guide.md) — Contributor onboarding, profile additions & CI gates
- [docs/learning/LEARNING_PATH.md](docs/learning/LEARNING_PATH.md) — CS-to-DevOps study guide & SRE architectural concepts
- [docs/guides/quickstart-compose.md](docs/guides/quickstart-compose.md) & [docs/guides/optional-k8s-vagrant-aws.md](docs/guides/optional-k8s-vagrant-aws.md)
- [docs/api/openapi-reference.md](docs/api/openapi-reference.md) — REST endpoints & payload contracts
- [docs/release/RELEASE_v1.0.0.md](docs/release/RELEASE_v1.0.0.md) & [docs/release/RELEASE_NOTES_v1.0.0.md](docs/release/RELEASE_NOTES_v1.0.0.md) — `v1.0.0` release verification checklist & release notes
- [DECISIONS.md](DECISIONS.md) · [MILESTONES.md](MILESTONES.md) · [BUILD_PROGRESS.md](BUILD_PROGRESS.md)

---

## Source Attribution, History & Security Disclosure

- **Upstream Provenance:** Unified from [`gshnup/korrelate`](https://github.com/gshnup/korrelate) and [`gshnup/autonomous-incident-remediation-loop`](https://github.com/gshnup/autonomous-incident-remediation-loop). Historical reports in [`docs/audit/`](docs/audit/) retain the intermediate development working name **OpsWeft** used prior to finalizing **Korrelate 2.0**.
- **Compatibility:** Internal Python distribution/package identifiers (`incident-platform` / `incident_platform`), database tables, API routes (`/api/v1/*`), and Prometheus metric names (`incident_*`) remain unchanged.
- **Security:** Never commit `.env`, `.secrets/`, SQLite databases, or SSH keys. Paid cloud infrastructure (`terraform apply`) is never required for local verification.

Released under the [MIT License](LICENSE).
