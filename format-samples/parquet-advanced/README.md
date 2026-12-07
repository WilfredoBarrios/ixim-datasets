# A noisy batch to train and clean

The data science team trains and validates a cleaning pipeline; it needs a realistic dataset with controlled noise (missing values and outliers) and exact types, not a perfect file. ⚠ **Contains intentional noise.**

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/parquet-advanced/a-noisy-batch-to-train-and-clean.parquet.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/parquet-advanced/data/a-noisy-batch-to-train-and-clean.parquet)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

First 10 rows:

| venta_id | fecha_venta | tienda | producto | unidades | precio_unitario | promocion | descuento_pct | total | canal | vendedor | hora_venta | ciudad | region | cliente_id | edad_cliente | puntuacion | devuelto | motivo_devolucion |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 2026-06-18 | Tienda en línea | Mochila | 1 | 70.16 | Ninguna | 0 | 70.16 | En línea |  | 15:53:41 | Ciudad de México | Ciudad de México | 01c089e3-32c1-4749-a0df-83511d3ce7c7 | 23 | 3.9 | True | Producto defectuoso |
| 2 | 2026-07-29 | Tienda Guadalajara | Lámpara de escritorio | 1 | 53.75 | Ninguna | 0 | 53.75 | Tienda física | Judith Zúñiga | 15:26:34 | Mérida | Yucatán | 5057affc-72bd-4cda-beee-c328068a2d25 | 19 | 3.7 | True | Producto defectuoso |
| 3 | 2026-09-23 | Tienda Guadalajara | Lámpara de escritorio | 1 | 39.81 | Ninguna | 0 | 39.81 | Tienda física | Paulina Monroy | 12:47:55 | Monterrey | Nuevo León | f4f35946-fe4a-4490-b448-aca287d021bc | 33 | 2.9 | True | Producto defectuoso |
| 4 | 2026-02-15 | Tienda Ciudad de México | Botella térmica | 4 | 31.37 | Ninguna | 0 | 125.48 | Tienda física | Beatriz Prado | 20:55:34 | Guadalajara | Jalisco | f753bfb4-2c57-4d52-b6c7-bda3886412b8 | 71 | 2.4 | True | Producto defectuoso |
| 5 | 2026-06-16 | Tienda Guadalajara | Lámpara de escritorio | 3 | 44.40 | Ninguna | 0 | 133.2 | Tienda física | Cynthia Navarrete | 14:31:46 | Puebla | Puebla | a38e06ed-f2a4-41f0-bc25-d3a7a6c837d0 | 46 | 5.0 | True | Producto defectuoso |
| 6 | 2026-03-02 | Tienda Guadalajara | Mochila | 2 | 33.71 | Ninguna | 0 | 67.42 | Tienda física | Sonia León | 16:14:17 | Monterrey | Nuevo León | 846c46ea-2ecb-416d-802c-4048cd77c301 | 40 | 1.8 | False |  |
| 7 | 2026-03-08 | Tienda Guadalajara | Audífonos | 2 | 63.68 | Ninguna | 0 | 127.36 | Tienda física | Ana Luisa Durán | 15:00:30 | Monterrey | Nuevo León | ea77c3e0-2827-43b7-b575-dbc11fef4e50 | 62 | 1.7 | True | Llegó tarde |
| 8 | 2026-07-14 | Tienda en línea | Lámpara de escritorio | 2 | 53.22 | Ninguna | 0 | 106.44 | En línea |  | 16:58:00 | Puebla | Puebla | 3b9ba3dd-15d9-4e8a-8219-c21622db0e86 | 69 | 4.8 | True | Producto defectuoso |
| 9 | 2026-10-05 | Tienda Guadalajara | Mochila | 1 | 83.86 | Temporada | 9 | 76.3126 | Tienda física | Olivia Montoya | 13:28:12 | Guadalajara | Jalisco | 92ab5406-c9ae-4f97-ab22-edc2af7ce657 | 58 | 1.7 | False |  |
| 10 | 2026-08-10 | Tienda en línea | Mochila | 1 | 38.34 | Temporada | 19 | 31.0554 | En línea |  | 12:49:02 | Monterrey | Nuevo León | a0ae9a86-dd51-4e02-a29b-ea9f7f19b9f4 | 33 | 3.4 | True | Llegó tarde |

## Details

| | |
|---|---|
| Format | Parquet |
| Level | Advanced |
| Domain | Sales analytics |
| Rows | 1,000 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

The data science team trains and validates a cleaning pipeline; it needs a realistic dataset with controlled noise (missing values and outliers) and exact types, not a perfect file. Here the noise is configurable and reproducible.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Advanced** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 1 |
| Fields | 19 |
| Relations | 7 |
| Messenger pairs | 0 |
| Formulas | 1 |
| Noisy fields and error scenarios | 2 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Data Science → Parquet** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
