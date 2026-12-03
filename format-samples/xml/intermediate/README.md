# Invoices that add up

XML · intermediate · Ixim Catalog format sample (data in Spanish, `es_MX`).

The billing team needs test invoices whose subtotal, tax and total add up, with due dates after the issue date and void invoices with their reason. Random data breaks those rules and tests fail without anyone knowing why.

- Detail lines (1 to 4): the product decides quantity and price. Messenger fields: the subtotal adds the lines and the invoice currency goes down to every line; tax and total are calculated.
- Currency → tax: 12% in the local currency; 0% in foreign currency (export).
- Status → void reason (only if void); the due date is 15 to 60 days after issue.

Open `invoices-that-add-up.xml.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
