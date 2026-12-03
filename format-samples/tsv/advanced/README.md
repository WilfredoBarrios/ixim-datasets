> **Contains intentional dirty data:** duplicates 2.0%; malformed 2.0%; noise on codigo_barras (nulls 3.0%); noise on observaciones (nulls 40.0%).
# Export from a legacy system

TSV · advanced · Ixim Catalog format sample (data in Spanish, `es_MX`).

The lab system exports TSV with broken rows, the odd repeated sample and missing barcodes. Your ETL has to survive all of it without losing a single sample. This dataset reproduces those defects at the proportions you control, on results that are otherwise consistent.

- TSV error scenarios: rows duplicated by sample_id (2%) and malformed rows (2%).
- Controlled noise: empty barcodes (3%) and empty remarks (40%).
- Formula: out_of_range compares the value with its analyte's reference limit.

Open `export-from-a-legacy-system.tsv.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
