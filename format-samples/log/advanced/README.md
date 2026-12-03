# Incident with a burst of errors

Log · advanced · Ixim Catalog format sample (data in Spanish, `es_MX`).

A security and operations team rehearses incident detection: it needs a log excerpt where a service produces a burst of errors within minutes. Building it by hand with temporal sense takes hours.

- 1,800 ERROR-level lines, one per second: 30 minutes of incident.
- Error messages from the payment service: timeouts, refused connections, rolled-back transactions.
- A single affected component, consistent with all its messages.

Open `incident-with-a-burst-of-errors.log.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
