# A set with dates and missing values

A machine learning team needs a set with dates, missing values and several arrays to test its preprocessing: imputation, scaling and train/test split.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/numpy-advanced/a-set-with-dates-and-missing-values.numpy.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/numpy-advanced/data/a-set-with-dates-and-missing-values.npz)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

16 arrays of shape `(1000,)` (`antiguedad_meses` int64, `ingreso_mensual` float64, `visitas_mes` int64, `tickets_soporte` int64, `descuento_pct` int64, `puntuacion` float64, `mensualidad` float64, `limite_datos_gb` int64, `meses_sin_pago` int64, `abandono` bool, `fecha_alta` datetime64[D], `fecha_primer_pago` datetime64[D], `nivel_riesgo` int64, `uso_app_horas` float64, `satisfaccion` float64, `edad` int64). First 5 rows:

| antiguedad_meses | ingreso_mensual | visitas_mes | tickets_soporte | descuento_pct | puntuacion | mensualidad | limite_datos_gb | meses_sin_pago | abandono | fecha_alta | fecha_primer_pago | nivel_riesgo | uso_app_horas | satisfaccion | edad |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 37 | 8382.57 | 9 | 2 | 14 | 0.477 | 65.76 | 102 | 2 | False | 2023-10-08 | 2023-11-27 | 4 | 25.2 | 6.0 | 45 |
| 34 | 3955.6 | 19 | 2 | 20 | 0.725 | 12.44 | 8 | 3 | False | 2023-12-29 | 2024-02-24 | 3 | 35.4 | 10.0 | 77 |
| 32 | 8225.92 | 4 | 6 | 3 | 0.285 | 21.24 | 30 | 1 | False | 2024-03-11 | 2024-04-15 | 2 | 13.5 | nan | 33 |
| 21 | 1111.59 | 12 | 7 | 14 | 0.45 | 63.85 | 103 | 0 | False | 2025-02-07 | 2025-03-19 | 3 | 8.8 | 8.0 | 40 |
| 22 | 1522.99 | 19 | 4 | 8 | 0.213 | 25.4 | 31 | 3 | False | 2025-01-22 | 2025-03-04 | 3 | 12.5 | 9.0 | 31 |

## Details

| | |
|---|---|
| Format | NumPy |
| Level | Advanced |
| Domain | Machine learning |
| Rows | 1,000 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

A machine learning team needs a set with dates, missing values and several arrays to test its preprocessing: imputation, scaling and train/test split. Building it by hand with statistical sense takes days.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Advanced** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 1 |
| Fields | 19 |
| Relations | 6 |
| Messenger pairs | 0 |
| Formulas | 0 |
| Noisy fields and error scenarios | 0 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Data Science → NPY/NPZ** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
