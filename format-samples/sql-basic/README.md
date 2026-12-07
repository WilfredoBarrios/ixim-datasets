# A script that runs the first time

A developer needs to populate a test database for their store, and hand-written scripts fail: an extra comma, an unquoted string, a type that doesn't exist in their engine.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/sql-basic/a-script-that-runs-the-first-time.sql.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/sql-basic/data/a-script-that-runs-the-first-time.sql)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

Table **clientes**, first 10 rows:

| cliente_id | nombre | sexo | correo | ciudad | fecha_alta |
|---|---|---|---|---|---|
| 1 | Carolina Cabán | Femenino | carolina.caban@ejemplo.test | Monterrey | 2022-04-26 |
| 2 | Marcela Rangel | Femenino | marcela.rangel@example.org | Puebla | 2021-12-16 |
| 3 | Ricardo Orta | Masculino | ricardo.orta@example.com | Querétaro | 2023-05-26 |
| 4 | Marisela Rincón | Femenino | marisela.rincon@example.org | Ciudad de México | 2023-02-07 |
| 5 | Guillermina Gracia | Femenino | guillermina.gracia@example.com | Mérida | 2022-12-14 |
| 6 | Eloisa Valencia | Femenino | eloisa.valencia@correo.test | Mérida | 2025-05-11 |
| 7 | Alberto Marrero | Masculino | alberto.marrero@example.com | Puebla | 2025-08-01 |
| 8 | Nicolás Ordóñez | Masculino | nicolas.ordonez@example.net | Monterrey | 2022-06-10 |
| 9 | Guillermo Mojica | Masculino | guillermo.mojica@ejemplo.test | Mérida | 2024-06-12 |
| 10 | Gerardo Salcido | Masculino | gerardo.salcido@correo.test | Guadalajara | 2022-01-02 |

## Details

| | |
|---|---|
| Format | SQL |
| Level | Basic |
| Domain | Retail database |
| Rows | 200 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

A developer needs to populate a test database for their store, and hand-written scripts fail: an extra comma, an unquoted string, a type that doesn't exist in their engine. This script creates the table and fills it with properly escaped values.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Basic** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 1 |
| Fields | 6 |
| Relations | 2 |
| Messenger pairs | 0 |
| Formulas | 0 |
| Noisy fields and error scenarios | 0 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Database → SQL** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
