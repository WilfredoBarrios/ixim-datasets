# A database ready to open

A mobile inspections app stores everything in SQLite, and the team needs a file with test data to open directly, without running scripts.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/sqlite-basic/a-database-ready-to-open.sqlite.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/sqlite-basic/data/a-database-ready-to-open.sqlite)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

## Data preview

Table **inspectores**, first 10 rows:

| inspector_id | nombre | sexo | zona | telefono | fecha_ingreso |
|---|---|---|---|---|---|
| 1 | Julia Salazar | Femenino | Centro | 1-928-492-9227 | 2021-07-06 |
| 2 | Linda Corral | Femenino | Oeste | 1-722-640-1543 | 2022-11-25 |
| 3 | Francisco Javier Crespo | Masculino | Sur | 520-007-4582x6707 | 2019-04-01 |
| 4 | Maximiliano de la Torre | Masculino | Centro | (595)041-1290x3169 | 2023-03-12 |
| 5 | Hernán Verdugo | Masculino | Centro | 1-316-067-0209x509 | 2024-06-25 |
| 6 | Adalberto Madera | Masculino | Norte | (581)389-3712 | 2024-01-19 |
| 7 | Jacinto Guillen | Masculino | Oeste | 1-436-292-8323x73433 | 2024-02-04 |
| 8 | Araceli Calderón | Femenino | Sur | 1-398-693-7425 | 2023-12-06 |
| 9 | Renato Castillo | Masculino | Centro | (498)080-2099 | 2023-09-25 |
| 10 | Bianca Matías | Femenino | Centro | 1-669-452-5527x76891 | 2019-10-06 |

## Details

| | |
|---|---|
| Format | SQLite |
| Level | Basic |
| Domain | Field inspections |
| Rows | 40 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

A mobile inspections app stores everything in SQLite, and the team needs a file with test data to open directly, without running scripts. This file comes with the table created and filled.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Basic** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 1 |
| Fields | 6 |
| Relations | 1 |
| Messenger pairs | 0 |
| Formulas | 0 |
| Noisy fields and error scenarios | 0 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Database → SQLite** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
