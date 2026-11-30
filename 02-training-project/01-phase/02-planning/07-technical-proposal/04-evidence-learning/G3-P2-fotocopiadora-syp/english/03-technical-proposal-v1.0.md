# B3 · Documented Technical & Economic Proposal `v1.0` — Fotocopiadora SyP

> **Versión en español:** [../03-propuesta-tecnica-v1.0.md](../03-propuesta-tecnica-v1.0.md)  
> **Document ID:** `PROP-SYP-2026-v1.0` · **Issue Date:** `2026-11-30` · **Status:** Ready for counterpart validation (`B4` / `B5`)  
> **Author:** `@andressalinasvargas` · **Scenario:** **Variant B** (`120` users, `30` concurrent, `2` Neiva branches, `99.5 %` availability, Year-1 cap `$70,000,000 COP`).

---

## 1. Executive Summary

This proposal (`v1.0`) defines the engineering, QA automation, cloud deployment, intellectual property assignment, and operational support of **Fotocopiadora SyP** — a custom e-commerce platform for multifunction printers/consumables and technical service with monthly unique B/W & color counter reporting across **`2` branches in Neiva**.

Built on a **Hexagonal Architecture** (`FastAPI`, native `WCAG 2.2 AA` `PWA`, private **`PostgreSQL 16` with `12` `3NF` tables**), `TLS 1.3`, daily `AES-256` external backups, and `60 s` monitoring:

- **Schedule (`WBS` with CPM Critical Path):** **`12.0` weeks** (`12` tasks, `5` milestones).
- **Year-1 Client Investment (`19 %` VAT incl.):** **`$64,696,408 COP`** (**under** `$70,000,000` cap by `$5,303,592 COP`).
- **Years 2 & 3 Recurring Operation (VAT incl.):** **`$12,252,408 COP / yr`** (`$1,021,034 COP / mo`).
- **36-Month Client TCO (VAT incl.):** **`$89,201,224 COP`**.

---

## 2. Business Need & Measurable Objectives

1. **Digitize Commercial Sales & Quotes (`RF-01`–`RF-06`):** Paginated catalog, verified `compatibilidad_producto` M:N matrix, offline-resilient cart, atomic order checkout (`precio_unitario_pactado`), and printable quotes (`vigencia_dias` `1..90`).
2. **Centralize Technical Service & Counters (`RF-08`–`RF-10`):** Trackable service tickets and unique monthly B/W & color counter reports (`uk_rep_usuario_eq_mes`).
3. **Ensure Legal & Technical Compliance (`RNF-01`–`RNF-08`):** `Law 1581/2012` + `Decree 1074/2015` data protection, `Law 1480/2011` transparent `COP` pricing with `19 %` VAT, and **100 % proprietary software** (`0 %` copyleft) assigned under `Law 23/1982`.

---

## 3. Scope (Inclusions, Exclusions & Assumptions)

- **Included:** `9` `FastAPI` routers + `24`-element OO Hexagonal core, customer PWA & `2`-branch admin panel (`WCAG 2.2 AA`), `12`-table `PostgreSQL 16` schema, provisioning of `[N3]`–`[N7]`, automated tests (`pytest`, `httpx`, `Playwright`, `node --check`), `12 h` branch training, `8 h` manuals, DNDA filing, and `12` months SLA support.
- **Excluded:** End-user devices (`[N1]`, `$0`) and existing Neiva admin PCs (`[N2]`, `$0`), office suites, payment gateway transaction fees, external ERP integrations, and physical studio photography.
- **Assumptions:** Catalog CSV supplied by Week 2; DNS/gateway credentials provided on time; USD cloud pricing benchmarked at fixed `TRM = $4,000 COP/USD`.

---

## 4. Proposed Solution & 7-Node Deployment Architecture (`[N1]`–`[N7]`)

![7-Node Productive Deployment Architecture](../03-diagrama-arquitectura-despliegue-g3.svg)

- `[N1]` Client PWA Browser (`EXCLUDED $0`), `[N2]` Admin Workstation (`EXCLUDED $0`), `[N3]` DNS Edge + `TLS 1.3` Proxy (`$60,000/yr`), `[N4]` Docker API VPS (`2 vCPU/4 GB/80 GB`, `$1,152,000/yr`), `[N5]` Private PostgreSQL 16 VPS (`TCP 5432` isolated, `$1,152,000/yr`), `[N6]` Encrypted S3 Backblaze B2 (`200 GB`, `$66,720/yr`), `[N7]` External `60 s` UptimeRobot Solo (`$576,000/yr`).

---

## 5. Linked Technical Specs, Regulations & Licensing (`G3-P1`)

All specs match `FT-SYP-001`–`004` (`A2`), the `6` verified legal/technical referents (`A3`), the `11` permissive Python packages (`A4`, `0 %` copyleft), and Variant B capacity targets (`120` users, `30` concurrent, `12 RPS`, `99.5 %` uptime, `p95 <= 1.5 s`, `RPO <= 24 h`, `RTO <= 2 h`).

---

## 6. Methodology, 12-Task WBS & Calculated Critical Path (`12.0` Weeks)

| ID | WBS Task Summary | Dur. (wk) | Pred. | `ES` | `EF` | `LS` | `LF` | Float | Critical? | Milestone |
|---|---|---:|---|---:|---:|---:|---:|---:|---|---|
| `T01` | Kickoff, catalog validation & Hexagonal refinement | `1.5` | — | `0.0` | `1.5` | `0.0` | `1.5` | `0.0` | **YES** | `H1` |
| `T02` | `PostgreSQL 16` schema (`12` tables, `33 CHECK`) | `1.5` | `T01` | `1.5` | `3.0` | `1.5` | `3.0` | `0.0` | **YES** | — |
| `T03` | Processor contracts (`Law 1581`) & DNDA assignment | `1.5` | `T01` | `1.5` | `3.0` | `8.0` | `9.5` | `6.5` | No | — |
| `T04` | Identity core (`BCrypt`/`JWT`) & Catalog/Compatibility API | `1.5` | `T02` | `3.0` | `4.5` | `3.0` | `4.5` | `0.0` | **YES** | — |
| `T05` | Atomic Orders & Quotes (**Command** + **Abstract Factory**) | `1.5` | `T04` | `4.5` | `6.0` | `4.5` | `6.0` | `0.0` | **YES** | `H2` |
| `T06` | Technical Service, Unique Counters, Contact & Safe CSV | `2.0` | `T05` | `6.0` | `8.0` | `6.0` | `8.0` | `0.0` | **YES** | — |
| `T07` | Cloud IaaS `[N4]`/`[N5]`, TLS `[N3]`, B2 `[N6]`, Monitor `[N7]` | `1.5` | `T04` | `4.5` | `6.0` | `6.5` | `8.0` | `2.0` | No | — |
| `T08` | Customer PWA & `2`-Branch Admin Panel (`WCAG 2.2 AA`) | `2.0` | `T05` | `6.0` | `8.0` | `7.5` | `9.5` | `1.5` | No | — |
| `T09` | E2E Integration, Docker Staging & S3 Restore Drill | `1.5` | `T06, T07` | `8.0` | `9.5` | `8.0` | `9.5` | `0.0` | **YES** | `H3` |
| `T10` | Full QA Suite (`pytest`, `httpx`, `Playwright`, load, `axe`) | `1.5` | `T03, T08, T09` | `9.5` | `11.0` | `9.5` | `11.0` | `0.0` | **YES** | — |
| `T11` | Production cutover `[N3]`, `12 h` training & `8 h` manuals | `0.5` | `T10` | `11.0` | `11.5` | `11.0` | `11.5` | `0.0` | **YES** | `H4` |
| `T12` | Assisted hypercare & final acceptance sign-off | `0.5` | `T11` | `11.5` | `12.0` | `11.5` | `12.0` | `0.0` | **YES** | `H5` |

- **Critical Path:** `T01 → T02 → T04 → T05 → T06 → T09 → T10 → T11 → T12` (**`12.0` weeks**).

---

## 7. Team Roles & Allocation (`439 h` PERT + Training/Support)

- **Architect / Tech Lead (`ARQ`):** `31 h` (`$85,000/h`) · **DB & DevOps (`DBOPS`):** `72 h` (`$75,000/h`) · **Backend (`BACK`):** `182 h` (`$70,000/h`) · **Frontend (`FRONT`):** `105 h` (`$65,000/h`) · **QA & Docs (`QA`):** `49 h` (`$60,000/h`) + `8 h` manuals · **Training/SLA Year 1:** `12 h` training + `6 h/mo × 12` support (`$65,000/h`).

---

## 8. Costs & Milestone Payment Schedule (`B2`)

- **Base Subtotal (Cat. 1–6):** `$42,986,720` (Y1) | `$7,986,720` (Y2 & Y3) | `$58,960,160` (36m).
- **Contingency (`SUM(P × I)` = `7.50 %`):** `$3,225,000` (Y1) | `$765,000` (Y2 & Y3) | `$4,755,000` (36m).
- **Total Cost (ex-VAT):** `$46,211,720` (Y1) | **Net Price (`15 %` margin on price):** `$54,366,729` (Y1) | **`19 %` VAT:** `$10,329,679` (Y1) | **Total Client Offer:** **`$64,696,408` (Y1)** / **`$89,201,224` (36m)**.
- **Milestones (`30 / 30 / 25 / 15 %`):** `$19,408,922` (`H1`) · `$19,408,922` (`H2`) · `$16,174,102` (`H3`) · `$9,704,462` (`H5`).

---

## 9. Quantitative Risk Matrix (`6` Risks Linked 1:1 to `B2` Contingency)

| ID | Risk | Nodes | Prob. | Impact Y1 (`COP`) | Expected Value (`P × I`) | Y2–Y3 | Mitigation | Owner |
|---|---|---|---:|---:|---:|---:|---|---|
| `R-01` | Delay in SyP catalog/pricing delivery | `[N4],[N5]` | `30 %` | `$2,400,000` | **`$720,000`** | `$0` | Early CSV template at Week 2 (`T01`) | Tech Lead / SyP |
| `R-02` | Minor PDF quote/filter scope tweaks | `[N4]` | `25 %` | `$3,200,000` | **`$800,000`** | `$0` | Prototype sign-off pre-`T05` & change control | Architect / Client |
| `R-03` | Restore drill failure from S3 backup | `[N5],[N6]` | `15 %` | `$2,800,000` | **`$420,000`** | `$0` | Automated `rclone` + mandatory `T09` drill | DevOps |
| `R-04` | JWT session or edge security incident | `[N3],[N4]` | `10 %` | `$4,500,000` | **`$450,000`** | `$450,000` | `HttpOnly`, `BCrypt`, `CSP/HSTS`, `TCP 5432` VPC | Architect / Sec |
| `R-05` | External payment/messaging downtime | `[N4]` | `20 %` | `$2,600,000` | **`$520,000`** | `$0` | Decoupled **Command** + **Abstract Factory** | Backend Dev |
| `R-06` | USD/COP FX fluctuation on cloud fees | `[N3]`–`[N7]` | `35 %` | `$900,000` | **`$315,000`** | `$315,000` | Annual pre-pay domain/monitor + `7.5 %` buffer | Finance / Admin |
| **TOTAL** | **Total Contingency Reserve** | — | — | `$16,400,000` | **`$3,225,000`** | **`$765,000`** | **Equals `7.50 %` of Y1 Base Subtotal** | — |

---

## 10. Warranties & Service Level Agreements (`B6`)

**`6`-month** defect warranty + **`12`-month** support (`ANS-01 >= 99.5 %`, `ANS-02 p95 <= 1.5 s`, `ANS-03 RPO <= 24 h`, `ANS-04 P1 <= 30 min / RTO <= 2 h`).

---

## 11. Commercial Terms, IP & Confidentiality

Written patrimonial IP assignment (`Law 23/1982` + DNDA) upon `H5` settlement; `[N4]`–`[N7]` bound as **data processors** (**transmission** under `Law 1581/2012`); zero lock-in exit portability.

---

## 12. Offer Validity & Linked Annexes

Valid for **`30` calendar days** from `2026-11-30` (`2026-12-30`). Linked to `G3-P1`, `B1`, `B2`, `B4`, and `B6`.
