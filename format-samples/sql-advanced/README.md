# Schema ready to migrate

The team is migrating a database and needs a three-table schema with believable data, to test the different dialects and verify that the constraints hold.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/sql-advanced/schema-ready-to-migrate.sql.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/sql-advanced/data/schema-ready-to-migrate.sql)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

## Data preview

Table **clientes**, first 10 rows:

| cliente_id | nombre | sexo | ciudad | fecha_alta | total_compras |
|---|---|---|---|---|---|
| 1 | María José Roldán | Femenino | Mérida | 2022-02-20 | 1499.82 |
| 2 | Pamela López | Femenino | Puebla | 2025-04-28 | 4087.77 |
| 3 | Ofelia Altamirano | Femenino | Ciudad de México | 2024-03-03 | 11587.55 |
| 4 | Rufino Toro | Masculino | Monterrey | 2023-10-21 | 450.06 |
| 5 | Jorge Alcala | Masculino | Querétaro | 2025-10-17 | 1342.73 |
| 6 | Augusto Ojeda | Masculino | Monterrey | 2024-08-20 | 476.22 |
| 7 | Carolina Angulo | Femenino | Guadalajara | 2021-11-30 | 51.81 |
| 8 | Marcela Tello | Femenino | Monterrey | 2022-10-30 | 1401.07 |
| 9 | Joaquín Heredia | Masculino | Ciudad de México | 2024-09-15 | 3132.72 |
| 10 | Catalina Guajardo | Femenino | Monterrey | 2024-08-31 | 731.59 |

Table **productos**, first 10 rows:

| producto_id | nombre_producto | categoria | precio |
|---|---|---|---|
| 1 | Monitor | Cómputo | 252.16 |
| 2 | Laptop | Cómputo | 1031.80 |
| 3 | Silla | Muebles | 335.04 |
| 4 | Teclado | Periféricos | 148.95 |
| 5 | Silla | Muebles | 337.61 |
| 6 | Teclado | Periféricos | 141.95 |
| 7 | Silla | Muebles | 223.90 |
| 8 | Ratón | Periféricos | 56.61 |
| 9 | Laptop | Cómputo | 1307.82 |
| 10 | Monitor | Cómputo | 244.56 |

Table **pedidos**, first 10 rows:

| pedido_id | cliente_id | producto_id | fecha_pedido | fecha_entrega_estimada | estado | cantidad | precio_unitario | descuento_pct | total |
|---|---|---|---|---|---|---|---|---|---|
| 1001 | 136 | 36 | 2026-09-03 | 2026-09-10 | Entregado | 3 | 121.30 | 5 | 345.71 |
| 1002 | 2 | 40 | 2025-12-08 | 2025-12-18 | Entregado | 4 | 264.74 | 0 | 1058.96 |
| 1003 | 160 | 24 | 2026-11-20 | 2026-11-28 | Enviado | 3 | 52.21 | 8 | 144.10 |
| 1004 | 73 | 49 | 2026-01-25 | 2026-02-04 | Entregado | 4 | 249.09 | 3 | 966.47 |
| 1005 | 12 | 6 | 2026-07-12 | 2026-07-18 | Entregado | 2 | 141.95 | 14 | 244.15 |
| 1006 | 25 | 20 | 2026-06-17 | 2026-06-27 | Entregado | 2 | 1253.79 | 12 | 2206.67 |
| 1007 | 101 | 31 | 2026-11-18 | 2026-11-23 | Enviado | 4 | 147.21 | 14 | 506.40 |
| 1008 | 93 | 19 | 2026-02-15 | 2026-02-24 | Entregado | 2 | 1353.22 | 2 | 2652.31 |
| 1009 | 153 | 13 | 2026-10-26 | 2026-11-02 | Entregado | 1 | 55.87 | 0 | 55.87 |
| 1010 | 96 | 31 | 2026-11-04 | 2026-11-07 | Cancelado | 4 | 147.21 | 14 | 506.40 |

## Details

| | |
|---|---|
| Format | SQL |
| Level | Advanced |
| Domain | Retail database |
| Rows | clientes: 200, productos: 50, pedidos: 600 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

The team is migrating a database and needs a three-table schema with believable data, to test the different dialects and verify that the constraints hold. Writing it by hand, with its keys and ranges, takes days.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Advanced** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 3 |
| Nesting levels | 1 |
| Fields | 24 |
| Relations | 7 |
| Messenger pairs | 2 |
| Formulas | 3 |
| Noisy fields and error scenarios | 0 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Database → SQL** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
