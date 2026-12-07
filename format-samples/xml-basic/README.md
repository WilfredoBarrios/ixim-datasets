# Special characters without surprises

The integrations team receives invoices in XML, and company names bring &, <, accents and quotes that break strict parsers when someone forgets to escape them.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/xml-basic/special-characters-without-surprises.xml.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/xml-basic/data/special-characters-without-surprises.xml)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

First record:

```xml
<factura>
  <factura_id>1</factura_id>
  <fecha_emision>2026-04-07</fecha_emision>
  <cliente>Café &amp; Té del Lago</cliente>
  <tipo_documento>Nota de débito</tipo_documento>
  <serie>ND</serie>
  <moneda>GTQ</moneda>
  <total>18953.99</total>
</factura>
```

## Details

| | |
|---|---|
| Format | XML |
| Level | Basic |
| Domain | Invoicing |
| Rows | 1,000 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

The integrations team receives invoices in XML, and company names bring &, <, accents and quotes that break strict parsers when someone forgets to escape them. This file brings them on purpose and properly escaped, to test that your parser survives them.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Basic** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 1 |
| Fields | 7 |
| Relations | 1 |
| Messenger pairs | 0 |
| Formulas | 0 |
| Noisy fields and error scenarios | 0 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Structured → XML** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
