# Korrelate 2.0 Brand Identity & Usage Standard

## 1. Product Identity

- **Official Product Name:** `Korrelate 2.0`
- **Descriptor:** Incident Intelligence & Verified Remediation Platform
- **Tagline:** From alert to verified recovery.
- **Core Operational Lifecycle:**
  `OBSERVE -> DETECT -> CORRELATE -> INVESTIGATE -> DECIDE -> APPROVE -> REMEDIATE -> VERIFY -> AUDIT`
- **Public GitHub Repository:** `https://github.com/gshnup/korrelate-v2` *(renamed in-place from former intermediate working repository `gshnup/opsweft`)*
- **Origin Repositories:** [`gshnup/korrelate`](https://github.com/gshnup/korrelate) and [`gshnup/autonomous-incident-remediation-loop`](https://github.com/gshnup/autonomous-incident-remediation-loop)
- **Internal Package Compatibility:** The Python distribution package (`incident-platform`), import path (`incident_platform`), database schemas, API routes (`/api/v1/*`), environment variable names, and Prometheus metric identifiers (`incident_*`) remain unchanged to preserve compatibility and audit continuity.

> **Historical Working Name Note:** During Stage 0–9 development and pre-release audits (`docs/audit/*`, `OPSWEFT_FINALIZATION_REPORT.md`, `FINAL_BUILD_REPORT.md`), the intermediate working identity **OpsWeft** was used before adopting **Korrelate 2.0** (`v1.0.0` release identity). Historical audit records retain the working name verbatim for provenance integrity.

---

## 2. Positioning & Engineering Voice

Korrelate 2.0 connects infrastructure observability, evidence-grounded AI synthesis, deterministic safety gates, RBAC-scoped bound operator approvals, allowlisted Ansible automation, and consecutive-poll recovery verification inside one auditable operational lifecycle.

### Copywriting Rules
- Emphasize reliability, deterministic authority, observability provenance, operator control, and verified recovery.
- Make the dual upstream heritage clear while highlighting that experimental DQN stays shadow-only (`disabled` by default).
- Avoid generic AI-startup hype, unverified cloud-production claims, or unsupported ML superiority claims.
- Keep **Alert Severity** (`critical`, `warning`, `info`) strictly distinct from **AI Investigation Confidence** (`high`, `medium`, `low`).

---

## 3. Visual Identity & Color System

Minimalist dark-neutral visual language designed for clarity in SRE tools, markdown documentation, and single-page console views.

| Token | Hex | Usage |
|---|---|---|
| Primary Surface | `#0F172A` | Primary card, SVG tile background, console canvas |
| Secondary Surface | `#1E293B` | Elevated panels, borders, container frames |
| Primary Text | `#F8FAFC` | Headings, wordmark, crisp metric readouts |
| Muted Text | `#94A3B8` | Structural dividers, secondary metadata, warp lines |
| Controlled Accent | `#0EA5E9` | Verified signal badge, interactive primary focus, active weave node |

- **Constraints:** No heavy gradients, no decorative AI brain/sparkle clipart, no synthetic dashboard illustrations, and zero external CSS/font CDN dependencies in embedded console HTML.

---

## 4. Brand Assets

- [logo.svg](./logo.svg): Horizontal vector lockup (`380x72`) embedding the Korrelate 2.0 geometric weave emblem, wordmark, and tagline on `#0F172A` so it stays crisp across both light and dark GitHub README themes.
- [icon.svg](./icon.svg): Square `64x64` vector mark showing orthogonal signal/infrastructure lines anchored by a `#0EA5E9` verification checkmark node. Works cleanly in monochrome (`currentColor` / `#0F172A` + `#F8FAFC`).
