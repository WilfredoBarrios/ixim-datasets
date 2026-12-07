# Customer fixture with stable types

An API developer needs a customer file for tests, and hand-made fixtures change type from one record to the next: a number here, text there, a null where it shouldn't be.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/json-basic/customer-fixture-with-stable-types.json.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/json-basic/data/customer-fixture-with-stable-types.json)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

First record:

```json
{
  "cliente_id": "bb1dfc42-38b0-436e-be66-a0876d826383",
  "sexo": "Femenino",
  "cliente": "Cristina Ledesma",
  "correo": "cristina.ledesma@example.net",
  "segmento": "Estándar",
  "fecha_alta": "2024-08-22"
}
```

## Details

| | |
|---|---|
| Format | JSON |
| Level | Basic |
| Domain | E-commerce orders |
| Rows | 1,000 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

An API developer needs a customer file for tests, and hand-made fixtures change type from one record to the next: a number here, text there, a null where it shouldn't be. The strict deserializer fails and nobody knows whether it's the API or the file. This JSON has the same type in every field of every record.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Basic** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 1 |
| Fields | 6 |
| Relations | 2 |
| Messenger pairs | 0 |
| Formulas | 0 |
| Noisy fields and error scenarios | 0 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Structured → JSON** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
