# B1 · Análisis Comparativo Ponderado de Proveedores — Fotocopiadora SyP

> **English version:** [english/01-provider-comparison.md](english/01-provider-comparison.md)  
> **Libro de cálculo con fórmulas vivas:** [`01-comparativo-proveedores.xlsx`](01-comparativo-proveedores.xlsx) (`4` hojas: `1_Parametros`, `2_Cat1_VPS_BD`, `3_Cat2_Respaldo_S3`, `4_Resumen_TCO_36m`).  
> **Fecha de consulta pública de precios:** `2026-11-30` · **TRM fija (`Anexo D`):** `$4.000 COP/USD` · **Variante aplicada:** **Variante B** (`120` usuarios totales, `30` concurrentes, `2` sedes en Neiva, `99,5 %` disponibilidad).

---

## 1. Normalización de requerimientos técnicos desde `A2` (`G3-P1`)

Para comparar ofertas homogéneas sin sesgo de marca se normalizaron exactamente los requerimientos medibles de `FT-SYP-002`, `FT-SYP-003` y `FT-SYP-004`:

1. **Categoría 1 — Infraestructura VPS Linux para Servidor API (`[N4]`) y BD Privada (`[N5]`):** `2` instancias independientes (`2 vCPU`, `4 GB RAM`, `80 GB SSD/NVMe` o equivalente mínimo, IPv4 dedicado, red privada `VPC`, transferencia `>= 3 TB/mes`), incluyendo tarifa única de alistamiento/endurecimiento (`[N4]`–`[N5]`).
2. **Categoría 2 — Almacenamiento Externo S3 Cifrado `AES-256` para Respaldos (`[N6]`):** `200 GB` mensuales de almacenamiento persistente + `50 GB/mes` de egreso para pruebas mensuales de restauración (`POL-DIS-02`) + configuración inicial de cifrado y automatización (`pg_dump` + `rclone`).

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

| Criterio objetivo | Peso | DigitalOcean (Nota \| Pond.) | AWS Lightsail (Nota \| Pond.) | Vultr (Nota \| Pond.) | Justificación breve de puntaje |
|---|---:|---:|---:|---:|---|
| Cumplimiento técnico (`2 vCPU/4 GB/80 GB`, VPC privada) | `25 %` | `4,8` \| `1,200` | `4,5` \| `1,125` | `4,3` \| `1,075` | DO incluye `4 TB` transferencia y Cloud Firewalls nativos gratis por VPC sin configuración compleja de peering. |
| Costo Total de Propiedad (TCO) a `36` meses | `25 %` | `4,3` \| `1,075` | `4,1` \| `1,025` | `4,8` \| `1,200` | Vultr cuesta menos (`$6,26M`), pero ofrece `25 %` menos cuota de transferencia (`3 TB`) frente a DO/Lightsail (`4 TB`). |
| SLA publicado (`99,99 %` DO/AWS) y latencia Colombia | `20 %` | `4,6` \| `0,920` | `4,5` \| `0,900` | `4,0` \| `0,800` | DO/AWS en US-East/Miami mantienen RTT `<= 75 ms` hacia Colombia y SLA `99,99 %` explícito. |
| Facilidad operativa y automatización Docker/CI | `15 %` | `4,6` \| `0,690` | `4,1` \| `0,615` | `3,3` \| `0,495` | CLI/API limpia de DO y snapshots simples reducen horas de despliegue `[N4]`/`[N5]`. |
| Soporte, facturación predecible y portabilidad | `15 %` | `4,1` \| `0,615` | `3,8` \| `0,570` | `3,0` \| `0,450` | Facturación plana sin cobros sorpresa por tráfico intra-VPC y salida limpia Docker sin lock-in. |
| **TOTAL PONDERADO** | **`100 %`** | **`4,50`** *(Recomendada)* | **`4,24`** *(2.º puesto)* | `4,02` *(3.º puesto)* | **Diferencia vs. 2.º puesto:** `+0,265` puntos y `-$200.000` TCO frente a Lightsail. |

---

## 3. Categoría 2: Respaldo Externo S3 Cifrado `AES-256` `[N6]` (`3` alternativas reales)

### 3.1 Evidencia de precios públicos consultados (`2026-11-30`) y TCO a `36` meses

| Concepto (normalizado a `200 GB` + `50 GB/m` pruebas) | Backblaze B2 | Cloudflare R2 | AWS S3 Standard |
|---|---:|---:|---:|
| **Fuente oficial y fecha de consulta** | [backblaze.com/cloud-storage/pricing](https://www.backblaze.com/cloud-storage/pricing) (`2026-11-30`) | [developers.cloudflare.com/r2/pricing](https://developers.cloudflare.com/r2/pricing/) (`2026-11-30`) | [aws.amazon.com/s3/pricing](https://aws.amazon.com/s3/pricing/) (`2026-11-30`) |
| **Tarifa almacenamiento (`USD/GB/mes`)** | `USD $0,00695` *(egreso `3×` gratis)* | `USD $0,015` *(10 GB/m gratis, egreso `$0`)* | `USD $0,023` *(+ API/KMS `USD $1,40/m`)* |
| **Costo mensual `200 GB` (`COP`)** | `$5.560` (`USD $1,39`) | `$11.400` (`USD $2,85`) | `$24.000` (`USD $6,00`) |
| **Operación `12` meses (`COP sin IVA`)** | **`$66.720`** | `$136.800` | `$288.000` |
| **Operación `36` meses (`COP sin IVA`)** | `$200.160` | `$410.400` | `$864.000` |
| **Configuración inicial `AES-256`, lifecycle y cron (único)** | `$240.000` | `$240.000` | `$360.000` |
| **TCO TOTAL `36` MESES (`COP sin IVA`)** | **`$440.160`** *(Ganadora)* | **`$650.400`** *(2.º / Mejor descartada)* | `$1.224.000` *(3.º)* |

### 3.2 Matriz ponderada Categoría 2 (pesos suman `100 %`, escala `1,0`–`5,0`)

| Criterio objetivo | Peso | Backblaze B2 (Nota \| Pond.) | Cloudflare R2 (Nota \| Pond.) | AWS S3 (Nota \| Pond.) | Justificación breve de puntaje |
|---|---:|---:|---:|---:|---|
| TCO `36` meses y costo de egreso en pruebas restore | `30 %` | `5,0` \| `1,500` | `4,7` \| `1,410` | `3,0` \| `0,900` | B2 cuesta menos de la mitad que R2 y cubre `50 GB/m` gratis dentro de su política `3×`. |
| API S3 compatible, cifrado `AES-256` e inmutabilidad Object Lock | `25 %` | `4,6` \| `1,150` | `4,2` \| `1,050` | `5,0` \| `1,250` | B2 y S3 soportan Object Lock para defensa contra ransomware en backups nocturnos. |
| Durabilidad (`11` nueves) y disponibilidad | `20 %` | `4,5` \| `0,900` | `4,5` \| `0,900` | `5,0` \| `1,000` | Los tres ofrecen durabilidad empresarial probada. |
| Simplicidad integración `pg_dump` / `rclone` en `[N5]` | `15 %` | `4,5` \| `0,675` | `4,5` \| `0,675` | `4,0` \| `0,600` | Credenciales S3 directas en B2 sin complejidad de políticas KMS multi-cuenta. |
| Claridad contractual sin cargos ocultos | `10 %` | `4,2` \| `0,420` | `4,3` \| `0,430` | `3,0` \| `0,300` | Facturación simple por GB almacenado. |
| **TOTAL PONDERADO** | **`100 %`** | **`4,65`** *(Recomendada)* | **`4,47`** *(2.º puesto)* | `4,05` *(3.º puesto)* | **Ahorro 36m vs. R2:** **`$210.240 COP`**. |

---

## 4. Servicios complementarios cotizados (`[N3]` y `[N7]`) y recomendación final

- **`[N3]` Dominio + Borde DNS/Proxy `TLS 1.3`:** Dominio `.com`/`.com.co` (`USD $15/año` = `$60.000 COP/año`) + Cloudflare Free CDN/DNS con SSL Universal `TLS 1.3` (`$0`, consultado `2026-11-30`).
- **`[N7]` Monitoreo externo continuo (`60 s`):** **UptimeRobot Solo** ([uptimerobot.com/pricing](https://uptimerobot.com/pricing/), consultado `2026-11-30`), facturación anual **`USD $12/mes`** (`USD $144/año` = `$576.000 COP/año` / `$1.728.000 COP` en `36` meses).

### Conclusión ejecutiva y motivos de descarte

1. **Alternativa combinada recomendada:** **DigitalOcean Basic Droplets** (`[N4]`+`[N5]`, TCO `36m = $7.312.000`) + **Backblaze B2** (`[N6]`, TCO `36m = $440.160`) + Cloudflare Free/Dominio (`[N3]`) + UptimeRobot Solo (`[N7]`). TCO combinado de las `2` categorías comparadas = **`$7.752.160 COP`** frente a **`$8.162.400 COP`** de las mejores descartadas (**ahorro neto `36m` de `$410.240 COP`**).
2. **Por qué se descartan las demás:** **AWS Lightsail** iguala tarifa mensual pero encarece setup/VPC (`+$200.000` TCO) y tiene menor puntaje operativo (`4,24`); **Vultr** pierde puntaje en cuota de tráfico (`3 TB`), soporte y SLA (`4,02`); **Cloudflare R2** duplica el costo mensual por GB (`$11.400/m` vs `$5.560/m`); **AWS S3 Standard** casi triplica el TCO (`$1.224.000`) sin beneficio práctico para un volumen de `200 GB`.
