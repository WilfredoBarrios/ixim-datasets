# Types that travel intact

A data engineer exports sales to a data lake, and the CSV files lose their types: amounts lose precision and dates become text.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/parquet-basic/types-that-travel-intact.parquet.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/parquet-basic/data/types-that-travel-intact.parquet)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

First 10 rows:

| venta_id | fecha_venta | tienda | producto | unidades | precio_unitario |
|---|---|---|---|---|---|
| 1 | 2026-05-27 | Tienda Ciudad de México | Audífonos | 2 | 45.09 |
| 2 | 2026-08-01 | Tienda Ciudad de México | Botella térmica | 5 | 28.48 |
| 3 | 2026-07-09 | Tienda Ciudad de México | Lámpara de escritorio | 1 | 12.91 |
| 4 | 2026-09-22 | Tienda Monterrey | Botella térmica | 2 | 15.42 |
| 5 | 2026-07-23 | Tienda Guadalajara | Cafetera | 1 | 153.28 |
| 6 | 2026-05-05 | Tienda Guadalajara | Botella térmica | 5 | 29.65 |
| 7 | 2026-02-20 | Tienda Ciudad de México | Mochila | 2 | 79.29 |
| 8 | 2026-05-31 | Tienda en línea | Lámpara de escritorio | 4 | 36.60 |
| 9 | 2026-09-12 | Tienda Guadalajara | Cafetera | 1 | 85.68 |
| 10 | 2026-01-21 | Tienda Ciudad de México | Botella térmica | 4 | 33.25 |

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
