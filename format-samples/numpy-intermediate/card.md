# Blueprint card: Características y etiqueta

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

✓ Perfect

No noise and no error scenarios.

“Intentional errors” switch: on, nothing to apply. To add errors, use the “Intentional errors” tab of the right-hand panel.

Rules that always hold in this blueprint:

No fixed rules: the blueprint has no keys, messengers or chained dates.

### Identity

- **Format:** NPY/NPZ
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 2026 🔒 locked
- **Data locale:** es_MX
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** a2d4…0f5e  ⚠ The saved copy is out of date; it is updated on save
- **Author · saved:** Wil Barrios — Coding5s · 2026-11-24

### In numbers

- **table:** 1
- **rows in total:** 1 000
- **columns:** 11
- **foreign keys:** 0
- **relations:** 3
- **messenger pairs:** 0

### Map (foreign key: child → parent)

- Características y etiqueta · 1 000 rows · 11 col.

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### A single table

A flat file: 1 000 rows · 11 columns, with no levels or keys.

### Field relations (3)

- A · plan → mensualidad, limite_datos_gb, abandono (category → float · by group · 3 groups)

### Messengers (0 pairs)

No messengers.

## Columns

### Table · Características y etiqueta

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| antiguedad_meses | Integer | random | — | — | — |  |
| ingreso_mensual | Decimal | random | — | — | — |  |
| visitas_mes | Integer | random | — | — | — |  |
| tickets_soporte | Integer | random | — | — | — |  |
| descuento_pct | Integer | random | — | — | — |  |
| puntuacion | Decimal | random | — | — | — |  |
| plan | Category | relation A | 3 values (Básico, Estándar, Premium) | — | — | auxiliary: not written to the file |
| mensualidad | Decimal | relation A | — | — | — |  |
| limite_datos_gb | Integer | relation A | — | — | — |  |
| meses_sin_pago | Integer | random | — | — | — |  |
| abandono | Boolean | relation A | 50% true | — | — |  |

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

- Reports and dashboards: 1 category columns and 0 date columns.

### Warnings

No warnings.

### How to reproduce it exactly

```
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint a2d4…0f5e
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

Archivo NPZ: un arreglo por característica, con la etiqueta abandono (bool). El plan (campo auxiliar, no se escribe) decide mensualidad, límite de datos y tasa de abandono: 30 % en Básico, 15 % en Estándar, 6 % en Premium.

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
