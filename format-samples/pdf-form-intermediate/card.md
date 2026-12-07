# Blueprint card: Recibo de pago que cuadra

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

✓ Perfect

No noise and no error scenarios.

“Intentional errors” switch: on, nothing to apply. To add errors, use the “Intentional errors” tab of the right-hand panel.

Rules that always hold in this blueprint:

No fixed rules: the blueprint has no keys, messengers or chained dates.

### Identity

- **Format:** PDF Form
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 2026 🔒 locked
- **Data locale:** es_MX
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** c7e3…23c2  ✓ matches the copy saved in the .iximx
- **Author · saved:** Wil Barrios — Coding5s · not saved yet

### In numbers

- **levels:** 1
- **rows in total:** 50
- **columns:** 10
- **foreign keys:** 0
- **relations:** 5
- **messenger pairs:** 0

### Map (foreign key: child → parent)

- Recibo de pago que cuadra · 50 rows · 10 col.

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### Levels and messengers

```
Recibo de pago que cuadra (root · 50 records)
└─ numero_recibo, sexo, cliente, concepto, monto, metodo_pago …
```

### Field relations (5)

- A · sexo → cliente (category → category · by group · 2 groups)
- B · concepto → monto (category → float · by group · 4 groups)
- C · metodo_pago → referencia (category → regex · by group · 3 groups)
- D · estado → motivo_anulacion, fecha_pago (category → category · by group · 1 group)

### Messengers (0 pairs)

No messengers.

## Columns

### Level · Recibo de pago que cuadra

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| numero_recibo | Sequence | random | from 1 | — | — |  |
| sexo | Category | relation A | 2 values (Femenino, Masculino) | — | — | auxiliary: not written to the file |
| cliente | Category | relation A | 40 values (Ana Lucía Méndez, María José Herrera, Gabriela Castillo…) | — | — |  |
| concepto | Category | relation B | 4 values (Útiles escolares, Servicio de impresión, Mobiliario de oficina…) | — | — |  |
| monto | Decimal | relation B | — | — | — |  |
| metodo_pago | Category | relation C | 3 values (Efectivo, Tarjeta, Transferencia) | — | — |  |
| referencia | Regex | relation C | — | — | — |  |
| fecha_pago | Date | relation D | 2026-05-29 – 2026-11-25 | — | — |  |
| estado | Category | relation D | 2 values (Pagado, Anulado) | — | — |  |
| motivo_anulacion | Category | relation D | 3 values (Cobro duplicado, Error en el monto, Devolución del cliente) | — | — |  |

## Intentional errors

### State

Intentional errors: on

Off, the same blueprint generates the perfect dataset (byte-identical to turning off each error by hand). Nothing is deleted.

- 0 scenarios in the records: They break the structure: orphan keys, duplicate, blank or malformed rows.
- 0 fields with noise: They dirty a cell's content: out of range, invalid format, empties…
- ≈ 0% of rows affected: Estimated from the blueprint's percentages: about 0 of 50 rows have at least one error.

### Detail

This blueprint has no intentional errors configured.

## Uses and warnings

### What it is for (based on what the blueprint has)

- Reports and dashboards: 6 category columns and 1 date columns.

### Warnings

No warnings.

### How to reproduce it exactly

```
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint c7e3…23c2
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

El concepto decide el monto; el método de pago decide la referencia. Un recibo anulado lleva su motivo y no tiene fecha de pago.

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
