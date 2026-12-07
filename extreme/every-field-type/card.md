# Blueprint card: Every field type

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

✓ Perfect

No noise and no error scenarios.

“Intentional errors” switch: on, nothing to apply. To add errors, use the “Intentional errors” tab of the right-hand panel.

Rules that always hold in this blueprint:

- in Every field type, “renewal_date” is never earlier than “signup_date”

### Identity

- **Format:** CSV
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 2026 🔒 locked
- **Data locale:** en_US
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** 23c5…de37  ✓ matches the copy saved in the .iximx
- **Author · saved:** Wil Barrios — Coding5s · 2026-12-07

### In numbers

- **table:** 1
- **rows in total:** 1 000
- **columns:** 37
- **foreign keys:** 0
- **relations:** 16
- **messenger pairs:** 0

### Map (foreign key: child → parent)

- Every field type · 1 000 rows · 37 col.

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### A single table

A flat file: 1 000 rows · 37 columns, with no levels or keys.

### Field relations (16)

- A · sex → contact, email (category → name · by value)
- B · plan → seats, price_per_seat, support_tier, support_start, priority_support, sla_hours (category → integer · by value)
- C · billing_cycle → months_billed, discount_pct, billing_note (category → integer · by value)
- D · is_active → account_status, health_score (boolean → category · by value)
- E · signup_date → onboarding_calls, renewal_date, last_login (date → integer · by group · 2 groups)

### Messengers (0 pairs)

No messengers.

## Columns

### Table · Every field type

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| subscription_id | Sequence | random | from SUB-1 | — | — |  |
| account_id | UUID | random | — | — | — |  |
| company | Company | random | — | — | — |  |
| sex | Category | relation A | 2 values (Female, Male) | — | — | auxiliary: not written to the file |
| contact | Name | relation A | — | — | — |  |
| email | Email | relation A | — | — | — |  |
| phone | Phone | random | — | — | — |  |
| address | Address | random | — | — | — |  |
| city | City | random | — | — | — |  |
| state | Region | random | — | — | — |  |
| zip_code | Postal code | random | — | — | — |  |
| plan | Category | relation B | 4 values (Starter, Pro, Business…) | — | — |  |
| seats | Integer | relation B | — | — | — |  |
| price_per_seat | Decimal | relation B | — | — | — |  |
| support_tier | Category | relation B | 2 values (Standard, Premium) | — | — |  |
| priority_support | Boolean | relation B | 30% true | — | — |  |
| sla_hours | Integer | relation B | — | — | — |  |
| support_start | Time | relation B | — | — | — |  |
| billing_cycle | Category | relation C | 2 values (Monthly, Annual) | — | — |  |
| months_billed | Integer | relation C | — | — | — |  |
| discount_pct | Decimal | relation C | — | — | — |  |
| billing_note | Text | relation C | — | — | — |  |
| is_active | Boolean | relation D | 85% true | — | — |  |
| account_status | Category | relation D | 3 values (Active, Paused, Cancelled) | — | — |  |
| onboarding_calls | Integer | relation E | — | — | — |  |
| health_score | Decimal | relation D | — | — | — |  |
| signup_date | Date | relation E | 2024-11-25 – 2026-11-25 | — | — |  |
| renewal_date | Date | relation E | 2026-11-25 – 2028-12-24 | — | — |  |
| last_login | Date and time | relation E | — | — | — |  |
| setup_fee | Decimal | random | 0 – 500 | — | — |  |
| invoice_code | Regex | random | — | — | — |  |
| list_monthly | Decimal | formula | seats * price_per_seat | — | — | computed with the clean row |
| discount_amount | Decimal | formula | ROUND(list_monthly * discount_pct / 100, 2) | — | — | computed with the clean row |
| net_monthly | Decimal | formula | list_monthly - discount_amount | — | — | computed with the clean row |
| billed_amount | Decimal | formula | net_monthly * months_billed | — | — | computed with the clean row |
| sales_tax | Decimal | formula | ROUND(billed_amount * 0.0825, 2) | — | — | computed with the clean row |
| invoice_total | Decimal | formula | billed_amount + sales_tax + setup_fee | — | — | computed with the clean row |

## Intentional errors

### State

Intentional errors: on

Off, the same blueprint generates the perfect dataset (byte-identical to turning off each error by hand). Nothing is deleted.

- 0 scenarios in the records: They break the structure: orphan keys, duplicate, blank or malformed rows.
- 0 fields with noise: They dirty a cell's content: out of range, invalid format, empties…
- ≈ 0% of rows affected: Estimated from the blueprint's percentages: about 0 of 1 000 rows have at least one error.

### Detail

This blueprint has no intentional errors configured.

## Uses and warnings

### What it is for (based on what the blueprint has)

- Reports and dashboards: 5 category columns and 3 date columns.

### Warnings

- ⚠ en_US phone numbers: they have a real shape (there is no official fictional range).

### How to reproduce it exactly

```
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint 23c5…de37
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

—

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
