# Delivery README · Guide 3: Technical Proposal & Validation (`G3-P2`)

> **Versión en español:** [../README.md](../README.md)  
> Follows official `Plantilla_README_Entrega_G3.md`. Contains zero real personal data (PII).

---

## 1. Delivery Information

| Field | Value |
| :--- | :--- |
| Product | **G3-P2** — Provider comparison, live-formula Excel budget, technical proposal `v1.0`, negotiation deck, contract/TdR/SLA framework & validation prep |
| Author GitHub Username | `@andressalinasvargas` |
| Cohort (Ficha) | `3413974` |
| Selected Case | E-commerce & Technical Service Web Platform **Fotocopiadora SyP** (`fotocopiadora-syp`) |
| Assigned Scenario Variant | **Variant B** (`120` total users, `30` concurrent, `2` Neiva branches, `99.5 %` uptime, Year-1 cap `$70,000,000 COP`) |
| Links to Prior Deliveries | [`G3-P1`](../../G3-P1-fotocopiadora-syp/english/README.md) · [`G2-P1`](../../../../06-architecture/04-evidence-learning/G2-P1-fotocopiadora-syp/README.md) · [`G2-P2`](../../../../06-architecture/04-evidence-learning/G2-P2-fotocopiadora-syp/README.md) |
| Commit Account | `@andressalinasvargas` |

---

## 2. Source Input & Teamwork Differentiation

- **Fotocopiadora SyP** stems from a `2`-person academic case (`@andressalinasvargas` and `@Kevin81A`), with **100 % independent** `G2` and `G3` deliverables (Hexagonal Architecture, `12` `3NF` tables, `7`-node topology `[N1]`–`[N7]`, Variant B `$70M`, DigitalOcean + Backblaze B2 + UptimeRobot, custom PERT estimation).

---

## 3. What Was Reused, Adjusted & Created New (`Day 2` complete; `B5` & `B7` scheduled `Day 3`)

| Artifact (`G3-P2`) | File in This Folder | Origin | Summary of Work |
| :--- | :--- | :--- | :--- |
| **B1.** Provider comparison | [`01-provider-comparison.md`](01-provider-comparison.md) ([ES](../01-comparativo-proveedores.md) + [`.xlsx`](../01-comparativo-proveedores.xlsx)) | New (`4` live-formula sheets, prices `2026-11-30`) | `2` categories × `3` real alternatives (`DigitalOcean`, `Lightsail`, `Vultr`; `Backblaze B2`, `R2`, `S3`), `5` criteria = `100 %`, 36m TCO savings **`$410,240 COP`**. |
| **B2.** Software & hardware budget | [`02-budget-summary.md`](02-budget-summary.md) ([ES](../02-presupuesto-resumen.md) + [`.xlsx`](../02-presupuesto-software-hardware.xlsx)) | New (`4` live-formula sheets, `1:1` with `A6`/`B3`) | `7` categories, direct/indirect, one-time/recurring, `SUM(P × I)` contingency (`$3,225,000`), `15 %` margin on price, `19 %` VAT at end, `[N1]`/`[N2]` `$0`, Year-1 total **`$64,696,408`** (under `$70M` cap). |
| **B3.** Documented proposal `v1.0` | [`03-technical-proposal-v1.0.md`](03-technical-proposal-v1.0.md) ([ES](../03-propuesta-tecnica-v1.0.md) + [SVG](../03-diagrama-arquitectura-despliegue-g3.svg)) | `7`-node diagram from `G2-P1` + `12`-section doc | Full `12`-section proposal (`[N1]`, `[N2]`, `[N3]`, `[N4]`, `[N5]`, `[N6]`, `[N7]`), `12`-task CPM schedule (**`12.0`-week** critical path), `6`-risk matrix matching `B2`, milestone payment plan. |
| **B4.** Counterpart deck | [`04-counterpart-presentation.md`](04-counterpart-presentation.md) ([ES](../04-presentacion-contraparte.md)) | New (`10` Marp slides) | Declared negotiation purpose, ideal/min/BATNA, client-interest sequence, `4` anticipated objections. |
| **B5.** Validation minutes | *Scheduled **Day 3** (`2026-12-01`–`2026-12-04`)* | Pending live session | Real counterpart sign-off, `>= 4` classified suggestions (with `>= 1` technical rejection), `>= 2` quantified parameter adjustments. |
| **B6.** Contract, TdR & SLAs | [`06-contract-tor-sla.md`](06-contract-tor-sla.md) ([ES](../06-contrato-tdr-ans.md)) | `v1.1` traced to `B3` | `14` contract clauses mapped to `B3`, `TdR-01`–`08` compliance + evidence, `ANS-01`–`04` with measurement windows & credits. |
| **B7.** Adjusted proposal `v1.1` | *Scheduled **Day 3** (`2026-12-01`–`2026-12-04`)* | Pending post-`B5` | Integrates `B5` agreements into `v1.1`, `B2` budget, and `B6` clauses. |

---

## 4. Licensing & Regulatory Decisions

Confirmed across `B3` & `B6`: written patrimonial IP assignment (`Law 23/1982` + DNDA), `0 %` copyleft dependencies, and `Law 1581/2012` processor (**transmission**) agreements for `[N4]`–`[N7]`.

---

## 5. Minimum Requirements Self-Check (`G3-P2` Day 2)

- [x] Provider comparison (`B1`): `2` categories × `3` real providers (`2026-11-30`), `5` criteria = `100 %`, 36m TCO `.xlsx`.
- [x] Live-formula budget (`B2`): `7` categories, direct/indirect, one-time/recurring, risk-based contingency, `15 %` margin on price, `19 %` VAT at end, `[N1]`–`[N7]` column.
- [x] Technical proposal `v1.0` (`B3`): `12` sections, `7`-node diagram, `12`-task CPM critical path (`12.0` wks), `6` risks.
- [x] Counterpart presentation (`B4`): `10` slides with BATNA & `4` objections.
- [x] Contract/TdR/SLA (`B6`): `14` elements linked to `B3`, `TdR-01`–`08` evidence, `ANS-01`–`04` measurement & credits.
- [ ] Validation (`B5`) & Adjusted proposal `v1.1` (`B7`): scheduled for **Day 3 (`2026-12-01`–`2026-12-04`)** before `2026-12-05 06:00 a. m.`

---

## 6. Work History

| Day / Date | Commit Summary |
| :--- | :--- |
| **Day 1 · `2026-11-27`** | `7`-node deployment diagram (`B3`), initial contract/TdR/SLA framework (`B6`), nomenclature alignment, Day-1 English mirror. |
| **Day 2 · `2026-11-30`** | Added `B1` (`.xlsx`+`.md`), `B2` (`.xlsx`+`.md`), `B3` (`03-propuesta-tecnica-v1.0.md`), `B4` deck, upgraded `B6`, `README.md`, and complete English mirror. |
| **Day 3 · *(scheduled `2026-12-01`–`2026-12-04`)* ** | Validation session with counterpart (`B5`) and adjusted `v1.1` (`B7`) propagated to `B2`/`B6`. |

---

## 7. Sources Consulted

DigitalOcean (<https://www.digitalocean.com/pricing/droplets>), AWS Lightsail (<https://aws.amazon.com/lightsail/pricing/>), Vultr (<https://www.vultr.com/pricing/>), Backblaze B2 (<https://www.backblaze.com/cloud-storage/pricing>), Cloudflare R2 (<https://developers.cloudflare.com/r2/pricing/>), AWS S3 (<https://aws.amazon.com/s3/pricing/>), UptimeRobot (<https://uptimerobot.com/pricing/>) — consulted `2026-11-30`.

---

## 8. AI Usage Declaration

| Tool | What It Was Used For | What Was Verified or Changed |
| :--- | :--- | :--- |
| Antigravity (AI assistant) | `openpyxl` live-formula generation (`B1`/`B2`), drafting `B1`–`B4`/`B6`, and English mirror. | Verified live public pricing URLs (`2026-11-30`), CPM float math (`12.0` wks), `=ROUND(Cost/(1-0.15),0)` margin & `19 %` VAT formulas, and `1:1` parity with `G3-P1`. |

---

## 9. Authorship Declaration

I declare that this delivery is my own work, properly differentiated in Section 2, with sources in Section 7, and that I can defend all decisions and calculations in the oral verification.

**Signed (GitHub handle & date):** `@andressalinasvargas` · `2026-11-30`
