# Configuration per environment

Development and production aren't configured the same: production has more replicas, TLS enabled and WARN logs.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/yaml-intermediate/configuration-per-environment.yaml.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/yaml-intermediate/data/configuration-per-environment.yaml)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

First record:

```yaml
servicio: busqueda
ambiente: produccion
puerto: 8005
activo: false
version: 1.96.74
responsable: Leonor Pacheco
replicas: 5
nivel_log: INFO
tls: true
timeout_s: 15
region: sa-east-1
cpu_limite_m: 544
memoria_mb: 1648
```

## Details

| | |
|---|---|
| Format | YAML |
| Level | Intermediate |
| Domain | DevOps config |
| Rows | 300 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

Development and production aren't configured the same: production has more replicas, TLS enabled and WARN logs. Random test files mix DEBUG in production and a single replica on a critical cluster. Here the environment decides how each service is configured.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Intermediate** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 1 |
| Fields | 13 |
| Relations | 7 |
| Messenger pairs | 0 |
| Formulas | 0 |
| Noisy fields and error scenarios | 0 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Structured → YAML** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
