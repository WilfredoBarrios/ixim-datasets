# Blueprint card: Servicios con tipos claros

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

✓ Perfect

No noise and no error scenarios.

“Intentional errors” switch: on, nothing to apply. To add errors, use the “Intentional errors” tab of the right-hand panel.

Rules that always hold in this blueprint:

No fixed rules: the blueprint has no keys, messengers or chained dates.

### Identity

- **Format:** YAML
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 2026 🔒 locked
- **Data locale:** es_MX
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** 0aa6…00a7  ✓ matches the copy saved in the .iximx
- **Author · saved:** Wil Barrios — Coding5s · 2026-11-24

### In numbers

- **levels:** 1
- **rows in total:** 300
- **columns:** 6
- **foreign keys:** 0
- **relations:** 1
- **messenger pairs:** 0

### Map (foreign key: child → parent)

- Servicios con tipos claros · 300 rows · 6 col.

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### Levels and messengers

```
Servicios con tipos claros (root · 300 records)
└─ servicio, ambiente, puerto, activo, version, responsable
```

### Field relations (1)

- A · servicio → puerto (category → integer · by group · 5 groups)

### Messengers (0 pairs)

No messengers.

## Columns

### Level · Servicios con tipos claros

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| servicio | Category | relation A | 5 values (auth, pagos, catalogo…) | — | — |  |
| ambiente | Category | random | 3 values (desarrollo, pruebas, produccion) | — | — |  |
| puerto | Integer | relation A | — | — | — |  |
| activo | Boolean | random | 50% true | — | — |  |
| version | Regex | random | — | — | — |  |
| responsable | Name | random | — | — | — |  |

## Intentional errors

### State

Intentional errors: on

Off, the same blueprint generates the perfect dataset (byte-identical to turning off each error by hand). Nothing is deleted.

- 0 scenarios in the records: They break the structure: orphan keys, duplicate, blank or malformed rows.
- 0 fields with noise: They dirty a cell's content: out of range, invalid format, empties…
- ≈ 0% of rows affected: Estimated from the blueprint's percentages: about 0 of 300 rows have at least one error.

### Detail

This blueprint has no intentional errors configured.

## Uses and warnings

### What it is for (based on what the blueprint has)

- Reports and dashboards: 2 category columns and 0 date columns.

### Warnings

No warnings.

### How to reproduce it exactly

```
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint 0aa6…00a7
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

Enteros, booleanos y textos con su tipo; los textos van entre comillas, así NO u on nunca se vuelven booleanos. Servicio → puerto: cada servicio tiene el suyo (8001 a 8005).

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
