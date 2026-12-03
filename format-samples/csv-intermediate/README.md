# Orders that add up

An online store's QA team must test the module that imports orders from CSV files.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/csv-intermediate/orders-that-add-up.csv.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/csv-intermediate/data/orders-that-add-up.csv)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

## Data preview

First 10 rows:

| pedido_id | fecha_pedido | sexo | cliente | codigo_postal | segmento | metodo_pago | envio_gratis | producto | cantidad | precio_unitario | total | descuento_pct | estado | calificacion | fecha_entrega_estimada |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 000101 | 2026-11-12 | Masculino | Camilo Reynoso | 65070 | Estándar | Débito | No | Ratón | 3 | 20 | 59.40 | 1 | Cancelado |  | 2026-11-19 |
| 000102 | 2026-07-15 | Masculino | Emilio Montalvo | 45044 | Estándar | Crédito | Sí | Monitor | 3 | 148 | 435.12 | 2 | Entregado | 4 | 2026-07-24 |
| 000103 | 2026-08-12 | Masculino | Benito Fierro | 01842 | Estándar | Débito | No | Silla | 2 | 172 | 326.80 | 5 | Entregado | 3 | 2026-08-20 |
| 000104 | 2025-12-06 | Femenino | Yolanda Leyva | 29166 | Empresa | Transferencia | Sí | Monitor | 3 | 196 | 499.80 | 15 | Entregado | 2 | 2025-12-15 |
| 000105 | 2026-11-09 | Femenino | Beatriz Ramos | 14359 | Estándar | Crédito | No | Laptop | 1 | 1351 | 1323.98 | 2 | Entregado |  | 2026-11-16 |
| 000106 | 2026-03-09 | Masculino | Amador Quesada | 49277 | Estándar | Crédito | No | Teclado | 4 | 146 | 554.80 | 5 | Entregado | 3 | 2026-03-19 |
| 000107 | 2026-04-06 | Femenino | Ana Luisa Calvillo | 09035 | Estándar | Crédito | No | Monitor | 4 | 254 | 965.20 | 5 | Entregado | 2 | 2026-04-15 |
| 000108 | 2026-08-23 | Femenino | Mitzy Hernandes | 81711 | Premium | Débito | Sí | Ratón | 2 | 26 | 45.76 | 12 | Entregado | 1 | 2026-09-02 |
| 000109 | 2026-01-23 | Femenino | Irene Burgos | 21423 | Estándar | Crédito | No | Teclado | 2 | 58 | 111.36 | 4 | Entregado | 1 | 2026-02-02 |
| 000110 | 2026-04-06 | Femenino | Fabiola Llamas | 95841 | Premium | Crédito | Sí | Monitor | 3 | 186 | 496.62 | 11 | Entregado | 4 | 2026-04-14 |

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
