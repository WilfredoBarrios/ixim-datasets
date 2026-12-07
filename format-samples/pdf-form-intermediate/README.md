# Payment receipt that adds up

The collections team tests receipt reading, but with random data a voided receipt shows a payment date and amounts have nothing to do with the concept.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/pdf-form-intermediate/payment-receipt-that-adds-up.pdf-form.iximx) · [⬇ Download data (ZIP, 50 files)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/pdf-form-intermediate/payment-receipt-that-adds-up-data.zip)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

First page of `recibo_000001.pdf`:

![First page of recibo_000001.pdf](preview/data-page1.png)

## Details

| | |
|---|---|
| Format | PDF Form |
| Level | Intermediate |
| Domain | Business documents |
| Rows | 50 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

The collections team tests receipt reading, but with random data a voided receipt shows a payment date and amounts have nothing to do with the concept. Here every receipt is consistent.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Intermediate** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 1 |
| Fields | 10 |
| Relations | 5 |
| Messenger pairs | 0 |
| Formulas | 0 |
| Noisy fields and error scenarios | 0 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Documents → PDF Form** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
