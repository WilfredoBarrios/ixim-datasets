**English** · [Español](complexity-levels.es.md)

# Complexity levels

Every dataset in this repository has a level: **Basic**, **Intermediate**, **Advanced** or **Extreme**. The level
is about how complex the blueprint is — never about how many rows it has. The extreme cases are small (2,000 rows or
fewer per table, no file over 5 MB); what makes them extreme is their structure and their rules.

## What is counted

The numbers are read from each `.iximx` blueprint by a script, never by hand, and stored in the dataset's
`metadata.json` under `complexity`.

| Measure | What it counts |
|---|---|
| `tables` | Tables (SQL, SQLite) or sheets (Excel); 1 in every other format. |
| `levels` | Nesting levels of the fields: 1 is a flat table; every list or object with children adds one. |
| `fields` | All fields, counting children and every table or sheet. |
| `relations` | Field relations of the whole blueprint, plus foreign keys. |
| `messenger_pairs` | Messenger pairs: values that flow up or down between levels or tables. |
| `formulas` | Fields computed by a formula. |
| `noisy_fields` | Fields with noise, plus active error scenarios. |

Two combined measures are also used:

- **structure** = tables + levels − 1 (a flat table is 1; 8 tables or 15 levels count as 8 or 15);
- **derived values** = messenger pairs + formulas.

## The criteria

A dataset gets the highest level whose criteria it meets in full.

| Level | Relations | Fields | And also |
|---|---|---|---|
| Basic | — | — | — |
| Intermediate | ≥ 3 | ≥ 10 | — |
| Advanced | ≥ 5 | ≥ 17 | — |
| **Extreme** | **≥ 15** | **≥ 20** | **structure ≥ 4** or **derived values ≥ 6** |

## The measured numbers

| Dataset | Published level | Tables / sheets | Levels | Fields | Relations | Messenger pairs | Formulas | Noisy fields | Level by the numbers |
|---|---|---|---|---|---|---|---|---|---|
| [Complete Store](../datasets/01-complete-store/) | Extreme | 8 | 1 | 132 | 17 | 28 | 36 | 2 | Extreme |
| [15-level nested document](../extreme/15-level-nested-document/) | Extreme | 1 | 15 | 220 | 16 | 57 | 58 | 0 | Extreme |
| [Every field type](../extreme/every-field-type/) | Extreme | 1 | 1 | 37 | 16 | 0 | 6 | 0 | Extreme |
| [ML-ready imbalanced](../extreme/ml-ready-imbalanced/) | Extreme | 1 | 1 | 27 | 15 | 0 | 8 | 2 | Extreme |
| [Multi-sheet workbook](../extreme/multi-sheet-workbook/) | Extreme | 12 | 1 | 76 | 27 | 0 | 21 | 0 | Extreme |
| [Importer under attack](../format-samples/csv-advanced/) | Advanced | 1 | 1 | 20 | 10 | 0 | 1 | 5 | Advanced |
| [Complete bank export](../format-samples/fixed-width-advanced/) | Advanced | 1 | 1 | 19 | 5 | 0 | 1 | 0 | Advanced |
| [Customer with orders and lines](../format-samples/json-advanced/) | Advanced | 1 | 3 | 23 | 7 | 2 | 3 | 4 | Advanced |
| [Ingestion with broken lines](../format-samples/jsonl-advanced/) | Advanced | 1 | 2 | 20 | 8 | 0 | 0 | 4 | Advanced |
| [Incident with a burst of errors](../format-samples/log-advanced/) | Advanced | 1 | 1 | 0 | 0 | 0 | 0 | 0 | Basic ¹ |
| [A set with dates and missing values](../format-samples/numpy-advanced/) | Advanced | 1 | 1 | 19 | 6 | 0 | 0 | 0 | Advanced |
| [A noisy batch to train and clean](../format-samples/parquet-advanced/) | Advanced | 1 | 1 | 19 | 7 | 0 | 1 | 2 | Advanced |
| [Batch with cards and pagination](../format-samples/pdf-advanced/) | Advanced | 1 | 1 | 17 | 7 | 0 | 0 | 0 | Advanced |
| [Invoice with detail lines and totals](../format-samples/pdf-form-advanced/) | Advanced | 1 | 2 | 24 | 8 | 2 | 4 | 0 | Advanced |
| [Schema ready to migrate](../format-samples/sql-advanced/) | Advanced | 3 | 1 | 24 | 7 | 2 | 3 | 0 | Advanced |
| [Multi-table database with integrity](../format-samples/sqlite-advanced/) | Advanced | 3 | 1 | 24 | 7 | 2 | 2 | 0 | Advanced |
| [Export from a legacy system](../format-samples/tsv-advanced/) | Advanced | 1 | 1 | 19 | 7 | 0 | 1 | 4 | Advanced |
| [Two-sheet audit workbook](../format-samples/xlsx-advanced/) | Advanced | 2 | 1 | 20 | 7 | 0 | 2 | 4 | Advanced |
| [B2B messages against a schema](../format-samples/xml-advanced/) | Advanced | 1 | 2 | 23 | 6 | 2 | 4 | 4 | Advanced |
| [Faulty manifests](../format-samples/yaml-advanced/) | Advanced | 1 | 2 | 20 | 8 | 0 | 0 | 4 | Advanced |
| [Dirty Data Lab (clean)](../datasets/02-dirty-data-lab/clean/) | Intermediate | 1 | 1 | 20 | 10 | 0 | 1 | 0 | Advanced ¹ |
| [Dirty Data Lab (dirty)](../datasets/02-dirty-data-lab/dirty/) | Intermediate | 1 | 1 | 20 | 10 | 0 | 1 | 9 | Advanced ¹ |
| [Orders that add up](../format-samples/csv-intermediate/) | Intermediate | 1 | 1 | 16 | 9 | 0 | 1 | 0 | Intermediate |
| [Records that make sense](../format-samples/fixed-width-intermediate/) | Intermediate | 1 | 1 | 12 | 5 | 0 | 0 | 0 | Intermediate |
| [Orders with totals](../format-samples/json-intermediate/) | Intermediate | 1 | 2 | 21 | 3 | 3 | 6 | 0 | Intermediate |
| [Events that make sense](../format-samples/jsonl-intermediate/) | Intermediate | 1 | 1 | 12 | 5 | 0 | 0 | 0 | Intermediate |
| [Web server with requests](../format-samples/log-intermediate/) | Intermediate | 1 | 1 | 0 | 0 | 0 | 0 | 0 | Basic ¹ |
| [Features and label](../format-samples/numpy-intermediate/) | Intermediate | 1 | 1 | 11 | 3 | 0 | 0 | 0 | Intermediate |
| [Sales with totals and real nulls](../format-samples/parquet-intermediate/) | Intermediate | 1 | 1 | 12 | 5 | 0 | 1 | 0 | Intermediate |
| [Payment receipt that adds up](../format-samples/pdf-form-intermediate/) | Intermediate | 1 | 1 | 10 | 5 | 0 | 0 | 0 | Intermediate |
| [Transactions that add up](../format-samples/pdf-intermediate/) | Intermediate | 1 | 1 | 11 | 4 | 0 | 0 | 0 | Intermediate |
| [Two tables with a foreign key](../format-samples/sql-intermediate/) | Intermediate | 2 | 1 | 18 | 5 | 1 | 2 | 0 | Advanced ¹ |
| [Visits that make sense](../format-samples/sqlite-intermediate/) | Intermediate | 2 | 1 | 16 | 5 | 1 | 1 | 0 | Intermediate |
| [Samples that make sense](../format-samples/tsv-intermediate/) | Intermediate | 1 | 1 | 13 | 6 | 0 | 0 | 0 | Intermediate |
| [Quotes that add up](../format-samples/xlsx-intermediate/) | Intermediate | 1 | 1 | 14 | 6 | 0 | 2 | 0 | Intermediate |
| [Invoices that add up](../format-samples/xml-intermediate/) | Intermediate | 1 | 2 | 23 | 6 | 2 | 5 | 0 | Advanced ¹ |
| [Configuration per environment](../format-samples/yaml-intermediate/) | Intermediate | 1 | 1 | 13 | 7 | 0 | 0 | 0 | Intermediate |
| [Codes Excel won't destroy](../format-samples/csv-basic/) | Basic | 1 | 1 | 7 | 2 | 0 | 0 | 0 | Basic |
| [Columns in their place](../format-samples/fixed-width-basic/) | Basic | 1 | 1 | 6 | 1 | 0 | 0 | 0 | Basic |
| [Customer fixture with stable types](../format-samples/json-basic/) | Basic | 1 | 1 | 6 | 2 | 0 | 0 | 0 | Basic |
| [Events line by line](../format-samples/jsonl-basic/) | Basic | 1 | 1 | 6 | 1 | 0 | 0 | 0 | Basic |
| [Lines with a stable format](../format-samples/log-basic/) | Basic | 1 | 1 | 0 | 0 | 0 | 0 | 0 | Basic |
| [Numeric matrix ready to load](../format-samples/numpy-basic/) | Basic | 1 | 1 | 6 | 0 | 0 | 0 | 0 | Basic |
| [Types that travel intact](../format-samples/parquet-basic/) | Basic | 1 | 1 | 6 | 2 | 0 | 0 | 0 | Basic |
| [Clean, readable table](../format-samples/pdf-basic/) | Basic | 1 | 1 | 6 | 2 | 0 | 0 | 0 | Basic |
| [Certificate with letterhead and signature](../format-samples/pdf-form-basic/) | Basic | 1 | 1 | 6 | 1 | 0 | 0 | 0 | Basic |
| [A script that runs the first time](../format-samples/sql-basic/) | Basic | 1 | 1 | 6 | 2 | 0 | 0 | 0 | Basic |
| [A database ready to open](../format-samples/sqlite-basic/) | Basic | 1 | 1 | 6 | 1 | 0 | 0 | 0 | Basic |
| [Results ready for your pipeline](../format-samples/tsv-basic/) | Basic | 1 | 1 | 6 | 2 | 0 | 0 | 0 | Basic |
| [Sales sheet with real types](../format-samples/xlsx-basic/) | Basic | 1 | 1 | 7 | 2 | 0 | 1 | 0 | Basic |
| [Special characters without surprises](../format-samples/xml-basic/) | Basic | 1 | 1 | 7 | 1 | 0 | 0 | 0 | Basic |
| [Services with clear types](../format-samples/yaml-basic/) | Basic | 1 | 1 | 6 | 1 | 0 | 0 | 0 | Basic |
| [Blank Blueprint](../templates/blank-blueprint/) | Basic | 1 | 1 | 3 | 0 | 0 | 0 | 0 | Basic |

¹ The level computed from the numbers differs from the published one. The published level is kept: those examples
were written for a level before these criteria existed, and the numbers are shown so you can judge for yourself.
Log examples have no fields model, so they always measure as Basic.
