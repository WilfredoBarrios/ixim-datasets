# A script that runs the first time

A developer needs to populate a test database for their store, and hand-written scripts fail: an extra comma, an unquoted string, a type that doesn't exist in their engine.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/sql-basic/a-script-that-runs-the-first-time.sql.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/sql-basic/data/a-script-that-runs-the-first-time.sql)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

## Data preview

Table **clientes**, first 10 rows:

| cliente_id | nombre | sexo | correo | ciudad | fecha_alta |
|---|---|---|---|---|---|
| 1 | Sara Toledo | Femenino | sara.toledo@example.net | Puebla | 2025-05-29 |
| 2 | Isabela Casillas | Femenino | isabela.casillas@example.com | Querétaro | 2024-04-04 |
| 3 | Esperanza Trejo | Femenino | esperanza.trejo@example.net | Querétaro | 2025-03-04 |
| 4 | Nayeli Verduzco | Femenino | nayeli.verduzco@example.com | Ciudad de México | 2021-12-11 |
| 5 | Benjamín Olivares | Masculino | benjamin.olivares@example.com | Monterrey | 2022-09-30 |
| 6 | Nelly Saldivar | Femenino | nelly.saldivar@correo.test | Monterrey | 2024-04-22 |
| 7 | Julio Nevárez | Masculino | julio.nevarez@example.net | Monterrey | 2025-06-14 |
| 8 | Indira Cepeda | Femenino | indira.cepeda@example.org | Ciudad de México | 2023-07-23 |
| 9 | Olivia Domínguez | Femenino | olivia.dominguez@example.com | Ciudad de México | 2024-09-27 |
| 10 | Armando Malave | Masculino | armando.malave@example.org | Querétaro | 2022-04-19 |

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
