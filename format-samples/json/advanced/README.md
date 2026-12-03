> **Contains intentional dirty data:** broken syntax 1.0%; duplicates 2.0%; inconsistent type 2.0%; missing extra 2.0%.
# Customer with orders and lines

JSON · advanced · Ixim Catalog format sample (data in Spanish, `es_MX`).

The integrations team builds a service that receives customers with their orders and each order's lines in a single JSON, and must handle valid files, but broken ones too. This one brings three levels with totals that add up end to end and errors at the percentage you decide.

- Chain of messenger fields: line amounts go up to each order's total, and the order totals go up to what the customer has spent.
- JSON error scenarios: broken syntax (1%), inconsistent type (2%), missing or extra elements (2%) and duplicates by customer_id (2%).
- Relations: sex decides the name and email (without being written); the order date decides delivery, status and rating; the product decides quantity and price.

Open `customer-with-orders-and-lines.json.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
