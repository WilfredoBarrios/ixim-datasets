# Events line by line

A data engineer feeds an ingestion pipeline that expects one valid JSON per line.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/jsonl-basic/events-line-by-line.jsonl.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/jsonl-basic/data/events-line-by-line.jsonl)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

## Data preview

First record:

```json
{
  "evento_id": "83dea515-7249-40e0-9939-c4060056cc16",
  "usuario_id": 332,
  "tipo_evento": "ver_producto",
  "plataforma": "iOS",
  "version_app": "ios-5.2.0",
  "fecha_hora": "2026-11-19T23:33:19"
}
```

## Details

| | |
|---|---|
| Format | JSON Lines |
| Level | Basic |
| Domain | App events |
| Rows | 1,000 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

A data engineer feeds an ingestion pipeline that expects one valid JSON per line. Hand-made test files break with an unescaped line break or an extra comma. Here every line is a valid event with the same types.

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
2. In Ixim, go to **Structured → JSONL** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
