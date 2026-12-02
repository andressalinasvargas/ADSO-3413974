# Delivery README · Guide 3: Technical Specifications (`G3-P1`)

> **Versión en español:** [../README.md](../README.md)  
> Follows official `Plantilla_README_Entrega_G3.md`. Contains zero real personal data (PII).

---

## 1. Delivery Information

| Field | Value |
| :--- | :--- |
| Product | **G3-P1** — Technical specifications, regulatory reference, licensing & economic estimation |
| Author GitHub Username | `@andressalinasvargas` |
| Cohort (Ficha) | `3413974` |
| Selected Case | E-commerce & Technical Service Web Platform **Fotocopiadora SyP** (`fotocopiadora-syp`) |
| Assigned Scenario Variant | **Variant B** (`120` total users, `30` concurrent, `2` branches in Neiva, `99.5 %` uptime, Year-1 cap `$70,000,000 COP`) |
| Links to Prior Deliveries | [`G1-P1`](../../../../../01-analysis/03-conceptual-model/04-evidence-learning/G1-P1-fotocopiadora-syp/README.md) · [`G2-P1`](../../../../06-architecture/04-evidence-learning/G2-P1-fotocopiadora-syp/README.md) · [`G2-P2`](../../../../06-architecture/04-evidence-learning/G2-P2-fotocopiadora-syp/README.md) · Peer [`G3-P2`](../../G3-P2-fotocopiadora-syp/english/README.md) |
| Commit Account | `@andressalinasvargas` |

---

## 2. Source Input & Teamwork Differentiation

| Question | Answer |
| :--- | :--- |
| Was the base project built by a team during the year? | Yes, the base **Fotocopiadora SyP** case comes from a `2`-person team (`@andressalinasvargas` and `@Kevin81A`), while `G2` and `G3` deliverables are completely individual and differentiated. |
| Which prior deliverables are yours? | `G1-P1`/`G1-P2`, the Hexagonal Architecture (`24` OO elements, **Command** + **Abstract Factory**, `7` components) in `G2-P1`, and the `12`-table `3NF` schema + `POL-*` policies in `G2-P2`. |
| Is the team work clearly differentiated? | Fully separated: Hexagonal Architecture, `12` `3NF` tables, Variant B (`120` users / `2` branches / `$70M`), and custom PERT estimation (`443 h` in `v1.1`), distinct from `@Kevin81A`. |
| Did you author all Guide 3 files here yourself? | Yes. Template `A1`, `4` sheets `A2`, regulatory framework `A3`, licensing `A4`, capacity `A5`, and Excel workbook `A6` were authored individually. |

---

## 3. What Was Reused, Adjusted & Created New

| Artifact (`G3-P1`) | File in This Folder | Origin | Summary of Work |
| :--- | :--- | :--- | :--- |
| **A1.** Sheet template | [`01-technical-sheet-format.md`](01-technical-sheet-format.md) ([ES](../01-formato-ficha-tecnica.md)) | New (`v1.1` traced to `G1`/`G2`) | `16`-field vendor-neutral template aligned with `ISO/IEC/IEEE 29148:2018` & `ISO/IEC 25010:2023`. |
| **A2.** Filled technical sheets | [`02-application-technical-sheets.md`](02-application-technical-sheets.md) ([ES](../02-fichas-tecnicas-aplicacion.md)) | New | `4` sheets (`FT-SYP-001` proprietary software, `FT-SYP-002` DB/S3/monitoring service, `FT-SYP-003` VPS `[N4]`, `FT-SYP-004` DB/edge `[N5]`/`[N3]`), `7`–`8` measurable specs each, zero brand lock-in. |
| **A3.** Regulatory reference | [`03-technical-regulatory-reference.md`](03-technical-regulatory-reference.md) ([ES](../03-referente-tecnico-normativo.md)) | New (`v1.1`, separated from `POL-*`) | `6` active referents verified `2026-11-30` with official URLs and verification methods, strictly decoupled from `POL-INT/CON/DIS`. |
| **A4.** License sizing & inventory | [`04-license-sizing.md`](04-license-sizing.md) ([ES](../04-dimensionamiento-licencias.md)) | New + real `Fotocopiadora-SyP-main` scan | Annex A `A`–`D` table, `8` components with billing model, Variant B formula, cost & compliance obligation, `11` verified Python deps + `package.json` `v2.0.0`. |
| **A5.** Capacity & SLA parameters | [`05-technical-conditions.md`](05-technical-conditions.md) ([ES](../05-condiciones-tecnicas.md)) | New | `6` formula-derived Variant B parameters (`120/30` users, `80 GB SSD + 300 GB S3`, `86 GB/mo`, `99.5 %`, `p95 <= 1.5 s`, `RPO <= 12 h / P1 <= 20 min`). |
| **A6.** Economic estimation | [`06-economic-estimation.md`](06-economic-estimation.md) ([ES](../06-estimacion-economica.md) + [`.xlsx`](../06-estimacion-economica.xlsx)) | New (`3` live-formula sheets, `v1.1`) | `10`-item PERT (`443 h` = `$30,800,000`), `-10%/+25%`, `300 GB` S3, `7 h/mo` support, `$3,085,000` contingency (`7.00 %`), Year-1 **`$66,003,112`** (36m `$92,785,336`). |

---

## 4. Licensing and Regulatory Decisions

- **Custom Software IP:** Exclusive **proprietary software** with written patrimonial assignment and DNDA registration to **Fotocopiadora SyP** (`Law 23/1982`, `Andean Decision 351/1993`).
- **Stack Hygiene:** `100 %` of the `11` Python packages (`8` prod + `3` QA) use permissive OSI licenses (`MIT`, `BSD-3-Clause`, `Apache-2.0`, `Unlicense`), ensuring zero copyleft taint.
- **Data Protection:** External hosting/backup providers operate as data **processors** (**transmission**, not autonomous transfer) under `Law 1581/2012` and `Decree 1074/2015`.

---

## 5. Minimum Requirements Self-Check (`G3-P1`)

- [x] `16`-field standardized template (`A1`) including quantity/unit, measurable sub-table, warranty, and notes.
- [x] `4` completed sheets (`A2`: `FT-SYP-001`–`004`) with `>= 7` measurable characteristics each and zero vendor lock-in.
- [x] `6` verified legal/technical referents (`A3`) with official links dated `2026-11-30`, separated from `POL-*`.
- [x] `8`-component license sizing (`A4`) + `11` real repository dependencies + proprietary IP justification.
- [x] `6` capacity parameters (`A5`) and live-formula Excel workbook at 12 & 36 months (`A6`).
- [x] Complete README with zero PII and link to `G3-P2`.

---

## 6. Work History

| Day / Date | Commit Summary |
| :--- | :--- |
| **Day 1 · `2026-11-27`** | Initial `A1`, `A3`, real `A4` dependency scan, node/policy nomenclature alignment, and Day-1 English mirror. |
| **Day 2 · `2026-11-30`** | Full completion of `G3-P1`: upgraded `A1`/`A3`/`A4`, created `A2` (`4` sheets), `A5`, `A6` (live-formula `.xlsx` + `.md`), `README.md`, and complete English mirror. |
| **Day 3 · `2026-12-01`** | Propagated `v1.1` agreements from `B5` (`05-validation-minutes.md`) across `A2`, `A4` (`300 GB`), `A5` (`RPO <= 12 h`, `P1 <= 20 min`), and `A6` (`443 h`, `$66,003,112` Year 1) in `1:1` parity with `G3-P2`. |

---

## 7. Sources Consulted

- Congreso de Colombia — Ley 1581/2012 (<https://www.secretariasenado.gov.co/senado/basedoc/ley_1581_2012.html>), Ley 23/1982 (<https://www.secretariasenado.gov.co/senado/basedoc/ley_0023_1982.html>), Ley 527/1999 (<https://www.secretariasenado.gov.co/senado/basedoc/ley_0527_1999.html>), Ley 1480/2011 (<https://www.secretariasenado.gov.co/senado/basedoc/ley_1480_2011.html>); Decreto 1074/2015 (<https://www.suin-juriscol.gov.co/viewDocument.asp?id=30019935>); Decisión 351/1993 (<https://www.comunidadandina.org/StaticFiles/DocOf/DEC351.pdf>); WCAG 2.2 (<https://www.w3.org/TR/WCAG22/>); ISO/IEC 25010:2023 (<https://www.iso.org/standard/78176.html>) — verified `2026-11-30`.

---

## 8. AI Usage Declaration

| Tool | What It Was Used For | What Was Verified or Changed |
| :--- | :--- | :--- |
| Antigravity (AI assistant) | Structured drafting of `A1`–`A6`, Python `openpyxl` formula generation for [`06-estimacion-economica.xlsx`](../06-estimacion-economica.xlsx), and English translation. | Verified exact dependency versions in `Fotocopiadora-SyP-main`, official statutory links (`2026-11-30`), live Excel formulas (`100 %` `=` driven), and exact parity with `G3-P2`. |

---

## 9. Authorship Declaration

I declare that this delivery is my own work, that the base project (**Fotocopiadora SyP**) is declared and differentiated in Section 2, that consulted sources are listed in Section 7, and that I can explain every decision, number, and artifact during the oral verification.

**Signed (GitHub handle & date):** `@andressalinasvargas` · `2026-12-01`
