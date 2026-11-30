# A3 · Technical and Legal Regulatory Reference — Fotocopiadora SyP

> **Versión en español:** [../03-referente-tecnico-normativo.md](../03-referente-tecnico-normativo.md)  
> **Verification Date:** `2026-11-30`  
> **Scope:** Consolidation of the active external regulatory and technical framework (`6` officially verified referents) applicable to **Fotocopiadora SyP**, strictly separated from the `9` internal project security policies (`POL-INT-01..03`, `POL-CON-01..03`, `POL-DIS-01..03`) defined in [`06-data-security-policies.md`](../../../../06-architecture/04-evidence-learning/G2-P2-fotocopiadora-syp/english/06-data-security-policies.md).

---

## 1. Applicable External Regulatory Framework (`6` Verified Referents)

| # | Standard / Statute | What It Requires | System / Contract Scope | How It Is Met | How It Is Objectively Verified | Verification Date & Official Link |
|---:|---|---|---|---|---|---|
| **1** | **Law 1581 of 2012 & Decree 1074 of 2015** *(Title V — Personal Data Protection)* | Regulates personal data processing via purpose limitation, prior informed consent, security, and retention. **Distinguishes transmission vs. transfer:** cloud/backup providers acting as *processors* operate a **transmission** under a processor agreement; sharing with an autonomous *controller* is a **transfer** needing explicit authorization or adequacy. | Tables `usuario`, `solicitud_servicio`, `mensaje_contacto`, `pedido`, `cotizacion`; nodes `[N3]`–`[N6]`; `B6` clauses. | Privacy notice on forms, explicit processor (**transmission**, not transfer) clause in `B6`, `BCrypt` hashes, private `TCP 5432`, `AES-256` backups in `[N6]`, `is_owner` PII masking. | Form inspection, Clause 7 check in `B6`, negative unauthorized-PII tests, and `is_owner` assertions in `pytest`. | `2026-11-30` · [Law 1581/2012 (Senado)](https://www.secretariasenado.gov.co/senado/basedoc/ley_1581_2012.html) · [Decree 1074/2015 (SUIN)](https://www.suin-juriscol.gov.co/viewDocument.asp?id=30019935) |
| **2** | **Law 23 of 1982** *(and Art. 28 Law 1450/2011 — Copyright)* | Protects software as original work: grants authors inalienable moral rights and requires written assignment/licensing to transfer economic (patrimonial) rights. | Source code (`FastAPI` + `PWA`), `3NF` SQL scripts, `G2`/`G3` diagrams, sheets, manuals. | Preserves `@andressalinasvargas` moral authorship while executing written patrimonial assignment to SyP (`B6` item 3 + `B2` line `2.2` DNDA). | Review of assignment clause in `B3`/`B6`, zero copyleft contamination (`A4`), and DNDA filing record. | `2026-11-30` · [Law 23/1982 (Senado)](https://www.secretariasenado.gov.co/senado/basedoc/ley_0023_1982.html) |
| **3** | **Andean Decision 351 of 1993** *(Common Copyright Regime)* | Equates computer programs (source, object code, documentation) to literary works and prohibits unlicensed redistribution or incompatible copyleft mixing. | `24`-OO Hexagonal core, PWA frontend, DDL scripts, `8` prod + `3` QA packages in `Fotocopiadora-SyP-main`. | Proprietary license for custom code combined with `100 %` permissive OSI dependencies (`MIT`, `BSD-3-Clause`, `Apache-2.0`, `Unlicense`) and zero `GPL`/`AGPL`. | Automated audit of `requirements.txt`, `requirements-dev.txt`, and `package.json` plus `NOTICE`/license attribution files. | `2026-11-30` · [Decision 351/1993 (CAN)](https://www.comunidadandina.org/StaticFiles/DocOf/DEC351.pdf) |
| **4** | **WCAG 2.2 Level AA & ISO/IEC 25010:2023** *(Accessibility & Quality)* | `WCAG 2.2 AA` requires perceivable, keyboard-operable UI, `>= 4.5:1` contrast, visible focus, and labeled forms. `ISO/IEC 25010:2023` defines software quality characteristics and measurable metrics. | `WebCatalogoPWA`, `PanelAdminWeb` (`[N1]`/`[N2]`), `FastAPI` endpoints (`[N4]`), `A1`/`A2`/`A5`. | Semantic HTML5, CSS focus indicators, contrast compliance, `p95 <= 1.5 s`, `99.5 %` uptime (`ANS-01`), Hexagonal modularity, automated tests. | Lighthouse / axe-core audit (`>= 90/100`), full keyboard walkthrough, `[N7]` telemetry, `pytest`/`Playwright` suites. | `2026-11-30` · [WCAG 2.2 (W3C)](https://www.w3.org/TR/WCAG22/) · [ISO/IEC 25010:2023 (ISO)](https://www.iso.org/standard/78176.html) |
| **5** | **Law 527 of 1999** *(E-Commerce & Data Messages)* | Grants functional equivalence and evidentiary weight to electronic data messages when integrity and future accessibility are preserved. | Tables `cotizacion`, `detalle_cotizacion`, `pedido`, `detalle_pedido`, `notificacion`, acceptance logs. | Immutable unique codes (`codigo_cotizacion`, `codigo_pedido`), explicit `vigencia_dias` (`1..90`), price snapshots, and daily `AES-256` backups (`[N6]`). | Historical record queries in `PostgreSQL 16`, price-immutability tests after catalog updates, `POL-DIS-02` restore check. | `2026-11-30` · [Law 527/1999 (Senado)](https://www.secretariasenado.gov.co/senado/basedoc/ley_0527_1999.html) |
| **6** | **Law 1480 of 2011** *(Colombian Consumer Statute)* | Mandates clear, truthful pricing inclusive of taxes (`COP`), compatibility disclosure, warranties, and quote terms prior to checkout confirmation. | Catalog, compatibility views, cart, checkout (`[N1]`/`[N4]`), server totals `subtotal`, `iva`, `total`. | `es-CO`/`COP` formatting, verified `compatibilidad_producto`, clear `subtotal + IVA 19% + total` breakdown, server recalculation (`POL-INT-03`). | `Playwright` E2E tests checking `IVA 19 %` visibility before order submit and server rejection of tampered client totals. | `2026-11-30` · [Law 1480/2011 (Senado)](https://www.secretariasenado.gov.co/senado/basedoc/ley_1480_2011.html) |

---

## 2. Strict Separation from the `9` Internal Security Policies (`G2-P2`)

| Internal Policies (`G2-P2`) | Nature (Internal Team Rules) | Relationship to External Legal/Technical Framework |
|---|---|---|
| **`POL-INT-01`, `POL-INT-02`, `POL-INT-03`** *(Engine integrity, soft delete, server recalculation)* | Internal data integrity controls (`12` FKs, `33` `CHECK`s, `uk_rep_usuario_eq_mes`, server-side pricing). | Enforces truthful consumer pricing and record integrity required by **Law 1480/2011** and **Law 527/1999**. |
| **`POL-CON-01`, `POL-CON-02`, `POL-CON-03`** *(`BCrypt`, `TLS 1.3`, `HttpOnly` `syp_session`, `is_owner`, `ExportadorCsvSeguro`)* | Internal confidentiality and RBAC access rules. | Operationalizes security & restricted access principles from **Law 1581/2012**, **Decree 1074/2015**, and **ISO/IEC 25010:2023**. |
| **`POL-DIS-01`, `POL-DIS-02`, `POL-DIS-03`** *(`02:00 COT` `AES-256` backup, monthly restore test, static fallback `RNF-06`)* | Internal continuity and availability controls. | Supports future accessibility of data messages (**Law 527/1999**) and reliability targets (`ISO/IEC 25010:2023`). |

---

## 3. Document Version Control

| Version | Date | Description | Author / Role |
|---|---|---|---|
| `v1.0` | `2026-11-27` | Initial consolidation of `6` external legal/technical referents separated from `POL-*`. | `@andressalinasvargas` |
| `v1.1` | `2026-11-30` | Added explicit `How It Is Objectively Verified` column and official verified links as of `2026-11-30`. | `@andressalinasvargas` |
