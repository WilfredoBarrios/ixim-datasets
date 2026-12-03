# Schema ready to migrate

SQL · advanced · Ixim Catalog format sample (data in Spanish, `es_MX`).

The team is migrating a database and needs a three-table schema with believable data, to test the different dialects and verify that the constraints hold. Writing it by hand, with its keys and ranges, takes days.

- Three tables with primary and foreign keys: customers, products and orders; each customer’s total spent goes up from their orders with a messenger field (“total_spent”).
- Products: the name decides the category and the price.
- Orders: the unit price is the list price that goes down from the product (messenger field); the date decides the estimated delivery and the status; the total applies the discount.

Open `schema-ready-to-migrate.sql.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
