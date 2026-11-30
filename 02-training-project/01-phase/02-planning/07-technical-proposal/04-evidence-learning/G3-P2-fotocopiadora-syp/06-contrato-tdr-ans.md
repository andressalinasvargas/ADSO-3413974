# B6 · Marco Contractual, Términos de Referencia (TdR) y Acuerdos de Nivel de Servicio (ANS) — Fotocopiadora SyP

> **English version:** [english/06-contract-tor-sla.md](english/06-contract-tor-sla.md)  
> **Propósito:** Definir la estructura contractual completa (`14` elementos esenciales trazados a [`03-propuesta-tecnica-v1.0.md`](03-propuesta-tecnica-v1.0.md)), los Términos de Referencia técnicos específicos (`TdR-01`–`TdR-08` con evaluación de cumplimiento y evidencia) y los Acuerdos de Nivel de Servicio medibles (`ANS-01`–`ANS-04` con ventana, fuente de medición y créditos/compensación) para **Fotocopiadora SyP** bajo **Variante B**, trazados `1:1` a los `7` nodos de [`03-diagrama-arquitectura-despliegue-g3.svg`](03-diagrama-arquitectura-despliegue-g3.svg).

---

## 1. Elementos esenciales del contrato (`14` componentes trazados a `B3 v1.0`)

| # | Elemento contractual | Contenido mínimo obligatorio para Fotocopiadora SyP | Sección en `B3` (`v1.0`) | Evidencia / artefacto vinculado |
|---:|---|---|---|---|
| **1** | **Partes contratantes y objeto** | Identificación de **Fotocopiadora SyP** (Contratante) y Contratista; objeto dirigido al diseño, construcción, despliegue e implantación del portal web e-commerce y servicio técnico con reporte de contadores (`2` sedes). | Sec. 1 y 2 | [`03-propuesta-tecnica-v1.0.md`](03-propuesta-tecnica-v1.0.md) |
| **2** | **Alcance funcional y exclusiones explícitas** | Inclusión de `12 RF`, `8 RNF`, `12` tablas `PostgreSQL 16`, nodos `[N3]`–`[N7]`; exclusión de ERP externos y hardware cliente/admin (`[N1]` y `[N2]` `$0`). | Sec. 3 | [`00-insumo-srs-base.md`](../../../../01-analysis/03-conceptual-model/04-evidence-learning/G1-P1-fotocopiadora-syp/00-insumo-srs-base.md) |
| **3** | **Propiedad intelectual y licenciamiento** | Cesión escrita de derechos patrimoniales sobre código fuente, DDL, vistas y manuales con registro DNDA (`Ley 23/1982`, `Decisión 351/1993`); atribuciones OSI (`MIT`/`BSD`/`Apache-2.0`, `0 %` copyleft). | Sec. 5 y 11 | [`04-dimensionamiento-licencias.md`](../G3-P1-fotocopiadora-syp/04-dimensionamiento-licencias.md) |
| **4** | **Cronograma e hitos de entrega verificables** | EDT de `12` tareas (`T01`–`T12`), ruta crítica de **`12,0` semanas** y `5` hitos verificables (`H1`–`H5`) contra actas de aceptación. | Sec. 6 | Matriz CPM en `B3` Sec. 6.1 |
| **5** | **Valor del contrato, impuestos y forma de pago** | Oferta Año 1 **`$64.696.408 COP`** (`IVA 19 %` incluido, bajo tope `$70M`), pagos `30 % / 30 % / 25 % / 15 %` contra hitos `H1`, `H2`, `H3` y `H5`. | Sec. 8 | [`02-presupuesto-software-hardware.xlsx`](02-presupuesto-software-hardware.xlsx) |
| **6** | **Acuerdos de Nivel de Servicio (ANS)** | Compromisos cuantitativos `ANS-01` (`99,5 %`), `ANS-02` (`p95 <= 1,5 s`), `ANS-03` (`RPO <= 24 h`) y `ANS-04` (`P1 <= 30 min`, `RTO <= 2 h`). | Sec. 10 | Sección 3 de este documento |
| **7** | **Protección de datos y confidencialidad (`Ley 1581/2012`)** | Reserva confidencial, rol explícito de proveedores `[N4]`–`[N7]` como **encargados** (**transmisión** bajo `Decreto 1074/2015`, no transferencia autónoma) y prohibición de uso secundario de datos. | Sec. 5 y 11 | [`03-referente-tecnico-normativo.md`](../G3-P1-fotocopiadora-syp/03-referente-tecnico-normativo.md) |
| **8** | **Seguridad de la información y auditoría** | `TLS 1.3` (`[N3]`), `BCrypt`, `PyJWT` `HttpOnly` (`[N4]`), red privada `TCP 5432` (`[N5]`), backups `AES-256` (`[N6]`) y auditoría de políticas `POL-INT/CON/DIS`. | Sec. 4 y 5 | [`06-politicas-seguridad-datos.md`](../../../06-architecture/04-evidence-learning/G2-P2-fotocopiadora-syp/06-politicas-seguridad-datos.md) |
| **9** | **Garantía técnica y soporte post-implantación** | Garantía correctiva de **`6` meses** sobre defectos atribuibles al código fuente + `6 h/mes` de soporte preventivo/correctivo durante Año 1 (`$4.680.000 COP/año` en `B2`). | Sec. 10 | Matriz de severidad `P1`–`P3` (Sec. 3) |
| **10** | **Capacitación y transferencia de conocimiento** | `12 h` de capacitación práctica en catálogo, cotizaciones, órdenes de servicio y contadores para personal de las `2` sedes en Neiva + `8 h` en elaboración de manuales. | Sec. 7 y 8 | Partidas `5.1` y `5.2` de `B2` |
| **11** | **Gestión de control de cambios** | Solicitud escrita, análisis de impacto técnico/económico/CPM y acta de aprobación bilateral previa para cambios posteriores a `v1.1`. | Sec. 11 | Control de cambios `B5`/`B7` (Día 3) |
| **12** | **Obligaciones del Contratante y Contratista** | SyP suministra catálogo en Semana 2 y accesos DNS/pasarela (`R-01`); Contratista entrega código probado, limpio y documentado sin marcas impuestas (`A2`). | Sec. 3 y 9 | Supuestos `B3` y acta `B5` |
| **13** | **Penalidades, créditos de servicio y fuerza mayor** | Esquema progresivo de créditos (`5 %`–`15 %` de la cuota mensual de soporte) ante incumplimiento de `ANS-01`–`ANS-04`, excluyendo fuerza mayor y ventanas de mantenimiento pactadas. | Sec. 10 | Columna de compensación en Sec. 3 |
| **14** | **Terminación, reversibilidad y solución de controversias** | Arreglo directo (`15` días hábiles) y entrega íntegra garantizada de repositorio Git, esquema SQL `PostgreSQL`, volcados y CSV en cualquier terminación sin retención ni vendor lock-in. | Sec. 11 | Portabilidad `A4` y Sec. 11 `B3` |

---

## 2. Términos de Referencia técnicos específicos (`TdR-01` – `TdR-08` con evaluación y evidencia)

| Código TdR | Título del requerimiento técnico | Especificación exigible al sistema Fotocopiadora SyP | Traza `G1`/`G2`/`G3` | Estado | Evidencia objetiva de verificación |
|---|---|---|---|---|---|
| **`TdR-01`** | **Catálogo comercial, compatibilidad e insumos** | Publicación paginada (`12` ítems), relación M:N equipo-insumo (`compatibilidad_producto` con `ck_comp_distintos`), comparación y carrito (`precio_cop >= 0`, contingencia `localStorage`). | `RF-01`–`04`, `RNF-01/06` \| `[N1],[N3],[N4]` | **Cumple** | `FT-SYP-001` (#8), DDL `compatibilidad_producto`, E2E `Playwright`. |
| **`TdR-02`** | **Gestión transaccional de pedidos y pagos** | Registro atómico `pedido`/`detalle_pedido` con snapshot `precio_unitario_pactado`, recálculo en servidor (`subtotal`, `iva`, `total` `ck_ped_tot`) y bloqueo doble envío. | `RF-05`, `POL-INT-03`, `Ley 1480/2011` \| `[N4],[N5]` | **Cumple** | `B3` Sec. 4, `pytest` endpoint pedidos, `05-script-creacion.sql`. |
| **`TdR-03`** | **Motor de cotizaciones formales e imprimibles** | Código único `codigo_cotizacion`, vigencia `1..90` días (`ck_cot_vig`), enmascaramiento PII `is_owner` y despacho vía **Fábrica Abstracta** (`IFabricaEntregaComercial`). | `RF-06`, `POL-CON-03`, `Ley 527/1999` \| `[N4],[N5]` | **Cumple** | `FT-SYP-001` (#5), `02-diagrama-clases.svg`, `pytest` `is_owner`. |
| **`TdR-04`** | **Servicio técnico y reporte mensual contadores** | Solicitudes técnicas con `codigo_seguimiento` y reporte único mensual por cliente/equipo (`reporte_contador`, `uk_rep_usuario_eq_mes`, `contador >= 0`). | `RF-09`, `RF-10`, `G2-P2` \| `[N1],[N4],[N5]` | **Cumple** | `FT-SYP-001` (#6), prueba SQL duplicada rechazada por `uk_rep_usuario_eq_mes`. |
| **`TdR-05`** | **Contacto, notificaciones y exportación segura** | Buzón (`mensaje_contacto`), canal WhatsApp, entidad débil `notificacion`, panel `[N2]` `2` sedes y CSV sanitizado (`ExportadorCsvSeguro` bloquea `=,+,-,@`). | `RF-07,08,11,12` \| `[N2],[N4],[N5]` | **Cumple** | `FT-SYP-001` (#4,#7), prueba unitaria `ExportadorCsvSeguro`. |
| **`TdR-06`** | **Arquitectura Hexagonal y topología `7` nodos** | Núcleo `24` OO (**Comando** + **Fábrica Abstracta**), `PostgreSQL 16` (`12` tablas `3FN`) y despliegue en `[N1]`–`[N7]` portable con Docker sin lock-in. | `G2-P1` \| `[N1]`–`[N7]` | **Cumple** | `B3` Sec. 4, `03-diagrama-arquitectura-despliegue-g3.svg`, `B1`. |
| **`TdR-07`** | **Seguridad, privacidad y accesibilidad `WCAG 2.2 AA`** | `TLS 1.3` (`[N3]`), `BCrypt`, `PyJWT HttpOnly` (`[N4]`), `TCP 5432` cerrado al público (`[N5]`), `AES-256` (`[N6]`), `Ley 1581/2012` y `WCAG 2.2 AA`. | `RNF-02,03,05`, `POL-CON` \| `[N3]`–`[N6]` | **Cumple** | `FT-SYP-004` (#3–#6), escaneo `nmap`, `openssl`, `axe-core >= 90`. |
| **`TdR-08`** | **Calidad QA, automatización y localización `es-CO`** | Cobertura `pytest` + `httpx`, `Playwright`, `node --check`, formato monetario `es-CO`/`COP`, capacitación `2` sedes (`12 h`) y manuales (`8 h`). | `RNF-07,08`, `A4` \| `[N4],[N5]` | **Cumple** | `FT-SYP-001` (#3,#8), reporte CI, partidas `5.1`–`5.2` en `B2`. |

---

## 3. Acuerdos de Nivel de Servicio medibles (`ANS-01` – `ANS-04`)

| Código ANS | Indicador clave (KPI) | Variante A (Ref.) | **Variante B (Comprometido)** | Variante D (Ref.) | Ventana de medición | Fuente de medición (`[N7]` / Logs) | Compensación / crédito por incumplimiento |
|---|---|---:|---:|---:|---|---|---|
| **`ANS-01`** | **Disponibilidad mensual operativa** | `99,0 %` (`<= 7,3 h/m`) | **`>= 99,5 %`** (`<= 3,6 h/m`) | `99,9 %` (`<= 43 min/m`) | Mensual (`730 h`, excluye mantenimiento pactado `dom 01:00–04:00 COT`) | Sondeo `HTTPS` cada `60 s` desde **`[N7]`** hacia **`[N3]` → `[N4]` → `[N5]`** | `99,0%–99,49%`: **5 %** crédito mensual soporte; `<99,0%`: **15 %** crédito + RCA escrito. |
| **`ANS-02`** | **Latencia de respuesta API (`p95`)** | `<= 2,0 s` | **`<= 1,5 s`** (`nominal <= 600 ms`) | `<= 800 ms` | Mensual sobre `100 %` peticiones API bajo `<= 30` concurrentes | Logs reverse proxy **`[N3]`** + telemetry endpoint **`[N7]`** | `>1,5 s` sostenido `>4 h`: plan ajuste en `5` días hábiles; reincidencia: **5 %** crédito. |
| **`ANS-03`** | **Punto Objetivo de Recuperación (`RPO`)** | `<= 24 h` | **`<= 24 h`** (copia diaria `02:00 COT`) | `<= 15 min` | Diaria con auditoría mensual de ciclo de vida (`30` días) | Bitácora cron `pg_dump` + hash objeto `AES-256` en **`[N6]`** | Falla de copia `>48 h`: remediación prioritaria `<4 h` + **10 %** crédito si hubo pérdida de datos. |
| **`ANS-04`** | **Atención de incidentes y recuperación (`RTO`)** | Resp. `<= 1 h`; `RTO <= 8 h` | **`P1 <= 30 min`; `RTO <= 2 h`** | `P1 <= 15 min`; `RTO <= 30 min` | Por incidente + simulacro mensual cronometrado (`POL-DIS-02`) | Tickets de alerta **`[N7]`** + acta ensayo restauración **`[N6]` → `[N5]`** | Desvío en `P1` o `RTO > 2 h`: **10 %** crédito por incidente (tope `20 %` mes). |

### Niveles de severidad de incidentes asociados a `ANS-04`

| Prioridad | Definición operativa en Fotocopiadora SyP | Primera respuesta (Variante B) | Objetivo mitigación / restauración |
|---|---|---:|---:|
| **`P1` — Crítico** | Caída total de `[N3]` / `[N4]`, indisponibilidad de PostgreSQL `[N5]` o incidente con exposición potencial de datos. | **`<= 30 min`** | **`<= 2 h` (`RTO`)** |
| **`P2` — Alto** | Falla de módulo crítico en `[N4]` (pedidos, cotizaciones o contadores) con el resto del portal operativo. | `<= 2 h` | `<= 6 h` |
| **`P3` — Medio** | Degradación parcial no bloqueante, detalle visual responsivo o falla menor sin pérdida operativa. | `<= 8 h` hábiles | Próxima ventana (`<= 48 h`) |
