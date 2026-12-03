# Orders with totals

JSON · intermediate · Ixim Catalog format sample (data in Spanish, `es_MX`).

The orders API QA team needs orders whose totals match their lines to the cent. By hand, a subtotal that doesn't add up its lines or a discount that changes from line to line makes tests fail for the wrong reason. Here every total comes from its lines.

- Two levels: the order and its lines (1 to 5); the product decides quantity and list price.
- Messenger fields going up: the subtotal adds the line amounts and «items» counts the lines.
- Messenger field going down: the customer's segment reaches every line and decides its discount (Business 15%, Premium 10%).

Open `orders-with-totals.json.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
