# Blueprint card: Constancia con membrete y firma

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

✓ Perfect

No noise and no error scenarios.

“Intentional errors” switch: on, nothing to apply. To add errors, use the “Intentional errors” tab of the right-hand panel.

Rules that always hold in this blueprint:

No fixed rules: the blueprint has no keys, messengers or chained dates.

### Identity

- **Format:** PDF Form
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 2026 🔒 locked
- **Data locale:** es_MX
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** 3fbc…0a9f  ✓ matches the copy saved in the .iximx
- **Author · saved:** Wil Barrios — Coding5s · not saved yet

### In numbers

- **levels:** 1
- **rows in total:** 50
- **columns:** 6
- **foreign keys:** 0
- **relations:** 1
- **messenger pairs:** 0

### Map (foreign key: child → parent)

- Constancia con membrete y firma · 50 rows · 6 col.

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### Levels and messengers

```
Constancia con membrete y firma (root · 50 records)
└─ constancia_id, nombre, sexo, area, fecha_ingreso, fecha_emision
```

### Field relations (1)

- A · sexo → nombre (category → category · by group · 2 groups)

### Messengers (0 pairs)

No messengers.

## Columns

### Level · Constancia con membrete y firma

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| constancia_id | Sequence | random | from 1 | — | — |  |
| nombre | Category | relation A | 40 values (Ana Lucía Méndez, María José Herrera, Gabriela Castillo…) | — | — |  |
| sexo | Category | relation A | 2 values (Femenino, Masculino) | — | — | auxiliary: not written to the file |
| area | Category | random | 4 values (Ventas, Caja, Bodega…) | — | — |  |
| fecha_ingreso | Date | random | 2016-11-27 – 2024-11-25 | — | — |  |
| fecha_emision | Date | random | 2026-10-26 – 2026-11-25 | — | — |  |

## Intentional errors

### State

Intentional errors: on

Off, the same blueprint generates the perfect dataset (byte-identical to turning off each error by hand). Nothing is deleted.

- 0 scenarios in the records: They break the structure: orphan keys, duplicate, blank or malformed rows.
- 0 fields with noise: They dirty a cell's content: out of range, invalid format, empties…
- ≈ 0% of rows affected: Estimated from the blueprint's percentages: about 0 of 50 rows have at least one error.

### Detail

This blueprint has no intentional errors configured.

## Uses and warnings

### What it is for (based on what the blueprint has)

- Reports and dashboards: 3 category columns and 2 date columns.

### Warnings

No warnings.

### How to reproduce it exactly

```
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint 3fbc…0a9f
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

Un PDF distinto por cada persona, con su nombre y su área. Membrete y firma como imágenes sintéticas colocadas en celdas.

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
