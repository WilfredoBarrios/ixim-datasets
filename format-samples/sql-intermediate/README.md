# Two tables with a foreign key

The backend team needs related customers and orders: every order must point to an existing customer, and delivery can't come before the order.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/sql-intermediate/two-tables-with-a-foreign-key.sql.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/sql-intermediate/data/two-tables-with-a-foreign-key.sql)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

## Data preview

Table **clientes**, first 10 rows:

| cliente_id | nombre | sexo | correo | ciudad | fecha_alta |
|---|---|---|---|---|---|
| 1 | Leticia Saucedo | Femenino | leticia.saucedo@correo.test | Puebla | 2025-03-14 |
| 2 | Rosa Pichardo | Femenino | rosa.pichardo@example.com | Guadalajara | 2023-07-28 |
| 3 | Concepción Jimínez | Femenino | concepcion.jiminez@ejemplo.test | Guadalajara | 2023-02-15 |
| 4 | Leticia Serrano | Femenino | leticia.serrano@ejemplo.test | Querétaro | 2025-10-20 |
| 5 | Julia Sisneros | Femenino | julia.sisneros@ejemplo.test | Puebla | 2024-12-09 |
| 6 | Abel Vásquez | Masculino | abel.vasquez@ejemplo.test | Querétaro | 2025-06-28 |
| 7 | Sara Zedillo | Femenino | sara.zedillo@example.com | Puebla | 2025-04-29 |
| 8 | Olga Castellanos | Femenino | olga.castellanos@ejemplo.test | Monterrey | 2022-10-08 |
| 9 | José Manuél Ornelas | Masculino | jose.manuel@example.com | Querétaro | 2022-04-27 |
| 10 | Armando Orta | Masculino | armando.orta@example.org | Puebla | 2022-10-22 |

Table **pedidos**, first 10 rows:

| pedido_id | cliente_id | fecha_pedido | fecha_entrega_estimada | estado | cantidad | precio_unitario | descuento_pct | total | ciudad_envio |
|---|---|---|---|---|---|---|---|---|---|
| 1001 | 136 | 2025-12-27 | 2026-01-02 | Entregado | 3 | 1448.19 | 9 | 3953.56 | Querétaro |
| 1002 | 2 | 2026-05-27 | 2026-06-06 | Entregado | 2 | 484.54 | 7 | 901.24 | Guadalajara |
| 1003 | 160 | 2026-01-26 | 2026-01-29 | Entregado | 3 | 384.32 | 11 | 1026.13 | Monterrey |
| 1004 | 73 | 2026-01-27 | 2026-02-04 | Entregado | 3 | 1341.46 | 14 | 3460.97 | Guadalajara |
| 1005 | 12 | 2026-03-18 | 2026-03-27 | Entregado | 1 | 343.36 | 10 | 309.02 | Puebla |
| 1006 | 25 | 2026-11-24 | 2026-12-01 | Pendiente | 5 | 818.47 | 4 | 3928.66 | Ciudad de México |
| 1007 | 101 | 2026-10-26 | 2026-11-02 | Entregado | 3 | 913.01 | 6 | 2574.69 | Mérida |
| 1008 | 93 | 2026-04-17 | 2026-04-27 | Entregado | 5 | 206.85 | 12 | 910.14 | Querétaro |
| 1009 | 153 | 2026-10-22 | 2026-10-29 | Entregado | 5 | 154.77 | 6 | 727.42 | Monterrey |
| 1010 | 96 | 2026-01-22 | 2026-01-25 | Entregado | 5 | 1372.80 | 12 | 6040.32 | Querétaro |

## Details

| | |
|---|---|
| Format | SQL |
| Level | Intermediate |
| Domain | Retail database |
| Rows | clientes: 200, pedidos: 600 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

The backend team needs related customers and orders: every order must point to an existing customer, and delivery can't come before the order. With hand-made data, the foreign key constraint fails or the data makes no sense.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Intermediate** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 2 |
| Nesting levels | 1 |
| Fields | 18 |
| Relations | 5 |
| Messenger pairs | 1 |
| Formulas | 2 |
| Noisy fields and error scenarios | 0 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Database → SQL** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
