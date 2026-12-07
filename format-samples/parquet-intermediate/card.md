# Blueprint card: Ventas con totales y nulos reales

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
- **Blueprint fingerprint:** 7be1…ee8a  ✓ matches the copy saved in the .iximx
- **Author · saved:** Wil Barrios — Coding5s · 2026-11-24

### In numbers

- **table:** 1
- **rows in total:** 1 000
- **columns:** 12
- **foreign keys:** 0
- **relations:** 5
- **messenger pairs:** 0

### Map (foreign key: child → parent)

- Ventas con totales y nulos reales · 1 000 rows · 12 col.

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### A single table

A flat file: 1 000 rows · 12 columns, with no levels or keys.

### Field relations (5)

- A · producto → unidades, precio_unitario (category → integer · by group · 5 groups)
- B · promocion → descuento_pct (category → integer · by group · 3 groups)
- C · tienda → canal, vendedor (category → category · by group · 4 groups)

### Messengers (0 pairs)

No messengers.

## Columns

### Table · Ventas con totales y nulos reales

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| venta_id | Sequence | random | from 1 | — | — |  |
| fecha_venta | Date | random | 2025-11-25 – 2026-11-25 | — | — |  |
| tienda | Category | relation C | 4 values (Tienda Ciudad de México, Tienda Guadalajara, Tienda Monterrey…) | — | — |  |
| producto | Category | relation A | 5 values (Audífonos, Cafetera, Mochila…) | — | — |  |
| unidades | Integer | relation A | — | — | — |  |
| precio_unitario | Decimal | relation A | — | — | — |  |
| promocion | Category | relation B | 3 values (Ninguna, Temporada, Liquidación) | — | — |  |
| descuento_pct | Integer | relation B | — | — | — |  |
| total | Text | formula | unidades * precio_unitario * (100 - descuento_pct) / 100 | — | — | computed with the clean row |
| canal | Category | relation C | 2 values (Tienda física, En línea) | — | — |  |
| vendedor | Name | relation C | — | — | — |  |
| hora_venta | Time | random | — | — | — |  |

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
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint 7be1…ee8a
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

Total calculado: unidades × precio × (100 − descuento) / 100. Promoción → descuento: sin promoción, 0 %.

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
