# Features and label

To train a classifier you need the features and the churn label, and the label must carry signal: basic-plan customers churn more than premium ones.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/numpy-intermediate/features-and-label.numpy.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/numpy-intermediate/data/features-and-label.npz)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

10 arrays of shape `(1000,)` (`antiguedad_meses` int64, `ingreso_mensual` float64, `visitas_mes` int64, `tickets_soporte` int64, `descuento_pct` int64, `puntuacion` float64, `mensualidad` float64, `limite_datos_gb` int64, `meses_sin_pago` int64, `abandono` bool). First 5 rows:

| antiguedad_meses | ingreso_mensual | visitas_mes | tickets_soporte | descuento_pct | puntuacion | mensualidad | limite_datos_gb | meses_sin_pago | abandono |
|---|---|---|---|---|---|---|---|---|---|
| 57 | 5444.45 | 20 | 6 | 23 | 0.084 | 10.57 | 10 | 2 | False |
| 44 | 7085.96 | 8 | 8 | 12 | 0.126 | 10.91 | 10 | 4 | False |
| 26 | 3919.28 | 0 | 0 | 16 | 0.294 | 22.31 | 28 | 1 | False |
| 9 | 8745.63 | 16 | 5 | 5 | 0.627 | 34.1 | 47 | 0 | False |
| 44 | 1666.17 | 3 | 0 | 14 | 0.255 | 33.43 | 21 | 2 | False |

## Details

| | |
|---|---|
| Format | NumPy |
| Level | Intermediate |
| Domain | Machine learning |
| Rows | 1,000 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

To train a classifier you need the features and the churn label, and the label must carry signal: basic-plan customers churn more than premium ones. Random data has no signal and the model learns nothing.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Intermediate** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 1 |
| Fields | 11 |
| Relations | 3 |
| Messenger pairs | 0 |
| Formulas | 0 |
| Noisy fields and error scenarios | 0 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Data Science → NPY/NPZ** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
