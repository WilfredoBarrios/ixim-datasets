# Services with clear types

YAML · basic · Ixim Catalog format sample (data in Spanish, `es_MX`).

A platform team starts its local environments from a YAML file of services, and a value like NO or on is read as a boolean by accident, or a port arrives as text. The environment doesn't come up and the morning is lost. This file brings clean, consistent types.

- Integers, booleans and strings with their type; strings are quoted, so NO or on never turn into booleans.
- Service → port: each service has its own (8001 to 8005).
- Version in semantic format (for example, 1.4.12).

Open `services-with-clear-types.yaml.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
