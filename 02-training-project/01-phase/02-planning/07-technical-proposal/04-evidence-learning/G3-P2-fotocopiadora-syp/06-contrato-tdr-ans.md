# B6 · Marco Contractual, Términos de Referencia (TdR) y Acuerdos de Nivel de Servicio (ANS) — Fotocopiadora SyP (`v1.2`)

> **English version:** [english/06-contract-tor-sla.md](english/06-contract-tor-sla.md)  
> **Propósito:** Consolidar los `14` elementos esenciales del contrato trazados a [`07-propuesta-tecnica-v1.1.md`](07-propuesta-tecnica-v1.1.md) (`B7 v1.1` tras el Acta [`05-acta-validacion.md`](05-acta-validacion.md) del `2026-12-01`), la matriz evaluada de Términos de Referencia (`TdR-01`–`TdR-08`) y los Acuerdos de Nivel de Servicio definitivos (`ANS-01`–`ANS-04` con `RPO <= 12 h` y `P1 <= 20 min`), trazados `1:1` a [`03-diagrama-arquitectura-despliegue-g3.svg`](03-diagrama-arquitectura-despliegue-g3.svg).

---

## 1. Elementos esenciales del contrato (`14` componentes trazados a `B7 v1.1` / `B3 v1.0`)

| # | Elemento contractual | Contenido obligatorio ajustado tras Acta `B5` (`2026-12-01`) | Sección en `B7` (`v1.1`) | Evidencia / artefacto vinculado |
|---:|---|---|---|---|
| **1** | **Partes contratantes y objeto** | **Fotocopiadora SyP** (Contratante) y Contratista; diseño, construcción, despliegue e implantación de plataforma web e-commerce y servicio técnico con reporte mensual de contadores (`2` sedes Neiva). | Sec. 1 y 2 | [`07-propuesta-tecnica-v1.1.md`](07-propuesta-tecnica-v1.1.md) |
| **2** | **Alcance funcional y exclusiones explícitas** | Inclusión de `12 RF`, `8 RNF`, `12` tablas `PostgreSQL 16`, nodos `[N3]`–`[N7]` separados (`SUG-05` rechazada) y filtro/CSV de contadores por sede (`SUG-04`); exclusión de ERP externos y hardware cliente/admin (`[N1]`/`[N2]` `$0`). | Sec. 3 | [`00-insumo-srs-base.md`](../../../../01-analysis/03-conceptual-model/04-evidence-learning/G1-P1-fotocopiadora-syp/00-insumo-srs-base.md) |
| **3** | **Propiedad intelectual y licenciamiento** | Cesión escrita de derechos patrimoniales sobre código fuente, DDL, vistas y manuales con registro DNDA (`Ley 23/1982`, `Decisión 351/1993`); atribuciones OSI (`MIT`/`BSD`/`Apache-2.0`, `0 %` copyleft). | Sec. 5 y 11 | [`04-dimensionamiento-licencias.md`](../G3-P1-fotocopiadora-syp/04-dimensionamiento-licencias.md) |
| **4** | **Cronograma e hitos de entrega verificables** | EDT de `12` tareas (`T01`–`T12`), ruta crítica de **`12,0` semanas** y hitos verificables (`H1`, `H1B`, `H2`, `H3`, `H4`, `H5`) con validación intermedia en `T02`. | Sec. 6 | Matriz CPM en `B7` Sec. 6 |
| **5** | **Valor del contrato, impuestos y forma de pago** | Valor Año 1 **`$66.003.112 COP`** (`IVA 19 %` incluido, bajo tope `$70M`), dividido en **`5` desembolsos (`20 % H1 / 10 % T02 / 30 % H2 / 25 % H3 / 15 % H5`)** según `SUG-03`. | Sec. 8 | [`02-presupuesto-software-hardware.xlsx`](02-presupuesto-software-hardware.xlsx) |
| **6** | **Acuerdos de Nivel de Servicio (ANS)** | Métricas comprometidas `ANS-01` (`>= 99,5 %`), `ANS-02` (`p95 <= 1,5 s`), **`ANS-03` (`RPO <= 12 h`)** y **`ANS-04` (`P1 <= 20 min`, `RTO <= 2 h`)**. | Sec. 10 | Sección 3 de este documento |
| **7** | **Protección de datos y confidencialidad (`Ley 1581/2012`)** | Reserva confidencial, rol explícito de `[N4]`–`[N7]` como **encargados** (**transmisión** bajo `Decreto 1074/2015`, nunca transferencia autónoma) y borrado/inactivación a solicitud. | Sec. 5 y 11 | [`03-referente-tecnico-normativo.md`](../G3-P1-fotocopiadora-syp/03-referente-tecnico-normativo.md) |
| **8** | **Seguridad de la información y auditoría** | `TLS 1.3` (`[N3]`), `BCrypt`, `PyJWT` `HttpOnly` (`[N4]`), red privada `TCP 5432` aislada (`[N5]`), doble backup `AES-256` (`[N6]`) y políticas `POL-INT/CON/DIS`. | Sec. 4 y 5 | [`06-politicas-seguridad-datos.md`](../../../06-architecture/04-evidence-learning/G2-P2-fotocopiadora-syp/06-politicas-seguridad-datos.md) |
| **9** | **Garantía técnica y soporte post-implantación** | Garantía correctiva de **`6` meses** sobre defectos del código + **`7 h/mes`** (`$5.460.000/año`) de soporte operativo preventivo/correctivo durante Año 1 (`SUG-02`). | Sec. 10 | Matriz de severidad `P1`–`P3` (Sec. 3) |
| **10** | **Capacitación y transferencia de conocimiento** | `12 h` de capacitación práctica en las `2` sedes de Neiva (incluyendo uso del filtro y CSV de contadores por sede) + `8 h` de manuales técnicos y de usuario. | Sec. 7 | Partidas `5.1` y `5.2` de `B2` |
| **11** | **Gestión de control de cambios** | Procedimiento bilateral de solicitud, evaluación de impacto en costo/plazo y acta aprobada para cambios posteriores a `v1.1`. | Sec. 0 y 11 | [`05-acta-validacion.md`](05-acta-validacion.md) |
| **12** | **Obligaciones del Contratante y Contratista** | SyP suministra catálogo CSV en Semana 2 y accesos DNS/pasarela (`R-01`); Contratista entrega software probado sin marcas impuestas (`A2`). | Sec. 3 y 9 | Supuestos `B7` y acta `B5` |
| **13** | **Penalidades, créditos de servicio y fuerza mayor** | Créditos progresivos (`5 %`–`15 %` sobre la mensualidad de soporte) ante desvío en `ANS-01`–`ANS-04`, excluyendo fuerza mayor y ventanas pactadas. | Sec. 10 | Columna compensación Sec. 3 |
| **14** | **Terminación, reversibilidad y solución de controversias** | Arreglo directo (`15` días hábiles) y entrega garantizada de código Git, DDL SQL, volcados `pg_dump` y archivos CSV sin retención ni lock-in. | Sec. 11 | Portabilidad `A4` y `B7` Sec. 11 |

---

## 2. Términos de Referencia técnicos específicos (`TdR-01` – `TdR-08`)

| Código TdR | Título del requerimiento técnico | Especificación exigible al sistema Fotocopiadora SyP | Traza `G1`/`G2`/`G3` | Estado | Evidencia objetiva de verificación |
|---|---|---|---|---|---|
| **`TdR-01`** | **Catálogo comercial, compatibilidad e insumos** | Publicación paginada (`12` ítems), relación M:N (`compatibilidad_producto` `ck_comp_distintos`), comparador y carrito (`localStorage`). | `RF-01`–`04`, `RNF-01/06` \| `[N1],[N3],[N4]` | **Cumple** | `FT-SYP-001` (#8), DDL SQL, E2E `Playwright`. |
| **`TdR-02`** | **Gestión transaccional de pedidos y pagos** | Registro atómico `pedido`/`detalle_pedido` con snapshot `precio_unitario_pactado`, recálculo servidor (`ck_ped_tot`) y bloqueo doble envío. | `RF-05`, `POL-INT-03`, `Ley 1480/2011` \| `[N4],[N5]` | **Cumple** | `B7` Sec. 4, `pytest` pedidos, `05-script-creacion.sql`. |
| **`TdR-03`** | **Motor de cotizaciones formales e imprimibles** | Código único `codigo_cotizacion`, vigencia `1..90` días (`ck_cot_vig`), `is_owner` PII y despacho **Fábrica Abstracta** (`IFabricaEntregaComercial`). | `RF-06`, `POL-CON-03`, `Ley 527/1999` \| `[N4],[N5]` | **Cumple** | `FT-SYP-001` (#5), `02-diagrama-clases.svg`, `pytest`. |
| **`TdR-04`** | **Servicio técnico y reporte mensual contadores** | Solicitudes `solicitud_servicio` con código seguimiento y reporte único mensual (`reporte_contador`, `uk_rep_usuario_eq_mes`, `>= 0`). | `RF-09`, `RF-10`, `G2-P2` \| `[N1],[N4],[N5]` | **Cumple** | `FT-SYP-001` (#6), test SQL `uk_rep_usuario_eq_mes`. |
| **`TdR-05`** | **Contacto, notificaciones y exportación segura por sede** | Buzón contacto, WhatsApp, `notificacion`, panel `[N2]` `2` sedes y **filtro + CSV sanitizado de histórico mensual de contadores por sede (`SUG-04`, `ExportadorCsvSeguro`)**. | `RF-07,08,11,12` \| `[N2],[N4],[N5]` | **Cumple** | `FT-SYP-001` (#4,#7,#9), `B5 SUG-04`, tests unitarios CSV. |
| **`TdR-06`** | **Arquitectura Hexagonal y `7` nodos separados** | Núcleo `24` OO (**Comando** + **Fábrica Abstracta**), `PostgreSQL 16` (`12` tablas `3FN`) y despliegue `[N1]`–`[N7]` con `[N4]` y `[N5]` separados (`SUG-05` rechazada). | `G2-P1` \| `[N1]`–`[N7]` | **Cumple** | `B7` Sec. 4, `03-diagrama-arquitectura-despliegue-g3.svg`, `B1`. |
| **`TdR-07`** | **Seguridad, privacidad y accesibilidad `WCAG 2.2 AA`** | `TLS 1.3` (`[N3]`), `BCrypt`, `PyJWT HttpOnly` (`[N4]`), `TCP 5432` aislado (`[N5]`), doble copia `AES-256` (`[N6]`), `Ley 1581` y `WCAG 2.2 AA`. | `RNF-02,03,05`, `POL-CON` \| `[N3]`–`[N6]` | **Cumple** | `FT-SYP-004` (#3–#6), `nmap`, `openssl`, `axe-core >= 90`. |
| **`TdR-08`** | **Calidad QA, automatización y localización `es-CO`** | Suite `pytest` + `httpx`, `Playwright`, `node --check`, formato `es-CO`/`COP`, capacitación `2` sedes (`12 h`) y manuales (`8 h`). | `RNF-07,08`, `A4` \| `[N4],[N5]` | **Cumple** | `FT-SYP-001` (#3,#8), reporte CI, partidas `5.1`–`5.2` `B2`. |

---

## 3. Acuerdos de Nivel de Servicio definitivos (`ANS-01` – `ANS-04` tras validación `B5`)

| Código ANS | Indicador clave (KPI) | Variante A (Ref.) | **Variante B (`v1.1` Pactado)** | Variante D (Ref.) | Ventana de medición | Fuente de medición (`[N7]` / `[N6]`) | Compensación / crédito por incumplimiento |
|---|---|---:|---:|---:|---|---|---|
| **`ANS-01`** | **Disponibilidad mensual operativa** | `99,0 %` | **`>= 99,5 %`** (`<= 3,6 h/m`) | `99,9 %` | Mensual (`730 h`, excl. mantenimiento `dom 01:00–04:00 COT`) | Sondeo `HTTPS` cada `60 s` desde **`[N7]`** sobre **`[N3]` → `[N4]` → `[N5]`** | `99,0%–99,49%`: **5 %** crédito mensual soporte; `<99,0%`: **15 %** crédito + RCA. |
| **`ANS-02`** | **Latencia de respuesta API (`p95`)** | `<= 2,0 s` | **`<= 1,5 s`** (`nominal <= 600 ms`) | `<= 800 ms` | Mensual sobre `100 %` tráfico API (`<= 30` conc.) | Logs proxy **`[N3]`** + telemetría **`[N7]`** | `>1,5 s` sostenido `>4 h`: plan ajuste en `5` días; reincidencia: **5 %** crédito. |
| **`ANS-03`** | **Punto Objetivo de Recuperación (`RPO` · `SUG-01`)** | `<= 24 h` | **`<= 12 h`** *(`02:00` y `14:00 COT` · `300 GB`)* | `<= 15 min` | Diaria (`2` cortes/día) + auditoría retención `30` días | Bitácora cron `pg_dump` + hash `AES-256` en **`[N6]`** | Falla `>24 h` sin volcado: remediación `<4 h` + **10 %** crédito si hubo pérdida de datos. |
| **`ANS-04`** | **Atención crítica `P1` y recuperación (`RTO` · `SUG-02`)** | `<= 1 h` / `8 h` | **`P1 <= 20 min`; `RTO <= 2 h`** | `15 m` / `30 m` | Por incidente (`7 h/m` soporte) + simulacro mensual (`POL-DIS-02`) | Alertas redundantes SMS/webhook **`[N7]`** + acta ensayo **`[N6]` → `[N5]`** | Desvío en `P1 > 20 min` o `RTO > 2 h`: **10 %** crédito/incidente (tope `20 %` mes). |

### Niveles de severidad ajustados (`ANS-04` `v1.1`)

| Prioridad | Definición operativa en Fotocopiadora SyP | Primera respuesta (`v1.1`) | Objetivo mitigación / restauración |
|---|---|---:|---:|
| **`P1` — Crítico** | Caída total `[N3]`/`[N4]`, indisponibilidad PostgreSQL `[N5]` o incidente de seguridad con exposición potencial. | **`<= 20 min`** *(antes `30 min`)* | **`<= 2 h` (`RTO`)** |
| **`P2` — Alto** | Falla en módulo crítico en `[N4]` (pedidos, cotizaciones, contadores o CSV) con portal parcialmente activo. | `<= 2 h` | `<= 6 h` |
| **`P3` — Medio** | Degradación parcial no bloqueante, detalle visual o ajuste menor sin impacto transaccional. | `<= 8 h` hábiles | Próxima ventana (`<= 48 h`) |
