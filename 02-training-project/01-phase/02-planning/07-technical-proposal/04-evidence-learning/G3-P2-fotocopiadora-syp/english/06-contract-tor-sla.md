# B6 · Contractual Framework, Terms of Reference (TdR) & Service Level Agreements (ANS) — Fotocopiadora SyP

> **Versión en español:** [../06-contrato-tdr-ans.md](../06-contrato-tdr-ans.md)  
> **Purpose:** Define the complete `14`-element contract structure traced to [`03-technical-proposal-v1.0.md`](03-technical-proposal-v1.0.md), evaluated technical Terms of Reference (`TdR-01`–`TdR-08`), and measurable Service Level Agreements (`ANS-01`–`ANS-04`) mapped `1:1` to the `7` nodes of [`03-diagrama-arquitectura-despliegue-g3.svg`](../03-diagrama-arquitectura-despliegue-g3.svg) under **Variant B**.

---

## 1. Essential Contract Elements (`14` Components Traced to `B3 v1.0`)

| # | Contractual Element | Mandatory Content for Fotocopiadora SyP | `B3` (`v1.0`) Section | Linked Evidence |
|---:|---|---|---|---|
| **1** | **Parties & Object** | **Fotocopiadora SyP** & Contractor; design, build, deployment & launch of web e-commerce & service platform (`2` branches). | Sec. 1 & 2 | [`03-technical-proposal-v1.0.md`](03-technical-proposal-v1.0.md) |
| **2** | **Scope & Exclusions** | `12` FRs, `8` NFRs, `12` `PostgreSQL 16` tables, `[N3]`–`[N7]`; excludes external ERPs and client/admin hardware (`[N1]`, `[N2]` `$0`). | Sec. 3 | [`00-insumo-srs-base.md`](../../../../../01-analysis/03-conceptual-model/04-evidence-learning/G1-P1-fotocopiadora-syp/00-insumo-srs-base.md) |
| **3** | **IP & Licensing** | Written patrimonial IP assignment & DNDA filing (`Law 23/1982`, `Dec. 351/1993`); permissive OSS attribution (`0 %` copyleft). | Sec. 5 & 11 | [`04-license-sizing.md`](../../G3-P1-fotocopiadora-syp/english/04-license-sizing.md) |
| **4** | **Schedule & Milestones** | `12`-task WBS, **`12.0`-week** critical path, `5` acceptance milestones (`H1`–`H5`). | Sec. 6 | CPM schedule in `B3` Sec. 6 |
| **5** | **Price, Taxes & Payments** | Year-1 price **`$64,696,408 COP`** (`19 %` VAT incl., under `$70M` cap), `30/30/25/15` milestone payments. | Sec. 8 | [`02-presupuesto-software-hardware.xlsx`](../02-presupuesto-software-hardware.xlsx) |
| **6** | **Service Level Agreements** | Measurable targets `ANS-01` (`99.5 %`), `ANS-02` (`p95 <= 1.5 s`), `ANS-03` (`RPO <= 24 h`), `ANS-04` (`P1 <= 30 min`, `RTO <= 2 h`). | Sec. 10 | Section 3 below |
| **7** | **Data Protection (`Law 1581/2012`)** | Confidentiality, `[N4]`–`[N7]` bound as **data processors** (**transmission** under `Decree 1074/2015`), zero secondary data use. | Sec. 5 & 11 | [`03-technical-regulatory-reference.md`](../../G3-P1-fotocopiadora-syp/english/03-technical-regulatory-reference.md) |
| **8** | **Security & Audit** | `TLS 1.3` (`[N3]`), `BCrypt`/`PyJWT` (`[N4]`), private `TCP 5432` (`[N5]`), `AES-256` backups (`[N6]`), `POL-INT/CON/DIS`. | Sec. 4 & 5 | [`06-data-security-policies.md`](../../../../06-architecture/04-evidence-learning/G2-P2-fotocopiadora-syp/english/06-data-security-policies.md) |
| **9** | **Warranty & Support** | **`6`-month** defect warranty + `6 h/mo` Year-1 support (`$4,680,000 COP/yr` in `B2`). | Sec. 10 | Severity matrix `P1`–`P3` |
| **10** | **Training & Handover** | `12 h` branch training (`2` Neiva sites) + `8 h` operational & user manuals. | Sec. 7 & 8 | `B2` lines `5.1` & `5.2` |
| **11** | **Change Control** | Written impact assessment (cost/schedule/CPM) and bilateral sign-off prior to post-`v1.1` changes. | Sec. 11 | `B5`/`B7` change log (Day 3) |
| **12** | **Mutual Obligations** | SyP provides catalog CSV (Week 2) & DNS/gateway access; Contractor delivers tested, vendor-neutral code (`A2`). | Sec. 3 & 9 | `B3` assumptions & `B5` minutes |
| **13** | **Penalties, Credits & Force Majeure** | `5 %`–`15 %` monthly support fee credits for SLA breaches, excluding force majeure & scheduled windows. | Sec. 10 | Compensation column in Sec. 3 |
| **14** | **Termination & Portability** | `15`-day direct dispute resolution + guaranteed full Git, SQL, dump & CSV handover with zero vendor lock-in. | Sec. 11 | Portability clause `A4` & `B3` |

---

## 2. Specific Technical Terms of Reference (`TdR-01` – `TdR-08` with Compliance & Evidence)

| TdR Code | Technical Requirement | Enforced Specification | Trace (`G1`/`G2`/`G3`) | Status | Objective Verification Evidence |
|---|---|---|---|---|---|
| **`TdR-01`** | **Catalog, Compatibility & Cart** | `12`-item catalog, M:N `compatibilidad_producto` (`ck_comp_distintos`), comparison, `localStorage` fallback. | `RF-01`–`04`, `RNF-01/06` \| `[N1],[N3],[N4]` | **Complies** | `FT-SYP-001` (#8), DDL script, `Playwright` E2E. |
| **`TdR-02`** | **Atomic Orders & Checkout** | `pedido`/`detalle_pedido` with `precio_unitario_pactado`, server recalculation (`ck_ped_tot`), double-submit lock. | `RF-05`, `POL-INT-03`, `Law 1480/2011` \| `[N4],[N5]` | **Complies** | `B3` Sec. 4, `pytest` order tests, `05-script-creacion.sql`. |
| **`TdR-03`** | **Formal Printable Quotes** | Unique `codigo_cotizacion`, `1..90` day `vigencia_dias`, `is_owner` PII masking, **Abstract Factory** dispatch. | `RF-06`, `POL-CON-03`, `Law 527/1999` \| `[N4],[N5]` | **Complies** | `FT-SYP-001` (#5), `02-diagrama-clases.svg`, `pytest`. |
| **`TdR-04`** | **Service Desk & Unique Counters** | Trackable `solicitud_servicio` + unique monthly report (`uk_rep_usuario_eq_mes`, `contador >= 0`). | `RF-09`, `RF-10`, `G2-P2` \| `[N1],[N4],[N5]` | **Complies** | `FT-SYP-001` (#6), duplicate SQL test rejected. |
| **`TdR-05`** | **Contact, Notifications & Safe CSV** | Contact inbox, WhatsApp link, weak `notificacion`, `[N2]` panel, `ExportadorCsvSeguro` formula neutralization. | `RF-07,08,11,12` \| `[N2],[N4],[N5]` | **Complies** | `FT-SYP-001` (#4,#7), unit tests. |
| **`TdR-06`** | **Hexagonal Architecture & 7 Nodes** | `24`-OO Hexagonal core (**Command** + **Abstract Factory**), `12` `3FN` tables, portable `[N1]`–`[N7]` Docker. | `G2-P1` \| `[N1]`–`[N7]` | **Complies** | `B3` Sec. 4, `03-diagrama-arquitectura-despliegue-g3.svg`. |
| **`TdR-07`** | **Security, Privacy & `WCAG 2.2 AA`** | `TLS 1.3` `[N3]`, `BCrypt`/`HttpOnly` `[N4]`, closed `5432` `[N5]`, `AES-256` `[N6]`, `Law 1581/2012`, `WCAG 2.2 AA`. | `RNF-02,03,05`, `POL-CON` \| `[N3]`–`[N6]` | **Complies** | `FT-SYP-004` (#3–#6), `nmap`, `openssl`, `axe-core >= 90`. |
| **`TdR-08`** | **QA Automation & `es-CO` Localization** | `pytest` + `httpx`, `Playwright`, `node --check`, `es-CO`/`COP`, `12 h` training, `8 h` manuals. | `RNF-07,08`, `A4` \| `[N4],[N5]` | **Complies** | `FT-SYP-001` (#3,#8), CI checks, `B2` `5.1`–`5.2`. |

---

## 3. Measurable Service Level Agreements (`ANS-01` – `ANS-04`)

| SLA Code | Key Indicator | Variant A | **Variant B (Committed)** | Variant D | Measurement Window | Measurement Source (`[N7]`/`[N6]`) | Service Credit / Remedy |
|---|---|---:|---:|---:|---|---|---|
| **`ANS-01`** | **Monthly Uptime** | `99.0 %` | **`>= 99.5 %`** (`<= 3.6 h/mo`) | `99.9 %` | Monthly (`730 h`, excl. Sun `01–04 COT` window) | `60 s` `HTTPS` probes from **`[N7]`** across **`[N3]`–`[N5]`** | `99.0–99.49%`: **5 %** credit; `<99.0%`: **15 %** credit + RCA. |
| **`ANS-02`** | **API Latency (`p95`)** | `<= 2.0 s` | **`<= 1.5 s`** (`<= 600 ms` nom.) | `<= 800 ms` | Monthly over `100 %` API traffic (`<= 30` conc.) | Reverse proxy logs **`[N3]`** + **`[N7]`** telemetry | Sustained breach `>4 h`: `5`-day tuning + **5 %** repeat credit. |
| **`ANS-03`** | **Recovery Point (`RPO`)** | `<= 24 h` | **`<= 24 h`** (`02:00 COT` dump) | `<= 15 min` | Daily with monthly `30`-day lifecycle audit | `pg_dump` cron log + `AES-256` hash in **`[N6]`** | `>48 h` missed backup: `<4 h` fix + **10 %** credit if data lost. |
| **`ANS-04`** | **Incident / Recovery (`RTO`)** | `<= 1 h` / `8 h` | **`P1 <= 30 min`; `RTO <= 2 h`** | `15 m` / `30 m` | Per incident + monthly timed drill (`POL-DIS-02`) | **`[N7]`** alert timestamps + **`[N6]` → `[N5]`** drill log | `P1` or `RTO` breach: **10 %** credit/incident (`20 %` cap/mo). |
