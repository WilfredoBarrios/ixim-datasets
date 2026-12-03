# Configuration per environment

YAML · intermediate · Ixim Catalog format sample (data in Spanish, `es_MX`).

Development and production aren't configured the same: production has more replicas, TLS enabled and WARN logs. Random test files mix DEBUG in production and a single replica on a critical cluster. Here the environment decides how each service is configured.

- Environment → replicas, log level, TLS and timeout: production has 3 to 6 replicas, TLS enabled and WARN or INFO logs.
- Service → port, CPU and memory.
- Development, always at DEBUG with a single replica.

Open `configuration-per-environment.yaml.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
