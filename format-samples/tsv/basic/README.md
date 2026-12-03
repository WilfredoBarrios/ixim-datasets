# Results ready for your pipeline

TSV · basic · Ixim Catalog format sample (data in Spanish, `es_MX`).

A bioinformatics team receives lab results in tab-separated files and feeds them to a pipeline that tolerates neither mixed types nor decimal commas. Building clean test files by hand takes hours. This one generates results with consistent decimals and dates, ready for the pipeline.

- Two-digit decimals with a decimal point, no scientific notation.
- Analyte → value and unit: glucose in mg/dL between 70 and 130; hemoglobin in g/dL between 11 and 17.
- ISO dates (YYYY-MM-DD), ready for any reader.

Open `results-ready-for-your-pipeline.tsv.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
