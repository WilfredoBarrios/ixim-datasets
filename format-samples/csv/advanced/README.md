> **Contains intentional dirty data:** blank rows 1.0%; duplicates 3.0%; malformed 2.0%; noise on notas (nulls 30.0%); noise on telefono (nulls 5.0%).
# Importer under attack

CSV · advanced · Ixim Catalog format sample (data in Spanish, `es_MX`).

An online store's data team receives thousands of orders by CSV every night. One duplicated row, an extra column or a blank line stops the load halfway and leaves the database inconsistent. This file brings those defects on purpose, at a percentage you choose, on data that is otherwise consistent.

- Error scenarios: rows duplicated by order_id (3%), malformed rows (2%) and blank lines (1%).
- Controlled noise: empty phones (5%) and empty notes (30%).
- Auxiliary field: sex decides the name without being written to the file, and the email comes from that same name.

Open `importer-under-attack.csv.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
