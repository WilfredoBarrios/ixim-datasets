# Invoices that add up

The billing team needs test invoices whose subtotal, tax and total add up, with due dates after the issue date and void invoices with their reason.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/xml-intermediate/invoices-that-add-up.xml.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/xml-intermediate/data/invoices-that-add-up.xml)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

First record:

```xml
<factura>
  <factura_id>1</factura_id>
  <fecha_emision>2026-01-14</fecha_emision>
  <cliente>Café &amp; Té del Lago</cliente>
  <tipo_documento>Factura</tipo_documento>
  <serie>F</serie>
  <moneda>GTQ</moneda>
  <subtotal>2456.00</subtotal>
  <impuesto_pct>12</impuesto_pct>
  <impuesto>294.72</impuesto>
  <total>2750.72</total>
  <estado>Anulada</estado>
  <motivo_anulacion>Error en los datos del cliente</motivo_anulacion>
  <fecha_vencimiento>2026-03-03</fecha_vencimiento>
  <lineas>
    <linea>
      <producto>Resma de papel</producto>
      <cantidad>6</cantidad>
      <precio_unitario>6.50</precio_unitario>
      <subtotal_linea>39.00</subtotal_linea>
      <moneda_linea>GTQ</moneda_linea>
    </linea>
    <linea>
      <producto>Resma de papel</producto>
      <cantidad>8</cantidad>
      <precio_unitario>6.50</precio_unitario>
      <subtotal_linea>52.00</subtotal_linea>
      <moneda_linea>GTQ</moneda_linea>
    </linea>
    <linea>
      <producto>Soporte técnico (hora)</producto>
      <cantidad>15</cantidad>
      <precio_unitario>55.00</precio_unitario>
      <subtotal_linea>825.00</subtotal_linea>
      <moneda_linea>GTQ</moneda_linea>
    </linea>
    <linea>
      <producto>Soporte técnico (hora)</producto>
      <cantidad>28</cantidad>
      <precio_unitario>55.00</precio_unitario>
      <subtotal_linea>1540.00</subtotal_linea>
      <moneda_linea>GTQ</moneda_linea>
    </linea>
  </lineas>
</factura>
```

## Details

| | |
|---|---|
| Format | XML |
| Level | Intermediate |
| Domain | Invoicing |
| Rows | 1,000 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

The billing team needs test invoices whose subtotal, tax and total add up, with due dates after the issue date and void invoices with their reason. Random data breaks those rules and tests fail without anyone knowing why.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Intermediate** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 2 |
| Fields | 23 |
| Relations | 6 |
| Messenger pairs | 2 |
| Formulas | 5 |
| Noisy fields and error scenarios | 0 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Structured → XML** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
