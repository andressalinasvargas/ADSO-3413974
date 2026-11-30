# A6 · Preliminary Economic Estimation (12 & 36 Months) — Fotocopiadora SyP

> **Versión en español:** [../06-estimacion-economica.md](../06-estimacion-economica.md)  
> **Live-Formula Workbook:** [`06-estimacion-economica.xlsx`](../06-estimacion-economica.xlsx) (`3` sheets: `1_Parametros`, `2_Esfuerzo_PERT`, `3_Estimacion_12_36m`).  
> **Conventions (`Annex D`):** **COP ex-VAT** until final row; **TRM = `$4,000 COP/USD`**; **15 % margin on sales price** (`=ROUND(Cost/(1-0.15),0)`, equal to `17.65 %` markup on cost); **`19 %` VAT** applied at the end over net sales price.

---

## 1. Talent & Effort Estimation (`10` Packages via 3-Point PERT)

| ID | Work Package | Node | Role | `O` (h) | `M` (h) | `P` (h) | PERT `E` (h) | Rate (`COP/h`) | Direct Cost (`COP`) |
|---|---|---|---|---:|---:|---:|---:|---:|---:|
| `E-01` | Hexagonal Architecture, API contracts & detailed design | `[N4]` | `ARQ` | `24` | `30` | `42` | **`31`** | `$85,000` | **`$2,635,000`** |
| `E-02` | `PostgreSQL 16` DB (`12` `3NF` tables, `33 CHECK`, indexes) | `[N5]` | `DBOPS` | `28` | `36` | `50` | **`37`** | `$75,000` | **`$2,775,000`** |
| `E-03` | Identity core, `BCrypt`, `JWT syp_session`, RBAC (`POL-CON`) | `[N4]` | `BACK` | `30` | `40` | `56` | **`41`** | `$70,000` | **`$2,870,000`** |
| `E-04` | Catalog, M:N compatibility & commercial inventory | `[N4]` | `BACK` | `32` | `42` | `58` | **`43`** | `$70,000` | **`$3,010,000`** |
| `E-05` | Atomic orders & formal quotes (**Command** + **Abstract Factory**) | `[N4]` | `BACK` | `40` | `52` | `70` | **`53`** | `$70,000` | **`$3,710,000`** |
| `E-06` | Technical service, unique counter reports, contact & safe CSV | `[N4]` | `BACK` | `34` | `44` | `60` | **`45`** | `$70,000` | **`$3,150,000`** |
| `E-07` | Customer PWA Frontend (catalog, cart, quote view, `WCAG 2.2 AA`) | `[N4]` | `FRONT` | `48` | `60` | `84` | **`62`** | `$65,000` | **`$4,030,000`** |
| `E-08` | Branch admin web panel (`2` branches, reports, export) | `[N4]` | `FRONT` | `32` | `42` | `58` | **`43`** | `$65,000` | **`$2,795,000`** |
| `E-09` | Docker deployment, TLS `[N3]`, S3 backup `[N6]`, Monitoring `[N7]` | `[N3]`–`[N7]` | `DBOPS` | `26` | `34` | `48` | **`35`** | `$75,000` | **`$2,625,000`** |
| `E-10` | Automated tests (`pytest`, `httpx`, `Playwright`) & manuals | `[N4],[N5]` | `QA` | `38` | `48` | `64` | **`49`** | `$60,000` | **`$2,940,000`** |
| **TOTAL** | **Total Development & QA Effort** | — | — | `332` | `428` | `590` | **`439`** | `$69,567` avg | **`$30,540,000`** |

- **Composite PERT standard deviation:** `15.43` hours; estimation accuracy range **`-10 %` (`$27,486,000`) to `+25 %` (`$38,175,000`)**.

---

## 2. 12-Month & 36-Month Economic Consolidation

| Item / Category | Type | Class | Recurrence | Node | Year 1 (`12m`) COP | Year 2 (`24m`) COP | Year 3 (`36m`) COP | 36-Month Total COP |
|---|---|---|---|---|---:|---:|---:|---:|
| **Cat. 1 · Human Talent (`439 h` PERT)** | Software | Direct | One-time | `[N3]`–`[N7]` | `$30,540,000` | `$0` | `$0` | `$30,540,000` |
| **Cat. 2 · OSS Stack (`$0`) + DNDA / Assignment Filing** | Software | Direct | One-time | `[N4],[N5]` | `$650,000` | `$0` | `$0` | `$650,000` |
| **Cat. 3 · Client `[N1]` / Admin `[N2]` Devices (Excluded)** | Hardware | Direct | Excluded | `[N1],[N2]` | `$0` | `$0` | `$0` | `$0` |
| **Cat. 3 · App + DB VPS (`2` nodes × `USD $24/mo`)** | Hardware/IaaS | Direct | Recurring | `[N4],[N5]` | `$2,304,000` | `$2,304,000` | `$2,304,000` | `$6,912,000` |
| **Cat. 4 · Cloud: Domain/TLS `[N3]`, B2 `200 GB` `[N6]`, Monitor `[N7]`** | Cloud/Net | Direct | Recurring | `[N3],[N6],[N7]` | `$702,720` | `$702,720` | `$702,720` | `$2,108,160` |
| **Cat. 5 · Training `2` branches (`$780k`) + Manuals (`$480k`)** | Service | Direct | One-time | `[N1],[N2],[N4]` | `$1,260,000` | `$0` | `$0` | `$1,260,000` |
| **Cat. 5 · Preventive/Corrective SLA Support (`6 h/mo`)** | Service | Direct | Recurring | `[N4]`–`[N7]` | `$4,680,000` | `$4,680,000` | `$4,680,000` | `$14,040,000` |
| **Cat. 6 · Prorated Indirect Costs** | Management | Indirect | One-time/Rec. | Cross | `$2,850,000` | `$300,000` | `$300,000` | `$3,450,000` |
| **BASE SUBTOTAL (Categories 1–6)** | — | — | — | — | **`$42,986,720`** | **`$7,986,720`** | **`$7,986,720`** | **`$58,960,160`** |
| **Cat. 7 · Contingency (`SUM(P × I)` of `6` risks = `7.50 %` Y1)** | Reserve | Indirect | Mixed | `[N3]`–`[N7]` | `$3,225,000` | `$765,000` | `$765,000` | `$4,755,000` |
| **TOTAL PROJECT COST (ex-margin, ex-VAT)** | — | — | — | — | **`$46,211,720`** | **`$8,751,720`** | **`$8,751,720`** | **`$63,715,160`** |
| **Net Sales Price (`15 % margin on price = Cost/(1-0.15)`)** | — | — | — | — | `$54,366,729` | `$10,296,141` | `$10,296,141` | `$74,959,011` |
| *Operating Profit (`15 %` of Net Sales Price)* | — | — | — | — | *$8,155,009* | *$1,544,421* | *$1,544,421* | *$11,243,851* |
| **`19 %` VAT (applied at end over Net Sales Price)** | — | — | — | — | `$10,329,679` | `$1,956,267` | `$1,956,267` | `$14,242,213` |
| **TOTAL CLIENT PRICE (`19 %` VAT included)** | — | — | — | — | **`$64,696,408`** | **`$12,252,408`** | **`$12,252,408`** | **`$89,201,224`** |

- **Variant B Year-1 Cap Check (`$70,000,000 COP`):** `$64,696,408 COP` **COMPLIES**, leaving **`$5,303,592 COP`** (`7.58 %`) below ceiling.

---

## 3. Declared Assumptions & Exclusions

- **Assumptions:** Initial product catalog validated in Week 2; USD cloud rates converted at fixed `TRM = $4,000 COP/USD`; `[N1]` and `[N2]` client hardware already available.
- **Exclusions:** Client PCs/printers procurement (`[N1]`/`[N2]`), third-party payment gateway transaction fees, external ERP integrations, and client office software licenses.
