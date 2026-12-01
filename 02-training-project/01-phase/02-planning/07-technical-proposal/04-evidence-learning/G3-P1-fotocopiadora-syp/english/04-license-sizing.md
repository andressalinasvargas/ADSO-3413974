# A4 · Parameterized Sizing and Real License Inventory — Fotocopiadora SyP

> **Versión en español:** [../04-dimensionamiento-licencias.md](../04-dimensionamiento-licencias.md)  
> **Applied Variant:** **Variant B** (`120` total users, `30` peak concurrent, `2` branches in Neiva, `99.5 %` monthly uptime target, Year-1 budget cap `$70,000,000 COP`). Exact parameters match **Annex A** of `Rubricas_G3.md`.

---

## 1. Parameterized Scenario Matrix (Official Annex A: Variants `A` – `D`)

| Operational Parameter (Annex A) | Variant A | **Variant B (Assigned / Selected)** | Variant C | Variant D |
|---|---:|---:|---:|---:|
| **Total System Users (`U_tot`)** | `60` | **`120`** *(114 customers + 6 admins)* | `250` | `500` |
| **Peak Concurrent Users (`U_conc`)** | `15` | **`30`** | `60` | `120` |
| **Operating Branches (`S_sedes`)** | `1` branch | **`2` branches** | `3` branches | `4` branches |
| **Monthly Uptime Target (`ANS-01`)** | `99.0 %` (`<= 7.3 h/mo`) | **`99.5 %` (`<= 3.6 h/mo`)** | `99.5 %` (`<= 3.6 h/mo`) | `99.9 %` (`<= 43 min/mo`) |
| **Recovery Objectives (`RPO` / `RTO`)** | `<= 24 h` / `<= 8 h` | **`<= 12 h` (`v1.1`) / `<= 2 h`** | `<= 6 h` / `<= 1 h` | `<= 15 min` / `<= 30 min` |
| **Year-1 Budget Cap (VAT incl.)** | `$45,000,000 COP` | **`$70,000,000 COP`** | `$110,000,000 COP` | `$160,000,000 COP` |
| **Compute/DB VPS Nodes (`[N4]+[N5]`)** | `1` combined node (`2 vCPU/4 GB`) | **`2` separate nodes (`2 vCPU/4 GB` each)** | `3` nodes (`2` app + `1` DB) | `5` Multi-AZ nodes + cache |

---

## 2. Detailed License and Component Sizing (`8` Components Mapped to `[N1]`–`[N7]`)

> **Official Exchange Rate (`Annex D`):** `TRM = $4,000 COP/USD`. Amounts below exclude VAT (`19 %` VAT is applied at the end in `A6` and `B2`).

| # | Component / Node (`B3`) | License Type | Billing Model | Formula-Based Quantity (Variant B) | Cost & Period (`COP ex-VAT`) | Compliance Obligation |
|---:|---|---|---|---|---:|---|
| **1** | **Linux LTS Host OS (`[N4]` & `[N5]`)** | Open / Weak Copyleft kernel (`GPL-2.0` unmodified) | Included in VPS (no per-core surcharge) | `N_vps = IF(U_conc<=15; 1; CEILING(U_conc/30)*2)` = **`2` servers** | `$0` license (`$2,304,000/yr` IaaS `[N4]`/`[N5]`) | Do not distribute modified kernel binaries; apply security patches. |
| **2** | **`PostgreSQL 16` Database Engine (`[N5]`)** | Permissive OSS (`PostgreSQL License`) | Free per instance / unlimited cores & users | `N_bd = 1` private primary + `ROUNDUP(U_tot/60 * 40, 0)` = **`1` engine (`80 GB SSD`)** | `$0` license fee (`36` months) | Retain copyright notice; enforces `POL-INT-01..03`. |
| **3** | **Backend Runtime & Framework (`Python 3.12 + FastAPI + Uvicorn` on `[N4]`)** | Permissive OSS (`PSF`, `MIT`, `BSD-3-Clause`) | Royalty-free commercial use | `N_app = CEILING(U_conc/30)` = **`1` API host** (`4` ASGI workers) | `$0` framework (`$30,800,000` dev `443 h` in `A6 v1.1`) | Keep `MIT`/`BSD`/`Apache-2.0` attribution in repo `NOTICE`. |
| **4** | **Custom Software: `Fotocopiadora SyP` (`[N4]` + `PWA`)** | **Exclusive Proprietary** (`Law 23/1982` + `Dec. 351/1993`) | One-time work-for-hire / **written patrimonial assignment** | `1` full platform (`U_tot = 120`, `S_sedes = 2`, `12` tables, `9` routers) | **`$650,000` one-time** (assignment + DNDA filing; dev in `A6`) | Deliver full source, SQL DDL & manuals with written IP assignment; preserve moral rights. |
| **5** | **Dev, QA & CI Tools (`Git`, `pytest`, `httpx`, `Playwright`, `Node`)** | Permissive OSS (`MIT`/`BSD`/`Apache-2.0`/`GPL-2.0` CLI) | Free (named/concurrent dev use; not shipped in prod) | `N_dev = 3` Dev/QA stations | `$0` license (`$2,940,000` QA labor in `A6`) | Exclude dev packages from production image (`requirements-dev.txt` separated). |
| **6** | **Cloud IaaS `[N4]`/`[N5]` + Edge `[N3]` (`DNS/TLS 1.3`)** | Cloud IaaS subscription + open SSL (`Let's Encrypt`) | Monthly capacity (`2 × USD $24/mo`) + annual domain (`USD $15/yr`) | `2` VPS (`2 vCPU/4 GB` for `U_conc=30`) + `1` domain + `1` `TLS 1.3` proxy | **`$2,364,000 / yr`** (`$2,304,000` VPS + `$60,000` TLS; `$7,092,000 / 36m`) | Sign DPA processor (**transmission** `Law 1581/2012`), keep Docker portability, auto-renew TLS every `60` days. |
| **7** | **External Encrypted S3 Backup `[N6]` (`Backblaze B2`)** | SaaS S3-compatible object storage | Pay-as-you-go per `GB/mo` (`USD $0.00695/GB`, `3x` free egress) | `GB_s3 = ROUNDUP((25 + U_tot * 0.5) * 2 * 1.5, -2) = ROUNDUP(255, -2)` = **`300 GB`** *(`v1.1`)* | **`$100,080 / yr`** (`$8,340/mo × 12`; `$300,240 / 36m`) | Mandatory `AES-256` (`02:00`/`14:00 COT`), `30`-day retention (`POL-DIS-01`), processor agreement. |
| **8** | **Continuous External Monitoring `[N7]` (`UptimeRobot Solo`)** | Proprietary SaaS subscription | Annual subscription by interval/monitors (`USD $12/mo`) | `1` `60 s` probe plan covering `[N3]`, `[N4]` & **`P1 <= 20 min`** alerts across `2` branches | **`$576,000 / yr`** (`$1,728,000 / 36m`) | Retain `ANS-01`/`ANS-02` incident logs accessible to SyP for `12` months. |

> **Excluded Nodes `[N1]` & `[N2]`:** Client browsers (`[N1]`) and existing branch admin PCs in Neiva (`[N2]`) require `$0` additional hardware/licensing.

---

## 3. Verified Real Dependency Inventory (`Fotocopiadora-SyP-main`)

Directly verified against [`fastapi_backend/requirements.txt`](../../../../../../../../Fotocopiadora-SyP-main/fastapi_backend/requirements.txt), [`requirements-dev.txt`](../../../../../../../../Fotocopiadora-SyP-main/requirements-dev.txt), and [`package.json`](../../../../../../../../Fotocopiadora-SyP-main/package.json):

- **Backend Production (`8` Python packages):** `fastapi==0.115.14` (`MIT`), `starlette==0.46.2` (`BSD-3-Clause`), `uvicorn==0.54.0` (`BSD-3-Clause`), `pydantic==2.14.4` (`MIT`), `email-validator==2.4.0` (`Unlicense`), `pyjwt==2.15.1` (`MIT`), `bcrypt==5.0.0` (`Apache-2.0`), `python-multipart==0.0.34` (`Apache-2.0`).
- **QA / Test Automation (`3` Python packages):** `pytest==9.2.0` (`MIT`), `httpx==0.28.1` (`BSD-3-Clause`), `playwright==1.65.2` (`Apache-2.0`) — isolated in dev/CI only.
- **Frontend (`package.json` `fotocopiadora-syp` v`2.0.0`):** Zero external runtime npm dependencies; checked via `npm run check` (`node --check`).

---

## 4. Custom Software IP and Licensing Decision

**Fotocopiadora SyP** receives **exclusive proprietary rights** via **written patrimonial copyright assignment** and **DNDA registration** (`Law 23/1982`, Art. 28 `Law 1450/2011`, `Andean Decision 351/1993`). Because `100 %` of the `11` Python packages use permissive OSI licenses (`0` `GPL`/`AGPL` dependencies), zero copyleft contamination exists.
