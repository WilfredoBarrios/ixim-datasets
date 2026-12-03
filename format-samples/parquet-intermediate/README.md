# Sales with totals and real nulls

The analytics team calculates revenue and can't trust columns where the sales rep is missing for no reason or the total doesn't match units × price.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/parquet-intermediate/sales-with-totals-and-real-nulls.parquet.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/parquet-intermediate/data/sales-with-totals-and-real-nulls.parquet)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

## Data preview

First 10 rows:

| venta_id | fecha_venta | tienda | producto | unidades | precio_unitario | promocion | descuento_pct | total | canal | vendedor | hora_venta |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 2026-05-11 | Tienda Ciudad de México | Lámpara de escritorio | 4 | 35.51 | Liquidación | 27 | 103.6892 | Tienda física | Judith Angulo | 09:00:10 |
| 2 | 2026-04-18 | Tienda Monterrey | Botella térmica | 2 | 25.55 | Ninguna | 0 | 51.1 | Tienda física | Vanesa Ríos | 20:13:11 |
| 3 | 2026-03-01 | Tienda Monterrey | Botella térmica | 4 | 29.37 | Temporada | 16 | 98.6832 | Tienda física | Óscar Colón | 13:40:12 |
| 4 | 2026-09-23 | Tienda Guadalajara | Audífonos | 2 | 56.20 | Temporada | 5 | 106.78 | Tienda física | María Luisa Castillo | 12:22:45 |
| 5 | 2025-11-25 | Tienda en línea | Mochila | 1 | 38.48 | Ninguna | 0 | 38.48 | En línea |  | 13:01:42 |
| 6 | 2025-12-11 | Tienda Monterrey | Audífonos | 3 | 45.44 | Ninguna | 0 | 136.32 | Tienda física | Ana Luisa Luna | 14:17:03 |
| 7 | 2026-08-10 | Tienda en línea | Audífonos | 1 | 19.76 | Ninguna | 0 | 19.76 | En línea |  | 16:29:46 |
| 8 | 2026-08-03 | Tienda Guadalajara | Mochila | 1 | 33.83 | Temporada | 14 | 29.0938 | Tienda física | Luis Corrales | 12:49:44 |
| 9 | 2026-11-09 | Tienda Ciudad de México | Cafetera | 1 | 78.31 | Ninguna | 0 | 78.31 | Tienda física | Nancy Peña | 15:14:19 |
| 10 | 2026-07-22 | Tienda Guadalajara | Mochila | 1 | 68.41 | Temporada | 18 | 56.0962 | Tienda física | Gerardo Trejo | 17:33:57 |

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
