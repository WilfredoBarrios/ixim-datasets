# Blueprint card: Pedidos con totales

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

✓ Perfect

No noise and no error scenarios. Totals are computed with messengers and match their detail.

“Intentional errors” switch: on, nothing to apply. To add errors, use the “Intentional errors” tab of the right-hand panel.

Rules that always hold in this blueprint:

- every total computed with messengers matches its detail
- values sent down by messengers are those of their parent

### Identity

- **Format:** JSON
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 2026 🔒 locked
- **Data locale:** es_MX
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** 7396…b624  ✓ matches the copy saved in the .iximx
- **Author · saved:** Wil Barrios — Coding5s · 2026-11-24

### In numbers

- **levels:** 2
- **rows in total:** 1 000
- **columns:** 14
- **foreign keys:** 0
- **relations:** 3
- **messenger pairs:** 3

### Map (foreign key: child → parent)

- Pedidos con totales · 1 000 rows · 9 col.
- lineas
- ↑ 2 go up · ↓ 1 go down

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### Levels and messengers

```
Pedidos con totales (root · 1 000 records)
├─ pedido_id, fecha_pedido, sexo, cliente, segmento, subtotal …
└─ lineas  [list · 1 to 5 per record]   ↑ sum importe · ↑ count records · ↓ segmento_cliente
    └─ producto, cantidad, precio_unitario, descuento_pct, importe, (→ Pedidos con totales) …
```

### Field relations (3)

- A · sexo → cliente (category → name · by value)
- B · producto → cantidad, precio_unitario (category → integer · by group · 2 groups)

### Messengers (3 pairs)

- ↑ importe → subtotal_lineas (sum · if there is no data: 0)
- ↑ lineas → num_lineas (count records · if there is no data: 0)
- ↓ segmento → segmento_cliente (value · if there is no data: empty)

## Columns

### Level · Pedidos con totales

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| pedido_id | Sequence | random | from 1001 | — | — |  |
| fecha_pedido | Date | random | 2025-11-25 – 2026-11-25 | — | — |  |
| sexo | Category | relation A | 2 values (Femenino, Masculino) | — | — | auxiliary: not written to the file |
| cliente | Name | relation A | — | — | — |  |
| segmento | Category | random | 3 values (Estándar, Premium, Empresa) | — | — |  |
| subtotal | Text | formula | subtotal_lineas | — | — | computed with the clean row |
| impuesto | Text | formula | ROUND(subtotal * 0.16, 2) | — | — | computed with the clean row |
| total | Text | formula | subtotal + impuesto | — | — | computed with the clean row |
| articulos | Integer | formula | num_lineas | — | — | computed with the clean row |

### Level · lineas

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| producto | Category | random | 5 values (Teclado, Ratón, Monitor…) | — | — |  |
| cantidad | Integer | random | — | — | — |  |
| precio_unitario | Integer | random | — | — | — |  |
| descuento_pct | Integer | formula | IF(segmento_cliente == "Empresa", 15, IF(segmento_cliente == "Premium", 10, 0)) | — | — | computed with the clean row |
| importe | Text | formula | cantidad * precio_unitario * (100 - descuento_pct) / 100 | — | — | computed with the clean row |
| (→ Pedidos con totales) | sum | messenger ↑ | importe → subtotal_lineas | — | — |  |
| (→ Pedidos con totales) | count records | messenger ↑ | num_lineas | — | — |  |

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

- Teaching JOINs and aggregations: totals that match their detail thanks to messengers.
- Reports and dashboards: 3 category columns and 1 date columns.

### Warnings

No warnings.

### How to reproduce it exactly

```
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint 7396…b624
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

Dos niveles: el pedido y sus líneas (de 1 a 5); el producto decide la cantidad y el precio de lista. Campos mensajeros que suben: el subtotal suma los importes de las líneas y «articulos» cuenta las líneas.

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
