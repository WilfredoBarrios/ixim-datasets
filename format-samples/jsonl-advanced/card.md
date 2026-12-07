# Blueprint card: Ingesta con líneas rotas

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

⚠ With intentional errors · switch on

- Scenario · Ingesta con líneas rotas: Broken JSON syntax, 1%
- Scenario · usuario_id: Inconsistent value type across records, 2%
- Scenario · Ingesta con líneas rotas: Missing/extra key in some records, 2%
- Scenario · evento_id: Duplicate objects by key field, 2%

turn it off to get the perfect dataset from the same blueprint

Rules that always hold in this blueprint:

No fixed rules: the blueprint has no keys, messengers or chained dates.

### Identity

- **Format:** JSONL
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 2026 🔒 locked
- **Data locale:** es_MX
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** e535…b24a  ✓ matches the copy saved in the .iximx
- **Author · saved:** Wil Barrios — Coding5s · 2026-11-24

### In numbers

- **levels:** 3
- **rows in total:** 1 000
- **columns:** 18
- **foreign keys:** 0
- **relations:** 8
- **messenger pairs:** 0

### Map (foreign key: child → parent)

- Ingesta con líneas rotas · 1 000 rows · 15 col.
- contexto
- etiquetas

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### Levels and messengers

```
Ingesta con líneas rotas (root · 1 000 records)
├─ evento_id, usuario_id, tipo_evento, plataforma, version_app, fecha_hora …
├─ contexto  {object}
│   └─ ciudad, region
└─ etiquetas  {object}
    └─ etiqueta
```

### Field relations (8)

- A · plataforma → version_app, dispositivo, latencia_ms (category → category · by group · 3 groups)
- B · tipo_evento → producto, monto, busqueda, exito (category → category · by group · 1 group)
- C · ciudad → region (category → category · by group · 6 groups)

### Messengers (0 pairs)

No messengers.

## Columns

### Level · Ingesta con líneas rotas

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| evento_id | UUID | random | — | — | — |  |
| usuario_id | Integer | random | — | — | — |  |
| tipo_evento | Category | relation B | 4 values (buscar, ver_producto, agregar_carrito…) | — | — |  |
| plataforma | Category | relation A | 3 values (iOS, Android, Web) | — | — |  |
| version_app | Category | relation A | 6 values (ios-5.2.0, ios-5.3.1, android-5.2.3…) | — | — |  |
| fecha_hora | Date and time | random | 2026-10-26 – 2026-11-25 | — | — |  |
| dispositivo | Category | relation A | 6 values (iPhone, iPad, Pixel…) | — | — |  |
| sesion_id | UUID | random | — | — | — |  |
| producto | Category | relation B | 4 values (Cable USB-C, Cargador rápido, Funda para celular…) | — | — |  |
| monto | Decimal | relation B | — | — | — |  |
| busqueda | Category | relation B | 4 values (cable usb-c, cargador rápido, funda transparente…) | — | — |  |
| canal_adquisicion | Category | random | 4 values (orgánico, anuncio, correo…) | — | — |  |
| experimento | Category | random | 3 values (control, variante_a, variante_b) | — | — |  |
| latencia_ms | Integer | relation A | — | — | — |  |
| exito | Boolean | relation B | 50% true | — | — |  |

### Level · contexto

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| ciudad | Category | random | 6 values (Ciudad de México, Guadalajara, Monterrey…) | — | — |  |
| region | Category | random | 6 values (Ciudad de México, Jalisco, Nuevo León…) | — | — |  |

### Level · etiquetas

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| etiqueta | Category | random | 3 values (nuevo_usuario, recurrente, promocion) | — | — |  |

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
| Scenario | Ingesta con líneas rotas | Broken JSON syntax | 1 % | ≈ 10 of 1 000 | A strict reader will reject those rows: on purpose. |
| Scenario | usuario_id | Inconsistent value type across records | 2 % | ≈ 20 of 1 000 | A strict reader will reject those rows: on purpose. |
| Scenario | Ingesta con líneas rotas | Missing/extra key in some records | 2 % | ≈ 20 of 1 000 | A strict reader will reject those rows: on purpose. |
| Scenario | evento_id | Duplicate objects by key field | 2 % | ≈ 20 of 1 000 | A strict reader will reject those rows: on purpose. |

## Uses and warnings

### What it is for (based on what the blueprint has)

- Testing data cleaning: intentional errors with their exact percentage.
- Reports and dashboards: 11 category columns and 1 date columns.

### Warnings

No warnings.

### How to reproduce it exactly

```
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint e535…b24a
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

Escenarios de error de JSONL: sintaxis rota (1 %), tipo inconsistente (2 %), elementos que faltan o sobran (2 %) y duplicados por evento_id (2 %). Objetos y listas en cada línea: contexto (ciudad y su región) y etiquetas.

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
