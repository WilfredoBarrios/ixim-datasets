# Schema ready to migrate

The team is migrating a database and needs a three-table schema with believable data, to test the different dialects and verify that the constraints hold.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/sql-advanced/schema-ready-to-migrate.sql.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/sql-advanced/data/schema-ready-to-migrate.sql)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

Table **clientes**, first 10 rows:

| cliente_id | nombre | sexo | ciudad | fecha_alta | total_compras |
|---|---|---|---|---|---|
| 1 | Cristobal Yáñez | Masculino | Puebla | 2024-06-16 | 2179.81 |
| 2 | Itzel Urías | Femenino | Mérida | 2023-05-05 | 14931.56 |
| 3 | Roberto Verduzco | Masculino | Guadalajara | 2024-12-29 | 6275.29 |
| 4 | Alvaro Maya | Masculino | Guadalajara | 2023-04-16 | 1018.03 |
| 5 | Cristal Garica | Femenino | Ciudad de México | 2022-08-14 | 1759.73 |
| 6 | Gabriel Calderón | Masculino | Monterrey | 2023-05-27 | 969.43 |
| 7 | Esparta Jáquez | Femenino | Querétaro | 2022-11-04 | 578.86 |
| 8 | Rocío Pulido | Femenino | Monterrey | 2022-05-25 | 1271.06 |
| 9 | Horacio Gastélum | Masculino | Monterrey | 2022-03-05 | 5910.93 |
| 10 | Wendolin Portillo | Femenino | Ciudad de México | 2023-01-16 | 2046.39 |

Table **productos**, first 10 rows:

| producto_id | nombre_producto | categoria | precio |
|---|---|---|---|
| 1 | Silla | Muebles | 342.28 |
| 2 | Teclado | Periféricos | 102.24 |
| 3 | Laptop | Cómputo | 789.61 |
| 4 | Laptop | Cómputo | 1382.76 |
| 5 | Teclado | Periféricos | 83.26 |
| 6 | Laptop | Cómputo | 1066.00 |
| 7 | Teclado | Periféricos | 29.96 |
| 8 | Teclado | Periféricos | 63.90 |
| 9 | Laptop | Cómputo | 1066.25 |
| 10 | Ratón | Periféricos | 48.96 |

Table **pedidos**, first 10 rows:

| pedido_id | cliente_id | producto_id | fecha_pedido | fecha_entrega_estimada | estado | cantidad | precio_unitario | descuento_pct | total |
|---|---|---|---|---|---|---|---|---|---|
| 1001 | 136 | 36 | 2026-07-08 | 2026-07-12 | Entregado | 1 | 386.41 | 14 | 332.31 |
| 1002 | 2 | 40 | 2026-11-21 | 2026-11-25 | Enviado | 2 | 611.07 | 12 | 1075.48 |
| 1003 | 160 | 24 | 2026-03-29 | 2026-04-01 | Entregado | 4 | 107.92 | 13 | 375.56 |
| 1004 | 73 | 49 | 2026-09-20 | 2026-09-27 | Entregado | 3 | 86.07 | 6 | 242.72 |
| 1005 | 12 | 6 | 2026-03-22 | 2026-03-26 | Entregado | 4 | 1066.00 | 3 | 4136.08 |
| 1006 | 25 | 20 | 2026-06-10 | 2026-06-18 | Entregado | 1 | 35.00 | 4 | 33.60 |
| 1007 | 101 | 31 | 2026-05-04 | 2026-05-11 | Entregado | 2 | 149.67 | 12 | 263.42 |
| 1008 | 93 | 19 | 2026-06-15 | 2026-06-17 | Entregado | 2 | 363.79 | 12 | 640.27 |
| 1009 | 153 | 13 | 2026-11-22 | 2026-12-01 | Enviado | 1 | 172.04 | 6 | 161.72 |
| 1010 | 96 | 31 | 2026-11-15 | 2026-11-21 | Entregado | 2 | 149.67 | 2 | 293.35 |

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
