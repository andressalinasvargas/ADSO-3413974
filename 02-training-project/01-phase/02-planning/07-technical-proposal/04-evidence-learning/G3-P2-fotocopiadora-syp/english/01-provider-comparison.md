# B1 · Weighted Comparative Provider Analysis — Fotocopiadora SyP (`v1.1`)

> **Versión en español:** [../01-comparativo-proveedores.md](../01-comparativo-proveedores.md)  
> **Live-Formula Workbook:** [`01-comparativo-proveedores.xlsx`](../01-comparativo-proveedores.xlsx) (`4` sheets) · **Public Prices Checked:** `2026-11-30` (`v1.1` `300 GB` update `2026-12-01`) · **`TRM = $4,000 COP/USD`**.

---

## 1. Category 1: App `[N4]` & Private DB `[N5]` Linux VPS (`3` Real Alternatives)

- **DigitalOcean Basic Droplets** (`Winner`, score `4.50`): `2 × USD $24/mo` = `$2,304,000 COP/yr` + `$400,000` setup → **36m TCO = `$7,312,000 COP`**.
- **AWS Lightsail Linux** (`Runner-up`, score `4.24`): `2 × USD $24/mo` + `$600,000` setup → **36m TCO = `$7,512,000 COP`**.
- **Vultr Cloud Compute** (`3rd`, score `4.02`): `2 × USD $20/mo` (`3 TB` cap) + `$500,000` setup → **36m TCO = `$6,260,000 COP`**.

---

## 2. Category 2: External `AES-256` S3 Storage `[N6]` (`300 GB` `v1.1` per `SUG-01`)

| Line Item (`300 GB` + `50 GB/mo` restore drills) | Backblaze B2 | Cloudflare R2 | AWS S3 Standard |
|---|---:|---:|---:|
| **Official Source (`2026-11-30`)** | [backblaze.com/cloud-storage/pricing](https://www.backblaze.com/cloud-storage/pricing) | [developers.cloudflare.com/r2/pricing](https://developers.cloudflare.com/r2/pricing/) | [aws.amazon.com/s3/pricing](https://aws.amazon.com/s3/pricing/) |
| **Monthly Cost (`300 GB` in `COP`)** | **`$8,340`** (`USD $2.085`) | `$17,400` (`USD $4.35`) | `$33,200` (`USD $8.30`) |
| **12-Month / 36-Month OPEX (`COP`)** | **`$100,080`** / `$300,240` | `$208,800` / `$626,400` | `$398,400` / `$1,195,200` |
| **Setup (`AES-256`/cron) + 36m TCO (`COP`)** | **`$540,240`** *(Winner, `4.65`)* | **`$866,400`** *(Runner-up, `4.47`)* | `$1,555,200` *(3rd, `4.05`)* |

- **Combined 36m Savings (`v1.1`):** **DigitalOcean + Backblaze B2 (`$7,852,240`)** saves **`$526,160 COP`** vs. **AWS Lightsail + Cloudflare R2 (`$8,378,400`)**. Edge `[N3]` (`$60,000/yr`) and UptimeRobot Solo `[N7]` (`$576,000/yr`) complete cloud provisioning.
