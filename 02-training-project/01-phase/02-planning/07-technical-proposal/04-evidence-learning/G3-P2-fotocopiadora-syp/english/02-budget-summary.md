# B2 · Software and Hardware Budget Summary — Fotocopiadora SyP

> **Versión en español:** [../02-presupuesto-resumen.md](../02-presupuesto-resumen.md)  
> **Master Live-Formula Excel Workbook:** [`02-presupuesto-software-hardware.xlsx`](../02-presupuesto-software-hardware.xlsx) (`4` sheets: `1_Parametros_Variante`, `2_Matriz_Riesgos`, `3_Presupuesto_B2`, `4_Flujo_36_Meses`).  
> **1:1 Parity:** Identical figures across [`06-estimacion-economica.xlsx`](../../G3-P1-fotocopiadora-syp/06-estimacion-economica.xlsx) (`A6`), [`01-comparativo-proveedores.xlsx`](../01-comparativo-proveedores.xlsx) (`B1`), and [`03-technical-proposal-v1.0.md`](03-technical-proposal-v1.0.md) (`B3`).

---

## 1. Calculation Rules Applied (`Rubricas_G3.md` Annex D)

- **Currency & Exchange Rate:** **COP ex-VAT** until final VAT row; fixed **`TRM = $4,000 COP/USD`**.
- **Risk-Based Contingency:** Linked live to `2_Matriz_Riesgos` (`SUM(Probability × Impact)` across `6` risks `R-01`–`R-06`), yielding **`$3,225,000 COP`** in Year 1 (**`7.50 %`** of Base Subtotal) and `$765,000/yr` in Years 2–3.
- **15 % Margin on Sales Price:** `=ROUND(Cost/(1-0.15),0)` (equivalent to `17.65 %` markup on cost).
- **19 % VAT:** Applied at the end over Net Sales Price.
- **Node Traceability `[N1]`–`[N7]`:** Every line maps to a node in [`03-diagrama-arquitectura-despliegue-g3.svg`](../03-diagrama-arquitectura-despliegue-g3.svg); `[N1]` and `[N2]` are explicitly **`EXCLUDED ($0)`**.

---

## 2. Consolidated 12-Month & 36-Month Budget (`7` Categories)

| Category | SW / HW | Class | Recurrence | `B3` Nodes | Year 1 (`COP`) | Year 2 (`COP`) | Year 3 (`COP`) | 36-Month Total (`COP`) | `% Cost` |
|---|---|---|---|---|---:|---:|---:|---:|---:|
| **1. Human Talent (`439 h` PERT)** | Software | Direct | One-time | `[N3]`–`[N7]` | `$30,540,000` | `$0` | `$0` | `$30,540,000` | `47.93 %` |
| **2. Licenses (`$0` OSS) & DNDA IP Filing** | Software | Direct | One-time | `[N4],[N5]` | `$650,000` | `$0` | `$0` | `$650,000` | `1.02 %` |
| **3. Hardware / IaaS** *(`[N1]`,`[N2]` `$0`)* | Hardware | Direct | Recurring | `[N4],[N5]` | `$2,304,000` | `$2,304,000` | `$2,304,000` | `$6,912,000` | `10.85 %` |
| **4. Cloud, Domain/TLS, S3 & Monitoring** | HW/Net | Direct | Recurring | `[N3],[N6],[N7]` | `$702,720` | `$702,720` | `$702,720` | `$2,108,160` | `3.31 %` |
| **5. Training, Manuals & SLA Support** | Software | Direct | One-time + Rec. | `[N1],[N2],[N4]`–`[N7]` | `$5,940,000` | `$4,680,000` | `$4,680,000` | `$15,300,000` | `24.01 %` |
| **6. Prorated Indirect Costs** | Software | Indirect | One-time + Rec. | Cross | `$2,850,000` | `$300,000` | `$300,000` | `$3,450,000` | `5.41 %` |
| **BASE SUBTOTAL (Categories 1–6)** | — | — | — | — | **`$42,986,720`** | **`$7,986,720`** | **`$7,986,720`** | **`$58,960,160`** | `92.54 %` |
| **7. Risk Contingency (`SUM(P × I)`)** | Mixed | Indirect | Mixed | `[N3]`–`[N7]` | `$3,225,000` | `$765,000` | `$765,000` | `$4,755,000` | `7.46 %` |
| **TOTAL PROJECT COST (ex-VAT)** | — | — | — | — | **`$46,211,720`** | **`$8,751,720`** | **`$8,751,720`** | **`$63,715,160`** | **`100.00 %`** |
| **Net Sales Price (`15 %` margin on price)** | — | — | — | — | `$54,366,729` | `$10,296,141` | `$10,296,141` | `$74,959,011` | — |
| *Operating Profit (`15 %` of Net Price)* | — | — | — | — | *$8,155,009* | *$1,544,421* | *$1,544,421* | *$11,243,851* | — |
| **`19 %` VAT (applied at end)** | — | — | — | — | `$10,329,679` | `$1,956,267` | `$1,956,267` | `$14,242,213` | — |
| **TOTAL CLIENT PRICE (`19 %` VAT incl.)** | — | — | — | — | **`$64,696,408`** | **`$12,252,408`** | **`$12,252,408`** | **`$89,201,224`** | — |

- **Variant B Year-1 Cap Validation (`$70,000,000 COP`):** `$64,696,408 COP` **COMPLIES** with **`$5,303,592 COP`** (`7.58 %`) remaining under ceiling.
