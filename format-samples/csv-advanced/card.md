# Blueprint card: Importador bajo ataque

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

⚠ With intentional errors · switch on

- Scenario · pedido_id: Duplicate rows by key column, 3%
- Scenario · Importador bajo ataque: Malformed row structure, 2%
- Scenario · Importador bajo ataque: Blank rows injected, 1%
- Noise · telefono: Null values, 5%
- Noise · notas: Null values, 30%

turn it off to get the perfect dataset from the same blueprint

Rules that always hold in this blueprint:

- in Importador bajo ataque, “fecha_entrega_estimada” is never earlier than “fecha_pedido”

### Identity

- **Format:** CSV
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 2026 🔒 locked
- **Data locale:** es_MX
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** 136e…5174  ✓ matches the copy saved in the .iximx
- **Author · saved:** Wil Barrios — Coding5s · 2026-11-24

### In numbers

- **table:** 1
- **rows in total:** 1 000
- **columns:** 20
- **foreign keys:** 0
- **relations:** 10
- **messenger pairs:** 0

### Map (foreign key: child → parent)

- Importador bajo ataque · 1 000 rows · 20 col.

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### A single table

A flat file: 1 000 rows · 20 columns, with no levels or keys.

### Field relations (10)

- A · producto → cantidad, precio_unitario (category → integer · by group · 2 groups)
- B · segmento → descuento_pct, envio_gratis, metodo_pago (category → integer · by group · 3 groups)
- C · fecha_pedido → fecha_entrega_estimada, estado, calificacion (date → date · by group · 3 groups)
- D · sexo → cliente, correo (category → name · by value)

### Messengers (0 pairs)

No messengers.

## Columns

### Table · Importador bajo ataque

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| pedido_id | Sequence | random | from 101 | — | — |  |
| fecha_pedido | Date | relation C | 2025-11-25 – 2026-11-25 | — | — |  |
| sexo | Category | relation D | 2 values (Femenino, Masculino) | — | — | auxiliary: not written to the file |
| cliente | Name | relation D | — | — | — |  |
| codigo_postal | Regex | random | — | — | — |  |
| segmento | Category | relation B | 3 values (Estándar, Premium, Empresa) | — | — |  |
| metodo_pago | Category | relation B | 4 values (Crédito, Débito, Efectivo…) | — | — |  |
| envio_gratis | Boolean | relation B | 50% true | — | — |  |
| producto | Category | relation A | 5 values (Teclado, Ratón, Monitor…) | — | — |  |
| cantidad | Integer | relation A | — | — | — |  |
| precio_unitario | Integer | relation A | — | — | — |  |
| total | Text | formula | cantidad * precio_unitario * (100 - descuento_pct) / 100 | — | — | computed with the clean row |
| descuento_pct | Integer | relation B | — | — | — |  |
| estado | Category | relation C | 4 values (Pendiente, Enviado, Entregado…) | — | — |  |
| calificacion | Integer | relation C | — | — | — |  |
| fecha_entrega_estimada | Date | relation C | 2025-11-25 – 2026-12-25 | — | — |  |
| correo | Email | relation D | — | — | — |  |
| telefono | Phone | noise 5% | — | — | — | 5% Null values on purpose |
| canal_venta | Category | random | 4 values (Web, App, Tienda…) | — | — |  |
| notas | Category | noise 30% | 6 values (Entregar en recepción, Llamar antes de entregar, Envolver para regalo…) | — | — | 30% Null values on purpose |

## Intentional errors

### State

Intentional errors: on

Off, the same blueprint generates the perfect dataset (byte-identical to turning off each error by hand). Nothing is deleted.

- 3 scenarios in the records: They break the structure: orphan keys, duplicate, blank or malformed rows.
- 2 fields with noise: They dirty a cell's content: out of range, invalid format, empties…
- ≈ 37.4% of rows affected: Estimated from the blueprint's percentages: about 374 of 1 000 rows have at least one error.

### Detail

| Family | Where | What it does | How much | Impact (estimated) | When used |
|---|---|---|---|---|---|
| Scenario | pedido_id | Duplicate rows by key column | 3 % | ≈ 30 of 1 000 | A strict reader will reject those rows: on purpose. |
| Scenario | Importador bajo ataque | Malformed row structure | 2 % | ≈ 20 of 1 000 | A strict reader will reject those rows: on purpose. |
| Scenario | Importador bajo ataque | Blank rows injected | 1 % | ≈ 10 of 1 000 | A strict reader will reject those rows: on purpose. |
| Noise | telefono | Null values | 5 % | ≈ 50 of 1 000 | Formulas and messengers use the clean value. |
| Noise | notas | Null values | 30 % | ≈ 300 of 1 000 | Formulas and messengers use the clean value. |

## Uses and warnings

### What it is for (based on what the blueprint has)

- Testing data cleaning: intentional errors with their exact percentage.
- Reports and dashboards: 7 category columns and 2 date columns.

### Warnings

- ⚠ Formulas are computed with the clean row: a noisy value does not change the total.
- ⚠ es_MX phone numbers: they have a real shape (there is no official fictional range).

### How to reproduce it exactly

```
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint 136e…5174
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

Escenarios de error: filas duplicadas por pedido_id (3 %), filas mal formadas (2 %) y líneas en blanco (1 %). Ruido controlado: teléfonos vacíos (5 %) y notas vacías (30 %).

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
