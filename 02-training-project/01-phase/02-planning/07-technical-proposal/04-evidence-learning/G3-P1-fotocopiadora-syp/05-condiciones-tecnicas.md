# A5 · Estimación de Condiciones Técnicas (Capacidad y Niveles de Servicio) — Fotocopiadora SyP

> **English version:** [english/05-technical-conditions.md](english/05-technical-conditions.md)  
> **Variante asignada:** **Variante B** (`U_tot = 120` usuarios totales, `U_conc = 30` concurrentes en pico, `S_sedes = 2` sedes Neiva, disponibilidad objetivo `99,5 %` mensual).  
> **Coherencia cruzada:** Cada parámetro cuantitativo coincide `1:1` con las fichas `FT-SYP-001`–`004` ([`02-fichas-tecnicas-aplicacion.md`](02-fichas-tecnicas-aplicacion.md)), [`04-dimensionamiento-licencias.md`](04-dimensionamiento-licencias.md) y `ANS-01`–`ANS-04` ([`06-contrato-tdr-ans.md`](../G3-P2-fotocopiadora-syp/06-contrato-tdr-ans.md)).

---

## 1. Parámetros técnicos de capacidad y servicio (`6` parámetros derivados con fórmula)

| # | Parámetro técnico (`A5`) | Fórmula explícita de cálculo desde Variante B | Resultado calculado (Variante B) | Trazabilidad a `A2` y `G3-P2` |
|---:|---|---|---:|---|
| **1** | **Usuarios totales y concurrencia pico (`U_tot` / `U_conc`)** | `U_tot = 114 clientes + 6 admins (3 por sede × 2 sedes) = 120` · `U_conc = 0,25 × 120 = 30` usuarios activos simultáneos; tasa pico estimada `RPS_pico = U_conc × 0,4 req/s = 12 RPS`. | **`120` totales / `30` concurrentes (`12 RPS`)** | `FT-SYP-001` (#1), `FT-SYP-003` (#1–#2), `A4` |
| **2** | **Almacenamiento inicial BD/media y crecimiento a `36` meses (`v1.1` `SUG-01`)** | Año 1: `BD base (0,5 GB) + registros (120 × 15 MB = 1,8 GB) + catálogo/PDFs (4,5 GB) + WAL/logs (13,2 GB) = 20 GB` útiles en `[N5]`; crecimiento anual `+35 %` (`27 GB` Año 2, `36,5 GB` Año 3; margen `×2` = `73 GB` <= **`80 GB SSD`**). Respaldos externos `2` volcados/día (`02:00` y `14:00 COT`) × `30` días + snapshots mensuales en `[N6]` = **`300 GB`** *(ampliado desde `200 GB` tras `B5`)*. | **`80 GB SSD` (`[N5]`) + `300 GB` S3 (`[N6]`)** | `FT-SYP-002` (#5–#6), `FT-SYP-004` (#2), `B1` |
| **3** | **Ancho de banda y tráfico mensual saliente** | `Trafico_mes = U_conc × 40 sesiones/mes × 25 páginas × 1,2 MB/página + descargas/API = 30 × 40 × 30 MB = 36 GB/mes` + egreso pruebas respaldo `50 GB/mes` (`POL-DIS-02`) = **`~86 GB/mes` reales** (holgura amplia frente a `4 TB = 4.000 GB` incluidos en `[N4]`; enlace crítico pico `>= 25 Mbps`). | **`86 GB/mes` uso (`4 TB/mes` cuota VPS / `>= 25 Mbps`)** | `FT-SYP-003` (#4), `B1` Cat. 1 |
| **4** | **Disponibilidad mensual operativa (`ANS-01`)** | `Horas_mes = 730 h` · `Indisponibilidad_max = 730 h × (1 - 0,995) = 3,65 h/mes` (`<= 3,6 h/mes` no programadas). | **`>= 99,5 %` mensual (`<= 3,6 h/mes` caída)** | `FT-SYP-002` (#1), `FT-SYP-003` (#6), `B6` `ANS-01` |
| **5** | **Tiempo de respuesta API y renderizado (`ANS-02`)** | Presupuesto de latencia `p95`: red CO→US (`95 ms`) + TLS/Proxy `[N3]` (`65 ms`) + FastAPI/validación `[N4]` (`280 ms`) + PostgreSQL `[N5]` (`160 ms`) = `600 ms` nominal; cota máxima `p95 <= 1,5 s` bajo `30` usuarios concurrentes (`12 RPS`). | **`<= 1,5 s` (`p95`) / `<= 600 ms` nominal** | `FT-SYP-001` (#2), `FT-SYP-003` (#5), `B6` `ANS-02` |
| **6** | **Continuidad operativa (`RPO` y `RTO` — `v1.1` tras `B5`)** | Doble volcado diario automático a `[N6]` cada `12 h` (**`02:00` y `14:00 COT`**, **`RPO <= 12 h`** por `SUG-01`); restauración integral medida = `80 min`, acotado en **`RTO <= 2 h`** y primera respuesta crítica **`P1 <= 20 min`** (`SUG-02`). | **`RPO <= 12 h` · `RTO <= 2 h` · `P1 <= 20 min`** | `FT-SYP-002` (#3–#4), `B6` `ANS-03` / `ANS-04` |

---

## 2. Reglas operativas derivadas para diseño, pruebas y presupuesto (`G3-P2`)

1. **Separación física `[N4]` / `[N5]`:** La variante B (`30` concurrentes y `2` sedes operativas) justifica separar el servidor web Docker (`[N4]`) del servidor privado PostgreSQL (`[N5]`, `TCP 5432` sin exposición pública), evitando contención de memoria durante la generación de reportes PDF/CSV o respaldos nocturnos (`02:00 COT`).
2. **Reserva de holgura de crecimiento (`v1.1`):** Asignar `80 GB SSD` en `[N4]`/`[N5]` y **`300 GB` en `[N6]`** absorbe los `2` cortes diarios de `RPO <= 12 h` y el crecimiento de `36` meses (`+35 %` anual) sin migración forzosa ni cambio de tarifa unitaria.
3. **Contingencia offline en sedes (`RNF-06`):** En caso de pérdida temporal de enlace en Neiva, `[N1]`/`[N2]` mantienen lectura del catálogo cacheado en `sw.js` y estado temporal del carrito en `localStorage` hasta restablecer conectividad con `[N3]`.
