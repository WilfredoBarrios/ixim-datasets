# Two tables with a foreign key

SQL · intermediate · Ixim Catalog format sample (data in Spanish, `es_MX`).

The backend team needs related customers and orders: every order must point to an existing customer, and delivery can't come before the order. With hand-made data, the foreign key constraint fails or the data makes no sense.

- A foreign key that always points to an existing customer.
- The order date decides the estimated delivery and the status; the customer's signup comes before all orders.
- The total is calculated: quantity × price × (100 − discount) / 100.

Open `two-tables-with-a-foreign-key.sql.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
