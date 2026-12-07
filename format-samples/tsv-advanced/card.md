# Blueprint card: Exportación de un sistema legado

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

⚠ With intentional errors · switch on

- Scenario · muestra_id: Duplicate rows by key column, 2%
- Scenario · Exportación de un sistema legado: Malformed row structure, 2%
- Noise · codigo_barras: Null values, 3%
- Noise · observaciones: Null values, 40%

turn it off to get the perfect dataset from the same blueprint

Rules that always hold in this blueprint:

- in Exportación de un sistema legado, “fecha_resultado” is never earlier than “fecha_toma”

### Identity

- **Format:** TSV
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 2026 🔒 locked
- **Data locale:** es_MX
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** fc21…ac8c  ✓ matches the copy saved in the .iximx
- **Author · saved:** Wil Barrios — Coding5s · 2026-11-24

### In numbers

- **table:** 1
- **rows in total:** 1 000
- **columns:** 19
- **foreign keys:** 0
- **relations:** 7
- **messenger pairs:** 0

### Map (foreign key: child → parent)

- Exportación de un sistema legado · 1 000 rows · 19 col.

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### A single table

A flat file: 1 000 rows · 19 columns, with no levels or keys.

### Field relations (7)

- A · analito → tipo_muestra, valor, unidad, ref_max (category → category · by group · 3 groups)
- B · estado → motivo_repeticion (category → category · by group · 1 group)
- C · sexo → paciente (category → name · by value)
- D · fecha_toma → fecha_resultado (date → date · by group · 2 groups)

### Messengers (0 pairs)

No messengers.

## Columns

### Table · Exportación de un sistema legado

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| muestra_id | Sequence | random | from M-1 | — | — |  |
| fecha_toma | Date | relation D | 2025-11-25 – 2026-11-25 | — | — |  |
| sexo | Category | relation C | 2 values (Femenino, Masculino) | — | — | auxiliary: not written to the file |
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
| codigo_barras | Regex | noise 3% | — | — | — | 3% Null values on purpose |
| sede | Category | random | 6 values (Ciudad de México, Guadalajara, Monterrey…) | — | — |  |
| responsable | Name | random | — | — | — |  |
| observaciones | Category | noise 40% | 5 values (Paciente en ayunas, Toma a domicilio, Muestra urgente…) | — | — | 40% Null values on purpose |
| ref_max | Decimal | relation A | — | — | — |  |
| fuera_de_rango | Text | formula | valor > ref_max | — | — | computed with the clean row |

## Intentional errors

### State

Intentional errors: on

Off, the same blueprint generates the perfect dataset (byte-identical to turning off each error by hand). Nothing is deleted.

- 2 scenarios in the records: They break the structure: orphan keys, duplicate, blank or malformed rows.
- 2 fields with noise: They dirty a cell's content: out of range, invalid format, empties…
- ≈ 44.1% of rows affected: Estimated from the blueprint's percentages: about 441 of 1 000 rows have at least one error.

### Detail

| Family | Where | What it does | How much | Impact (estimated) | When used |
|---|---|---|---|---|---|
| Scenario | muestra_id | Duplicate rows by key column | 2 % | ≈ 20 of 1 000 | A strict reader will reject those rows: on purpose. |
| Scenario | Exportación de un sistema legado | Malformed row structure | 2 % | ≈ 20 of 1 000 | A strict reader will reject those rows: on purpose. |
| Noise | codigo_barras | Null values | 3 % | ≈ 30 of 1 000 | Formulas and messengers use the clean value. |
| Noise | observaciones | Null values | 40 % | ≈ 400 of 1 000 | Formulas and messengers use the clean value. |

## Uses and warnings

### What it is for (based on what the blueprint has)

- Testing data cleaning: intentional errors with their exact percentage.
- Reports and dashboards: 9 category columns and 2 date columns.

### Warnings

- ⚠ Formulas are computed with the clean row: a noisy value does not change the total.

### How to reproduce it exactly

```
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint fc21…ac8c
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

Escenarios de error de TSV: filas duplicadas por muestra_id (2 %) y filas mal formadas (2 %). Ruido controlado: códigos de barras vacíos (3 %) y observaciones vacías (40 %).

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
