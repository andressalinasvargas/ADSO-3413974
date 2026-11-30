---
marp: true
paginate: true
theme: default
---

# B4 · Presentación Ejecutiva de Negociación con la Contraparte — Fotocopiadora SyP

> **English version:** [english/04-counterpart-presentation.md](english/04-counterpart-presentation.md)  
> **Documento asociado:** [`03-propuesta-tecnica-v1.0.md`](03-propuesta-tecnica-v1.0.md) (`PROP-SYP-2026-v1.0`) · **Fecha:** `2026-11-30` · **Variante B** (`120` usuarios, `30` concurrentes, `2` sedes en Neiva).

---

## Diapositiva 1 · Propósito declarado de la negociación (Método de Harvard / por intereses)

| Elemento de estrategia | Posición declarada del equipo técnico (`@andressalinasvargas`) |
|---|---|
| **Objetivo de la reunión** | Validar alcance técnico, nivel de servicio (`ANS-01` `99,5 %`), presupuesto Año 1 y cronograma (`12` semanas) con la gerencia/contraparte de **Fotocopiadora SyP**, recogiendo observaciones formales antes de emitir `v1.1` (`B5`/`B7`). |
| **Posición ideal** | Aprobar alcance completo `v1.0` (`$64.696.408 COP` Año 1 IVA inc., pago `30/30/25/15`, plazo `12,0` semanas, soporte `12` meses incluido y `ANS-01 = 99,5 %`). |
| **Posición mínima aceptable (zona de acuerdo)** | Ajustar plazo hasta `-1` semana solo mediante priorización/faseo o ajustar ventana de respuesta/vigencia sin reducir seguridad (`TLS 1.3`, `BCrypt`, red privada `[N5]`, S3 `[N6]`) ni operar por debajo del costo directo + reserva técnica (`$46.211.720 COP` sin margen/IVA). |
| **BATNA (Mejor alternativa ante no acuerdo)** | Entregar fase inicial acotada únicamente a Catálogo + Cotizador (`H1`–`H2` sin módulo avanzado de reportes o bajo licencia de soporte por demanda post-entrega) manteniendo el presupuesto dentro del techo financiero del cliente. |

---

## Diapositiva 2 · El problema actual en las `2` sedes de Fotocopiadora SyP

- **Cotizaciones y pedidos dispersos:** Toma manual por WhatsApp/hojas sueltas genera errores de compatibilidad entre multifuncionales y tóneres e inconsistencias de precios/IVA.
- **Control frágil de contadores mensuales:** Riesgo de reportes duplicados por máquina/mes y demora para facturar planes de renta en Neiva.
- **Ausencia de trazabilidad e historial:** Sin registro centralizado (`Ley 527/1999`) de vigencia de cotizaciones (`vigencia_dias`), solicitudes técnicas ni garantías.
- **Exposición ante fallas o pérdida de datos:** Sin respaldos externos cifrados automatizados (`RPO <= 24 h`) ni monitoreo continuo de disponibilidad.

---

## Diapositiva 3 · Beneficios concretos de negocio para SyP

1. **Cero errores de compatibilidad y cálculo:** Matriz verificada `compatibilidad_producto` y recálculo exclusivo en servidor de `subtotal + IVA 19 % + total` (`Ley 1480/2011`).
2. **Control único por equipo y mes:** Restricción estructural `uk_rep_usuario_eq_mes` impide reportes mensuales duplicados de contadores B/N y color.
3. **Propiedad `100 %` de SyP sin ataduras:** Cesión escrita de derechos patrimoniales (`Ley 23/1982` + DNDA), stack `0 %` copyleft y cero compra adicional de equipos cliente (`[N1]` y `[N2]` excluidos `$0`).
4. **Continuidad garantizada:** Respaldo externo `AES-256` diario (`02:00 COT`) y soporte continuo en Año 1 para las `2` sedes de Neiva.

---

## Diapositiva 4 · Solución técnica y arquitectura de `7` nodos

![Diagrama de arquitectura de despliegue](./03-diagrama-arquitectura-despliegue-g3.svg)

- **Separación por capas de seguridad (`[N3]`–`[N7]`):** Borde `TLS 1.3` (`[N3]`), API Docker `FastAPI` (`[N4]`), `PostgreSQL 16` en red privada `TCP 5432` cerrada al exterior (`[N5]`), respaldo `Backblaze B2` (`[N6]`) y monitoreo cada `60 s` (`[N7]`).
- **Ahorro validado en nube (`B1`):** Selección objetiva de **DigitalOcean + Backblaze B2** ahorra **`$410.240 COP` en TCO a `36` meses** frente a la segunda mejor combinación (`AWS Lightsail + Cloudflare R2`).

---

## Diapositiva 5 · Inversión, transparencia tributaria y cumplimiento de tope

| Concepto financiero (`02-presupuesto-software-hardware.xlsx`) | Año 1 (`COP`) | Años 2 y 3 (`c/u`) | Total `36` meses (`COP`) |
|---|---:|---:|---:|
| Subtotal Base (`Cat. 1–6`: Talento `439 h`, DNDA, VPS, Nube, Cap./Soporte, Indirectos) | `$42.986.720` | `$7.986.720` | `$58.960.160` |
| Contingencia cuantitativa (`SUMA(P × I)` de `6` riesgos = `7,50 %`) | `$3.225.000` | `$765.000` | `$4.755.000` |
| **Costo Total sin IVA** | **`$46.211.720`** | `$8.751.720` | `$63.715.160` |
| Precio Venta Neto (`Margen 15 % sobre precio`) + `IVA 19 %` al final | `$54.366.729` + `$10.329.679` | `$10.296.141` + `$1.956.267` | `$74.959.011` + `$14.242.213` |
| **TOTAL AL CLIENTE (IVA incluido)** | **`$64.696.408`** | **`$12.252.408`** | **`$89.201.224`** |

- **Verificación frente al tope de Variante B (`$70.000.000 COP`):** Cumple con **`$5.303.592 COP` de holgura** (`7,58 %` debajo del presupuesto máximo).

---

## Diapositiva 6 · Cronograma, hitos y ruta crítica (`12,0` semanas)

- **Ruta crítica (`0,0` holgura):** `T01` Inicio/Catálogo (`1,5 s`) → `T02` PostgreSQL (`1,5 s`) → `T04` Identidad/Catálogo (`1,5 s`) → `T05` Pedidos/Cotizaciones (`1,5 s`) → `T06` Servicio/Contadores (`2,0 s`) → `T09` Staging + Restore S3 (`1,5 s`) → `T10` QA Integral (`1,5 s`) → `T11` Producción/Capacitación (`0,5 s`) → `T12` Cierre (`0,5 s`).
- **Hitos de control y pagos (`30 / 30 / 25 / 15 %`):**
  1. `H1` (`Sem. 1,5`): Arquitectura + catálogo validado (`30 %` = `$19.408.922`).
  2. `H2` (`Sem. 6,0`): Backend transaccional completo (`30 %` = `$19.408.922`).
  3. `H3` (`Sem. 9,5`): Staging + prueba real de recuperación S3 (`25 %` = `$16.174.102`).
  4. `H4–H5` (`Sem. 11,5–12,0`): Despliegue productivo, capacitación `2` sedes y cesión DNDA (`15 %` = `$9.704.462`).

---

## Diapositiva 7 · Gestión de riesgos y garantías ANS (`ANS-01`–`ANS-04`)

- **Reserva de contingencia transparente (`$3.225.000 COP`):** Cubre `6` riesgos evaluados (`R-01` carga de catálogo, `R-02` ajustes PDF, `R-03` ensayo S3, `R-04` seguridad JWT/TLS, `R-05` contingencia pasarela, `R-06` TRM); si un riesgo no ocurre, no se consume injustificadamente.
- **Compromisos ANS medibles (`B6`):**
  - `ANS-01`: Disponibilidad mensual **`>= 99,5 %`** (créditos de servicio ante incumplimiento).
  - `ANS-02`: Latencia API `p95 <= 1,5 s` bajo `30` usuarios concurrentes.
  - `ANS-03`: **`RPO <= 24 h`** (copia cifrada diaria `02:00 COT`, `30 d` retención).
  - `ANS-04`: Primera respuesta `P1 <= 30 min`, **`RTO <= 2 h`**, más **`6` meses de garantía correctiva**.

---

## Diapositiva 8 · Objeciones anticipadas del cliente y respuestas técnicas (`4` escenarios)

| # | Objeción probable de Fotocopiadora SyP | Respuesta basada en intereses y datos objetivos |
|---:|---|---|
| **1** | *«¿Por qué no poner la base de datos y la web en un solo servidor barato y bajar el presupuesto?»* | Ahorrar `USD $24/mes` (`$1.152.000/año`) expondría la BD junto al plano público e impediría reiniciar o escalar `[N4]` sin detener PostgreSQL `[N5]`. Aun separando nodos, el Año 1 queda **`$5,30 M` debajo del tope `$70 M`**. |
| **2** | *«El 30 % de anticipo al inicio nos genera riesgo antes de ver código funcionando.»* | Podemos ofrecer un ajuste negociado de **`20 %` firma + `10 %` contra entrega de BD/prototipo en Semana 3** (`B5`), manteniendo flujo de caja sano sin sacrificar control por hitos. |
| **3** | *«¿Qué pasa si después queremos cambiar de proveedor de nube o contratar otro equipo?»* | El código es `100 %` propietario de SyP (cesión DNDA), corre en **Docker estándar** sobre `PostgreSQL 16` estándar y `0 %` dependencias copyleft: portabilidad completa garantizada (`B6` elemento 14). |
| **4** | *«¿Debemos comprar computadores nuevos para los administradores en Neiva?»* | No. Los nodos `[N1]` y `[N2]` están **explícitamente excluidos (`$0`)** porque el sistema opera en cualquier navegador moderno actualizado desde los equipos actuales de las `2` sedes. |

---

## Diapositiva 9 · Comparación de decisiones de valor (Ahorro y Seguridad)

- **Diferencial frente a propuestas genéricas sin ficha (`A1`–`A6`):**
  - `0` marcas impuestas arbitrariamente (especificaciones verificables por comandos y métricas).
  - `0` sorpresas tributarias (`IVA 19 %` explícito al cierre) ni riesgos legales de datos (`Ley 1581/2012` transmisión por encargo).
  - Respaldo externo en otro proveedor distinto al VPS principal (**DigitalOcean** `[N4]`/`[N5]` + **Backblaze B2** `[N6]`): si falla el datacenter principal, los datos históricos cifrados sobreviven intactos.

---

## Diapositiva 10 · Próximos pasos hacia la versión ajustada `v1.1`

1. **Sesión de validación con la contraparte (`Día 3`):** Recibir sugerencias operativas y comerciales de Fotocopiadora SyP sobre alcance, pagos, vigencia de cotizaciones y ventanas de soporte.
2. **Levantamiento del Acta de Validación (`B5`):** Clasificar al menos `4` sugerencias (aceptadas, negociadas y rechazadas con argumento técnico) y cuantificar ajustes de costo/plazo.
3. **Emisión de Propuesta Ajustada `v1.1` (`B7`):** Propagar los cambios aprobados en `B2`, `B6` y el documento definitivo previo al cierre del contrato.
