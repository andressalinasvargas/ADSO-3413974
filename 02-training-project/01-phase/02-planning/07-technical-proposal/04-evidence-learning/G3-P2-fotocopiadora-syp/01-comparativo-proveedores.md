# B1 · Análisis Comparativo Ponderado de Proveedores — Fotocopiadora SyP (`v1.1`)

> **English version:** [english/01-provider-comparison.md](english/01-provider-comparison.md)  
> **Libro de cálculo con fórmulas vivas:** [`01-comparativo-proveedores.xlsx`](01-comparativo-proveedores.xlsx) (`4` hojas: `1_Parametros`, `2_Cat1_VPS_BD`, `3_Cat2_Respaldo_S3`, `4_Resumen_TCO_36m`).  
> **Fecha de consulta pública de precios:** `2026-11-30` (`ajuste v1.1` aplicado `2026-12-01` por `SUG-01` del Acta `B5`) · **TRM fija (`Anexo D`):** `$4.000 COP/USD` · **Variante:** **Variante B** (`120` usuarios, `30` concurrentes, `2` sedes en Neiva, `99,5 %` disponibilidad).

---

## 1. Normalización de requerimientos técnicos desde `A2` (`G3-P1` `v1.1`)

1. **Categoría 1 — Infraestructura VPS Linux para Servidor API (`[N4]`) y BD Privada (`[N5]`):** `2` instancias independientes (`2 vCPU`, `4 GB RAM`, `80 GB SSD/NVMe`, IPv4 dedicado, red privada `VPC`, transferencia `>= 3 TB/mes`), más alistamiento inicial. *(Inalterada respecto a `v1.0` tras rechazo técnico de `SUG-05`).*
2. **Categoría 2 — Almacenamiento Externo S3 Cifrado `AES-256` para Respaldos (`[N6]`):** Normalizado a **`300 GB`** mensuales (ajustado desde `200 GB` en `v1.0` por acuerdo **`SUG-01`** de `RPO <= 12 h` con `2` copias/día a las `02:00` y `14:00 COT`) + `50 GB/mes` egreso de pruebas (`POL-DIS-02`).

---

## 2. Categoría 1: Infraestructura VPS App `[N4]` + BD Privada `[N5]` (`3` alternativas reales)

### 2.1 Evidencia de precios públicos consultados (`2026-11-30`) y TCO a `36` meses

| Concepto (normalizado a `2` nodos `2 vCPU / 4 GB`) | DigitalOcean Basic Droplets | AWS Lightsail Linux | Vultr Cloud Compute |
|---|---:|---:|---:|
| **Fuente oficial y fecha de consulta** | [digitalocean.com/pricing/droplets](https://www.digitalocean.com/pricing/droplets) (`2026-11-30`) | [aws.amazon.com/lightsail/pricing](https://aws.amazon.com/lightsail/pricing/) (`2026-11-30`) | [vultr.com/pricing](https://www.vultr.com/pricing/) (`2026-11-30`) |
| **Precio unitario por nodo (`USD/mes`)** | `USD $24,00` (`80 GB SSD`, `4 TB`) | `USD $24,00` (`80 GB SSD`, `4 TB`) | `USD $20,00` (`80 GB SSD`, `3 TB`) |
| **Costo mensual `2` nodos (`[N4]` + `[N5]`) (`COP`)** | `$192.000` (`USD $48`) | `$192.000` (`USD $48`) | `$160.000` (`USD $40`) |
| **Operación `12` meses (`COP sin IVA`)** | **`$2.304.000`** | `$2.304.000` | `$1.920.000` |
| **Operación `36` meses (`COP sin IVA`)** | `$6.912.000` | `$6.912.000` | `$5.760.000` |
| **Alistamiento VPC privada y endurecimiento (único)** | `$400.000` (`5 h`) | `$600.000` (`7,5 h` peering) | `$500.000` (`6,25 h`) |
| **TCO TOTAL `36` MESES (`COP sin IVA`)** | **`$7.312.000`** *(Ganadora)* | **`$7.512.000`** *(2.º / Mejor descartada)* | `$6.260.000` *(3.º)* |

### 2.2 Matriz ponderada Categoría 1 (pesos suman `100 %`, escala `1,0`–`5,0`)

| Criterio objetivo | Peso | DigitalOcean | AWS Lightsail | Vultr | Justificación breve de puntaje |
|---|---:|---:|---:|---:|---|
| Cumplimiento técnico (`2 vCPU/4 GB/80 GB`, VPC privada) | `25 %` | `4,8` \| `1,200` | `4,5` \| `1,125` | `4,3` \| `1,075` | DO incluye `4 TB` y Cloud Firewalls nativos por VPC sin peering complejo. |
| Costo Total de Propiedad (TCO) a `36` meses | `25 %` | `4,3` \| `1,075` | `4,1` \| `1,025` | `4,8` \| `1,200` | Vultr es más barato (`$6,26M`), pero con `25 %` menos transferencia (`3 TB`). |
| SLA publicado (`99,99 %` DO/AWS) y latencia Colombia | `20 %` | `4,6` \| `0,920` | `4,5` \| `0,900` | `4,0` \| `0,800` | DO/AWS US-East/Miami garantizan `<= 75–95 ms` y SLA `99,99 %`. |
| Facilidad operativa y automatización Docker/CI | `15 %` | `4,6` \| `0,690` | `4,1` \| `0,615` | `3,3` \| `0,495` | CLI/API simple y snapshots automatizados en DO. |
| Soporte, facturación predecible y portabilidad | `15 %` | `4,1` \| `0,615` | `3,8` \| `0,570` | `3,0` \| `0,450` | Tarifa plana sin cobros ocultos intra-VPC. |
| **TOTAL PONDERADO** | **`100 %`** | **`4,50`** *(Recomendada)* | **`4,24`** *(2.º puesto)* | `4,02` *(3.º)* | **Ventaja vs. 2.º puesto:** `+0,265` puntos y `-$200.000` TCO. |

---

## 3. Categoría 2: Respaldo Externo S3 Cifrado `AES-256` `[N6]` (`300 GB` `v1.1`, `3` alternativas reales)

### 3.1 Evidencia de precios públicos (`2026-11-30`) y TCO a `36` meses normalizado a `300 GB` (`SUG-01`)

| Concepto (normalizado a `300 GB` + `50 GB/m` pruebas) | Backblaze B2 | Cloudflare R2 | AWS S3 Standard |
|---|---:|---:|---:|
| **Fuente oficial y fecha de consulta** | [backblaze.com/cloud-storage/pricing](https://www.backblaze.com/cloud-storage/pricing) (`2026-11-30`) | [developers.cloudflare.com/r2/pricing](https://developers.cloudflare.com/r2/pricing/) (`2026-11-30`) | [aws.amazon.com/s3/pricing](https://aws.amazon.com/s3/pricing/) (`2026-11-30`) |
| **Tarifa almacenamiento (`USD/GB/mes`)** | `USD $0,00695` *(egreso `3×` gratis)* | `USD $0,015` *(10 GB/m gratis, egreso `$0`)* | `USD $0,023` *(+ API/KMS `USD $1,40/m`)* |
| **Costo mensual `300 GB` (`COP`)** | **`$8.340`** (`USD $2,085`) | `$17.400` (`USD $4,35`) | `$33.200` (`USD $8,30`) |
| **Operación `12` meses (`COP sin IVA`)** | **`$100.080`** | `$208.800` | `$398.400` |
| **Operación `36` meses (`COP sin IVA`)** | `$300.240` | `$626.400` | `$1.195.200` |
| **Configuración inicial `AES-256`, lifecycle y cron (único)** | `$240.000` | `$240.000` | `$360.000` |
| **TCO TOTAL `36` MESES (`COP sin IVA`)** | **`$540.240`** *(Ganadora)* | **`$866.400`** *(2.º / Mejor descartada)* | `$1.555.200` *(3.º)* |

### 3.2 Matriz ponderada Categoría 2 (pesos suman `100 %`, escala `1,0`–`5,0`)

| Criterio objetivo | Peso | Backblaze B2 | Cloudflare R2 | AWS S3 | Justificación breve de puntaje |
|---|---:|---:|---:|---:|---|
| TCO `36` meses y costo de egreso en pruebas restore | `30 %` | `5,0` \| `1,500` | `4,7` \| `1,410` | `3,0` \| `0,900` | Con `300 GB` (`RPO <= 12 h`), B2 cuesta menos de la mitad que R2 y cubre `50 GB/m` gratis en su política `3×`. |
| API S3 compatible, cifrado `AES-256` e inmutabilidad Object Lock | `25 %` | `4,6` \| `1,150` | `4,2` \| `1,050` | `5,0` \| `1,250` | B2 y S3 ofrecen Object Lock nativo para proteger los `2` volcados diarios contra ransomware. |
| Durabilidad (`11` nueves) y disponibilidad | `20 %` | `4,5` \| `0,900` | `4,5` \| `0,900` | `5,0` \| `1,000` | Durabilidad empresarial equivalente. |
| Simplicidad integración `pg_dump` / `rclone` en `[N5]` | `15 %` | `4,5` \| `0,675` | `4,5` \| `0,675` | `4,0` \| `0,600` | Llaves directas S3 sin gestión compleja de KMS/IAM. |
| Claridad contractual sin cargos ocultos | `10 %` | `4,2` \| `0,420` | `4,3` \| `0,430` | `3,0` \| `0,300` | Tarifa predecible por GB. |
| **TOTAL PONDERADO** | **`100 %`** | **`4,65`** *(Recomendada)* | **`4,47`** *(2.º puesto)* | `4,05` *(3.º)* | **Ahorro `36m` vs. R2 (`300 GB`):** **`$326.160 COP`**. |

---

## 4. Servicios complementarios (`[N3]`, `[N7]`) y conclusión final `v1.1`

- **`[N3]` Dominio + Borde DNS/Proxy `TLS 1.3`:** `$60.000 COP/año` (`USD $15/año` + Cloudflare Free DNS/SSL).
- **`[N7]` Monitoreo externo (`60 s`):** **UptimeRobot Solo** ([uptimerobot.com/pricing](https://uptimerobot.com/pricing/), `2026-11-30`), **`USD $12/mes`** = **`$576.000 COP/año`** / `$1.728.000` en `36` meses.
- **TCO combinado de las `2` categorías comparadas (`v1.1` `300 GB`):** **DigitalOcean + Backblaze B2 (`$7.852.240 COP`)** ahorra **`$526.160 COP` en `36` meses** frente a la segunda mejor combinación (**AWS Lightsail + Cloudflare R2** = `$8.378.400 COP`).
