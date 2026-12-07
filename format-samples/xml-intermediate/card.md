# Blueprint card: Facturas que cuadran

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

✓ Perfect

No noise and no error scenarios. Totals are computed with messengers and match their detail.

“Intentional errors” switch: on, nothing to apply. To add errors, use the “Intentional errors” tab of the right-hand panel.

Rules that always hold in this blueprint:

- every total computed with messengers matches its detail
- in Facturas que cuadran, “fecha_vencimiento” is never earlier than “fecha_emision”
- values sent down by messengers are those of their parent

### Identity

- **Format:** XML
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 2026 🔒 locked
- **Data locale:** es_MX
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** 9341…3cad  ✓ matches the copy saved in the .iximx
- **Author · saved:** Wil Barrios — Coding5s · 2026-11-24

### In numbers

- **levels:** 2
- **rows in total:** 1 000
- **columns:** 18
- **foreign keys:** 0
- **relations:** 6
- **messenger pairs:** 2

### Map (foreign key: child → parent)

- Facturas que cuadran · 1 000 rows · 13 col.
- lineas
- ↑ 1 go up · ↓ 1 go down

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### Levels and messengers

```
Facturas que cuadran (root · 1 000 records)
├─ factura_id, fecha_emision, cliente, tipo_documento, serie, moneda …
└─ lineas  [list · 1 to 4 per record]   ↑ sum subtotal_linea · ↓ moneda_factura
    └─ producto, cantidad, precio_unitario, subtotal_linea, moneda_linea, (→ Facturas que cuadran)
```

### Field relations (6)

- A · tipo_documento → serie (category → category · by group · 3 groups)
- B · moneda → impuesto_pct (category → integer · by group · 3 groups)
- C · estado → motivo_anulacion (category → category · by group · 2 groups)
- D · fecha_emision → fecha_vencimiento (date → date · by group · 1 group)
- E · producto → cantidad, precio_unitario (category → integer · by group · 4 groups)

### Messengers (2 pairs)

- ↑ subtotal_linea → suma_lineas (sum · if there is no data: 0)
- ↓ moneda → moneda_factura (value · if there is no data: empty)

## Columns

### Level · Facturas que cuadran

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| factura_id | Sequence | random | from 1 | — | — |  |
| fecha_emision | Date | relation D | 2025-11-25 – 2026-11-25 | — | — |  |
| cliente | Category | random | 5 values (Pérez & Hijos S.A., Comercial «El Ñandú», Tech <Labs> Ltda.…) | — | — |  |
| tipo_documento | Category | relation A | 3 values (Factura, Nota de crédito, Nota de débito) | — | — |  |
| serie | Category | relation A | 3 values (F, NC, ND) | — | — |  |
| moneda | Category | relation B | 3 values (GTQ, USD, EUR) | — | — |  |
| subtotal | Decimal | formula | suma_lineas | — | — | computed with the clean row |
| impuesto_pct | Integer | relation B | — | — | — |  |
| impuesto | Text | formula | subtotal * impuesto_pct / 100 | — | — | computed with the clean row |
| total | Text | formula | subtotal + impuesto | — | — | computed with the clean row |
| estado | Category | relation C | 3 values (Emitida, Pagada, Anulada) | — | — |  |
| motivo_anulacion | Category | relation C | 3 values (Error en los datos del cliente, Factura duplicada, Devolución total) | — | — |  |
| fecha_vencimiento | Date | relation D | 2025-12-10 – 2027-01-24 | — | — |  |

### Level · lineas

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| producto | Category | random | 4 values (Licencia de software, Soporte técnico (hora), Computadora portátil…) | — | — |  |
| cantidad | Integer | random | — | — | — |  |
| precio_unitario | Decimal | random | — | — | — |  |
| subtotal_linea | Text | formula | cantidad * precio_unitario | — | — | computed with the clean row |
| moneda_linea | Text | formula | moneda_factura | — | — | computed with the clean row |
| (→ Facturas que cuadran) | sum | messenger ↑ | subtotal_linea → suma_lineas | — | — |  |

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
- Reports and dashboards: 7 category columns and 2 date columns.

### Warnings

No warnings.

### How to reproduce it exactly

```
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint 9341…3cad
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

Líneas de detalle (1 a 4): el producto decide cantidad y precio. Campos mensajeros: el subtotal suma las líneas y la moneda de la factura baja a cada línea; impuesto y total se calculan. Moneda → impuesto: 12 % en moneda local; 0 % en divisa (exportación).

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
