# Customer with orders and lines

The integrations team builds a service that receives customers with their orders and each order's lines in a single JSON, and must handle valid files, but broken ones too. ⚠ **Contains intentional noise.**

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/json-advanced/customer-with-orders-and-lines.json.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/json-advanced/data/customer-with-orders-and-lines.json)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

## Data preview

First record:

```json
{
  "cliente_id": "ae90cb70-cdbc-4293-9016-13816d671029",
  "cliente": "Mónica Matías",
  "correo": "monica.matias@correo.test",
  "segmento": "Estándar",
  "fecha_alta": "2024-01-18",
  "pedidos": [
    {
      "pedido_id": 1001,
      "fecha_pedido": "2026-04-11",
      "fecha_entrega_estimada": "2026-04-20",
      "estado": "Entregado",
      "calificacion": 5,
      "lineas": [
        {
          "producto": "Monitor",
          "cantidad": 3,
          "precio_unitario": 289,
          "importe": 867
        }
      ],
      "total_pedido": 867
    }
  ],
  "total_compras": 867
}
```

## Details

| | |
|---|---|
| Format | JSON |
| Level | Advanced |
| Domain | E-commerce orders |
| Rows | 1,000 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

The integrations team builds a service that receives customers with their orders and each order's lines in a single JSON, and must handle valid files, but broken ones too. This one brings three levels with totals that add up end to end and errors at the percentage you decide.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Advanced** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 3 |
| Fields | 23 |
| Relations | 7 |
| Messenger pairs | 2 |
| Formulas | 3 |
| Noisy fields and error scenarios | 4 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Structured → JSON** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
