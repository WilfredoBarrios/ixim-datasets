# Types that travel intact

A data engineer exports sales to a data lake, and the CSV files lose their types: amounts lose precision and dates become text.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/parquet-basic/types-that-travel-intact.parquet.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/parquet-basic/data/types-that-travel-intact.parquet)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

## Data preview

First 10 rows:

| venta_id | fecha_venta | tienda | producto | unidades | precio_unitario |
|---|---|---|---|---|---|
| 1 | 2026-03-17 | Tienda Guadalajara | Lámpara de escritorio | 3 | 19.74 |
| 2 | 2026-07-27 | Tienda Monterrey | Cafetera | 1 | 117.72 |
| 3 | 2026-09-24 | Tienda Ciudad de México | Botella térmica | 2 | 13.09 |
| 4 | 2026-04-23 | Tienda Ciudad de México | Audífonos | 3 | 23.07 |
| 5 | 2026-04-14 | Tienda Guadalajara | Audífonos | 2 | 15.78 |
| 6 | 2026-08-09 | Tienda Ciudad de México | Audífonos | 3 | 76.39 |
| 7 | 2026-04-03 | Tienda Monterrey | Botella térmica | 2 | 15.82 |
| 8 | 2026-06-20 | Tienda Ciudad de México | Audífonos | 1 | 82.23 |
| 9 | 2026-02-25 | Tienda en línea | Mochila | 1 | 82.54 |
| 10 | 2026-04-27 | Tienda Ciudad de México | Audífonos | 1 | 91.25 |

## Details

| | |
|---|---|
| Format | Parquet |
| Level | Basic |
| Domain | Sales analytics |
| Rows | 1,000 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

A data engineer exports sales to a data lake, and the CSV files lose their types: amounts lose precision and dates become text. This Parquet keeps exact decimals and dates with their type.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Basic** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 1 |
| Fields | 6 |
| Relations | 2 |
| Messenger pairs | 0 |
| Formulas | 0 |
| Noisy fields and error scenarios | 0 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Data Science → Parquet** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
