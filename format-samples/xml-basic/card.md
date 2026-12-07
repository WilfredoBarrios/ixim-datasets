# Blueprint card: Caracteres especiales sin sorpresas

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

✓ Perfect

No noise and no error scenarios.

“Intentional errors” switch: on, nothing to apply. To add errors, use the “Intentional errors” tab of the right-hand panel.

Rules that always hold in this blueprint:

No fixed rules: the blueprint has no keys, messengers or chained dates.

### Identity

- **Format:** XML
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 2026 🔒 locked
- **Data locale:** es_MX
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** 4447…f3b7  ✓ matches the copy saved in the .iximx
- **Author · saved:** Wil Barrios — Coding5s · 2026-11-24

### In numbers

- **levels:** 1
- **rows in total:** 1 000
- **columns:** 7
- **foreign keys:** 0
- **relations:** 1
- **messenger pairs:** 0

### Map (foreign key: child → parent)

- Caracteres especiales sin sorpresas · 1 000 rows · 7 col.

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### Levels and messengers

```
Caracteres especiales sin sorpresas (root · 1 000 records)
└─ factura_id, fecha_emision, cliente, tipo_documento, serie, moneda …
```

### Field relations (1)

- A · tipo_documento → serie (category → category · by group · 3 groups)

### Messengers (0 pairs)

No messengers.

## Columns

### Level · Caracteres especiales sin sorpresas

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| factura_id | Sequence | random | from 1 | — | — |  |
| fecha_emision | Date | random | 2025-11-25 – 2026-11-25 | — | — |  |
| cliente | Category | random | 5 values (Pérez & Hijos S.A., Comercial «El Ñandú», Tech <Labs> Ltda.…) | — | — |  |
| tipo_documento | Category | relation A | 3 values (Factura, Nota de crédito, Nota de débito) | — | — |  |
| serie | Category | relation A | 3 values (F, NC, ND) | — | — |  |
| moneda | Category | random | 3 values (GTQ, USD, EUR) | — | — |  |
| total | Decimal | random | — | — | — |  |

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

- Reports and dashboards: 4 category columns and 1 date columns.

### Warnings

No warnings.

### How to reproduce it exactly

```
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint 4447…f3b7
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

Nombres de empresa ficticios con &, <, >, comillas y acentos, escapados correctamente. Tipo de documento → serie: factura F, nota de crédito NC, nota de débito ND.

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
