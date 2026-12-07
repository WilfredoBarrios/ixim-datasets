# Blueprint card: Manifiestos defectuosos

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

⚠ With intentional errors · switch on

- Scenario · Manifiestos defectuosos: Broken YAML syntax, 1%
- Scenario · puerto: Inconsistent value type, 2%
- Scenario · Manifiestos defectuosos: Missing / extra key, 2%
- Scenario · servicio: Duplicate record key, 2%

turn it off to get the perfect dataset from the same blueprint

Rules that always hold in this blueprint:

No fixed rules: the blueprint has no keys, messengers or chained dates.

### Identity

- **Format:** YAML
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 2026 🔒 locked
- **Data locale:** es_MX
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** 036f…159e  ✓ matches the copy saved in the .iximx
- **Author · saved:** Wil Barrios — Coding5s · 2026-11-24

### In numbers

- **levels:** 3
- **rows in total:** 300
- **columns:** 18
- **foreign keys:** 0
- **relations:** 8
- **messenger pairs:** 0

### Map (foreign key: child → parent)

- Manifiestos defectuosos · 300 rows · 14 col.
- salud
- dependencias

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### Levels and messengers

```
Manifiestos defectuosos (root · 300 records)
├─ servicio, ambiente, puerto, activo, version, responsable …
├─ salud  {object}
│   └─ ruta, intervalo_s, reintentos
└─ dependencias  {object}
    └─ dependencia
```

### Field relations (8)

- A · servicio → puerto, cpu_limite_m, memoria_mb, equipo (category → integer · by group · 5 groups)
- B · ambiente → replicas, nivel_log, tls, timeout_s (category → integer · by group · 3 groups)

### Messengers (0 pairs)

No messengers.

## Columns

### Level · Manifiestos defectuosos

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| servicio | Category | relation A | 5 values (auth, pagos, catalogo…) | — | — |  |
| ambiente | Category | relation B | 3 values (desarrollo, pruebas, produccion) | — | — |  |
| puerto | Integer | relation A | — | — | — |  |
| activo | Boolean | random | 50% true | — | — |  |
| version | Regex | random | — | — | — |  |
| responsable | Name | random | — | — | — |  |
| replicas | Integer | relation B | — | — | — |  |
| nivel_log | Category | relation B | 3 values (DEBUG, INFO, WARN) | — | — |  |
| tls | Boolean | relation B | 50% true | — | — |  |
| timeout_s | Integer | relation B | — | — | — |  |
| region | Category | random | 3 values (us-east-1, us-west-2, sa-east-1) | — | — |  |
| cpu_limite_m | Integer | relation A | — | — | — |  |
| memoria_mb | Integer | relation A | — | — | — |  |
| equipo | Category | relation A | 4 values (identidad, pagos, comercio…) | — | — |  |

### Level · salud

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| ruta | Category | random | 3 values (/health, /healthz, /ready) | — | — |  |
| intervalo_s | Integer | random | — | — | — |  |
| reintentos | Integer | random | — | — | — |  |

### Level · dependencias

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| dependencia | Category | random | 4 values (postgres, redis, kafka…) | — | — |  |

## Intentional errors

### State

Intentional errors: on

Off, the same blueprint generates the perfect dataset (byte-identical to turning off each error by hand). Nothing is deleted.

- 4 scenarios in the records: They break the structure: orphan keys, duplicate, blank or malformed rows.
- 0 fields with noise: They dirty a cell's content: out of range, invalid format, empties…
- ≈ 6.8% of rows affected: Estimated from the blueprint's percentages: about 20 of 300 rows have at least one error.

### Detail

| Family | Where | What it does | How much | Impact (estimated) | When used |
|---|---|---|---|---|---|
| Scenario | Manifiestos defectuosos | Broken YAML syntax | 1 % | ≈ 3 of 300 | A strict reader will reject those rows: on purpose. |
| Scenario | puerto | Inconsistent value type | 2 % | ≈ 6 of 300 | A strict reader will reject those rows: on purpose. |
| Scenario | Manifiestos defectuosos | Missing / extra key | 2 % | ≈ 6 of 300 | A strict reader will reject those rows: on purpose. |
| Scenario | servicio | Duplicate record key | 2 % | ≈ 6 of 300 | A strict reader will reject those rows: on purpose. |

## Uses and warnings

### What it is for (based on what the blueprint has)

- Testing data cleaning: intentional errors with their exact percentage.
- Reports and dashboards: 7 category columns and 0 date columns.

### Warnings

No warnings.

### How to reproduce it exactly

```
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint 036f…159e
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

Escenarios de error de YAML: sintaxis rota (1 %), tipo inconsistente (2 %), elementos que faltan o sobran (2 %) y duplicados por servicio (2 %). Objetos y listas anidados: salud (ruta, intervalo y reintentos) y dependencias de infraestructura.

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
