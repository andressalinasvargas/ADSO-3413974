# B5 · Acta de Validación y Negociación con la Contraparte — Fotocopiadora SyP

> **English version:** [english/05-validation-minutes.md](english/05-validation-minutes.md)  
> **Código de acta:** `ACT-VAL-SYP-2026-01` · **Estado:** Validada y confirmada por escrito para emisión de **`v1.1`** (`B7`)

---

## 1. Datos generales de la sesión de validación

| Campo | Detalle registrado |
|---|---|
| **Fecha y hora de la sesión** | **`2026-12-01`** · `09:00 a 09:45 COT` *(anterior a la fecha límite de entrega `2026-12-05 06:00 a. m.`)* |
| **Medio de realización** | Sesión síncrona de revisión técnica (videollamada + repositorio GitHub / presentación `B4` y propuesta `B3 v1.0`) |
| **Proponente Técnico (Autor)** | **`@andressalinasvargas`** — Rol: Arquitecto de Software y Proponente Técnico de la solución (`ADSO 3413974`) |
| **Contraparte (Cliente)** | **`@Kevin81A`** — Rol simulado en ejercicio académico: *Representante de Gerencia Operativa y Comercial de Fotocopiadora SyP (`2` sedes Neiva)* |
| **Artefactos base presentados** | [`03-propuesta-tecnica-v1.0.md`](03-propuesta-tecnica-v1.0.md) (`v1.0`), [`04-presentacion-contraparte.md`](04-presentacion-contraparte.md) (`10` diapositivas), [`02-presupuesto-software-hardware.xlsx`](02-presupuesto-software-hardware.xlsx) y [`06-contrato-tdr-ans.md`](06-contrato-tdr-ans.md) |
| **Propósito de negociación declarado** | Validar alcance técnico, `ANS-01`–`ANS-04`, inversión Año 1 bajo tope **Variante B (`$70.000.000 COP`)**, cronograma (`12,0` semanas) y condiciones contractuales por intereses mutuos (Método Harvard). |

---

## 2. Registro de sugerencias y objeciones de la contraparte (`5` ítems clasificados)

| ID | Planteamiento de la contraparte (`@Kevin81A`) | Requisito verificable resultante | Clasificación | Prioridad | Justificación técnica / comercial | Efecto en costo (sin IVA base / con IVA cliente) | Efecto en plazo / ruta crítica |
|---|---|---|---|---|---|---|---|
| **`SUG-01`** | *«Si se daña el sistema al mediodía en una sede de Neiva, perder `24` horas de cotizaciones y reportes de contadores es demasiado riesgo; necesitamos respaldo más frecuente.»* | Reducir **`RPO` (`ANS-03`)** de `<= 24 h` a **`<= 12 h`** programando `2` volcados diarios cifrados `AES-256` (`02:00` y `14:00 COT`) y ampliar cuota S3 externa en `[N6]` (**Backblaze B2**) de `200 GB` a **`300 GB`**. | **Aceptada** | **Alta** | Refuerza continuidad de datos sin duplicar infraestructura BD ni afectar horario comercial; reduce probabilidad de riesgo `R-03` de `15 %` a `10 %` (`-$140.000` en contingencia Año 1). | `[N6]`: `+$33.360/año` (`+$100.080` en `36 m`); Contingencia `R-03`: **`-$140.000`** Año 1 | `0` semanas *(configurado dentro de `T07`, que conserva `2,0` sem. de holgura)* |
| **`SUG-02`** | *«Exigimos atención inmediata en menos de `10` minutos `24/7` para fallas críticas sin subir el valor mensual del soporte.»* | Negociar primera respuesta crítica **`P1` (`ANS-04`)** de `<= 30 min` a **`<= 20 min`** mediante alertas redundantes SMS/webhook desde `[N7]` y ajustar bolsa operativa mensual de soporte de `6 h/mes` a **`7 h/mes`**. | **Negociada** | **Alta** | `<= 10 min` `24/7` con operador exclusivo exige turno dedicado que dispararía la oferta sobre el tope `$70M`; `<= 20 min` + sondeo cada `60 s` protege picos operativos dentro del presupuesto. | Cat. 5 (`5.3`): `+$780.000/año` (`+$2.340.000` en `36 m`, costo base) | `0` semanas *(mantiene `RTO <= 2 h`)* |
| **`SUG-03`** | *«Desembolsar el `30 %` completo a la firma nos genera incertidumbre antes de ver la base de datos funcionando.»* | Dividir el **Pago 1 (`30 %`)** en **Pago 1A (`20 %` a la firma / Hito `H1`) + Pago 1B (`10 %` en Semana `3,0` contra entrega validada de esquema BD `PostgreSQL 16` en `T02`)**, manteniendo `30 %` (`H2`), `25 %` (`H3`) y `15 %` (`H5`). | **Negociada** | **Media** | Reduce exposición financiera inicial del Contratante sin afectar flujo de desarrollo ni alterar valor total del contrato (`$66.003.112 COP` IVA inc.). | `$0` *(mismo valor contractual en 5 desembolsos)* | `0` semanas *(agrega punto de verificación al cierre de `T02`)* |
| **`SUG-04`** | *«El administrador necesita exportar en un clic el histórico mensual de contadores filtrado por sede en Neiva desde el panel web.»* | Incorporar filtro por sede y botón de exportación `CSV` sanitizada (`ExportadorCsvSeguro` bloqueando `=,+,-,@`) sobre `reporte_contador` en panel `[N2]` (`TdR-05`). | **Aceptada** | **Media** | Aprovecha la clase `ExportadorCsvSeguro` ya diseñada en `G2-P1` evitando trabajo manual de consolidación para facturación en las `2` sedes; suma `4 h` PERT en `E-08` (`43 → 47 h`). | Cat. 1 (`E-08`): **`+$260.000`** costo directo único (`4 h × $65.000`) | `0` semanas en ruta crítica *(`T08` usa `0,1` de `1,5` sem. holgura; ruta sigue `12,0` sem.)* |
| **`SUG-05`** | *«Unifiquemos el servidor de aplicación `[N4]` y la base de datos PostgreSQL `[N5]` en un solo VPS para ahorrar `$1.152.000/año`.»* | Mantener separación física de nodos **`[N4]` (API Docker)** y **`[N5]` (PostgreSQL 16 en VPC privada `TCP 5432`)** sin unificación. | **Rechazada** | **Alta** | **Argumento técnico:** (1) Unificar rompe el aislamiento `TCP 5432` y aumenta la superficie de exposición (`FT-SYP-004`, `POL-CON-02`, `Ley 1581/2012`); (2) Un reinicio de contenedores o carga pico de `30` usuarios + doble volcado (`02:00`/`14:00`) degradaría `ANS-02` (`p95 <= 1,5 s`); (3) La oferta `v1.1` aún queda **`$3.996.888` bajo el tope `$70M`**. | `$0` *(evita ahorro aparente de `$1.152.000/año` por alto riesgo técnico)* | `0` semanas *(preserva arquitectura de `B3`)* |

---

## 3. Síntesis de parámetros técnicos ajustados (`v1.0 → v1.1`)

Los ajustes acordados (`SUG-01`, `SUG-02`, `SUG-03`, `SUG-04`) se propagan íntegramente a [`07-propuesta-tecnica-v1.1.md`](07-propuesta-tecnica-v1.1.md), [`02-presupuesto-software-hardware.xlsx`](02-presupuesto-software-hardware.xlsx), [`06-contrato-tdr-ans.md`](06-contrato-tdr-ans.md) y `G3-P1` (`A2`, `A4`, `A5`, `A6`):

| Parámetro técnico / contractual | Valor `v1.0` (antes) | Valor `v1.1` (después) | Impacto en costo (COP) | Impacto en plazo / riesgo |
|---|---|---|---|---|
| **RPO (`ANS-03`) y cuota S3 `[N6]`** | `<= 24 h` (`1` copia/d) · `200 GB` (`$66.720/a`) | **`<= 12 h` (`02:00` y `14:00`) · `300 GB` (`$100.080/a`)** | `+$33.360/año` S3 y `-$140.000` contingencia `R-03` | `0` sem. · Riesgo `R-03` baja `15 % → 10 %` |
| **Primera respuesta `P1` (`ANS-04`) + soporte** | `<= 30 min` · `6 h/mes` (`$4.680.000/año`) | **`<= 20 min` · `7 h/mes` (`$5.460.000/año`)** | `+$780.000/año` soporte | `0` sem. · Reduce impacto de incidentes en pico |
| **Exportación `CSV` contadores por sede (`E-08`)** | `43 h` (`E-08`), sin reporte CSV por sede | **`47 h` (`E-08`), total PERT `443 h` + CSV seguro** | `+$260.000` costo directo único | `0` sem. ruta crítica (`T08` holgura `1,5 → 1,4` sem.) |
| **Forma de pago Año 1 (`SUG-03`)** | `4` pagos: `30 % / 30 % / 25 % / 15 %` | **`5` pagos: `20 % H1 / 10 % T02 / 30 % H2 / 25 % H3 / 15 % H5`** | `$0` en total oferta | `0` sem. · Reduce riesgo de anticipo |
| **Inversión total Cliente Año 1 (IVA `19 %` inc.)** | **`$64.696.408 COP`** *(TCO 36m: `$89.201.224`)* | **`$66.003.112 COP`** *(TCO 36m: `$92.785.336`)* | **`+$1.306.704`** Año 1 *(`+$3.584.112` en `36 m`)* | **Cumple tope `$70M`** (`$3.996.888` disponibles) |

---

## 4. Compromisos y confirmación escrita de las partes

- **Próximo hito documental:** Emisión de [`07-propuesta-tecnica-v1.1.md`](07-propuesta-tecnica-v1.1.md) con fecha `2026-12-01` y actualización propagada de `B1`, `B2`, `B6` y `G3-P1`.
- **Confirmación por escrito del Proponente Técnico (`2026-12-01`):** Aprobado para ajuste inmediato a `v1.1` — firmado `@andressalinasvargas`.
- **Confirmación por escrito de la Contraparte (`2026-12-01`):** Confirmado acuerdo sobre las `5` clasificaciones (`SUG-01`–`SUG-05`), aceptación técnica del rechazo de `SUG-05`, ajuste `RPO <= 12 h`, `P1 <= 20 min`, CSV de contadores por sede y nuevo presupuesto Año 1 de `$66.003.112 COP` IVA incluido — confirmado por `@Kevin81A` *(Rol simulado: Gerencia Operativa y Comercial Fotocopiadora SyP)*.

---

## 5. Evidencia documental de sustentación y validación con contraparte (`2026-12-03`)

- **Archivo adjunto de transcripción oficial (`4` páginas):** [`05-evidencia-transcripcion-validacion.pdf`](05-evidencia-transcripcion-validacion.pdf)
- **Detalle de la sesión registrada:** Sesión oral del `2026-12-03` (`10:00` a `10:24 COT`) entre `Expositor` y `Evaluador` con `8` preguntas y respuestas de validación técnica sobre:
  1. Protección de datos personales de los clientes (consentimiento en inicio de sesión opcional y verificación presencial).
  2. Prevención de reportes duplicados de contador entre las dos personas encargadas mediante inventario compartido.
  3. Contingencia ante caída del servidor principal o pérdida de conexión (resguardo temporal del carrito y envío por WhatsApp).
  4. Presupuesto Año 1 (`~$47.000.000 COP` costo total, `$55.000.000 COP` precio neto y `~$66.000.000 COP` IVA `19 %` incluido).
  5. Inclusión de capacitación y soporte técnico dentro del presupuesto Año 1.
  6. Reducción de costos operativos en Años 2 y 3 respecto al Año 1.
  7. Ventana de ejecución y evaluación comercial del proyecto durante el primer año.
  8. Base de datos e infraestructura (`PostgreSQL 16`, `Docker` y cifrado `AES-256` con capacidad de `300 GB`).
