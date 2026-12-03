# Catalog

Generated from each folder's `metadata.json`. Every dataset is fictional and licensed CC BY 4.0. Status: **preview** (v0.1.0) — datasets will be regenerated with the public release of Ixim Studio.

## Domain cases

| Dataset | Formats | Audience | Level | Rows | Data locale | Dirty data |
|---|---|---|---|---|---|---|
| [Dirty Data Lab](datasets/02-dirty-data-lab/) | csv, xlsx | data-science, teachers, qa | intermediate | orders: 1,000 | `en_US` | yes |
| [Complete Store](datasets/01-complete-store/) | sql, sqlite | developers, qa, teachers, data-science | advanced | regiones: 4, empleados: 10, promociones: 8, productos: 25, clientes: 120, pedidos: 480, lineas: 1,920, pagos: 720 | `es_MX` | yes |

## Templates

| Dataset | Formats | Audience | Level | Rows | Data locale | Dirty data |
|---|---|---|---|---|---|---|
| [Blank Blueprint](templates/blank-blueprint/) | csv | developers, qa, teachers, data-science | basic | rows: 10 | `en_US` | no |

## Format samples

| Dataset | Formats | Audience | Level | Rows | Data locale | Dirty data |
|---|---|---|---|---|---|---|
| [Codes Excel won't destroy](format-samples/csv/basic/) | csv | qa, developers | basic | codes-excel-wont-destroy: 1,000 | `es_MX` | no |
| [Orders that add up](format-samples/csv/intermediate/) | csv | qa, developers | intermediate | orders-that-add-up: 1,000 | `es_MX` | no |
| [Importer under attack](format-samples/csv/advanced/) | csv | qa, developers | advanced | importer-under-attack: 1,000 | `es_MX` | yes |
| [Columns in their place](format-samples/fixed-width/basic/) | fixed-width | qa, developers | basic | columns-in-their-place: 1,000 | `es_MX` | no |
| [Records that make sense](format-samples/fixed-width/intermediate/) | fixed-width | qa, developers | intermediate | records-that-make-sense: 1,000 | `es_MX` | no |
| [Complete bank export](format-samples/fixed-width/advanced/) | fixed-width | qa, developers | advanced | complete-bank-export: 1,000 | `es_MX` | no |
| [Customer fixture with stable types](format-samples/json/basic/) | json | developers, qa | basic | customer-fixture-with-stable-types: 1,000 | `es_MX` | no |
| [Orders with totals](format-samples/json/intermediate/) | json | developers, qa | intermediate | orders-with-totals: 1,000 | `es_MX` | no |
| [Customer with orders and lines](format-samples/json/advanced/) | json | developers, qa | advanced | customer-with-orders-and-lines: 1,000 | `es_MX` | yes |
| [Events line by line](format-samples/jsonl/basic/) | jsonl | developers, data-science | basic | events-line-by-line: 1,000 | `es_MX` | no |
| [Events that make sense](format-samples/jsonl/intermediate/) | jsonl | developers, data-science | intermediate | events-that-make-sense: 1,000 | `es_MX` | no |
| [Ingestion with broken lines](format-samples/jsonl/advanced/) | jsonl | developers, data-science | advanced | ingestion-with-broken-lines: 1,000 | `es_MX` | yes |
| [Lines with a stable format](format-samples/log/basic/) | log | developers, qa | basic | lines-with-a-stable-format: 1,000 | `es_MX` | no |
| [Web server with requests](format-samples/log/intermediate/) | log | developers, qa | intermediate | web-server-with-requests: 1,000 | `es_MX` | no |
| [Incident with a burst of errors](format-samples/log/advanced/) | log | developers, qa | advanced | incident-with-a-burst-of-errors: 1,800 | `es_MX` | no |
| [Numeric matrix ready to load](format-samples/numpy/basic/) | numpy | data-science | basic | numeric-matrix-ready-to-load: 1,000 | `es_MX` | no |
| [Features and label](format-samples/numpy/intermediate/) | numpy | data-science | intermediate | features-and-label: 1,000 | `es_MX` | no |
| [A set with dates and missing values](format-samples/numpy/advanced/) | numpy | data-science | advanced | a-set-with-dates-and-missing-values: 1,000 | `es_MX` | no |
| [Types that travel intact](format-samples/parquet/basic/) | parquet | data-science | basic | types-that-travel-intact: 1,000 | `es_MX` | no |
| [Sales with totals and real nulls](format-samples/parquet/intermediate/) | parquet | data-science | intermediate | sales-with-totals-and-real-nulls: 1,000 | `es_MX` | no |
| [A noisy batch to train and clean](format-samples/parquet/advanced/) | parquet | data-science | advanced | a-noisy-batch-to-train-and-clean: 1,000 | `es_MX` | yes |
| [Clean, readable table](format-samples/pdf/basic/) | pdf | qa | basic | clean-readable-table: 25 | `es_MX` | no |
| [Transactions that add up](format-samples/pdf/intermediate/) | pdf | qa | intermediate | transactions-that-add-up: 100 | `es_MX` | no |
| [Batch with cards and pagination](format-samples/pdf/advanced/) | pdf | qa | advanced | batch-with-cards-and-pagination: 200 | `es_MX` | no |
| [Certificate with letterhead and signature](format-samples/pdf-form/basic/) | pdf-form | qa, developers | basic | Constancia con membrete y firma: 50 | `es_MX` | no |
| [Payment receipt that adds up](format-samples/pdf-form/intermediate/) | pdf-form | qa, developers | intermediate | Recibo de pago que cuadra: 50 | `es_MX` | no |
| [Invoice with detail lines and totals](format-samples/pdf-form/advanced/) | pdf-form | qa, developers | advanced | Factura con líneas de detalle y totales: 50 | `es_MX` | no |
| [A script that runs the first time](format-samples/sql/basic/) | sql | developers, teachers | basic | clientes: 200 | `es_MX` | no |
| [Two tables with a foreign key](format-samples/sql/intermediate/) | sql | developers, teachers | intermediate | clientes: 200, pedidos: 600 | `es_MX` | no |
| [Schema ready to migrate](format-samples/sql/advanced/) | sql | developers, teachers | advanced | clientes: 200, productos: 50, pedidos: 600 | `es_MX` | no |
| [A database ready to open](format-samples/sqlite/basic/) | sqlite | developers, teachers | basic | inspectores: 40 | `es_MX` | no |
| [Visits that make sense](format-samples/sqlite/intermediate/) | sqlite | developers, teachers | intermediate | inspectores: 40, visitas: 600 | `es_MX` | no |
| [Multi-table database with integrity](format-samples/sqlite/advanced/) | sqlite | developers, teachers | advanced | inspectores: 40, sitios: 80, visitas: 600 | `es_MX` | no |
| [Results ready for your pipeline](format-samples/tsv/basic/) | tsv | data-science, qa | basic | results-ready-for-your-pipeline: 1,000 | `es_MX` | no |
| [Samples that make sense](format-samples/tsv/intermediate/) | tsv | data-science, qa | intermediate | samples-that-make-sense: 1,000 | `es_MX` | no |
| [Export from a legacy system](format-samples/tsv/advanced/) | tsv | data-science, qa | advanced | export-from-a-legacy-system: 1,000 | `es_MX` | yes |
| [Sales sheet with real types](format-samples/xlsx/basic/) | xlsx | qa, teachers | basic | Cotizaciones: 1,000 | `es_MX` | no |
| [Quotes that add up](format-samples/xlsx/intermediate/) | xlsx | qa, teachers | intermediate | Cotizaciones: 1,000 | `es_MX` | no |
| [Two-sheet audit workbook](format-samples/xlsx/advanced/) | xlsx | qa, teachers | advanced | Clientes: 200, Cotizaciones: 1,000 | `es_MX` | yes |
| [Special characters without surprises](format-samples/xml/basic/) | xml | developers, qa | basic | special-characters-without-surprises: 1,000 | `es_MX` | no |
| [Invoices that add up](format-samples/xml/intermediate/) | xml | developers, qa | intermediate | invoices-that-add-up: 1,000 | `es_MX` | no |
| [B2B messages against a schema](format-samples/xml/advanced/) | xml | developers, qa | advanced | b2b-messages-against-a-schema: 1,000 | `es_MX` | yes |
| [Services with clear types](format-samples/yaml/basic/) | yaml | developers | basic | services-with-clear-types: 300 | `es_MX` | no |
| [Configuration per environment](format-samples/yaml/intermediate/) | yaml | developers | intermediate | configuration-per-environment: 300 | `es_MX` | no |
| [Faulty manifests](format-samples/yaml/advanced/) | yaml | developers | advanced | faulty-manifests: 300 | `es_MX` | yes |
