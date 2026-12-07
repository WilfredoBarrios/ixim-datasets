# Batch with cards and pagination

A data extraction project needs many pages with the same structure, with a card per record, to measure how well its OCR reads them.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/pdf-advanced/batch-with-cards-and-pagination.pdf.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/pdf-advanced/data/batch-with-cards-and-pagination.pdf)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

First page of `batch-with-cards-and-pagination.pdf`:

![First page of batch-with-cards-and-pagination.pdf](preview/data-page1.png)

## Details

| | |
|---|---|
| Format | PDF |
| Level | Advanced |
| Domain | Financial reports |
| Rows | 200 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

A data extraction project needs many pages with the same structure, with a card per record, to measure how well its OCR reads them. Producing them by hand is unthinkable.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Advanced** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 1 |
| Fields | 17 |
| Relations | 7 |
| Messenger pairs | 0 |
| Formulas | 0 |
| Noisy fields and error scenarios | 0 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Documents → PDF** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
