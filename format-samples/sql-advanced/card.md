# Blueprint card: Esquema listo para migrar

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

✓ Perfect

No noise and no error scenarios. Totals are computed with messengers and match their detail.

“Intentional errors” switch: on, nothing to apply. To add errors, use the “Intentional errors” tab of the right-hand panel.

Rules that always hold in this blueprint:

- every foreign key points to a parent that exists
- every total computed with messengers matches its detail
- in pedidos, “fecha_entrega_estimada” is never earlier than “fecha_pedido”
- values sent down by messengers are those of their parent

### Identity

- **Format:** SQL · PostgreSQL
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 2026 🔒 locked
- **Data locale:** es_MX
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** bd8b…606e  ✓ matches the copy saved in the .iximx
- **Author · saved:** Wil Barrios — Coding5s · 2026-11-24

### In numbers

- **tables:** 3
- **rows in total:** 850
- **columns:** 20
- **foreign keys:** 2
- **relations:** 5
- **messenger pairs:** 2

### Map (foreign key: child → parent)

- clientes · 200 rows · 6 col.
- productos · 50 rows · 4 col.
- pedidos · 600 rows · 11 col.
- pedidos.cliente_id → clientes
- pedidos.producto_id → productos
- ↑ 1 go up · ↓ 1 go down

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### Tables, keys and messengers

- clientes · 200 rows · 6 col.
- productos · 50 rows · 4 col.
- pedidos · 600 rows · 11 col.
- pedidos.cliente_id → clientes
- pedidos.producto_id → productos
- ↑ 1 go up · ↓ 1 go down

### Field relations (5)

- A · clientes.sexo → nombre (category → name · by value)
- A · productos.nombre_producto → categoria, precio (category → category · by group · 5 groups)
- A · pedidos.fecha_pedido → fecha_entrega_estimada, estado (date → date · by group · 3 groups)

### Messengers (2 pairs)

- ↓ productos.precio → pedidos.precio_lista (value · if there is no data: empty)
- ↑ pedidos.total → clientes.compras (sum · if there is no data: 0)

## Columns

### Table · clientes

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| cliente_id | Sequence | primary key | from 1 | — | — |  |
| nombre | Name | relation A | — | — | — |  |
| sexo | Category | relation A | 2 values (Femenino, Masculino) | — | — |  |
| ciudad | Category | random | 6 values (Ciudad de México, Guadalajara, Monterrey…) | — | — |  |
| fecha_alta | Date | random | 2021-11-26 – 2025-10-25 | — | — |  |
| total_compras | Text | formula · messenger | [compras] | — | — | computed with the clean row |

### Table · productos

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| producto_id | Sequence | primary key | from 1 | — | — |  |
| nombre_producto | Category | relation A | 5 values (Laptop, Monitor, Teclado…) | — | — |  |
| categoria | Category | relation A | 3 values (Cómputo, Periféricos, Muebles) | — | — |  |
| precio | Decimal | relation A | — | — | — |  |

### Table · pedidos

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| pedido_id | Sequence | primary key | from 1001 | — | — |  |
| cliente_id | Sequence | key → clientes | → clientes (200 rows) | — | — |  |
| producto_id | Sequence | key → productos | → productos (50 rows) | — | — |  |
| fecha_pedido | Date | relation A | 2025-11-25 – 2026-11-25 | — | — |  |
| fecha_entrega_estimada | Date | relation A | 2025-11-25 – 2026-12-15 | — | — |  |
| estado | Category | relation A | 4 values (Pendiente, Enviado, Entregado…) | — | — |  |
| cantidad | Integer | random | — | — | — |  |
| precio_unitario | Text | formula · messenger | [precio_lista] | — | — | computed with the clean row |
| descuento_pct | Integer | random | — | — | — |  |
| total | Text | formula | cantidad * precio_unitario * (100 - descuento_pct) / 100 | — | — | computed with the clean row |
| (→ clientes) | sum | messenger ↑ | total → compras | — | — |  |

## Intentional errors

### State

Intentional errors: on

Off, the same blueprint generates the perfect dataset (byte-identical to turning off each error by hand). Nothing is deleted.

- 0 scenarios in the records: They break the structure: orphan keys, duplicate, blank or malformed rows.
- 0 fields with noise: They dirty a cell's content: out of range, invalid format, empties…
- ≈ 0% of rows affected: Estimated from the blueprint's percentages: about 0 of 850 rows have at least one error.

### Detail

This blueprint has no intentional errors configured.

## Uses and warnings

### What it is for (based on what the blueprint has)

- Database integrity tests: 2 foreign keys.
- Teaching JOINs and aggregations: totals that match their detail thanks to messengers.
- Reports and dashboards: 5 category columns and 3 date columns.

### Warnings

No warnings.

### How to reproduce it exactly

```
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint bd8b…606e
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

Tres tablas con llaves primarias y foráneas: clientes, productos y pedidos; el total de compras de cada cliente sube de sus pedidos con un campo mensajero («total_compras»). Productos: el nombre decide la categoría y el precio.

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
