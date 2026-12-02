# README de entrega · Guía 3: Especificaciones Técnicas (`G3-P1`)

> **English version:** [english/README.md](english/README.md)  
> Completar según la plantilla oficial `Plantilla_README_Entrega_G3.md`. No incluye datos personales reales.

---

## 1. Datos de la entrega

| Campo | Valor |
| :--- | :--- |
| Producto | **G3-P1** — Especificaciones técnicas, normatividad, licencias y estimación económica |
| Usuario de GitHub del autor | `@andressalinasvargas` |
| Ficha | `3413974` |
| Caso elegido (nombre del proyecto) | Plataforma Web E-commerce y Servicio Técnico **Fotocopiadora SyP** (`fotocopiadora-syp`) |
| Variante del escenario asignada | **Variante B** (`120` usuarios totales, `30` concurrentes, `2` sedes en Neiva, `99,5 %` disponibilidad, tope Año 1 `$70.000.000 COP`) — *Anexo A oficial; aplicada al 100 % ante ausencia de variante distinta* |
| Enlace a entregas previas (ruta en el fork) | [`G1-P1`](../../../../01-analysis/03-conceptual-model/04-evidence-learning/G1-P1-fotocopiadora-syp/README.md) · [`G2-P1`](../../../06-architecture/04-evidence-learning/G2-P1-fotocopiadora-syp/README.md) · [`G2-P2`](../../../06-architecture/04-evidence-learning/G2-P2-fotocopiadora-syp/README.md) · Par [`G3-P2`](../G3-P2-fotocopiadora-syp/README.md) |
| Cuenta de GitHub que hace los commits | `@andressalinasvargas` |

---

## 2. Origen del insumo y trabajo en equipo

| Pregunta | Respuesta |
| :--- | :--- |
| ¿El proyecto viene de un trabajo en equipo del año? ¿Cuántas personas? | Sí, el caso comercial base **Fotocopiadora SyP** pertenece a un equipo de `2` personas (`@andressalinasvargas` y `@Kevin81A`), manteniendo entregables `G2` y `G3` completamente individuales y diferenciados. |
| ¿Qué parte de los entregables del año es tuya? | El consolidado `G1-P1`/`G1-P2`, el diseño Hexagonal (`24` elementos OO, patrones **Comando** + **Fábrica Abstracta**, `7` componentes) de `G2-P1` y el esquema relacional `12` tablas `3FN` + políticas `POL-*` de `G2-P2`. |
| ¿El trabajo en equipo está diferenciado? ¿Qué hiciste tú y qué el otro compañero? | Totalmente diferenciado: este producto usa Arquitectura Hexagonal, `12` tablas `3FN`, Variante B (`120` usuarios / `2` sedes / `$70M`) y estimación PERT propia (`443 h` ajustadas en `v1.1`), distinto en diseño, base de datos, stack de nube y cálculos respecto a `@Kevin81A`. |
| ¿Los archivos de esta entrega de la Guía 3 los hiciste tú solo? | Sí. Todo el formato `A1`, las `4` fichas `A2`, el referente normativo `A3`, el dimensionamiento `A4`, las condiciones técnicas `A5` y el libro Excel `A6` fueron elaborados de forma individual. |

---

## 3. Qué reutilicé, qué ajusté y qué hice nuevo

| Artefacto (`G3-P1`) | Archivo en esta carpeta | Origen (ruta en mi fork o «nuevo») | Qué ajusté o construí |
| :--- | :--- | :--- | :--- |
| **A1.** Formato de ficha técnica | [`01-formato-ficha-tecnica.md`](01-formato-ficha-tecnica.md) | Nuevo (`v1.0` Día 1 → `v1.1` Día 2 trazado a `G1-P1`, `G2-P1`, `G2-P2`) | Plantilla propia de `16` campos agnóstica de marca bajo `ISO/IEC/IEEE 29148:2018` e `ISO/IEC 25010:2023`, con cantidad/unidad, garantía, observaciones y subtabla medible. |
| **A2.** Fichas técnicas diligenciadas | [`02-fichas-tecnicas-aplicacion.md`](02-fichas-tecnicas-aplicacion.md) | Nuevo (trazado a `G1`, `G2` y Variante B) | `4` fichas completas: `FT-SYP-001` *(software propio)*, `FT-SYP-002` *(servicio BD/S3/monitoreo)*, `FT-SYP-003` *(infraestructura `[N4]`)* y `FT-SYP-004` *(infraestructura `[N5]`/`[N3]`)* con `7`–`8` características medibles c/u y sin marcas como requisito. |
| **A3.** Referente técnico y normativo | [`03-referente-tecnico-normativo.md`](03-referente-tecnico-normativo.md) | Nuevo (`v1.1`, separado de `G2-P2/06-politicas-seguridad-datos.md`) | `6` referentes vigentes (`Ley 1581/2012 + Dec. 1074/2015` transmisión vs. transferencia, `Ley 23/1982`, `Decisión 351/1993`, `WCAG 2.2 AA / ISO 25010:2023`, `Ley 527/1999`, `Ley 1480/2011`) con verificación oficial al `2026-11-30` y separación de `POL-INT/CON/DIS`. |
| **A4.** Dimensionamiento e inventario de licencias | [`04-dimensionamiento-licencias.md`](04-dimensionamiento-licencias.md) | Nuevo + verificación real de `Fotocopiadora-SyP-main` | Matriz Anexo A (`A`–`D`, Variante B), `8` componentes con modelo de cobro, fórmula desde Variante B, costo y obligación de cumplimiento, `11` dependencias Python verificadas + `package.json` `v2.0.0` (`0 %` copyleft) y cesión patrimonial propietaria. |
| **A5.** Condiciones técnicas de capacidad | [`05-condiciones-tecnicas.md`](05-condiciones-tecnicas.md) | Nuevo (desde Variante B y `G3-P2/06-contrato-tdr-ans.md`) | `6` parámetros cuantificados con fórmulas explícitas (`120/30` usuarios, `80 GB SSD + 300 GB S3`, `86 GB/mes`, `99,5 %`, `p95 <= 1,5 s`, `RPO <= 12 h / RTO <= 2 h / P1 <= 20 min`). |
| **A6.** Estimación económica preliminar | [`06-estimacion-economica.xlsx`](06-estimacion-economica.xlsx) · [`06-estimacion-economica.md`](06-estimacion-economica.md) | Nuevo (`3` hojas Excel con fórmulas vivas, propagado `v1.1`) | Esfuerzo PERT `10` ítems (`443 h` = `$30.800.000`), rango `-10%/+25%`, costos `12 m` y `36 m` (`directo/indirecto`, `único/recurrente`), S3 `300 GB`, soporte `7 h/m`, contingencia `7,00 %` (`$3.085.000`), margen `15 %` sobre precio, `IVA 19 %`, total Año 1 **`$66.003.112`** (bajo tope `$70M`, TCO `36m = $92.785.336`). |
| **Traducción técnica (extra)** | [`english/`](english/README.md) | Nuevo | Espejo completo en inglés de toda la documentación Markdown `A1`–`A6` y `README.md`. |

---

## 4. Qué decidí sobre licencias y normatividad

- **Licencia elegida para el software propio:** Licenciamiento **propietario exclusivo** a favor de **Fotocopiadora SyP** con **cesión escrita de derechos patrimoniales** y registro DNDA (`Ley 23/1982` + `Decisión Andina 351/1993`), conservando derechos morales de autoría.
- **Justificación frente al stack real:** Las `11` dependencias Python inventariadas (`8` producción + `3` QA) y el frontend nativo (`0` paquetes npm en producción) usan exclusivamente licencias OSI permisivas (`MIT`, `BSD-3-Clause`, `Apache-2.0`, `Unlicense`), eliminando riesgos de contaminación copyleft (`GPL`/`AGPL`).
- **Protección de datos:** Todo alojamiento o respaldo en proveedores externos (`[N4]`–`[N7]`) se formaliza como **transmisión** mediante contrato de **encargado** de tratamiento (`Ley 1581/2012` y `Decreto 1074/2015`), nunca como transferencia autónoma.

---

## 5. Autoevaluación de mínimos (`G3-P1`)

- [x] **Formato de ficha técnica** propio (`16` campos) con cantidad/unidad, características medibles, normas, garantía y observaciones.
- [x] **4 fichas diligenciadas** (`FT-SYP-001` software propio, `FT-SYP-002` servicio BD/S3/monitoreo, `FT-SYP-003` VPS `[N4]`, `FT-SYP-004` BD/borde `[N5]`/`[N3]`) con `>= 7` características medibles cada una (valor, unidad, método de verificación) y sin marcas comerciales como requisito.
- [x] **Referente técnico normativo** de `6` referentes vigentes (`Ley 1581/2012 + Dec. 1074/2015`, `Ley 23/1982`, `Decisión Andina 351/1993`, `WCAG 2.2 AA / ISO 25010:2023`, `Ley 527/1999`, `Ley 1480/2011`) con enlaces oficiales al `2026-11-30` y separado de políticas internas `POL-*`.
- [x] **Dimensionamiento de licencias** de `8` componentes (`tipo`, `modelo de cobro`, `fórmula desde Variante B`, `costo/periodo`, `obligación de cumplimiento`), inventario de `11` dependencias reales del código y decisión propietaria argumentada.
- [x] **Condiciones técnicas y económicas** (`6` parámetros con fórmula en `A5` y libro Excel [`06-estimacion-economica.xlsx`](06-estimacion-economica.xlsx) con fórmulas vivas a `12` y `36` meses, directos/indirectos, únicos/recurrentes, rango `-10%/+25%`).
- [x] **README completo** sin datos personales reales y enlazado a [`G3-P2-fotocopiadora-syp`](../G3-P2-fotocopiadora-syp/README.md).

---

## 6. Historial de trabajo

| Día / Fecha | Qué hice (resumen del commit) |
| :--- | :--- |
| **Día 1 · `2026-11-27`** | `feat(g3-p1): crear formato A1, referente normativo A3 y README inicial de fotocopiadora-syp` — Estructura inicial `A1`, `A3` y trazabilidad `G1`/`G2`. |
| **Día 1 · `2026-11-27`** | `feat(g3-p1): agregar dimensionamiento de licencias e inventario real FastAPI A4 de fotocopiadora-syp` — Inventario real de `requirements.txt` / `requirements-dev.txt` / `package.json` y parametrización `A`–`D`. |
| **Día 1 · `2026-11-27`** | `fix(g3): alinear nomenclatura de nodos N1-N7, politicas POL y trazabilidad RF/RNF con G2 y diagramas SVG` y `docs(g3): agregar documentacion en ingles Dia 1` — Alineación integral y espejo inglés inicial. |
| **Día 2 · `2026-11-30`** | Cierre integral de `G3-P1`: ajuste `A1`/`A3`/`A4`, creación `A2` (`4` fichas), `A5` (`6` parámetros), `A6` (`.xlsx` con fórmulas vivas + `.md`), `README.md` y espejo completo en `english/`. |
| **Día 3 · `2026-12-01`** | Propagación de acuerdos `v1.1` tras Acta [`05-acta-validacion.md`](../G3-P2-fotocopiadora-syp/05-acta-validacion.md) en `A2` (`FT-SYP-001`/`002`), `A4` (`300 GB`), `A5` (`RPO <= 12 h`, `P1 <= 20 min`) y `A6` (`443 h`, `$66.003.112` Año 1) manteniendo paridad `1:1` con `G3-P2`. |

---

## 7. Fuentes consultadas

- Congreso de la República de Colombia — Ley 1581 de 2012 (Secretaría del Senado): <https://www.secretariasenado.gov.co/senado/basedoc/ley_1581_2012.html> — consultado `2026-11-30`.
- Presidencia de la República — Decreto 1074 de 2015 (SUIN-Juriscol): <https://www.suin-juriscol.gov.co/viewDocument.asp?id=30019935> — consultado `2026-11-30`.
- Congreso de la República de Colombia — Ley 23 de 1982 (Secretaría del Senado): <https://www.secretariasenado.gov.co/senado/basedoc/ley_0023_1982.html> — consultado `2026-11-30`.
- Comunidad Andina — Decisión 351 de 1993: <https://www.comunidadandina.org/StaticFiles/DocOf/DEC351.pdf> — consultado `2026-11-30`.
- Congreso de la República de Colombia — Ley 527 de 1999: <https://www.secretariasenado.gov.co/senado/basedoc/ley_0527_1999.html> — consultado `2026-11-30`.
- Congreso de la República de Colombia — Ley 1480 de 2011: <https://www.secretariasenado.gov.co/senado/basedoc/ley_1480_2011.html> — consultado `2026-11-30`.
- W3C — Web Content Accessibility Guidelines (WCAG) 2.2: <https://www.w3.org/TR/WCAG22/> — consultado `2026-11-30`.
- ISO — ISO/IEC 25010:2023 Software quality models: <https://www.iso.org/standard/78176.html> — consultado `2026-11-30`.

---

## 8. Uso de inteligencia artificial (declaración obligatoria)

| Herramienta | Para qué la usé | Qué verifiqué o cambié después |
| :--- | :--- | :--- |
| Antigravity (asistente IA) | Redacción estructurada de `A1`–`A6`, script Python generador de fórmulas `openpyxl` en [`06-estimacion-economica.xlsx`](06-estimacion-economica.xlsx) y traducción paralela en `english/`. | Verifiqué personalmente las versiones reales en `Fotocopiadora-SyP-main`, los enlaces oficiales de leyes colombianas/ISO/W3C al `2026-11-30`, todas las fórmulas Excel (`100 %` calculadas con `=`, cero valores quemados en totales) y la paridad numérica exacta con `G3-P2`. |

---

## 9. Declaración de autoría

Declaro que esta entrega es mía, que la base del proyecto de año (**Fotocopiadora SyP**) está declarada y diferenciada en la sección 2, que las fuentes consultadas están en la sección 7 y que puedo explicar en la verificación oral las decisiones, los números y los artefactos de la carpeta.

**Firma (usuario de GitHub y fecha):** `@andressalinasvargas` · `2026-12-01`
