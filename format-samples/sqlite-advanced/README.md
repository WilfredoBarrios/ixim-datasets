# Multi-table database with integrity

The team tests the app's sync against a database with three tables, foreign keys and consistent empty values, and wants a file that opens without errors.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/sqlite-advanced/multi-table-database-with-integrity.sqlite.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/sqlite-advanced/data/multi-table-database-with-integrity.sqlite)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

## Data preview

Table **inspectores**, first 10 rows:

| inspector_id | nombre | sexo | zona | visitas_asignadas | fecha_ingreso |
|---|---|---|---|---|---|
| 1 | Eugenio Sepúlveda | Masculino | Norte | 24.0 | 2020-03-14 |
| 2 | Emilia Juárez | Femenino | Norte | 12.0 | 2025-10-19 |
| 3 | Abigail Gollum | Femenino | Sur | 10.0 | 2024-06-22 |
| 4 | Fabiola Angulo | Femenino | Norte | 12.0 | 2021-05-10 |
| 5 | Pascual Baca | Masculino | Centro | 17.0 | 2018-03-20 |
| 6 | Claudio Zavala | Masculino | Centro | 9.0 | 2024-09-04 |
| 7 | Rufino Salas | Masculino | Norte | 18.0 | 2025-05-26 |
| 8 | Luisa Aguirre | Femenino | Norte | 19.0 | 2025-03-09 |
| 9 | Fernando López | Masculino | Centro | 11.0 | 2022-08-27 |
| 10 | Timoteo Ontiveros | Masculino | Norte | 14.0 | 2023-06-19 |

Table **sitios**, first 10 rows:

| sitio_id | nombre_sitio | ciudad | region | riesgo |
|---|---|---|---|---|
| 1 | Ceballos-Ojeda A.C. | Ciudad de México | Ciudad de México | Bajo |
| 2 | Despacho Salgado y Jaime | Querétaro | Querétaro | Alto |
| 3 | Perea-Mendoza | Guadalajara | Jalisco | Bajo |
| 4 | Grupo Carmona-Jáquez | Querétaro | Querétaro | Bajo |
| 5 | Corporacin Villarreal-Centeno | Guadalajara | Jalisco | Bajo |
| 6 | Gallardo y Cabrera e Hijos | Guadalajara | Jalisco | Medio |
| 7 | Figueroa y Asociados | Monterrey | Nuevo León | Medio |
| 8 | Casares y Asociados | Ciudad de México | Ciudad de México | Medio |
| 9 | Hidalgo e Hijos | Monterrey | Nuevo León | Bajo |
| 10 | Covarrubias-Salcedo | Monterrey | Nuevo León | Medio |

Table **visitas**, first 10 rows:

| visita_id | inspector_id | sitio_id | fecha_visita | hora_inicio | hora_cierre | estado | resultado | riesgo_visita |
|---|---|---|---|---|---|---|---|---|
| 1 | 25 | 20 | 2026-12-02 | 09:30:00 |  | Pendiente |  | Medio |
| 2 | 26 | 26 | 2026-07-19 | 08:15:00 | 15:45:00 | Completada | Aprobada | Medio |
| 3 | 15 | 15 | 2026-12-10 | 11:00:00 |  | Pendiente |  | Alto |
| 4 | 36 | 11 | 2025-12-02 | 08:15:00 | 13:45:00 | Completada | Aprobada | Medio |
| 5 | 25 | 79 | 2026-02-24 | 09:30:00 | 15:15:00 | Completada | Aprobada | Bajo |
| 6 | 33 | 32 | 2026-08-16 | 08:00:00 | 14:45:00 | Completada | Aprobada | Medio |
| 7 | 39 | 6 | 2026-06-17 | 11:00:00 | 14:00:00 | Completada | Con observaciones | Medio |
| 8 | 29 | 70 | 2026-06-18 | 08:30:00 | 14:15:00 | Completada | Aprobada | Medio |
| 9 | 11 | 29 | 2025-12-24 | 08:15:00 | 12:00:00 | Completada | Rechazada | Bajo |
| 10 | 4 | 55 | 2026-07-09 | 11:15:00 | 17:00:00 | Completada | Rechazada | Medio |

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
