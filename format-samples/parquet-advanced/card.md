# Blueprint card: Lote con ruido para entrenar y limpiar

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

⚠ With intentional errors · switch on

- Noise · edad_cliente: Null values, Out of range, 4%
- Noise · puntuacion: Null values, 3%

turn it off to get the perfect dataset from the same blueprint

Rules that always hold in this blueprint:

No fixed rules: the blueprint has no keys, messengers or chained dates.

### Identity

- **Format:** Parquet
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 2026 🔒 locked
- **Data locale:** es_MX
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** c3bd…a86e  ✓ matches the copy saved in the .iximx
- **Author · saved:** Wil Barrios — Coding5s · 2026-11-24

### In numbers

- **table:** 1
- **rows in total:** 1 000
- **columns:** 19
- **foreign keys:** 0
- **relations:** 7
- **messenger pairs:** 0

### Map (foreign key: child → parent)

- Lote con ruido para entrenar y limpiar · 1 000 rows · 19 col.

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### A single table

A flat file: 1 000 rows · 19 columns, with no levels or keys.

### Field relations (7)

- A · producto → unidades, precio_unitario (category → integer · by group · 5 groups)
- B · promocion → descuento_pct (category → integer · by group · 3 groups)
- C · tienda → canal, vendedor (category → category · by group · 4 groups)
- D · ciudad → region (category → category · by group · 6 groups)
- E · devuelto → motivo_devolucion (boolean → category · by value)

### Messengers (0 pairs)

No messengers.

## Columns

### Table · Lote con ruido para entrenar y limpiar

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| venta_id | Sequence | random | from 1 | — | — |  |
| fecha_venta | Date | random | 2025-11-25 – 2026-11-25 | — | — |  |
| tienda | Category | relation C | 4 values (Tienda Ciudad de México, Tienda Guadalajara, Tienda Monterrey…) | — | — |  |
| producto | Category | relation A | 5 values (Audífonos, Cafetera, Mochila…) | — | — |  |
| unidades | Integer | relation A | — | — | — |  |
| precio_unitario | Decimal | relation A | — | — | — |  |
| promocion | Category | relation B | 3 values (Ninguna, Temporada, Liquidación) | — | — |  |
| descuento_pct | Integer | relation B | — | — | — |  |
| total | Text | formula | unidades * precio_unitario * (100 - descuento_pct) / 100 | — | — | computed with the clean row |
| canal | Category | relation C | 2 values (Tienda física, En línea) | — | — |  |
| vendedor | Name | relation C | — | — | — |  |
| hora_venta | Time | random | — | — | — |  |
| ciudad | Category | relation D | 6 values (Ciudad de México, Guadalajara, Monterrey…) | — | — |  |
| region | Category | relation D | 6 values (Ciudad de México, Jalisco, Nuevo León…) | — | — |  |
| cliente_id | UUID | random | — | — | — |  |
| edad_cliente | Integer | noise 4% | — | — | — | 4% Null values, Out of range on purpose |
| puntuacion | Decimal | noise 3% | — | — | — | 3% Null values on purpose |
| devuelto | Boolean | relation E | 50% true | — | — |  |
| motivo_devolucion | Category | relation E | 3 values (Producto defectuoso, No era lo esperado, Llegó tarde) | — | — |  |

## Intentional errors

### State

Intentional errors: on

Off, the same blueprint generates the perfect dataset (byte-identical to turning off each error by hand). Nothing is deleted.

- 0 scenarios in the records: They break the structure: orphan keys, duplicate, blank or malformed rows.
- 2 fields with noise: They dirty a cell's content: out of range, invalid format, empties…
- ≈ 6.9% of rows affected: Estimated from the blueprint's percentages: about 69 of 1 000 rows have at least one error.

### Detail

| Family | Where | What it does | How much | Impact (estimated) | When used |
|---|---|---|---|---|---|
| Noise | edad_cliente | Null values, Out of range | 4 % | ≈ 40 of 1 000 | Formulas and messengers use the clean value. |
| Noise | puntuacion | Null values | 3 % | ≈ 30 of 1 000 | Formulas and messengers use the clean value. |

## Uses and warnings

### What it is for (based on what the blueprint has)

- Testing data cleaning: intentional errors with their exact percentage.
- Reports and dashboards: 7 category columns and 1 date columns.

### Warnings

- ⚠ Formulas are computed with the clean row: a noisy value does not change the total.

### How to reproduce it exactly

```
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint c3bd…a86e
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

Ruido controlado con semilla fija: edades vacías o atípicas (4 %) y puntuaciones vacías (3 %). Devuelto → motivo de devolución: solo las ventas devueltas lo traen.

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
