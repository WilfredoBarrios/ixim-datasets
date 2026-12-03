# A noisy batch to train and clean

The data science team trains and validates a cleaning pipeline; it needs a realistic dataset with controlled noise (missing values and outliers) and exact types, not a perfect file. ⚠ **Contains intentional noise.**

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/parquet-advanced/a-noisy-batch-to-train-and-clean.parquet.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/parquet-advanced/data/a-noisy-batch-to-train-and-clean.parquet)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

## Data preview

First 10 rows:

| venta_id | fecha_venta | tienda | producto | unidades | precio_unitario | promocion | descuento_pct | total | canal | vendedor | hora_venta | ciudad | region | cliente_id | edad_cliente | puntuacion | devuelto | motivo_devolucion |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 2026-11-05 | Tienda Ciudad de México | Cafetera | 2 | 115.99 | Ninguna | 0 | 231.98 | Tienda física | Beatriz Gil | 12:42:12 | Querétaro | Querétaro | 1ccb071a-5510-4496-b579-458bb5e04591 | 44 | 2.2 | False |  |
| 2 | 2026-11-24 | Tienda Guadalajara | Audífonos | 3 | 72.72 | Temporada | 20 | 174.528 | Tienda física | Renato Vaca | 13:25:05 | Ciudad de México | Ciudad de México | 74d97d0b-53cd-4975-9446-48cbd4d4309b | 69 | 1.8 | True | Producto defectuoso |
| 3 | 2026-04-19 | Tienda Ciudad de México | Lámpara de escritorio | 4 | 15.61 | Ninguna | 0 | 62.44 | Tienda física | Leonel Saucedo | 14:17:19 | Mérida | Yucatán | 23637f0a-ef76-4f88-bf52-6dab531f6b09 | 48 | 1.9 | False |  |
| 4 | 2026-11-03 | Tienda Ciudad de México | Cafetera | 2 | 177.99 | Temporada | 11 | 316.8222 | Tienda física | Samuel Ulloa | 14:05:16 | Ciudad de México | Ciudad de México | b83c9224-94ae-45ee-9ad5-c21fd3a4a413 | 21 | 4.9 | True | Producto defectuoso |
| 5 | 2026-06-10 | Tienda en línea | Mochila | 2 | 48.81 | Temporada | 7 | 90.7866 | En línea |  | 10:40:53 | Puebla | Puebla | f9b7169d-031c-4aca-92ce-3edc14d3b58b | 57 | 2.4 | True | Llegó tarde |
| 6 | 2026-03-22 | Tienda Monterrey | Mochila | 2 | 24.56 | Ninguna | 0 | 49.12 | Tienda física | Esperanza Téllez | 19:56:49 | Mérida | Yucatán | 9f749a6b-6126-4a13-8c1c-5c2b9a12c49f | 31 | 5.0 | False |  |
| 7 | 2026-04-20 | Tienda Ciudad de México | Botella térmica | 5 | 30.50 | Ninguna | 0 | 152.5 | Tienda física | Carlos Meza | 13:40:01 | Ciudad de México | Ciudad de México | 08cc3704-a3c7-4721-9bee-b44bc43eb51b | 46 | 3.8 | True | Producto defectuoso |
| 8 | 2025-12-19 | Tienda Guadalajara | Lámpara de escritorio | 4 | 18.66 | Ninguna | 0 | 74.64 | Tienda física | Jacinto del Valle | 11:42:47 | Querétaro | Querétaro | f60803ad-504e-45d9-b691-acd31ed5714a | 48 | 1.9 | False |  |
| 9 | 2025-12-22 | Tienda Guadalajara | Botella térmica | 3 | 31.27 | Ninguna | 0 | 93.81 | Tienda física | Camilo Perea | 13:49:43 | Guadalajara | Jalisco | dd189544-77d9-4e59-9c26-3114e1014718 | 49 | 2.7 | True | Producto defectuoso |
| 10 | 2026-06-15 | Tienda en línea | Lámpara de escritorio | 2 | 32.77 | Ninguna | 0 | 65.54 | En línea |  | 17:47:39 | Puebla | Puebla | d296fb31-2133-45fc-940e-bb192863cae9 | 19 | 2.3 | False |  |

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
