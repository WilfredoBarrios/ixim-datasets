# Lines with a stable format

Log · basic · Ixim Catalog format sample (data in Spanish, `es_MX`).

An operations team tests its log analyzer, and production logs carry sensitive data and are hard to reproduce. This log has a fixed, believable format with fictitious data.

- Application template: timestamp, level, component and message.
- Ordered timestamps, one every 30 seconds.
- INFO level with informational messages: no line contradicts its level.

Open `lines-with-a-stable-format.log.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
