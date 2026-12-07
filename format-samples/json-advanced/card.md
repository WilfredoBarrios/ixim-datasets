# Blueprint card: Cliente con pedidos y líneas

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

⚠ With intentional errors · switch on

- Scenario · Cliente con pedidos y líneas: Broken JSON syntax, 1%
- Scenario · segmento: Inconsistent value type across records, 2%
- Scenario · Cliente con pedidos y líneas: Missing/extra key in some records, 2%
- Scenario · cliente_id: Duplicate objects by key field, 2%

turn it off to get the perfect dataset from the same blueprint

Rules that always hold in this blueprint:

- every total computed with messengers matches its detail
- in Cliente con pedidos y líneas, “fecha_entrega_estimada” is never earlier than “fecha_pedido”

### Identity

- **Format:** JSON
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 2026 🔒 locked
- **Data locale:** es_MX
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** 9595…621a  ✓ matches the copy saved in the .iximx
- **Author · saved:** Wil Barrios — Coding5s · 2026-11-24

### In numbers

- **levels:** 3
- **rows in total:** 1 000
- **columns:** 17
- **foreign keys:** 0
- **relations:** 7
- **messenger pairs:** 2

### Map (foreign key: child → parent)

- Cliente con pedidos y líneas · 1 000 rows · 7 col.
- pedidos
- lineas
- ↑ 2 go up · ↓ 0 go down

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### Levels and messengers

```
Cliente con pedidos y líneas (root · 1 000 records)
├─ cliente_id, sexo, cliente, correo, segmento, fecha_alta …
└─ pedidos  [list · 1 to 3 per record]   ↑ sum suma_lineas
    ├─ pedido_id, fecha_pedido, fecha_entrega_estimada, estado, calificacion, total_pedido …
    └─ lineas  [list · 1 to 5 per record]   ↑ sum importe
        └─ producto, cantidad, precio_unitario, importe, (→ pedidos)
```

### Field relations (7)

- A · sexo → cliente, correo (category → name · by value)
- B · fecha_pedido → fecha_entrega_estimada, estado, calificacion (date → date · by group · 3 groups)
- C · producto → cantidad, precio_unitario (category → integer · by group · 2 groups)

### Messengers (2 pairs)

- ↑ importe → suma_lineas (sum · if there is no data: 0)
- ↑ suma_lineas → gasto_cliente (sum · if there is no data: 0)

## Columns

### Level · Cliente con pedidos y líneas

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| cliente_id | UUID | random | — | — | — |  |
| sexo | Category | relation A | 2 values (Femenino, Masculino) | — | — | auxiliary: not written to the file |
| cliente | Name | relation A | — | — | — |  |
| correo | Email | relation A | — | — | — |  |
| segmento | Category | random | 3 values (Estándar, Premium, Empresa) | — | — |  |
| fecha_alta | Date | random | 2023-11-26 – 2025-10-25 | — | — |  |
| total_compras | Text | formula | gasto_cliente | — | — | computed with the clean row |

### Level · pedidos

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| pedido_id | Sequence | random | from 1001 | — | — |  |
| fecha_pedido | Date | random | 2025-11-25 – 2026-11-25 | — | — |  |
| fecha_entrega_estimada | Date | random | 2025-11-25 – 2026-12-15 | — | — |  |
| estado | Category | random | 4 values (Pendiente, Enviado, Entregado…) | — | — |  |
| calificacion | Integer | random | — | — | — |  |
| total_pedido | Text | formula | suma_lineas | — | — | computed with the clean row |
| (→ Cliente con pedidos y líneas) | sum | messenger ↑ | suma_lineas → gasto_cliente | — | — |  |

### Level · lineas

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| producto | Category | random | 5 values (Teclado, Ratón, Monitor…) | — | — |  |
| cantidad | Integer | random | — | — | — |  |
| precio_unitario | Integer | random | — | — | — |  |
| importe | Text | formula | cantidad * precio_unitario | — | — | computed with the clean row |
| (→ pedidos) | sum | messenger ↑ | importe → suma_lineas | — | — |  |

## Intentional errors

### State

Intentional errors: on

Off, the same blueprint generates the perfect dataset (byte-identical to turning off each error by hand). Nothing is deleted.

- 4 scenarios in the records: They break the structure: orphan keys, duplicate, blank or malformed rows.
- 0 fields with noise: They dirty a cell's content: out of range, invalid format, empties…
- ≈ 6.8% of rows affected: Estimated from the blueprint's percentages: about 68 of 1 000 rows have at least one error.

### Detail

| Family | Where | What it does | How much | Impact (estimated) | When used |
|---|---|---|---|---|---|
| Scenario | Cliente con pedidos y líneas | Broken JSON syntax | 1 % | ≈ 10 of 1 000 | A strict reader will reject those rows: on purpose. |
| Scenario | segmento | Inconsistent value type across records | 2 % | ≈ 20 of 1 000 | A strict reader will reject those rows: on purpose. |
| Scenario | Cliente con pedidos y líneas | Missing/extra key in some records | 2 % | ≈ 20 of 1 000 | A strict reader will reject those rows: on purpose. |
| Scenario | cliente_id | Duplicate objects by key field | 2 % | ≈ 20 of 1 000 | A strict reader will reject those rows: on purpose. |

## Uses and warnings

### What it is for (based on what the blueprint has)

- Teaching JOINs and aggregations: totals that match their detail thanks to messengers.
- Testing data cleaning: intentional errors with their exact percentage.
- Reports and dashboards: 4 category columns and 3 date columns.

### Warnings

No warnings.

### How to reproduce it exactly

```
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint 9595…621a
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

Cadena de campos mensajeros: el importe de las líneas sube al total de cada pedido, y el total de los pedidos sube a lo gastado por el cliente. Escenarios de error de JSON: sintaxis rota (1 %), tipo inconsistente (2 %), elementos que faltan o sobran (2 %) y duplicados por cliente_id (2 %).

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
