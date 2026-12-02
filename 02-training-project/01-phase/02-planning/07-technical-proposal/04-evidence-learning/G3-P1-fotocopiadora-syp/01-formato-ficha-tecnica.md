# A1 · Formato Estandarizado de Ficha Técnica — Fotocopiadora SyP

> **English version:** [english/01-technical-sheet-format.md](english/01-technical-sheet-format.md)  
> **Propósito:** Establecer una plantilla estandarizada y agnóstica de marca para especificar técnicamente tanto módulos de software como servicios e infraestructura del sistema **Fotocopiadora SyP** (e-commerce de equipos multifuncionales/insumos y servicio técnico con reporte mensual de contadores), alineada con **ISO/IEC/IEEE 29148:2018** e **ISO/IEC 25010:2023**.

---

## 1. Marco metodológico y neutralidad tecnológica

- **Norma de ingeniería de requisitos:** `ISO/IEC/IEEE 29148:2018` (completitud, consistencia, verificabilidad y trazabilidad bidireccional).
- **Norma de calidad de producto:** `ISO/IEC 25010:2023` (adecuación funcional, eficiencia de desempeño, compatibilidad, capacidad de interacción, fiabilidad, seguridad, mantenibilidad y flexibilidad).
- **Principio de neutralidad:** Todos los campos especifican capacidades técnicas medibles, protocolos abiertos (`HTTPS TLS 1.3`, `REST/JSON`, `SQL estándar`, `HTML5/CSS3/ES`, `S3`, `UTF-8`) y métodos objetivos de verificación, sin exigir marcas comerciales concretas salvo compatibilidad justificada.
- **Trazabilidad del proyecto:**
  - Origen funcional y no funcional (`G1-P1`): [`00-insumo-srs-base.md`](../../../../01-analysis/03-conceptual-model/04-evidence-learning/G1-P1-fotocopiadora-syp/00-insumo-srs-base.md) (`12 RF` `RF-01`–`RF-12`, `8 RNF` `RNF-01`–`RNF-08`, `5` actores).
  - Origen arquitectónico (`G2-P1`): [`03-arquitectura-software.md`](../../../06-architecture/04-evidence-learning/G2-P1-fotocopiadora-syp/03-arquitectura-software.md) (`24` elementos OO, patrones **Comando** y **Fábrica Abstracta**, `7` componentes y evolución hacia `7` nodos `[N1]`–`[N7]`).
  - Origen de persistencia y gobierno (`G2-P2`): [`02-modelo-logico-y-transformacion.md`](../../../06-architecture/04-evidence-learning/G2-P2-fotocopiadora-syp/02-modelo-logico-y-transformacion.md) (`12` tablas `3FN`) y [`06-politicas-seguridad-datos.md`](../../../06-architecture/04-evidence-learning/G2-P2-fotocopiadora-syp/06-politicas-seguridad-datos.md) (`9` políticas `POL-INT-01..03`, `POL-CON-01..03`, `POL-DIS-01..03`).

---

## 2. Plantilla estandarizada de Ficha Técnica (`16` campos obligatorios)

Cada ficha diligenciada en [`02-fichas-tecnicas-aplicacion.md`](02-fichas-tecnicas-aplicacion.md) (`A2`) implementa obligatoriamente estos `16` campos más la subtabla de características medibles:

| # | Campo estándar | Descripción e instrucciones de diligenciamiento | Regla de validación / evidencia |
|---:|---|---|---|
| **1** | **Código y nombre del bien o módulo** | Identificador único (`FT-SYP-001`..`004`), tipo (`Software propio`, `Servicio`, `Infraestructura`) y nodo `[N1]`–`[N7]`. | Nomenclatura consistente con `G2` y `B3`. |
| **2** | **Versión, fecha y estado** | Versión semántica (`v1.0`..`v1.1`), fecha ISO (`AAAA-MM-DD`) y estado (`Borrador`, `En validación`, `Aprobado`). | Trazable en el campo 16. |
| **3** | **Responsable técnico / rol** | Rol responsable del diseño, aprovisionamiento y verificación técnica (sin PII real). | Alineado con `B3` Sec. 7. |
| **4** | **Propósito y alcance técnico** | Objetivo operativo del software, servicio o infraestructura y límites de responsabilidad. | Corresponde a componente/nodo del sistema. |
| **5** | **Cantidad y unidad de medida** | Cantidad explícita dimensionada desde la **Variante B** (`1` plataforma, `2` nodos VPS, `300 GB` S3, `2` sedes) y su unidad de medida. | Coherente con `A4`, `A5`, `A6` y `B2`. |
| **6** | **Trazabilidad de requisitos (`RF`/`RNF`/`TdR`)** | Códigos `RF-01`–`RF-12`, `RNF-01`–`RNF-08` y `TdR-01`–`TdR-08` atendidos. | Cobertura verificable contra `G1-P1` y `B6`. |
| **7** | **Actores y permisos de acceso** | Actores autorizados y reglas RBAC/`is_owner` o aislamiento de red privada. | Coherente con `POL-INT/CON/DIS`. |
| **8** | **Interfaces y protocolos estándar** | Contratos `REST/JSON`, puertos (`443`, `5432` privado), formatos (`HTML5`, `PDF`, `CSV`), sin lock-in. | Cumple principio de neutralidad. |
| **9** | **Especificaciones técnicas medibles** | **Subtabla obligatoria (`>= 6` características):** `Característica \| Valor \| Unidad \| Método de verificación`. | Cada característica es objetiva y comprobable. |
| **10** | **Arquitectura, persistencia y diseño** | Rol dentro de Arquitectura Hexagonal, patrones aplicados (**Comando** / **Fábrica Abstracta**) y tablas `3FN`. | Coherente con `02-diagrama-clases.svg`. |
| **11** | **Normatividad legal y técnica aplicable** | Referentes externos (`Ley 1581/2012`, `Ley 23/1982`, `Decisión 351/1993`, `Ley 527/1999`, `Ley 1480/2011`, `WCAG 2.2 AA`, `ISO/IEC 25010:2023`). | Enlace directo con `A3`. |
| **12** | **Seguridad, privacidad y licenciamiento** | Controles `TLS 1.3`, `BCrypt`, `JWT HttpOnly`, `AES-256` y licencia aplicable (`Propietaria` o `OSI permisiva`). | Verificado contra `A3`, `A4` y `G2-P2`. |
| **13** | **Garantía y niveles de servicio (`ANS`)** | Cobertura de garantía técnica, ventana de soporte, `RPO`, `RTO` y métricas `ANS-01`–`ANS-04`. | Coherente con `A5` y `B6`. |
| **14** | **Criterios de aceptación y pruebas** | Pruebas automatizadas/operativas mínimas (`pytest`, `httpx`, `Playwright`, `node --check`, restore BD, sondeo `60 s`). | Evidencia reproducible antes de acta. |
| **15** | **Observaciones e inclusiones/exclusiones** | Dependencias con nodos excluidos (`[N1]`/`[N2]` `$0`), restricciones operativas y supuestos. | Sin ambigüedades contractuales. |
| **16** | **Historial de revisiones y vigencia** | Registro de versión, fecha, descripción del cambio y responsable. | Obligatorio ante ajustes `v1.1`. |

### Estructura obligatoria de la subtabla del Campo 9 (`Características medibles`)

```markdown
| # | Característica técnica medible | Valor exigido | Unidad | Método de verificación objetivo |
|---:|---|---|---|---|
| 1 | ... | ... | ... | ... |
```

---

## 3. Mapa de las `4` fichas diligenciadas en `A2` (`02-fichas-tecnicas-aplicacion.md`)

| Código de ficha | Clasificación | Bien / módulo / servicio especificado | Nodos `B3` | Requisitos trazados (`G1` / `G2`) |
|---|---|---|---|---|
| **`FT-SYP-001`** | **Software propio** *(aplicación construida)* | Plataforma Web E-commerce y Servicio Técnico **Fotocopiadora SyP** (`PWA` + API Hexagonal `FastAPI`) | `[N4]` *(consume desde `[N1]`/`[N2]`)* | `RF-01`–`RF-12`, `RNF-01`–`RNF-08`, `24` elementos OO, `POL-INT/CON/DIS` |
| **`FT-SYP-002`** | **Servicio administrado y continuidad** | Motor de persistencia `PostgreSQL 16`, respaldo cifrado externo `S3` y monitoreo continuo `ANS` | `[N5]`, `[N6]`, `[N7]` | `RNF-05`, `RNF-06`, `POL-DIS-01..03`, `ANS-01`..`ANS-04` |
| **`FT-SYP-003`** | **Infraestructura de cómputo** | Servidor de Aplicación API en contenedor Linux (`VPS` productivo `[N4]`) | `[N4]` | `RNF-01`, `RNF-04`, `ANS-01`, `ANS-02` |
| **`FT-SYP-004`** | **Infraestructura de datos y borde** | Servidor Base de Datos Privado (`[N5]`) + Borde DNS / Proxy inverso `TLS 1.3` (`[N3]`) | `[N3]`, `[N5]` | `RNF-05`, `POL-INT-01..03`, `POL-CON-02`, `Ley 1581/2012` |

---

## 4. Control de versión del documento

| Versión | Fecha | Descripción | Autor / Rol |
|---|---|---|---|
| `v1.0` | `2026-11-27` | Creación inicial del formato estandarizado `A1` (`15` campos). | `@andressalinasvargas` |
| `v1.1` | `2026-11-30` | Incorporación explícita de `Cantidad y unidad de medida`, `Garantía`, `Observaciones` y subtabla obligatoria `Característica \| Valor \| Unidad \| Método de verificación` (`16` campos) alineada 1:1 con `A2` (`FT-SYP-001`–`004`). | `@andressalinasvargas` |
