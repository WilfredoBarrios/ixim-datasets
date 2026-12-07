# Orders with totals

The orders API QA team needs orders whose totals match their lines to the cent.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/json-intermediate/orders-with-totals.json.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/json-intermediate/data/orders-with-totals.json)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

First record:

```json
{
  "pedido_id": 1001,
  "fecha_pedido": "2026-11-24",
  "cliente": "Josefina Armas",
  "segmento": "Estándar",
  "lineas": [
    {
      "producto": "Laptop",
      "cantidad": 1,
      "precio_unitario": 1199,
      "descuento_pct": 0,
      "importe": 1199.0
    },
    {
      "producto": "Laptop",
      "cantidad": 1,
      "precio_unitario": 1199,
      "descuento_pct": 0,
      "importe": 1199.0
    }
  ],
  "subtotal": 2398.0,
  "impuesto": 383.68,
  "total": 2781.68,
  "articulos": 2
}
```

## Details

| | |
|---|---|
| Format | JSON |
| Level | Intermediate |
| Domain | E-commerce orders |
| Rows | 1,000 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

The orders API QA team needs orders whose totals match their lines to the cent. By hand, a subtotal that doesn't add up its lines or a discount that changes from line to line makes tests fail for the wrong reason. Here every total comes from its lines.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Intermediate** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 2 |
| Fields | 21 |
| Relations | 3 |
| Messenger pairs | 3 |
| Formulas | 6 |
| Noisy fields and error scenarios | 0 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Structured → JSON** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
