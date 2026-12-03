# Results ready for your pipeline

A bioinformatics team receives lab results in tab-separated files and feeds them to a pipeline that tolerates neither mixed types nor decimal commas.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/tsv-basic/results-ready-for-your-pipeline.tsv.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/tsv-basic/data/results-ready-for-your-pipeline.tsv)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

## Data preview

First 10 rows:

| muestra_id | fecha_toma | paciente | analito | valor | unidad |
|---|---|---|---|---|---|
| M-000001 | 2026-09-14 | Virginia Acevedo | Colesterol | 177.33 | mg/dL |
| M-000002 | 2026-04-12 | Francisco Riojas | Hemoglobina | 12.14 | g/dL |
| M-000003 | 2026-05-12 | Silvia Cortez | Hemoglobina | 12.05 | g/dL |
| M-000004 | 2026-11-04 | Miriam Villagómez | Glucosa | 128.37 | mg/dL |
| M-000005 | 2026-04-19 | Florencia Esquivel | Glucosa | 113.20 | mg/dL |
| M-000006 | 2026-01-17 | Darío Godoy | Hemoglobina | 13.32 | g/dL |
| M-000007 | 2026-05-07 | Santiago Adame | Colesterol | 234.96 | mg/dL |
| M-000008 | 2026-07-30 | Guillermina Jurado | Hemoglobina | 13.10 | g/dL |
| M-000009 | 2026-11-12 | Ángel Ferrer | Colesterol | 219.08 | mg/dL |
| M-000010 | 2026-09-02 | Pablo Ojeda | Glucosa | 115.61 | mg/dL |

## Details

| | |
|---|---|
| Format | TSV |
| Level | Basic |
| Domain | Clinical lab |
| Rows | 1,000 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

A bioinformatics team receives lab results in tab-separated files and feeds them to a pipeline that tolerates neither mixed types nor decimal commas. Building clean test files by hand takes hours. This one generates results with consistent decimals and dates, ready for the pipeline.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Basic** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 1 |
| Fields | 6 |
| Relations | 2 |
| Messenger pairs | 0 |
| Formulas | 0 |
| Noisy fields and error scenarios | 0 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Tabular → TSV** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
