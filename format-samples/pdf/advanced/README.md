# Batch with cards and pagination

PDF · advanced · Ixim Catalog format sample (data in Spanish, `es_MX`).

A data extraction project needs many pages with the same structure, with a card per record, to measure how well its OCR reads them. Producing them by hand is unthinkable.

- A card per record (4 per page, in 2 columns) for more fields than fit in a table.
- City → state and postal code; the email comes from the account holder's name.
- 200 records reproducible with a seed.

Open `batch-with-cards-and-pagination.pdf.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
