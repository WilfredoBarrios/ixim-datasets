# Multi-sheet workbook

An operations workbook with 12 sheets: customers, products, orders, invoices, payments, staff, payroll, inventory, suppliers, purchases, shipments and tickets.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/extreme/multi-sheet-workbook/multi-sheet-workbook.xlsx.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/extreme/multi-sheet-workbook/data/multi-sheet-workbook.xlsx)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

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
| CUS-00001 | SMB | 40 | 4365.89 | False | 109.15 |
| CUS-00002 | SMB | 10 | 3197.44 | True | 319.74 |
| CUS-00003 | SMB | 13 | 3989.15 | True | 306.86 |
| CUS-00004 | SMB | 41 | 1110.71 | False | 27.09 |
| CUS-00005 | Enterprise | 768 | 50850.56 | True | 66.21 |
| CUS-00006 | Enterprise | 4897 | 45228.01 | True | 9.24 |
| CUS-00007 | SMB | 34 | 4560.23 | False | 134.12 |
| CUS-00008 | Mid-market | 385 | 19866.28 | True | 51.6 |
| CUS-00009 | SMB | 28 | 3910.99 | False | 139.68 |
| CUS-00010 | Enterprise | 2868 | 47735.81 | True | 16.64 |

Sheet **Products**, first 10 rows:

| product_id | category | unit_cost | margin_pct | list_price | unit_profit |
|---|---|---|---|---|---|
| PRO-00001 | Hardware | 531.35 | 20 | 637.62 | 106.27 |
| PRO-00002 | Hardware | 573.12 | 15 | 659.09 | 85.97 |
| PRO-00003 | Software | 25.73 | 76 | 45.28 | 19.55 |
| PRO-00004 | Software | 66.1 | 76 | 116.34 | 50.24 |
| PRO-00005 | Software | 140.76 | 78 | 250.55 | 109.79 |
| PRO-00006 | Hardware | 56.62 | 17 | 66.25 | 9.63 |
| PRO-00007 | Services | 499.42 | 34 | 669.22 | 169.8 |
| PRO-00008 | Software | 182.4 | 70 | 310.08 | 127.68 |
| PRO-00009 | Services | 231.39 | 32 | 305.43 | 74.04 |
| PRO-00010 | Hardware | 502.49 | 19 | 597.96 | 95.47 |

Sheet **Orders**, first 10 rows:

| order_id | channel | quantity | unit_price | subtotal | sales_tax | order_total |
|---|---|---|---|---|---|---|
| ORD-00001 | Direct | 17 | 330.98 | 5626.66 | 464.2 | 6090.86 |
| ORD-00002 | Web | 5 | 124.39 | 621.95 | 51.31 | 673.26 |
| ORD-00003 | Partner | 50 | 149.98 | 7499 | 618.67 | 8117.67 |
| ORD-00004 | Web | 1 | 146.61 | 146.61 | 12.1 | 158.71 |
| ORD-00005 | Partner | 11 | 106.34 | 1169.74 | 96.5 | 1266.24 |
| ORD-00006 | Partner | 31 | 18.76 | 581.56 | 47.98 | 629.54 |
| ORD-00007 | Partner | 22 | 44.09 | 969.98 | 80.02 | 1050 |
| ORD-00008 | Web | 2 | 104.82 | 209.64 | 17.3 | 226.94 |
| ORD-00009 | Direct | 15 | 333.38 | 5000.7 | 412.56 | 5413.26 |
| ORD-00010 | Direct | 6 | 203.75 | 1222.5 | 100.86 | 1323.36 |

Sheet **Invoices**, first 10 rows:

| invoice_id | terms | days_to_pay | late_fee_pct | invoice_amount | late_fee | amount_if_late |
|---|---|---|---|---|---|---|
| INV-00001 | Net 30 | 30 | 1.5 | 4027.09 | 60.41 | 4087.5 |
| INV-00002 | Net 60 | 60 | 2 | 9760.04 | 195.2 | 9955.24 |
| INV-00003 | Net 30 | 30 | 1.5 | 15238.92 | 228.58 | 15467.5 |
| INV-00004 | Net 15 | 15 | 1 | 5593.45 | 55.93 | 5649.38 |
| INV-00005 | Net 30 | 30 | 1.5 | 13848.58 | 207.73 | 14056.31 |
| INV-00006 | Net 60 | 60 | 2 | 18751.79 | 375.04 | 19126.83 |
| INV-00007 | Net 30 | 30 | 1.5 | 4369.92 | 65.55 | 4435.47 |
| INV-00008 | Net 30 | 30 | 1.5 | 8944.08 | 134.16 | 9078.24 |
| INV-00009 | Net 15 | 15 | 1 | 10029.97 | 100.3 | 10130.27 |
| INV-00010 | Net 15 | 15 | 1 | 1946.12 | 19.46 | 1965.58 |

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
