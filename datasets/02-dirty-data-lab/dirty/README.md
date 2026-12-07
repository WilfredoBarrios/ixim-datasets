# Dirty Data Lab (dirty)

The same blueprint with the Intentional errors switch on: realistic problems added on purpose. ⚠ **Contains intentional noise.**

### [⬇ Download blueprint (.iximx) · CSV](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/datasets/02-dirty-data-lab/dirty/dirty-data-lab-dirty.csv.iximx) · [⬇ Download data · CSV](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/datasets/02-dirty-data-lab/dirty/data/dirty-data-lab-dirty.csv)
### [⬇ Download blueprint (.iximx) · XLSX](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/datasets/02-dirty-data-lab/dirty/dirty-data-lab-dirty.xlsx.iximx) · [⬇ Download data · XLSX](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/datasets/02-dirty-data-lab/dirty/data/dirty-data-lab-dirty.xlsx)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

First 10 rows:

| order_id | order_date | customer | postal_code | segment | payment_method | free_shipping | product | quantity | unit_price | total | discount_pct | status | rating | estimated_delivery | email | phone | sales_channel | notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 000101 | 2026-11-21 | Brian Shepherd | 69112 | Standard | Cash | No | Mouse | 2 | 34 | 68.00 | 0 | Shipped |  | 2026-11-24 | brian.shepherd@example.com | 313-555-0121 | Web | Leave with the doorman |
| 000102 | 2025-11-29 | Lydia Turner | 58313 | Premium | Credit card | Yes | Keyboard | 3 | 146 | 376.68 | 14 | Delivered | 2 | 2025-12-01 | lydia.turner@correo.test | 702-555-0134 | Store | Gift wrap, please |
| 000103 | 2026-04-27 | Glenda Jacobs | 29116 | Standard | Credit card | No | Monitor | 4 | 151 | 604.00 | 0 | Delivered | 3 | 2026-05-02 | glenda.jacobs@ejemplo.test | 418-555-0161 | Web | Gift wrap, please |
| 000104 | 2026-10-21 | Preston Underwood | 31123 | Standard | Credit card | No | Chair | 2 | 352 | 668.80 | 5 | Delivered | 3 | 2026-10-25 | preston.underwood@example.com | 416-555-0148 | Web | Gift wrap, please |
| 000105 | 2026-11-03 | Janice Kirk | 06429 | Premium | Debit card | Yes | Laptop | 2 | 633 | 1114.08 | 12 | Cancelled |  | 2026-11-05 | janice.kirk@ejemplo.test |  | Web | Leave at reception |
| 000106 | 2026-10-28 | Alexandra Cameron | 44238 | Premium | Credit card | Yes | Mouse | 4 | 51 | 179.52 | 12 | Delivered |  | 2026-10-31 | alexandra.cameron@example.net | 602-555-0109 | Web | Leave with the doorman |
| 000107 | 2026-06-15 | Joan Little | 07638 | Premium | Credit card | Yes | Monitor | 4 | 209 | 710.60 | 15 | Delivered | 2 | 2026-06-18 | joan.little@example.net | 604-555-0181 | App | Leave at reception |
| 000108 | 2026-11-21 | Colton Garrison | 73476 | Standard | Cash | Yes | Keyboard | 3 | 43 | 123.84 | 4 | Pending |  | 2026-11-27 | colton.garrison@example.net | 201-555-0102 | Web | Call before delivery |
| 000109 | 2026-05-29 | Leslie Skinner | 77468 | Standard | Cash | No | Chair | 1 | 94 | 91.18 | 3 | Delivered | 2 | 2026-06-06 | leslie.skinner@example.net | 917-555-0148 | Web | Deliver in the afternoon |
| 000110 | 2026-05-15 | Wayne Stark | 51443 | Standard | Credit card | No | Laptop | 2 | 1445 | 2745.50 | 5 | Delivered | 5 | 2026-05-23 | wayne.stark@example.org | 602-555-0156 | App |  |

## Details

| | |
|---|---|
| Format | CSV, Excel (XLSX) |
| Level | Intermediate |
| Domain | E-commerce orders |
| Rows | 1,000 |
| Seed | 2026 |
| Data locale | `en_US` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

## Complexity

Counted from the blueprint; level **Intermediate** ([how levels are defined](../../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 1 |
| Fields | 20 |
| Relations | 10 |
| Messenger pairs | 0 |
| Formulas | 1 |
| Noisy fields and error scenarios | 9 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Tabular → CSV** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../../CATALOG.md)
