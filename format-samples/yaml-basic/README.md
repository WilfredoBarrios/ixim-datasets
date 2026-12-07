# Services with clear types

A platform team starts its local environments from a YAML file of services, and a value like NO or on is read as a boolean by accident, or a port arrives as text.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/yaml-basic/services-with-clear-types.yaml.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/yaml-basic/data/services-with-clear-types.yaml)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

First record:

```yaml
servicio: pagos
ambiente: pruebas
puerto: 8002
activo: false
version: 2.77.10
responsable: Fabiola Vélez
```

## Details

| | |
|---|---|
| Format | YAML |
| Level | Basic |
| Domain | DevOps config |
| Rows | 300 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

A platform team starts its local environments from a YAML file of services, and a value like NO or on is read as a boolean by accident, or a port arrives as text. The environment doesn't come up and the morning is lost. This file brings clean, consistent types.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Basic** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 1 |
| Fields | 6 |
| Relations | 1 |
| Messenger pairs | 0 |
| Formulas | 0 |
| Noisy fields and error scenarios | 0 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Structured → YAML** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
