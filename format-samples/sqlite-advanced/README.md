# Multi-table database with integrity

The team tests the app's sync against a database with three tables, foreign keys and consistent empty values, and wants a file that opens without errors.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/sqlite-advanced/multi-table-database-with-integrity.sqlite.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/sqlite-advanced/data/multi-table-database-with-integrity.sqlite)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

Table **inspectores**, first 10 rows:

| inspector_id | nombre | sexo | zona | visitas_asignadas | fecha_ingreso |
|---|---|---|---|---|---|
| 1 | Roberto Sánchez | Masculino | Norte | 24.0 | 2018-03-25 |
| 2 | Yuridia Guerra | Femenino | Norte | 12.0 | 2018-08-03 |
| 3 | Guillermo Briones | Masculino | Sur | 10.0 | 2024-03-02 |
| 4 | Violeta Samaniego | Femenino | Centro | 12.0 | 2019-07-14 |
| 5 | Evelio Romero | Masculino | Sur | 17.0 | 2024-05-11 |
| 6 | Carla Vigil | Femenino | Oeste | 9.0 | 2025-07-09 |
| 7 | Virginia Benítez | Femenino | Norte | 18.0 | 2017-10-18 |
| 8 | Rosa Casares | Femenino | Centro | 19.0 | 2022-03-03 |
| 9 | Guillermina Benavides | Femenino | Norte | 11.0 | 2023-05-16 |
| 10 | Armando Olvera | Masculino | Norte | 14.0 | 2016-12-16 |

Table **sitios**, first 10 rows:

| sitio_id | nombre_sitio | ciudad | region | riesgo |
|---|---|---|---|---|
| 1 | Ceballos-Ojeda A.C. | Monterrey | Nuevo León | Alto |
| 2 | Despacho Salgado y Jaime | Mérida | Yucatán | Alto |
| 3 | Perea-Mendoza | Mérida | Yucatán | Bajo |
| 4 | Grupo Carmona-Jáquez | Mérida | Yucatán | Medio |
| 5 | Corporacin Villarreal-Centeno | Mérida | Yucatán | Bajo |
| 6 | Gallardo y Cabrera e Hijos | Mérida | Yucatán | Medio |
| 7 | Figueroa y Asociados | Mérida | Yucatán | Medio |
| 8 | Casares y Asociados | Guadalajara | Jalisco | Medio |
| 9 | Hidalgo e Hijos | Monterrey | Nuevo León | Bajo |
| 10 | Covarrubias-Salcedo | Querétaro | Querétaro | Bajo |

Table **visitas**, first 10 rows:

| visita_id | inspector_id | sitio_id | fecha_visita | hora_inicio | hora_cierre | estado | resultado | riesgo_visita |
|---|---|---|---|---|---|---|---|---|
| 1 | 25 | 20 | 2026-11-09 | 08:30:00 | 13:45:00 | Completada | Con observaciones | Bajo |
| 2 | 26 | 26 | 2026-06-10 | 10:00:00 | 17:30:00 | Completada | Aprobada | Alto |
| 3 | 15 | 15 | 2026-11-11 | 08:45:00 | 12:15:00 | Completada | Aprobada | Bajo |
| 4 | 36 | 11 | 2026-08-02 | 08:45:00 | 15:30:00 | Completada | Rechazada | Bajo |
| 5 | 25 | 79 | 2026-11-19 | 11:15:00 |  | Cancelada |  | Medio |
| 6 | 33 | 32 | 2026-12-17 | 08:00:00 |  | Pendiente |  | Bajo |
| 7 | 39 | 6 | 2025-12-22 | 08:15:00 | 13:30:00 | Completada | Aprobada | Medio |
| 8 | 29 | 70 | 2026-04-27 | 09:00:00 | 15:30:00 | Completada | Con observaciones | Bajo |
| 9 | 11 | 29 | 2025-12-01 | 08:00:00 | 15:30:00 | Completada | Aprobada | Bajo |
| 10 | 4 | 55 | 2026-12-07 | 08:30:00 |  | Pendiente |  | Medio |

## Details

| | |
|---|---|
| Format | SQLite |
| Level | Advanced |
| Domain | Field inspections |
| Rows | inspectores: 40, sitios: 80, visitas: 600 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

The team tests the app's sync against a database with three tables, foreign keys and consistent empty values, and wants a file that opens without errors. Building it by hand is slow and error-prone.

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
| Formulas | 2 |
| Noisy fields and error scenarios | 0 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Database → SQLite** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
