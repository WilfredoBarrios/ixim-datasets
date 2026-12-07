# Two tables with a foreign key

The backend team needs related customers and orders: every order must point to an existing customer, and delivery can't come before the order.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/sql-intermediate/two-tables-with-a-foreign-key.sql.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/sql-intermediate/data/two-tables-with-a-foreign-key.sql)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

Table **clientes**, first 10 rows:

| cliente_id | nombre | sexo | correo | ciudad | fecha_alta |
|---|---|---|---|---|---|
| 1 | María Lemus | Femenino | maria.lemus@example.net | Ciudad de México | 2022-03-29 |
| 2 | Liliana Cabrera | Femenino | liliana.cabrera@example.com | Querétaro | 2024-08-19 |
| 3 | Gloria Batista | Femenino | gloria.batista@correo.test | Querétaro | 2023-03-31 |
| 4 | Leonardo Narváez | Masculino | leonardo.narvaez@example.net | Mérida | 2023-02-09 |
| 5 | Tania Villalobos | Femenino | tania.villalobos@example.org | Querétaro | 2024-12-12 |
| 6 | Joaquín Malave | Masculino | joaquin.malave@ejemplo.test | Ciudad de México | 2024-11-14 |
| 7 | Gerardo Contreras | Masculino | gerardo.contreras@example.net | Guadalajara | 2023-05-13 |
| 8 | Úrsula Baca | Femenino | ursula.baca@example.com | Ciudad de México | 2022-06-12 |
| 9 | Gabino Caraballo | Masculino | gabino.caraballo@example.com | Mérida | 2023-05-30 |
| 10 | Adalberto Orozco | Masculino | adalberto.orozco@ejemplo.test | Ciudad de México | 2023-09-29 |

Table **pedidos**, first 10 rows:

| pedido_id | cliente_id | fecha_pedido | fecha_entrega_estimada | estado | cantidad | precio_unitario | descuento_pct | total | ciudad_envio |
|---|---|---|---|---|---|---|---|---|---|
| 1001 | 136 | 2026-10-23 | 2026-10-25 | Entregado | 3 | 799.55 | 10 | 2158.79 | Guadalajara |
| 1002 | 2 | 2026-11-19 | 2026-11-22 | Enviado | 4 | 256.52 | 6 | 964.52 | Querétaro |
| 1003 | 160 | 2026-10-08 | 2026-10-10 | Entregado | 1 | 549.46 | 1 | 543.97 | Mérida |
| 1004 | 73 | 2026-09-11 | 2026-09-14 | Entregado | 4 | 700.41 | 4 | 2689.57 | Querétaro |
| 1005 | 12 | 2026-11-19 | 2026-11-21 | Enviado | 2 | 167.63 | 10 | 301.73 | Monterrey |
| 1006 | 25 | 2026-06-09 | 2026-06-12 | Entregado | 3 | 346.02 | 8 | 955.02 | Querétaro |
| 1007 | 101 | 2026-05-08 | 2026-05-15 | Entregado | 5 | 646.21 | 15 | 2746.39 | Monterrey |
| 1008 | 93 | 2026-02-12 | 2026-02-19 | Entregado | 3 | 43.97 | 12 | 116.08 | Mérida |
| 1009 | 153 | 2026-10-07 | 2026-10-10 | Entregado | 2 | 1479.49 | 0 | 2958.98 | Guadalajara |
| 1010 | 96 | 2026-11-11 | 2026-11-16 | Cancelado | 5 | 339.38 | 10 | 1527.21 | Guadalajara |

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
