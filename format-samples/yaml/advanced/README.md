> **Contains intentional dirty data:** broken syntax 1.0%; duplicates 2.0%; inconsistent type 2.0%; missing extra 2.0%.
# Faulty manifests

YAML · advanced · Ixim Catalog format sample (data in Spanish, `es_MX`).

A deployment pipeline was never tested against broken manifests, and the first YAML with bad indentation or a repeated key stops the whole deployment. The SRE team needs a batch with those known errors, on configurations that are otherwise correct.

- YAML error scenarios: broken syntax (1%), inconsistent type (2%), missing or extra elements (2%) and duplicates by service (2%).
- Nested objects and lists: health (path, interval and retries) and infrastructure dependencies.
- Service → owning team.

Open `faulty-manifests.yaml.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
