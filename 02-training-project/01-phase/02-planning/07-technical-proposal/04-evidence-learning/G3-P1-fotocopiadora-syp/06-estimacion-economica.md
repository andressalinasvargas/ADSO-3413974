# A6 · Estimación Económica Preliminar (12 y 36 Meses) — Fotocopiadora SyP

> **English version:** [english/06-economic-estimation.md](english/06-economic-estimation.md)  
> **Libro de cálculo con fórmulas vivas:** [`06-estimacion-economica.xlsx`](06-estimacion-economica.xlsx) (`3` hojas: `1_Parametros`, `2_Esfuerzo_PERT`, `3_Estimacion_12_36m`).  
> **Convenciones (`Anexo D`):** Cifras en **COP sin IVA** hasta la fila final; **TRM = `$4.000 COP/USD`**; margen declarado **sobre precio de venta (`15 %` = `Costo / (1 - 0,15)`)**, equivalente a recargo del `17,65 %` sobre costo; **IVA `19 %`** aplicado al final sobre el precio de venta neto.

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
| `E-08` | Panel administrativo web (`2` sedes, reportes, exportación) | `[N4]` | `FRONT` | `32` | `42` | `58` | **`43`** | `$65.000` | **`$2.795.000`** |
| `E-09` | Infraestructura Docker, TLS `[N3]`, Respaldos S3 `[N6]`, Monitoreo `[N7]` | `[N3]`–`[N7]` | `DBOPS` | `26` | `34` | `48` | **`35`** | `$75.000` | **`$2.625.000`** |
| `E-10` | Pruebas automatizadas `pytest`, `httpx`, `Playwright` y manuales | `[N4],[N5]` | `QA` | `38` | `48` | `64` | **`49`** | `$60.000` | **`$2.940.000`** |
| **TOTAL** | **Esfuerzo total de desarrollo y QA** | — | — | `332` | `428` | `590` | **`439`** | `$69.567` prom. | **`$30.540.000`** |

- **Desviación estándar compuesta del proyecto:** `15,43` horas PERT.
- **Rango de error de estimación sobre esfuerzo directo:** `-10 %` (`$27.486.000 COP`) a `+25 %` (`$38.175.000 COP`), acotado gracias a la base ya verificada en `Fotocopiadora-SyP-main` y los modelos cerrados de `G1`/`G2`.

---

## 2. Resumen económico a `12` y `36` meses (enlazado a `3_Estimacion_12_36m` del `.xlsx`)

| Rubro / Categoría | Tipo | Clasificación | Recurrencia | Nodo | Año 1 (`12 m`) COP | Año 2 (`24 m`) COP | Año 3 (`36 m`) COP | Total `36` meses COP |
|---|---|---|---|---|---:|---:|---:|---:|
| **Cat. 1 · Talento Humano (`439 h` PERT)** | Software | Directo | Único | `[N3]`–`[N7]` | `$30.540.000` | `$0` | `$0` | `$30.540.000` |
| **Cat. 2 · Licencias OSI (`$0`) + Registro DNDA / Cesión** | Software | Directo | Único | `[N4],[N5]` | `$650.000` | `$0` | `$0` | `$650.000` |
| **Cat. 3 · Equipos `[N1]` / `[N2]` (Excluidos)** | Hardware | Directo | Excluido | `[N1],[N2]` | `$0` | `$0` | `$0` | `$0` |
| **Cat. 3 · Infraestructura VPS App + BD (`2` nodos × `USD $24/m`)** | Hardware/IaaS | Directo | Recurrente | `[N4],[N5]` | `$2.304.000` | `$2.304.000` | `$2.304.000` | `$6.912.000` |
| **Cat. 4 · Nube: Dominio/TLS (`[N3]`), B2 `200 GB` (`[N6]`), Monitor `60 s` (`[N7]`)** | Nube/Red | Directo | Recurrente | `[N3],[N6],[N7]` | `$702.720` | `$702.720` | `$702.720` | `$2.108.160` |
| **Cat. 5 · Capacitación `2` sedes (`$780k`) + Manuales (`$480k`)** | Servicio | Directo | Único | `[N1],[N2],[N4]` | `$1.260.000` | `$0` | `$0` | `$1.260.000` |
| **Cat. 5 · Soporte preventivo/correctivo ANS (`6 h/m`)** | Servicio | Directo | Recurrente | `[N4]`–`[N7]` | `$4.680.000` | `$4.680.000` | `$4.680.000` | `$14.040.000` |
| **Cat. 6 · Costos indirectos prorrateados** | Gestión | Indirecto | Único/Rec. | Transversal | `$2.850.000` | `$300.000` | `$300.000` | `$3.450.000` |
| **SUBTOTAL BASE (Categorías 1 a 6)** | — | — | — | — | **`$42.986.720`** | **`$7.986.720`** | **`$7.986.720`** | **`$58.960.160`** |
| **Cat. 7 · Contingencia (`SUMA(P × I)` de `6` riesgos = `7,50 %` Año 1)** | Reserva | Indirecto | Mixto | `[N3]`–`[N7]` | `$3.225.000` | `$765.000` | `$765.000` | `$4.755.000` |
| **COSTO TOTAL PROYECTO (sin margen ni IVA)** | — | — | — | — | **`$46.211.720`** | **`$8.751.720`** | **`$8.751.720`** | **`$63.715.160`** |
| **Precio de Venta Neto (`Margen 15 % sobre precio = Costo/(1-0,15)`)** | — | — | — | — | `$54.366.729` | `$10.296.141` | `$10.296.141` | `$74.959.011` |
| *Utilidad operacional (`15 %` del Precio Neto)* | — | — | — | — | *$8.155.009* | *$1.544.421* | *$1.544.421* | *$11.243.851* |
| **IVA `19 %` (aplicado al final sobre Precio Venta Neto)** | — | — | — | — | `$10.329.679` | `$1.956.267` | `$1.956.267` | `$14.242.213` |
| **PRECIO TOTAL AL CLIENTE (IVA `19 %` incluido)** | — | — | — | — | **`$64.696.408`** | **`$12.252.408`** | **`$12.252.408`** | **`$89.201.224`** |

### Síntesis por clasificación exigida (`3_Estimacion_12_36m`)

- **Costos Directos (Año 1 / 36m):** `$40.136.720` / `$55.510.160`.
- **Costos Indirectos + Contingencia (Año 1 / 36m):** `$6.075.000` / `$8.205.000`.
- **Costos Únicos / CAPEX (Año 1):** `$35.300.000` (`Talento + DNDA + Capacitación + Manuales + Indirectos impl.`).
- **Costos Recurrentes / OPEX (Año 1 / anual constante):** `$7.686.720` (`VPS + Nube/Red/S3/Monitor + Soporte ANS`) en Año 1 y `$7.986.720` en Años 2–3 (incluye `$300.000/año` gestión).
- **Verificación frente al tope de Variante B (`$70.000.000 COP`):** El total Año 1 con IVA incluido (`$64.696.408 COP`) **CUMPLE** con holgura disponible de **`$5.303.592 COP`** (`7,58 %` debajo del límite).

---

## 3. Supuestos y exclusiones declaradas

- **Supuestos:** Catálogo inicial validado en Semana 2; pagos de servicios en la nube referenciados a `TRM = $4.000 COP/USD`; uso de hardware propio del cliente en `[N1]` y `[N2]`; pasarela de pagos con credenciales sandbox/producción provistas por Fotocopiadora SyP.
- **Exclusiones:** Compra de equipos físicos de cómputo o impresoras/fotocopiadoras (`[N1]`/`[N2]`), comisiones transaccionales cobradas directamente por la pasarela externa, integración contable ERP de terceros y licencias de ofimática del cliente.
