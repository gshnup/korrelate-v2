# Korrelate 2.0 Release Preparation (`v1.0.0`)

**Product:** Korrelate 2.0 — *Incident Intelligence & Verified Remediation Platform*

**Tagline:** *From alert to verified recovery.*

**Public Repository:** `https://github.com/gshnup/korrelate-v2` *(renamed in-place from intermediate working repository `gshnup/opsweft`, repo ID `1491395164`)*

**Live Public Demo:** https://korrelate-v2.onrender.com ([`/console`](https://korrelate-v2.onrender.com/console))

**Release Tag:** [`v1.0.0`](https://github.com/gshnup/korrelate-v2/releases/tag/v1.0.0) *(annotated tag targeting `78d39e835136b0e0edc2bc87fe62ca653a7a936e`, published `2026-12-17`)*

*(Note: The earlier draft [RELEASE_v0.1.0.md](./RELEASE_v0.1.0.md) documents pre-rename working-title planning under `opsweft` and is retained for provenance.)*

---

## 1. Repository Metadata

- **Repository URL:** `https://github.com/gshnup/korrelate-v2`
- **Origin Attribution:** Unifies [`gshnup/korrelate`](https://github.com/gshnup/korrelate) and [`gshnup/autonomous-incident-remediation-loop`](https://github.com/gshnup/autonomous-incident-remediation-loop)
- **Description:** `Korrelate 2.0 — Incident Intelligence & Verified Remediation Platform`
- **License:** `MIT` ([LICENSE](../../LICENSE))
- **Topics:** `aiops`, `incident-response`, `remediation`, `kubernetes`, `prometheus`, `fastapi`, `ansible`, `pytorch`, `sre`, `devops`

---

## 2. Release Readiness Verification Checklist

- [x] Zero committed credentials (`.env`, `.secrets/`, kubeconfigs, SQLite DBs, `.terraform/`, `.vagrant/` excluded via `.gitignore`; secret scans clean)
- [x] Compromised legacy Slack webhook strictly excluded (`SLACK_ENABLED=false` default)
- [x] In-place GitHub repository rename (`gshnup/opsweft` -> `gshnup/korrelate-v2`, ID `1491395164`) preserving full history & both original repos untouched
- [x] Final hosted GitHub Actions CI ([ci.yml](../../.github/workflows/ci.yml)) passing across all 3 jobs on live deployment commit `3d26d4c53ad65df741abe4f94887c540655b1842` ([run `50087474755`](https://github.com/gshnup/korrelate-v2/actions/runs/50087474755)) and `77/77` local PostgreSQL 16-backed pytest suite (`88.06%` line coverage)
- [x] Public Render Docker Web Service deployed (`korrelate-v2`, `srv-dchsogs0916s73eed6cg`, Free tier, Singapore) at `https://korrelate-v2.onrender.com`
- [x] Neon PostgreSQL `16.16` Free (`korrelate-v2-portfolio`, `orange-snow-59330253`, `aws-ap-southeast-1`, database `korrelate`) provisioned with least-privilege runtime role `korrelate_runtime` (`NOSUPERUSER NOCREATEDB NOCREATEROLE`, zero schema `CREATE`), `001`/`002` migrations, and `sslmode=verify-full` + `channel_binding=require`
- [x] External HTTPS verification passed (`TLSv1.3`, `/healthz`, `/readyz`, `/console` memory-only auth with zero console errors, `viewer`/`operator`/`admin` RBAC boundaries, HSTS/CSP/`X-Frame-Options: DENY`, disabled `/api/v1/test/simulate` & arbitrary CORS)
- [x] Synthetic incident lifecycle & restart durability verified (`inc-9b18edd0cdf7` ingestion, duplicate alert deduplication `alert_events=2`, `DisabledInvestigator` `DISABLED` status, fail-closed `PolicyEngine` `ESCALATE_HUMAN`, hash-chained audit verification `audit_chain_valid: true`, preserved across controlled Render deploy/restart `dep-dchvvd59fdbs73e45um0`, `$0.00` monthly cost)
- [x] Final annotated tag `v1.0.0` push & GitHub Release publication via [release.yml](../../.github/workflows/release.yml) ([run `50092150550`](https://github.com/gshnup/korrelate-v2/actions/runs/50092150550), [Release `v1.0.0`](https://github.com/gshnup/korrelate-v2/releases/tag/v1.0.0) with `korrelate-v2-container-image.tar.gz`, `incident-platform-0.1.0.tgz`, `korrelate-v2-image-sbom.cdx.json`, `SHA256SUMS.txt`, and Sigstore build provenance)

### Remaining Intentional Portfolio Limitations

- Render Free sleeps after 15 minutes without inbound HTTP traffic (`~10–30s` cold start) and Neon Free scales to zero after 5 minutes idle (`~1–2s` DB wake).
- Hosted portfolio service enforces `DRY_RUN=true`, `AUTO_REMEDIATE=false`, `LLM_PROVIDER=disabled`, `DQN_MODE=disabled`, and `SLACK_ENABLED=false`; local Ollama/Mistral `7b`, PyTorch DQN, live Slack, real Ansible SSH targets, external Prometheus/Loki, and AWS EKS/RDS (`terraform apply` withheld) are not active in the public free-tier instance.

---

## 3. Release Execution Commands

```bash
git checkout main
git pull --ff-only origin main
git tag -a v1.0.0 -m "Korrelate 2.0 v1.0.0: Incident Intelligence & Verified Remediation Platform"
git push origin v1.0.0
```

Pushing `v*.*.*` triggers [`.github/workflows/release.yml`](../../.github/workflows/release.yml) to build `korrelate-v2:v1.0.0`, enforce Trivy `HIGH,CRITICAL` gates, emit CycloneDX SBOM & `SHA256SUMS.txt`, package the Helm chart, generate SLSA build provenance (`actions/attest-build-provenance`), and draft/publish the GitHub Release.
