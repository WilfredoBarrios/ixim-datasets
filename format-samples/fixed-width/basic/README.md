# Columns in their place

Fixed width · basic · Ixim Catalog format sample (data in Spanish, `es_MX`).

A legacy system only reads files where each field takes exact positions: a one-character shift moves all the data. This file respects every position, padding and aligning as the system requires.

- Each column with a defined width and alignment; numbers on the right.
- The identifier padded with zeros (000001).
- Positions measured in characters: accents don't shift the columns.

Open `columns-in-their-place.fixed-width.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
