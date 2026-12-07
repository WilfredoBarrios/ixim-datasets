# Blueprint card: Pedidos que cuadran

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

✓ Perfect

No noise and no error scenarios.

“Intentional errors” switch: on, nothing to apply. To add errors, use the “Intentional errors” tab of the right-hand panel.

Rules that always hold in this blueprint:

- in Pedidos que cuadran, “fecha_entrega_estimada” is never earlier than “fecha_pedido”

### Identity

- **Format:** CSV
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 2026 🔒 locked
- **Data locale:** es_MX
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** ff8c…7452  ✓ matches the copy saved in the .iximx
- **Author · saved:** Wil Barrios — Coding5s · 2026-11-24

### In numbers

- **table:** 1
- **rows in total:** 1 000
- **columns:** 16
- **foreign keys:** 0
- **relations:** 9
- **messenger pairs:** 0

### Map (foreign key: child → parent)

- Pedidos que cuadran · 1 000 rows · 16 col.

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### A single table

A flat file: 1 000 rows · 16 columns, with no levels or keys.

### Field relations (9)

- A · producto → cantidad, precio_unitario (category → integer · by group · 2 groups)
- B · segmento → descuento_pct, envio_gratis, metodo_pago (category → integer · by group · 3 groups)
- C · fecha_pedido → fecha_entrega_estimada, estado, calificacion (date → date · by group · 3 groups)
- D · sexo → cliente (category → name · by value)

### Messengers (0 pairs)

No messengers.

## Columns

### Table · Pedidos que cuadran

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| pedido_id | Sequence | random | from 101 | — | — |  |
| fecha_pedido | Date | relation C | 2025-11-25 – 2026-11-25 | — | — |  |
| sexo | Category | relation D | 2 values (Femenino, Masculino) | — | — |  |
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

- Reports and dashboards: 5 category columns and 2 date columns.

### Warnings

No warnings.

### How to reproduce it exactly

```
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint ff8c…7452
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

Producto → cantidad y precio: cada producto tiene su rango real. Segmento → descuento, envío gratis y método de pago: «Empresa» solo paga por transferencia.

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
