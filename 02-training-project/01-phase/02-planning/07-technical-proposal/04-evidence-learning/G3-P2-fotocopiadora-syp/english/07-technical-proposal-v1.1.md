# B7 · Adjusted Technical & Economic Proposal `v1.1` — Fotocopiadora SyP

> **Versión en español:** [../07-propuesta-tecnica-v1.1.md](../07-propuesta-tecnica-v1.1.md)  
> **Document ID:** `PROP-SYP-2026-v1.1` · **Issue Date:** `2026-12-01` · **Supersedes:** [`03-technical-proposal-v1.0.md`](03-technical-proposal-v1.0.md) (`v1.0`) per [`05-validation-minutes.md`](05-validation-minutes.md) (`ACT-VAL-SYP-2026-01`).  
> **Author:** `@andressalinasvargas` · **Scenario:** **Variant B** (`120` total users, `30` concurrent, `2` Neiva branches, `99.5 %` uptime, Year-1 cap `$70,000,000 COP`).

---

## 0. Change Control & Adjusted Technical Parameters (`v1.0 → v1.1`)

| Version | Date | Summary of Change | Source / Validation | Owner |
|---|---|---|---|---|
| `v1.0` | `2026-11-30` | Initial 12-section baseline (`439 h`, `200 GB` S3, `RPO <= 24 h`, `P1 <= 30 min`, Year 1 `$64,696,408`). | Deck `B4` / Proposal `B3` | `@andressalinasvargas` |
| **`v1.1`** | **`2026-12-01`** | Applied `SUG-01`–`SUG-04` and documented technical rejection `SUG-05`: `RPO <= 12 h`, S3 `300 GB`, `P1 <= 20 min` (`7 h/mo`), branch CSV (`443 h`), `20/10/30/25/15` split, Year 1 **`$66,003,112`**. | Minutes [`05-validation-minutes.md`](05-validation-minutes.md) confirmed by `@Kevin81A` | `@andressalinasvargas` |

| Adjusted Parameter (`Acta B5`) | Before (`v1.0`) | After (`v1.1`) | Cost Impact (`COP`) | Schedule & Risk Impact |
|---|---|---|---|---|
| **`RPO` (`ANS-03`) & `[N6]` S3 (`SUG-01`)** | `<= 24 h` · `200 GB` (`$66,720/yr`) | **`<= 12 h` (`02:00`/`14:00 COT`) · `300 GB` (`$100,080/yr`)** | `+$33,360/yr` S3; `-$140,000` `R-03` reserve | `0` wks · `R-03` prob. `15 % → 10 %` |
| **`P1` SLA (`ANS-04`) & Support (`SUG-02`)** | `<= 30 min` · `6 h/mo` (`$4,680,000/yr`) | **`<= 20 min` · `7 h/mo` (`$5,460,000/yr`)** | `+$780,000/yr` support | `0` wks (`RTO <= 2 h` kept) |
| **Branch Counter CSV (`SUG-04`)** | `E-08 = 43 h` (`439 h` PERT total) | **`E-08 = 47 h` (`443 h` PERT total)** + safe CSV | `+$260,000` one-time | `0` wks critical path (`12.0` wks; `T08` float `1.5 → 1.4`) |
| **Year-1 Payment Split (`SUG-03`)** | `30 / 30 / 25 / 15 %` | **`20 % (H1) / 10 % (T02) / 30 % (H2) / 25 % (H3) / 15 % (H5)`** | `$0` total offer delta | `0` wks (adds Week-3 DB verification) |
| **`[N4]`/`[N5]` Separation (`SUG-05`)** | Isolated App + DB VPS | **Unchanged** *(merging rejected on security/latency)* | `$0` | Prevents security/SLA degradation |

---

## 1. Executive Summary (`v1.1`)

- **Schedule (`WBS` with CPM Critical Path):** **`12.0` weeks** (`T01 → T02 → T04 → T05 → T06 → T09 → T10 → T11 → T12`).
- **Year-1 Client Price (`19 %` VAT incl.):** **`$66,003,112 COP`** (**complies** with `$3,996,888 COP` remaining below `$70M` cap).
- **Years 2 & 3 Recurring (VAT incl.):** **`$13,391,112 COP / yr`** · **36-Month Client TCO:** **`$92,785,336 COP`**.

---

## 2–7. Scope, Architecture (`7` Nodes), Linked `G3-P1`, WBS (`12` Tasks) & Team (`443 h`)

Retains full **Hexagonal Architecture**, isolated `[N4]` API VPS + `[N5]` private `PostgreSQL 16` (`TCP 5432`), upgraded `300 GB` Backblaze B2 `[N6]` (`$100,080/yr`), UptimeRobot Solo `[N7]` with redundant `P1 <= 20 min` alerts, `6` quantified referents (`A3`), `11` permissive Python packages (`A4`), `FT-SYP-001`/`002` `v1.1` (`A2`), and `443 h` PERT effort (`E-08` `43 → 47 h`, absorbing `+0.1` wk inside `T08`'s `1.5`-wk float).

---

## 8. Consolidated `v1.1` Budget & 5-Installment Payment Plan (`SUG-03`)

| Line (`02-presupuesto-software-hardware.xlsx` `v1.1`) | Year 1 (`COP`) | Year 2 (`COP`) | Year 3 (`COP`) | 36-Month Total (`COP`) |
|---|---:|---:|---:|---:|
| Base Subtotal (Cat. 1–6: `443 h`, DNDA, VPS, Cloud `300 GB`, Support `7 h/mo`, Indirects) | **`$44,060,080`** | `$8,800,080` | `$8,800,080` | **`$61,660,240`** |
| Contingency (`SUM(P × I)`, `R-03: 10 %` = `7.00 %` Y1) | **`$3,085,000`** | `$765,000` | `$765,000` | **`$4,615,000`** |
| Total Cost (ex-VAT) | **`$47,145,080`** | `$9,565,080` | `$9,565,080` | **`$66,275,240`** |
| Net Sales Price (`15 %` margin on price = `Cost/0.85`) | **`$55,464,800`** | `$11,253,035` | `$11,253,035` | **`$77,970,870`** |
| `19 %` VAT (applied at end) | **`$10,538,312`** | `$2,138,077` | `$2,138,077` | **`$14,814,466`** |
| **TOTAL CLIENT PRICE (`19 %` VAT included)** | **`$66,003,112`** | **`$13,391,112`** | **`$13,391,112`** | **`$92,785,336`** |

- **Milestone Payments (`$66,003,112`):** `20 %` (`$13,200,622`, `H1`) · `10 %` (`$6,600,311`, `T02` Week 3 DB) · `30 %` (`$19,800,934`, `H2`) · `25 %` (`$16,500,778`, `H3`) · `15 %` (`$9,900,467`, `H5`).

---

## 9–12. Adjusted Risk Matrix, SLAs (`ANS-01`–`04`), IP Terms & Offer Validity

- **Risk Contingency (`$3,085,000`):** `R-01` `$720k`, `R-02` `$800k`, **`R-03` `$280k` (`10 %` after `SUG-01`)**, `R-04` `$450k`, `R-05` `$520k`, `R-06` `$315k`.
- **Warranty & SLAs (`06-contract-tor-sla.md` `v1.2`):** `6`-month defect warranty + `ANS-01 >= 99.5 %`, `ANS-02 <= 1.5 s`, **`ANS-03 RPO <= 12 h` (`300 GB`)**, **`ANS-04 P1 <= 20 min / RTO <= 2 h`**.
- **Offer Validity:** `30` calendar days from `2026-12-01` (`2026-12-31`).
