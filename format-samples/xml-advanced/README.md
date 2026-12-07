# B2B messages against a schema

An enterprise message queue stops when an invoice arrives with a missing element, a duplicated node or an unclosed tag. ⚠ **Contains intentional noise.**

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/xml-advanced/b2b-messages-against-a-schema.xml.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/xml-advanced/data/b2b-messages-against-a-schema.xml)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

First record:

```xml
<factura>
  <factura_id>1</factura_id>
  <fecha_emision>2026-04-29</fecha_emision>
  <cliente>Pérez &amp; Hijos S.A.</cliente>
  <tipo_documento>Factura</tipo_documento>
  <serie>F</serie>
  <moneda>USD</moneda>
  <fecha_vencimiento>2026-05-20</fecha_vencimiento>
  <estado>Pagada</estado>
  <contacto>Horacio Gálvez</contacto>
  <lineas>
    <linea>
      <producto>Resma de papel</producto>
      <cantidad>9</cantidad>
      <precio_unitario>6.50</precio_unitario>
      <subtotal_linea>58.50</subtotal_linea>
      <moneda_linea>USD</moneda_linea>
    </linea>
  </lineas>
  <total>58.50</total>
  <promedio_linea>58.50</promedio_linea>
</factura>
```

## Details

| | |
|---|---|
| Format | XML |
| Level | Advanced |
| Domain | Invoicing |
| Rows | 1,000 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

An enterprise message queue stops when an invoice arrives with a missing element, a duplicated node or an unclosed tag. The middleware team needs a batch with those known errors to test validation and quarantine, on invoices that are otherwise correct.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Advanced** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 2 |
| Fields | 23 |
| Relations | 6 |
| Messenger pairs | 2 |
| Formulas | 4 |
| Noisy fields and error scenarios | 4 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Structured → XML** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
