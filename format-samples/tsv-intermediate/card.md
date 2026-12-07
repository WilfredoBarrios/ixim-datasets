# Blueprint card: Muestras que tienen sentido

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

✓ Perfect

No noise and no error scenarios.

“Intentional errors” switch: on, nothing to apply. To add errors, use the “Intentional errors” tab of the right-hand panel.

Rules that always hold in this blueprint:

- in Muestras que tienen sentido, “fecha_resultado” is never earlier than “fecha_toma”

### Identity

- **Format:** TSV
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 2026 🔒 locked
- **Data locale:** es_MX
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** 63fa…e40f  ✓ matches the copy saved in the .iximx
- **Author · saved:** Wil Barrios — Coding5s · 2026-11-24

### In numbers

- **table:** 1
- **rows in total:** 1 000
- **columns:** 13
- **foreign keys:** 0
- **relations:** 6
- **messenger pairs:** 0

### Map (foreign key: child → parent)

- Muestras que tienen sentido · 1 000 rows · 13 col.

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### A single table

A flat file: 1 000 rows · 13 columns, with no levels or keys.

### Field relations (6)

- A · analito → tipo_muestra, valor, unidad (category → category · by group · 3 groups)
- B · estado → motivo_repeticion (category → category · by group · 1 group)
- C · sexo → paciente (category → name · by value)
- D · fecha_toma → fecha_resultado (date → date · by group · 2 groups)

### Messengers (0 pairs)

No messengers.

## Columns

### Table · Muestras que tienen sentido

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| muestra_id | Sequence | random | from M-1 | — | — |  |
| fecha_toma | Date | relation D | 2025-11-25 – 2026-11-25 | — | — |  |
| sexo | Category | relation C | 2 values (Femenino, Masculino) | — | — |  |
| paciente | Name | relation C | — | — | — |  |
| edad | Integer | random | — | — | — |  |
| analito | Category | relation A | 3 values (Glucosa, Colesterol, Hemoglobina) | — | — |  |
| tipo_muestra | Category | relation A | 3 values (Sangre total, Suero, Plasma) | — | — |  |
| valor | Decimal | relation A | — | — | — |  |
| unidad | Category | relation A | 2 values (mg/dL, g/dL) | — | — |  |
| estado | Category | relation B | 2 values (Validado, Repetido) | — | — |  |
| motivo_repeticion | Category | relation B | 3 values (Muestra hemolizada, Volumen insuficiente, Etiqueta ilegible) | — | — |  |
| fecha_resultado | Date | relation D | 2025-11-25 – 2026-11-28 | — | — |  |
| laboratorio | Category | random | 3 values (Central, Norte, Sur) | — | — |  |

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

- Reports and dashboards: 7 category columns and 2 date columns.

### Warnings

No warnings.

### How to reproduce it exactly

```
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint 63fa…e40f
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

Analito → tipo de muestra, valor y unidad: la hemoglobina se mide en sangre total; el colesterol, en suero. Estado → motivo de repetición: solo los resultados repetidos lo traen.

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
