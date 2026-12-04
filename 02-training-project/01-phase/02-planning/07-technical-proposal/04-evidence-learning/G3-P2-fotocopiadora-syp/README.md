# README de entrega · Guía 3: Propuesta Técnica y Validación (`G3-P2`)

> **English version:** [english/README.md](english/README.md)  
> Completado al `100 %` según la plantilla oficial `Plantilla_README_Entrega_G3.md`. No incluye datos personales reales.

---

## 1. Datos de la entrega

| Campo | Valor |
| :--- | :--- |
| Producto | **G3-P2** — Análisis comparativo de proveedores, presupuesto Excel, propuesta `v1.0`, presentación, **acta de validación (`B5`)**, contrato/TdR/ANS (`B6`) y **propuesta ajustada `v1.1` (`B7`)** |
| Usuario de GitHub del autor | `@andressalinasvargas` |
| Ficha | `3413974` |
| Caso elegido (nombre del proyecto) | Plataforma Web E-commerce y Servicio Técnico **Fotocopiadora SyP** (`fotocopiadora-syp`) |
| Variante del escenario asignada | **Variante B** (`120` usuarios totales, `30` concurrentes, `2` sedes en Neiva, `99,5 %` disponibilidad, tope Año 1 `$70.000.000 COP`) — *Anexo A oficial* |
| Enlace a entregas previas (ruta en el fork) | [`G3-P1-fotocopiadora-syp`](../G3-P1-fotocopiadora-syp/README.md) · [`G2-P1`](../../../06-architecture/04-evidence-learning/G2-P1-fotocopiadora-syp/README.md) · [`G2-P2`](../../../06-architecture/04-evidence-learning/G2-P2-fotocopiadora-syp/README.md) |
| Cuenta de GitHub que hace los commits | `@andressalinasvargas` |

---

## 2. Origen del insumo y trabajo en equipo

| Pregunta | Respuesta |
| :--- | :--- |
| ¿El proyecto viene de un trabajo en equipo del año? ¿Cuántas personas? | Sí, el caso comercial base **Fotocopiadora SyP** pertenece a un equipo de `2` personas (`@andressalinasvargas` y `@Kevin81A`), pero todos los artefactos `G2` y `G3` se elaboraron de forma individual y diferenciada. |
| ¿Qué parte de los entregables del año es tuya? | El consolidado `G1-P1`/`G1-P2`, la Arquitectura Hexagonal (`G2-P1`) y el esquema `PostgreSQL 16` de `12` tablas `3FN` + políticas `POL-*` (`G2-P2`). |
| ¿El trabajo en equipo está diferenciado? ¿Qué hiciste tú y qué el otro compañero? | Totalmente diferenciado: topología propia de `7` nodos `[N1]`–`[N7]`, proveedores reales independientes (`DigitalOcean` + `Backblaze B2` + `UptimeRobot`), Variante B (`$70M` / `120` usuarios / `2` sedes) y acuerdos propios `v1.1`. Para la validación simulada `B5`, `@Kevin81A` actuó exclusivamente como contraparte cliente revisora sin compartir ni copiar archivos entre repositorios. |
| ¿Los archivos de esta entrega de la Guía 3 los hiciste tú solo? | Sí. Todo el paquete `B1`–`B7` y los libros Excel con fórmulas vivas fueron construidos individualmente. |

---

## 3. Qué reutilicé, qué ajusté y qué hice nuevo (Entrega completa Día 3)

| Artefacto (`G3-P2`) | Archivo en esta carpeta | Origen (ruta en mi fork o «nuevo») | Qué ajusté o construí |
| :--- | :--- | :--- | :--- |
| **B1.** Análisis comparativo de proveedores | [`01-comparativo-proveedores.xlsx`](01-comparativo-proveedores.xlsx) · [`01-comparativo-proveedores.md`](01-comparativo-proveedores.md) | Nuevo (`4` hojas Excel con fórmulas vivas, precios `2026-11-30`) | `2` categorías (`VPS App/BD` y `Respaldos S3` `300 GB v1.1`), `3` alternativas reales c/u (`DigitalOcean`, `Lightsail`, `Vultr`; `Backblaze B2`, `Cloudflare R2`, `AWS S3`), matriz `5` criterios = `100 %`, ahorro `36m` de `$526.160 COP`. |
| **B2.** Presupuesto de software y hardware | [`02-presupuesto-software-hardware.xlsx`](02-presupuesto-software-hardware.xlsx) · [`02-presupuesto-resumen.md`](02-presupuesto-resumen.md) | Nuevo (`5` hojas Excel con fórmulas vivas, incl. `5_Control_Cambios_v1.1`) | `7` categorías, directo/indirecto, único/recurrente, contingencia `SUMA(P × I) = $3.085.000` (`7,00 %`), margen `15 %` sobre precio, `IVA 19 %`, nodos `[N1]`–`[N7]` (`[N1]`/`[N2]` `$0`), Año 1 **`$66.003.112`** (bajo `$70M`, TCO `36m = $92.785.336`). |
| **B3.** Propuesta técnica documentada `v1.0` | [`03-propuesta-tecnica-v1.0.md`](03-propuesta-tecnica-v1.0.md) · [`03-diagrama-arquitectura-despliegue-g3.svg`](03-diagrama-arquitectura-despliegue-g3.svg) | Diagrama evolucionado desde [`G2-P1/05-vista-despliegue.svg`](../../../06-architecture/04-evidence-learning/G2-P1-fotocopiadora-syp/05-vista-despliegue.svg) + Documento `v1.0` | Línea base pre-validación (`12` secciones, `7` nodos `[N1]`, `[N2]`, `[N3]`, `[N4]`, `[N5]`, `[N6]`, `[N7]`, EDT `12` tareas con CPM **`12,0` semanas**, `6` riesgos, `$64.696.408` Año 1). |
| **B4.** Presentación a la contraparte | [`04-presentacion-contraparte.md`](04-presentacion-contraparte.md) | Nuevo (`10` diapositivas Marp/Markdown) | Propósito de negociación (objetivo, ideal, mínimo y BATNA), orden por intereses del cliente, `4` objeciones anticipadas. |
| **B5.** Acta de validación con la contraparte | [`05-acta-validacion.md`](05-acta-validacion.md) · [`05-evidencia-transcripcion-validacion.pdf`](05-evidencia-transcripcion-validacion.pdf) | Nuevo (sesión `2026-12-01` anterior a la entrega `2026-12-05` + transcripción PDF `2026-12-03`) | Contraparte `@Kevin81A`, `5` sugerencias convertidas en requisito y clasificadas (`SUG-01`, `SUG-04` aceptadas; `SUG-02`, `SUG-03` negociadas; **`SUG-05` rechazada con argumento técnico**), tabla de impacto cuantificado, confirmación escrita y transcripción oral adjunta (`4` págs.). |
| **B6.** Contrato, TdR y ANS | [`06-contrato-tdr-ans.md`](06-contrato-tdr-ans.md) | `v1.2` propagado desde `B5`/`B7` | `14` elementos con referencia exacta a `B7`, `TdR-01`–`08` con estado `Cumple` + evidencia (incl. CSV contadores por sede) y `ANS-01`–`04` (`RPO <= 12 h`, `P1 <= 20 min`) con ventana, fuente y compensación. |
| **B7.** Propuesta ajustada `v1.1` | [`07-propuesta-tecnica-v1.1.md`](07-propuesta-tecnica-v1.1.md) | Nuevo (`v1.1` del `2026-12-01` tras acta `B5`) | Control de cambios `v1.0 → v1.1`, tabla Antes/Después/Motivo/Impacto, propagación completa a cronograma (`443 h`), presupuesto (`$66.003.112`, `5` pagos `20/10/30/25/15`), matriz de riesgos (`$3.085.000`) y ANS. |
| **Traducción técnica (extra)** | [`english/`](english/README.md) | Nuevo | Espejo completo en inglés de `B1`–`B7` y `README.md`. |

---

## 4. Qué decidí sobre licencias y normatividad

- Se ratifica en `B7` Sec. 11 y `B6` elementos `3` y `7` la cesión escrita de derechos patrimoniales sobre **Fotocopiadora SyP** (`Ley 23/1982` + registro DNDA), `0 %` dependencias copyleft y contratos de **encargado** (**transmisión** de datos bajo `Ley 1581/2012` y `Decreto 1074/2015`) con proveedores nube `[N4]`–`[N7]`.

---

## 5. Autoevaluación de mínimos (`G3-P2` al `100 %`)

- [x] **Comparativo de proveedores (`B1`):** `2` categorías × `3` alternativas reales con enlaces y fecha `2026-11-30`, matriz `5` criterios = `100 %`, TCO `36m` ganador vs. mejor descartado en [`01-comparativo-proveedores.xlsx`](01-comparativo-proveedores.xlsx).
- [x] **Presupuesto Excel (`B2`):** `7` categorías, directo/indirecto, único/recurrente, contingencia `SUMA(P × I)`, margen `15 %` sobre precio, `IVA 19 %` al final, nodos `[N1]`–`[N7]`, flujo `36` meses y control de cambios `v1.0 → v1.1` en [`02-presupuesto-software-hardware.xlsx`](02-presupuesto-software-hardware.xlsx).
- [x] **Propuesta técnica `v1.0` (`B3`):** `12` secciones, diagrama propio de `7` nodos, EDT `12` tareas con ruta crítica (`12,0` sem.) y `6` riesgos en [`03-propuesta-tecnica-v1.0.md`](03-propuesta-tecnica-v1.0.md).
- [x] **Presentación a contraparte (`B4`):** `10` diapositivas con propósito/BATNA y `4` objeciones en [`04-presentacion-contraparte.md`](04-presentacion-contraparte.md).
- [x] **Acta de validación (`B5`):** Fecha `2026-12-01` (anterior a entrega), contraparte distinta al autor, `5` sugerencias clasificadas (incl. `SUG-05` rechazada técnicamente) y confirmación escrita en [`05-acta-validacion.md`](05-acta-validacion.md), con transcripción oral adjunta en [`05-evidencia-transcripcion-validacion.pdf`](05-evidencia-transcripcion-validacion.pdf).
- [x] **Propuesta ajustada `v1.1` (`B7`):** Control de cambios, `4` parámetros ajustados antes/después con impacto en costo, plazo y riesgo propagado a `B2`, `B6` y `G3-P1` en [`07-propuesta-tecnica-v1.1.md`](07-propuesta-tecnica-v1.1.md).
- [x] **Contrato, TdR y ANS (`B6`):** `14` elementos enlazados a `B7`, `TdR-01`–`08` con evidencia y `ANS-01`–`04` (`RPO <= 12 h`, `P1 <= 20 min`) con ventana, medición y compensación.

---

## 6. Historial de trabajo (`4` días calendario distintos)

| Día / Fecha | Qué hice (resumen del commit) |
| :--- | :--- |
| **Día 1 · `2026-11-27`** | Diagrama de despliegue `7` nodos (`B3`), marco inicial contrato-TdR-ANS (`B6`), alineación de nomenclatura `[N1]`–`[N7]`/`POL-*` y espejo inglés Día 1. |
| **Día 2 · `2026-11-30`** | `B1` (`.xlsx` + `.md`), `B2` (`.xlsx` + `.md`), propuesta `v1.0` (`B3`), presentación (`B4`), actualización `B6` y espejo inglés Día 2. |
| **Día 3 · `2026-12-01`** | Sesión de validación real, acta `B5`, propuesta ajustada `v1.1` (`B7`), propagación de ajustes `v1.1` a `B1`, `B2` (`5_Control_Cambios_v1.1`), `B6`, `G3-P1` y espejos en inglés. |
| **Día 4 · `2026-12-04`** | Anexada transcripción PDF de sustentación y validación oral con contraparte (`05-evidencia-transcripcion-validacion.pdf`, sesión `2026-12-03`) y actualizada trazabilidad en `B5` y `README` (ES/EN). |

---

## 7. Fuentes consultadas

- DigitalOcean — Droplets Pricing: <https://www.digitalocean.com/pricing/droplets> — consultado `2026-11-30`.
- Amazon Web Services — Lightsail Pricing: <https://aws.amazon.com/lightsail/pricing/> — consultado `2026-11-30`.
- Vultr — Cloud Compute Pricing: <https://www.vultr.com/pricing/> — consultado `2026-11-30`.
- Backblaze — B2 Cloud Storage Pricing: <https://www.backblaze.com/cloud-storage/pricing> — consultado `2026-11-30`.
- Cloudflare — R2 Object Storage Pricing: <https://developers.cloudflare.com/r2/pricing/> — consultado `2026-11-30`.
- Amazon Web Services — Amazon S3 Pricing: <https://aws.amazon.com/s3/pricing/> — consultado `2026-11-30`.
- UptimeRobot — Solo & Team Plans Pricing: <https://uptimerobot.com/pricing/> — consultado `2026-11-30`.

---

## 8. Uso de inteligencia artificial (declaración obligatoria)

| Herramienta | Para qué la usé | Qué verifiqué o cambié después |
| :--- | :--- | :--- |
| Antigravity (asistente IA) | Generación del script Python `openpyxl` con fórmulas vivas (`B1` y `B2` incl. `5_Control_Cambios_v1.1`), redacción estructurada de `B1`–`B7` y traducción en `english/`. | Verifiqué tarifas públicas vigentes al `2026-11-30`, comprobé cada fórmula CPM (`12,0` sem.), validé cálculos `v1.0 → v1.1` (`$64.696.408 → $66.003.112`, exactitud de `ROUND(Costo/0,85)` e `IVA 19 %`), verifiqué `0` PII y concilié `1:1` con `G3-P1`. |

---

## 9. Declaración de autoría

Declaro que esta entrega es mía, que la base del proyecto de año (**Fotocopiadora SyP**) está declarada y diferenciada en la sección 2, que las fuentes consultadas están en la sección 7 y que puedo explicar en la verificación oral las decisiones, los números y los artefactos de la carpeta.

**Firma (usuario de GitHub y fecha):** `@andressalinasvargas` · `2026-12-01`
