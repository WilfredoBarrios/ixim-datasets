# Blueprint card: Base multitabla con integridad

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

✓ Perfect

No noise and no error scenarios. Totals are computed with messengers and match their detail.

“Intentional errors” switch: on, nothing to apply. To add errors, use the “Intentional errors” tab of the right-hand panel.

Rules that always hold in this blueprint:

- every foreign key points to a parent that exists
- every total computed with messengers matches its detail
- values sent down by messengers are those of their parent

### Identity

- **Format:** SQLite
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 2026 🔒 locked
- **Data locale:** es_MX
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** 992b…2357  ✓ matches the copy saved in the .iximx
- **Author · saved:** Wil Barrios — Coding5s · 2026-11-24

### In numbers

- **tables:** 3
- **rows in total:** 720
- **columns:** 20
- **foreign keys:** 2
- **relations:** 5
- **messenger pairs:** 2

### Map (foreign key: child → parent)

- inspectores · 40 rows · 6 col.
- sitios · 80 rows · 5 col.
- visitas · 600 rows · 10 col.
- visitas.inspector_id → inspectores
- visitas.sitio_id → sitios
- ↑ 1 go up · ↓ 1 go down

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### Tables, keys and messengers

- inspectores · 40 rows · 6 col.
- sitios · 80 rows · 5 col.
- visitas · 600 rows · 10 col.
- visitas.inspector_id → inspectores
- visitas.sitio_id → sitios
- ↑ 1 go up · ↓ 1 go down

### Field relations (5)

- A · inspectores.sexo → nombre (category → name · by value)
- A · sitios.ciudad → region (category → category · by group · 6 groups)
- A · visitas.fecha_visita → estado, resultado, hora_cierre (date → category · by group · 3 groups)

### Messengers (2 pairs)

- ↓ sitios.riesgo → visitas.riesgo_sitio (value · if there is no data: empty)
- ↑ visitas → inspectores.num_visitas (count records · if there is no data: 0)

## Columns

### Table · inspectores

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| inspector_id | Sequence | primary key | from 1 | — | — |  |
| nombre | Name | relation A | — | — | — |  |
| sexo | Category | relation A | 2 values (Femenino, Masculino) | — | — |  |
| zona | Category | random | 4 values (Norte, Sur, Centro…) | — | — |  |
| visitas_asignadas | Text | formula · messenger | [num_visitas] | — | — | computed with the clean row |
| fecha_ingreso | Date | random | 2016-11-27 – 2025-10-21 | — | — |  |

### Table · sitios

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| sitio_id | Sequence | primary key | from 1 | — | — |  |
| nombre_sitio | Company | random | — | — | — |  |
| ciudad | Category | relation A | 6 values (Ciudad de México, Guadalajara, Monterrey…) | — | — |  |
| region | Category | relation A | 6 values (Ciudad de México, Jalisco, Nuevo León…) | — | — |  |
| riesgo | Category | random | 3 values (Bajo, Medio, Alto) | — | — |  |

### Table · visitas

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| visita_id | Sequence | primary key | from 1 | — | — |  |
| inspector_id | Sequence | key → inspectores | → inspectores (40 rows) | — | — |  |
| sitio_id | Sequence | key → sitios | → sitios (80 rows) | — | — |  |
| fecha_visita | Date | relation A | 2025-11-25 – 2026-12-25 | — | — |  |
| hora_inicio | Time | random | — | — | — |  |
| hora_cierre | Time | relation A | — | — | — |  |
| estado | Category | relation A | 3 values (Completada, Pendiente, Cancelada) | — | — |  |
| resultado | Category | relation A | 3 values (Aprobada, Con observaciones, Rechazada) | — | — |  |
| riesgo_visita | Text | formula · messenger | [riesgo_sitio] | — | — | computed with the clean row |
| (→ inspectores) | count records | messenger ↑ | num_visitas | — | — |  |

## Intentional errors

### State

Intentional errors: on

Off, the same blueprint generates the perfect dataset (byte-identical to turning off each error by hand). Nothing is deleted.

- 0 scenarios in the records: They break the structure: orphan keys, duplicate, blank or malformed rows.
- 0 fields with noise: They dirty a cell's content: out of range, invalid format, empties…
- ≈ 0% of rows affected: Estimated from the blueprint's percentages: about 0 of 720 rows have at least one error.

### Detail

This blueprint has no intentional errors configured.

## Uses and warnings

### What it is for (based on what the blueprint has)

- Database integrity tests: 2 foreign keys.
- Teaching JOINs and aggregations: totals that match their detail thanks to messengers.
- Reports and dashboards: 7 category columns and 2 date columns.

### Warnings

No warnings.

### How to reproduce it exactly

```
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint 992b…2357
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

Tres tablas con integridad referencial: inspectores, sitios y visitas; cuántas visitas tiene cada inspector sube con un campo mensajero («visitas_asignadas»). Sitios: la región corresponde a la ciudad, y el riesgo del sitio baja a cada visita con un campo mensajero («riesgo_visita»).

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
