# Blueprint card: Códigos que Excel no destruye

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

✓ Perfect

No noise and no error scenarios.

“Intentional errors” switch: on, nothing to apply. To add errors, use the “Intentional errors” tab of the right-hand panel.

Rules that always hold in this blueprint:

No fixed rules: the blueprint has no keys, messengers or chained dates.

### Identity

- **Format:** CSV
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 2026 🔒 locked
- **Data locale:** es_MX
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** 6e32…695b  ✓ matches the copy saved in the .iximx
- **Author · saved:** Wil Barrios — Coding5s · 2026-11-24

### In numbers

- **table:** 1
- **rows in total:** 1 000
- **columns:** 7
- **foreign keys:** 0
- **relations:** 2
- **messenger pairs:** 0

### Map (foreign key: child → parent)

- Códigos que Excel no destruye · 1 000 rows · 7 col.

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### A single table

A flat file: 1 000 rows · 7 columns, with no levels or keys.

### Field relations (2)

- A · producto → cantidad, precio_unitario (category → integer · by group · 2 groups)

### Messengers (0 pairs)

No messengers.

## Columns

### Table · Códigos que Excel no destruye

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| pedido_id | Sequence | random | from 101 | — | — |  |
| fecha_pedido | Date | random | 2025-11-25 – 2026-11-25 | — | — |  |
| cliente | Name | random | — | — | — |  |
| codigo_postal | Regex | random | — | — | — |  |
| producto | Category | relation A | 5 values (Teclado, Ratón, Monitor…) | — | — |  |
| cantidad | Integer | relation A | — | — | — |  |
| precio_unitario | Integer | relation A | — | — | — |  |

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

- Reports and dashboards: 1 category columns and 1 date columns.

### Warnings

No warnings.

### How to reproduce it exactly

```
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint 6e32…695b
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

Ceros a la izquierda: números de pedido con relleno (000101) y códigos postales que pueden empezar en 0. Acentos y eñes reales en los nombres, en UTF-8 con BOM para que Excel los lea bien.

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
