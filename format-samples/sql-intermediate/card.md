# Blueprint card: Dos tablas con llave foránea

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

✓ Perfect

No noise and no error scenarios.

“Intentional errors” switch: on, nothing to apply. To add errors, use the “Intentional errors” tab of the right-hand panel.

Rules that always hold in this blueprint:

- every foreign key points to a parent that exists
- in pedidos, “fecha_entrega_estimada” is never earlier than “fecha_pedido”
- values sent down by messengers are those of their parent

### Identity

- **Format:** SQL · PostgreSQL
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 2026 🔒 locked
- **Data locale:** es_MX
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** b150…76ff  ✓ matches the copy saved in the .iximx
- **Author · saved:** Wil Barrios — Coding5s · 2026-11-24

### In numbers

- **tables:** 2
- **rows in total:** 800
- **columns:** 16
- **foreign keys:** 1
- **relations:** 4
- **messenger pairs:** 1

### Map (foreign key: child → parent)

- clientes · 200 rows · 6 col.
- pedidos · 600 rows · 10 col.
- pedidos.cliente_id → clientes
- ↑ 0 go up · ↓ 1 go down

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### Tables, keys and messengers

- clientes · 200 rows · 6 col.
- pedidos · 600 rows · 10 col.
- pedidos.cliente_id → clientes
- ↑ 0 go up · ↓ 1 go down

### Field relations (4)

- A · clientes.sexo → nombre, correo (category → name · by value)
- A · pedidos.fecha_pedido → fecha_entrega_estimada, estado (date → date · by group · 3 groups)

### Messengers (1 pairs)

- ↓ clientes.ciudad → pedidos.ciudad_cliente (value · if there is no data: empty)

## Columns

### Table · clientes

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| cliente_id | Sequence | primary key | from 1 | — | — |  |
| nombre | Name | relation A | — | — | — |  |
| sexo | Category | relation A | 2 values (Femenino, Masculino) | — | — |  |
| correo | Email | relation A | — | — | — |  |
| ciudad | Category | random | 6 values (Ciudad de México, Guadalajara, Monterrey…) | — | — |  |
| fecha_alta | Date | random | 2021-11-26 – 2025-10-25 | — | — |  |

### Table · pedidos

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| pedido_id | Sequence | primary key | from 1001 | — | — |  |
| cliente_id | Sequence | key → clientes | → clientes (200 rows) | — | — |  |
| fecha_pedido | Date | relation A | 2025-11-25 – 2026-11-25 | — | — |  |
| fecha_entrega_estimada | Date | relation A | 2025-11-25 – 2026-12-15 | — | — |  |
| estado | Category | relation A | 4 values (Pendiente, Enviado, Entregado…) | — | — |  |
| cantidad | Integer | random | — | — | — |  |
| precio_unitario | Decimal | random | — | — | — |  |
| descuento_pct | Integer | random | — | — | — |  |
| total | Text | formula | cantidad * precio_unitario * (100 - descuento_pct) / 100 | — | — | computed with the clean row |
| ciudad_envio | Text | formula · messenger | [ciudad_cliente] | — | — | computed with the clean row |

## Intentional errors

### State

Intentional errors: on

Off, the same blueprint generates the perfect dataset (byte-identical to turning off each error by hand). Nothing is deleted.

- 0 scenarios in the records: They break the structure: orphan keys, duplicate, blank or malformed rows.
- 0 fields with noise: They dirty a cell's content: out of range, invalid format, empties…
- ≈ 0% of rows affected: Estimated from the blueprint's percentages: about 0 of 800 rows have at least one error.

### Detail

This blueprint has no intentional errors configured.

## Uses and warnings

### What it is for (based on what the blueprint has)

- Database integrity tests: 1 foreign keys.
- Teaching JOINs and aggregations: totals that match their detail thanks to messengers.
- Reports and dashboards: 3 category columns and 3 date columns.

### Warnings

No warnings.

### How to reproduce it exactly

```
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint b150…76ff
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

Llave foránea que siempre apunta a un cliente que existe. La fecha del pedido decide la entrega estimada y el estado; el alta del cliente es anterior a todos los pedidos.

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
