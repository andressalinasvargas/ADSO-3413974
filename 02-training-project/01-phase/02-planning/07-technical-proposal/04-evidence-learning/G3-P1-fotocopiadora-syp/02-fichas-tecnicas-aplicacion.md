# A2 · Fichas Técnicas Diligenciadas (Software, Servicio e Infraestructura) — Fotocopiadora SyP

> **English version:** [english/02-application-technical-sheets.md](english/02-application-technical-sheets.md)  
> **Escenario aplicado:** **Variante B** (`120` usuarios totales, `30` concurrentes en pico, `2` sedes en Neiva, disponibilidad objetivo `99,5 %` mensual, tope Año 1 `$70.000.000 COP`).  
> **Formato aplicado:** `16` campos estandarizados de [`01-formato-ficha-tecnica.md`](01-formato-ficha-tecnica.md) (`v1.1`). Ningún criterio exige marca comercial como requisito.

---

## Ficha `FT-SYP-001` · Software propio: Plataforma Web E-commerce y Servicio Técnico Fotocopiadora SyP

| Campo estándar | Especificación diligenciada |
|---|---|
| **1. Código y nombre** | `FT-SYP-001` — **Plataforma Web Fotocopiadora SyP** *(Software propio a la medida — `[N4]` consumido por `[N1]` y `[N2]`)* |
| **2. Versión, fecha y estado** | `v1.1` · `2026-12-01` · `Aprobado` *(actualizado tras Acta `B5`)* |
| **3. Responsable técnico / rol** | Arquitecto de Software / Desarrollador Full-Stack (`@andressalinasvargas`) |
| **4. Propósito y alcance técnico** | Gestionar catálogo de multifuncionales/insumos, compatibilidad M:N, carrito, checkout con cotizaciones formales, solicitudes de servicio técnico, reporte mensual de contadores B/N y color y panel administrativo de `2` sedes con **exportación `CSV` filtrada por sede (`SUG-04`)** bajo Arquitectura Hexagonal. |
| **5. Cantidad y unidad de medida** | `1` plataforma web completa (`9` routers API REST + `PWA` estática + núcleo `24` elementos OO + `12` tablas `3FN`) dimensionada para `120` usuarios y `2` sedes. |
| **6. Trazabilidad de requisitos** | `RF-01`–`RF-12`, `RNF-01`–`RNF-08`, `TdR-01`–`TdR-08` |
| **7. Actores y permisos de acceso** | `Visitante` (consulta catálogo/contacto), `Cliente Registrado` (pedidos, cotizaciones propias, servicio y contadores con control `is_owner`), `Administrador` (`2` sedes, CRUD catálogo, exportador CSV seguro), `Pasarela de Pagos`, `Servicio de Mensajería`. |
| **8. Interfaces y protocolos estándar** | `HTTPS TLS 1.3`, `REST/JSON` UTF-8, `HTML5/CSS3/ES`, cookie `HttpOnly` `syp_session` (`JWT`), salida documental imprimible (`PDF`) y `CSV` sanitizado (`ExportadorCsvSeguro`). |
| **10. Arquitectura, persistencia y diseño** | Arquitectura Hexagonal (`7` componentes, puerto `IRepositorioComercial`); patrones **Comando** (`IComandoOperacion`, `ComandoConfirmarPedido`, `ComandoEmitirCotizacion`, `ComandoRadicarSolicitud`) y **Fábrica Abstracta** (`IFabricaEntregaComercial`); `12` tablas `PostgreSQL 16` (`3FN`). |
| **11. Normatividad legal y técnica** | `Ley 1581/2012` y `Decreto 1074/2015`, `Ley 23/1982`, `Decisión Andina 351/1993`, `Ley 527/1999`, `Ley 1480/2011`, `WCAG 2.2 AA`, `ISO/IEC 25010:2023`. |
| **12. Seguridad, privacidad y licenciamiento** | Hashing adaptativo `BCrypt`, firma `PyJWT`, recálculo de totales en servidor (`POL-INT-03`), enmascaramiento PII (`POL-CON-03`); **software propietario** con cesión patrimonial escrita al cliente y stack `MIT`/`BSD`/`Apache-2.0`/`Unlicense`. |
| **13. Garantía y niveles de servicio** | Garantía correctiva de **`6` meses** sobre defectos atribuibles al código fuente posterior al acta de recibo; soporte operativo (`7 h/mes`) cubierto bajo `ANS-01` (`99,5 %`) y `ANS-04` (`P1 <= 20 min` tras `SUG-02`). |
| **14. Criterios de aceptación y pruebas** | `pytest` + `httpx` (100 % endpoints y políticas `POL-*`), E2E `Playwright` en flujos críticos, `npm run check` (`node --check`) con código de salida `0`, y pruebas SQL negativas de integridad. |
| **15. Observaciones** | El hardware de usuario final (`[N1]`) y las estaciones de administrador existentes en Neiva (`[N2]`) quedan explícitamente excluidos del alcance de suministro (`$0`). |
| **16. Historial y vigencia** | `v1.0` (`2026-11-30`): baseline. **`v1.1` (`2026-12-01`)**: añade filtro por sede y exportación CSV de contadores (`SUG-04`, `+4 h`) y ajusta `P1 <= 20 min` (`SUG-02`). |

### Campo 9 · Subtabla de características medibles (`FT-SYP-001` — `9` características)

| # | Característica técnica medible | Valor exigido | Unidad | Método de verificación objetivo |
|---:|---|---:|---|---|
| **1** | Concurrencia activa en hora pico (`Variante B`) | `>= 30` | usuarios simultáneos | Prueba de carga `k6`/`Locust` simulando `30` sesiones concurrentes sin errores `5xx`. |
| **2** | Tiempo de respuesta API en percentil `95` (`ANS-02`) | `<= 1,5` | segundos (`s`) | Registro de métricas de latencia `p95` en `[N7]` y suite `httpx` bajo carga nominal (`12 RPS`). |
| **3** | Accesibilidad web operativa (`RNF-03`) | `WCAG 2.2 AA` (`>= 4,5:1`) | nivel / contraste | Auditoría automatizada (Lighthouse / axe-core) `>= 90/100` y prueba de navegación `100 %` teclado. |
| **4** | Reglas de integridad estructural en BD (`G2-P2`) | `12` tablas / `33` `CHECK` | objetos SQL | Ejecución de script DDL y batería de `6` pruebas negativas SQL (`05-script-creacion.sql`). |
| **5** | Vigencia y consistencia de cotizaciones (`Ley 527/1999`) | `1` a `90` | días (`vigencia_dias`) | Prueba de validación `Pydantic` + restricción `ck_cot_vig` rechazando valores fuera de rango. |
| **6** | Unicidad de reporte mensual de contadores | `1` reporte/equipo/mes | restricción única | Prueba de inserción duplicada bloqueada por `uk_rep_usuario_eq_mes` (`HTTP 409`/`422`). |
| **7** | Seguridad de sesiones y contraseñas (`POL-CON-01/02`) | `BCrypt` + `HttpOnly` | protocolo | Inspección de cabeceras `Set-Cookie` (`HttpOnly; Secure; SameSite`) y verificación hash en BD. |
| **8** | Neutralidad de dependencias de runtime (`A4`) | `0 %` copyleft | porcentaje licencias | Auditoría de manifiestos `requirements.txt` (`8` prod), `requirements-dev.txt` (`3` QA) y `package.json`. |
| **9** | Exportación `CSV` contadores filtrada por sede (`v1.1` · `SUG-04`) | `2` sedes / `0` fórmulas | filtros / sanitización | Prueba `pytest`/`ExportadorCsvSeguro` verificando filtro por sede y escape de `=,+,-,@`. |

---

## Ficha `FT-SYP-002` · Servicio: Persistencia Privada, Respaldo Externo S3 y Monitoreo Continuo ANS

| Campo estándar | Especificación diligenciada |
|---|---|
| **1. Código y nombre** | `FT-SYP-002` — **Servicio de Persistencia, Respaldos S3 y Observabilidad ANS** *(Servicios `[N5]`, `[N6]`, `[N7]`)* |
| **2. Versión, fecha y estado** | `v1.1` · `2026-12-01` · `Aprobado` *(actualizado tras Acta `B5`)* |
| **3. Responsable técnico / rol** | Administrador de Base de Datos y Operación DevOps (`@andressalinasvargas`) |
| **4. Propósito y alcance técnico** | Asegurar persistencia relacional privada (`PostgreSQL 16`), **doble respaldo externo cifrado diario (`02:00` y `14:00 COT`, `AES-256`)** fuera de la infraestructura primaria y vigilancia continua para cumplir `POL-DIS-01..03` y `ANS-01`–`ANS-04`. |
| **5. Cantidad y unidad de medida** | `1` motor `PostgreSQL 16` + **`300 GB`** almacenamiento de objetos compatible `S3` (`SUG-01`) + `1` monitor externo continuo cada `60 s` por `36` meses. |
| **6. Trazabilidad de requisitos** | `RNF-05`, `RNF-06`, `TdR-04`, `TdR-06`, `TdR-07`, `ANS-01`–`ANS-04` |
| **7. Actores y permisos de acceso** | Acceso exclusivo desde `[N4]` por red privada (`TCP 5432`), cuenta técnica de respaldo con permisos mínimos de escritura/lectura S3 y acceso de solo lectura de alertas para soporte `[N7]`. |
| **8. Interfaces y protocolos estándar** | Protocolo `PostgreSQL` sobre red privada `TCP 5432`, API compatible `S3` sobre `HTTPS TLS 1.3`, webhooks de alerta / correo y sondeo estándar `HTTP/HTTPS`. |
| **10. Arquitectura, persistencia y diseño** | Implementa `AdaptadorPersistenciaSQL` sobre `12` tablas `3FN`; desacoplado mediante `pg_dump` comprimido y `rclone`/cliente S3 estándar sin atadura propietaria. |
| **11. Normatividad legal y técnica** | `Ley 1581/2012` y `Decreto 1074/2015` (transmisión nacional/internacional bajo contrato de encargado), `Ley 527/1999` (integridad para consulta posterior), `ISO/IEC 25010:2023` (fiabilidad). |
| **12. Seguridad, privacidad y licenciamiento** | Cifrado en reposo `AES-256`, cifrado en tránsito `TLS 1.3`, cláusula de encargado de tratamiento sin transferencia autónoma de datos; `PostgreSQL License` (permisiva) + suscripciones cloud portables. |
| **13. Garantía y niveles de servicio** | Disponibilidad mensual plataforma `>= 99,5 %`, **`RPO <= 12 h`** (`SUG-01`), `RTO <= 2 h`, primera respuesta incidente crítico **`P1 <= 20 min`** (`SUG-02`). |
| **14. Criterios de aceptación y pruebas** | Ejecución satisfactoria de respaldos automáticos `02:00` y `14:00 COT`, prueba mensual de restauración íntegra en entorno aislado (`POL-DIS-02`) y disparo verificado de alerta redundante `P1`. |
| **15. Observaciones** | El proveedor de respaldo S3 debe aceptar contrato o adenda de tratamiento por encargo (transmisión) y permitir portabilidad estándar de archivos `.dump.enc` sin penalidad prohibitiva de egreso. |
| **16. Historial y vigencia** | `v1.0` (`2026-11-30`): baseline. **`v1.1` (`2026-12-01`)**: `RPO 24 h → 12 h`, cuota S3 `200 → 300 GB` (`SUG-01`) y `P1 30 → 20 min` (`SUG-02`). |

### Campo 9 · Subtabla de características medibles (`FT-SYP-002` — `7` características)

| # | Característica técnica medible | Valor exigido | Unidad | Método de verificación objetivo |
|---:|---|---:|---|---|
| **1** | Disponibilidad mensual medida del servicio (`ANS-01`) | `>= 99,5` | % mensual (`<= 3,6 h` caída) | Reporte mensual acumulado del monitor externo `[N7]` con sondeo cada `60 s`. |
| **2** | Frecuencia de sondeo externo y alertas redundantes `P1` | `<= 60` (`P1 <= 20 min`) | segundos (`s`) | Log de verificaciones `HTTPS` en consola `[N7]` (`>= 43.200` chequeos/mes) + SMS/webhook. |
| **3** | Punto Objetivo de Recuperación (`RPO` — `ANS-03`) | **`<= 12`** | horas (`h`) | Registro de cron `02:00` y `14:00 COT` y marca de último snapshot íntegro en `[N6]`. |
| **4** | Tiempo Objetivo de Recuperación (`RTO` — `ANS-04`) | `<= 2` | horas (`h`) | Cronometraje de simulacro mensual de restauración completa hacia BD limpia (`POL-DIS-02`). |
| **5** | Retención mínima de respaldos externos | `>= 30` | días calendario | Verificación de política de ciclo de vida del bucket S3 (`[N6]`) y conteo de archivos. |
| **6** | Capacidad contratada de respaldo (`v1.1` · `SUG-01`) | **`300`** | `GB` | Cuota configurada en bucket `[N6]` para `2` copias/día y crecimiento `36` meses (`A5`). |
| **7** | Cifrado en reposo y tránsito de respaldos | `AES-256` + `TLS 1.3` | estándar criptográfico | Verificación de cabecera de cifrado del objeto y configuración TLS del cliente S3. |

---

## Ficha `FT-SYP-003` · Infraestructura de Cómputo: Servidor de Aplicación API Docker (`[N4]`)

| Campo estándar | Especificación diligenciada |
|---|---|
| **1. Código y nombre** | `FT-SYP-003` — **Servidor Virtual de Aplicación API (`VPS` Linux `[N4]`)** *(Infraestructura — agnóstico de proveedor)* |
| **2. Versión, fecha y estado** | `v1.0` · `2026-11-30` · `En validación` |
| **3. Responsable técnico / rol** | Ingeniero DevOps / Infraestructura (`@andressalinasvargas`) |
| **4. Propósito y alcance técnico** | Alojar en contenedores aislados la aplicación **Fotocopiadora SyP** (`FastAPI`, `Uvicorn`, `9` routers, activos estáticos PWA y lógica Hexagonal) atendiendo `30` usuarios concurrentes de las `2` sedes y clientes web. |
| **5. Cantidad y unidad de medida** | `1` instancia `VPS` Linux productiva dedicada al plano de aplicación (`[N4]`) contratada por `36` meses (pago mensual recurrente). |
| **6. Trazabilidad de requisitos** | `RNF-01`, `RNF-04`, `RNF-05`, `TdR-01`–`TdR-08` |
| **7. Actores y permisos de acceso** | Acceso público entrante permitido **únicamente** desde `[N3]` (`HTTPS 443`); administración administrativa vía `SSH` por llave pública restringida; enlace saliente a `[N5]` por VPC privada. |
| **8. Interfaces y protocolos estándar** | Sistema operativo Linux LTS x86_64 estándar, `Docker Engine` / OCI, `ASGI Uvicorn`, red privada `VPC`/`VLAN` y puente `REST/JSON`. |
| **10. Arquitectura, persistencia y diseño** | Nodo `[N4]` del diagrama de despliegue (`B3`), físicamente separado del nodo de BD `[N5]` para contención de superficie de ataque y escalamiento independiente. |
| **11. Normatividad legal y técnica** | `Ley 1581/2012` (medidas técnicas de seguridad en tratamiento), `ISO/IEC 25010:2023` (eficiencia de desempeño y seguridad). |
| **12. Seguridad, privacidad y licenciamiento** | Firewall perimetral cerrado por defecto, ejecución no-root en contenedor, variables sensibles inyectadas por entorno cifrado; kernel Linux `GPL-2.0` en host sin derivar código propietario de aplicación. |
| **13. Garantía y niveles de servicio** | SLA de infraestructura física del proveedor `>= 99,9 %` (respalda cumplimiento `ANS-01` `99,5 %` extremo a extremo) y reemplazo automático de hipervisor ante falla hardware. |
| **14. Criterios de aceptación y pruebas** | Verificación `lscpu`, `free -h`, `df -h`, test de transferencia de red y despliegue reproducible mediante archivo `docker-compose` / contenedor OCI limpio. |
| **15. Observaciones** | Especificación neutra de fabricante: cualquier proveedor cloud (`B1` Cat. 1) que iguale o supere estas `7` características medibles en región Américas es elegible. |
| **16. Historial y vigencia** | `v1.0` (`2026-11-30`): especificación base Variante B alineada con `A5`, `B1` y `B2`. |

### Campo 9 · Subtabla de características medibles (`FT-SYP-003` — `7` características)

| # | Característica técnica medible | Valor exigido | Unidad | Método de verificación objetivo |
|---:|---|---:|---|---|
| **1** | Capacidad de procesamiento | `>= 2` | `vCPU` x86_64 | Comando `nproc` / `lscpu` en consola Linux del nodo `[N4]`. |
| **2** | Memoria RAM dedicada | `>= 4` | `GB` (`GiB`) | Comando `free -m` comprobando mínimo `3.800 MiB` útiles sin swap forzado. |
| **3** | Almacenamiento local rápido | `>= 80` | `GB SSD / NVMe` | Comando `df -h /` validando volumen asignado e IOPS suficientes para logs/contenedores. |
| **4** | Transferencia saliente mensual incluida | `>= 3` (objetivo `4`) | `TB / mes` | Ficha oficial del plan contratado y medidor de tráfico mensual frente a `A5`. |
| **5** | Latencia de red promedio hacia Colombia | `<= 95` | `ms` RTT | Medición `ping` / `curl -w %{time_connect}` desde Neiva hacia región US-East/Miami. |
| **6** | Disponibilidad garantizada de cómputo IaaS | `>= 99,9` | `%` mensual | Contrato SLA publicado por el proveedor evaluado en `B1`. |
| **7** | Aislamiento de red privada (VPC) | `1` red privada | VLAN/VPC dedicada | Verificación de interfaz privada RFC 1918 (`10.x.x.x`) enlazando `[N4]` con `[N5]`. |

---

## Ficha `FT-SYP-004` · Infraestructura de Datos y Borde: Servidor BD Privado (`[N5]`) + Borde TLS 1.3 (`[N3]`)

| Campo estándar | Especificación diligenciada |
|---|---|
| **1. Código y nombre** | `FT-SYP-004` — **Servidor Virtual Base de Datos Privado (`[N5]`) y Borde DNS/Proxy `TLS 1.3` (`[N3]`)** *(Infraestructura)* |
| **2. Versión, fecha y estado** | `v1.0` · `2026-11-30` · `En validación` |
| **3. Responsable técnico / rol** | Administrador de Base de Datos y Seguridad de Red (`@andressalinasvargas`) |
| **4. Propósito y alcance técnico** | Proporcionar un nodo aislado sin exposición directa a Internet para `PostgreSQL 16` (`[N5]`) y una capa perimetral DNS/Proxy inverso con cifrado `TLS 1.3`, certificados automáticos y cabeceras `CSP`/`HSTS` (`[N3]`). |
| **5. Cantidad y unidad de medida** | `1` instancia `VPS` Linux privada para BD (`[N5]`) + `1` dominio `.com`/`.com.co` y borde proxy `TLS 1.3` (`[N3]`) contratados por `36` meses. |
| **6. Trazabilidad de requisitos** | `RNF-05`, `RNF-06`, `POL-INT-01..03`, `POL-CON-02`, `TdR-06`, `TdR-07` |
| **7. Actores y permisos de acceso** | `[N3]` recibe tráfico público exclusivamente por puerto `443`; `[N5]` acepta conexiones `TCP 5432` **exclusivamente** desde la IP privada de `[N4]`. |
| **8. Interfaces y protocolos estándar** | `DNS` + `HTTPS 443` (`TLS 1.3` / `HTTP/2`), `ACME Let's Encrypt`, protocolo `PostgreSQL TCP 5432` exclusivamente intra-VPC. |
| **10. Arquitectura, persistencia y diseño** | Conforma el perímetro seguro `[N3]` y el plano privado `[N5]` (`12` tablas `3FN`, índices de unicidad y llaves foráneas de `G2-P2`). |
| **11. Normatividad legal y técnica** | `Ley 1581/2012` y `Decreto 1074/2015` (integridad, confidencialidad y circulación restringida de PII), `ISO/IEC 25010:2023` (seguridad y confidencialidad). |
| **12. Seguridad, privacidad y licenciamiento** | Cifrado obligatorio `TLS 1.3`, rechazo de tráfico HTTP plano (redirección HSTS), puerto `5432` bloqueado en firewall público, volúmenes cifrados en reposo; estándares abiertos sin bloqueo propietario. |
| **13. Garantía y niveles de servicio** | SLA IaaS de nodo `[N5]` `>= 99,9 %` y renovación automática sin interrupción de certificados `TLS` cada `60` días. |
| **14. Criterios de aceptación y pruebas** | Escaneo externo (`nmap`) confirmando puerto `5432` cerrado desde Internet, prueba `SSL Labs >= A` / `TLS 1.3` habilitado y validación de conectividad privada `[N4] -> [N5]`. |
| **15. Observaciones** | Separar `[N5]` de `[N4]` evita que un reinicio o incidente en el plano de aplicación web comprometa directamente el motor de datos ni bloquee el plano de respaldos hacia `[N6]`. |
| **16. Historial y vigencia** | `v1.0` (`2026-11-30`): especificación base Variante B trazada a `B1`, `B2` y `B3`. |

### Campo 9 · Subtabla de características medibles (`FT-SYP-004` — `7` características)

| # | Característica técnica medible | Valor exigido | Unidad | Método de verificación objetivo |
|---:|---|---:|---|---|
| **1** | Procesamiento y RAM del nodo BD `[N5]` | `>= 2 vCPU / >= 4 GB` | `vCPU / GB RAM` | Verificación `nproc` y `free -m` en `[N5]` (soporta buffers PostgreSQL y concurrencia `30`). |
| **2** | Almacenamiento SSD del nodo BD `[N5]` | `>= 80` | `GB SSD / NVMe` | Verificación `df -h` asegurando espacio para datos 36m + WAL + volcados temporales. |
| **3** | Exposición pública del puerto `PostgreSQL` (`5432`) | `0` puertos públicos | puertos expuestos | Escaneo externo `nmap -p 5432 <IP_publica>` con resultado `filtered/closed`. |
| **4** | Protocolo de transporte en borde `[N3]` | `TLS 1.3` (min. `1.2`) | protocolo TLS | Prueba `openssl s_client -tls1_3` y auditoría de cabeceras `Strict-Transport-Security`. |
| **5** | Vigencia y renovación automática SSL | `<= 90` días (renueva a `60` d) | días | Inspección de certificado `X.509` emitido y tarea automática ACME verificada. |
| **6** | Cabeceras de seguridad HTTP activas | `HSTS + CSP + X-Frame` | cabeceras HTTP | Comando `curl -I https://<dominio>` confirmando presencia de políticas de seguridad. |
| **7** | Capacidad máxima de conexiones BD concurrentes | `>= 100` | conexiones (`max_connections`) | Consulta SQL `SHOW max_connections;` en `[N5]` superando holgadamente el pico `30`. |
