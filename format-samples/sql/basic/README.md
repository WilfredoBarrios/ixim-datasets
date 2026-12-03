# A script that runs the first time

SQL · basic · Ixim Catalog format sample (data in Spanish, `es_MX`).

A developer needs to populate a test database for their store, and hand-written scripts fail: an extra comma, an unquoted string, a type that doesn't exist in their engine. This script creates the table and fills it with properly escaped values.

- CREATE TABLE with a primary key and PostgreSQL types (switch to MySQL or SQL Server in the tab).
- Strings with apostrophes and accents correctly escaped.
- Sex → name, and the email comes from that same name.

Open `a-script-that-runs-the-first-time.sql.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
