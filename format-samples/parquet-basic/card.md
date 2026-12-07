# Blueprint card: Tipos que viajan intactos

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

✓ Perfect

No noise and no error scenarios.

“Intentional errors” switch: on, nothing to apply. To add errors, use the “Intentional errors” tab of the right-hand panel.

Rules that always hold in this blueprint:

No fixed rules: the blueprint has no keys, messengers or chained dates.

### Identity

- **Format:** Parquet
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 2026 🔒 locked
- **Data locale:** es_MX
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** 3d26…e362  ✓ matches the copy saved in the .iximx
- **Author · saved:** Wil Barrios — Coding5s · 2026-11-24

### In numbers

- **table:** 1
- **rows in total:** 1 000
- **columns:** 6
- **foreign keys:** 0
- **relations:** 2
- **messenger pairs:** 0

### Map (foreign key: child → parent)

- Tipos que viajan intactos · 1 000 rows · 6 col.

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### A single table

A flat file: 1 000 rows · 6 columns, with no levels or keys.

### Field relations (2)

- A · producto → unidades, precio_unitario (category → integer · by group · 5 groups)

### Messengers (0 pairs)

No messengers.

## Columns

### Table · Tipos que viajan intactos

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| venta_id | Sequence | random | from 1 | — | — |  |
| fecha_venta | Date | random | 2025-11-25 – 2026-11-25 | — | — |  |
| tienda | Category | random | 4 values (Tienda Ciudad de México, Tienda Guadalajara, Tienda Monterrey…) | — | — |  |
| producto | Category | relation A | 5 values (Audífonos, Cafetera, Mochila…) | — | — |  |
| unidades | Integer | relation A | — | — | — |  |
| precio_unitario | Decimal | relation A | — | — | — |  |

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
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint 3d26…e362
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

Decimales con su precisión (decimal128), fechas date32 y enteros int64. Producto → unidades y precio unitario.

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
