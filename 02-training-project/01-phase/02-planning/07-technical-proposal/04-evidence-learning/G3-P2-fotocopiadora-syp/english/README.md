# Delivery README · Guide 3: Technical Proposal & Validation (`G3-P2`)

> **Versión en español:** [../README.md](../README.md)  
> 100 % completed per `Plantilla_README_Entrega_G3.md`. Contains zero real personal data (PII).

---

## 1. Delivery Information

| Field | Value |
| :--- | :--- |
| Product | **G3-P2** — Provider comparison, live-formula budget, `v1.0` proposal, negotiation deck, **validation minutes (`B5`)**, contract/TdR/SLA (`B6`), and **`v1.1` adjusted proposal (`B7`)** |
| Author GitHub Username | `@andressalinasvargas` |
| Cohort (Ficha) | `3413974` |
| Selected Case | **Fotocopiadora SyP** (`fotocopiadora-syp`) · **Variant B** (`120` users, `30` concurrent, `2` branches, `99.5 %`, `$70M` cap) |
| Links to Prior Deliveries | [`G3-P1`](../../G3-P1-fotocopiadora-syp/english/README.md) · [`G2-P1`](../../../../06-architecture/04-evidence-learning/G2-P1-fotocopiadora-syp/README.md) · [`G2-P2`](../../../../06-architecture/04-evidence-learning/G2-P2-fotocopiadora-syp/README.md) |
| Commit Account | `@andressalinasvargas` |

---

## 2. Source Input & Teamwork Differentiation

- **Fotocopiadora SyP** originates from a `2`-person academic case (`@andressalinasvargas` and `@Kevin81A`), with **100 % independent** `G2` and `G3` deliverables (Hexagonal Architecture, `12` `3NF` tables, `[N1]`–`[N7]` topology, Variant B `$70M`, DigitalOcean + Backblaze B2 + UptimeRobot). During `B5` role-play validation, `@Kevin81A` acted solely as the reviewing client counterpart without sharing repo files.

---

## 3. What Was Reused, Adjusted & Created New (100 % Complete Day 3)

| Artifact (`G3-P2`) | File in This Folder | Summary |
| :--- | :--- | :--- |
| **B1.** Provider comparison | [`01-provider-comparison.md`](01-provider-comparison.md) ([ES](../01-comparativo-proveedores.md) + [`.xlsx`](../01-comparativo-proveedores.xlsx)) | `2` categories × `3` real providers (`2026-11-30`, updated `300 GB` `v1.1`), `5` criteria = `100 %`, 36m savings **`$526,160 COP`**. |
| **B2.** Live-formula budget | [`02-budget-summary.md`](02-budget-summary.md) ([ES](../02-presupuesto-resumen.md) + [`.xlsx`](../02-presupuesto-software-hardware.xlsx)) | `7` categories, `5` sheets incl. `5_Control_Cambios_v1.1`, `7.00 %` contingency (`$3,085,000`), `15 %` margin on price, `19 %` VAT, Year-1 **`$66,003,112`** (36m `$92,785,336`). |
| **B3.** Proposal `v1.0` | [`03-technical-proposal-v1.0.md`](03-technical-proposal-v1.0.md) ([ES](../03-propuesta-tecnica-v1.0.md) + [SVG](../03-diagrama-arquitectura-despliegue-g3.svg)) | Pre-validation baseline: `12` sections, `[N1]`–`[N7]` diagram, `12.0`-wk CPM, `$64,696,408`. |
| **B4.** Counterpart deck | [`04-counterpart-presentation.md`](04-counterpart-presentation.md) ([ES](../04-presentacion-contraparte.md)) | `10` Marp slides with declared BATNA & `4` anticipated objections. |
| **B5.** Validation minutes | [`05-validation-minutes.md`](05-validation-minutes.md) ([ES](../05-acta-validacion.md) + [Transcript PDF](../05-evidencia-transcripcion-validacion.pdf)) | Dated `2026-12-01` (pre-delivery), `@Kevin81A` counterpart, `5` classified suggestions (`SUG-01`–`05` incl. `SUG-05` rejected), quantified delta, written sign-off, and `2026-12-03` oral Q&A transcript PDF. |
| **B6.** Contract, TdR & SLAs | [`06-contract-tor-sla.md`](06-contract-tor-sla.md) ([ES](../06-contrato-tdr-ans.md)) | `14` clauses mapped to `B7`, `TdR-01`–`08` evidence, `ANS-01`–`04` (`RPO <= 12 h`, `P1 <= 20 min`). |
| **B7.** Adjusted proposal `v1.1` | [`07-technical-proposal-v1.1.md`](07-technical-proposal-v1.1.md) ([ES](../07-propuesta-tecnica-v1.1.md)) | `v1.0 → v1.1` change control propagated across schedule (`443 h`), budget (`$66,003,112`), `20/10/30/25/15` split, risk matrix, and SLAs. |

---

## 4. Licensing & Regulatory Decisions

Confirmed across `B7` Sec. 11 & `B6` items `3` and `7`: written patrimonial IP assignment (`Law 23/1982` + DNDA registration), `0 %` copyleft dependencies, and `Law 1581/2012` data-processor (**transmission**) agreements for clouds `[N4]`–`[N7]`.

---

## 5. Minimum Requirements Self-Check (`G3-P2` at 100 %)

- [x] **Provider comparison (`B1`):** `2` categories × `3` real providers (`2026-11-30`), `5` weighted criteria = `100 %`, 36m TCO `.xlsx`.
- [x] **Live-formula budget (`B2`):** `7` categories, direct/indirect, one-time/recurring, `SUM(P × I)` contingency (`$3,085,000`), `15 %` margin on price, `19 %` VAT at end, `[N1]`–`[N7]` mapping, 36m cashflow & `5_Control_Cambios_v1.1`.
- [x] **Technical proposal `v1.0` (`B3`):** `12` sections, `7`-node diagram, `12`-task CPM critical path (`12.0` wks), `6` risks.
- [x] **Counterpart deck (`B4`):** `10` Marp slides with BATNA & `4` objections.
- [x] **Validation minutes (`B5`):** Dated `2026-12-01` (pre-delivery), distinct counterpart (`@Kevin81A`), `5` classified suggestions (incl. `SUG-05` rejected on technical grounds), written confirmation, and attached oral Q&A transcript PDF ([`05-evidencia-transcripcion-validacion.pdf`](../05-evidencia-transcripcion-validacion.pdf)).
- [x] **Adjusted proposal `v1.1` (`B7`):** Change control + Before/After parameter table propagated into `B2`, `B6`, and `G3-P1`.
- [x] **Contract/TdR/SLA (`B6`):** `14` clauses linked to `B7`, `TdR-01`–`08` evidence, `ANS-01`–`04` (`RPO <= 12 h`, `P1 <= 20 min`) measurement windows & credits.

---

## 6. Work History (`4` Distinct Calendar Days)

| Day / Date | Commit Summary |
| :--- | :--- |
| **Day 1 · `2026-11-27`** | `7`-node deployment diagram (`B3`), initial contract/TdR/SLA framework (`B6`), node/policy nomenclature alignment, and Day-1 English mirror. |
| **Day 2 · `2026-11-30`** | Created `B1` (`.xlsx`+`.md`), `B2` (`.xlsx`+`.md`), `v1.0` proposal (`B3`), negotiation deck (`B4`), updated `B6`, and Day-2 English mirror. |
| **Day 3 · `2026-12-01`** | Live counterpart validation (`B5`), adjusted `v1.1` (`B7`), propagated `v1.1` across `B1`, `B2`, `B6`, `G3-P1`, and completed English mirror. |
| **Day 4 · `2026-12-04`** | Attached `2026-12-03` counterpart validation Q&A transcript PDF (`05-evidencia-transcripcion-validacion.pdf`) and updated traceability in `B5` and `README` (ES/EN). |

---

## 7. Sources Consulted

- DigitalOcean — Droplets Pricing: <https://www.digitalocean.com/pricing/droplets> (`2026-11-30`)
- AWS — Lightsail Pricing: <https://aws.amazon.com/lightsail/pricing/> (`2026-11-30`)
- Vultr — Cloud Compute Pricing: <https://www.vultr.com/pricing/> (`2026-11-30`)
- Backblaze — B2 Cloud Storage Pricing: <https://www.backblaze.com/cloud-storage/pricing> (`2026-11-30`)
- Cloudflare — R2 Pricing: <https://developers.cloudflare.com/r2/pricing/> (`2026-11-30`)
- AWS — Amazon S3 Pricing: <https://aws.amazon.com/s3/pricing/> (`2026-11-30`)
- UptimeRobot — Solo Plans Pricing: <https://uptimerobot.com/pricing/> (`2026-11-30`)

---

## 8. AI Usage Declaration

| Tool | What It Was Used For | What Was Verified or Changed |
| :--- | :--- | :--- |
| Antigravity (AI assistant) | `openpyxl` live-formula generation (`B1`/`B2` incl. `5_Control_Cambios_v1.1`), Markdown drafting (`B1`–`B7`), and English mirroring. | Verified public pricing URLs (`2026-11-30`), CPM float math (`12.0` wks), `v1.0 → v1.1` arithmetic (`$64,696,408 → $66,003,112`), zero PII, and `1:1` parity with `G3-P1`. |

---

## 9. Authorship Declaration

I declare that this delivery is my own work, properly differentiated in Section 2, with sources in Section 7, and that I can defend all decisions and calculations in the oral verification.

**Signed (GitHub handle & date):** `@andressalinasvargas` · `2026-12-04`
