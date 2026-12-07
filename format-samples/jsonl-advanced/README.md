# Ingestion with broken lines

A single line with truncated JSON stops the ingestion of millions of events, and a schema change halfway through the file breaks the data lake's automatic inference. ⚠ **Contains intentional noise.**

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/jsonl-advanced/ingestion-with-broken-lines.jsonl.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/jsonl-advanced/data/ingestion-with-broken-lines.jsonl)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

First record:

```json
{
  "evento_id": "5fa1611a-3ba4-45ac-ad10-c3f1b9432480",
  "usuario_id": 3578,
  "tipo_evento": "agregar_carrito",
  "plataforma": "Web",
  "version_app": "web-2026.11",
  "fecha_hora": "2026-11-03T15:21:43",
  "dispositivo": "Chrome",
  "sesion_id": "456791d3-c7b3-48fb-9b79-995664c680fe",
  "producto": "Funda para celular",
  "monto": null,
  "busqueda": null,
  "canal_adquisicion": "anuncio",
  "contexto": {
    "ciudad": "Querétaro",
    "region": "Querétaro"
  },
  "etiquetas": [
    "nuevo_usuario",
    "nuevo_usuario",
    "recurrente"
  ],
  "experimento": "control",
  "latencia_ms": 361,
  "exito": true
}
```

## Details

| | |
|---|---|
| Format | JSON Lines |
| Level | Advanced |
| Domain | App events |
| Rows | 1,000 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

A single line with truncated JSON stops the ingestion of millions of events, and a schema change halfway through the file breaks the data lake's automatic inference. The data team needs files with those defects on purpose to test that the pipeline isolates them and keeps going.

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
2. In Ixim, go to **Structured → JSONL** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
