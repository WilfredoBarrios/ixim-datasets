# Events that make sense

The product team analyzes purchase and search events, but the test data mixes everything up: “search” events with an amount, or “purchase” without a product.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/jsonl-intermediate/events-that-make-sense.jsonl.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/jsonl-intermediate/data/events-that-make-sense.jsonl)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

## Data preview

First record:

```json
{
  "evento_id": "cb06e8f6-b3a2-4284-b4c7-0663817979e5",
  "usuario_id": 4966,
  "tipo_evento": "ver_producto",
  "plataforma": "Web",
  "version_app": "web-2026.11",
  "fecha_hora": "2026-10-26T22:27:38",
  "dispositivo": "Chrome",
  "sesion_id": "d57b5ecb-4e42-43b4-8322-e12fcd14a30c",
  "producto": "Protector de pantalla",
  "monto": null,
  "busqueda": null,
  "canal_adquisicion": "anuncio"
}
```

## Details

| | |
|---|---|
| Format | JSON Lines |
| Level | Intermediate |
| Domain | App events |
| Rows | 1,000 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

The product team analyzes purchase and search events, but the test data mixes everything up: “search” events with an amount, or “purchase” without a product. Analytics queries return nonsense. Here the event type decides which fields carry a value.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Intermediate** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 1 |
| Fields | 12 |
| Relations | 5 |
| Messenger pairs | 0 |
| Formulas | 0 |
| Noisy fields and error scenarios | 0 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Structured → JSONL** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
