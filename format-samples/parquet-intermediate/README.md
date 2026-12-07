# Sales with totals and real nulls

The analytics team calculates revenue and can't trust columns where the sales rep is missing for no reason or the total doesn't match units × price.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/parquet-intermediate/sales-with-totals-and-real-nulls.parquet.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/parquet-intermediate/data/sales-with-totals-and-real-nulls.parquet)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

First 10 rows:

| venta_id | fecha_venta | tienda | producto | unidades | precio_unitario | promocion | descuento_pct | total | canal | vendedor | hora_venta |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 2025-12-14 | Tienda Guadalajara | Cafetera | 2 | 87.96 | Ninguna | 0 | 175.92 | Tienda física | Esmeralda Narváez | 14:42:14 |
| 2 | 2026-01-20 | Tienda Ciudad de México | Lámpara de escritorio | 2 | 28.28 | Temporada | 8 | 52.0352 | Tienda física | Homero Corral | 10:09:13 |
| 3 | 2025-11-29 | Tienda Ciudad de México | Lámpara de escritorio | 3 | 18.25 | Ninguna | 0 | 54.75 | Tienda física | Ruby Corral | 11:54:51 |
| 4 | 2026-11-06 | Tienda Ciudad de México | Lámpara de escritorio | 4 | 23.66 | Temporada | 12 | 83.2832 | Tienda física | Samuel Montemayor | 13:06:46 |
| 5 | 2026-10-23 | Tienda Guadalajara | Botella térmica | 4 | 21.29 | Temporada | 9 | 77.4956 | Tienda física | Daniel Quiñónez | 14:59:49 |
| 6 | 2026-08-14 | Tienda en línea | Botella térmica | 3 | 22.47 | Ninguna | 0 | 67.41 | En línea |  | 18:15:41 |
| 7 | 2026-11-22 | Tienda Ciudad de México | Cafetera | 2 | 112.30 | Temporada | 16 | 188.664 | Tienda física | Sessa Fonseca | 12:04:03 |
| 8 | 2026-03-11 | Tienda Monterrey | Lámpara de escritorio | 2 | 44.11 | Liquidación | 38 | 54.6964 | Tienda física | Bianca Alva | 17:14:24 |
| 9 | 2026-03-29 | Tienda Ciudad de México | Lámpara de escritorio | 2 | 57.78 | Ninguna | 0 | 115.56 | Tienda física | Irene Prado | 15:40:42 |
| 10 | 2026-01-31 | Tienda Guadalajara | Audífonos | 1 | 36.42 | Ninguna | 0 | 36.42 | Tienda física | Frida Peralta | 20:18:47 |

## Details

| | |
|---|---|
| Format | Parquet |
| Level | Intermediate |
| Domain | Sales analytics |
| Rows | 1,000 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

The analytics team calculates revenue and can't trust columns where the sales rep is missing for no reason or the total doesn't match units × price. Here the total is calculated and nulls are real nulls, with a business reason.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Intermediate** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 1 |
| Fields | 12 |
| Relations | 5 |
| Messenger pairs | 0 |
| Formulas | 1 |
| Noisy fields and error scenarios | 0 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Data Science → Parquet** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
