# Blueprint card: Factura con líneas de detalle y totales

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

✓ Perfect

No noise and no error scenarios. Totals are computed with messengers and match their detail.

“Intentional errors” switch: on, nothing to apply. To add errors, use the “Intentional errors” tab of the right-hand panel.

Rules that always hold in this blueprint:

- in Factura con líneas de detalle y totales, “fecha_vencimiento” is never earlier than “fecha_emision”
- values sent down by messengers are those of their parent

### Identity

- **Format:** PDF Form
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 2026 🔒 locked
- **Data locale:** es_MX
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** 1165…37f6  ✓ matches the copy saved in the .iximx
- **Author · saved:** Wil Barrios — Coding5s · not saved yet

### In numbers

- **levels:** 2
- **rows in total:** 50
- **columns:** 19
- **foreign keys:** 0
- **relations:** 8
- **messenger pairs:** 2

### Map (foreign key: child → parent)

- Factura con líneas de detalle y totales · 50 rows · 14 col.
- lineas
- ↑ 1 go up · ↓ 1 go down

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### Levels and messengers

```
Factura con líneas de detalle y totales (root · 50 records)
├─ numero_factura, fecha_emision, fecha_vencimiento, forma_pago, cliente, nit …
└─ lineas  [list · 1 to 8 per record]   ↑ summary package subtotal_linea · ↓ descuento_doc
    └─ descripcion, cantidad, precio_unitario, descuento_pct, subtotal_linea, (→ Factura con líneas de detalle y totales)
```

### Field relations (8)

- A · fecha_emision → fecha_vencimiento (date → date · by group · 1 group)
- B · sexo → contacto (category → category · by group · 2 groups)
- C · cliente → direccion, nit, telefono, correo (category → category · by group · 10 groups)
- D · descripcion → precio_unitario, cantidad (category → float · by group · 24 groups)

### Messengers (2 pairs)

- ↑ subtotal_linea → resumen_lineas (summary package · if there is no data: 0)
- ↓ descuento_cliente → descuento_doc (value · if there is no data: empty)

## Columns

### Level · Factura con líneas de detalle y totales

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| numero_factura | Sequence | random | from 101 | — | — |  |
| fecha_emision | Date | relation A | 2025-11-25 – 2026-11-25 | — | — |  |
| fecha_vencimiento | Date | relation A | 2025-11-25 – 2027-01-24 | — | — |  |
| forma_pago | Category | random | 3 values (Transferencia, Cheque, Depósito) | — | — |  |
| cliente | Category | relation C | 10 values (Distribuidora Cumbre, S.A., Constructora Los Álamos, S.A., Agroexportadora del Valle, S.A.…) | — | — |  |
| nit | Regex | relation C | — | — | — |  |
| direccion | Category | relation C | 6 values (5a Avenida 12-34, Zona 1, Ciudad de Guatemala, Calzada Roosevelt 22-43, Zona 11, Ciudad de Guatemala, 4a Calle 7-15, Zona 3, Quetzaltenango…) | — | — |  |
| sexo | Category | relation B | 2 values (Femenino, Masculino) | — | — | auxiliary: not written to the file |
| contacto | Category | relation B | 40 values (Ana Lucía Méndez, María José Herrera, Gabriela Castillo…) | — | — |  |
| telefono | Regex | relation C | — | — | — |  |
| correo | Regex | relation C | — | — | — |  |
| descuento_cliente | Integer | random | — | — | — | auxiliary: not written to the file |
| subtotal | Text | formula · messenger | [resumen_lineas.suma] | — | — | computed with the clean row |
| promedio_linea | Text | formula · messenger | [resumen_lineas.promedio] | — | — | computed with the clean row |

### Level · lineas

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| descripcion | Category | random | 24 values (Papel bond carta (resma), Papel bond oficio (resma), Cartulina de colores (paquete)…) | — | — |  |
| cantidad | Integer | random | — | — | — |  |
| precio_unitario | Decimal | random | — | — | — |  |
| descuento_pct | Integer | formula | descuento_doc | — | — | computed with the clean row |
| subtotal_linea | Text | formula | cantidad * precio_unitario * (100 - descuento_pct) / 100 | — | — | computed with the clean row |
| (→ Factura con líneas de detalle y totales) | summary package | messenger ↑ | subtotal_linea → resumen_lineas | — | — |  |

## Intentional errors

### State

Intentional errors: on

Off, the same blueprint generates the perfect dataset (byte-identical to turning off each error by hand). Nothing is deleted.

- 0 scenarios in the records: They break the structure: orphan keys, duplicate, blank or malformed rows.
- 0 fields with noise: They dirty a cell's content: out of range, invalid format, empties…
- ≈ 0% of rows affected: Estimated from the blueprint's percentages: about 0 of 50 rows have at least one error.

### Detail

This blueprint has no intentional errors configured.

## Uses and warnings

### What it is for (based on what the blueprint has)

- Teaching JOINs and aggregations: totals that match their detail thanks to messengers.
- Reports and dashboards: 6 category columns and 2 date columns.

### Warnings

No warnings.

### How to reproduce it exactly

```
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint 1165…37f6
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

Región de detalle que se repite por cada línea (de 1 a 8), sin productos repetidos. Cálculos del documento: subtotal = suma de líneas; IVA 12 %; total.

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
