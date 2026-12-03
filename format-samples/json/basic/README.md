# Customer fixture with stable types

JSON · basic · Ixim Catalog format sample (data in Spanish, `es_MX`).

An API developer needs a customer file for tests, and hand-made fixtures change type from one record to the next: a number here, text there, a null where it shouldn't be. The strict deserializer fails and nobody knows whether it's the API or the file. This JSON has the same type in every field of every record.

- UUID identifiers, ISO 8601 dates and the same type in every field of every record.
- Sex → name, and the email comes from that same name.
- Segment with real proportions: 70% Standard, 25% Premium, 5% Business.

Open `customer-fixture-with-stable-types.json.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
