# A1 · Standardized Technical Sheet Format — Fotocopiadora SyP

> **Versión en español:** [../01-formato-ficha-tecnica.md](../01-formato-ficha-tecnica.md)  
> **Purpose:** Establish a standardized, vendor-neutral template to technically specify software modules, managed services, and infrastructure for **Fotocopiadora SyP** (e-commerce for multifunction printers/consumables and technical service with monthly counter reporting), aligned with **ISO/IEC/IEEE 29148:2018** and **ISO/IEC 25010:2023**.

---

## 1. Methodological Framework and Technology Neutrality

- **Requirements Engineering Standard:** `ISO/IEC/IEEE 29148:2018` (completeness, consistency, verifiability, and bidirectional traceability).
- **Software Product Quality Standard:** `ISO/IEC 25010:2023` (functional suitability, performance efficiency, compatibility, interaction capability, reliability, security, maintainability, and flexibility).
- **Neutrality Principle:** All fields specify measurable technical capabilities, open protocols (`HTTPS TLS 1.3`, `REST/JSON`, `Standard SQL`, `HTML5/CSS3/ES`, `S3`, `UTF-8`), and objective verification methods without locking into specific cloud vendors or hardware brands.
- **Project Traceability:**
  - Functional & Non-Functional Origin (`G1-P1`): [`00-insumo-srs-base.md`](../../../../../01-analysis/03-conceptual-model/04-evidence-learning/G1-P1-fotocopiadora-syp/00-insumo-srs-base.md) (`12` FRs `RF-01`–`RF-12`, `8` NFRs `RNF-01`–`RNF-08`, `5` actors).
  - Architectural Origin (`G2-P1`): [`03-software-architecture.md`](../../../../06-architecture/04-evidence-learning/G2-P1-fotocopiadora-syp/english/03-software-architecture.md) (`24` OO elements, **Command** & **Abstract Factory** patterns, `7` components evolving to `[N1]`–`[N7]`).
  - Persistence & Governance Origin (`G2-P2`): [`02-logical-model-and-transformation.md`](../../../../06-architecture/04-evidence-learning/G2-P2-fotocopiadora-syp/english/02-logical-model-and-transformation.md) (`12` `3NF` tables) and [`06-data-security-policies.md`](../../../../06-architecture/04-evidence-learning/G2-P2-fotocopiadora-syp/english/06-data-security-policies.md) (`9` internal policies `POL-INT-01..03`, `POL-CON-01..03`, `POL-DIS-01..03`).

---

## 2. Standardized Technical Sheet Template (`16` Mandatory Fields)

Every filled sheet in [`02-application-technical-sheets.md`](02-application-technical-sheets.md) (`A2`) implements these `16` fields plus the measurable characteristics sub-table:

| # | Standard Field | Description & Completion Rules | Validation / Evidence Rule |
|---:|---|---|---|
| **1** | **Code and asset/module name** | Unique ID (`FT-SYP-001`..`004`), class (`Proprietary Software`, `Service`, `Infrastructure`), and node `[N1]`–`[N7]`. | Consistent with `G2` and `B3`. |
| **2** | **Version, date, and status** | Semantic version (`v1.0`..`v1.1`), ISO date (`YYYY-MM-DD`), status (`Draft`, `Under validation`, `Approved`). | Tracked in field 16. |
| **3** | **Technical owner / role** | Role responsible for design, provisioning, and verification (no real PII). | Aligned with `B3` Sec. 7. |
| **4** | **Purpose and technical scope** | Operational objective of the software, service, or infrastructure and boundary limits. | Maps to a system component/node. |
| **5** | **Quantity and unit of measure** | Explicit quantity sized from **Variant B** (`1` platform, `2` VPS nodes, `300 GB` S3, `2` branches) and unit. | Consistent with `A4`, `A5`, `A6`, `B2`. |
| **6** | **Requirements traceability** | Covered codes `RF-01`–`RF-12`, `RNF-01`–`RNF-08`, and `TdR-01`–`TdR-08`. | Verifiable against `G1-P1` and `B6`. |
| **7** | **Actors and access permissions** | Authorized actors and RBAC/`is_owner` or private VPC isolation rules. | Aligned with `POL-INT/CON/DIS`. |
| **8** | **Standard interfaces & protocols** | `REST/JSON`, ports (`443`, private `5432`), formats (`HTML5`, `PDF`, `CSV`), zero lock-in. | Meets neutrality rule. |
| **9** | **Measurable specifications** | **Mandatory sub-table (`>= 6` items):** `Characteristic \| Value \| Unit \| Verification Method`. | Every item is objective and testable. |
| **10** | **Architecture & persistence** | Hexagonal layer role, patterns (**Command** / **Abstract Factory**), `3NF` tables. | Matches `02-diagrama-clases.svg`. |
| **11** | **Legal & technical regulations** | External referents (`Law 1581/2012`, `Law 23/1982`, `Andean Decision 351`, `Law 527/1999`, `Law 1480/2011`, `WCAG 2.2 AA`, `ISO/IEC 25010:2023`). | Linked directly to `A3`. |
| **12** | **Security, privacy & licensing** | Controls (`TLS 1.3`, `BCrypt`, `JWT HttpOnly`, `AES-256`) and license (`Proprietary` or `Permissive OSS`). | Verified against `A3`, `A4`, `G2-P2`. |
| **13** | **Warranty & SLAs (`ANS`)** | Warranty period, support window, `RPO`, `RTO`, and `ANS-01`–`ANS-04` metrics. | Consistent with `A5` and `B6`. |
| **14** | **Acceptance criteria & tests** | Automated/operational checks (`pytest`, `httpx`, `Playwright`, `node --check`, DB restore, `60 s` probe). | Reproducible pre-acceptance proof. |
| **15** | **Notes, inclusions & exclusions** | Dependencies on excluded nodes (`[N1]`/`[N2]` `$0`), operational constraints, assumptions. | Zero contractual ambiguity. |
| **16** | **Revision history & validity** | Chronological log of version, date, change reason, and author/role. | Required for `v1.1` updates. |

---

## 3. Mapping to Filled Sheets in `A2` (`02-application-technical-sheets.md`)

| Sheet Code | Classification | Specified Asset / Module / Service | `B3` Nodes | Traced Requirements (`G1` / `G2`) |
|---|---|---|---|---|
| **`FT-SYP-001`** | **Proprietary Software** *(built app)* | Web E-commerce & Technical Service Platform **Fotocopiadora SyP** (`PWA` + Hexagonal `FastAPI`) | `[N4]` *(accessed from `[N1]`/`[N2]`)* | `RF-01`–`RF-12`, `RNF-01`–`RNF-08`, `24` OO elements, `POL-INT/CON/DIS` |
| **`FT-SYP-002`** | **Managed Service & Continuity** | `PostgreSQL 16` persistence, external encrypted `S3` backups, and `60 s` `ANS` monitoring | `[N5]`, `[N6]`, `[N7]` | `RNF-05`, `RNF-06`, `POL-DIS-01..03`, `ANS-01`..`ANS-04` |
| **`FT-SYP-003`** | **Compute Infrastructure** | Production Linux Container API Server (`VPS` `[N4]`) | `[N4]` | `RNF-01`, `RNF-04`, `ANS-01`, `ANS-02` |
| **`FT-SYP-004`** | **Data & Edge Infrastructure** | Private Database Server (`[N5]`) + DNS Edge / Reverse Proxy `TLS 1.3` (`[N3]`) | `[N3]`, `[N5]` | `RNF-05`, `POL-INT-01..03`, `POL-CON-02`, `Law 1581/2012` |

---

## 4. Document Version Control

| Version | Date | Description | Author / Role |
|---|---|---|---|
| `v1.0` | `2026-11-27` | Initial creation of standardized template `A1` (`15` fields). | `@andressalinasvargas` |
| `v1.1` | `2026-11-30` | Added explicit `Quantity/Unit`, `Warranty`, `Notes`, and mandatory measurable sub-table (`16` fields) aligned `1:1` with `A2` (`FT-SYP-001`–`004`). | `@andressalinasvargas` |
