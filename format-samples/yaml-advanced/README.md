# Faulty manifests

A deployment pipeline was never tested against broken manifests, and the first YAML with bad indentation or a repeated key stops the whole deployment. ⚠ **Contains intentional noise.**

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/yaml-advanced/faulty-manifests.yaml.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/yaml-advanced/data/faulty-manifests.yaml)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

## Data preview

First record:

```yaml
servicio: notificaciones
ambiente: pruebas
puerto: 8004
activo: false
version: 2.23.36
responsable: Héctor Barragán
replicas: 2
nivel_log: INFO
tls: true
timeout_s: 16
region: us-east-1
cpu_limite_m: 131
memoria_mb: 196
salud:
  ruta: /health
  intervalo_s: 60
  reintentos: 4
dependencias:
- redis
equipo: plataforma
```

## Details

| | |
|---|---|
| Format | YAML |
| Level | Advanced |
| Domain | DevOps config |
| Rows | 300 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

A deployment pipeline was never tested against broken manifests, and the first YAML with bad indentation or a repeated key stops the whole deployment. The SRE team needs a batch with those known errors, on configurations that are otherwise correct.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Advanced** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 2 |
| Fields | 20 |
| Relations | 8 |
| Messenger pairs | 0 |
| Formulas | 0 |
| Noisy fields and error scenarios | 4 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Structured → YAML** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
