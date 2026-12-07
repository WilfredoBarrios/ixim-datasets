# ML-ready imbalanced

Card transactions for fraud detection: a rare class of exactly 1%, numeric and categorical features that depend on it, engineered features and controlled missing values. ⚠ **Contains intentional noise.**

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/extreme/ml-ready-imbalanced/ml-ready-imbalanced.parquet.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/extreme/ml-ready-imbalanced/data/ml-ready-imbalanced.parquet)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Why it's extreme

- **A rare class of exactly 1%** (20 of 2,000 rows, by quota): `is_fraud` and its numeric `label`.
- **The class decides ten features through relations:** amount, distance, velocity, failed PIN attempts, account age, merchant category, entry mode, time of day, country match and label.
- **The customer segment decides five more:** credit limit, income, age, cards held and rewards tier.
- **Eight formulas:** the MCC code follows the merchant category and card-present follows the entry mode; six engineered features: amount to limit, available credit, income to limit, amount per card, PIN risk and velocity × amount.
- **Controlled noise:** about 3% missing distance and 2% missing account age, as in real data.

Counted from the blueprint; level **Extreme** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 1 |
| Fields | 27 |
| Relations | 15 |
| Messenger pairs | 0 |
| Formulas | 8 |
| Noisy fields and error scenarios | 2 |

**Relations by kind**

| Source → receiver | Count |
|---|---|
| boolean → integer | 4 |
| boolean → category | 3 |
| boolean → decimal | 2 |
| category → float | 2 |
| category → integer | 2 |
| boolean → time | 1 |
| category → category | 1 |

## Data preview

First 10 rows:

| transaction_id | tx_date | tx_time | customer_segment | credit_limit | annual_income | customer_age | cards_held | amount | merchant_category | mcc_code | entry_mode | card_present | rewards_tier | distance_km | velocity_1h | failed_pin_attempts | account_age_days | amount_to_limit | available_credit | income_to_limit | amount_per_card | pin_risk | velocity_amount | country_match | is_fraud | label |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| TX-000001 | 2026-09-14 | 23:27:39 | Premium | 42346.24 | 92164.74 | 34 | 4 | 60.46 | Dining | 5812 | Chip | Yes | Platinum | 11.28 | 0 | 0 | 108 | 0.0014 | 42285.78 | 2.18 | 15.12 | 0.0 | 0.0 | Same | False | 0 |
| TX-000002 | 2026-11-10 | 23:57:00 | Premium | 16707.03 | 389253.58 | 59 | 4 | 358.14 | Grocery | 5411 | Chip | Yes | Gold | 58.54 | 2 | 0 | 1517 | 0.0214 | 16348.89 | 23.3 | 89.54 | 0.0 | 716.28 | Same | False | 0 |
| TX-000003 | 2026-10-09 | 19:31:16 | Premium | 37244.90 | 160273.64 | 72 | 5 | 235.77 | Dining | 5812 | Online | No | Platinum | 41.39 | 2 | 0 | 3519 | 0.0063 | 37009.13 | 4.3 | 47.15 | 0.0 | 471.54 | Same | False | 0 |
| TX-000004 | 2026-09-15 | 16:30:30 | Student | 1857.29 | 24728.11 | 18 | 1 | 286.05 | Grocery | 5411 | Contactless | Yes | Basic | 7.57 | 1 | 0 | 2012 | 0.154 | 1571.24 | 13.31 | 286.05 | 0.0 | 286.05 | Same | False | 0 |
| TX-000005 | 2026-11-07 | 17:40:57 | Student | 1980.91 | 15133.56 | 20 | 2 | 56.63 | Retail | 5311 | Online | No | Basic | 23.37 | 0 | 0 | 1783 | 0.0286 | 1924.28 | 7.64 | 28.32 | 0.0 | 0.0 | Same | False | 0 |
| TX-000006 | 2026-09-18 | 08:13:08 | Standard | 6354.36 | 73378.82 | 46 | 2 | 202.39 | Dining | 5812 | Chip | Yes | Basic | 58.62 | 1 | 0 | 3403 | 0.0319 | 6151.97 | 11.55 | 101.2 | 0.0 | 202.39 | Same | False | 0 |
| TX-000007 | 2026-10-25 | 18:01:34 | Standard | 4813.91 | 26745.25 | 58 | 1 | 374.29 | Retail | 5311 | Online | No | Silver | 35.58 | 2 | 0 | 1881 | 0.0778 | 4439.62 | 5.56 | 374.29 | 0.0 | 748.58 | Same | False | 0 |
| TX-000008 | 2026-11-01 | 10:14:32 | Standard | 8259.51 | 67393.92 | 50 | 1 | 304.10 | Retail | 5311 | Contactless | Yes | Silver | 58.04 | 0 | 0 | 3400 | 0.0368 | 7955.41 | 8.16 | 304.1 | 0.0 | 0.0 | Same | False | 0 |
| TX-000009 | 2026-09-30 | 15:06:33 | Standard | 7555.85 | 49024.03 | 60 | 2 | 99.20 | Grocery | 5411 | Contactless | Yes | Basic | 57.15 | 1 | 0 | 3121 | 0.0131 | 7456.65 | 6.49 | 49.6 | 0.0 | 99.2 | Same | False | 0 |
| TX-000010 | 2026-09-21 | 06:49:41 | Student | 732.13 | 13291.60 | 25 | 1 | 123.29 | Grocery | 5411 | Online | No | Basic | 16.86 | 2 | 0 | 2143 | 0.1684 | 608.84 | 18.15 | 123.29 | 0.0 | 246.58 | Same | False | 0 |

## Details

| | |
|---|---|
| Format | Parquet |
| Level | Extreme |
| Domain | Fraud detection |
| Rows | 2,000 |
| Seed | 2026 |
| Data locale | `en_US` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Data Science → Parquet** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
