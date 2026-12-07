# Blueprint card: Mensajes B2B contra esquema

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

⚠ With intentional errors · switch on

- Scenario · Mensajes B2B contra esquema: Broken markup (malformed XML), 1%
- Scenario · contacto: Missing root element, 2%
- Scenario · Mensajes B2B contra esquema: Extra element, 1%
- Scenario · factura_id: Duplicate record key, 2%

turn it off to get the perfect dataset from the same blueprint

Rules that always hold in this blueprint:

- in Mensajes B2B contra esquema, “fecha_vencimiento” is never earlier than “fecha_emision”
- values sent down by messengers are those of their parent

### Identity

- **Format:** XML
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 2026 🔒 locked
- **Data locale:** es_MX
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** eeea…5e0d  ✓ matches the copy saved in the .iximx
- **Author · saved:** Wil Barrios — Coding5s · 2026-11-24

### In numbers

- **levels:** 2
- **rows in total:** 1 000
- **columns:** 18
- **foreign keys:** 0
- **relations:** 6
- **messenger pairs:** 2

### Map (foreign key: child → parent)

- Mensajes B2B contra esquema · 1 000 rows · 13 col.
- lineas
- ↑ 1 go up · ↓ 1 go down

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### Levels and messengers

```
Mensajes B2B contra esquema (root · 1 000 records)
├─ factura_id, fecha_emision, cliente, tipo_documento, serie, moneda …
└─ lineas  [list · 1 to 4 per record]   ↑ summary package subtotal_linea · ↓ moneda_factura
    └─ producto, cantidad, precio_unitario, subtotal_linea, moneda_linea, (→ Mensajes B2B contra esquema)
```

### Field relations (6)

- A · tipo_documento → serie (category → category · by group · 3 groups)
- B · estado → motivo_anulacion (category → category · by group · 2 groups)
- C · fecha_emision → fecha_vencimiento (date → date · by group · 1 group)
- D · sexo → contacto (category → name · by value)
- E · producto → cantidad, precio_unitario (category → integer · by group · 4 groups)

### Messengers (2 pairs)

- ↑ subtotal_linea → resumen_lineas (summary package · if there is no data: 0)
- ↓ moneda → moneda_factura (value · if there is no data: empty)

## Columns

### Level · Mensajes B2B contra esquema

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| factura_id | Sequence | random | from 1 | — | — |  |
| fecha_emision | Date | relation C | 2025-11-25 – 2026-11-25 | — | — |  |
| cliente | Category | random | 5 values (Pérez & Hijos S.A., Comercial «El Ñandú», Tech <Labs> Ltda.…) | — | — |  |
| tipo_documento | Category | relation A | 3 values (Factura, Nota de crédito, Nota de débito) | — | — |  |
| serie | Category | relation A | 3 values (F, NC, ND) | — | — |  |
| moneda | Category | random | 3 values (GTQ, USD, EUR) | — | — |  |
| fecha_vencimiento | Date | relation C | 2025-12-10 – 2027-01-24 | — | — |  |
| estado | Category | relation B | 3 values (Emitida, Pagada, Anulada) | — | — |  |
| motivo_anulacion | Category | relation B | 3 values (Error en los datos del cliente, Factura duplicada, Devolución total) | — | — |  |
| contacto | Name | relation D | — | — | — |  |
| sexo | Category | relation D | 2 values (Femenino, Masculino) | — | — | auxiliary: not written to the file |
| total | Text | formula · messenger | [resumen_lineas.suma] | — | — | computed with the clean row |
| promedio_linea | Text | formula · messenger | [resumen_lineas.promedio] | — | — | computed with the clean row |

### Level · lineas

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| producto | Category | random | 4 values (Licencia de software, Soporte técnico (hora), Computadora portátil…) | — | — |  |
| cantidad | Integer | random | — | — | — |  |
| precio_unitario | Decimal | random | — | — | — |  |
| subtotal_linea | Text | formula | cantidad * precio_unitario | — | — | computed with the clean row |
| moneda_linea | Text | formula | moneda_factura | — | — | computed with the clean row |
| (→ Mensajes B2B contra esquema) | summary package | messenger ↑ | subtotal_linea → resumen_lineas | — | — |  |

## Intentional errors

### State

Intentional errors: on

Off, the same blueprint generates the perfect dataset (byte-identical to turning off each error by hand). Nothing is deleted.

- 4 scenarios in the records: They break the structure: orphan keys, duplicate, blank or malformed rows.
- 0 fields with noise: They dirty a cell's content: out of range, invalid format, empties…
- ≈ 5.9% of rows affected: Estimated from the blueprint's percentages: about 59 of 1 000 rows have at least one error.

### Detail

| Family | Where | What it does | How much | Impact (estimated) | When used |
|---|---|---|---|---|---|
| Scenario | Mensajes B2B contra esquema | Broken markup (malformed XML) | 1 % | ≈ 10 of 1 000 | A strict reader will reject those rows: on purpose. |
| Scenario | contacto | Missing root element | 2 % | ≈ 20 of 1 000 | A strict reader will reject those rows: on purpose. |
| Scenario | Mensajes B2B contra esquema | Extra element | 1 % | ≈ 10 of 1 000 | A strict reader will reject those rows: on purpose. |
| Scenario | factura_id | Duplicate record key | 2 % | ≈ 20 of 1 000 | A strict reader will reject those rows: on purpose. |

## Uses and warnings

### What it is for (based on what the blueprint has)

- Teaching JOINs and aggregations: totals that match their detail thanks to messengers.
- Testing data cleaning: intentional errors with their exact percentage.
- Reports and dashboards: 8 category columns and 2 date columns.

### Warnings

No warnings.

### How to reproduce it exactly

```
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint eeea…5e0d
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

Paquete resumen (campo mensajero): los subtotales de línea suben a la factura; su suma es el total y su promedio, el promedio por línea. La moneda baja a cada línea. Líneas: el producto decide cantidad y precio; el subtotal de la línea se calcula.

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
