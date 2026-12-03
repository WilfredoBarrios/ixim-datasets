# Numeric matrix ready to load

A data scientist needs a feature matrix to test their code with np.load, with no cleaning or conversion.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/numpy-basic/numeric-matrix-ready-to-load.numpy.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/numpy-basic/data/numeric-matrix-ready-to-load.npy)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

## Data preview

Shape `(1000, 6)`, dtype `float64`. First 5 rows:

```text
[[3.30000e+01 8.37796e+03 2.40000e+01 3.00000e+00 1.60000e+01 7.81000e-01]
 [7.00000e+01 4.56859e+03 2.00000e+00 0.00000e+00 1.70000e+01 3.69000e-01]
 [6.10000e+01 1.93704e+03 1.80000e+01 8.00000e+00 1.40000e+01 4.30000e-02]
 [2.70000e+01 8.97276e+03 1.20000e+01 4.00000e+00 2.20000e+01 7.84000e-01]
 [6.70000e+01 4.15633e+03 2.30000e+01 4.00000e+00 2.10000e+01 5.96000e-01]]
```

## Details

| | |
|---|---|
| Format | NumPy |
| Level | Basic |
| Domain | Machine learning |
| Rows | 1,000 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

A data scientist needs a feature matrix to test their code with np.load, with no cleaning or conversion. This NPY file is a flat numeric array with a single type.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Basic** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 1 |
| Fields | 6 |
| Relations | 0 |
| Messenger pairs | 0 |
| Formulas | 0 |
| Noisy fields and error scenarios | 0 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Data Science → NPY/NPZ** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
