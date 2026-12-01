# A2 · Filled Technical Sheets (Software, Service & Infrastructure) — Fotocopiadora SyP

> **Versión en español:** [../02-fichas-tecnicas-aplicacion.md](../02-fichas-tecnicas-aplicacion.md)  
> **Applied Scenario:** **Variant B** (`120` total users, `30` peak concurrent, `2` branches in Neiva, `99.5 %` monthly availability target, Year-1 cap `$70,000,000 COP`).  
> **Template Applied:** `16` standardized fields from [`01-technical-sheet-format.md`](01-technical-sheet-format.md) (`v1.1`). Zero vendor brand lock-in.

---

## Sheet `FT-SYP-001` · Proprietary Software: Fotocopiadora SyP Web & Service Platform

| Standard Field | Filled Specification |
|---|---|
| **1. Code & Name** | `FT-SYP-001` — **Fotocopiadora SyP Web Platform** *(Custom proprietary software — `[N4]` consumed by `[N1]` and `[N2]`)* |
| **2. Version, Date & Status** | `v1.1` · `2026-12-01` · `Approved` *(updated post-`B5`)* |
| **3. Technical Owner / Role** | Software Architect / Full-Stack Developer (`@andressalinasvargas`) |
| **4. Purpose & Technical Scope** | Manage multifunction equipment/consumables catalog, M:N compatibility, cart, checkout & formal quotes, technical service tickets, monthly B/W & color counter reports, and `2`-branch admin panel with **branch-filtered safe `CSV` counter export (`SUG-04`)** under Hexagonal Architecture. |
| **5. Quantity & Unit** | `1` complete web platform (`9` REST routers + static `PWA` + `24`-element OO core + `12` `3NF` tables) sized for `120` users and `2` branches. |
| **6. Requirements Traceability** | `RF-01`–`RF-12`, `RNF-01`–`RNF-08`, `TdR-01`–`TdR-08` |
| **7. Actors & Permissions** | `Visitor`, `Registered Customer` (orders, quotes, service, counters with `is_owner`), `Administrator` (`2` branches, catalog CRUD, safe CSV export), `Payment Gateway`, `Messaging Service`. |
| **8. Standard Interfaces** | `HTTPS TLS 1.3`, UTF-8 `REST/JSON`, `HTML5/CSS3/ES`, `HttpOnly` cookie `syp_session` (`JWT`), printable `PDF` documents, and sanitized `CSV` (`ExportadorCsvSeguro`). |
| **10. Architecture & Persistence** | Hexagonal Architecture (`7` components, `IRepositorioComercial`); **Command** (`IComandoOperacion`, `ComandoConfirmarPedido`, `ComandoEmitirCotizacion`, `ComandoRadicarSolicitud`) & **Abstract Factory** (`IFabricaEntregaComercial`); `12` `PostgreSQL 16` tables (`3FN`). |
| **11. Applicable Regulations** | `Law 1581/2012` & `Decree 1074/2015`, `Law 23/1982`, `Andean Decision 351/1993`, `Law 527/1999`, `Law 1480/2011`, `WCAG 2.2 AA`, `ISO/IEC 25010:2023`. |
| **12. Security & Licensing** | `BCrypt` hashing, `PyJWT`, server-side recalculation (`POL-INT-03`), PII masking (`POL-CON-03`); **proprietary software** with written patrimonial assignment to client and `MIT`/`BSD`/`Apache-2.0`/`Unlicense` stack. |
| **13. Warranty & SLAs** | **`6`-month** corrective warranty on code defects post-acceptance; operational SLA (`7 h/mo`) under `ANS-01` (`99.5 %`) and `ANS-04` (`P1 <= 20 min` per `SUG-02`). |
| **14. Acceptance & Testing** | `pytest` + `httpx` (100 % endpoints & `POL-*`), `Playwright` E2E critical flows, `npm run check` (`node --check` exit `0`), and negative SQL integrity tests. |
| **15. Notes & Exclusions** | End-user devices (`[N1]`) and existing Neiva admin workstations (`[N2]`) are explicitly excluded from hardware procurement (`$0`). |
| **16. History & Validity** | `v1.0` (`2026-11-30`): baseline. **`v1.1` (`2026-12-01`)**: added branch-filtered CSV counter export (`SUG-04`, `+4 h`) and `P1 <= 20 min` (`SUG-02`). |

### Field 9 · Measurable Characteristics Sub-Table (`FT-SYP-001` — `9` metrics)

| # | Measurable Characteristic | Required Value | Unit | Objective Verification Method |
|---:|---|---:|---|---|
| **1** | Peak concurrent active users (`Variant B`) | `>= 30` | simultaneous users | Load test (`k6`/`Locust`) simulating `30` concurrent sessions with zero `5xx` errors. |
| **2** | API response latency at `p95` (`ANS-02`) | `<= 1.5` | seconds (`s`) | `[N7]` latency telemetry and `httpx` suite under nominal `12 RPS` load. |
| **3** | Web accessibility compliance (`RNF-03`) | `WCAG 2.2 AA` (`>= 4.5:1`) | level / contrast | Automated Lighthouse / axe-core audit (`>= 90/100`) + `100 %` keyboard navigation. |
| **4** | DB structural integrity constraints (`G2-P2`) | `12` tables / `33` `CHECK` | SQL objects | Execution of `05-script-creacion.sql` + `6` negative SQL test cases. |
| **5** | Quote validity window (`Law 527/1999`) | `1` to `90` | days (`vigencia_dias`) | `Pydantic` + DB check `ck_cot_vig` rejecting out-of-bounds values. |
| **6** | Monthly counter report uniqueness | `1` report/unit/month | unique constraint | Duplicate insert test blocked by `uk_rep_usuario_eq_mes` (`HTTP 409`/`422`). |
| **7** | Session and credential hardening (`POL-CON-01/02`) | `BCrypt` + `HttpOnly` | protocol | Inspection of `Set-Cookie` headers (`HttpOnly; Secure; SameSite`) and DB hash verification. |
| **8** | Runtime dependency license hygiene (`A4`) | `0 %` copyleft | percentage | Audit of `requirements.txt` (`8` prod), `requirements-dev.txt` (`3` QA), and `package.json`. |
| **9** | Branch-filtered safe counter `CSV` export (`v1.1` · `SUG-04`) | `2` branches / `0` formulas | filters / sanitization | `pytest`/`ExportadorCsvSeguro` test verifying Neiva branch filter & `=,+,-,@` escaping. |

---

## Sheet `FT-SYP-002` · Managed Service: Private Persistence, S3 Backup & Continuous ANS Monitoring

| Standard Field | Filled Specification |
|---|---|
| **1. Code & Name** | `FT-SYP-002` — **Persistence, Encrypted S3 Backup & ANS Observability Service** *(`[N5]`, `[N6]`, `[N7]`)* |
| **2. Version, Date & Status** | `v1.1` · `2026-12-01` · `Approved` *(updated post-`B5`)* |
| **3. Technical Owner / Role** | Database & DevOps Engineer (`@andressalinasvargas`) |
| **4. Purpose & Scope** | Ensure private `PostgreSQL 16` persistence, **twice-daily off-site `AES-256` encrypted backups (`02:00` & `14:00 COT`)**, and `60 s` availability/latency monitoring for `POL-DIS-01..03` and `ANS-01`–`ANS-04`. |
| **5. Quantity & Unit** | `1` `PostgreSQL 16` engine + **`300 GB`** S3-compatible object storage (`SUG-01`) + `1` continuous `60 s` monitor for `36` months. |
| **6. Traceability** | `RNF-05`, `RNF-06`, `TdR-04`, `TdR-06`, `TdR-07`, `ANS-01`–`ANS-04` |
| **7. Actors & Access** | Accessed exclusively by `[N4]` via private `TCP 5432`, least-privilege S3 write/restore key, and read-only `[N7]` alert webhooks. |
| **8. Interfaces** | Private `PostgreSQL TCP 5432`, S3 API over `HTTPS TLS 1.3`, HTTP/HTTPS probes, webhook/email alerts. |
| **10. Architecture** | Implements `AdaptadorPersistenciaSQL` across `12` `3NF` tables; portable compressed `pg_dump` + `rclone`. |
| **11. Regulations** | `Law 1581/2012` & `Decree 1074/2015` (data-processor **transmission** contract), `Law 527/1999`, `ISO/IEC 25010:2023`. |
| **12. Security & Licensing** | `AES-256` at rest, `TLS 1.3` in transit, DPA transmission clause; `PostgreSQL License` (permissive) + portable SaaS. |
| **13. Warranty & SLAs** | Monthly uptime `>= 99.5 %`, **`RPO <= 12 h`** (`SUG-01`), `RTO <= 2 h`, `P1` first response **`<= 20 min`** (`SUG-02`). |
| **14. Acceptance & Tests** | Verified `02:00` & `14:00 COT` backups, monthly isolated restore drill (`POL-DIS-02`), and redundant `P1` alert dispatch. |
| **15. Notes** | Selected S3 provider must support standard `.dump.enc` portability without prohibitive egress fees for drills. |
| **16. History** | `v1.0` (`2026-11-30`): baseline. **`v1.1` (`2026-12-01`)**: `RPO <= 12 h`, S3 `300 GB` (`SUG-01`), `P1 <= 20 min` (`SUG-02`). |

### Field 9 · Measurable Characteristics Sub-Table (`FT-SYP-002` — `7` metrics)

| # | Measurable Characteristic | Required Value | Unit | Objective Verification Method |
|---:|---|---:|---|---|
| **1** | Measured monthly platform uptime (`ANS-01`) | `>= 99.5` | % monthly (`<= 3.6 h` down) | Cumulative monthly report from external probe `[N7]` at `60 s` intervals. |
| **2** | External probing cadence & redundant alerts | `<= 60` (`P1 <= 20 m`) | seconds (`s`) | `[N7]` `HTTPS` probe log (`>= 43,200` checks/mo) + SMS/webhook. |
| **3** | Recovery Point Objective (`RPO` — `ANS-03`) | **`<= 12`** | hours (`h`) | `02:00` & `14:00 COT` cron logs and latest intact object timestamp in `[N6]`. |
| **4** | Recovery Time Objective (`RTO` — `ANS-04`) | `<= 2` | hours (`h`) | Timed monthly full restore drill into clean DB instance (`POL-DIS-02`). |
| **5** | Minimum external backup retention | `>= 30` | calendar days | S3 bucket lifecycle policy verification and object count inspection. |
| **6** | Provisioned S3 backup capacity (`v1.1`) | **`300`** | `GB` | Bucket quota sized for twice-daily snapshots & 36-month growth (`A5`). |
| **7** | Encryption at rest and in transit | `AES-256` + `TLS 1.3` | cryptographic standard | Object server-side/client encryption header and TLS inspection. |

---

## Sheet `FT-SYP-003` · Compute Infrastructure: Docker API Application Server (`[N4]`)

| Standard Field | Filled Specification |
|---|---|
| **1. Code & Name** | `FT-SYP-003` — **Virtual API Application Server (`Linux VPS` `[N4]`)** *(Vendor-neutral infrastructure)* |
| **2. Version, Date & Status** | `v1.0` · `2026-11-30` · `Under validation` |
| **3. Technical Owner / Role** | DevOps / Infrastructure Engineer (`@andressalinasvargas`) |
| **4. Purpose & Scope** | Host containerized **Fotocopiadora SyP** backend (`FastAPI`, `Uvicorn`, `9` routers, static PWA, Hexagonal core) serving `30` concurrent users across `2` branches. |
| **5. Quantity & Unit** | `1` dedicated Linux `VPS` instance (`[N4]`) over `36` months (recurring monthly subscription). |
| **6. Traceability** | `RNF-01`, `RNF-04`, `RNF-05`, `TdR-01`–`TdR-08` |
| **7. Actors & Access** | Public ingress allowed **only** from `[N3]` (`HTTPS 443`); key-only SSH admin access; private VPC link to `[N5]`. |
| **8. Interfaces** | Linux LTS x86_64, `Docker Engine`/OCI, `Uvicorn ASGI`, private `VPC`/`VLAN`, `REST/JSON`. |
| **10. Architecture** | Node `[N4]` in `B3`, physically separated from `[N5]` for fault isolation and independent scaling. |
| **11. Regulations** | `Law 1581/2012` (technical security safeguards), `ISO/IEC 25010:2023` (performance efficiency & security). |
| **12. Security & Licensing** | Default-deny firewall, non-root container execution, encrypted env vars; Linux host `GPL-2.0` without infecting app IP. |
| **13. Warranty & SLAs** | Provider IaaS compute SLA `>= 99.9 %` (underpins end-to-end `ANS-01` `99.5 %`). |
| **14. Acceptance & Tests** | `lscpu`, `free -h`, `df -h`, bandwidth test, and reproducible `docker compose` deployment verification. |
| **15. Notes** | Brand-agnostic specification: any provider in `B1` Cat. 1 meeting all `7` metrics in Americas region qualifies. |
| **16. History** | `v1.0` (`2026-11-30`): initial Variant B specification aligned with `A5`, `B1`, `B2`. |

### Field 9 · Measurable Characteristics Sub-Table (`FT-SYP-003` — `7` metrics)

| # | Measurable Characteristic | Required Value | Unit | Objective Verification Method |
|---:|---|---:|---|---|
| **1** | Processing capacity | `>= 2` | `vCPU` x86_64 | `nproc` / `lscpu` command output on `[N4]`. |
| **2** | Dedicated RAM | `>= 4` | `GB` (`GiB`) | `free -m` confirming `>= 3,800 MiB` usable memory. |
| **3** | Fast local SSD/NVMe storage | `>= 80` | `GB SSD / NVMe` | `df -h /` verifying root volume allocation. |
| **4** | Included monthly outbound transfer | `>= 3` (target `4`) | `TB / month` | Published plan spec and monthly transfer monitor vs. `A5`. |
| **5** | Average network RTT to Colombia | `<= 95` | `ms` RTT | `ping` / `curl -w %{time_connect}` measurement from Neiva. |
| **6** | Guaranteed compute IaaS uptime SLA | `>= 99.9` | `%` monthly | Published provider SLA evaluated in `B1`. |
| **7** | Private VPC network isolation | `1` private subnet | dedicated VLAN/VPC | Verification of RFC 1918 interface (`10.x.x.x`) linking `[N4]` to `[N5]`. |

---

## Sheet `FT-SYP-004` · Data & Edge Infrastructure: Private DB Server (`[N5]`) + TLS 1.3 Edge (`[N3]`)

| Standard Field | Filled Specification |
|---|---|
| **1. Code & Name** | `FT-SYP-004` — **Private Database VPS (`[N5]`) & DNS/Proxy `TLS 1.3` Edge (`[N3]`)** *(Infrastructure)* |
| **2. Version, Date & Status** | `v1.0` · `2026-11-30` · `Under validation` |
| **3. Technical Owner / Role** | Database & Network Security Administrator (`@andressalinasvargas`) |
| **4. Purpose & Scope** | Deliver a non-public isolated node for `PostgreSQL 16` (`[N5]`) and an HTTPS edge proxy with `TLS 1.3`, auto-renewing certificates, and `CSP`/`HSTS` headers (`[N3]`). |
| **5. Quantity & Unit** | `1` private DB `Linux VPS` (`[N5]`) + `1` domain & `TLS 1.3` proxy (`[N3]`) for `36` months. |
| **6. Traceability** | `RNF-05`, `RNF-06`, `POL-INT-01..03`, `POL-CON-02`, `TdR-06`, `TdR-07` |
| **7. Actors & Access** | `[N3]` accepts public traffic solely on port `443`; `[N5]` accepts `TCP 5432` **exclusively** from `[N4]` private IP. |
| **8. Interfaces** | `DNS` + `HTTPS 443` (`TLS 1.3`/`HTTP/2`), `ACME Let's Encrypt`, private `PostgreSQL TCP 5432`. |
| **10. Architecture** | Security perimeter `[N3]` and private persistence tier `[N5]` (`12` `3NF` tables from `G2-P2`). |
| **11. Regulations** | `Law 1581/2012` & `Decree 1074/2015` (restricted PII circulation & confidentiality), `ISO/IEC 25010:2023`. |
| **12. Security & Licensing** | Mandatory `TLS 1.3`, HSTS HTTPS enforcement, port `5432` closed on public NIC, encrypted disk volume; open standards. |
| **13. Warranty & SLAs** | `[N5]` IaaS SLA `>= 99.9 %` and zero-downtime ACME TLS certificate auto-renewal every `60` days. |
| **14. Acceptance & Tests** | External `nmap` scan confirming closed `5432`, `SSL Labs >= A` / `TLS 1.3` check, private `[N4] -> [N5]` link test. |
| **15. Notes** | Physical isolation of `[N5]` from `[N4]` prevents app-tier restarts or spikes from impacting DB durability or `[N6]` backup jobs. |
| **16. History** | `v1.0` (`2026-11-30`): initial Variant B sheet traced to `B1`, `B2`, and `B3`. |

### Field 9 · Measurable Characteristics Sub-Table (`FT-SYP-004` — `7` metrics)

| # | Measurable Characteristic | Required Value | Unit | Objective Verification Method |
|---:|---|---:|---|---|
| **1** | Compute & RAM on `[N5]` DB node | `>= 2 vCPU / >= 4 GB` | `vCPU / GB RAM` | `nproc` and `free -m` on `[N5]` supporting PostgreSQL shared buffers for `30` concurrent users. |
| **2** | Local SSD/NVMe volume on `[N5]` | `>= 80` | `GB SSD / NVMe` | `df -h` covering 36m data + WAL + temporary dump space. |
| **3** | Public exposure of `PostgreSQL` port `5432` | `0` public ports | open ports | External scan `nmap -p 5432 <public_ip>` returning `filtered/closed`. |
| **4** | Transport encryption on `[N3]` | `TLS 1.3` (min `1.2`) | TLS protocol | `openssl s_client -tls1_3` and `Strict-Transport-Security` header check. |
| **5** | Certificate lifetime & auto-renewal | `<= 90` days (renews at `60` d) | days | `X.509` inspection and automated ACME renewal verification. |
| **6** | Active HTTP security headers | `HSTS + CSP + X-Frame` | HTTP headers | `curl -I https://<domain>` response header inspection. |
| **7** | DB concurrent connection pool ceiling | `>= 100` | connections (`max_connections`) | SQL query `SHOW max_connections;` on `[N5]` (`> 3x` peak `30`). |
