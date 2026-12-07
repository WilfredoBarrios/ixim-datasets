# Blueprint card: ML-ready imbalanced

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

⚠ With intentional errors · switch on

- Noise · distance_km: Null values, 3%
- Noise · account_age_days: Null values, 2%

turn it off to get the perfect dataset from the same blueprint

Rules that always hold in this blueprint:

No fixed rules: the blueprint has no keys, messengers or chained dates.

### Identity

- **Format:** Parquet
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 2026 🔒 locked
- **Data locale:** en_US
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** 0790…3889  ✓ matches the copy saved in the .iximx
- **Author · saved:** Wil Barrios — Coding5s · 2026-12-07

### In numbers

- **table:** 1
- **rows in total:** 2 000
- **columns:** 27
- **foreign keys:** 0
- **relations:** 15
- **messenger pairs:** 0

### Map (foreign key: child → parent)

- ML-ready imbalanced · 2 000 rows · 27 col.

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### A single table

A flat file: 2 000 rows · 27 columns, with no levels or keys.

### Field relations (15)

- A · is_fraud → amount, distance_km, velocity_1h, failed_pin_attempts, account_age_days, merchant_category, entry_mode, tx_time, country_match, label (boolean → decimal · by value)
- B · customer_segment → rewards_tier, credit_limit, annual_income, customer_age, cards_held (category → category · by value)

### Messengers (0 pairs)

No messengers.

## Columns

### Table · ML-ready imbalanced

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| transaction_id | Sequence | random | from TX-1 | — | — |  |
| tx_date | Date | random | 2026-08-27 – 2026-11-25 | — | — |  |
| tx_time | Time | relation A | — | — | — |  |
| customer_segment | Category | relation B | 3 values (Student, Standard, Premium) | — | — |  |
| credit_limit | Decimal | relation B | — | — | — |  |
| annual_income | Decimal | relation B | — | — | — |  |
| customer_age | Integer | relation B | — | — | — |  |
| cards_held | Integer | relation B | — | — | — |  |
| amount | Decimal | relation A | — | — | — |  |
| merchant_category | Category | relation A | 7 values (Grocery, Dining, Fuel…) | — | — |  |
| mcc_code | Text | formula | IF(merchant_category == "Electronics", "5732", IF(merchant_category == "Gift Cards", "5947", IF(merchant_category == "Travel", "4722", IF(merchant_category == "Grocery", "5411", IF(merchant_category == "Dining", "5812", IF(merchant_category == "Fuel", "5541", IF(merchant_category == "Retail", "5311", "0000"))))))) | — | — | computed with the clean row |
| entry_mode | Category | relation A | 4 values (Chip, Contactless, Online…) | — | — |  |
| card_present | Text | formula | IF(entry_mode == "Chip", "Yes", IF(entry_mode == "Contactless", "Yes", IF(entry_mode == "Online", "No", IF(entry_mode == "Manual", "No", "No")))) | — | — | computed with the clean row |
| rewards_tier | Category | relation B | 4 values (Basic, Silver, Gold…) | — | — |  |
| distance_km | Decimal | relation A · noise 3% | — | — | — | 3% Null values on purpose |
| velocity_1h | Integer | relation A | — | — | — |  |
| failed_pin_attempts | Integer | relation A | — | — | — |  |
| account_age_days | Integer | relation A · noise 2% | — | — | — | 2% Null values on purpose |
| amount_to_limit | Decimal | formula | ROUND(amount / credit_limit, 4) | — | — | computed with the clean row |
| available_credit | Decimal | formula | credit_limit - amount | — | — | computed with the clean row |
| income_to_limit | Decimal | formula | ROUND(annual_income / credit_limit, 2) | — | — | computed with the clean row |
| amount_per_card | Decimal | formula | ROUND(amount / cards_held, 2) | — | — | computed with the clean row |
| pin_risk | Decimal | formula | failed_pin_attempts * 25 | — | — | computed with the clean row |
| velocity_amount | Decimal | formula | velocity_1h * amount | — | — | computed with the clean row |
| country_match | Category | relation A | 2 values (Same, Different) | — | — |  |
| is_fraud | Boolean | relation A | 1% true | — | — |  |
| label | Integer | relation A | — | — | — |  |

## Intentional errors

### State

Intentional errors: on

Off, the same blueprint generates the perfect dataset (byte-identical to turning off each error by hand). Nothing is deleted.

- 0 scenarios in the records: They break the structure: orphan keys, duplicate, blank or malformed rows.
- 2 fields with noise: They dirty a cell's content: out of range, invalid format, empties…
- ≈ 4.9% of rows affected: Estimated from the blueprint's percentages: about 98 of 2 000 rows have at least one error.

### Detail

| Family | Where | What it does | How much | Impact (estimated) | When used |
|---|---|---|---|---|---|
| Noise | distance_km | Null values | 3 % | ≈ 60 of 2 000 | Formulas and messengers use the clean value. |
| Noise | account_age_days | Null values | 2 % | ≈ 40 of 2 000 | Formulas and messengers use the clean value. |

## Uses and warnings

### What it is for (based on what the blueprint has)

- Testing data cleaning: intentional errors with their exact percentage.
- Reports and dashboards: 5 category columns and 1 date columns.

### Warnings

- ⚠ Formulas are computed with the clean row: a noisy value does not change the total.
- ✕ A formula may divide by zero: ML-ready imbalanced.amount_to_limit divides by credit_limit. Use SIVACIO or IF.
- ✕ A formula may divide by zero: ML-ready imbalanced.income_to_limit divides by credit_limit. Use SIVACIO or IF.
- ✕ A formula may divide by zero: ML-ready imbalanced.amount_per_card divides by cards_held. Use SIVACIO or IF.

### How to reproduce it exactly

```
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint 0790…3889
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

—

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
