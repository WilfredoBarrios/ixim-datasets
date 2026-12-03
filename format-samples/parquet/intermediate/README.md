# Sales with totals and real nulls

Parquet · intermediate · Ixim Catalog format sample (data in Spanish, `es_MX`).

The analytics team calculates revenue and can't trust columns where the sales rep is missing for no reason or the total doesn't match units × price. Here the total is calculated and nulls are real nulls, with a business reason.

- Calculated total: units × price × (100 − discount) / 100.
- Promotion → discount: no promotion, 0%.
- Store → channel and sales rep: the online store has no sales rep (real null).

Open `sales-with-totals-and-real-nulls.parquet.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
