# Transactions that add up

Testing reconciliation needs transactions where a debit has no credit and vice versa, and the description matches the transaction type.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/pdf-intermediate/transactions-that-add-up.pdf.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/pdf-intermediate/data/transactions-that-add-up.pdf)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

First page of `transactions-that-add-up.pdf`:

![First page of transactions-that-add-up.pdf](preview/data-page1.png)

## Details

| | |
|---|---|
| Format | PDF |
| Level | Intermediate |
| Domain | Financial reports |
| Rows | 100 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

Testing reconciliation needs transactions where a debit has no credit and vice versa, and the description matches the transaction type. With random data a purchase shows up as a deposit and nothing adds up.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Intermediate** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 1 |
| Fields | 11 |
| Relations | 4 |
| Messenger pairs | 0 |
| Formulas | 0 |
| Noisy fields and error scenarios | 0 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Documents → PDF** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
