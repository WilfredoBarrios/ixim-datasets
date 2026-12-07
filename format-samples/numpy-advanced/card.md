# Blueprint card: Conjunto con fechas y valores faltantes

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

✓ Perfect

No noise and no error scenarios.

“Intentional errors” switch: on, nothing to apply. To add errors, use the “Intentional errors” tab of the right-hand panel.

Rules that always hold in this blueprint:

- in Conjunto con fechas y valores faltantes, “fecha_primer_pago” is never earlier than “fecha_alta”

### Identity

- **Format:** NPY/NPZ
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 2026 🔒 locked
- **Data locale:** es_MX
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** b763…c69a  ⚠ The saved copy is out of date; it is updated on save
- **Author · saved:** Wil Barrios — Coding5s · 2026-11-24

### In numbers

- **table:** 1
- **rows in total:** 1 000
- **columns:** 19
- **foreign keys:** 0
- **relations:** 6
- **messenger pairs:** 0

### Map (foreign key: child → parent)

- Conjunto con fechas y valores faltantes · 1 000 rows · 19 col.

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### A single table

A flat file: 1 000 rows · 19 columns, with no levels or keys.

### Field relations (6)

- A · plan → mensualidad, limite_datos_gb, abandono (category → float · by group · 3 groups)
- B · fecha_alta → antiguedad_meses, fecha_primer_pago (date → integer · by group · 25 groups)
- C · region → nivel_riesgo (category → integer · by group · 3 groups)

### Messengers (0 pairs)

No messengers.

## Columns

### Table · Conjunto con fechas y valores faltantes

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| antiguedad_meses | Integer | relation B | — | — | — |  |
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
| fecha_alta | Date | relation B | 2023-10-26 – 2025-10-26 | — | — |  |
| fecha_primer_pago | Date | relation B | 2023-08-13 – 2026-11-25 | — | — |  |
| region | Category | relation C | 3 values (Norte, Centro, Sur) | — | — | auxiliary: not written to the file |
| nivel_riesgo | Integer | relation C | — | — | — |  |
| uso_app_horas | Decimal | random | — | — | — |  |
| satisfaccion | Decimal | random | — | — | — |  |
| edad | Integer | random | — | — | — |  |
| genero | Category | random | 2 values (Femenino, Masculino) | — | — | auxiliary: not written to the file |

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

- Reports and dashboards: 3 category columns and 2 date columns.

### Warnings

No warnings.

### How to reproduce it exactly

```
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint b763…c69a
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

Fechas como datetime64: la antigüedad en meses sale de la fecha de alta, y el primer pago es de 30 a 60 días después. Valores perdidos (NaN) en el uso de la app y la satisfacción (3 %).

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
