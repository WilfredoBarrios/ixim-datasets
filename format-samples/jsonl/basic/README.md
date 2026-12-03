# Events line by line

JSONL · basic · Ixim Catalog format sample (data in Spanish, `es_MX`).

A data engineer feeds an ingestion pipeline that expects one valid JSON per line. Hand-made test files break with an unescaped line break or an extra comma. Here every line is a valid event with the same types.

- One valid JSON per line, no unescaped line breaks.
- UUIDs, integers and ISO 8601 timestamps, each with its type.
- Platform → app version: each platform has its own versions.

Open `events-line-by-line.jsonl.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
