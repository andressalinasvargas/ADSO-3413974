# B2 · Resumen del Presupuesto de Software y Hardware — Fotocopiadora SyP

> **English version:** [english/02-budget-summary.md](english/02-budget-summary.md)  
> **Libro maestro Excel con fórmulas vivas:** [`02-presupuesto-software-hardware.xlsx`](02-presupuesto-software-hardware.xlsx) (`4` hojas: `1_Parametros_Variante`, `2_Matriz_Riesgos`, `3_Presupuesto_B2`, `4_Flujo_36_Meses`).  
> **Consistencia 1:1:** Todas las cifras coinciden exactamente con [`06-estimacion-economica.xlsx`](../G3-P1-fotocopiadora-syp/06-estimacion-economica.xlsx) (`A6`), [`01-comparativo-proveedores.xlsx`](01-comparativo-proveedores.xlsx) (`B1`) y [`03-propuesta-tecnica-v1.0.md`](03-propuesta-tecnica-v1.0.md) (`B3`).

---

## 1. Reglas de cálculo aplicadas (`Anexo D` de `Rubricas_G3.md`)

- **Moneda y TRM:** Valores expresados en **COP sin IVA** hasta la fila final de IVA; conversión fija **`TRM = $4.000 COP/USD`**.
- **Contingencia cuantitativa:** Calculada automáticamente en `2_Matriz_Riesgos` como `SUMA(Probabilidad × Impacto)` de `6` riesgos (`R-01`–`R-06`), dando **`$3.225.000 COP`** en el Año 1 (**`7,50 %`** del Subtotal Base, dentro del rango sano `5 %`–`15 %`) y `$765.000/año` en Años 2 y 3 para riesgos recurrentes (`R-04` y `R-06`).
- **Margen de utilidad declarado sobre precio de venta (`15 %`):** Se aplica la fórmula `Precio_Neto = ROUND(Costo_Total / (1 - 0,15), 0)` (equivalente a un recargo del `17,65 %` sobre el costo; **no** se confunde margen sobre precio con recargo sobre costo).
- **IVA `19 %` al final:** Calculado sobre el `Precio de Venta Neto`, sin inflar costos base.
- **Trazabilidad explícita a nodos `[N1]`–`[N7]`:** Cada rubro referencia su nodo en [`03-diagrama-arquitectura-despliegue-g3.svg`](03-diagrama-arquitectura-despliegue-g3.svg); `[N1]` y `[N2]` quedan marcados explícitamente como **`EXCLUIDO ($0)`**.

---

## 2. Presupuesto consolidado por categoría (`7` categorías, `12` y `36` meses)

| Categoría | SW / HW | Clasificación | Recurrencia | Nodos `B3` | Año 1 (`COP`) | Año 2 (`COP`) | Año 3 (`COP`) | Total `36m` (`COP`) | `% Costo 36m` |
|---|---|---|---|---|---:|---:|---:|---:|---:|
| **1. Talento Humano (`439 h` PERT)** | Software | Directo | Único | `[N3]`–`[N7]` | `$30.540.000` | `$0` | `$0` | `$30.540.000` | `47,93 %` |
| **2. Licencias OSS (`$0`) y Registro DNDA** | Software | Directo | Único | `[N4],[N5]` | `$650.000` | `$0` | `$0` | `$650.000` | `1,02 %` |
| **3. Hardware / Infraestructura IaaS** *(`[N1]`,`[N2]` `$0`)* | Hardware | Directo | Recurrente | `[N4],[N5]` | `$2.304.000` | `$2.304.000` | `$2.304.000` | `$6.912.000` | `10,85 %` |
| **4. Nube, Red, Respaldo S3 y Monitoreo** | Hardware/Red | Directo | Recurrente | `[N3],[N6],[N7]` | `$702.720` | `$702.720` | `$702.720` | `$2.108.160` | `3,31 %` |
| **5. Capacitación, Manuales y Soporte ANS** | Software | Directo | Único + Rec. | `[N1],[N2],[N4]`–`[N7]` | `$5.940.000` | `$4.680.000` | `$4.680.000` | `$15.300.000` | `24,01 %` |
| **6. Costos Indirectos Prorrateados** | Software | Indirecto | Único + Rec. | Transversal | `$2.850.000` | `$300.000` | `$300.000` | `$3.450.000` | `5,41 %` |
| **SUBTOTAL BASE (Categorías 1 a 6)** | — | — | — | — | **`$42.986.720`** | **`$7.986.720`** | **`$7.986.720`** | **`$58.960.160`** | `92,54 %` |
| **7. Reserva de Contingencia (`SUMA(P × I)`)** | Mixto | Indirecto | Mixto | `[N3]`–`[N7]` | `$3.225.000` | `$765.000` | `$765.000` | `$4.755.000` | `7,46 %` |
| **COSTO TOTAL DEL PROYECTO (sin IVA)** | — | — | — | — | **`$46.211.720`** | **`$8.751.720`** | **`$8.751.720`** | **`$63.715.160`** | **`100,00 %`** |
| **Precio de Venta Neto (`Margen 15 % s/precio`)** | — | — | — | — | `$54.366.729` | `$10.296.141` | `$10.296.141` | `$74.959.011` | — |
| *Utilidad operacional (`15 %` del Precio Neto)* | — | — | — | — | *$8.155.009* | *$1.544.421* | *$1.544.421* | *$11.243.851* | — |
| **IVA `19 %` (aplicado al final sobre Precio Neto)** | — | — | — | — | `$10.329.679` | `$1.956.267` | `$1.956.267` | `$14.242.213` | — |
| **TOTAL OFERTA AL CLIENTE (IVA `19 %` inc.)** | — | — | — | — | **`$64.696.408`** | **`$12.252.408`** | **`$12.252.408`** | **`$89.201.224`** | — |

---

## 3. Desglose analítico (`3_Presupuesto_B2` filas 34–39) y verificación de tope

| Indicador de control | Año 1 (`COP`) | Año 2 (`COP`) | Año 3 (`COP`) | Total `36` meses (`COP`) |
|---|---:|---:|---:|---:|
| **Software + Servicios + Indirectos (sin contingencia)** | `$39.980.000` | `$4.980.000` | `$4.980.000` | `$49.940.000` |
| **Hardware / IaaS / Nube (`[N3]`–`[N7]`; `[N1]`,`[N2]` `$0`)** | `$3.006.720` | `$3.006.720` | `$3.006.720` | `$9.020.160` |
| **Costos Directos totales** | `$40.136.720` | `$7.686.720` | `$7.686.720` | `$55.510.160` |
| **Costos Indirectos + Contingencia** | `$6.075.000` | `$1.065.000` | `$1.065.000` | `$8.205.000` |
| **Costos Únicos (`CAPEX`)** | `$35.300.000` | `$0` | `$0` | `$35.300.000` |
| **Costos Recurrentes (`OPEX`)** | `$7.686.720` | `$7.986.720` | `$7.986.720` | `$23.660.160` |

- **Validación contra tope de Variante B (`$70.000.000 COP` IVA incluido):** La oferta Año 1 de **`$64.696.408 COP`** cumple cómodamente dejando un margen disponible de **`$5.303.592 COP`** (`7,58 %` bajo el techo presupuestal).
