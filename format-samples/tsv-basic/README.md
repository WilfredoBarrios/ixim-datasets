# Results ready for your pipeline

A bioinformatics team receives lab results in tab-separated files and feeds them to a pipeline that tolerates neither mixed types nor decimal commas.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/tsv-basic/results-ready-for-your-pipeline.tsv.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/tsv-basic/data/results-ready-for-your-pipeline.tsv)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

First 10 rows:

| muestra_id | fecha_toma | paciente | analito | valor | unidad |
|---|---|---|---|---|---|
| M-000001 | 2026-10-31 | Rodolfo Cuellar | Glucosa | 85.85 | mg/dL |
| M-000002 | 2026-11-04 | Ramiro Feliciano | Colesterol | 181.44 | mg/dL |
| M-000003 | 2026-02-12 | Laura Nieto | Glucosa | 73.03 | mg/dL |
| M-000004 | 2026-04-13 | Miguel Ángel Rivera | Colesterol | 150.39 | mg/dL |
| M-000005 | 2026-04-09 | Manuel Feliciano | Glucosa | 111.04 | mg/dL |
| M-000006 | 2026-07-09 | Judith Osorio | Colesterol | 145.67 | mg/dL |
| M-000007 | 2026-09-22 | Paola Pelayo | Hemoglobina | 11.03 | g/dL |
| M-000008 | 2026-06-19 | Marco Antonio Escobar | Hemoglobina | 13.66 | g/dL |
| M-000009 | 2026-07-29 | Yuridia Monroy | Colesterol | 218.21 | mg/dL |
| M-000010 | 2026-05-23 | Gregorio Mireles | Hemoglobina | 11.04 | g/dL |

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
