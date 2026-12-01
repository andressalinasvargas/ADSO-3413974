# A5 · Technical Capacity and Service Level Estimation — Fotocopiadora SyP

> **Versión en español:** [../05-condiciones-tecnicas.md](../05-condiciones-tecnicas.md)  
> **Assigned Variant:** **Variant B** (`U_tot = 120` total users, `U_conc = 30` peak concurrent, `S_sedes = 2` branches in Neiva, `99.5 %` monthly uptime target).  
> **Cross-Consistency:** Matches `FT-SYP-001`–`004` ([`02-application-technical-sheets.md`](02-application-technical-sheets.md)), [`04-license-sizing.md`](04-license-sizing.md), and `ANS-01`–`ANS-04` ([`06-contract-tor-sla.md`](../../G3-P2-fotocopiadora-syp/english/06-contract-tor-sla.md)) `1:1`.

---

## 1. Capacity & Service Parameters (`6` Formula-Derived Specifications)

| # | Technical Parameter (`A5`) | Explicit Derivation Formula (Variant B) | Calculated Target | Traceability (`A2` / `G3-P2`) |
|---:|---|---|---:|---|
| **1** | **Total Users & Peak Concurrency** | `U_tot = 114 customers + 6 admins (3/branch × 2) = 120` · `U_conc = 0.25 × 120 = 30` concurrent users; peak throughput `RPS_peak = U_conc × 0.4 req/s = 12 RPS`. | **`120` total / `30` concurrent (`12 RPS`)** | `FT-SYP-001` (#1), `FT-SYP-003` (#1–#2), `A4` |
| **2** | **Initial Storage & 36-Month Growth (`v1.1` `SUG-01`)** | Year 1: `20 GB` useful DB/media on `[N5]`; `+35 %/yr` (`73 GB` safe ceiling <= **`80 GB SSD`**). Off-site twice-daily (`02:00`/`14:00 COT`) compressed retention in `[N6]` = **`300 GB`** *(upgraded from `200 GB` post-`B5`)*. | **`80 GB SSD` (`[N5]`) + `300 GB` S3 (`[N6]`)** | `FT-SYP-002` (#5–#6), `FT-SYP-004` (#2), `B1` |
| **3** | **Bandwidth & Monthly Outbound Traffic** | `Traffic/mo = 30 × 40 sessions × 30 MB = 36 GB/mo` + monthly restore verification egress `50 GB/mo` (`POL-DIS-02`) = **`~86 GB/mo`** (amply covered by `4 TB/mo` plan on `[N4]`; peak link `>= 25 Mbps`). | **`86 GB/mo` used (`4 TB/mo` quota / `>= 25 Mbps`)** | `FT-SYP-003` (#4), `B1` Cat. 1 |
| **4** | **Monthly Uptime Target (`ANS-01`)** | `Hours/mo = 730 h` · `Max_unplanned_downtime = 730 h × (1 - 0.995) = 3.65 h/mo` (`<= 3.6 h/mo`). | **`>= 99.5 %` monthly (`<= 3.6 h/mo` max outage)** | `FT-SYP-002` (#1), `FT-SYP-003` (#6), `B6` `ANS-01` |
| **5** | **API & Rendering Latency (`ANS-02`)** | `p95` budget: CO→US RTT (`95 ms`) + TLS `[N3]` (`65 ms`) + FastAPI `[N4]` (`280 ms`) + PostgreSQL `[N5]` (`160 ms`) = `600 ms` nominal; contractual upper limit `<= 1.5 s` under `12 RPS`. | **`<= 1.5 s` (`p95`) / `<= 600 ms` nominal** | `FT-SYP-001` (#2), `FT-SYP-003` (#5), `B6` `ANS-02` |
| **6** | **Continuity (`RPO` / `RTO` — `v1.1` post-`B5`)** | Twice-daily `02:00` & `14:00 COT` off-site dumps to `[N6]` (**`RPO <= 12 h`** per `SUG-01`); monthly timed restore (`80 min`), committed at **`RTO <= 2 h`** and **`P1 <= 20 min`** (`SUG-02`). | **`RPO <= 12 h` · `RTO <= 2 h` · `P1 <= 20 min`** | `FT-SYP-002` (#3–#4), `B6` `ANS-03` / `ANS-04` |

---

## 2. Derived Architectural & Operational Rules (`G3-P2`)

1. **Physical `[N4]` / `[N5]` Separation:** Variant B (`30` concurrent users, `2` branches) justifies isolating the container API server (`[N4]`) from private PostgreSQL (`[N5]`, `TCP 5432`) so PDF/CSV exports and nightly backups do not contend for memory.
2. **36-Month Growth Headroom (`v1.1`):** `80 GB SSD` (`[N5]`) + **`300 GB S3`** (`[N6]`) absorb twice-daily `RPO <= 12 h` snapshots plus `+35 %` annual growth without tier migration.
3. **Offline Branch Resilience (`RNF-06`):** Cached `sw.js` catalog + `localStorage` cart bridge transient ISP outages in Neiva.
