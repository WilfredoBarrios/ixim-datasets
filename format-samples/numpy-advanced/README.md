# A set with dates and missing values

A machine learning team needs a set with dates, missing values and several arrays to test its preprocessing: imputation, scaling and train/test split.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/numpy-advanced/a-set-with-dates-and-missing-values.numpy.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/numpy-advanced/data/a-set-with-dates-and-missing-values.npz)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

## Data preview

16 arrays of shape `(1000,)` (`antiguedad_meses` int64, `ingreso_mensual` float64, `visitas_mes` int64, `tickets_soporte` int64, `descuento_pct` int64, `puntuacion` float64, `mensualidad` float64, `limite_datos_gb` int64, `meses_sin_pago` int64, `abandono` bool, `fecha_alta` datetime64[D], `fecha_primer_pago` datetime64[D], `nivel_riesgo` int64, `uso_app_horas` float64, `satisfaccion` float64, `edad` int64). First 5 rows:

| antiguedad_meses | ingreso_mensual | visitas_mes | tickets_soporte | descuento_pct | puntuacion | mensualidad | limite_datos_gb | meses_sin_pago | abandono | fecha_alta | fecha_primer_pago | nivel_riesgo | uso_app_horas | satisfaccion | edad |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 35 | 6578.92 | 3 | 2 | 5 | 0.145 | 25.82 | 35 | 3 | False | 2023-12-08 | 2024-01-24 | 1 | 51.1 | 9.0 | 70 |
| 35 | 3129.8 | 23 | 5 | 1 | 0.562 | 56.38 | 164 | 0 | False | 2023-11-29 | 2024-01-02 | 1 | 16.2 | 1.0 | 62 |
| 26 | 5762.3 | 1 | 3 | 3 | 0.685 | 63.36 | 152 | 3 | False | 2024-09-25 | 2024-11-12 | 4 | 39.2 | 5.0 | 42 |
| 18 | 3209.29 | 6 | 2 | 13 | 0.885 | 34.39 | 35 | 4 | False | 2025-05-01 | 2025-06-09 | 2 | 54.2 | 2.0 | 70 |
| 16 | 6314.51 | 16 | 4 | 4 | 0.248 | 10.37 | 5 | 3 | False | 2025-07-02 | 2025-08-26 | 2 | 21.7 | 3.0 | 71 |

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
