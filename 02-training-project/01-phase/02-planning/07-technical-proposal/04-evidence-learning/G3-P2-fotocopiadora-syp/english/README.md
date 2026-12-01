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
| **B5.** Validation minutes | [`05-validation-minutes.md`](05-validation-minutes.md) ([ES](../05-acta-validacion.md)) | Dated `2026-12-01` (pre-delivery), `@Kevin81A` counterpart, `5` classified suggestions (`SUG-01`–`05` incl. `SUG-05` rejected), quantified delta & written sign-off. |
| **B6.** Contract, TdR & SLAs | [`06-contract-tor-sla.md`](06-contract-tor-sla.md) ([ES](../06-contrato-tdr-ans.md)) | `14` clauses mapped to `B7`, `TdR-01`–`08` evidence, `ANS-01`–`04` (`RPO <= 12 h`, `P1 <= 20 min`). |
| **B7.** Adjusted proposal `v1.1` | [`07-technical-proposal-v1.1.md`](07-technical-proposal-v1.1.md) ([ES](../07-propuesta-tecnica-v1.1.md)) | `v1.0 → v1.1` change control propagated across schedule (`443 h`), budget (`$66,003,112`), `20/10/30/25/15` split, risk matrix, and SLAs. |

---

## 4–9. Compliance, Minimum Checklists, Work History (`3` Calendar Days), Sources & Authorship

- [x] **All minimum requirements (`B1`–`B7`) completed** and verified across **3 distinct calendar days (`2026-11-27`, `2026-11-30`, `2026-12-01`)**.
- **Sources:** DigitalOcean, AWS Lightsail, Vultr, Backblaze B2, Cloudflare R2, AWS S3, UptimeRobot (`2026-11-30`).
- **AI Declaration:** Antigravity assisted with `openpyxl` formulas (`B1`/`B2`), Markdown drafting (`B1`–`B7`), and English mirroring; all pricing URLs, CPM floats, tax/margin formulas, and `v1.0 → v1.1` deltas were manually verified.
- **Authorship Declaration:** `@andressalinasvargas` · `2026-12-01`.
