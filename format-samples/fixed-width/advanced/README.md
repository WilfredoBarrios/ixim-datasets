# Complete bank export

Fixed width · advanced · Ixim Catalog format sample (data in Spanish, `es_MX`).

A bank processes payroll batches in a fixed-position format with many fields, and one misplaced column rejects the whole batch. The team wants to test its load with a consistent batch that has the format's quirks.

- Calculated net pay: salary + bonus − deduction.
- Different widths and accents measured in characters, not bytes.
- Account and cost center with their format; the record width shows in the preview.

Open `complete-bank-export.fixed-width.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
