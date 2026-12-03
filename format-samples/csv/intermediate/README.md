# Orders that add up

CSV · intermediate · Ixim Catalog format sample (data in Spanish, `es_MX`).

An online store's QA team must test the module that imports orders from CSV files. With random data, tests fail for the wrong reason: a cancelled order with a rating, a delivery before the order, or a “Business” customer paying cash. Here every order is logically correct, so any failure belongs to the importer.

- Product → quantity and price: each product has its real range.
- Segment → discount, free shipping and payment method: “Business” only pays by bank transfer.
- Date → status and rating: an order from over a month ago has been delivered and rated; one from this week is still pending or shipped. Only delivered orders carry a rating.

Open `orders-that-add-up.csv.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
