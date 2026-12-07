# Visits that make sense

Each inspector makes visits, and the app must show the outcome and end time only for completed visits.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/sqlite-intermediate/visits-that-make-sense.sqlite.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/sqlite-intermediate/data/visits-that-make-sense.sqlite)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

Table **inspectores**, first 10 rows:

| inspector_id | nombre | sexo | zona | telefono | fecha_ingreso |
|---|---|---|---|---|---|
| 1 | Ramón Valdivia | Masculino | Oeste | 1-928-492-9227 | 2020-05-10 |
| 2 | Susana Limón | Femenino | Norte | 1-722-640-1543 | 2021-08-03 |
| 3 | Porfirio Calderón | Masculino | Centro | 520-007-4582x6707 | 2025-03-03 |
| 4 | Gilberto Huerta | Masculino | Centro | (595)041-1290x3169 | 2017-04-14 |
| 5 | Jacinto Mejía | Masculino | Sur | 1-316-067-0209x509 | 2021-02-03 |
| 6 | Porfirio Ceja | Masculino | Norte | (581)389-3712 | 2019-01-15 |
| 7 | Jesús Urrutia | Masculino | Oeste | 1-436-292-8323x73433 | 2024-06-20 |
| 8 | Cynthia Carrasco | Femenino | Norte | 1-398-693-7425 | 2022-10-27 |
| 9 | Reina Longoria | Femenino | Sur | (498)080-2099 | 2024-03-21 |
| 10 | Gonzalo Collado | Masculino | Norte | 1-669-452-5527x76891 | 2017-11-17 |

Table **visitas**, first 10 rows:

| visita_id | inspector_id | fecha_visita | hora_inicio | hora_cierre | estado | resultado | zona_visita |
|---|---|---|---|---|---|---|---|
| 1 | 25 | 2026-10-14 | 10:00:00 | 16:15:00 | Completada | Rechazada | Sur |
| 2 | 26 | 2026-12-21 | 10:15:00 |  | Pendiente |  | Sur |
| 3 | 15 | 2026-01-27 | 08:00:00 | 12:30:00 | Completada | Con observaciones | Centro |
| 4 | 36 | 2026-06-08 | 08:00:00 | 16:45:00 | Completada | Aprobada | Centro |
| 5 | 25 | 2026-04-13 | 09:00:00 | 15:45:00 | Completada | Con observaciones | Sur |
| 6 | 33 | 2026-11-29 | 09:45:00 |  | Pendiente |  | Centro |
| 7 | 39 | 2026-02-02 | 08:15:00 | 16:45:00 | Completada | Aprobada | Centro |
| 8 | 29 | 2026-02-02 | 09:30:00 | 12:15:00 | Completada | Aprobada | Oeste |
| 9 | 11 | 2026-10-21 | 08:30:00 | 16:45:00 | Completada | Aprobada | Centro |
| 10 | 4 | 2026-11-20 | 09:15:00 |  | Cancelada |  | Centro |

## Details

| | |
|---|---|
| Format | SQLite |
| Level | Intermediate |
| Domain | Field inspections |
| Rows | inspectores: 40, visitas: 600 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

Each inspector makes visits, and the app must show the outcome and end time only for completed visits. With random data there are pending visits with an outcome or end times before the start. Here every visit is consistent.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Intermediate** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 2 |
| Nesting levels | 1 |
| Fields | 16 |
| Relations | 5 |
| Messenger pairs | 1 |
| Formulas | 1 |
| Noisy fields and error scenarios | 0 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Database → SQLite** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
