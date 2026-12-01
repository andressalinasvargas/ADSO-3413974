# B2 · Resumen del Presupuesto de Software y Hardware — Fotocopiadora SyP (`v1.1`)

> **English version:** [english/02-budget-summary.md](english/02-budget-summary.md)  
> **Libro maestro Excel con fórmulas vivas (`v1.1`):** [`02-presupuesto-software-hardware.xlsx`](02-presupuesto-software-hardware.xlsx) (`5` hojas: `1_Parametros_Variante`, `2_Matriz_Riesgos`, `3_Presupuesto_B2`, `4_Flujo_36_Meses`, **`5_Control_Cambios_v1.1`**).  
> **Consistencia 1:1:** Coincide exactamente con [`06-estimacion-economica.xlsx`](../G3-P1-fotocopiadora-syp/06-estimacion-economica.xlsx) (`A6` `v1.1`), [`05-acta-validacion.md`](05-acta-validacion.md) (`B5`) y [`07-propuesta-tecnica-v1.1.md`](07-propuesta-tecnica-v1.1.md) (`B7`).

---

## 1. Reglas de cálculo (`Anexo D`) y efecto de la validación `v1.1` (`2026-12-01`)

- **Moneda y TRM:** Cifras en **COP sin IVA** hasta la fila final; **`TRM = $4.000 COP/USD`**.
- **Contingencia cuantitativa (`2_Matriz_Riesgos`):** `SUMA(P × I)` sobre `6` riesgos (`R-01`–`R-06`). Tras `SUG-01` (`RPO <= 12 h`, `2` copias/día en `300 GB`), `R-03` baja de `15 %` a `10 %` (`-$140.000`), resultando en **`$3.085.000 COP`** en Año 1 (**`7,00 %`** del Subtotal Base) y `$765.000/año` en Años 2 y 3.
- **Margen declarado sobre precio de venta (`15 %`):** `Precio_Neto = ROUND(Costo_Total / (1 - 0,15), 0)` (equivale a recargo del `17,65 %` sobre costo).
- **IVA `19 %` al final:** Aplicado sobre el Precio Neto.
- **Nodos `[N1]` y `[N2]`:** Marcados explícitamente como **`EXCLUIDO ($0)`**; `[N4]` y `[N5]` permanecen separados (`SUG-05` rechazada).

---

## 2. Presupuesto consolidado `v1.1` por categoría (`7` categorías, `12` y `36` meses)

| Categoría | SW / HW | Clasificación | Recurrencia | Nodos `B3/B7` | Año 1 (`COP`) | Año 2 (`COP`) | Año 3 (`COP`) | Total `36m` (`COP`) | `% Costo 36m` |
|---|---|---|---|---|---:|---:|---:|---:|---:|
| **1. Talento Humano (`443 h` PERT `v1.1`)** | Software | Directo | Único | `[N3]`–`[N7]` | `$30.800.000` | `$0` | `$0` | `$30.800.000` | `46,47 %` |
| **2. Licencias OSS (`$0`) y Registro DNDA** | Software | Directo | Único | `[N4],[N5]` | `$650.000` | `$0` | `$0` | `$650.000` | `0,98 %` |
| **3. Hardware / IaaS** *(`[N1]`,`[N2]` `$0`)* | Hardware | Directo | Recurrente | `[N4],[N5]` | `$2.304.000` | `$2.304.000` | `$2.304.000` | `$6.912.000` | `10,43 %` |
| **4. Nube: Dominio, S3 `300 GB` y Monitor** | Hardware/Red | Directo | Recurrente | `[N3],[N6],[N7]` | `$736.080` | `$736.080` | `$736.080` | `$2.208.240` | `3,33 %` |
| **5. Capacitación, Manuales y Soporte (`7 h/m`)** | Software | Directo | Único + Rec. | `[N1],[N2],[N4]`–`[N7]` | `$6.720.000` | `$5.460.000` | `$5.460.000` | `$17.640.000` | `26,62 %` |
| **6. Costos Indirectos Prorrateados** | Software | Indirecto | Único + Rec. | Transversal | `$2.850.000` | `$300.000` | `$300.000` | `$3.450.000` | `5,21 %` |
| **SUBTOTAL BASE (Categorías 1 a 6)** | — | — | — | — | **`$44.060.080`** | **`$8.800.080`** | **`$8.800.080`** | **`$61.660.240`** | `93,04 %` |
| **7. Reserva de Contingencia (`SUMA(P × I)`)** | Mixto | Indirecto | Mixto | `[N3]`–`[N7]` | `$3.085.000` | `$765.000` | `$765.000` | `$4.615.000` | `6,96 %` |
| **COSTO TOTAL DEL PROYECTO (sin IVA)** | — | — | — | — | **`$47.145.080`** | **`$9.565.080`** | **`$9.565.080`** | **`$66.275.240`** | **`100,00 %`** |
| **Precio de Venta Neto (`Margen 15 % s/precio`)** | — | — | — | — | `$55.464.800` | `$11.253.035` | `$11.253.035` | `$77.970.870` | — |
| *Utilidad operacional (`15 %` del Precio Neto)* | — | — | — | — | *$8.319.720* | *$1.687.955* | *$1.687.955* | *$11.695.630* | — |
| **IVA `19 %` (aplicado al final sobre Precio Neto)** | — | — | — | — | `$10.538.312` | `$2.138.077` | `$2.138.077` | `$14.814.466` | — |
| **TOTAL OFERTA AL CLIENTE (IVA `19 %` inc.)** | — | — | — | — | **`$66.003.112`** | **`$13.391.112`** | **`$13.391.112`** | **`$92.785.336`** | — |

---

## 3. Control de cambios financiero `v1.0 → v1.1` (hoja `5_Control_Cambios_v1.1`)

| Concepto | Base `v1.0` (`2026-11-30`) | Ajustada `v1.1` (`2026-12-01`) | Delta Año 1 | Delta `36` meses | Origen Acta `B5` |
|---|---:|---:|---:|---:|---|
| Cat. 1 Talento (`439 h → 443 h`) | `$30.540.000` | `$30.800.000` | `+$260.000` | `+$260.000` | `SUG-04` (CSV contadores por sede) |
| Cat. 4 Nube S3 `[N6]` (`200 → 300 GB`) | `$702.720` | `$736.080` | `+$33.360` | `+$100.080` | `SUG-01` (`RPO <= 12 h`) |
| Cat. 5 Soporte ANS (`6 → 7 h/mes`) | `$5.940.000` | `$6.720.000` | `+$780.000` | `+$2.340.000` | `SUG-02` (`P1 <= 20 min`) |
| Cat. 7 Contingencia (`R-03: 15 % → 10 %`) | `$3.225.000` | `$3.085.000` | `-$140.000` | `-$140.000` | Mitigación derivada de `SUG-01` |
| **Costo Total sin IVA** | `$46.211.720` | **`$47.145.080`** | `+$933.360` | `+$2.560.080` | — |
| **TOTAL CLIENTE (`IVA 19 %` incluido)** | **`$64.696.408`** | **`$66.003.112`** | **`+$1.306.704`** | **`+$3.584.112`** | **Cumple tope `$70M` (`$3.996.888` holgura)** |
