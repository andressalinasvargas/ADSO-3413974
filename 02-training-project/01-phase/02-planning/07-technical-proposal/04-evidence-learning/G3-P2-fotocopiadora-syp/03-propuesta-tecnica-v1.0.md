# B3 · Propuesta Técnica y Económica Documentada `v1.0` — Fotocopiadora SyP

> **English version:** [english/03-technical-proposal-v1.0.md](english/03-technical-proposal-v1.0.md)  
> **Código de documento:** `PROP-SYP-2026-v1.0` · **Fecha de emisión:** `2026-11-30` · **Estado:** Lista para sesión de validación con contraparte (`B4` / `B5`)  
> **Autor / Proponente:** `@andressalinasvargas` · **Variante aplicada:** **Variante B** (`120` usuarios totales, `30` concurrentes, `2` sedes en Neiva, `99,5 %` disponibilidad, tope Año 1 `$70.000.000 COP`).

---

## 1. Resumen ejecutivo

La presente propuesta técnico-económica (`v1.0`) formaliza el diseño, construcción, aseguramiento de calidad, despliegue productivo en nube, transferencia patrimonial de derechos de autor y soporte operativo de la plataforma **Fotocopiadora SyP**: una solución integral de comercio electrónico para equipos multifuncionales e insumos y gestión de servicio técnico con reporte mensual único de contadores B/N y color para las **`2` sedes de la empresa en Neiva**.

Frente a un escenario con **`120` usuarios totales y `30` usuarios concurrentes en hora pico (`Variante B`)**, se propone una **Arquitectura Hexagonal** en `FastAPI` (`Python 3.12`) con frontend `PWA` nativo accesible (`WCAG 2.2 AA`), persistencia privada en **`PostgreSQL 16` (`12` tablas en `3FN`, `33` restricciones `CHECK`)**, cifrado `TLS 1.3`, respaldos diarios automáticos externos cifrados con `AES-256` y monitoreo continuo cada `60` segundos.

- **Plazo total de ejecución (`EDT` con ruta crítica calculada):** **`12,0` semanas** (`3` meses) organizadas en `12` tareas y `5` hitos de verificación.
- **Inversión total Año 1 al cliente (`IVA 19 %` incluido):** **`$64.696.408 COP`** (`CUMPLE` dentro del tope de `$70.000.000 COP`, con `$5.303.592 COP` de holgura).
- **Costo operativo y soporte recurrente Años 2 y 3 (IVA incluido):** **`$12.252.408 COP / año`** (`$1.021.034 COP / mes`).
- **TCO total al cliente a `36` meses (IVA incluido):** **`$89.201.224 COP`**.

---

## 2. Entendimiento de la necesidad y objetivos del proyecto

Fotocopiadora SyP atiende venta y mantenimiento de multifuncionales y consumibles en **`2` sedes en Neiva** (Sede Principal y Sede Comercial/Bodega), operando actualmente procesos manuales fragmentados para cotizar equipos, verificar compatibilidad tóner-modelo, agendar revisiones técnicas y consolidar lecturas mensuales de contadores de máquinas en renta.

### Objetivos medibles de negocio y tecnología

1. **Digitalizar el ciclo comercial completo (`RF-01`–`RF-06`):** Publicar catálogo paginado con matriz verificada de compatibilidad equipo-insumo (`compatibilidad_producto`), carrito persistente incluso offline (`sw.js` + `localStorage`), checkout transaccional atómico con snapshot de `precio_unitario_pactado` y emisión de cotizaciones formales imprimibles con vigencia parametrizada (`1..90` días).
2. **Centralizar servicio técnico y contadores (`RF-08`–`RF-10`):** Permitir radicación de solicitudes con código de seguimiento y consolidar un único reporte mensual de contadores B/N y color por cliente y equipo (`uk_rep_usuario_eq_mes`), evitando duplicidades de facturación.
3. **Garantizar seguridad jurídica y técnica (`RNF-01`–`RNF-08`):** Proteger los datos personales de clientes bajo **Ley 1581 de 2012 y Decreto 1074 de 2015**, cumplir transparencia de precios (`IVA 19 %` en `COP`) exigida por **Ley 1480 de 2011**, y entregar **software propietario libre de contaminación copyleft** (`0 % GPL/AGPL`) con cesión patrimonial escrita (`Ley 23 de 1982`).

---

## 3. Alcance del proyecto (inclusiones, exclusiones y supuestos)

| Dimensión | Detalle contractual explícito |
|---|---|
| **Inclusiones** | Construcción y despliegue de `9` routers `FastAPI` + núcleo OO Hexagonal (`24` elementos, **Comando** + **Fábrica Abstracta**); frontend `PWA` cliente y panel administrativo `2` sedes (`WCAG 2.2 AA`); esquema `PostgreSQL 16` de `12` tablas `3FN`; aprovisionamiento automatizado de borde `[N3]`, servidor app `[N4]`, servidor BD privado `[N5]`, respaldos `S3` `[N6]` y monitoreo `60 s` `[N7]`; suite automatizada (`pytest`, `httpx`, `Playwright`, `node --check`); capacitación (`12 h` en `2` sedes), manuales (`8 h`), registro DNDA/cesión patrimonial y `12` meses de soporte ANS en Año 1. |
| **Exclusiones explícitas** | Suministro físico o reposición de equipos cliente (`[N1]`, `EXCLUIDO $0`) y estaciones administradoras existentes en Neiva (`[N2]`, `EXCLUIDO $0`); licencias de ofimática o antivirus locales; comisiones porcentuales cobradas directamente por la pasarela de pagos externa; integraciones contables bidireccionales con ERP de terceros no contempladas en `G1-P1`; digitalización o fotografía de inventario físico no suministrado por SyP. |
| **Supuestos clave** | El Contratante entrega en Semana 2 el catálogo inicial depurado (descripciones, precios sin IVA y referencias) en plantilla CSV; provee acceso a su registrador DNS para apuntar `[N3]` y credenciales de pasarela de pagos en ambiente sandbox/producción; los precios nube en USD mantienen comparación fija a `TRM = $4.000 COP/USD` durante la evaluación de la propuesta (`Anexo D`). |

---

## 4. Solución propuesta y arquitectura de despliegue (`7` nodos `[N1]`–`[N7]`)

La solución adopta la **Arquitectura Hexagonal (Puertos y Adaptadores)** definida en `G2-P1`, aislando las reglas de negocio del dominio comercial respecto de la interfaz web y de `PostgreSQL 16`. En ejecución productiva se despliega sobre **`7` nodos trazables 1:1 con el presupuesto `B2`**:

![Diagrama de arquitectura de despliegue productiva de 7 nodos](./03-diagrama-arquitectura-despliegue-g3.svg)

| Nodo | Nombre en el diagrama SVG | Rol técnico en la solución | Aislamiento / Seguridad | Trazabilidad a `B2` |
|---|---|---|---|---|
| **`[N1]`** | Navegador Cliente PWA | Consume portal público, carrito `localStorage` y servicio técnico offline-resilient (`sw.js`). | `HTTPS 443 TLS 1.3` hacia `[N3]` | **`EXCLUIDO ($0)`** |
| **`[N2]`** | Estación Administrador (`2` sedes) | Opera `admin.html`, gestión de catálogo/pedidos y `ExportadorCsvSeguro` en Neiva. | `JWT` en cookie `HttpOnly` `syp_session` + RBAC | **`EXCLUIDO ($0)`** |
| **`[N3]`** | Borde DNS + Proxy `TLS 1.3` | Termina tráfico `HTTPS 443`, certifica `Let's Encrypt` e inyecta cabeceras `CSP`/`HSTS`. | Bloquea HTTP plano; proxy inverso REST/JSON | Partida `4.1` (`$60.000/año`) |
| **`[N4]`** | Servidor Aplicación API (`Docker`) | Ejecuta `FastAPI + Uvicorn + 9 Routers + BCrypt`, comandos e `IFabricaEntregaComercial` (`2 vCPU / 4 GB / 80 GB`). | Ingress solo desde `[N3]`; variable cifrada | Partida `3.3` (`$1.152.000/año`) + `Cat. 1` |
| **`[N5]`** | Servidor Base de Datos (Privado) | Aloja `PostgreSQL 16` (`12` tablas `3FN`, `33 CHECK`, `uk_rep_usuario_eq_mes`) (`2 vCPU / 4 GB / 80 GB`). | **Red Docker/VPC privada `TCP 5432`** (`0` exposición pública) | Partida `3.4` (`$1.152.000/año`) + `1.2` |
| **`[N6]`** | Respaldos Externos S3 Cifrados | Almacena volcado diario `02:00 COT` cifrado `AES-256` (`200 GB` en `Backblaze B2`, `30 d` retención). | Contrato de **transmisión** (encargado `Ley 1581`) | Partida `4.2` (`$66.720/año`) |
| **`[N7]`** | Monitoreo Externo y Alertas ANS | Sondeo continuo cada `60 s` sobre `[N3]`→`[N4]` (`UptimeRobot Solo`) midiendo `ANS-01` / `ANS-02`. | Alertamiento multicanal `P1 <= 30 min` | Partida `4.3` (`$576.000/año`) |

---

## 5. Especificaciones técnicas, normatividad y licenciamiento (`G3-P1`)

Esta propuesta incorpora integralmente las especificaciones definidas en `G3-P1` sin contradicciones:

- **Fichas técnicas (`A1`/`A2`):** `FT-SYP-001` (plataforma web propia), `FT-SYP-002` (persistencia, respaldo S3 `200 GB` y monitoreo `60 s`), `FT-SYP-003` (VPS API `2 vCPU / 4 GB / 80 GB`) y `FT-SYP-004` (BD privada `TCP 5432` cerrada al exterior + borde `TLS 1.3`), verificadas mediante pruebas automatizadas y comandos del sistema.
- **Cumplimiento normativo (`A3`):** Implementación nativa de `Ley 1581/2012 + Decreto 1074/2015` (aviso de privacidad, contrato de encargado para **transmisión** a `[N4]`–`[N7]`, `is_owner`), `Ley 23/1982 + Decisión 351/1993` (cesión patrimonial escrita), `Ley 527/1999`, `Ley 1480/2011` (`IVA 19 %` visible), `WCAG 2.2 AA` e `ISO/IEC 25010:2023`.
- **Licencias (`A4`) y Capacidad (`A5`):** `11` dependencias Python verificadas (`8` prod + `3` QA, todas `MIT`/`BSD`/`Apache-2.0`/`Unlicense`, `0 %` copyleft), dimensionadas para `120` usuarios totales, `30` concurrentes (`12 RPS`), `86 GB/mes` de tráfico, disponibilidad `>= 99,5 %`, `p95 <= 1,5 s`, `RPO <= 24 h` y `RTO <= 2 h`.

---

## 6. Metodología, Estructura de Desglose del Trabajo (EDT) y Ruta Crítica

Se aplicará una metodología **híbrida iterativa-incremental (Sprints de 2 semanas con control por hitos)** orientada a entregas verificables cada quincena.

### 6.1 EDT de `12` tareas con cálculo CPM (`ES`, `EF`, `LS`, `LF`, holgura y ruta crítica)

Duraciones expresadas en **semanas** (`Total duración proyecto = 12,0 semanas`):

| ID | Paquete / Tarea EDT | Dur. (sem) | Predecesoras | `ES` | `EF` | `LS` | `LF` | Holgura (`LS-ES`) | ¿Ruta Crítica? | Hito |
|---|---|---:|---|---:|---:|---:|---:|---:|---|---|
| `T01` | Acta de inicio, validación catálogo SyP y ajuste arquitectura Hexagonal | `1,5` | — | `0,0` | `1,5` | `0,0` | `1,5` | `0,0` | **SÍ (Crítica)** | `H1` *(Sem. 1,5)* |
| `T02` | Implementación BD `PostgreSQL 16` (`12` tablas `3FN`, `33 CHECK`, seeds) | `1,5` | `T01` | `1,5` | `3,0` | `1,5` | `3,0` | `0,0` | **SÍ (Crítica)** | — |
| `T03` | Contratos legales de encargo (`Ley 1581`) y trámite de cesión DNDA | `1,5` | `T01` | `1,5` | `3,0` | `8,0` | `9,5` | `6,5` | No | — |
| `T04` | Núcleo Identidad (`BCrypt`, `JWT syp_session`), RBAC y API Catálogo/Compatibilidad | `1,5` | `T02` | `3,0` | `4,5` | `3,0` | `4,5` | `0,0` | **SÍ (Crítica)** | — |
| `T05` | Backend Pedidos atómicos y Cotizaciones (**Comando** + **Fábrica Abstracta**) | `1,5` | `T04` | `4,5` | `6,0` | `4,5` | `6,0` | `0,0` | **SÍ (Crítica)** | `H2` *(Sem. 6,0)* |
| `T06` | Backend Servicio Técnico, Contadores únicos (`uk_rep_usuario_eq_mes`), Contacto y CSV | `2,0` | `T05` | `6,0` | `8,0` | `6,0` | `8,0` | `0,0` | **SÍ (Crítica)** | — |
| `T07` | Aprovisionamiento IaaS DigitalOcean `[N4]`/`[N5]`, TLS `[N3]`, Backblaze `[N6]`, Monitor `[N7]` | `1,5` | `T04` | `4,5` | `6,0` | `6,5` | `8,0` | `2,0` | No | — |
| `T08` | Frontend PWA cliente + Panel Administrativo `2` sedes (`WCAG 2.2 AA`) | `2,0` | `T05` | `6,0` | `8,0` | `7,5` | `9,5` | `1,5` | No | — |
| `T09` | Integración end-to-end, despliegue en staging Docker y prueba restore S3 (`POL-DIS-02`) | `1,5` | `T06, T07` | `8,0` | `9,5` | `8,0` | `9,5` | `0,0` | **SÍ (Crítica)** | `H3` *(Sem. 9,5)* |
| `T10` | Pruebas integrales (`pytest`, `httpx`, `Playwright`, carga `30` conc., `axe-core`) | `1,5` | `T03, T08, T09` | `9,5` | `11,0` | `9,5` | `11,0` | `0,0` | **SÍ (Crítica)** | — |
| `T11` | Paso a producción DNS `[N3]`, capacitación `2` sedes (`12 h`) y manuales (`8 h`) | `0,5` | `T10` | `11,0` | `11,5` | `11,0` | `11,5` | `0,0` | **SÍ (Crítica)** | `H4` *(Sem. 11,5)* |
| `T12` | Marcha blanca asistida, cierre documental y firma de acta de aceptación final | `0,5` | `T11` | `11,5` | `12,0` | `11,5` | `12,0` | `0,0` | **SÍ (Crítica)** | `H5` *(Sem. 12,0)* |

- **Ruta Crítica calculada:** **`T01 → T02 → T04 → T05 → T06 → T09 → T10 → T11 → T12`** = **`12,0` semanas** (`0,0` semanas de holgura).
- **Tareas con holgura aprovechable:** `T03` (`6,5` sem.), `T07` (`2,0` sem.) y `T08` (`1,5` sem.) pueden ejecutarse en paralelo sin retrasar la fecha de cierre.

---

## 7. Equipo asignado, roles y dedicación (`439 h` desarrollo/QA + capacitación/soporte)

| Rol del proyecto | Responsabilidades clave | Dedicación PERT (`h`) | Tarifa (`COP/h`) |
|---|---|---:|---:|
| **Arquitecto / Líder Técnico (`ARQ`)** | Diseño Hexagonal, control de alcance, validación con contraparte, `T01` y cierre `H5`. | `31 h` | `$85.000` |
| **Ingeniero BD y DevOps (`DBOPS`)** | Esquema `PostgreSQL 16`, aislamiento `[N5]`, contenedores Docker `[N4]`, TLS `[N3]`, S3 `[N6]`, Monitor `[N7]`. | `72 h` (`37+35`) | `$75.000` |
| **Desarrollador Backend (`BACK`)** | Routers `FastAPI`, `BCrypt`, `PyJWT`, **Comando**, **Fábrica Abstracta**, `ExportadorCsvSeguro`. | `182 h` (`41+43+53+45`) | `$70.000` |
| **Desarrollador Frontend (`FRONT`)** | Portal PWA offline-ready, catálogo/comparador, panel `2` sedes y cumplimiento `WCAG 2.2 AA`. | `105 h` (`62+43`) | `$65.000` |
| **Analista QA / Documentación (`QA`)** | `pytest`, `httpx`, `Playwright`, pruebas de carga `30` concurrentes, auditoría seguridad y manuales. | `49 h` (+ `8 h` manuales) | `$60.000` |
| **Capacitación y Soporte ANS Año 1** | Capacitación `2` sedes (`12 h`) + soporte operativo mensual (`6 h/mes` × `12`). | `84 h` | `$65.000` |

---

## 8. Estructura de costos y forma de pago (`B2` coherente)

| Concepto financiero (`02-presupuesto-software-hardware.xlsx`) | Año 1 (`COP`) | Año 2 (`COP`) | Año 3 (`COP`) | Total `36m` (`COP`) |
|---|---:|---:|---:|---:|
| Subtotal Base Categorías 1–6 (Talento, DNDA, VPS `[N4]`/`[N5]`, Nube `[N3]`/`[N6]`/`[N7]`, Capacitación/Soporte, Indirectos) | `$42.986.720` | `$7.986.720` | `$7.986.720` | `$58.960.160` |
| Reserva de Contingencia (`SUMA(P × I)` de `6` riesgos = `7,50 %` Año 1) | `$3.225.000` | `$765.000` | `$765.000` | `$4.755.000` |
| **Costo Total del Proyecto (sin IVA)** | **`$46.211.720`** | `$8.751.720` | `$8.751.720` | `$63.715.160` |
| **Precio de Venta Neto (`Margen 15 % sobre precio = Costo/(1-0,15)`)** | `$54.366.729` | `$10.296.141` | `$10.296.141` | `$74.959.011` |
| **IVA `19 %` (aplicado al final)** | `$10.329.679` | `$1.956.267` | `$1.956.267` | `$14.242.213` |
| **TOTAL AL CLIENTE (IVA `19 %` incluido)** | **`$64.696.408`** | **`$12.252.408`** | **`$12.252.408`** | **`$89.201.224`** |

### Plan de pagos propuesto contra hitos (`Año 1 = $64.696.408 COP`)

- **Pago 1 (`30 %` = `$19.408.922`):** A la firma del contrato y aprobación del Hito `H1` (Acta de inicio + arquitectura cerrada).
- **Pago 2 (`30 %` = `$19.408.922`):** A la aprobación del Hito `H2` (Sem. `6,0` — Backend transaccional y BD `PostgreSQL 16` operativos en pruebas).
- **Pago 3 (`25 %` = `$16.174.102`):** A la aprobación del Hito `H3` (Sem. `9,5` — Sistema integrado en staging + prueba de restauración S3).
- **Pago 4 (`15 %` = `$9.704.462`):** Al cierre del Hito `H5` (Sem. `12,0` — Producción en `[N3]`–`[N7]`, capacitación `2` sedes y cesión patrimonial DNDA). *(Alternativa mensual de operación nube/soporte: $1.021.034/mes IVA inc. en Años 2 y 3).*

---

## 9. Matriz cuantitativa de riesgos (`6` riesgos integrados con `B2`)

La contingencia de **`$3.225.000 COP`** en `B2` resulta exactamente de la suma de los valores esperados (`P × I`):

| ID | Riesgo identificado | Nodos | Prob. (`P`) | Impacto Año 1 (`I`) | Valor Esperado (`P × I`) | Años 2–3 | Estrategia y acción de mitigación | Responsable |
|---|---|---|---:|---:|---:|---:|---|---|
| `R-01` | Retrasos en entrega de catálogo real, fotos y precios por parte de SyP | `[N4],[N5]` | `30 %` | `$2.400.000` | **`$720.000`** | `$0` | Mitigar: plantilla CSV y taller de carga temprana desde Semana 2 (`T01`). | Líder Técnico / SyP |
| `R-02` | Ajustes menores en formato PDF de cotización o filtros de búsqueda | `[N4]` | `25 %` | `$3.200.000` | **`$800.000`** | `$0` | Mitigar: validación previa sobre prototipo HTML/PWA antes de cerrar `T05` y control de cambios formal. | Arquitecto / Cliente |
| `R-03` | Falla o lentitud en ensayo de restauración completa desde respaldo S3 | `[N5],[N6]` | `15 %` | `$2.800.000` | **`$420.000`** | `$0` | Evitar/Mitigar: automatización `rclone` + ensayo cronometrado obligatorio en `T09` (`POL-DIS-02`). | DevOps / DBOPS |
| `R-04` | Incidente de seguridad sobre sesiones JWT o configuración de borde | `[N3],[N4]` | `10 %` | `$4.500.000` | **`$450.000`** | `$450.000` | Mitigar: cookie `HttpOnly`, `BCrypt`, `CSP/HSTS`, aislamiento `TCP 5432` y escaneo en `T10`. | Arquitecto / Sec |
| `R-05` | Intermitencia temporal de pasarela de pagos externa o mensajería | `[N4]` | `20 %` | `$2.600.000` | **`$520.000`** | `$0` | Mitigar: patrón **Comando** + **Fábrica Abstracta** desacoplado con fallback manual verificable. | Backend Dev |
| `R-06` | Variación de TRM sobre cobros mensuales en USD (`[N4]`–`[N7]`) | `[N3]`–`[N7]` | `35 %` | `$900.000` | **`$315.000`** | `$315.000` | Aceptar con reserva: pago anual anticipado de dominio/UptimeRobot y cobertura cambiaria del `7,5 %`. | Financiero / Admin |
| **TOTAL** | **Reserva de contingencia consolidada** | — | — | **`$16.400.000`** | **`$3.225.000`** | **`$765.000`** | **Equivale al `7,50 %` del Subtotal Base Año 1 (`$42.986.720`)** | — |

---

## 10. Garantías, soporte técnico y Acuerdos de Nivel de Servicio (ANS)

- **Garantía técnica correctiva:** **`6` meses** sin costo adicional por defectos reproducibles atribuibles al código entregado frente a las especificaciones de `A2` y `TdR-01`–`TdR-08`.
- **Soporte operativo continuo (Año 1 incluido en oferta):** `6 h/mes` preventivas/correctivas para parches de seguridad, monitoreo de respaldos `[N6]` y gestión de incidentes bajo [`06-contrato-tdr-ans.md`](06-contrato-tdr-ans.md):
  - **`ANS-01` Disponibilidad mensual:** `>= 99,5 %` (`<= 3,6 h/mes` caída no programada), medida cada `60 s` por `[N7]`.
  - **`ANS-02` Latencia API `p95`:** `<= 1,5 s` bajo concurrencia nominal de `30` usuarios.
  - **`ANS-03` RPO:** `<= 24 h` (respaldo diario `02:00 COT` cifrado `AES-256` en `[N6]`, retención `30` días).
  - **`ANS-04` Atención `P1` / `RTO`:** Primera respuesta crítica `P1 <= 30 min`, `RTO <= 2 h`.

---

## 11. Condiciones comerciales, propiedad intelectual y confidencialidad

1. **Propiedad intelectual:** Una vez cancelado el hito final (`H5`), **Fotocopiadora SyP** recibe cesión escrita de derechos patrimoniales sobre código fuente, scripts SQL, vistas y manuales (`Ley 23/1982` + `Decisión 351/1993`) con registro DNDA; el proponente mantiene únicamente derechos morales de autoría (`@andressalinasvargas`).
2. **Privacidad y datos personales (`Ley 1581/2012` + `Decreto 1074/2015`):** Los proveedores cloud `[N4]`–`[N7]` operan bajo figura exclusiva de **encargado** (**transmisión** regulada de datos), conservando SyP control total de portabilidad SQL/CSV.
3. **Control de cambios y reversibilidad:** Todo cambio posterior a la firma de `B5` se evalúa en costo y cronograma mediante acta escrita; en cualquier terminación contractual se entrega volcado SQL estándar y repositorio completo sin retención.

---

## 12. Vigencia de la oferta y anexos vinculados

- **Vigencia de la propuesta `v1.0`:** **`30` días calendario** contados desde el `2026-11-30` (hasta el `2026-12-30`).
- **Anexos que integran esta propuesta:**
  1. Fichas técnicas (`FT-SYP-001`–`004`), referente legal y licencias (`G3-P1`: [`README.md`](../G3-P1-fotocopiadora-syp/README.md) y [`06-estimacion-economica.xlsx`](../G3-P1-fotocopiadora-syp/06-estimacion-economica.xlsx)).
  2. Comparativo de proveedores (`B1`: [`01-comparativo-proveedores.xlsx`](01-comparativo-proveedores.xlsx) y [`01-comparativo-proveedores.md`](01-comparativo-proveedores.md)).
  3. Presupuesto detallado (`B2`: [`02-presupuesto-software-hardware.xlsx`](02-presupuesto-software-hardware.xlsx) y [`02-presupuesto-resumen.md`](02-presupuesto-resumen.md)).
  4. Presentación de negociación (`B4`: [`04-presentacion-contraparte.md`](04-presentacion-contraparte.md)).
  5. Marco contractual, TdR y ANS (`B6`: [`06-contrato-tdr-ans.md`](06-contrato-tdr-ans.md)).
