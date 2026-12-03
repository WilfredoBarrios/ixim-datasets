# Samples that make sense

The clinical lab wants to test the results importer with believable samples: each analyte comes with its sample type, a repeated result carries its reason and the result never arrives before the collection.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/tsv-intermediate/samples-that-make-sense.tsv.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/tsv-intermediate/data/samples-that-make-sense.tsv)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

## Data preview

First 10 rows:

| muestra_id | fecha_toma | sexo | paciente | edad | analito | tipo_muestra | valor | unidad | estado | motivo_repeticion | fecha_resultado | laboratorio |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| M-000001 | 2026-03-18 | Masculino | Ignacio Lozada | 44 | Glucosa | Plasma | 71.34 | mg/dL | Validado |  | 2026-03-21 | Central |
| M-000002 | 2026-05-08 | Masculino | Sergio Rendón | 57 | Colesterol | Suero | 186.98 | mg/dL | Validado |  | 2026-05-10 | Sur |
| M-000003 | 2026-03-06 | Femenino | Natalia Gastélum | 20 | Hemoglobina | Sangre total | 14.97 | g/dL | Validado |  | 2026-03-06 | Central |
| M-000004 | 2026-03-26 | Femenino | Dulce María Esquibel | 75 | Glucosa | Plasma | 79.34 | mg/dL | Validado |  | 2026-03-28 | Sur |
| M-000005 | 2026-11-17 | Masculino | Camilo Dávila | 58 | Glucosa | Plasma | 127.03 | mg/dL | Validado |  | 2026-11-20 | Central |
| M-000006 | 2026-03-02 | Masculino | Alejandro Esparza | 92 | Glucosa | Plasma | 101.51 | mg/dL | Repetido | Etiqueta ilegible | 2026-03-02 | Central |
| M-000007 | 2026-08-06 | Masculino | Héctor Espinal | 58 | Colesterol | Suero | 189.23 | mg/dL | Validado |  | 2026-08-07 | Sur |
| M-000008 | 2026-05-10 | Femenino | Indira Soto | 58 | Hemoglobina | Sangre total | 11.04 | g/dL | Validado |  | 2026-05-11 | Central |
| M-000009 | 2026-01-11 | Masculino | Gonzalo Saiz | 12 | Hemoglobina | Sangre total | 12.45 | g/dL | Validado |  | 2026-01-11 | Central |
| M-000010 | 2026-07-06 | Masculino | Armando Ocasio | 63 | Glucosa | Plasma | 123.81 | mg/dL | Validado |  | 2026-07-08 | Norte |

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
