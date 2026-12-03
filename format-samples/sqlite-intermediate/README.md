# Visits that make sense

Each inspector makes visits, and the app must show the outcome and end time only for completed visits.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/sqlite-intermediate/visits-that-make-sense.sqlite.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/sqlite-intermediate/data/visits-that-make-sense.sqlite)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

## Data preview

Table **inspectores**, first 10 rows:

| inspector_id | nombre | sexo | zona | telefono | fecha_ingreso |
|---|---|---|---|---|---|
| 1 | Rodolfo Casillas | Masculino | Centro | 1-928-492-9227 | 2024-10-27 |
| 2 | Ariadna Sánchez | Femenino | Sur | 1-722-640-1543 | 2021-04-14 |
| 3 | Adriana Medrano | Femenino | Sur | 520-007-4582x6707 | 2023-11-10 |
| 4 | Jonás Jaramillo | Masculino | Centro | (595)041-1290x3169 | 2022-04-04 |
| 5 | Fabiola Nieto | Femenino | Sur | 1-316-067-0209x509 | 2018-10-16 |
| 6 | Noemí de Jesús | Femenino | Sur | (581)389-3712 | 2020-11-21 |
| 7 | César Baca | Masculino | Norte | 1-436-292-8323x73433 | 2019-11-17 |
| 8 | Julio Báez | Masculino | Oeste | 1-398-693-7425 | 2022-10-10 |
| 9 | Dulce Lovato | Femenino | Oeste | (498)080-2099 | 2019-11-06 |
| 10 | Bernabé Covarrubias | Masculino | Centro | 1-669-452-5527x76891 | 2023-05-20 |

Table **visitas**, first 10 rows:

| visita_id | inspector_id | fecha_visita | hora_inicio | hora_cierre | estado | resultado | zona_visita |
|---|---|---|---|---|---|---|---|
| 1 | 25 | 2026-10-10 | 11:30:00 | 15:45:00 | Completada | Aprobada | Norte |
| 2 | 26 | 2026-11-21 | 10:45:00 |  | Cancelada |  | Centro |
| 3 | 15 | 2026-10-09 | 10:30:00 | 15:15:00 | Completada | Aprobada | Oeste |
| 4 | 36 | 2026-08-04 | 11:00:00 | 14:30:00 | Completada | Con observaciones | Norte |
| 5 | 25 | 2026-09-12 | 09:45:00 | 14:00:00 | Completada | Rechazada | Norte |
| 6 | 33 | 2026-04-28 | 09:45:00 | 15:45:00 | Completada | Rechazada | Centro |
| 7 | 39 | 2026-02-05 | 10:00:00 | 12:00:00 | Completada | Con observaciones | Centro |
| 8 | 29 | 2026-11-08 | 09:45:00 | 13:45:00 | Completada | Aprobada | Norte |
| 9 | 11 | 2026-09-09 | 10:45:00 | 16:30:00 | Completada | Con observaciones | Oeste |
| 10 | 4 | 2026-01-13 | 09:30:00 | 14:45:00 | Completada | Aprobada | Centro |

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
