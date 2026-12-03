# Types that travel intact

Parquet · basic · Ixim Catalog format sample (data in Spanish, `es_MX`).

A data engineer exports sales to a data lake, and the CSV files lose their types: amounts lose precision and dates become text. This Parquet keeps exact decimals and dates with their type.

- Decimals with their precision (decimal128), date32 dates and int64 integers.
- Product → units and unit price.
- Compression chosen in the tab.

Open `types-that-travel-intact.parquet.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
