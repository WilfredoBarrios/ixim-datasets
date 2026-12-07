# Blueprint card: Visitas que tienen sentido

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

✓ Perfect

No noise and no error scenarios.

“Intentional errors” switch: on, nothing to apply. To add errors, use the “Intentional errors” tab of the right-hand panel.

Rules that always hold in this blueprint:

- every foreign key points to a parent that exists
- values sent down by messengers are those of their parent

### Identity

- **Format:** SQLite
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 2026 🔒 locked
- **Data locale:** es_MX
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** c53a…d025  ✓ matches the copy saved in the .iximx
- **Author · saved:** Wil Barrios — Coding5s · 2026-11-24

### In numbers

- **tables:** 2
- **rows in total:** 640
- **columns:** 14
- **foreign keys:** 1
- **relations:** 4
- **messenger pairs:** 1

### Map (foreign key: child → parent)

- inspectores · 40 rows · 6 col.
- visitas · 600 rows · 8 col.
- visitas.inspector_id → inspectores
- ↑ 0 go up · ↓ 1 go down

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### Tables, keys and messengers

- inspectores · 40 rows · 6 col.
- visitas · 600 rows · 8 col.
- visitas.inspector_id → inspectores
- ↑ 0 go up · ↓ 1 go down

### Field relations (4)

- A · inspectores.sexo → nombre (category → name · by value)
- A · visitas.fecha_visita → estado, resultado, hora_cierre (date → category · by group · 3 groups)

### Messengers (1 pairs)

- ↓ inspectores.zona → visitas.zona_inspector (value · if there is no data: empty)

## Columns

### Table · inspectores

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| inspector_id | Sequence | primary key | from 1 | — | — |  |
| nombre | Name | relation A | — | — | — |  |
| sexo | Category | relation A | 2 values (Femenino, Masculino) | — | — |  |
| zona | Category | random | 4 values (Norte, Sur, Centro…) | — | — |  |
| telefono | Phone | random | — | — | — |  |
| fecha_ingreso | Date | random | 2016-11-27 – 2025-10-21 | — | — |  |

### Table · visitas

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| visita_id | Sequence | primary key | from 1 | — | — |  |
| inspector_id | Sequence | key → inspectores | → inspectores (40 rows) | — | — |  |
| fecha_visita | Date | relation A | 2025-11-25 – 2026-12-25 | — | — |  |
| hora_inicio | Time | random | — | — | — |  |
| hora_cierre | Time | relation A | — | — | — |  |
| estado | Category | relation A | 3 values (Completada, Pendiente, Cancelada) | — | — |  |
| resultado | Category | relation A | 3 values (Aprobada, Con observaciones, Rechazada) | — | — |  |
| zona_visita | Text | formula · messenger | [zona_inspector] | — | — | computed with the clean row |

## Intentional errors

### State

Intentional errors: on

Off, the same blueprint generates the perfect dataset (byte-identical to turning off each error by hand). Nothing is deleted.

- 0 scenarios in the records: They break the structure: orphan keys, duplicate, blank or malformed rows.
- 0 fields with noise: They dirty a cell's content: out of range, invalid format, empties…
- ≈ 0% of rows affected: Estimated from the blueprint's percentages: about 0 of 640 rows have at least one error.

### Detail

This blueprint has no intentional errors configured.

## Uses and warnings

### What it is for (based on what the blueprint has)

- Database integrity tests: 1 foreign keys.
- Teaching JOINs and aggregations: totals that match their detail thanks to messengers.
- Reports and dashboards: 4 category columns and 2 date columns.

### Warnings

- ⚠ es_MX phone numbers: they have a real shape (there is no official fictional range).

### How to reproduce it exactly

```
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint c53a…d025
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

Tabla de visitas con llave foránea al inspector; su zona baja a cada visita con un campo mensajero («zona_visita»). Fecha → estado, resultado y hora de cierre: las visitas pasadas están completadas; las de la última semana, canceladas; las futuras, pendientes.

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
