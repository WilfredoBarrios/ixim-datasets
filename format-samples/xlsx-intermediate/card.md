# Blueprint card: Cotizaciones que cuadran

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

✓ Perfect

No noise and no error scenarios.

“Intentional errors” switch: on, nothing to apply. To add errors, use the “Intentional errors” tab of the right-hand panel.

Rules that always hold in this blueprint:

- in Cotizaciones, “fecha_vigencia” is never earlier than “fecha_cotizacion”

### Identity

- **Format:** XLSX
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 2026 🔒 locked
- **Data locale:** es_MX
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** fa05…aa02  ✓ matches the copy saved in the .iximx
- **Author · saved:** Wil Barrios — Coding5s · 2026-11-24

### In numbers

- **sheets:** 1
- **rows in total:** 1 000
- **columns:** 14
- **foreign keys:** 0
- **relations:** 6
- **messenger pairs:** 0

### Map (foreign key: child → parent)

- Cotizaciones · 1 000 rows · 14 col.

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### Workbook sheets

- Cotizaciones · 1 000 rows · 14 col.

### Field relations (6)

- A · Cotizaciones.producto → cantidad, precio_unitario (category → integer · by group · 5 groups)
- B · Cotizaciones.segmento → descuento_pct (category → integer · by group · 3 groups)
- C · Cotizaciones.fecha_cotizacion → fecha_vigencia, estado (date → date · by group · 3 groups)
- D · Cotizaciones.sexo → vendedor (category → name · by value)

### Messengers (0 pairs)

No messengers.

## Columns

### Sheet · Cotizaciones

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| cotizacion_id | Sequence | random | from 5001 | — | — |  |
| fecha_cotizacion | Date | relation C | 2025-11-25 – 2026-11-25 | — | — |  |
| cliente | Company | random | — | — | — |  |
| segmento | Category | relation B | 3 values (Gobierno, Corporativo, Pyme) | — | — |  |
| sexo | Category | relation D | 2 values (Femenino, Masculino) | — | — |  |
| vendedor | Name | relation D | — | — | — |  |
| producto | Category | relation A | 5 values (Licencia de usuario, Módulo de inventario, Soporte anual…) | — | — |  |
| cantidad | Integer | relation A | — | — | — |  |
| precio_unitario | Decimal | relation A | — | — | — |  |
| descuento_pct | Integer | relation B | — | — | — |  |
| subtotal | Text | formula | cantidad * precio_unitario | — | — | computed with the clean row |
| total | Text | formula | subtotal * (100 - descuento_pct) / 100 | — | — | computed with the clean row |
| estado | Category | relation C | 3 values (Abierta, Aceptada, Vencida) | — | — |  |
| fecha_vigencia | Date | relation C | 2025-12-10 – 2027-01-24 | — | — |  |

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

- Reports and dashboards: 4 category columns and 2 date columns.

### Warnings

No warnings.

### How to reproduce it exactly

```
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint fa05…aa02
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

Segmento → descuento: Gobierno, Corporativo y Pyme tienen su rango. Fecha → vigencia y estado: la vigencia vence de 15 a 45 días después; una cotización «Abierta» sigue vigente y una «Vencida» ya venció.

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
