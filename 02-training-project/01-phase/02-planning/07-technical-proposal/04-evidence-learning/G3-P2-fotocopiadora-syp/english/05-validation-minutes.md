# B5 · Counterpart Validation & Negotiation Minutes — Fotocopiadora SyP

> **Versión en español:** [../05-acta-validacion.md](../05-acta-validacion.md)  
> **Minutes ID:** `ACT-VAL-SYP-2026-01` · **Status:** Validated and confirmed in writing for **`v1.1`** (`B7`)

---

## 1. Session Metadata

| Field | Details |
|---|---|
| **Session Date & Time** | **`2026-12-01`** · `09:00 – 09:45 COT` *(prior to final deadline `2026-12-05 06:00 a. m.`)* |
| **Medium** | Synchronous technical review session (video call + GitHub repo walkthrough of `B4` deck & `B3 v1.0`) |
| **Technical Proponent (Author)** | **`@andressalinasvargas`** — Role: Software Architect & Technical Proponent (`ADSO 3413974`) |
| **Counterpart (Client)** | **`@Kevin81A`** — Simulated Role: *Operations & Commercial Management Representative, Fotocopiadora SyP (`2` Neiva branches)* |
| **Baseline Artifacts Presented** | [`03-technical-proposal-v1.0.md`](03-technical-proposal-v1.0.md), [`04-counterpart-presentation.md`](04-counterpart-presentation.md), [`02-presupuesto-software-hardware.xlsx`](../02-presupuesto-software-hardware.xlsx), [`06-contract-tor-sla.md`](06-contract-tor-sla.md) |
| **Declared Negotiation Purpose** | Validate scope, `ANS-01`–`ANS-04`, Year-1 spend under **Variant B cap (`$70,000,000 COP`)**, schedule (`12.0` wks), and mutual-gains terms. |

---

## 2. Counterpart Suggestions & Objections Log (`5` Classified Requirements)

| ID | Counterpart Input (`@Kevin81A`) | Verifiable Requirement | Status | Priority | Technical / Commercial Rationale | Cost Impact (`COP`) | Schedule / Risk Impact |
|---|---|---|---|---|---|---|---|
| **`SUG-01`** | *Mid-day failures risk losing 24h of quotes & counter logs.* | Reduce **`RPO` (`ANS-03`)** from `<= 24 h` to **`<= 12 h`** (`02:00` & `14:00 COT` `AES-256` dumps) and expand `[N6]` S3 (**Backblaze B2**) from `200 GB` to **`300 GB`**. | **Accepted** | **High** | Doubles recovery frequency without duplicating DB servers; lowers `R-03` probability from `15 %` to `10 %` (`-$140,000` contingency). | `[N6]`: `+$33,360/yr` (`+$100,080` / 36m); `R-03`: **`-$140,000`** Y1 | `0` wks (within `T07` `2.0`-wk float) |
| **`SUG-02`** | *Demanded `<10 min` 24/7 response with no fee increase.* | Negotiate **`P1` (`ANS-04`)** from `<= 30 min` to **`<= 20 min`** via redundant SMS/webhook alerts `[N7]` and expand monthly support from `6 h/mo` to **`7 h/mo`**. | **Negotiated** | **High** | Dedicated `<10 min` 24/7 staffing would breach the `$70M` cap; `<= 20 min` balances peak protection and budget ceiling. | Cat. 5 (`5.3`): `+$780,000/yr` (`+$2,340,000` / 36m) | `0` wks (`RTO <= 2 h` retained) |
| **`SUG-03`** | *30 % upfront creates pre-DB risk.* | Split Payment 1 (`30 %`) into **1A (`20 %` signing/`H1`) + 1B (`10 %` Week `3.0` on live `PostgreSQL 16` `T02` sign-off)**, keeping `30 %` (`H2`), `25 %` (`H3`), `15 %` (`H5`). | **Negotiated** | **Medium** | Reduces client upfront exposure at zero contract price change (`$66,003,112 COP` VAT incl.). | `$0` net delta | `0` wks (adds Week-3 DB gate) |
| **`SUG-04`** | *Need one-click branch-filtered CSV export of monthly counters.* | Add Neiva branch filter & sanitized `CSV` export (`ExportadorCsvSeguro`) over `reporte_contador` on `[N2]` admin panel (`TdR-05`). | **Accepted** | **Medium** | Reuses `ExportadorCsvSeguro` (`G2-P1`) to speed monthly billing across both branches; adds `4 h` PERT in `E-08` (`43 → 47 h`). | Cat. 1 (`E-08`): **`+$260,000`** one-time | `0` wks critical path (`T08` uses `0.1` of `1.5`-wk float) |
| **`SUG-05`** | *Merge `[N4]` App & `[N5]` PostgreSQL on one VPS to save `$1.152M/yr`.* | Maintain physical node isolation between **`[N4]` (Docker API)** and **`[N5]` (Private `TCP 5432` PostgreSQL 16)**. | **Rejected** | **High** | **Technical argument:** Merging breaks `TCP 5432` isolation (`FT-SYP-004`, `POL-CON-02`, `Law 1581/2012`), degrades `ANS-02` (`p95 <= 1.5 s`) under `30` concurrent users + twice-daily dumps, and `v1.1` remains `$3.996M` under the `$70M` cap. | `$0` (avoids unsafe apparent saving) | `0` wks |

---

## 3. Summary of Adjusted Parameters (`v1.0 → v1.1`) & Written Sign-Off

- **Year-1 Client Offer (`19 %` VAT incl.):** `$64,696,408` → **`$66,003,112 COP`** (`+$1,306,704 COP`, remains **`$3,996,888 COP`** below `$70M` cap). **36-Month Client TCO:** `$89,201,224` → **`$92,785,336 COP`**.
- **Written Confirmation (`2026-12-01`):** Approved by Technical Proponent **`@andressalinasvargas`** and confirmed in writing by Counterpart **`@Kevin81A`** *(Simulated Client Role: Operations & Commercial Management, Fotocopiadora SyP)*.

---

## 4. Supporting Oral Validation & Q&A Transcript Evidence (`2026-12-03`)

- **Attached official transcript (`4` pages):** [`../05-evidencia-transcripcion-validacion.pdf`](../05-evidencia-transcripcion-validacion.pdf)
- **Session summary:** `24`-minute oral presentation and Q&A validation session held on `2026-12-03` (`10:00–10:24 COT`) between Presenter (`Expositor`) and Evaluator (`Evaluador`), covering `8` questions on customer personal-data protection, duplicate counter report prevention via shared inventory, server/connectivity outage resilience, Year-1 budget (`~$47M COP` cost, `$55M COP` net price, `~$66M COP` incl. `19 %` VAT), inclusion of training and support, Year-2/3 cost reduction, Year-1 commercial evaluation window, and infrastructure stack (`PostgreSQL 16`, `Docker`, `AES-256` `300 GB`).
