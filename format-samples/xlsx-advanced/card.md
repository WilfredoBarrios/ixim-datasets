# Blueprint card: Libro de auditoría de dos hojas

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

⚠ With intentional errors · switch on

- Scenario · Cotizaciones.cotizacion_id: Duplicate rows by key column, 2%
- Scenario · Cotizaciones: Blank rows injected, 1%
- Scenario · Cotizaciones.total: Broken formula references, 1%
- Scenario · Cotizaciones: Hidden rows, 2%

turn it off to get the perfect dataset from the same blueprint

Rules that always hold in this blueprint:

- in Cotizaciones, “fecha_vigencia” is never earlier than “fecha_cotizacion”

### Identity

- **Format:** XLSX
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 2026 🔒 locked
- **Data locale:** es_MX
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** 4808…e179  ✓ matches the copy saved in the .iximx
- **Author · saved:** Wil Barrios — Coding5s · 2026-11-24

### In numbers

- **sheets:** 2
- **rows in total:** 1 200
- **columns:** 20
- **foreign keys:** 0
- **relations:** 7
- **messenger pairs:** 0

### Map (foreign key: child → parent)

- Clientes · 200 rows · 6 col.
- Cotizaciones · 1 000 rows · 14 col.

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### Workbook sheets

- Clientes · 200 rows · 6 col.
- Cotizaciones · 1 000 rows · 14 col.

### Field relations (7)

- A · Clientes.segmento → activo (category → boolean · by group · 3 groups)
- A · Cotizaciones.producto → cantidad, precio_unitario, descuento_pct (category → integer · by group · 5 groups)
- B · Cotizaciones.fecha_cotizacion → fecha_vigencia, estado (date → date · by group · 3 groups)
- C · Cotizaciones.sexo → vendedor (category → name · by value)

### Messengers (0 pairs)

No messengers.

## Columns

### Sheet · Clientes

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| cliente_id | Sequence | random | from 1 | — | — |  |
| empresa | Company | random | — | — | — |  |
| segmento | Category | relation A | 3 values (Gobierno, Corporativo, Pyme) | — | — |  |
| ciudad | Category | random | 6 values (Ciudad de México, Guadalajara, Monterrey…) | — | — |  |
| fecha_alta | Date | random | 2021-11-26 – 2025-10-21 | — | — |  |
| activo | Boolean | relation A | 50% true | — | — |  |

### Sheet · Cotizaciones

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| cotizacion_id | Sequence | random | from 5001 | — | — |  |
| fecha_cotizacion | Date | relation B | 2025-11-25 – 2026-11-25 | — | — |  |
| cliente_id | Integer | random | — | — | — |  |
| sexo | Category | relation C | 2 values (Femenino, Masculino) | — | — | auxiliary: not written to the file |
| vendedor | Name | relation C | — | — | — |  |
| producto | Category | relation A | 5 values (Licencia de usuario, Módulo de inventario, Soporte anual…) | — | — |  |
| cantidad | Integer | relation A | — | — | — |  |
| precio_unitario | Decimal | relation A | — | — | — |  |
| descuento_pct | Integer | relation A | — | — | — |  |
| subtotal | Text | formula | cantidad * precio_unitario | — | — | computed with the clean row |
| total | Text | formula | subtotal * (100 - descuento_pct) / 100 | — | — | computed with the clean row |
| estado | Category | relation B | 3 values (Abierta, Aceptada, Vencida) | — | — |  |
| fecha_vigencia | Date | relation B | 2025-12-10 – 2027-01-24 | — | — |  |
| observaciones | Category | random | 4 values (Precio sujeto a tipo de cambio, Incluye instalación remota, Pago a 30 días…) | — | — |  |

## Intentional errors

### State

Intentional errors: on

Off, the same blueprint generates the perfect dataset (byte-identical to turning off each error by hand). Nothing is deleted.

- 4 scenarios in the records: They break the structure: orphan keys, duplicate, blank or malformed rows.
- 0 fields with noise: They dirty a cell's content: out of range, invalid format, empties…
- ≈ 4.9% of rows affected: Estimated from the blueprint's percentages: about 59 of 1 200 rows have at least one error.

### Detail

| Family | Where | What it does | How much | Impact (estimated) | When used |
|---|---|---|---|---|---|
| Scenario | Cotizaciones.cotizacion_id | Duplicate rows by key column | 2 % | ≈ 20 of 1 000 | A strict reader will reject those rows: on purpose. |
| Scenario | Cotizaciones | Blank rows injected | 1 % | ≈ 10 of 1 000 | A strict reader will reject those rows: on purpose. |
| Scenario | Cotizaciones.total | Broken formula references | 1 % | ≈ 10 of 1 000 | A strict reader will reject those rows: on purpose. |
| Scenario | Cotizaciones | Hidden rows | 2 % | ≈ 20 of 1 000 | A strict reader will reject those rows: on purpose. |

## Uses and warnings

### What it is for (based on what the blueprint has)

- Testing data cleaning: intentional errors with their exact percentage.
- Reports and dashboards: 6 category columns and 3 date columns.

### Warnings

No warnings.

### How to reproduce it exactly

```
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint 4808…e179
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

Dos hojas, «Clientes» y «Cotizaciones», cada una con sus propias relaciones y letras de grupo. Escenarios de error en «Cotizaciones»: duplicadas por cotizacion_id (2 %), filas en blanco (1 %), fórmula rota en el total (1 %) y filas ocultas (2 %).

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
