# Blueprint card: Fixture de clientes con tipos estables

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

✓ Perfect

No noise and no error scenarios.

“Intentional errors” switch: on, nothing to apply. To add errors, use the “Intentional errors” tab of the right-hand panel.

Rules that always hold in this blueprint:

No fixed rules: the blueprint has no keys, messengers or chained dates.

### Identity

- **Format:** JSON
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 2026 🔒 locked
- **Data locale:** es_MX
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** 1753…e389  ✓ matches the copy saved in the .iximx
- **Author · saved:** Wil Barrios — Coding5s · 2026-11-24

### In numbers

- **levels:** 1
- **rows in total:** 1 000
- **columns:** 6
- **foreign keys:** 0
- **relations:** 2
- **messenger pairs:** 0

### Map (foreign key: child → parent)

- Fixture de clientes con tipos estables · 1 000 rows · 6 col.

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### Levels and messengers

```
Fixture de clientes con tipos estables (root · 1 000 records)
└─ cliente_id, sexo, cliente, correo, segmento, fecha_alta
```

### Field relations (2)

- A · sexo → cliente, correo (category → name · by value)

### Messengers (0 pairs)

No messengers.

## Columns

### Level · Fixture de clientes con tipos estables

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| cliente_id | UUID | random | — | — | — |  |
| sexo | Category | relation A | 2 values (Femenino, Masculino) | — | — |  |
| cliente | Name | relation A | — | — | — |  |
| correo | Email | relation A | — | — | — |  |
| segmento | Category | random | 3 values (Estándar, Premium, Empresa) | — | — |  |
| fecha_alta | Date | random | 2023-11-26 – 2025-10-25 | — | — |  |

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
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint 1753…e389
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

Identificadores UUID, fechas ISO 8601 y el mismo tipo en cada campo de cada registro. Sexo → nombre, y el correo sale de ese mismo nombre.

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
