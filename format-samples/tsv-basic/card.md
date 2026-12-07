# Blueprint card: Resultados listos para tu pipeline

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

✓ Perfect

No noise and no error scenarios.

“Intentional errors” switch: on, nothing to apply. To add errors, use the “Intentional errors” tab of the right-hand panel.

Rules that always hold in this blueprint:

No fixed rules: the blueprint has no keys, messengers or chained dates.

### Identity

- **Format:** TSV
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 2026 🔒 locked
- **Data locale:** es_MX
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** 68cb…c32e  ✓ matches the copy saved in the .iximx
- **Author · saved:** Wil Barrios — Coding5s · 2026-11-24

### In numbers

- **table:** 1
- **rows in total:** 1 000
- **columns:** 6
- **foreign keys:** 0
- **relations:** 2
- **messenger pairs:** 0

### Map (foreign key: child → parent)

- Resultados listos para tu pipeline · 1 000 rows · 6 col.

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### A single table

A flat file: 1 000 rows · 6 columns, with no levels or keys.

### Field relations (2)

- A · analito → valor, unidad (category → float · by group · 3 groups)

### Messengers (0 pairs)

No messengers.

## Columns

### Table · Resultados listos para tu pipeline

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| muestra_id | Sequence | random | from M-1 | — | — |  |
| fecha_toma | Date | random | 2025-11-25 – 2026-11-25 | — | — |  |
| paciente | Name | random | — | — | — |  |
| analito | Category | relation A | 3 values (Glucosa, Colesterol, Hemoglobina) | — | — |  |
| valor | Decimal | relation A | — | — | — |  |
| unidad | Category | relation A | 2 values (mg/dL, g/dL) | — | — |  |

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

- Reports and dashboards: 2 category columns and 1 date columns.

### Warnings

No warnings.

### How to reproduce it exactly

```
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint 68cb…c32e
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

Decimales con dos cifras y punto decimal, sin notación científica. Analito → valor y unidad: la glucosa va en mg/dL entre 70 y 130; la hemoglobina, en g/dL entre 11 y 17.

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
