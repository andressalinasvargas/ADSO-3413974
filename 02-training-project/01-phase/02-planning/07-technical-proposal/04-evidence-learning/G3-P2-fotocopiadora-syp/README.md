# README de entrega · Guía 3: Propuesta Técnica y Validación (`G3-P2`)

> **English version:** [english/README.md](english/README.md)  
> Completar según la plantilla oficial `Plantilla_README_Entrega_G3.md`. No incluye datos personales reales.

---

## 1. Datos de la entrega

| Campo | Valor |
| :--- | :--- |
| Producto | **G3-P2** — Análisis de proveedores, presupuesto Excel, propuesta técnica `v1.0`, presentación, marco contractual/TdR/ANS y preparación para validación |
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
| ¿El proyecto viene de un trabajo en equipo del año? ¿Cuántas personas? | Sí, el caso comercial base **Fotocopiadora SyP** pertenece a un equipo de `2` personas (`@andressalinasvargas` y `@Kevin81A`), pero todos los artefactos `G2` y `G3` se elaboran de manera individual diferenciada. |
| ¿Qué parte de los entregables del año es tuya? | El consolidado `G1-P1`/`G1-P2`, la Arquitectura Hexagonal (`G2-P1`) y el esquema `PostgreSQL 16` de `12` tablas `3FN` + políticas `POL-*` (`G2-P2`). |
| ¿El trabajo en equipo está diferenciado? ¿Qué hiciste tú y qué el otro compañero? | Totalmente diferenciado: topología propia de `7` nodos `[N1]`–`[N7]`, proveedores reales independientes (`DigitalOcean` + `Backblaze B2` + `UptimeRobot`), Variante B (`$70M` / `120` usuarios / `2` sedes) y cálculo PERT propio. |
| ¿Los archivos de esta entrega de la Guía 3 los hiciste tú solo? | Sí. Todos los archivos de Día 1 y Día 2 (`B1`, `B2`, `B3`, `B4` y `B6`) fueron construidos individualmente. |

---

## 3. Qué reutilicé, qué ajusté y qué hice nuevo (`Día 2` completado; `B5` y `B7` programados `Día 3`)

| Artefacto (`G3-P2`) | Archivo en esta carpeta | Origen (ruta en mi fork o «nuevo») | Qué ajusté o construí |
| :--- | :--- | :--- | :--- |
| **B1.** Análisis comparativo de proveedores | [`01-comparativo-proveedores.xlsx`](01-comparativo-proveedores.xlsx) · [`01-comparativo-proveedores.md`](01-comparativo-proveedores.md) | Nuevo (`4` hojas Excel con fórmulas vivas, precios al `2026-11-30`) | `2` categorías (`VPS App/BD` y `Respaldos S3`), `3` alternativas reales c/u (`DigitalOcean`, `Lightsail`, `Vultr`; `Backblaze B2`, `Cloudflare R2`, `AWS S3`), matriz `5` criterios = `100 %`, TCO `36m` ganador y mejor descartado. |
| **B2.** Presupuesto de software y hardware | [`02-presupuesto-software-hardware.xlsx`](02-presupuesto-software-hardware.xlsx) · [`02-presupuesto-resumen.md`](02-presupuesto-resumen.md) | Nuevo (`4` hojas Excel con fórmulas vivas, trazado `1:1` a `A6` y `B3`) | `7` categorías, directo/indirecto, único/recurrente, contingencia ligada `1:1` a `2_Matriz_Riesgos` (`$3.225.000` = `7,50 %`), margen `15 %` sobre precio (`=Costo/(1-0,15)`), `IVA 19 %` al cierre, columna `[N1]`–`[N7]` (`[N1]`/`[N2]` `$0`), Año 1 **`$64.696.408`** (bajo `$70M`). |
| **B3.** Propuesta técnica documentada `v1.0` | [`03-propuesta-tecnica-v1.0.md`](03-propuesta-tecnica-v1.0.md) · [`03-diagrama-arquitectura-despliegue-g3.svg`](03-diagrama-arquitectura-despliegue-g3.svg) | Diagrama evolucionado desde [`G2-P1/05-vista-despliegue.svg`](../../../06-architecture/04-evidence-learning/G2-P1-fotocopiadora-syp/05-vista-despliegue.svg) + Documento `v1.0` nuevo | `12` secciones completas, diagrama de `7` nodos (`[N1]`, `[N2]`, `[N3]`, `[N4]`, `[N5]`, `[N6]`, `[N7]`), EDT de `12` tareas con CPM y **ruta crítica de `12,0` semanas**, matriz de `6` riesgos idéntica a `B2`, plan de pagos y garantías. |
| **B4.** Presentación a la contraparte | [`04-presentacion-contraparte.md`](04-presentacion-contraparte.md) | Nuevo (`10` diapositivas Marp/Markdown) | Propósito de negociación (objetivo, ideal, mínimo y BATNA), orden por intereses del cliente, cifras idénticas a `B2`/`B3` y `4` objeciones anticipadas. |
| **B5.** Acta de validación con la contraparte | *Programado **Día 3** (`2026-12-01`–`2026-12-04`, antes de la entrega)* | Pendiente reunión de validación | Contraparte distinta al autor, `>= 4` sugerencias clasificadas (incl. `>= 1` rechazada) y `>= 2` ajustes de parámetros con impacto en costo/plazo. |
| **B6.** Contrato, TdR y ANS | [`06-contrato-tdr-ans.md`](06-contrato-tdr-ans.md) | Nuevo (`v1.0` Día 1 → `v1.1` Día 2 trazado a `B3`) | `14` elementos con referencia de sección en `B3`, `TdR-01`–`TdR-08` con estado `Cumple` + evidencia, y `ANS-01`–`ANS-04` con ventana, fuente `[N7]`/`[N6]` y créditos de servicio. |
| **B7.** Propuesta ajustada `v1.1` | *Programado **Día 3** (`2026-12-01`–`2026-12-04`)* | Pendiente tras `B5` | Integración de ajustes acordados en `B5`, control de cambios y propagación exacta a `B2` y `B6`. |
| **Traducción técnica (extra)** | [`english/`](english/README.md) | Nuevo | Espejo completo en inglés de `B1`–`B4`, `B6` y `README.md`. |

---

## 4. Qué decidí sobre licencias y normatividad

- Se ratifica en `B3` Sec. 11 y `B6` elementos `3` y `7` la cesión escrita de derechos patrimoniales sobre **Fotocopiadora SyP** (`Ley 23/1982` + registro DNDA), dependencias `100 %` permisivas (`0 %` copyleft) y contratación de proveedores nube (`DigitalOcean`, `Backblaze B2`, `UptimeRobot`) bajo cláusula de **encargado** (**transmisión** de datos bajo `Ley 1581/2012` y `Decreto 1074/2015`).

---

## 5. Autoevaluación de mínimos (`G3-P2` al cierre del Día 2)

- [x] **Comparativo de proveedores (`B1`):** `2` categorías × `3` alternativas reales con enlaces y fecha `2026-11-30`, matriz `5` criterios = `100 %`, TCO `36m` ganador vs. mejor descartado en [`01-comparativo-proveedores.xlsx`](01-comparativo-proveedores.xlsx).
- [x] **Presupuesto Excel (`B2`):** `7` categorías, directo/indirecto, único/recurrente, contingencia `SUMA(P × I)`, margen `15 %` sobre precio, `IVA 19 %` al final y trazabilidad `[N1]`–`[N7]` en [`02-presupuesto-software-hardware.xlsx`](02-presupuesto-software-hardware.xlsx).
- [x] **Propuesta técnica `v1.0` (`B3`):** `12` secciones, diagrama propio de `7` nodos, EDT `12` tareas con ruta crítica (`12,0` sem.) y `6` riesgos en [`03-propuesta-tecnica-v1.0.md`](03-propuesta-tecnica-v1.0.md).
- [x] **Presentación a contraparte (`B4`):** `10` diapositivas con propósito/BATNA y `4` objeciones en [`04-presentacion-contraparte.md`](04-presentacion-contraparte.md).
- [x] **Contrato, TdR y ANS (`B6`):** `14` elementos ligados a `B3`, `TdR-01`–`08` con evidencia y `ANS-01`–`04` con ventana, medición y compensación.
- [ ] **Validación (`B5`) y Propuesta ajustada `v1.1` (`B7`):** *Programados para el **Día 3** (`2026-12-01`–`2026-12-04`) antes del cierre `2026-12-05 06:00 a. m.`*

---

## 6. Historial de trabajo

| Día / Fecha | Qué hice (resumen del commit) |
| :--- | :--- |
| **Día 1 · `2026-11-27`** | `feat(g3-p2): crear diagrama de despliegue 7 nodos B3, marco contrato-TdR-ANS B6 y README inicial`, `fix(g3): alinear nomenclatura...` y `docs(g3): agregar documentacion en ingles Dia 1`. |
| **Día 2 · `2026-11-30`** | Creación de `B1` (`.xlsx` + `.md`), `B2` (`.xlsx` + `.md`), `B3` (`03-propuesta-tecnica-v1.0.md`), `B4` (`04-presentacion-contraparte.md`), actualización `B6`, `README.md` y espejo completo en `english/`. |
| **Día 3 · *(programado `2026-12-01`–`2026-12-04`)* ** | Reunión de validación real con contraparte, acta `B5` y propuesta ajustada `v1.1` (`B7`) propagando cambios en `B2`/`B6`. |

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
| Antigravity (asistente IA) | Generación del script Python `openpyxl` con fórmulas vivas para `B1` y `B2`, redacción técnica de `B1`–`B4`/`B6` y traducción paralela en `english/`. | Verifiqué en la web las tarifas reales vigentes de DigitalOcean, Lightsail, Vultr, Backblaze B2, Cloudflare R2, AWS S3 y UptimeRobot al `2026-11-30`, comprobé cada cálculo CPM de ruta crítica (`12,0` sem.), validé la fórmula de margen sobre precio (`=Costo/(1-0,15)`) e `IVA 19 %` al cierre, y concilié `1:1` los totales con `G3-P1`. |

---

## 9. Declaración de autoría

Declaro que esta entrega es mía, que la base del proyecto de año (**Fotocopiadora SyP**) está declarada y diferenciada en la sección 2, que las fuentes consultadas están en la sección 7 y que puedo explicar en la verificación oral las decisiones, los números y los artefactos de la carpeta.

**Firma (usuario de GitHub y fecha):** `@andressalinasvargas` · `2026-11-30`
