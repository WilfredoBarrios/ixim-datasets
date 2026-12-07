# Blueprint card: Eventos que tienen sentido

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

✓ Perfect

No noise and no error scenarios.

“Intentional errors” switch: on, nothing to apply. To add errors, use the “Intentional errors” tab of the right-hand panel.

Rules that always hold in this blueprint:

No fixed rules: the blueprint has no keys, messengers or chained dates.

### Identity

- **Format:** JSONL
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 2026 🔒 locked
- **Data locale:** es_MX
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** d186…b50e  ✓ matches the copy saved in the .iximx
- **Author · saved:** Wil Barrios — Coding5s · 2026-11-24

### In numbers

- **levels:** 1
- **rows in total:** 1 000
- **columns:** 12
- **foreign keys:** 0
- **relations:** 5
- **messenger pairs:** 0

### Map (foreign key: child → parent)

- Eventos que tienen sentido · 1 000 rows · 12 col.

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### Levels and messengers

```
Eventos que tienen sentido (root · 1 000 records)
└─ evento_id, usuario_id, tipo_evento, plataforma, version_app, fecha_hora …
```

### Field relations (5)

- A · plataforma → version_app, dispositivo (category → category · by group · 3 groups)
- B · tipo_evento → producto, monto, busqueda (category → category · by group · 1 group)

### Messengers (0 pairs)

No messengers.

## Columns

### Level · Eventos que tienen sentido

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| evento_id | UUID | random | — | — | — |  |
| usuario_id | Integer | random | — | — | — |  |
| tipo_evento | Category | relation B | 4 values (buscar, ver_producto, agregar_carrito…) | — | — |  |
| plataforma | Category | relation A | 3 values (iOS, Android, Web) | — | — |  |
| version_app | Category | relation A | 6 values (ios-5.2.0, ios-5.3.1, android-5.2.3…) | — | — |  |
| fecha_hora | Date and time | random | 2026-10-26 – 2026-11-25 | — | — |  |
| dispositivo | Category | relation A | 6 values (iPhone, iPad, Pixel…) | — | — |  |
| sesion_id | UUID | random | — | — | — |  |
| producto | Category | relation B | 4 values (Cable USB-C, Cargador rápido, Funda para celular…) | — | — |  |
| monto | Decimal | relation B | — | — | — |  |
| busqueda | Category | relation B | 4 values (cable usb-c, cargador rápido, funda transparente…) | — | — |  |
| canal_adquisicion | Category | random | 4 values (orgánico, anuncio, correo…) | — | — |  |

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

- Reports and dashboards: 7 category columns and 1 date columns.

### Warnings

No warnings.

### How to reproduce it exactly

```
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint d186…b50e
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

Tipo de evento → producto, monto y búsqueda: cada uno aparece solo donde corresponde (null en los demás). Plataforma → versión y dispositivo: un iPhone nunca aparece en Android.

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
