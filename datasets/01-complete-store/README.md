# Complete Store

An online store in 8 related tables (regions, employees, promotions, products, customers, orders, order lines, payments) whose totals add up across tables. ⚠ **Contains intentional noise.**

### [⬇ Download blueprint (.iximx) · PostgreSQL](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/datasets/01-complete-store/complete-store.sql.iximx) · [⬇ Download data · PostgreSQL](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/datasets/01-complete-store/data/complete-store.postgresql.sql)
### [⬇ Download blueprint (.iximx) · SQLite](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/datasets/01-complete-store/complete-store.sqlite.iximx) · [⬇ Download data · SQLite](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/datasets/01-complete-store/data/complete-store.sqlite)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Why it's extreme

- **8 related tables** (PostgreSQL and SQLite) with 9 foreign keys that always resolve.
- **28 messenger pairs:** order lines add up to orders, orders to customers, employees and regions; tax rates and discounts flow down from regions and promotions to every line.
- **Totals that add up in cascade** across tables: 318,532 checks, 0 differences.
- **36 formulas** on top of the messengers, and 8 field relations.

Counted from the blueprint; level **Extreme** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 8 |
| Nesting levels | 1 |
| Fields | 132 |
| Relations | 17 |
| Messenger pairs | 28 |
| Formulas | 36 |
| Noisy fields and error scenarios | 2 |

**Relations by kind**

| Source → receiver | Count |
|---|---|
| foreign key | 9 |
| category → category | 2 |
| category → float | 2 |
| category → name | 2 |
| category → email | 1 |
| date → date | 1 |

**Messenger pairs by direction and operation**

| Direction · operation | Count |
|---|---|
| down · value | 8 |
| up · sum | 6 |
| up · count_records | 4 |
| up · combine | 2 |
| up · count | 1 |
| up · min | 1 |
| up · max | 1 |
| up · average | 1 |
| up · first | 1 |
| up · last | 1 |
| up · concat | 1 |
| up · package | 1 |

## Data preview

Table **regiones**, first 10 rows:

| region_id | pais | moneda | tasa_impuesto | ventas_region | lineas_region | promedio_linea_region |
|---|---|---|---|---|---|---|
| 1 | España | EUR | 0.21 | 413818.02 | 438 | 944.79 |
| 2 | Colombia | COP | 0.19 | 373008.30 | 480 | 777.10 |
| 3 | México | MXN | 0.16 | 462072.78 | 553 | 835.57 |
| 4 | Chile | CLP | 0.19 | 376947.54 | 449 | 839.53 |

Table **empleados**, first 10 rows:

| empleado_id | region_id | nombre | sexo | puesto | fecha_ingreso | pedidos_vendidos | pedidos_cobrados |
|---|---|---|---|---|---|---|---|
| 1 | 2 | Luis Sandoval | Masculino | Vendedor | 2021-07-03 | 39 | 44 |
| 2 | 1 | Mateo Sandoval | Masculino | Supervisor | 2019-11-09 | 54 | 37 |
| 3 | 1 | Marisela Lira | Femenino | Cajero | 2021-04-12 | 45 | 51 |
| 4 | 1 | Gerardo Preciado | Masculino | Cajero | 2021-01-26 | 56 | 46 |
| 5 | 2 | Agustín Hinojosa | Masculino | Supervisor | 2022-06-23 | 52 | 29 |
| 6 | 2 | Guillermo Zamudio | Masculino | Vendedor | 2020-04-04 | 51 | 55 |
| 7 | 3 | Jonás Alonzo | Masculino | Vendedor | 2023-04-04 | 47 | 49 |
| 8 | 1 | Diana Madera | Femenino | Vendedor | 2022-07-10 | 55 | 51 |
| 9 | 1 | Diego Orosco | Masculino | Cajero | 2022-07-10 | 45 | 65 |
| 10 | 3 | Jorge Pedroza | Masculino | Vendedor | 2021-06-09 | 36 | 53 |

Table **promociones**, first 10 rows:

| promocion_id | promocion | descuento_pct | usos |
|---|---|---|---|
| 1 | Verano | 18 | 139 |
| 2 | Buen Fin | 20 | 148 |
| 3 | Navidad | 9 | 154 |
| 4 | Aniversario | 28 | 135 |
| 5 | Fin de temporada | 8 | 159 |
| 6 | Día de las madres | 8 | 148 |
| 7 | Hot Sale | 30 | 115 |
| 8 | Regreso a clases | 18 | 138 |

Table **productos**, first 10 rows:

| producto_id | nombre_producto | categoria | precio_lista | unidades_vendidas | total_vendido |
|---|---|---|---|---|---|
| 1 | Silla | Muebles | 232.45 | 225 | 47385.00 |
| 2 | Silla | Muebles | 338.09 | 274 | 82446.61 |
| 3 | Teclado | Periféricos | 147.00 | 230 | 30402.54 |
| 4 | Silla | Muebles | 125.92 | 161 | 18136.26 |
| 5 | Monitor | Cómputo | 238.95 | 215 | 46588.12 |
| 6 | Teclado | Periféricos | 75.88 | 232 | 15560.70 |
| 7 | Laptop | Cómputo | 775.02 | 196 | 137039.06 |
| 8 | Silla | Muebles | 226.22 | 273 | 55686.27 |
| 9 | Monitor | Cómputo | 425.98 | 242 | 92999.96 |
| 10 | Laptop | Cómputo | 708.03 | 243 | 154725.79 |

…and 4 more tables.

## Details

| | |
|---|---|
| Format | SQL, SQLite |
| Level | Extreme |
| Domain | Online store (8 tables) |
| Rows | regiones: 4, empleados: 10, promociones: 8, productos: 25, clientes: 120, pedidos: 480, lineas: 1,920, pagos: 720 |
| Seed | 20261201 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

> Table and column names and the data are in Spanish (es_MX) in this preview; an English version is planned for a later round.

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Database → SQL** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
