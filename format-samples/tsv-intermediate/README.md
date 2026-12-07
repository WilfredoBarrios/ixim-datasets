# Samples that make sense

The clinical lab wants to test the results importer with believable samples: each analyte comes with its sample type, a repeated result carries its reason and the result never arrives before the collection.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/tsv-intermediate/samples-that-make-sense.tsv.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/tsv-intermediate/data/samples-that-make-sense.tsv)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

First 10 rows:

| muestra_id | fecha_toma | sexo | paciente | edad | analito | tipo_muestra | valor | unidad | estado | motivo_repeticion | fecha_resultado | laboratorio |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| M-000001 | 2026-08-30 | Masculino | Sergio Fuentes | 39 | Colesterol | Suero | 220.39 | mg/dL | Validado |  | 2026-09-01 | Norte |
| M-000002 | 2026-03-03 | Masculino | Joaquín Carrión | 67 | Glucosa | Plasma | 92.64 | mg/dL | Validado |  | 2026-03-05 | Central |
| M-000003 | 2025-12-30 | Femenino | Jaqueline Niño | 23 | Colesterol | Suero | 210.17 | mg/dL | Validado |  | 2025-12-31 | Central |
| M-000004 | 2026-05-06 | Femenino | Sara Magaña | 67 | Colesterol | Suero | 194.92 | mg/dL | Validado |  | 2026-05-08 | Central |
| M-000005 | 2026-08-10 | Masculino | Joaquín Archuleta | 42 | Glucosa | Plasma | 116.99 | mg/dL | Repetido | Etiqueta ilegible | 2026-08-11 | Norte |
| M-000006 | 2026-04-25 | Masculino | Bruno Zapata | 53 | Hemoglobina | Sangre total | 13.57 | g/dL | Validado |  | 2026-04-26 | Central |
| M-000007 | 2025-12-21 | Femenino | Rocío Miramontes | 89 | Hemoglobina | Sangre total | 12.60 | g/dL | Repetido | Etiqueta ilegible | 2025-12-22 | Sur |
| M-000008 | 2026-01-25 | Femenino | Francisca Posada | 25 | Colesterol | Suero | 190.64 | mg/dL | Validado |  | 2026-01-28 | Central |
| M-000009 | 2026-01-17 | Masculino | Luis Manuel Balderas | 30 | Colesterol | Suero | 143.77 | mg/dL | Validado |  | 2026-01-20 | Central |
| M-000010 | 2026-01-24 | Femenino | María Elena Bustamante | 94 | Glucosa | Plasma | 121.12 | mg/dL | Validado |  | 2026-01-25 | Central |

## Details

| | |
|---|---|
| Format | TSV |
| Level | Intermediate |
| Domain | Clinical lab |
| Rows | 1,000 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

The clinical lab wants to test the results importer with believable samples: each analyte comes with its sample type, a repeated result carries its reason and the result never arrives before the collection. Random data breaks those rules and nobody knows whether the failure is in the system or in the file.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Intermediate** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 1 |
| Fields | 13 |
| Relations | 6 |
| Messenger pairs | 0 |
| Formulas | 0 |
| Noisy fields and error scenarios | 0 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Tabular → TSV** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
