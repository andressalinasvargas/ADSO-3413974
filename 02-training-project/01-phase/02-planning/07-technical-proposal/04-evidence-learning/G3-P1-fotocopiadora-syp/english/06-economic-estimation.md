# A6 · Preliminary Economic Estimation (12 & 36 Months) — Fotocopiadora SyP (`v1.1`)

> **Versión en español:** [../06-estimacion-economica.md](../06-estimacion-economica.md)  
> **Live-Formula Workbook (`v1.1`):** [`06-estimacion-economica.xlsx`](../06-estimacion-economica.xlsx) (`3` sheets: `1_Parametros`, `2_Esfuerzo_PERT`, `3_Estimacion_12_36m`).  
> **Conventions (`Annex D`):** **COP ex-VAT** until final row; **TRM = `$4,000 COP/USD`**; **15 % margin on sales price** (`=ROUND(Cost/(1-0.15),0)`); **`19 %` VAT** at end. Reflects `2026-12-01` `B5` validation agreements (`+4 h` CSV in `E-08`, S3 `300 GB`, `7 h/mo` support, `R-03: 10 %`).

---

## 1. Talent & Effort Estimation (`10` Packages via 3-Point PERT)

| ID | Work Package | Node | Role | `O` (h) | `M` (h) | `P` (h) | PERT `E` (h) | Rate (`COP/h`) | Direct Cost (`COP`) |
|---|---|---|---|---:|---:|---:|---:|---:|---:|
| `E-01`–`E-07`, `E-09`–`E-10` | Architecture, `PostgreSQL 16`, Backend, PWA Frontend, DevOps, QA | `[N3]`–`[N7]` | Multi | `300` | `386` | `532` | **`396`** | `60k–85k` | **`$27,745,000`** |
| `E-08` | Branch Admin Panel (`2` branches, reports & **counter CSV export `v1.1`**) | `[N4]` | `FRONT` | `36` | `46` | `62` | **`47`** | `$65,000` | **`$3,055,000`** |
| **TOTAL** | **Total Development & QA Effort (`v1.1`)** | — | — | `336` | `432` | `594` | **`443`** | `$69,526` avg | **`$30,800,000`** |

- **Accuracy band on direct labor:** `-10 %` (`$27,720,000 COP`) to `+25 %` (`$38,500,000 COP`).

---

## 2. 12-Month & 36-Month `v1.1` Consolidation

| Item / Category | Type | Class | Recurrence | Node | Year 1 (`COP`) | Years 2 & 3 (`c/u`) | 36-Month Total (`COP`) |
|---|---|---|---|---|---:|---:|---:|
| **Cat. 1 · Human Talent (`443 h` PERT `v1.1`)** | Software | Direct | One-time | `[N3]`–`[N7]` | `$30,800,000` | `$0` | `$30,800,000` |
| **Cat. 2 · OSS (`$0`) + DNDA Filing** | Software | Direct | One-time | `[N4],[N5]` | `$650,000` | `$0` | `$650,000` |
| **Cat. 3 · Devices `[N1]`/`[N2]` (`$0`) + App/DB VPS** | Hardware/IaaS | Direct | Recurring | `[N4],[N5]` | `$2,304,000` | `$2,304,000` | `$6,912,000` |
| **Cat. 4 · Cloud: TLS `[N3]`, B2 `300 GB` `[N6]`, Monitor `[N7]`** | Cloud/Net | Direct | Recurring | `[N3],[N6],[N7]` | `$736,080` | `$736,080` | `$2,208,240` |
| **Cat. 5 · Training (`$780k`), Manuals (`$480k`), Support (`7 h/mo`)** | Service | Direct | 1x + Rec. | `[N1]`–`[N7]` | `$6,720,000` | `$5,460,000` | `$17,640,000` |
| **Cat. 6 · Prorated Indirect Costs** | Management | Indirect | 1x + Rec. | Cross | `$2,850,000` | `$300,000` | `$3,450,000` |
| **BASE SUBTOTAL (Categories 1–6)** | — | — | — | — | **`$44,060,080`** | **`$8,800,080`** | **`$61,660,240`** |
| **Cat. 7 · Contingency (`SUM(P × I)`, `7.00 %` Y1)** | Reserve | Indirect | Mixed | `[N3]`–`[N7]` | `$3,085,000` | `$765,000` | `$4,615,000` |
| **TOTAL COST (ex-VAT)** | — | — | — | — | **`$47,145,080`** | **`$9,565,080`** | **`$66,275,240`** |
| **Net Sales Price (`15 %` margin on price = `Cost/0.85`)** | — | — | — | — | `$55,464,800` | `$11,253,035` | `$77,970,870` |
| **`19 %` VAT (applied at end)** | — | — | — | — | `$10,538,312` | `$2,138,077` | `$14,814,466` |
| **TOTAL CLIENT PRICE (`19 %` VAT incl.)** | — | — | — | — | **`$66,003,112`** | **`$13,391,112`** | **`$92,785,336`** |

- **Variant B Year-1 Cap (`$70,000,000 COP`):** `$66,003,112 COP` **COMPLIES** with **`$3,996,888 COP`** (`5.71 %`) below ceiling.
