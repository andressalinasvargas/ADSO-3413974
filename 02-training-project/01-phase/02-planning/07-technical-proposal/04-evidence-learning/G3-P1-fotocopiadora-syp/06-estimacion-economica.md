# A6 · Estimación Económica Preliminar (12 y 36 Meses) — Fotocopiadora SyP (`v1.1`)

> **English version:** [english/06-economic-estimation.md](english/06-economic-estimation.md)  
> **Libro de cálculo con fórmulas vivas (`v1.1`):** [`06-estimacion-economica.xlsx`](06-estimacion-economica.xlsx) (`3` hojas: `1_Parametros`, `2_Esfuerzo_PERT`, `3_Estimacion_12_36m`).  
> **Convenciones (`Anexo D`):** Cifras en **COP sin IVA** hasta la fila final; **TRM = `$4.000 COP/USD`**; margen declarado **sobre precio de venta (`15 %` = `Costo / (1 - 0,15)`)**, equivalente a recargo del `17,65 %` sobre costo; **IVA `19 %`** aplicado al final sobre el precio neto. Incluye los ajustes aprobados en el Acta `B5` del `2026-12-01` (`+4 h` CSV por sede en `E-08`, S3 `300 GB`, soporte `7 h/mes`, `R-03: 10 %`).

---

## 1. Método de estimación de talento y esfuerzo (`10` ítems por método PERT de `3` puntos)

Se aplicó estimación **PERT** (`E = (O + 4M + P) / 6`, desviación estándar `σ = (P - O) / 6`) trazada por módulo funcional y nodo de infraestructura (`2_Esfuerzo_PERT` en el `.xlsx`):

| ID | Módulo / Paquete de trabajo | Nodo | Rol | `O` (h) | `M` (h) | `P` (h) | Esperado `E` (h) | Tarifa (`COP/h`) | Costo Directo (`COP`) |
|---|---|---|---|---:|---:|---:|---:|---:|---:|
| `E-01` | Arquitectura Hexagonal, contratos API y diseño detallado | `[N4]` | `ARQ` | `24` | `30` | `42` | **`31`** | `$85.000` | **`$2.635.000`** |
| `E-02` | Base de datos PostgreSQL 16 (`12` tablas `3FN`, `33 CHECK`, índices) | `[N5]` | `DBOPS` | `28` | `36` | `50` | **`37`** | `$75.000` | **`$2.775.000`** |
| `E-03` | Núcleo Identidad, `BCrypt`, `JWT syp_session` y RBAC (`POL-CON`) | `[N4]` | `BACK` | `30` | `40` | `56` | **`41`** | `$70.000` | **`$2.870.000`** |
| `E-04` | Catálogo, compatibilidad M:N e inventario comercial | `[N4]` | `BACK` | `32` | `42` | `58` | **`43`** | `$70.000` | **`$3.010.000`** |
| `E-05` | Pedidos atómicos y Cotizaciones (**Comando** + **Fábrica Abstracta**) | `[N4]` | `BACK` | `40` | `52` | `70` | **`53`** | `$70.000` | **`$3.710.000`** |
| `E-06` | Servicio técnico, contadores únicos, contacto y CSV seguro | `[N4]` | `BACK` | `34` | `44` | `60` | **`45`** | `$70.000` | **`$3.150.000`** |
| `E-07` | Frontend PWA cliente (catálogo, carrito, cotizador, `WCAG 2.2 AA`) | `[N4]` | `FRONT` | `48` | `60` | `84` | **`62`** | `$65.000` | **`$4.030.000`** |
| `E-08` | Panel administrativo web (`2` sedes, reportes y **CSV contadores `v1.1`**) | `[N4]` | `FRONT` | `36` | `46` | `62` | **`47`** | `$65.000` | **`$3.055.000`** |
| `E-09` | Infraestructura Docker, TLS `[N3]`, Respaldos S3 `[N6]`, Monitoreo `[N7]` | `[N3]`–`[N7]` | `DBOPS` | `26` | `34` | `48` | **`35`** | `$75.000` | **`$2.625.000`** |
| `E-10` | Pruebas automatizadas `pytest`, `httpx`, `Playwright` y manuales | `[N4],[N5]` | `QA` | `38` | `48` | `64` | **`49`** | `$60.000` | **`$2.940.000`** |
| **TOTAL** | **Esfuerzo total de desarrollo y QA (`v1.1`)** | — | — | `336` | `432` | `594` | **`443`** | `$69.526` prom. | **`$30.800.000`** |

- **Desviación estándar compuesta del proyecto:** `13,81` horas PERT (`=SQRT(SUMSQ(I5:I14))` en `2_Esfuerzo_PERT!I15`).
- **Rango de error sobre esfuerzo directo:** `-10 %` (`$27.720.000 COP`) a `+25 %` (`$38.500.000 COP`).

---

## 2. Resumen económico `v1.1` a `12` y `36` meses (enlazado a `3_Estimacion_12_36m` del `.xlsx`)

| Rubro / Categoría | Tipo | Clasificación | Recurrencia | Nodo | Año 1 (`12 m`) COP | Año 2 (`24 m`) COP | Año 3 (`36 m`) COP | Total `36` meses COP |
|---|---|---|---|---|---:|---:|---:|---:|
| **Cat. 1 · Talento Humano (`443 h` PERT `v1.1`)** | Software | Directo | Único | `[N3]`–`[N7]` | `$30.800.000` | `$0` | `$0` | `$30.800.000` |
| **Cat. 2 · Licencias OSI (`$0`) + Registro DNDA / Cesión** | Software | Directo | Único | `[N4],[N5]` | `$650.000` | `$0` | `$0` | `$650.000` |
| **Cat. 3 · Equipos `[N1]` / `[N2]` (Excluidos)** | Hardware | Directo | Excluido | `[N1],[N2]` | `$0` | `$0` | `$0` | `$0` |
| **Cat. 3 · Infraestructura VPS App + BD (`2` nodos × `USD $24/m`)** | Hardware/IaaS | Directo | Recurrente | `[N4],[N5]` | `$2.304.000` | `$2.304.000` | `$2.304.000` | `$6.912.000` |
| **Cat. 4 · Nube: Dominio/TLS (`[N3]`), B2 `300 GB` (`[N6]`), Monitor `60 s` (`[N7]`)** | Nube/Red | Directo | Recurrente | `[N3],[N6],[N7]` | `$736.080` | `$736.080` | `$736.080` | `$2.208.240` |
| **Cat. 5 · Capacitación `2` sedes (`$780k`) + Manuales (`$480k`)** | Servicio | Directo | Único | `[N1],[N2],[N4]` | `$1.260.000` | `$0` | `$0` | `$1.260.000` |
| **Cat. 5 · Soporte preventivo/correctivo `P1 <= 20 min` (`7 h/m`)** | Servicio | Directo | Recurrente | `[N4]`–`[N7]` | `$5.460.000` | `$5.460.000` | `$5.460.000` | `$16.380.000` |
| **Cat. 6 · Costos indirectos prorrateados** | Gestión | Indirecto | Único/Rec. | Transversal | `$2.850.000` | `$300.000` | `$300.000` | `$3.450.000` |
| **SUBTOTAL BASE (Categorías 1 a 6)** | — | — | — | — | **`$44.060.080`** | **`$8.800.080`** | **`$8.800.080`** | **`$61.660.240`** |
| **Cat. 7 · Contingencia (`SUMA(P × I)` con `R-03: 10 %` = `7,00 %` Año 1)** | Reserva | Indirecto | Mixto | `[N3]`–`[N7]` | `$3.085.000` | `$765.000` | `$765.000` | `$4.615.000` |
| **COSTO TOTAL PROYECTO (sin margen ni IVA)** | — | — | — | — | **`$47.145.080`** | **`$9.565.080`** | **`$9.565.080`** | **`$66.275.240`** |
| **Precio de Venta Neto (`Margen 15 % sobre precio = Costo/(1-0,15)`)** | — | — | — | — | `$55.464.800` | `$11.253.035` | `$11.253.035` | `$77.970.870` |
| *Utilidad operacional (`15 %` del Precio Neto)* | — | — | — | — | *$8.319.720* | *$1.687.955* | *$1.687.955* | *$11.695.630* |
| **IVA `19 %` (aplicado al final sobre Precio Venta Neto)** | — | — | — | — | `$10.538.312` | `$2.138.077` | `$2.138.077` | `$14.814.466` |
| **PRECIO TOTAL AL CLIENTE (IVA `19 %` incluido)** | — | — | — | — | **`$66.003.112`** | **`$13.391.112`** | **`$13.391.112`** | **`$92.785.336`** |

### Síntesis por clasificación exigida (`3_Estimacion_12_36m`)

- **Costos Directos (Año 1 / 36m):** `$41.210.080` / `$58.210.240`.
- **Costos Indirectos + Contingencia (Año 1 / 36m):** `$5.935.000` / `$8.065.000`.
- **Costos Únicos / CAPEX (Año 1):** `$35.560.000` (`Talento + DNDA + Capacitación + Manuales + Indirectos impl.`).
- **Costos Recurrentes / OPEX (Año 1 / Años 2–3):** `$8.500.080` en Año 1 y `$8.800.080` en Años 2–3.
- **Verificación frente al tope de Variante B (`$70.000.000 COP`):** El total Año 1 con IVA incluido (`$66.003.112 COP`) **CUMPLE** con holgura disponible de **`$3.996.888 COP`** (`5,71 %` debajo del límite).

---

## 3. Supuestos y exclusiones declaradas

- **Supuestos:** Catálogo inicial validado en Semana 2; conversión USD fija a `TRM = $4.000 COP/USD`; hardware `[N1]` y `[N2]` existente en las `2` sedes; pasarela de pagos configurada por Fotocopiadora SyP.
- **Exclusiones:** Compra de equipos físicos (`[N1]`/`[N2]`), comisiones transaccionales de pasarela, integraciones ERP de terceros y licencias de ofimática.
