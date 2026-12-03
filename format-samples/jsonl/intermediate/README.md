# Events that make sense

JSONL · intermediate · Ixim Catalog format sample (data in Spanish, `es_MX`).

The product team analyzes purchase and search events, but the test data mixes everything up: “search” events with an amount, or “purchase” without a product. Analytics queries return nonsense. Here the event type decides which fields carry a value.

- Event type → product, amount and search query: each appears only where it belongs (null in the rest).
- Platform → version and device: an iPhone never shows up on Android.
- Sessions identifiable by UUID.

Open `events-that-make-sense.jsonl.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
