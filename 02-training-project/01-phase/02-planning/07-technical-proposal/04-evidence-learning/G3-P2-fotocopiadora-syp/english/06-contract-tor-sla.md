# B6 · Contractual Framework, Terms of Reference (TdR) & Service Level Agreements (ANS) — Fotocopiadora SyP (`v1.2`)

> **Versión en español:** [../06-contrato-tdr-ans.md](../06-contrato-tdr-ans.md)  
> **Purpose:** `14` essential contractual elements mapped to [`07-technical-proposal-v1.1.md`](07-technical-proposal-v1.1.md) (`B7 v1.1` post-[`05-validation-minutes.md`](05-validation-minutes.md)), evaluated `TdR-01`–`TdR-08`, and final SLAs (`ANS-01`–`04`: **`RPO <= 12 h`**, **`P1 <= 20 min`**) linked `1:1` to [`03-diagrama-arquitectura-despliegue-g3.svg`](../03-diagrama-arquitectura-despliegue-g3.svg).

---

## 1. Essential Contract Elements (`14` Components Mapped to `B7 v1.1`)

| # | Contractual Element | Mandatory Content (Post-`B5` `2026-12-01`) | `B7` (`v1.1`) Sec. | Linked Evidence |
|---:|---|---|---|---|
| **1** | **Parties & Object** | **Fotocopiadora SyP** & Contractor; design, build & launch of `2`-branch web e-commerce & service platform. | Sec. 1 & 2 | [`07-technical-proposal-v1.1.md`](07-technical-proposal-v1.1.md) |
| **2** | **Scope & Exclusions** | `12` FRs, `8` NFRs, `12` `PostgreSQL 16` tables, isolated `[N4]`/`[N5]` (`SUG-05` rejected), branch counter CSV (`SUG-04`); `[N1]`/`[N2]` `$0`. | Sec. 3 | [`00-insumo-srs-base.md`](../../../../../01-analysis/03-conceptual-model/04-evidence-learning/G1-P1-fotocopiadora-syp/00-insumo-srs-base.md) |
| **3** | **IP & Licensing** | Written patrimonial assignment + DNDA filing (`Law 23/1982`, `Dec. 351/1993`); permissive OSS (`0 %` copyleft). | Sec. 5 & 11 | [`04-license-sizing.md`](../../G3-P1-fotocopiadora-syp/english/04-license-sizing.md) |
| **4** | **Schedule & Milestones** | `12`-task WBS, **`12.0`-week** critical path, verification gates `H1`, `H1B` (`T02`), `H2`, `H3`, `H4`, `H5`. | Sec. 6 | CPM schedule in `B7` Sec. 6 |
| **5** | **Price, Taxes & Payments** | Year-1 **`$66,003,112 COP`** (`19 %` VAT incl.), **`5` installments (`20 / 10 / 30 / 25 / 15 %`)** per `SUG-03`. | Sec. 8 | [`02-presupuesto-software-hardware.xlsx`](../02-presupuesto-software-hardware.xlsx) |
| **6** | **Service Level Agreements** | `ANS-01 >= 99.5 %`, `ANS-02 p95 <= 1.5 s`, **`ANS-03 RPO <= 12 h`**, **`ANS-04 P1 <= 20 min / RTO <= 2 h`**. | Sec. 10 | Section 3 below |
| **7** | **Data Protection (`Law 1581/2012`)** | `[N4]`–`[N7]` bound as **data processors** (**transmission** under `Decree 1074/2015`), confidentiality & retention. | Sec. 5 & 11 | [`03-technical-regulatory-reference.md`](../../G3-P1-fotocopiadora-syp/english/03-technical-regulatory-reference.md) |
| **8** | **Security & Audit** | `TLS 1.3`, `BCrypt`/`HttpOnly`, private `TCP 5432` `[N5]`, twice-daily `AES-256` S3 `[N6]`, `POL-INT/CON/DIS`. | Sec. 4 & 5 | [`06-data-security-policies.md`](../../../../06-architecture/04-evidence-learning/G2-P2-fotocopiadora-syp/english/06-data-security-policies.md) |
| **9** | **Warranty & Support** | **`6`-month** defect warranty + **`7 h/mo`** (`$5,460,000/yr`) Year-1 operational support (`SUG-02`). | Sec. 10 | Severity matrix `P1`–`P3` |
| **10** | **Training & Handover** | `12 h` training across `2` Neiva branches (incl. counter CSV export) + `8 h` manuals. | Sec. 7 | `B2` lines `5.1`–`5.2` |
| **11** | **Change Control** | Bilateral impact analysis and signed amendment for post-`v1.1` scope changes. | Sec. 0 & 11 | [`05-validation-minutes.md`](05-validation-minutes.md) |
| **12** | **Mutual Obligations** | Client provides catalog CSV (Wk 2) & DNS/gateway access; Contractor delivers vendor-neutral tested code (`A2`). | Sec. 3 & 9 | `B7` assumptions & `B5` |
| **13** | **Credits & Force Majeure** | `5 %`–`15 %` monthly support fee credits for SLA breaches, excluding force majeure & scheduled windows. | Sec. 10 | Compensation column Sec. 3 |
| **14** | **Termination & Portability** | `15`-day direct dispute resolution + full Git, SQL, `pg_dump` & CSV handover with zero vendor lock-in. | Sec. 11 | Exit clause `A4` & `B7` |

---

## 2. Specific Technical Terms of Reference (`TdR-01` – `TdR-08`)

- **`TdR-01`–`TdR-04`, `TdR-06`–`TdR-08`:** Status **Complies** (identical core requirements as `v1.0`, with `[N4]`/`[N5]` isolation reaffirmed by rejecting `SUG-05`).
- **`TdR-05` (`Contact, Notifications & Branch-Filtered CSV Export`):** **Complies** — adds Neiva branch filter + `ExportadorCsvSeguro` monthly counter history export (`SUG-04`), verified by `FT-SYP-001` (#4, #7, #9) & unit tests.

---

## 3. Final Service Level Agreements (`ANS-01` – `ANS-04` Post-`B5`)

| SLA | Key Indicator | Variant B (`v1.1` Target) | Measurement Window | Measurement Source | Service Credit |
|---|---|---:|---|---|---|
| **`ANS-01`** | **Monthly Uptime** | **`>= 99.5 %`** (`<= 3.6 h/mo`) | Monthly (`730 h`, excl. Sun `01–04 COT`) | `60 s` probes `[N7]` → `[N3]`–`[N5]` | `99.0–99.49%`: **5 %**; `<99.0%`: **15 %** + RCA |
| **`ANS-02`** | **API Latency (`p95`)** | **`<= 1.5 s`** (`<= 600 ms` nom.) | Monthly (`<= 30` concurrent users) | `[N3]` proxy logs + `[N7]` | Sustained breach `>4 h`: `5`-day fix + **5 %** repeat credit |
| **`ANS-03`** | **Recovery Point (`RPO` · `SUG-01`)** | **`<= 12 h`** (`02:00` & `14:00 COT` · `300 GB`) | Daily (`2` runs) + `30`-day audit | `pg_dump` cron + `AES-256` hash `[N6]` | Missed dump `>24 h`: `<4 h` fix + **10 %** credit |
| **`ANS-04`** | **`P1` Response & `RTO` (`SUG-02`)** | **`P1 <= 20 min`; `RTO <= 2 h`** | Per incident (`7 h/mo`) + monthly drill | Redundant SMS/webhook `[N7]` + `[N6]` → `[N5]` log | Breach `P1 > 20m` or `RTO > 2h`: **10 %** (`20 %` cap/mo) |
