> **Contains intentional dirty data:** broken syntax 1.0%; duplicates 2.0%; inconsistent type 2.0%; missing extra 2.0%.
# Ingestion with broken lines

JSONL · advanced · Ixim Catalog format sample (data in Spanish, `es_MX`).

A single line with truncated JSON stops the ingestion of millions of events, and a schema change halfway through the file breaks the data lake's automatic inference. The data team needs files with those defects on purpose to test that the pipeline isolates them and keeps going.

- JSONL error scenarios: broken syntax (1%), inconsistent type (2%), missing or extra elements (2%) and duplicates by event_id (2%).
- Objects and lists in each line: context (city and its state) and tags.
- The platform decides latency, and the event type, the success rate.

Open `ingestion-with-broken-lines.jsonl.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
