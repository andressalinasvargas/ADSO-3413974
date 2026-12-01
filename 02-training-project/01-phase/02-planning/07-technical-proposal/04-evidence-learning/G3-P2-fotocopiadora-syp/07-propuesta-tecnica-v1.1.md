# B7 · Propuesta Técnica y Económica Ajustada `v1.1` — Fotocopiadora SyP

> **English version:** [english/07-technical-proposal-v1.1.md](english/07-technical-proposal-v1.1.md)  
> **Código de documento:** `PROP-SYP-2026-v1.1` · **Fecha de emisión:** `2026-12-01` · **Sustituye a:** [`03-propuesta-tecnica-v1.0.md`](03-propuesta-tecnica-v1.0.md) (`v1.0` del `2026-11-30`) conforme al Acta [`05-acta-validacion.md`](05-acta-validacion.md) (`ACT-VAL-SYP-2026-01`).  
> **Autor / Proponente:** `@andressalinasvargas` · **Variante aplicada:** **Variante B** (`120` usuarios totales, `30` concurrentes, `2` sedes en Neiva, `99,5 %` disponibilidad, tope Año 1 `$70.000.000 COP`).

---

## 0. Control de cambios y tabla de parámetros técnicos ajustados (`v1.0 → v1.1`)

### 0.1 Control de versiones del documento

| Versión | Fecha | Descripción resumida del cambio | Documento origen / validación | Responsable |
|---|---|---|---|---|
| `v1.0` | `2026-11-30` | Emisión inicial completa (`12` secciones, `439 h` PERT, `200 GB` S3, `RPO <= 24 h`, `P1 <= 30 min`, Año 1 `$64.696.408`). | Presentación `B4` / Línea base `B3` | `@andressalinasvargas` |
| **`v1.1`** | **`2026-12-01`** | Incorporación oficial de acuerdos `SUG-01`–`SUG-04` y rechazo técnico argumentado de `SUG-05`: `RPO <= 12 h`, S3 `300 GB`, `P1 <= 20 min` (`7 h/m`), filtro/CSV de contadores por sede (`443 h`), pago dividido `20/10/30/25/15`, Año 1 **`$66.003.112`**. | Acta [`05-acta-validacion.md`](05-acta-validacion.md) confirmada por `@Kevin81A` | `@andressalinasvargas` |

### 0.2 Parámetros técnicos y comerciales modificados (`v1.0 → v1.1`)

| Parámetro / Requisito (`Acta B5`) | Antes (`v1.0`) | Después (`v1.1`) | Motivo de negociación | Impacto cuantificado en costo (`COP`) | Impacto en plazo y riesgo |
|---|---|---|---|---|---|
| **`RPO` (`ANS-03`) y cuota S3 `[N6]` (`SUG-01`)** | `<= 24 h` (`1` copia/d) · `200 GB` (`$66.720/a`) | **`<= 12 h` (`02:00` y `14:00 COT`) · `300 GB` (`$100.080/a`)** | Evitar pérdida de >media jornada en `2` sedes Neiva | `+$33.360/año` S3 (`+$100.080` en `36 m`); `-$140.000` contingencia `R-03` | `0` sem. · Riesgo `R-03` baja de `15 %` a `10 %` |
| **Respuesta crítica `P1` (`ANS-04`) y soporte (`SUG-02`)** | `<= 30 min` · `6 h/mes` (`$4.680.000/a`) | **`<= 20 min` · `7 h/mes` (`$5.460.000/a`)** | Reducir ventana ante caída en pico sin rebasar tope | `+$780.000/año` soporte (`+$2.340.000` en `36 m`) | `0` sem. (`RTO <= 2 h` sostenido) |
| **Exportación `CSV` contadores por sede (`SUG-04`)** | `E-08 = 43 h` (total `439 h` PERT) | **`E-08 = 47 h` (total `443 h` PERT)** + filtro/CSV | Agilizar facturación de renta en las `2` sedes | `+$260.000` costo directo único (`4 h × $65.000`) | `0` sem. en ruta crítica (`12,0` sem.; `T08` usa `0,1` de `1,5` sem. holgura) |
| **Esquema de desembolsos Año 1 (`SUG-03`)** | `4` hitos: `30 / 30 / 25 / 15 %` | **`5` hitos: `20 % (H1) / 10 % (T02) / 30 % (H2) / 25 % (H3) / 15 % (H5)`** | Mitigar riesgo financiero inicial del cliente | `$0` en total oferta (`$66.003.112` distribuidos en 5 hitos) | `0` sem. · Agrega revisión en Sem. `3,0` |
| **Separación física `[N4]` / `[N5]` (`SUG-05`)** | `2` VPS separados (`$2.304.000/año`) | **Mantenido sin cambio** *(sugerencia rechazada)* | Preservar aislamiento `TCP 5432` y latencia `p95 <= 1,5 s` | `$0` delta vs `v1.0` | Previene riesgo crítico de disponibilidad e inseguridad |
| **Consolidado financiero (`IVA 19 %` incluido)** | Año 1 `$64.696.408` · 36m `$89.201.224` | **Año 1 `$66.003.112` · 36m `$92.785.336`** | Integración de `SUG-01`–`SUG-04` en `A6` y `B2` | **`+$1.306.704`** Año 1 · **`+$3.584.112`** en `36 m` | **Cumple tope `$70M`** (`$3.996.888` holgura) |

---

## 1. Resumen ejecutivo (`v1.1`)

La propuesta técnica y económica ajustada **`PROP-SYP-2026-v1.1`** formaliza la arquitectura, desarrollo, aseguramiento de calidad, despliegue productivo en nube, cesión patrimonial y soporte operativo de **Fotocopiadora SyP** para sus **`2` sedes en Neiva** bajo **Variante B (`120` usuarios totales, `30` concurrentes)**. Tras la sesión de validación del `2026-12-01` (`ACT-VAL-SYP-2026-01`), se fortalece la continuidad operativa (`RPO <= 12 h` con `300 GB` en `S3`), la respuesta ante incidentes críticos (`P1 <= 20 min`) y el reporte gerencial de contadores por sede, conservando un sólido aislamiento de seguridad (`[N4]`/`[N5]` separados):

- **Plazo total (`EDT` con ruta crítica calculada):** **`12,0` semanas** (`12` tareas, `5` hitos).
- **Inversión total Año 1 al cliente (`IVA 19 %` incluido):** **`$66.003.112 COP`** (**cumple** con `$3.996.888 COP` de holgura bajo tope `$70.000.000 COP`).
- **Operación y soporte Años 2 y 3 (IVA incluido):** **`$13.391.112 COP / año`** (`$1.115.926 COP / mes`).
- **TCO total al cliente a `36` meses (IVA incluido):** **`$92.785.336 COP`**.

---

## 2. Entendimiento de la necesidad y objetivos ajustados

Se mantienen los objetivos comerciales (`RF-01`–`RF-06`), de servicio técnico y contadores (`RF-08`–`RF-10`) y cumplimiento normativo (`Ley 1581/2012 + Dec. 1074/2015`, `Ley 1480/2011`, `Ley 527/1999`, `Ley 23/1982`), sumando explícitamente bajo `SUG-04` la exportación consolidada y sanitizada (`ExportadorCsvSeguro`) de contadores mensuales filtrada por cada sede en Neiva.

---

## 3. Alcance del proyecto `v1.1` (inclusiones, exclusiones y supuestos)

| Dimensión | Detalle contractual `v1.1` |
|---|---|
| **Inclusiones** | `9` routers `FastAPI` + núcleo Hexagonal (`24` OO, **Comando** + **Fábrica Abstracta**); frontend `PWA` y panel `2` sedes (`WCAG 2.2 AA`) con **exportación `CSV` filtrada por sede de contadores (`+4 h`)**; `PostgreSQL 16` (`12` tablas `3FN`); infraestructura `[N3]`–`[N7]` con **`2` backups diarios (`02:00`/`14:00 COT`, `300 GB` en `Backblaze B2`)** y alertas redundantes `P1 <= 20 min`; pruebas (`pytest`, `httpx`, `Playwright`, `node --check`); capacitación (`12 h`), manuales (`8 h`), registro DNDA y `12` meses de soporte (`7 h/mes`). |
| **Exclusiones explícitas** | Equipos cliente (`[N1]`, `$0`) y estaciones administrativas Neiva (`[N2]`, `$0`); ofimática/antivirus; comisiones de pasarela; integraciones ERP externas no definidas en `G1-P1`; unificación de `[N4]`/`[N5]` en un solo servidor (`SUG-05` rechazada). |
| **Supuestos clave** | Catálogo inicial entregado en Semana 2; credenciales DNS/pasarela provistas oportunamente; `TRM = $4.000 COP/USD` de referencia comparable (`Anexo D`). |

---

## 4. Solución propuesta y arquitectura de despliegue (`7` nodos `[N1]`–`[N7]`)

Se ratifica la **Arquitectura Hexagonal** y la topología de `7` nodos trazable `1:1` a `B2`, rechazando `SUG-05` para preservar el aislamiento privado de datos personales en `[N5]`:

![Diagrama de arquitectura de despliegue productiva de 7 nodos](./03-diagrama-arquitectura-despliegue-g3.svg)

| Nodo | Componente | Configuración aprobada `v1.1` | Partida `B2` |
|---|---|---|---|
| `[N1]` | Navegador Cliente PWA | Portal web `WCAG 2.2 AA` + carrito `localStorage` en dispositivos propios | **`EXCLUIDO ($0)`** |
| `[N2]` | Estación Administrador (`2` sedes) | Panel web con filtro por sede y `ExportadorCsvSeguro` de contadores (`SUG-04`) | **`EXCLUIDO ($0)`** |
| `[N3]` | Borde DNS + Proxy `TLS 1.3` | Dominio `.com`/`.com.co` + Cloudflare CDN/SSL `TLS 1.3` + `CSP`/`HSTS` | `4.1` (`$60.000/año`) |
| `[N4]` | Servidor Aplicación API (`Docker`) | Droplet DigitalOcean dedicado (`2 vCPU / 4 GB / 80 GB SSD / 4 TB`) | `3.3` (`$1.152.000/año`) + `Cat. 1` |
| `[N5]` | Servidor Base de Datos (Privado) | Droplet DigitalOcean privado (`PostgreSQL 16`, `TCP 5432` cerrado a Internet) | `3.4` (`$1.152.000/año`) + `1.2` |
| `[N6]` | Respaldos Externos S3 Cifrados | **Backblaze B2 `300 GB` (`AES-256`, `2` volcados/día `02:00`/`14:00 COT`, `RPO <= 12 h`)** | `4.2` (**`$100.080/año`**) |
| `[N7]` | Monitoreo Externo y Alertas ANS | UptimeRobot Solo (`60 s`) + canal redundante SMS/webhook **`P1 <= 20 min`** | `4.3` (`$576.000/año`) |

---

## 5. Especificaciones técnicas, normatividad y licenciamiento (`G3-P1` `v1.1`)

Propaga las fichas actualizadas [`02-fichas-tecnicas-aplicacion.md`](../G3-P1-fotocopiadora-syp/02-fichas-tecnicas-aplicacion.md) (`FT-SYP-001` y `FT-SYP-002` `v1.1`), [`04-dimensionamiento-licencias.md`](../G3-P1-fotocopiadora-syp/04-dimensionamiento-licencias.md) (`300 GB` en `[N6]`), [`05-condiciones-tecnicas.md`](../G3-P1-fotocopiadora-syp/05-condiciones-tecnicas.md) (`RPO <= 12 h`, `P1 <= 20 min`) y [`06-estimacion-economica.xlsx`](../G3-P1-fotocopiadora-syp/06-estimacion-economica.xlsx) (`443 h` PERT = `$30.800.000`).

---

## 6. Metodología, EDT ajustada (`12` tareas) y Ruta Crítica (`12,0` semanas)

Se conserva la ruta crítica en **`12,0` semanas** (`T01 → T02 → T04 → T05 → T06 → T09 → T10 → T11 → T12`); `T08` absorbe el desarrollo de `SUG-04` (`+4 h`) dentro de su holgura disponible (`1,5 → 1,4` sem.):

| ID | Tarea EDT (`v1.1`) | Dur. (sem) | Predecesoras | `ES` | `EF` | `LS` | `LF` | Holgura | ¿Crítica? | Hito |
|---|---|---:|---|---:|---:|---:|---:|---:|---|---|
| `T01` | Acta inicio, validación catálogo SyP y ajuste arquitectura Hexagonal | `1,5` | — | `0,0` | `1,5` | `0,0` | `1,5` | `0,0` | **SÍ** | `H1` *(20 %)* |
| `T02` | Implementación y **validación en vivo BD `PostgreSQL 16`** (`12` tablas `3FN`) | `1,5` | `T01` | `1,5` | `3,0` | `1,5` | `3,0` | `0,0` | **SÍ** | `H1B` *(10 %)* |
| `T03` | Contratos de encargo (`Ley 1581`) y trámite DNDA | `1,5` | `T01` | `1,5` | `3,0` | `8,0` | `9,5` | `6,5` | No | — |
| `T04` | Núcleo Identidad, RBAC y API Catálogo/Compatibilidad | `1,5` | `T02` | `3,0` | `4,5` | `3,0` | `4,5` | `0,0` | **SÍ** | — |
| `T05` | Backend Pedidos y Cotizaciones (**Comando** + **Fábrica Abstracta**) | `1,5` | `T04` | `4,5` | `6,0` | `4,5` | `6,0` | `0,0` | **SÍ** | `H2` *(30 %)* |
| `T06` | Backend Servicio Técnico, Contadores únicos y **API filtro/CSV por sede (`SUG-04`)** | `2,0` | `T05` | `6,0` | `8,0` | `6,0` | `8,0` | `0,0` | **SÍ** | — |
| `T07` | IaaS `[N4]`/`[N5]`, TLS `[N3]`, **B2 `300 GB` (`02:00`/`14:00 COT`)**, Alertas `P1 <= 20 min` | `1,5` | `T04` | `4,5` | `6,0` | `6,5` | `8,0` | `2,0` | No | — |
| `T08` | Frontend PWA + Panel `2` sedes con **exportación CSV contadores (`+4 h`)** | `2,1` | `T05` | `6,0` | `8,1` | `7,4` | `9,5` | `1,4` | No | — |
| `T09` | Integración E2E, staging Docker y prueba restore S3 (`POL-DIS-02`) | `1,5` | `T06, T07` | `8,0` | `9,5` | `8,0` | `9,5` | `0,0` | **SÍ** | `H3` *(25 %)* |
| `T10` | QA integral (`pytest`, `httpx`, `Playwright`, carga `30` conc., `axe-core`) | `1,5` | `T03, T08, T09` | `9,5` | `11,0` | `9,5` | `11,0` | `0,0` | **SÍ** | — |
| `T11` | Paso a producción `[N3]`, capacitación `2` sedes (`12 h`) y manuales (`8 h`) | `0,5` | `T10` | `11,0` | `11,5` | `11,0` | `11,5` | `0,0` | **SÍ** | `H4` |
| `T12` | Marcha blanca, cierre documental y firma de acta final | `0,5` | `T11` | `11,5` | `12,0` | `11,5` | `12,0` | `0,0` | **SÍ** | `H5` *(15 %)* |

---

## 7. Equipo asignado y dedicación ajustada (`443 h` PERT + capacitación/soporte)

- **`ARQ`:** `31 h` (`$85.000/h`) · **`DBOPS`:** `72 h` (`$75.000/h`) · **`BACK`:** `182 h` (`$70.000/h`) · **`FRONT`:** **`109 h`** (`62 + 47 h` por `SUG-04`, `$65.000/h`) · **`QA`:** `49 h` (`$60.000/h`) + `8 h` manuales · **Capacitación y Soporte ANS (`SUG-02`):** `12 h` capacitación + **`7 h/mes × 12` (`84 h/año`)** soporte (`$65.000/h`).

---

## 8. Costos consolidados `v1.1` y plan de pagos acordado (`SUG-03`)

| Concepto financiero (`02-presupuesto-software-hardware.xlsx` `v1.1`) | Año 1 (`COP`) | Año 2 (`COP`) | Año 3 (`COP`) | Total `36m` (`COP`) |
|---|---:|---:|---:|---:|
| `Cat. 1–6` Subtotal Base (Talento `443 h`, DNDA, VPS `[N4]`/`[N5]`, Nube `300 GB` `[N6]`, Soporte `7 h/m`, Indirectos) | **`$44.060.080`** | `$8.800.080` | `$8.800.080` | **`$61.660.240`** |
| `Cat. 7` Contingencia (`SUMA(P × I)` con `R-03` reducido al `10 %` = `7,00 %` Año 1) | **`$3.085.000`** | `$765.000` | `$765.000` | **`$4.615.000`** |
| **Costo Total del Proyecto (sin IVA)** | **`$47.145.080`** | `$9.565.080` | `$9.565.080` | **`$66.275.240`** |
| **Precio Venta Neto (`Margen 15 % sobre precio = Costo/(1-0,15)`)** | **`$55.464.800`** | `$11.253.035` | `$11.253.035` | **`$77.970.870`** |
| **IVA `19 %` (aplicado al final sobre Precio Neto)** | **`$10.538.312`** | `$2.138.077` | `$2.138.077` | **`$14.814.466`** |
| **PRECIO TOTAL AL CLIENTE (`IVA 19 %` incluido)** | **`$66.003.112`** | **`$13.391.112`** | **`$13.391.112`** | **`$92.785.336`** |

### Plan de pagos acordado en `5` desembolsos (`SUG-03`, suma exacta = `$66.003.112 COP`)

1. **Pago 1A (`20 %` = `$13.200.622`):** Firma de contrato y aprobación Hito `H1` (Sem. `1,5`).
2. **Pago 1B (`10 %` = `$6.600.311`):** Entrega validada en vivo del esquema `PostgreSQL 16` (`T02`, Sem. `3,0`).
3. **Pago 2 (`30 %` = `$19.800.934`):** Aprobación Hito `H2` (Sem. `6,0` — backend transaccional completo).
4. **Pago 3 (`25 %` = `$16.500.778`):** Aprobación Hito `H3` (Sem. `9,5` — staging integrado + ensayo restore `12 h`).
5. **Pago 4 (`15 %` = `$9.900.467`):** Cierre Hito `H5` (Sem. `12,0` — producción, capacitación `2` sedes y registro DNDA).

---

## 9. Matriz cuantitativa de riesgos ajustada (`v1.1`: `$3.085.000 COP`)

| ID | Riesgo | Nodos | Prob. (`P`) | Impacto Año 1 (`I`) | Valor Esperado (`P × I`) | Años 2–3 | Ajuste `v1.1` / Acción de mitigación |
|---|---|---|---:|---:|---:|---:|---|
| `R-01` | Retraso entrega catálogo/precios SyP | `[N4],[N5]` | `30 %` | `$2.400.000` | `$720.000` | `$0` | Sin cambio (`T01` carga temprana Semana 2). |
| `R-02` | Ajustes menores en PDF o filtros | `[N4]` | `25 %` | `$3.200.000` | `$800.000` | `$0` | Sin cambio (`SUG-04` ya presupuestado aparte). |
| **`R-03`** | **Falla o pérdida en ensayo restore S3** | `[N5],[N6]` | **`10 %`** *(antes 15 %)* | `$2.800.000` | **`$280.000`** *(-$140k)* | `$0` | **Mitigado por `SUG-01` (`2` copias/día + `300 GB`).** |
| `R-04` | Incidente seguridad JWT / TLS | `[N3],[N4]` | `10 %` | `$4.500.000` | `$450.000` | `$450.000` | Mantenido por rechazo técnico de `SUG-05`. |
| `R-05` | Intermitencia pasarela / mensajería | `[N4]` | `20 %` | `$2.600.000` | `$520.000` | `$0` | Desacoplamiento **Comando** + **Fábrica Abstracta**. |
| `R-06` | Variación TRM USD | `[N3]`–`[N7]` | `35 %` | `$900.000` | `$315.000` | `$315.000` | Pago anual dominio/monitor + reserva `7,00 %`. |
| **TOTAL** | **Contingencia `v1.1`** | — | — | **`$16.400.000`** | **`$3.085.000`** | **`$765.000`** | **`7,00 %` del Subtotal Base Año 1 (`$44.060.080`)** |

---

## 10. Garantías y Acuerdos de Nivel de Servicio definitivos (`v1.1`)

- **Garantía técnica correctiva:** **`6` meses** sin costo sobre defectos atribuibles al código fuente.
- **Niveles ANS actualizados ([`06-contrato-tdr-ans.md`](06-contrato-tdr-ans.md) `v1.2`):**
  - `ANS-01`: Disponibilidad mensual `>= 99,5 %` (`<= 3,6 h/mes` caída).
  - `ANS-02`: Latencia `p95 <= 1,5 s` bajo `30` usuarios concurrentes.
  - **`ANS-03` (`SUG-01`):** **`RPO <= 12 h`** (`2` volcados diarios cifrados `AES-256` a las `02:00` y `14:00 COT`, `300 GB` Backblaze B2, retención `30` días).
  - **`ANS-04` (`SUG-02`):** Primera respuesta crítica **`P1 <= 20 min`** con alertas redundantes y **`RTO <= 2 h`**.

---

## 11. Condiciones comerciales, propiedad intelectual y confidencialidad

Se mantienen íntegras la cesión escrita de derechos patrimoniales y registro DNDA (`Ley 23/1982` + `Decisión 351/1993`), la figura de **encargado** (**transmisión** de datos bajo `Ley 1581/2012` y `Decreto 1074/2015` para `[N4]`–`[N7]`) y la cláusula completa de reversibilidad y salida sin vendor lock-in.

---

## 12. Vigencia de la oferta `v1.1` y anexos consolidados

- **Vigencia de la propuesta ajustada `v1.1`:** **`30` días calendario** desde el `2026-12-01` (hasta el `2026-12-31`).
- **Anexos consolidados (`G3-P1` + `G3-P2`):**
  - [`05-acta-validacion.md`](05-acta-validacion.md) · [`01-comparativo-proveedores.xlsx`](01-comparativo-proveedores.xlsx) · [`02-presupuesto-software-hardware.xlsx`](02-presupuesto-software-hardware.xlsx) · [`06-contrato-tdr-ans.md`](06-contrato-tdr-ans.md) · [`G3-P1/06-estimacion-economica.xlsx`](../G3-P1-fotocopiadora-syp/06-estimacion-economica.xlsx).
