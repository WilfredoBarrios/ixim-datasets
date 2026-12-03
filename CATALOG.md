# Catalog: all datasets and blueprints

Every dataset comes with the **Ixim Blueprint (`.iximx`)** that generates it. Click **⬇ .iximx** to download a blueprint, or a thumbnail to see its page with a capture of Ixim and a preview of the data. All data is fictional (CC BY 4.0). ⚠ = contains intentional noise. Status: **preview** (v0.1.0).

**Levels:** Basic · Intermediate · Advanced · **Extreme**, measured from each blueprint (tables, nesting levels, fields, relations, messenger pairs, formulas and noise). See [how complexity levels are defined](docs/complexity-levels.md).

**Jump to:** [Featured](#featured) · [Extreme](#extreme) · [CSV](#csv) · [TSV](#tsv) · [Excel (XLSX)](#excel-xlsx) · [JSON](#json) · [JSON Lines](#json-lines) · [XML](#xml) · [YAML](#yaml) · [SQL](#sql) · [SQLite](#sqlite) · [Parquet](#parquet) · [NumPy](#numpy) · [PDF](#pdf) · [PDF Form](#pdf-form) · [Log](#log) · [Fixed width](#fixed-width)

## Featured

| | Dataset | Level | Domain | Rows | Blueprint | Data | Preview |
|---|---|---|---|---|---|---|---|
| <a href="datasets/01-complete-store/"><img src="datasets/01-complete-store/preview/blueprint.png" width="160" alt="Complete Store"></a> | [Complete Store ⚠](datasets/01-complete-store/) | Extreme | Online store (8 tables) | 3,287 (8 tables) | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/datasets/01-complete-store/complete-store.sql.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/datasets/01-complete-store/data/complete-store.postgresql.sql) | [Preview](datasets/01-complete-store/README.md) |
| <a href="datasets/02-dirty-data-lab/clean/"><img src="datasets/02-dirty-data-lab/clean/preview/blueprint.png" width="160" alt="Dirty Data Lab (clean)"></a> | [Dirty Data Lab (clean)](datasets/02-dirty-data-lab/clean/) | Intermediate | E-commerce orders | 1,000 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/datasets/02-dirty-data-lab/clean/dirty-data-lab-clean.csv.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/datasets/02-dirty-data-lab/clean/data/dirty-data-lab-clean.csv) | [Preview](datasets/02-dirty-data-lab/clean/README.md) |
| <a href="datasets/02-dirty-data-lab/dirty/"><img src="datasets/02-dirty-data-lab/dirty/preview/blueprint.png" width="160" alt="Dirty Data Lab (dirty)"></a> | [Dirty Data Lab (dirty) ⚠](datasets/02-dirty-data-lab/dirty/) | Intermediate | E-commerce orders | 1,000 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/datasets/02-dirty-data-lab/dirty/dirty-data-lab-dirty.csv.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/datasets/02-dirty-data-lab/dirty/data/dirty-data-lab-dirty.csv) | [Preview](datasets/02-dirty-data-lab/dirty/README.md) |
| <a href="templates/blank-blueprint/"><img src="templates/blank-blueprint/preview/blueprint.png" width="160" alt="Blank Blueprint"></a> | [Blank Blueprint](templates/blank-blueprint/) | Basic | Starter template | 10 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/templates/blank-blueprint/blank-blueprint.csv.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/templates/blank-blueprint/data/blank-blueprint.csv) | [Preview](templates/blank-blueprint/README.md) |

[↑ Top](#catalog-all-datasets-and-blueprints)

## Extreme

| | Format | Dataset | Why it's extreme | Level | Key numbers | Blueprint | Preview |
|---|---|---|---|---|---|---|---|
| <a href="datasets/01-complete-store/"><img src="datasets/01-complete-store/preview/blueprint.png" width="160" alt="Complete Store"></a> | SQL + SQLite | [Complete Store](datasets/01-complete-store/) | 8 related tables whose totals add up in cascade through messenger pairs | `Extreme` | 8 tables · 28 messenger pairs | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/datasets/01-complete-store/complete-store.sql.iximx) | [Preview](datasets/01-complete-store/README.md) |
| <a href="extreme/every-field-type/"><img src="extreme/every-field-type/preview/blueprint.png" width="160" alt="Every field type"></a> | CSV | [Every field type](extreme/every-field-type/) | All 20 field types, 16 relations and a six-step formula chain | `Extreme` | 20 field types · 16 relations | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/extreme/every-field-type/every-field-type.csv.iximx) | [Preview](extreme/every-field-type/README.md) |
| <a href="extreme/multi-sheet-workbook/"><img src="extreme/multi-sheet-workbook/preview/blueprint.png" width="160" alt="Multi-sheet workbook"></a> | Excel (XLSX) | [Multi-sheet workbook](extreme/multi-sheet-workbook/) | 12 sheets, each with its own relations and formula chains | `Extreme` | 12 sheets · 27 relations · 21 formulas | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/extreme/multi-sheet-workbook/multi-sheet-workbook.xlsx.iximx) | [Preview](extreme/multi-sheet-workbook/README.md) |
| <a href="extreme/15-level-nested-document/"><img src="extreme/15-level-nested-document/preview/blueprint.png" width="160" alt="15-level nested document"></a> | JSON | [15-level nested document](extreme/15-level-nested-document/) | A rate flows down 14 levels and totals add up 14 levels | `Extreme` | 15 levels · 57 messenger pairs | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/extreme/15-level-nested-document/15-level-nested-document.json.iximx) | [Preview](extreme/15-level-nested-document/README.md) |
| <a href="extreme/ml-ready-imbalanced/"><img src="extreme/ml-ready-imbalanced/preview/blueprint.png" width="160" alt="ML-ready imbalanced"></a> | Parquet | [ML-ready imbalanced](extreme/ml-ready-imbalanced/) | A 1% rare class that decides ten features, plus engineered features | `Extreme` | 1% rare class · 15 relations · 8 formulas | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/extreme/ml-ready-imbalanced/ml-ready-imbalanced.parquet.iximx) | [Preview](extreme/ml-ready-imbalanced/README.md) |

[↑ Top](#catalog-all-datasets-and-blueprints)

## CSV

| | Dataset | Level | Domain | Rows | Blueprint | Data | Preview |
|---|---|---|---|---|---|---|---|
| <a href="format-samples/csv-basic/"><img src="format-samples/csv-basic/preview/blueprint.png" width="160" alt="Codes Excel won't destroy"></a> | [Codes Excel won't destroy](format-samples/csv-basic/) | Basic | E-commerce orders | 1,000 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/csv-basic/codes-excel-wont-destroy.csv.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/csv-basic/data/codes-excel-wont-destroy.csv) | [Preview](format-samples/csv-basic/README.md) |
| <a href="format-samples/csv-intermediate/"><img src="format-samples/csv-intermediate/preview/blueprint.png" width="160" alt="Orders that add up"></a> | [Orders that add up](format-samples/csv-intermediate/) | Intermediate | E-commerce orders | 1,000 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/csv-intermediate/orders-that-add-up.csv.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/csv-intermediate/data/orders-that-add-up.csv) | [Preview](format-samples/csv-intermediate/README.md) |
| <a href="format-samples/csv-advanced/"><img src="format-samples/csv-advanced/preview/blueprint.png" width="160" alt="Importer under attack"></a> | [Importer under attack ⚠](format-samples/csv-advanced/) | Advanced | E-commerce orders | 1,000 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/csv-advanced/importer-under-attack.csv.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/csv-advanced/data/importer-under-attack.csv) | [Preview](format-samples/csv-advanced/README.md) |

[↑ Top](#catalog-all-datasets-and-blueprints)

## TSV

| | Dataset | Level | Domain | Rows | Blueprint | Data | Preview |
|---|---|---|---|---|---|---|---|
| <a href="format-samples/tsv-basic/"><img src="format-samples/tsv-basic/preview/blueprint.png" width="160" alt="Results ready for your pipeline"></a> | [Results ready for your pipeline](format-samples/tsv-basic/) | Basic | Clinical lab | 1,000 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/tsv-basic/results-ready-for-your-pipeline.tsv.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/tsv-basic/data/results-ready-for-your-pipeline.tsv) | [Preview](format-samples/tsv-basic/README.md) |
| <a href="format-samples/tsv-intermediate/"><img src="format-samples/tsv-intermediate/preview/blueprint.png" width="160" alt="Samples that make sense"></a> | [Samples that make sense](format-samples/tsv-intermediate/) | Intermediate | Clinical lab | 1,000 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/tsv-intermediate/samples-that-make-sense.tsv.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/tsv-intermediate/data/samples-that-make-sense.tsv) | [Preview](format-samples/tsv-intermediate/README.md) |
| <a href="format-samples/tsv-advanced/"><img src="format-samples/tsv-advanced/preview/blueprint.png" width="160" alt="Export from a legacy system"></a> | [Export from a legacy system ⚠](format-samples/tsv-advanced/) | Advanced | Clinical lab | 1,000 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/tsv-advanced/export-from-a-legacy-system.tsv.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/tsv-advanced/data/export-from-a-legacy-system.tsv) | [Preview](format-samples/tsv-advanced/README.md) |

[↑ Top](#catalog-all-datasets-and-blueprints)

## Excel (XLSX)

| | Dataset | Level | Domain | Rows | Blueprint | Data | Preview |
|---|---|---|---|---|---|---|---|
| <a href="format-samples/xlsx-basic/"><img src="format-samples/xlsx-basic/preview/blueprint.png" width="160" alt="Sales sheet with real types"></a> | [Sales sheet with real types](format-samples/xlsx-basic/) | Basic | Sales & quotes | 1,000 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/xlsx-basic/sales-sheet-with-real-types.xlsx.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/xlsx-basic/data/sales-sheet-with-real-types.xlsx) | [Preview](format-samples/xlsx-basic/README.md) |
| <a href="format-samples/xlsx-intermediate/"><img src="format-samples/xlsx-intermediate/preview/blueprint.png" width="160" alt="Quotes that add up"></a> | [Quotes that add up](format-samples/xlsx-intermediate/) | Intermediate | Sales & quotes | 1,000 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/xlsx-intermediate/quotes-that-add-up.xlsx.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/xlsx-intermediate/data/quotes-that-add-up.xlsx) | [Preview](format-samples/xlsx-intermediate/README.md) |
| <a href="format-samples/xlsx-advanced/"><img src="format-samples/xlsx-advanced/preview/blueprint.png" width="160" alt="Two-sheet audit workbook"></a> | [Two-sheet audit workbook ⚠](format-samples/xlsx-advanced/) | Advanced | Sales & quotes | 1,200 (2 tables) | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/xlsx-advanced/two-sheet-audit-workbook.xlsx.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/xlsx-advanced/data/two-sheet-audit-workbook.xlsx) | [Preview](format-samples/xlsx-advanced/README.md) |

[↑ Top](#catalog-all-datasets-and-blueprints)

## JSON

| | Dataset | Level | Domain | Rows | Blueprint | Data | Preview |
|---|---|---|---|---|---|---|---|
| <a href="format-samples/json-basic/"><img src="format-samples/json-basic/preview/blueprint.png" width="160" alt="Customer fixture with stable types"></a> | [Customer fixture with stable types](format-samples/json-basic/) | Basic | E-commerce orders | 1,000 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/json-basic/customer-fixture-with-stable-types.json.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/json-basic/data/customer-fixture-with-stable-types.json) | [Preview](format-samples/json-basic/README.md) |
| <a href="format-samples/json-intermediate/"><img src="format-samples/json-intermediate/preview/blueprint.png" width="160" alt="Orders with totals"></a> | [Orders with totals](format-samples/json-intermediate/) | Intermediate | E-commerce orders | 1,000 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/json-intermediate/orders-with-totals.json.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/json-intermediate/data/orders-with-totals.json) | [Preview](format-samples/json-intermediate/README.md) |
| <a href="format-samples/json-advanced/"><img src="format-samples/json-advanced/preview/blueprint.png" width="160" alt="Customer with orders and lines"></a> | [Customer with orders and lines ⚠](format-samples/json-advanced/) | Advanced | E-commerce orders | 1,000 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/json-advanced/customer-with-orders-and-lines.json.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/json-advanced/data/customer-with-orders-and-lines.json) | [Preview](format-samples/json-advanced/README.md) |

[↑ Top](#catalog-all-datasets-and-blueprints)

## JSON Lines

| | Dataset | Level | Domain | Rows | Blueprint | Data | Preview |
|---|---|---|---|---|---|---|---|
| <a href="format-samples/jsonl-basic/"><img src="format-samples/jsonl-basic/preview/blueprint.png" width="160" alt="Events line by line"></a> | [Events line by line](format-samples/jsonl-basic/) | Basic | App events | 1,000 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/jsonl-basic/events-line-by-line.jsonl.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/jsonl-basic/data/events-line-by-line.jsonl) | [Preview](format-samples/jsonl-basic/README.md) |
| <a href="format-samples/jsonl-intermediate/"><img src="format-samples/jsonl-intermediate/preview/blueprint.png" width="160" alt="Events that make sense"></a> | [Events that make sense](format-samples/jsonl-intermediate/) | Intermediate | App events | 1,000 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/jsonl-intermediate/events-that-make-sense.jsonl.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/jsonl-intermediate/data/events-that-make-sense.jsonl) | [Preview](format-samples/jsonl-intermediate/README.md) |
| <a href="format-samples/jsonl-advanced/"><img src="format-samples/jsonl-advanced/preview/blueprint.png" width="160" alt="Ingestion with broken lines"></a> | [Ingestion with broken lines ⚠](format-samples/jsonl-advanced/) | Advanced | App events | 1,000 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/jsonl-advanced/ingestion-with-broken-lines.jsonl.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/jsonl-advanced/data/ingestion-with-broken-lines.jsonl) | [Preview](format-samples/jsonl-advanced/README.md) |

[↑ Top](#catalog-all-datasets-and-blueprints)

## XML

| | Dataset | Level | Domain | Rows | Blueprint | Data | Preview |
|---|---|---|---|---|---|---|---|
| <a href="format-samples/xml-basic/"><img src="format-samples/xml-basic/preview/blueprint.png" width="160" alt="Special characters without surprises"></a> | [Special characters without surprises](format-samples/xml-basic/) | Basic | Invoicing | 1,000 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/xml-basic/special-characters-without-surprises.xml.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/xml-basic/data/special-characters-without-surprises.xml) | [Preview](format-samples/xml-basic/README.md) |
| <a href="format-samples/xml-intermediate/"><img src="format-samples/xml-intermediate/preview/blueprint.png" width="160" alt="Invoices that add up"></a> | [Invoices that add up](format-samples/xml-intermediate/) | Intermediate | Invoicing | 1,000 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/xml-intermediate/invoices-that-add-up.xml.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/xml-intermediate/data/invoices-that-add-up.xml) | [Preview](format-samples/xml-intermediate/README.md) |
| <a href="format-samples/xml-advanced/"><img src="format-samples/xml-advanced/preview/blueprint.png" width="160" alt="B2B messages against a schema"></a> | [B2B messages against a schema ⚠](format-samples/xml-advanced/) | Advanced | Invoicing | 1,000 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/xml-advanced/b2b-messages-against-a-schema.xml.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/xml-advanced/data/b2b-messages-against-a-schema.xml) | [Preview](format-samples/xml-advanced/README.md) |

[↑ Top](#catalog-all-datasets-and-blueprints)

## YAML

| | Dataset | Level | Domain | Rows | Blueprint | Data | Preview |
|---|---|---|---|---|---|---|---|
| <a href="format-samples/yaml-basic/"><img src="format-samples/yaml-basic/preview/blueprint.png" width="160" alt="Services with clear types"></a> | [Services with clear types](format-samples/yaml-basic/) | Basic | DevOps config | 300 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/yaml-basic/services-with-clear-types.yaml.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/yaml-basic/data/services-with-clear-types.yaml) | [Preview](format-samples/yaml-basic/README.md) |
| <a href="format-samples/yaml-intermediate/"><img src="format-samples/yaml-intermediate/preview/blueprint.png" width="160" alt="Configuration per environment"></a> | [Configuration per environment](format-samples/yaml-intermediate/) | Intermediate | DevOps config | 300 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/yaml-intermediate/configuration-per-environment.yaml.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/yaml-intermediate/data/configuration-per-environment.yaml) | [Preview](format-samples/yaml-intermediate/README.md) |
| <a href="format-samples/yaml-advanced/"><img src="format-samples/yaml-advanced/preview/blueprint.png" width="160" alt="Faulty manifests"></a> | [Faulty manifests ⚠](format-samples/yaml-advanced/) | Advanced | DevOps config | 300 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/yaml-advanced/faulty-manifests.yaml.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/yaml-advanced/data/faulty-manifests.yaml) | [Preview](format-samples/yaml-advanced/README.md) |

[↑ Top](#catalog-all-datasets-and-blueprints)

## SQL

| | Dataset | Level | Domain | Rows | Blueprint | Data | Preview |
|---|---|---|---|---|---|---|---|
| <a href="format-samples/sql-basic/"><img src="format-samples/sql-basic/preview/blueprint.png" width="160" alt="A script that runs the first time"></a> | [A script that runs the first time](format-samples/sql-basic/) | Basic | Retail database | 200 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/sql-basic/a-script-that-runs-the-first-time.sql.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/sql-basic/data/a-script-that-runs-the-first-time.sql) | [Preview](format-samples/sql-basic/README.md) |
| <a href="format-samples/sql-intermediate/"><img src="format-samples/sql-intermediate/preview/blueprint.png" width="160" alt="Two tables with a foreign key"></a> | [Two tables with a foreign key](format-samples/sql-intermediate/) | Intermediate | Retail database | 800 (2 tables) | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/sql-intermediate/two-tables-with-a-foreign-key.sql.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/sql-intermediate/data/two-tables-with-a-foreign-key.sql) | [Preview](format-samples/sql-intermediate/README.md) |
| <a href="format-samples/sql-advanced/"><img src="format-samples/sql-advanced/preview/blueprint.png" width="160" alt="Schema ready to migrate"></a> | [Schema ready to migrate](format-samples/sql-advanced/) | Advanced | Retail database | 850 (3 tables) | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/sql-advanced/schema-ready-to-migrate.sql.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/sql-advanced/data/schema-ready-to-migrate.sql) | [Preview](format-samples/sql-advanced/README.md) |

[↑ Top](#catalog-all-datasets-and-blueprints)

## SQLite

| | Dataset | Level | Domain | Rows | Blueprint | Data | Preview |
|---|---|---|---|---|---|---|---|
| <a href="format-samples/sqlite-basic/"><img src="format-samples/sqlite-basic/preview/blueprint.png" width="160" alt="A database ready to open"></a> | [A database ready to open](format-samples/sqlite-basic/) | Basic | Field inspections | 40 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/sqlite-basic/a-database-ready-to-open.sqlite.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/sqlite-basic/data/a-database-ready-to-open.sqlite) | [Preview](format-samples/sqlite-basic/README.md) |
| <a href="format-samples/sqlite-intermediate/"><img src="format-samples/sqlite-intermediate/preview/blueprint.png" width="160" alt="Visits that make sense"></a> | [Visits that make sense](format-samples/sqlite-intermediate/) | Intermediate | Field inspections | 640 (2 tables) | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/sqlite-intermediate/visits-that-make-sense.sqlite.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/sqlite-intermediate/data/visits-that-make-sense.sqlite) | [Preview](format-samples/sqlite-intermediate/README.md) |
| <a href="format-samples/sqlite-advanced/"><img src="format-samples/sqlite-advanced/preview/blueprint.png" width="160" alt="Multi-table database with integrity"></a> | [Multi-table database with integrity](format-samples/sqlite-advanced/) | Advanced | Field inspections | 720 (3 tables) | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/sqlite-advanced/multi-table-database-with-integrity.sqlite.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/sqlite-advanced/data/multi-table-database-with-integrity.sqlite) | [Preview](format-samples/sqlite-advanced/README.md) |

[↑ Top](#catalog-all-datasets-and-blueprints)

## Parquet

| | Dataset | Level | Domain | Rows | Blueprint | Data | Preview |
|---|---|---|---|---|---|---|---|
| <a href="format-samples/parquet-basic/"><img src="format-samples/parquet-basic/preview/blueprint.png" width="160" alt="Types that travel intact"></a> | [Types that travel intact](format-samples/parquet-basic/) | Basic | Sales analytics | 1,000 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/parquet-basic/types-that-travel-intact.parquet.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/parquet-basic/data/types-that-travel-intact.parquet) | [Preview](format-samples/parquet-basic/README.md) |
| <a href="format-samples/parquet-intermediate/"><img src="format-samples/parquet-intermediate/preview/blueprint.png" width="160" alt="Sales with totals and real nulls"></a> | [Sales with totals and real nulls](format-samples/parquet-intermediate/) | Intermediate | Sales analytics | 1,000 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/parquet-intermediate/sales-with-totals-and-real-nulls.parquet.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/parquet-intermediate/data/sales-with-totals-and-real-nulls.parquet) | [Preview](format-samples/parquet-intermediate/README.md) |
| <a href="format-samples/parquet-advanced/"><img src="format-samples/parquet-advanced/preview/blueprint.png" width="160" alt="A noisy batch to train and clean"></a> | [A noisy batch to train and clean ⚠](format-samples/parquet-advanced/) | Advanced | Sales analytics | 1,000 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/parquet-advanced/a-noisy-batch-to-train-and-clean.parquet.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/parquet-advanced/data/a-noisy-batch-to-train-and-clean.parquet) | [Preview](format-samples/parquet-advanced/README.md) |

[↑ Top](#catalog-all-datasets-and-blueprints)

## NumPy

| | Dataset | Level | Domain | Rows | Blueprint | Data | Preview |
|---|---|---|---|---|---|---|---|
| <a href="format-samples/numpy-basic/"><img src="format-samples/numpy-basic/preview/blueprint.png" width="160" alt="Numeric matrix ready to load"></a> | [Numeric matrix ready to load](format-samples/numpy-basic/) | Basic | Machine learning | 1,000 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/numpy-basic/numeric-matrix-ready-to-load.numpy.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/numpy-basic/data/numeric-matrix-ready-to-load.npy) | [Preview](format-samples/numpy-basic/README.md) |
| <a href="format-samples/numpy-intermediate/"><img src="format-samples/numpy-intermediate/preview/blueprint.png" width="160" alt="Features and label"></a> | [Features and label](format-samples/numpy-intermediate/) | Intermediate | Machine learning | 1,000 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/numpy-intermediate/features-and-label.numpy.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/numpy-intermediate/data/features-and-label.npz) | [Preview](format-samples/numpy-intermediate/README.md) |
| <a href="format-samples/numpy-advanced/"><img src="format-samples/numpy-advanced/preview/blueprint.png" width="160" alt="A set with dates and missing values"></a> | [A set with dates and missing values](format-samples/numpy-advanced/) | Advanced | Machine learning | 1,000 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/numpy-advanced/a-set-with-dates-and-missing-values.numpy.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/numpy-advanced/data/a-set-with-dates-and-missing-values.npz) | [Preview](format-samples/numpy-advanced/README.md) |

[↑ Top](#catalog-all-datasets-and-blueprints)

## PDF

| | Dataset | Level | Domain | Rows | Blueprint | Data | Preview |
|---|---|---|---|---|---|---|---|
| <a href="format-samples/pdf-basic/"><img src="format-samples/pdf-basic/preview/blueprint.png" width="160" alt="Clean, readable table"></a> | [Clean, readable table](format-samples/pdf-basic/) | Basic | Financial reports | 25 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/pdf-basic/clean-readable-table.pdf.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/pdf-basic/data/clean-readable-table.pdf) | [Preview](format-samples/pdf-basic/README.md) |
| <a href="format-samples/pdf-intermediate/"><img src="format-samples/pdf-intermediate/preview/blueprint.png" width="160" alt="Transactions that add up"></a> | [Transactions that add up](format-samples/pdf-intermediate/) | Intermediate | Financial reports | 100 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/pdf-intermediate/transactions-that-add-up.pdf.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/pdf-intermediate/data/transactions-that-add-up.pdf) | [Preview](format-samples/pdf-intermediate/README.md) |
| <a href="format-samples/pdf-advanced/"><img src="format-samples/pdf-advanced/preview/blueprint.png" width="160" alt="Batch with cards and pagination"></a> | [Batch with cards and pagination](format-samples/pdf-advanced/) | Advanced | Financial reports | 200 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/pdf-advanced/batch-with-cards-and-pagination.pdf.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/pdf-advanced/data/batch-with-cards-and-pagination.pdf) | [Preview](format-samples/pdf-advanced/README.md) |

[↑ Top](#catalog-all-datasets-and-blueprints)

## PDF Form

| | Dataset | Level | Domain | Rows | Blueprint | Data | Preview |
|---|---|---|---|---|---|---|---|
| <a href="format-samples/pdf-form-basic/"><img src="format-samples/pdf-form-basic/preview/blueprint.png" width="160" alt="Certificate with letterhead and signature"></a> | [Certificate with letterhead and signature](format-samples/pdf-form-basic/) | Basic | Business documents | 50 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/pdf-form-basic/certificate-with-letterhead-and-signature.pdf-form.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/pdf-form-basic/certificate-with-letterhead-and-signature-data.zip) | [Preview](format-samples/pdf-form-basic/README.md) |
| <a href="format-samples/pdf-form-intermediate/"><img src="format-samples/pdf-form-intermediate/preview/blueprint.png" width="160" alt="Payment receipt that adds up"></a> | [Payment receipt that adds up](format-samples/pdf-form-intermediate/) | Intermediate | Business documents | 50 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/pdf-form-intermediate/payment-receipt-that-adds-up.pdf-form.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/pdf-form-intermediate/payment-receipt-that-adds-up-data.zip) | [Preview](format-samples/pdf-form-intermediate/README.md) |
| <a href="format-samples/pdf-form-advanced/"><img src="format-samples/pdf-form-advanced/preview/blueprint.png" width="160" alt="Invoice with detail lines and totals"></a> | [Invoice with detail lines and totals](format-samples/pdf-form-advanced/) | Advanced | Business documents | 50 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/pdf-form-advanced/invoice-with-detail-lines-and-totals.pdf-form.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/pdf-form-advanced/invoice-with-detail-lines-and-totals-data.zip) | [Preview](format-samples/pdf-form-advanced/README.md) |

[↑ Top](#catalog-all-datasets-and-blueprints)

## Log

| | Dataset | Level | Domain | Rows | Blueprint | Data | Preview |
|---|---|---|---|---|---|---|---|
| <a href="format-samples/log-basic/"><img src="format-samples/log-basic/preview/blueprint.png" width="160" alt="Lines with a stable format"></a> | [Lines with a stable format](format-samples/log-basic/) | Basic | Web server | 1,000 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/log-basic/lines-with-a-stable-format.log.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/log-basic/data/lines-with-a-stable-format.log) | [Preview](format-samples/log-basic/README.md) |
| <a href="format-samples/log-intermediate/"><img src="format-samples/log-intermediate/preview/blueprint.png" width="160" alt="Web server with requests"></a> | [Web server with requests](format-samples/log-intermediate/) | Intermediate | Web server | 1,000 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/log-intermediate/web-server-with-requests.log.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/log-intermediate/data/web-server-with-requests.log) | [Preview](format-samples/log-intermediate/README.md) |
| <a href="format-samples/log-advanced/"><img src="format-samples/log-advanced/preview/blueprint.png" width="160" alt="Incident with a burst of errors"></a> | [Incident with a burst of errors](format-samples/log-advanced/) | Advanced | Web server | 1,800 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/log-advanced/incident-with-a-burst-of-errors.log.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/log-advanced/data/incident-with-a-burst-of-errors.log) | [Preview](format-samples/log-advanced/README.md) |

[↑ Top](#catalog-all-datasets-and-blueprints)

## Fixed width

| | Dataset | Level | Domain | Rows | Blueprint | Data | Preview |
|---|---|---|---|---|---|---|---|
| <a href="format-samples/fixed-width-basic/"><img src="format-samples/fixed-width-basic/preview/blueprint.png" width="160" alt="Columns in their place"></a> | [Columns in their place](format-samples/fixed-width-basic/) | Basic | Banking | 1,000 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/fixed-width-basic/columns-in-their-place.fixed-width.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/fixed-width-basic/data/columns-in-their-place.txt) | [Preview](format-samples/fixed-width-basic/README.md) |
| <a href="format-samples/fixed-width-intermediate/"><img src="format-samples/fixed-width-intermediate/preview/blueprint.png" width="160" alt="Records that make sense"></a> | [Records that make sense](format-samples/fixed-width-intermediate/) | Intermediate | Banking | 1,000 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/fixed-width-intermediate/records-that-make-sense.fixed-width.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/fixed-width-intermediate/data/records-that-make-sense.txt) | [Preview](format-samples/fixed-width-intermediate/README.md) |
| <a href="format-samples/fixed-width-advanced/"><img src="format-samples/fixed-width-advanced/preview/blueprint.png" width="160" alt="Complete bank export"></a> | [Complete bank export](format-samples/fixed-width-advanced/) | Advanced | Banking | 1,000 | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/fixed-width-advanced/complete-bank-export.fixed-width.iximx) | [⬇ data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/fixed-width-advanced/data/complete-bank-export.txt) | [Preview](format-samples/fixed-width-advanced/README.md) |

[↑ Top](#catalog-all-datasets-and-blueprints)
