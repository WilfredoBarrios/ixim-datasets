> **Contains intentional dirty data:** blank rows 1.0%; broken formula 1.0%; duplicates 2.0%; hidden rows 2.0%.
# Two-sheet audit workbook

XLSX · advanced · Ixim Catalog format sample (data in Spanish, `es_MX`).

An auditor receives a workbook with customers and quotes and must detect duplicates, blank rows, broken formulas and hidden rows nobody sees. To test their tool they need a workbook full of those known problems, on consistent data.

- Two sheets, “Customers” and “Quotes”, each with its own relations and group letters.
- Error scenarios in “Quotes”: duplicates by quote_id (2%), blank rows (1%), broken formula in the total (1%) and hidden rows (2%).
- Product → quantity, price and volume discount; date → validity and status.

Open `two-sheet-audit-workbook.xlsx.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
