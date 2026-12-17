# Korrelate 2.0 Release Preparation (`v1.0.0`)

**Product:** Korrelate 2.0 — *Incident Intelligence & Verified Remediation Platform*

**Tagline:** *From alert to verified recovery.*

**Public Repository:** `https://github.com/gshnup/korrelate-v2` *(renamed in-place from intermediate working repository `gshnup/opsweft`, repo ID `1491395164`)*

**Target Release Tag:** `v1.0.0` *(pending public cloud deployment & external live smoke verification before tagging)*

*(Note: The earlier draft [RELEASE_v0.1.0.md](./RELEASE_v0.1.0.md) documents pre-rename working-title planning under `opsweft` and is retained for provenance.)*

---

## 1. Repository Metadata

- **Repository URL:** `https://github.com/gshnup/korrelate-v2`
- **Origin Attribution:** Unifies [`gshnup/korrelate`](https://github.com/gshnup/korrelate) and [`gshnup/autonomous-incident-remediation-loop`](https://github.com/gshnup/autonomous-incident-remediation-loop)
- **Description:** `Korrelate 2.0 — Incident Intelligence & Verified Remediation Platform`
- **License:** `MIT` ([LICENSE](../../LICENSE))
- **Topics:** `aiops`, `incident-response`, `remediation`, `kubernetes`, `prometheus`, `fastapi`, `ansible`, `pytorch`, `sre`, `devops`

---

## 2. Pre-Release Readiness Checklist

- [x] Zero committed credentials (`.env`, `.secrets/`, kubeconfigs, SQLite DBs, `.terraform/`, `.vagrant/` excluded via `.gitignore`)
- [x] Compromised legacy Slack webhook strictly excluded (`SLACK_ENABLED=false` default)
- [x] Public GitHub repository live at `https://github.com/gshnup/korrelate-v2` with full Git history preserved
- [x] Hosted GitHub Actions CI ([ci.yml](../../.github/workflows/ci.yml)) & release artifact attestation ([release.yml](../../.github/workflows/release.yml)) verified
- [x] Fresh-clone quickstart (`git clone https://github.com/gshnup/korrelate-v2.git`), RBAC/PostgreSQL persistence, and security baseline intact
- [ ] Live cloud HTTPS deployment & external synthetic incident lifecycle smoke verification *(Stage 2 — next stage)*
- [ ] Final tag `v1.0.0` push & GitHub Release publication via `release.yml` *(only after Stage 2 verification passes)*

---

## 3. Release Execution Steps (After Stage 2 Deployment Verification)

```bash
git checkout main
git pull --ff-only origin main
git tag -a v1.0.0 -m "Korrelate 2.0 v1.0.0: Incident Intelligence & Verified Remediation Platform"
git push origin v1.0.0
```

Pushing `v*.*.*` triggers [`.github/workflows/release.yml`](../../.github/workflows/release.yml) to build `korrelate-v2:v1.0.0`, enforce Trivy `HIGH,CRITICAL` gates, emit CycloneDX SBOM & `SHA256SUMS.txt`, package the Helm chart, generate SLSA build provenance (`actions/attest-build-provenance`), and draft/publish the GitHub Release.
