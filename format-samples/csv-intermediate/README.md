# Orders that add up

An online store's QA team must test the module that imports orders from CSV files.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/csv-intermediate/orders-that-add-up.csv.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/csv-intermediate/data/orders-that-add-up.csv)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

First 10 rows:

| pedido_id | fecha_pedido | sexo | cliente | codigo_postal | segmento | metodo_pago | envio_gratis | producto | cantidad | precio_unitario | total | descuento_pct | estado | calificacion | fecha_entrega_estimada |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 000101 | 2026-08-24 | Masculino | Salvador Rentería | 68723 | Premium | Crédito | Sí | Monitor | 3 | 167 | 425.85 | 15 | Entregado | 2 | 2026-08-27 |
| 000102 | 2026-05-25 | Femenino | Eva Zepeda | 76804 | Estándar | Efectivo | No | Teclado | 3 | 84 | 252.00 | 0 | Entregado | 3 | 2026-05-28 |
| 000103 | 2025-12-27 | Masculino | Juan Alcala | 66391 | Estándar | Débito | No | Ratón | 3 | 58 | 170.52 | 2 | Entregado | 5 | 2026-01-05 |
| 000104 | 2026-10-10 | Masculino | Pablo Guajardo | 78327 | Estándar | Crédito | No | Monitor | 2 | 453 | 860.70 | 5 | Entregado | 3 | 2026-10-20 |
| 000105 | 2025-12-09 | Masculino | Francisco Reynoso | 08420 | Premium | Crédito | Sí | Silla | 2 | 263 | 447.10 | 15 | Entregado | 5 | 2025-12-14 |
| 000106 | 2026-04-18 | Masculino | Bernabé Carrera | 67358 | Estándar | Efectivo | No | Ratón | 1 | 26 | 24.96 | 4 | Entregado | 5 | 2026-04-22 |
| 000107 | 2026-04-07 | Masculino | Evelio Apodaca | 41019 | Estándar | Crédito | No | Ratón | 4 | 15 | 60.00 | 0 | Entregado | 4 | 2026-04-15 |
| 000108 | 2026-06-02 | Masculino | Gabino Jáquez | 03626 | Estándar | Crédito | No | Silla | 1 | 105 | 103.95 | 1 | Entregado | 4 | 2026-06-05 |
| 000109 | 2026-04-03 | Masculino | Javier Delgadillo | 07738 | Estándar | Crédito | No | Ratón | 3 | 19 | 54.15 | 5 | Entregado | 1 | 2026-04-10 |
| 000110 | 2026-10-28 | Masculino | Francisco Sevilla | 09213 | Estándar | Efectivo | No | Laptop | 1 | 1283 | 1231.68 | 4 | Entregado |  | 2026-10-30 |

## Details

| | |
|---|---|
| Format | CSV |
| Level | Intermediate |
| Domain | E-commerce orders |
| Rows | 1,000 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

An online store's QA team must test the module that imports orders from CSV files. With random data, tests fail for the wrong reason: a cancelled order with a rating, a delivery before the order, or a “Business” customer paying cash. Here every order is logically correct, so any failure belongs to the importer.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Intermediate** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 1 |
| Fields | 16 |
| Relations | 9 |
| Messenger pairs | 0 |
| Formulas | 1 |
| Noisy fields and error scenarios | 0 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Tabular → CSV** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
