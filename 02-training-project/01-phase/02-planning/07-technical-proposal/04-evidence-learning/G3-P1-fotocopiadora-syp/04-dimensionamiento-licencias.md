# A4 · Dimensionamiento Parametrizado e Inventario Real de Licencias — Fotocopiadora SyP

> **English version:** [english/04-license-sizing.md](english/04-license-sizing.md)  
> **Variante aplicada:** **Variante B** (`120` usuarios totales, `30` concurrentes en pico, `2` sedes en Neiva —Sede Principal y Sede Comercial/Bodega—, disponibilidad objetivo mensual `99,5 %`, tope presupuestal Año 1 `$70.000.000 COP`). Los parámetros siguen literalmente el **Anexo A** de `Rubricas_G3.md`.

---

## 1. Matriz de escenarios parametrizados (Anexo A oficial: Variantes `A` – `D`)

| Parámetro operativo (Anexo A) | Variante A | **Variante B (Asignada / Seleccionada)** | Variante C | Variante D |
|---|---:|---:|---:|---:|
| **Usuarios totales del sistema (`U_tot`)** | `60` | **`120`** *(114 clientes + 6 admins)* | `250` | `500` |
| **Usuarios concurrentes en pico (`U_conc`)** | `15` | **`30`** | `60` | `120` |
| **Sedes operativas (`S_sedes`)** | `1` sede | **`2` sedes** | `3` sedes | `4` sedes |
| **Disponibilidad objetivo mensual (`ANS-01`)** | `99,0 %` (`<= 7,3 h/mes`) | **`99,5 %` (`<= 3,6 h/mes`)** | `99,5 %` (`<= 3,6 h/mes`) | `99,9 %` (`<= 43 min/mes`) |
| **Objetivo recuperación (`RPO` / `RTO`)** | `<= 24 h` / `<= 8 h` | **`<= 12 h` (`v1.1`) / `<= 2 h`** | `<= 6 h` / `<= 1 h` | `<= 15 min` / `<= 30 min` |
| **Tope presupuesto Año 1 (IVA inc.)** | `$45.000.000 COP` | **`$70.000.000 COP`** | `$110.000.000 COP` | `$160.000.000 COP` |
| **Nodos VPS de cómputo/BD (`[N4]+[N5]`)** | `1` nodo combinado (`2 vCPU/4 GB`) | **`2` nodos separados (`2 vCPU/4 GB` c/u)** | `3` nodos (`2` app + `1` BD) | `5` nodos Multi-AZ + caché |

---

## 2. Dimensionamiento detallado de licencias y componentes (`8` componentes trazados a `[N1]`–`[N7]`)

> **TRM oficial de cálculo (`Anexo D`):** `$4.000 COP/USD`. Todos los costos se expresan en `COP` sin IVA (el IVA `19 %` se consolida al cierre en `A6` y `B2`).

| # | Componente / Nodo (`B3`) | Tipo de licencia | Modelo de cobro | Cantidad calculada (fórmula desde Variante B) | Costo y periodo (`COP sin IVA`) | Obligación de cumplimiento |
|---:|---|---|---|---|---:|---|
| **1** | **Sistema operativo Linux LTS en `[N4]` y `[N5]`** *(Contenedores OCI / Host)* | Libre / Copyleft débil kernel (`GPL-2.0` sin modificar) | Incluida en VPS (sin cobro adicional por núcleo) | `N_vps = IF(U_conc<=15; 1; CEILING(U_conc/30)*2)` = **`2` servidores** (`[N4]`, `[N5]`) | `$0` (incluida en IaaS `[N4]`/`[N5]`: `$2.304.000/año` hardware virtual) | No redistribuir kernel modificado; mantener actualización de parches de seguridad. |
| **2** | **Motor Base de Datos `PostgreSQL 16` (`[N5]`)** | Código abierto permisivo (`PostgreSQL License`, similar MIT/BSD) | Gratuita por instancia / sin límite de núcleos ni clientes | `N_bd = 1` instancia primaria privada + `ROUNDUP(U_tot/60 * 40, 0)` = **`1` motor (`80 GB SSD`)** | `$0` licencia motor (`0 USD/núcleo`, `36` meses) | Conservar aviso de copyright `PostgreSQL Global Development Group`; cumple `POL-INT-01..03`. |
| **3** | **Lenguaje y Framework Backend (`Python 3.12 + FastAPI + Uvicorn` en `[N4]`)** | Código abierto permisivo (`PSF`, `MIT`, `BSD-3-Clause`) | Gratuita de uso comercial sin regalías | `N_app = CEILING(U_conc/30)` = **`1` instancia API** (`4` workers ASGI) | `$0` licencia framework (`$30.800.000` desarrollo `443 h` en `A6 v1.1`) | Preservar avisos de copyright `MIT`/`BSD`/`Apache-2.0` en archivo `NOTICE` del repositorio. |
| **4** | **Software propio desarrollado: `Fotocopiadora SyP` (`[N4]` + `PWA`)** | **Propietaria exclusiva** del Contratante (`Ley 23/1982` + `Dec. 351/1993`) | Contrato de obra / **cesión escrita de derechos patrimoniales** (pago único) | `1` plataforma integral (`U_tot = 120`, `S_sedes = 2`, `12` tablas, `9` routers) | **`$650.000` único** (trámite cesión + registro DNDA; desarrollo en `A6`) | Entrega de código fuente completo, scripts SQL y manuales con cesión patrimonial; se respetan derechos morales. |
| **5** | **Herramientas de desarrollo, pruebas y CI/CD (`Git`, `pytest`, `httpx`, `Playwright`, `Node`)** | Código abierto permisivo (`MIT` / `BSD-3-Clause` / `Apache-2.0` / `GPL-2.0` herramienta externa no empaquetada) | Gratuita (entorno local / CI, **concurrente o nominal por desarrollador**, no en producción) | `N_dev = 3` estaciones/perfiles equivalentes (`Dev/QA`) | `$0` en licencias (`$2.940.000` horas QA en `A6`) | No distribuir paquetes dev en imagen de producción (`requirements-dev.txt` separado de `requirements.txt`). |
| **6** | **Hosting Nube IaaS `[N4]`/`[N5]` + Borde `[N3]` (`DNS/TLS 1.3`)** | Servicio cloud gestionado / Suscripción IaaS + certificado abierto (`Let's Encrypt`) | Suscripción mensual por capacidad (`2` nodos × `USD $24/mes`) + anual dominio (`USD $15/año`) | `2` VPS (`2 vCPU/4 GB` para `U_conc=30`) + `1` dominio + `1` proxy TLS `1.3` | **`$2.364.000 / año`** (`$2.304.000` VPS + `$60.000` dominio/TLS; `$7.092.000 / 36 m`) | Contrato de encargado de tratamiento (**transmisión** `Ley 1581/2012`), portabilidad Docker y renovación TLS cada `60` días. |
| **7** | **Almacenamiento S3 externo cifrado `[N6]` (`Backblaze B2`)** | Servicio SaaS compatible S3 (pago por uso) | Consumo por `GB/mes` (`USD $0,00695/GB`) con egreso `3×` gratis | `GB_s3 = ROUNDUP((25 + U_tot * 0,5) * 2 * 1,5, -2) = ROUNDUP(255, -2)` = **`300 GB`** *(`v1.1` `SUG-01`)* | **`$100.080 / año`** (`$8.340/mes` × `12`; `$300.240 / 36 m`) | Cifrado `AES-256` (`2` copias `02:00`/`14:00 COT`), retención `30` días (`POL-DIS-01`), contrato de encargado (`Ley 1581`). |
| **8** | **Monitoreo externo continuo `[N7]` (`UptimeRobot Solo`)** | SaaS propietario por suscripción | Suscripción anual por cuota de monitores e intervalos (`USD $12/mes`) | `1` plan monitoreo `60 s` cubriendo `[N3]`, `[N4]` y alertas redundantes **`P1 <= 20 min`** (`2` sedes) | **`$576.000 / año`** (`$1.728.000 / 36 m`) | Conservar bitácora de incidentes `ANS-01`/`ANS-02` accesible al Contratante durante `12` meses. |

> **Nota sobre nodos excluidos `[N1]` y `[N2]`:** Los navegadores cliente (`[N1]`, estándar web HTML5) y las PC administradoras existentes en las `2` sedes de Neiva (`[N2]`, sistema ya existente en propiedad del cliente) no generan compra ni licenciamiento adicional (`$0` en `A6` y `B2`).

---

## 3. Inventario real verificado de dependencias del repositorio `Fotocopiadora-SyP-main`

Inventario comprobado directamente sobre [`fastapi_backend/requirements.txt`](../../../../../../../Fotocopiadora-SyP-main/fastapi_backend/requirements.txt), [`requirements-dev.txt`](../../../../../../../Fotocopiadora-SyP-main/requirements-dev.txt) y [`package.json`](../../../../../../../Fotocopiadora-SyP-main/package.json):

### 3.1 Dependencias de producción Backend (`8` paquetes)

| Paquete | Versión fijada | Rol en Fotocopiadora SyP | Licencia OSI | Compatibilidad con software propietario |
|---|---:|---|---|---|
| `fastapi` | `0.115.14` | Framework ASGI REST y contratos OpenAPI | `MIT` | Compatible sin copyleft (requiere atribución de aviso) |
| `starlette` | `0.46.2` | Enrutamiento ASGI, middlewares y respuestas HTTP | `BSD-3-Clause` | Compatible sin copyleft (requiere atribución) |
| `uvicorn` | `0.54.0` | Servidor ASGI de producción | `BSD-3-Clause` | Compatible sin copyleft (requiere atribución) |
| `pydantic` | `2.14.4` | Validación estricta de esquemas y serialización | `MIT` | Compatible sin copyleft (requiere atribución) |
| `email-validator` | `2.4.0` | Validación sintáctica de correos en registro/contacto | `Unlicense` | Dominio público / compatible sin restricciones |
| `pyjwt` | `2.15.1` | Emisión y verificación de tokens JWT (`syp_session`) | `MIT` | Compatible sin copyleft (requiere atribución) |
| `bcrypt` | `5.0.0` | Hashing adaptativo con sal (`POL-CON-01` / `RNF-05`) | `Apache-2.0` | Compatible sin copyleft (requiere `NOTICE`) |
| `python-multipart` | `0.0.34` | Procesamiento de formularios multipart/archivos | `Apache-2.0` | Compatible sin copyleft (requiere `NOTICE`) |

### 3.2 Dependencias de pruebas y automatización (`3` paquetes QA) + Frontend nativo

| Paquete / Módulo | Versión fijada | Uso exclusivo | Licencia OSI | Obligación de cumplimiento |
|---|---:|---|---|---|
| `pytest` | `9.2.0` | Suite unitaria e integración backend | `MIT` | Solo en QA/CI; no empaquetado en runtime cliente |
| `httpx` | `0.28.1` | Cliente HTTP para pruebas FastAPI | `BSD-3-Clause` | Solo en QA/CI; atribución en repo fuente |
| `playwright` | `1.65.2` | Pruebas E2E automatizadas de interfaz web | `Apache-2.0` | Solo en QA/CI; no redistribuido en servidor |
| `fotocopiadora-syp` (`package.json`) | `2.0.0` | Frontend HTML5/CSS3/JS modular nativo (`0` deps npm en producción) | Propietaria cliente | Ejecuta `npm run check` (`node --check`) en validación previa |

---

## 4. Decisión explícita de licenciamiento y propiedad intelectual del software propio

1. **Modelo elegido:** **Software propietario a la medida** con **cesión escrita total de derechos patrimoniales** a favor de **Fotocopiadora SyP** (`Ley 23 de 1982` art. 20 modificado por `Ley 1450 de 2011` art. 28 y `Decisión Andina 351 de 1993`).
2. **Motivo técnico y legal:** Fotocopiadora SyP requiere exclusividad sobre su catálogo, reglas comerciales de renta/contadores y base de clientes sin verse obligada a liberar su código bajo cláusulas copyleft (`GPL`/`AGPL`).
3. **Verificación de limpieza:** Al confirmar `0` paquetes `GPL`/`AGPL` entre las `11` dependencias Python y `0` dependencias externas npm en producción, el proyecto queda `100 %` libre de contaminación copyleft y apto para registro patrimonial ante la **DNDA**.
