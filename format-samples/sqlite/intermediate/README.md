# Visits that make sense

SQLite · intermediate · Ixim Catalog format sample (data in Spanish, `es_MX`).

Each inspector makes visits, and the app must show the outcome and end time only for completed visits. With random data there are pending visits with an outcome or end times before the start. Here every visit is consistent.

- A visits table with a foreign key to the inspector; the inspector’s zone goes down to each visit with a messenger field (“visit_zone”).
- Date → status, outcome and end time: past visits are completed; last week's, cancelled; future ones, pending.
- Only completed visits have an outcome and end time (real NULL in the rest).

Open `visits-that-make-sense.sqlite.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
