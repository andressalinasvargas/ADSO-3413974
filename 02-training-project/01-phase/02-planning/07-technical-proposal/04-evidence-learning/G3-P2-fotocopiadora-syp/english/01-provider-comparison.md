# B1 · Weighted Comparative Provider Analysis — Fotocopiadora SyP

> **Versión en español:** [../01-comparativo-proveedores.md](../01-comparativo-proveedores.md)  
> **Live-Formula Workbook:** [`01-comparativo-proveedores.xlsx`](../01-comparativo-proveedores.xlsx) (`4` sheets: `1_Parametros`, `2_Cat1_VPS_BD`, `3_Cat2_Respaldo_S3`, `4_Resumen_TCO_36m`).  
> **Public Pricing Consultation Date:** `2026-11-30` · **Fixed Exchange Rate (`Annex D`):** `TRM = $4,000 COP/USD` · **Variant:** **Variant B** (`120` users, `30` concurrent, `2` branches in Neiva, `99.5 %` availability).

---

## 1. Normalized Technical Baseline (`A2` Specifications)

1. **Category 1 — Linux VPS Compute (`[N4]` API + `[N5]` Private DB):** `2` independent instances (`2 vCPU`, `4 GB RAM`, `80 GB SSD/NVMe`, static IPv4, private `VPC`, `>= 3 TB/mo` transfer), plus one-time VPC hardening setup.
2. **Category 2 — External `AES-256` S3 Object Storage (`[N6]` Backups):** `200 GB/mo` storage + `50 GB/mo` restore-drill egress (`POL-DIS-02`) + initial `pg_dump`/`rclone` encryption setup.

---

## 2. Category 1: App `[N4]` & Private DB `[N5]` Linux VPS (`3` Real Alternatives)

| Line Item (Normalized to `2` Nodes) | DigitalOcean Basic Droplets | AWS Lightsail Linux | Vultr Cloud Compute |
|---|---:|---:|---:|
| **Official Pricing Source (`2026-11-30`)** | [digitalocean.com/pricing/droplets](https://www.digitalocean.com/pricing/droplets) | [aws.amazon.com/lightsail/pricing](https://aws.amazon.com/lightsail/pricing/) | [vultr.com/pricing](https://www.vultr.com/pricing/) |
| **Unit Monthly Rate (`USD/node/mo`)** | `USD $24.00` (`80 GB`, `4 TB`) | `USD $24.00` (`80 GB`, `4 TB`) | `USD $20.00` (`80 GB`, `3 TB`) |
| **Monthly Cost (`2` Nodes in `COP`)** | `$192,000` (`USD $48`) | `$192,000` (`USD $48`) | `$160,000` (`USD $40`) |
| **12-Month OPEX (`COP ex-VAT`)** | **`$2,304,000`** | `$2,304,000` | `$1,920,000` |
| **36-Month OPEX (`COP ex-VAT`)** | `$6,912,000` | `$6,912,000` | `$5,760,000` |
| **One-Time VPC Setup & Hardening** | `$400,000` (`5 h`) | `$600,000` (`7.5 h`) | `$500,000` (`6.25 h`) |
| **TOTAL 36-MONTH TCO (`COP ex-VAT`)** | **`$7,312,000`** *(Winner)* | **`$7,512,000`** *(Runner-up)* | `$6,260,000` *(3rd)* |

- **Weighted Matrix Score (`5` criteria = `100 %`):** **DigitalOcean `4.50`** (`Winner`) vs. **AWS Lightsail `4.24`** (`Runner-up`) vs. **Vultr `4.02`** (`3rd`, lower `3 TB` transfer allowance and lower support/tooling rating).

---

## 3. Category 2: External Encrypted `AES-256` S3 Storage `[N6]` (`3` Real Alternatives)

| Line Item (`200 GB` + `50 GB/mo` drills) | Backblaze B2 | Cloudflare R2 | AWS S3 Standard |
|---|---:|---:|---:|
| **Official Pricing Source (`2026-11-30`)** | [backblaze.com/cloud-storage/pricing](https://www.backblaze.com/cloud-storage/pricing) | [developers.cloudflare.com/r2/pricing](https://developers.cloudflare.com/r2/pricing/) | [aws.amazon.com/s3/pricing](https://aws.amazon.com/s3/pricing/) |
| **Storage Rate (`USD/GB/mo`)** | `USD $0.00695` (`3x` free egress) | `USD $0.015` (`10 GB` free, `$0` egress) | `USD $0.023` (`+ USD $1.40` API/KMS) |
| **Monthly Cost (`200 GB` in `COP`)** | `$5,560` (`USD $1.39`) | `$11,400` (`USD $2.85`) | `$24,000` (`USD $6.00`) |
| **12-Month / 36-Month OPEX (`COP`)** | `$66,720` / `$200,160` | `$136,800` / `$410,400` | `$288,000` / `$864,000` |
| **Initial `AES-256`/Cron Setup (`COP`)** | `$240,000` | `$240,000` | `$360,000` |
| **TOTAL 36-MONTH TCO (`COP ex-VAT`)** | **`$440,160`** *(Winner)* | **`$650,400`** *(Runner-up)* | `$1,224,000` *(3rd)* |

- **Weighted Matrix Score (`5` criteria = `100 %`):** **Backblaze B2 `4.65`** (`Winner`) vs. **Cloudflare R2 `4.47`** (`Runner-up`) vs. **AWS S3 Standard `4.05`** (`3rd`, nearly 3x TCO without Object Lock advantage over B2).

---

## 4. Supporting Edge/Monitoring Quotes & Final Recommendation

- **`[N3]` Domain + Cloudflare Free DNS/CDN (`TLS 1.3`):** `$60,000 COP/yr` (`USD $15/yr`).
- **`[N7]` UptimeRobot Solo (Annual Plan, `60 s` checks):** `USD $12/mo` = **`$576,000 COP/yr`** ([uptimerobot.com/pricing](https://uptimerobot.com/pricing/), consulted `2026-11-30`).
- **Combined 36-Month Savings (Cat. 1 + Cat. 2):** **DigitalOcean + Backblaze B2** (`$7,752,160 COP`) saves **`$410,240 COP`** over the runner-up pair (**AWS Lightsail + Cloudflare R2** at `$8,162,400 COP`).
