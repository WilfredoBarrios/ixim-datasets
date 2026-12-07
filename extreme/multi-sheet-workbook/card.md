# Blueprint card: Multi-sheet workbook

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

✓ Perfect

No noise and no error scenarios.

“Intentional errors” switch: on, nothing to apply. To add errors, use the “Intentional errors” tab of the right-hand panel.

Rules that always hold in this blueprint:

No fixed rules: the blueprint has no keys, messengers or chained dates.

### Identity

- **Format:** XLSX
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 2026 🔒 locked
- **Data locale:** en_US
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** 7984…1d18  ✓ matches the copy saved in the .iximx
- **Author · saved:** Wil Barrios — Coding5s · 2026-12-07

### In numbers

- **sheets:** 12
- **rows in total:** 6 400
- **columns:** 76
- **foreign keys:** 0
- **relations:** 27
- **messenger pairs:** 0

### Map (foreign key: child → parent)

- Customers · 300 rows · 6 col.
- Products · 120 rows · 6 col.
- Orders · 1 000 rows · 7 col.
- Invoices · 800 rows · 7 col.
- Payments · 800 rows · 7 col.
- Employees · 200 rows · 7 col.
- Payroll · 600 rows · 7 col.
- Inventory · 400 rows · 7 col.
- Suppliers · 80 rows · 5 col.
- Purchases · 500 rows · 6 col.
- Shipments · 700 rows · 6 col.
- Tickets · 900 rows · 5 col.

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### Workbook sheets

- Customers · 300 rows · 6 col.
- Products · 120 rows · 6 col.
- Orders · 1 000 rows · 7 col.
- Invoices · 800 rows · 7 col.
- Payments · 800 rows · 7 col.
- Employees · 200 rows · 7 col.
- Payroll · 600 rows · 7 col.
- Inventory · 400 rows · 7 col.
- Suppliers · 80 rows · 5 col.
- Purchases · 500 rows · 6 col.
- Shipments · 700 rows · 6 col.
- Tickets · 900 rows · 5 col.

### Field relations (27)

- A · Customers.segment → employees, credit_limit, net_terms (category → integer · by value)
- A · Products.category → unit_cost, margin_pct (category → float · by value)
- A · Orders.channel → quantity, unit_price (category → integer · by value)
- A · Invoices.terms → days_to_pay, late_fee_pct (category → integer · by value)
- A · Payments.method → fee_pct, settlement_days (category → float · by value)
- A · Employees.department → base_salary, bonus_pct, remote (category → float · by value)
- A · Payroll.pay_type → hours, hourly_rate (category → integer · by value)
- A · Inventory.abc_class → on_hand, reorder_point, unit_cost (category → integer · by value)
- A · Suppliers.tier → lead_time_days, on_time_pct (category → integer · by value)
- A · Purchases.priority → shipping_cost, approval_required (category → float · by value)
- A · Shipments.carrier → transit_days, cost_per_kg (category → integer · by value)
- A · Tickets.severity → response_hours, escalated (category → integer · by value)

### Messengers (0 pairs)

No messengers.

## Columns

### Sheet · Customers

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| customer_id | Sequence | random | from CUS-1 | — | — |  |
| segment | Category | relation A | 3 values (SMB, Mid-market, Enterprise) | — | — |  |
| employees | Integer | relation A | — | — | — |  |
| credit_limit | Decimal | relation A | — | — | — |  |
| net_terms | Boolean | relation A | 50% true | — | — |  |
| credit_per_employee | Decimal | formula | ROUND(credit_limit / employees, 2) | — | — | computed with the clean row |

### Sheet · Products

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| product_id | Sequence | random | from PRO-1 | — | — |  |
| category | Category | relation A | 3 values (Hardware, Software, Services) | — | — |  |
| unit_cost | Decimal | relation A | — | — | — |  |
| margin_pct | Integer | relation A | — | — | — |  |
| list_price | Decimal | formula | ROUND(unit_cost * (100 + margin_pct) / 100, 2) | — | — | computed with the clean row |
| unit_profit | Decimal | formula | list_price - unit_cost | — | — | computed with the clean row |

### Sheet · Orders

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| order_id | Sequence | random | from ORD-1 | — | — |  |
| channel | Category | relation A | 3 values (Web, Partner, Direct) | — | — |  |
| quantity | Integer | relation A | — | — | — |  |
| unit_price | Decimal | relation A | — | — | — |  |
| subtotal | Decimal | formula | quantity * unit_price | — | — | computed with the clean row |
| sales_tax | Decimal | formula | ROUND(subtotal * 0.0825, 2) | — | — | computed with the clean row |
| order_total | Decimal | formula | subtotal + sales_tax | — | — | computed with the clean row |

### Sheet · Invoices

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| invoice_id | Sequence | random | from INV-1 | — | — |  |
| terms | Category | relation A | 3 values (Net 15, Net 30, Net 60) | — | — |  |
| days_to_pay | Integer | relation A | — | — | — |  |
| late_fee_pct | Decimal | relation A | — | — | — |  |
| invoice_amount | Decimal | random | — | — | — |  |
| late_fee | Decimal | formula | ROUND(invoice_amount * late_fee_pct / 100, 2) | — | — | computed with the clean row |
| amount_if_late | Decimal | formula | invoice_amount + late_fee | — | — | computed with the clean row |

### Sheet · Payments

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| payment_id | Sequence | random | from PAY-1 | — | — |  |
| method | Category | relation A | 3 values (Card, ACH, Wire) | — | — |  |
| fee_pct | Decimal | relation A | — | — | — |  |
| settlement_days | Integer | relation A | — | — | — |  |
| amount | Decimal | random | — | — | — |  |
| processing_fee | Decimal | formula | ROUND(amount * fee_pct / 100, 2) | — | — | computed with the clean row |
| net_received | Decimal | formula | amount - processing_fee | — | — | computed with the clean row |

### Sheet · Employees

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| employee_id | Sequence | random | from EMP-1 | — | — |  |
| department | Category | relation A | 4 values (Sales, Engineering, Support…) | — | — |  |
| base_salary | Decimal | relation A | — | — | — |  |
| bonus_pct | Integer | relation A | — | — | — |  |
| remote | Boolean | relation A | 50% true | — | — |  |
| bonus | Decimal | formula | ROUND(base_salary * bonus_pct / 100, 2) | — | — | computed with the clean row |
| total_comp | Decimal | formula | base_salary + bonus | — | — | computed with the clean row |

### Sheet · Payroll

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| payroll_id | Sequence | random | from PAY-1 | — | — |  |
| pay_type | Category | relation A | 2 values (Salaried, Hourly) | — | — |  |
| hours | Integer | relation A | — | — | — |  |
| hourly_rate | Decimal | relation A | — | — | — |  |
| gross_pay | Decimal | formula | hours * hourly_rate | — | — | computed with the clean row |
| withholding | Decimal | formula | ROUND(gross_pay * 0.22, 2) | — | — | computed with the clean row |
| net_pay | Decimal | formula | gross_pay - withholding | — | — | computed with the clean row |

### Sheet · Inventory

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| inventory_id | Sequence | random | from INV-1 | — | — |  |
| abc_class | Category | relation A | 3 values (A, B, C) | — | — |  |
| on_hand | Integer | relation A | — | — | — |  |
| reorder_point | Integer | relation A | — | — | — |  |
| unit_cost | Decimal | relation A | — | — | — |  |
| buffer_units | Decimal | formula | on_hand - reorder_point | — | — | computed with the clean row |
| stock_value | Decimal | formula | on_hand * unit_cost | — | — | computed with the clean row |

### Sheet · Suppliers

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| supplier_id | Sequence | random | from SUP-1 | — | — |  |
| tier | Category | relation A | 3 values (Strategic, Preferred, Approved) | — | — |  |
| lead_time_days | Integer | relation A | — | — | — |  |
| on_time_pct | Decimal | relation A | — | — | — |  |
| risk_score | Decimal | formula | ROUND(lead_time_days * (100 - on_time_pct) / 10, 2) | — | — | computed with the clean row |

### Sheet · Purchases

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| purchase_id | Sequence | random | from PUR-1 | — | — |  |
| priority | Category | relation A | 2 values (Standard, Rush) | — | — |  |
| shipping_cost | Decimal | relation A | — | — | — |  |
| approval_required | Boolean | relation A | 50% true | — | — |  |
| quantity_cost | Decimal | random | — | — | — |  |
| purchase_total | Decimal | formula | quantity_cost + shipping_cost | — | — | computed with the clean row |

### Sheet · Shipments

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| shipment_id | Sequence | random | from SHI-1 | — | — |  |
| carrier | Category | relation A | 3 values (UPS, FedEx, Freight) | — | — |  |
| transit_days | Integer | relation A | — | — | — |  |
| cost_per_kg | Decimal | relation A | — | — | — |  |
| weight_kg | Decimal | random | — | — | — |  |
| shipping_cost | Decimal | formula | ROUND(weight_kg * cost_per_kg, 2) | — | — | computed with the clean row |

### Sheet · Tickets

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| ticket_id | Sequence | random | from TIC-1 | — | — |  |
| severity | Category | relation A | 4 values (Low, Medium, High…) | — | — |  |
| response_hours | Integer | relation A | — | — | — |  |
| escalated | Boolean | relation A | 50% true | — | — |  |
| response_minutes | Decimal | formula | response_hours * 60 | — | — | computed with the clean row |

## Intentional errors

### State

Intentional errors: on

Off, the same blueprint generates the perfect dataset (byte-identical to turning off each error by hand). Nothing is deleted.

- 0 scenarios in the records: They break the structure: orphan keys, duplicate, blank or malformed rows.
- 0 fields with noise: They dirty a cell's content: out of range, invalid format, empties…
- ≈ 0% of rows affected: Estimated from the blueprint's percentages: about 0 of 6 400 rows have at least one error.

### Detail

This blueprint has no intentional errors configured.

## Uses and warnings

### What it is for (based on what the blueprint has)

- Reports and dashboards: 12 category columns and 0 date columns.

### Warnings

- ✕ A formula may divide by zero: Customers.credit_per_employee divides by employees. Use SIVACIO or IF.

### How to reproduce it exactly

```
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint 7984…1d18
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

—

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
