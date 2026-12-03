> **Contains intentional dirty data:** broken markup 1.0%; duplicates 2.0%; extra element 1.0%; missing element 2.0%.
# B2B messages against a schema

XML · advanced · Ixim Catalog format sample (data in Spanish, `es_MX`).

An enterprise message queue stops when an invoice arrives with a missing element, a duplicated node or an unclosed tag. The middleware team needs a batch with those known errors to test validation and quarantine, on invoices that are otherwise correct.

- Summary package (messenger field): line subtotals go up to the invoice; their sum is the total and their average, the average per line. The currency goes down to every line.
- Lines: the product decides quantity and price; the line subtotal is calculated.
- XML error scenarios: broken markup (1%), missing (2%) or extra (1%) element and duplicates by invoice_id (2%).

Open `b2b-messages-against-a-schema.xml.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
