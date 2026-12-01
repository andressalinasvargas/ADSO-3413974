# B2 · Software and Hardware Budget Summary — Fotocopiadora SyP (`v1.1`)

> **Versión en español:** [../02-presupuesto-resumen.md](../02-presupuesto-resumen.md)  
> **Master Workbook (`v1.1`):** [`02-presupuesto-software-hardware.xlsx`](../02-presupuesto-software-hardware.xlsx) (`5` sheets incl. `5_Control_Cambios_v1.1`).

---

## 1. Consolidated `v1.1` Budget (`TRM = $4,000`, `15 %` margin on price, `19 %` VAT at end)

| Category | SW / HW | Class | Recurrence | `B3/B7` Nodes | Year 1 (`COP`) | Years 2 & 3 (`c/u`) | 36-Month Total (`COP`) |
|---|---|---|---|---|---:|---:|---:|
| **1. Human Talent (`443 h` PERT `v1.1`)** | Software | Direct | One-time | `[N3]`–`[N7]` | `$30,800,000` | `$0` | `$30,800,000` |
| **2. Licenses (`$0` OSS) & DNDA Filing** | Software | Direct | One-time | `[N4],[N5]` | `$650,000` | `$0` | `$650,000` |
| **3. Hardware / IaaS** *(`[N1]`,`[N2]` `$0`)* | Hardware | Direct | Recurring | `[N4],[N5]` | `$2,304,000` | `$2,304,000` | `$6,912,000` |
| **4. Cloud: Domain, `300 GB` S3, Monitor** | HW/Net | Direct | Recurring | `[N3],[N6],[N7]` | `$736,080` | `$736,080` | `$2,208,240` |
| **5. Training, Manuals & Support (`7 h/mo`)** | Software | Direct | 1x + Rec. | `[N1],[N2],[N4]`–`[N7]` | `$6,720,000` | `$5,460,000` | `$17,640,000` |
| **6. Prorated Indirect Costs** | Software | Indirect | 1x + Rec. | Cross | `$2,850,000` | `$300,000` | `$3,450,000` |
| **BASE SUBTOTAL (Cat. 1–6)** | — | — | — | — | **`$44,060,080`** | **`$8,800,080`** | **`$61,660,240`** |
| **7. Contingency (`SUM(P × I)`, `7.00 %` Y1)** | Mixed | Indirect | Mixed | `[N3]`–`[N7]` | `$3,085,000` | `$765,000` | `$4,615,000` |
| **TOTAL COST (ex-VAT)** | — | — | — | — | **`$47,145,080`** | **`$9,565,080`** | **`$66,275,240`** |
| **Net Sales Price (`=ROUND(Cost/0.85,0)`)** | — | — | — | — | `$55,464,800` | `$11,253,035` | `$77,970,870` |
| **`19 %` VAT (applied at end)** | — | — | — | — | `$10,538,312` | `$2,138,077` | `$14,814,466` |
| **TOTAL CLIENT OFFER (`19 %` VAT incl.)** | — | — | — | — | **`$66,003,112`** | **`$13,391,112`** | **`$92,785,336`** |

- **`v1.0 → v1.1` Delta:** Year 1 `+$1,306,704 COP` (`$64,696,408 → $66,003,112`), **`$3,996,888 COP`** below `$70M` ceiling (`36m` TCO `+$3,584,112` to `$92,785,336`).
