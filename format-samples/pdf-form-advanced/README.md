# Invoice with detail lines and totals

The billing team needs hundreds of test invoices with a header, several product lines, totals that add up and a signature, to train its document reading system.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/pdf-form-advanced/invoice-with-detail-lines-and-totals.pdf-form.iximx) · [⬇ Download data (ZIP, 50 files)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/pdf-form-advanced/invoice-with-detail-lines-and-totals-data.zip)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

First page of `factura_000101.pdf`:

![First page of factura_000101.pdf](preview/data-page1.png)

## Details

| | |
|---|---|
| Format | PDF Form |
| Level | Advanced |
| Domain | Business documents |
| Rows | 50 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

The billing team needs hundreds of test invoices with a header, several product lines, totals that add up and a signature, to train its document reading system. Making them by hand takes days and the totals never match. Here every invoice brings its lines and its calculated totals.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Advanced** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 2 |
| Fields | 24 |
| Relations | 8 |
| Messenger pairs | 2 |
| Formulas | 4 |
| Noisy fields and error scenarios | 0 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Documents → PDF Form** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
