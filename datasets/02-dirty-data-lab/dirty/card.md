# Blueprint card: Dirty Data Lab

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

⚠ With intentional errors · switch on

- Scenario · order_id: Duplicate rows by key column, 3%
- Scenario · Dirty Data Lab: Malformed row structure, 2%
- Scenario · Dirty Data Lab: Blank rows injected, 1%
- Noise · order_date: Mixed formats within column, 2%
- Noise · customer: Extra whitespace, Mixed casing, 3%
- Noise · quantity: Out of range, 1%
- Noise · email: Invalid format, 2%
- Noise · phone: Null values, 5%
- Noise · notes: Null values, 30%

turn it off to get the perfect dataset from the same blueprint

Rules that always hold in this blueprint:

- in Dirty Data Lab, “estimated_delivery” is never earlier than “order_date”

### Identity

- **Format:** CSV
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 2026 🔒 locked
- **Data locale:** en_US
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** 06f2…9cf8  ✓ matches the copy saved in the .iximx
- **Author · saved:** Wil Barrios — Coding5s · 2026-12-07

### In numbers

- **table:** 1
- **rows in total:** 1 000
- **columns:** 20
- **foreign keys:** 0
- **relations:** 10
- **messenger pairs:** 0

### Map (foreign key: child → parent)

- Dirty Data Lab · 1 000 rows · 20 col.

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### A single table

A flat file: 1 000 rows · 20 columns, with no levels or keys.

### Field relations (10)

- A · product → quantity, unit_price (category → integer · by group · 2 groups)
- B · segment → discount_pct, free_shipping, payment_method (category → integer · by group · 3 groups)
- C · order_date → estimated_delivery, status, rating (date → date · by group · 3 groups)
- D · sex → customer, email (category → name · by value)

### Messengers (0 pairs)

No messengers.

## Columns

### Table · Dirty Data Lab

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| order_id | Sequence | random | from 101 | — | — |  |
| order_date | Date | relation C · noise 2% | 2025-11-25 – 2026-11-25 | — | — | 2% Mixed formats within column on purpose |
| sex | Category | relation D | 2 values (Female, Male) | — | — | auxiliary: not written to the file |
| customer | Name | relation D · noise 3% | — | — | — | 3% Extra whitespace, Mixed casing on purpose |
| postal_code | Regex | random | — | — | — |  |
| segment | Category | relation B | 3 values (Standard, Premium, Business) | — | — |  |
| payment_method | Category | relation B | 4 values (Credit card, Debit card, Cash…) | — | — |  |
| free_shipping | Boolean | relation B | 50% true | — | — |  |
| product | Category | relation A | 5 values (Keyboard, Mouse, Monitor…) | — | — |  |
| quantity | Integer | relation A · noise 1% | — | — | — | 1% Out of range on purpose |
| unit_price | Integer | relation A | — | — | — |  |
| total | Text | formula | quantity * unit_price * (100 - discount_pct) / 100 | — | — | computed with the clean row |
| discount_pct | Integer | relation B | — | — | — |  |
| status | Category | relation C | 4 values (Pending, Shipped, Delivered…) | — | — |  |
| rating | Integer | relation C | — | — | — |  |
| estimated_delivery | Date | relation C | 2025-11-25 – 2026-12-25 | — | — |  |
| email | Email | relation D · noise 2% | — | — | — | 2% Invalid format on purpose |
| phone | Phone | noise 5% | — | — | — | 5% Null values on purpose |
| sales_channel | Category | random | 4 values (Web, App, Store…) | — | — |  |
| notes | Category | noise 30% | 6 values (Leave at reception, Call before delivery, Gift wrap, please…) | — | — | 30% Null values on purpose |

## Intentional errors

### State

Intentional errors: on

Off, the same blueprint generates the perfect dataset (byte-identical to turning off each error by hand). Nothing is deleted.

- 3 scenarios in the records: They break the structure: orphan keys, duplicate, blank or malformed rows.
- 6 fields with noise: They dirty a cell's content: out of range, invalid format, empties…
- ≈ 42.3% of rows affected: Estimated from the blueprint's percentages: about 423 of 1 000 rows have at least one error.

### Detail

| Family | Where | What it does | How much | Impact (estimated) | When used |
|---|---|---|---|---|---|
| Scenario | order_id | Duplicate rows by key column | 3 % | ≈ 30 of 1 000 | A strict reader will reject those rows: on purpose. |
| Scenario | Dirty Data Lab | Malformed row structure | 2 % | ≈ 20 of 1 000 | A strict reader will reject those rows: on purpose. |
| Scenario | Dirty Data Lab | Blank rows injected | 1 % | ≈ 10 of 1 000 | A strict reader will reject those rows: on purpose. |
| Noise | order_date | Mixed formats within column | 2 % | ≈ 20 of 1 000 | Formulas and messengers use the clean value. |
| Noise | customer | Extra whitespace, Mixed casing | 3 % | ≈ 30 of 1 000 | Formulas and messengers use the clean value. |
| Noise | quantity | Out of range | 1 % | ≈ 10 of 1 000 | Formulas and messengers use the clean value. |
| Noise | email | Invalid format | 2 % | ≈ 20 of 1 000 | Formulas and messengers use the clean value. |
| Noise | phone | Null values | 5 % | ≈ 50 of 1 000 | Formulas and messengers use the clean value. |
| Noise | notes | Null values | 30 % | ≈ 300 of 1 000 | Formulas and messengers use the clean value. |

## Uses and warnings

### What it is for (based on what the blueprint has)

- Testing data cleaning: intentional errors with their exact percentage.
- Reports and dashboards: 7 category columns and 2 date columns.

### Warnings

- ⚠ Formulas are computed with the clean row: a noisy value does not change the total.
- ⚠ en_US phone numbers: they have a real shape (there is no official fictional range).

### How to reproduce it exactly

```
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint 06f2…9cf8
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

—

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
