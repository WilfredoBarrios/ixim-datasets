# Quotes that add up

XLSX · intermediate · Ixim Catalog format sample (data in Spanish, `es_MX`).

The ERP's test quotes have discounts that don't match the customer type, validity dates before the quote and statuses that don't match the dates. The consultant loses hours chasing false errors. Here everything adds up: if something fails, it's the system.

- Segment → discount: Government, Corporate and SMB each have their range.
- Date → validity and status: validity ends 15 to 45 days later; an “Open” quote is still valid and an “Expired” one has already expired.
- Calculated subtotal and total: the total applies the discount.

Open `quotes-that-add-up.xlsx.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
