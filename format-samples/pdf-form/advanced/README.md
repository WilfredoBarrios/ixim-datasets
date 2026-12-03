# Invoice with detail lines and totals

PDF Form · advanced · Ixim Catalog format sample (data in Spanish, `es_MX`).

The billing team needs hundreds of test invoices with a header, several product lines, totals that add up and a signature, to train its document reading system. Making them by hand takes days and the totals never match. Here every invoice brings its lines and its calculated totals.

- A detail region repeated for each line (1 to 8), with no repeated products.
- Document calculations: subtotal = sum of lines; 12 % VAT; total.
- Each product has its list price and its quantity range.

Open `invoice-with-detail-lines-and-totals.pdf-form.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
