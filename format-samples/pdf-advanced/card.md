# Blueprint card: Lote con fichas y paginación

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

✓ Perfect

No noise and no error scenarios.

“Intentional errors” switch: on, nothing to apply. To add errors, use the “Intentional errors” tab of the right-hand panel.

Rules that always hold in this blueprint:

No fixed rules: the blueprint has no keys, messengers or chained dates.

### Identity

- **Format:** PDF
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 2026 🔒 locked
- **Data locale:** es_MX
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** 435f…7f9b  ✓ matches the copy saved in the .iximx
- **Author · saved:** Wil Barrios — Coding5s · 2026-11-24

### In numbers

- **table:** 1
- **rows in total:** 200
- **columns:** 17
- **foreign keys:** 0
- **relations:** 7
- **messenger pairs:** 0

### Map (foreign key: child → parent)

- Lote con fichas y paginación · 200 rows · 17 col.

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### A single table

A flat file: 200 rows · 17 columns, with no levels or keys.

### Field relations (7)

- A · tipo_movimiento → concepto, cargo, abono (category → category · by group · 4 groups)
- B · sexo → titular, correo (category → name · by value)
- C · ciudad → region, codigo_postal (category → category · by group · 6 groups)

### Messengers (0 pairs)

No messengers.

## Columns

### Table · Lote con fichas y paginación

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| movimiento_id | Sequence | random | from 1 | — | — |  |
| fecha | Date | random | 2026-08-27 – 2026-11-25 | — | — |  |
| concepto | Category | relation A | 7 values (Supermercado, Gasolinera, Restaurante…) | — | — |  |
| cargo | Decimal | relation A | — | — | — |  |
| abono | Decimal | relation A | — | — | — |  |
| referencia | Regex | random | — | — | — |  |
| cuenta | Regex | random | — | — | — |  |
| titular | Name | relation B | — | — | — |  |
| sexo | Category | relation B | 2 values (Femenino, Masculino) | — | — |  |
| tipo_movimiento | Category | relation A | 4 values (Compra, Retiro, Depósito…) | — | — |  |
| estado | Category | random | 2 values (Aplicado, Rechazado) | — | — |  |
| ciudad | Category | relation C | 6 values (Ciudad de México, Guadalajara, Monterrey…) | — | — |  |
| region | Category | relation C | 6 values (Ciudad de México, Jalisco, Nuevo León…) | — | — |  |
| codigo_postal | Regex | relation C | — | — | — |  |
| telefono | Phone | random | — | — | — |  |
| correo | Email | relation B | — | — | — |  |
| limite_credito | Decimal | random | — | — | — |  |

## Intentional errors

### State

Intentional errors: on

Off, the same blueprint generates the perfect dataset (byte-identical to turning off each error by hand). Nothing is deleted.

- 0 scenarios in the records: They break the structure: orphan keys, duplicate, blank or malformed rows.
- 0 fields with noise: They dirty a cell's content: out of range, invalid format, empties…
- ≈ 0% of rows affected: Estimated from the blueprint's percentages: about 0 of 200 rows have at least one error.

### Detail

This blueprint has no intentional errors configured.

## Uses and warnings

### What it is for (based on what the blueprint has)

- Reports and dashboards: 6 category columns and 1 date columns.

### Warnings

- ⚠ es_MX phone numbers: they have a real shape (there is no official fictional range).

### How to reproduce it exactly

```
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint 435f…7f9b
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

Fichas por registro (4 por página, en 2 columnas) para más campos de los que caben en una tabla. Ciudad → región y código postal; el correo sale del nombre del titular.

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
