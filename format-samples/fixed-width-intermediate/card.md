# Blueprint card: Registros que tienen sentido

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

✓ Perfect

No noise and no error scenarios.

“Intentional errors” switch: on, nothing to apply. To add errors, use the “Intentional errors” tab of the right-hand panel.

Rules that always hold in this blueprint:

No fixed rules: the blueprint has no keys, messengers or chained dates.

### Identity

- **Format:** Fixed-Width TXT
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 2026 🔒 locked
- **Data locale:** es_MX
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** 366a…3f8c  ✓ matches the copy saved in the .iximx
- **Author · saved:** Wil Barrios — Coding5s · 2026-11-24

### In numbers

- **table:** 1
- **rows in total:** 1 000
- **columns:** 12
- **foreign keys:** 0
- **relations:** 5
- **messenger pairs:** 0

### Map (foreign key: child → parent)

- Registros que tienen sentido · 1 000 rows · 12 col.

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### A single table

A flat file: 1 000 rows · 12 columns, with no levels or keys.

### Field relations (5)

- A · sexo → nombre (category → name · by value)
- B · puesto → departamento, salario, nivel (category → category · by group · 5 groups)
- C · estado → fecha_baja (category → date · by group · 1 group)

### Messengers (0 pairs)

No messengers.

## Columns

### Table · Registros que tienen sentido

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| empleado_id | Sequence | random | from 1 | — | — |  |
| nombre | Name | relation A | — | — | — |  |
| sexo | Category | relation A | 2 values (Femenino, Masculino) | — | — |  |
| departamento | Category | relation B | 4 values (Ventas, Finanzas, Sistemas…) | — | — |  |
| fecha_ingreso | Date | random | 2016-11-27 – 2025-10-21 | — | — |  |
| salario | Decimal | relation B | — | — | — |  |
| puesto | Category | relation B | 5 values (Ejecutivo de ventas, Contador, Analista de sistemas…) | — | — |  |
| nivel | Category | relation B | 4 values (N1, N2, N3…) | — | — |  |
| estado | Category | relation C | 2 values (Activo, Baja) | — | — |  |
| fecha_baja | Date | relation C | 2025-11-25 – 2026-11-25 | — | — |  |
| centro_costo | Regex | random | — | — | — |  |
| banco | Category | random | 3 values (Banco del Valle, Banco Central Cooperativo, Banco Rural) | — | — |  |

## Intentional errors

### State

Intentional errors: on

Off, the same blueprint generates the perfect dataset (byte-identical to turning off each error by hand). Nothing is deleted.

- 0 scenarios in the records: They break the structure: orphan keys, duplicate, blank or malformed rows.
- 0 fields with noise: They dirty a cell's content: out of range, invalid format, empties…
- ≈ 0% of rows affected: Estimated from the blueprint's percentages: about 0 of 1 000 rows have at least one error.

### Detail

This blueprint has no intentional errors configured.

## Uses and warnings

### What it is for (based on what the blueprint has)

- Reports and dashboards: 6 category columns and 2 date columns.

### Warnings

No warnings.

### How to reproduce it exactly

```
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint 366a…3f8c
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

Puesto → departamento, salario y nivel. Estado → fecha de baja: solo si es «Baja»; si no, el campo va con espacios.

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
