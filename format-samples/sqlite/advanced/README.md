# Multi-table database with integrity

SQLite · advanced · Ixim Catalog format sample (data in Spanish, `es_MX`).

The team tests the app's sync against a database with three tables, foreign keys and consistent empty values, and wants a file that opens without errors. Building it by hand is slow and error-prone.

- Three tables with referential integrity: inspectors, sites and visits; how many visits each inspector has goes up with a messenger field (“assigned_visits”).
- Sites: the state matches the city, and the site’s risk goes down to each visit with a messenger field (“visit_risk”).
- Verifiable with PRAGMA integrity_check and foreign_key_check.

Open `multi-table-database-with-integrity.sqlite.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
