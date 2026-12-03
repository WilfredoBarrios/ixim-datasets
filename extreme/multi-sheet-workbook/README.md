# Multi-sheet workbook

An operations workbook with 12 sheets: customers, products, orders, invoices, payments, staff, payroll, inventory, suppliers, purchases, shipments and tickets.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/extreme/multi-sheet-workbook/multi-sheet-workbook.xlsx.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/extreme/multi-sheet-workbook/data/multi-sheet-workbook.xlsx)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

## Why it's extreme

- **12 sheets in one workbook**, each with its own fields, rows and rules.
- **27 relations:** on every sheet, a weighted category decides two or three other fields (ranges, fixed rates and yes/no percentages).
- **Formula chains on every sheet:** subtotal → tax → total, salary → bonus → total compensation, gross → withholding → net pay, and more.
- **Weighted categories everywhere:** segments, channels, terms, methods, tiers and severities with their own shares.

Counted from the blueprint; level **Extreme** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 12 |
| Nesting levels | 1 |
| Fields | 76 |
| Relations | 27 |
| Messenger pairs | 0 |
| Formulas | 21 |
| Noisy fields and error scenarios | 0 |

**Relations by kind**

| Source → receiver | Count |
|---|---|
| category → integer | 12 |
| category → float | 11 |
| category → boolean | 4 |

## Data preview

Sheet **Customers**, first 10 rows:

| customer_id | segment | employees | credit_limit | net_terms | credit_per_employee |
|---|---|---|---|---|---|
| CUS-00001 | SMB | 43 | 2843.06 | False | 66.12 |
| CUS-00002 | SMB | 21 | 4691.3 | False | 223.4 |
| CUS-00003 | Mid-market | 342 | 22478.01 | True | 65.73 |
| CUS-00004 | SMB | 37 | 2605.08 | False | 70.41 |
| CUS-00005 | SMB | 27 | 1990.42 | False | 73.72 |
| CUS-00006 | SMB | 45 | 3804.35 | False | 84.54 |
| CUS-00007 | Mid-market | 392 | 8852.19 | False | 22.58 |
| CUS-00008 | Mid-market | 349 | 5625.4 | False | 16.12 |
| CUS-00009 | SMB | 26 | 1776.21 | False | 68.32 |
| CUS-00010 | Enterprise | 794 | 73971.14 | True | 93.16 |

Sheet **Products**, first 10 rows:

| product_id | category | unit_cost | margin_pct | list_price | unit_profit |
|---|---|---|---|---|---|
| PRO-00001 | Software | 174.87 | 80 | 314.77 | 139.9 |
| PRO-00002 | Software | 46.88 | 67 | 78.29 | 31.41 |
| PRO-00003 | Hardware | 589.58 | 14 | 672.12 | 82.54 |
| PRO-00004 | Software | 183.66 | 82 | 334.26 | 150.6 |
| PRO-00005 | Software | 55.33 | 77 | 97.93 | 42.6 |
| PRO-00006 | Hardware | 375.25 | 20 | 450.3 | 75.05 |
| PRO-00007 | Services | 354.77 | 39 | 493.13 | 138.36 |
| PRO-00008 | Software | 78.41 | 73 | 135.65 | 57.24 |
| PRO-00009 | Software | 112.23 | 72 | 193.04 | 80.81 |
| PRO-00010 | Hardware | 340.23 | 23 | 418.48 | 78.25 |

Sheet **Orders**, first 10 rows:

| order_id | channel | quantity | unit_price | subtotal | sales_tax | order_total |
|---|---|---|---|---|---|---|
| ORD-00001 | Direct | 10 | 245.98 | 2459.8 | 202.93 | 2662.73 |
| ORD-00002 | Web | 3 | 172.72 | 518.16 | 42.75 | 560.91 |
| ORD-00003 | Web | 4 | 195.28 | 781.12 | 64.44 | 845.56 |
| ORD-00004 | Web | 3 | 71.44 | 214.32 | 17.68 | 232 |
| ORD-00005 | Partner | 46 | 80.32 | 3694.72 | 304.81 | 3999.53 |
| ORD-00006 | Web | 5 | 137.49 | 687.45 | 56.71 | 744.16 |
| ORD-00007 | Partner | 22 | 116.5 | 2563 | 211.45 | 2774.45 |
| ORD-00008 | Web | 4 | 56.7 | 226.8 | 18.71 | 245.51 |
| ORD-00009 | Partner | 44 | 141.55 | 6228.2 | 513.83 | 6742.03 |
| ORD-00010 | Web | 2 | 126.41 | 252.82 | 20.86 | 273.68 |

Sheet **Invoices**, first 10 rows:

| invoice_id | terms | days_to_pay | late_fee_pct | invoice_amount | late_fee | amount_if_late |
|---|---|---|---|---|---|---|
| INV-00001 | Net 15 | 15 | 1 | 10835.15 | 108.35 | 10943.5 |
| INV-00002 | Net 30 | 30 | 1.5 | 15802.3 | 237.03 | 16039.33 |
| INV-00003 | Net 15 | 15 | 1 | 1998.51 | 19.99 | 2018.5 |
| INV-00004 | Net 30 | 30 | 1.5 | 207.83 | 3.12 | 210.95 |
| INV-00005 | Net 60 | 60 | 2 | 780.17 | 15.6 | 795.77 |
| INV-00006 | Net 60 | 60 | 2 | 14901.94 | 298.04 | 15199.98 |
| INV-00007 | Net 30 | 30 | 1.5 | 15282.99 | 229.24 | 15512.23 |
| INV-00008 | Net 30 | 30 | 1.5 | 10138.47 | 152.08 | 10290.55 |
| INV-00009 | Net 60 | 60 | 2 | 14021.54 | 280.43 | 14301.97 |
| INV-00010 | Net 15 | 15 | 1 | 5427.36 | 54.27 | 5481.63 |

## Details

| | |
|---|---|
| Format | Excel (XLSX) |
| Level | Extreme |
| Domain | Business operations |
| Rows | Customers: 300, Products: 120, Orders: 1,000, Invoices: 800, Payments: 800, Employees: 200, Payroll: 600, Inventory: 400, Suppliers: 80, Purchases: 500, Shipments: 700, Tickets: 900 |
| Seed | 2026 |
| Data locale | `en_US` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Tabular → XLSX** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
