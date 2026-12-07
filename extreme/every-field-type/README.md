# Every field type

A SaaS subscription ledger with all 20 Ixim field types in one wide table, one-to-many relations and formulas that depend on other formulas.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/extreme/every-field-type/every-field-type.csv.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/extreme/every-field-type/data/every-field-type.csv)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Why it's extreme

- **All 20 field types** in one table: text, name, email, phone, date, datetime, time, integer, float, price, boolean, category, region, city, postal code, UUID, company, address, sequence and regex.
- **One source, many receivers:** the plan decides six fields at once (seats, price per seat, support tier, priority support, SLA hours and support start); the billing cycle decides three; the signup date decides the renewal, the last login and the onboarding calls.
- **Relations from every kind of source:** category, boolean and date sources, with integer, decimal, boolean, category, time, date, datetime, text and email targets.
- **Formulas on formulas:** list price → discount → net → billed amount → sales tax → invoice total.
- The email follows the contact name and every phone is in the fictional 555-0100 to 555-0199 range.

Counted from the blueprint; level **Extreme** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 1 |
| Fields | 37 |
| Relations | 16 |
| Messenger pairs | 0 |
| Formulas | 6 |
| Noisy fields and error scenarios | 0 |

**Relations by kind**

| Source → receiver | Count |
|---|---|
| category → integer | 3 |
| category → float | 2 |
| category → name | 1 |
| category → category | 1 |
| category → time | 1 |
| category → boolean | 1 |
| category → text | 1 |
| boolean → category | 1 |
| date → integer | 1 |
| boolean → decimal | 1 |
| date → date | 1 |
| date → datetime | 1 |
| category → email | 1 |

## Data preview

First 10 rows:

| subscription_id | account_id | company | contact | email | phone | address | city | state | zip_code | plan | seats | price_per_seat | support_tier | priority_support | sla_hours | support_start | billing_cycle | months_billed | discount_pct | billing_note | is_active | account_status | onboarding_calls | health_score | signup_date | renewal_date | last_login | setup_fee | invoice_code | list_monthly | discount_amount | net_monthly | billed_amount | sales_tax | invoice_total |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| SUB-00001 | aaa45b8a-9776-4099-9e55-8dc5f5661547 | Flores PLC | Eric Lambert | eric.lambert@example.net | 647-555-0125 | 99869 Potter Radial, Allenland, DE 38150 | South Alexanderfort | Utah | 41688 | Pro | 20 | 39.00 | Standard | No | 38 | 08:00:00 | Annual | 12 | 15.00 | Billed once a year | Yes | Active | 6 | 90 | 2026-01-08 | 2027-01-11 | 2026-11-19 14:13:31 | 457.99 | INV-939426 | 780.00 | 117.00 | 663.00 | 7956.00 | 656.37 | 9070.36 |
| SUB-00002 | 826beece-4ac8-4360-8e69-6909da6e8bb9 | Sanders LLC | Jose Ware | jose.ware@example.org | 617-555-0159 | Unit 5681 Box 5188, DPO AA 38197 | Thomasshire | Maryland | 03743 | Pro | 23 | 39.00 | Standard | No | 31 | 08:00:00 | Annual | 12 | 15.00 | Billed once a year | Yes | Active | 0 | 60 | 2025-01-16 | 2027-01-18 | 2026-10-05 13:39:46 | 129.57 | INV-608242 | 897.00 | 134.55 | 762.45 | 9149.40 | 754.83 | 10033.80 |
| SUB-00003 | 5e64b4f5-4b56-418c-82de-5afda206ca09 | Wood, Murray and Davis | Brady Rhodes | brady.rhodes@correo.test | 217-555-0103 | 68976 Richard Port Suite 880, Port David, AR 92862 | Lake Cindyfort | Georgia | 63692 | Starter | 3 | 19.00 | Standard | No | 68 | 09:00:00 | Annual | 12 | 15.00 | Billed once a year | No | Cancelled | 2 | 26 | 2025-08-16 | 2027-09-06 | 2026-07-13 08:49:37 | 410.52 | INV-459173 | 57.00 | 8.55 | 48.45 | 581.40 | 47.97 | 1039.89 |
| SUB-00004 | 89f95044-53da-4690-ad3b-a47cc399ebec | Atkinson Inc | Melissa Pineda | melissa.pineda@example.org | 214-555-0161 | 784 Santiago Inlet Suite 663, Marietown, AZ 20141 | Larafort | Mississippi | 26694 | Starter | 3 | 19.00 | Standard | No | 56 | 09:00:00 | Annual | 12 | 15.00 | Billed once a year | Yes | Active | 1 | 87 | 2024-12-30 | 2027-01-09 | 2026-04-05 04:20:45 | 234.25 | INV-839966 | 57.00 | 8.55 | 48.45 | 581.40 | 47.97 | 863.62 |
| SUB-00005 | 78a6d908-5569-4269-b294-7ecfed0f9404 | Schwartz-Owens | Janet Kaiser | janet.kaiser@example.org | 720-555-0141 | 8045 Rangel Courts Suite 847, South Megan, NJ 08928 | Rebeccastad | Connecticut | 26005 | Business | 75 | 69.00 | Premium | Yes | 5 | 07:00:00 | Annual | 12 | 15.00 | Billed once a year | Yes | Active | 5 | 90 | 2026-06-10 | 2027-07-06 | 2026-11-06 08:47:54 | 101.57 | INV-025686 | 5175.00 | 776.25 | 4398.75 | 52785.00 | 4354.76 | 57241.33 |
| SUB-00006 | cf1abbb2-ea88-49e4-b9f6-7ee6b2d4250f | Gates, Thomas and Hendricks | Drew Rivera | drew.rivera@example.net | 504-555-0188 | 819 John River Apt. 845, North Lawrence, OR 75773 | Norrisberg | Ohio | 29720 | Pro | 20 | 39.00 | Standard | No | 40 | 08:00:00 | Monthly | 1 | 0.00 | Billed every month | Yes | Active | 2 | 81 | 2025-05-26 | 2027-06-18 | 2026-09-09 07:31:46 | 493.24 | INV-710525 | 780.00 | 0.00 | 780.00 | 780.00 | 64.35 | 1337.59 |
| SUB-00007 | 5a01049a-378f-474e-9001-cbf64a9b08bf | Matthews-Mullen | Don Wolfe | don.wolfe@example.org | 512-555-0138 | 62294 Myers Drive Apt. 601, Barronton, MP 45985 | Sarahtown | Alaska | 67398 | Business | 35 | 69.00 | Premium | Yes | 5 | 07:00:00 | Annual | 12 | 15.00 | Billed once a year | Yes | Active | 1 | 93 | 2025-10-19 | 2027-11-11 | 2026-10-23 00:54:04 | 210.82 | INV-358146 | 2415.00 | 362.25 | 2052.75 | 24633.00 | 2032.22 | 26876.04 |
| SUB-00008 | 9d9a6a88-4dfe-4abe-9917-55a086ae8494 | Murphy-Torres | Bernard Curtis | bernard.curtis@example.com | 404-555-0180 | 7992 Brittany Ford, Hansonmouth, PA 31083 | New Raymondborough | Tennessee | 23224 | Pro | 25 | 39.00 | Standard | No | 35 | 08:00:00 | Annual | 12 | 15.00 | Billed once a year | Yes | Active | 4 | 77 | 2026-03-16 | 2027-04-07 | 2026-11-21 20:58:06 | 282.40 | INV-382979 | 975.00 | 146.25 | 828.75 | 9945.00 | 820.46 | 11047.86 |
| SUB-00009 | 26e70593-352b-45f1-84e5-768826f3910d | Wong Inc | Doris Webster | doris.webster@ejemplo.test | 213-555-0129 | 0283 Ethan Vista, South Joshua, ND 54776 | South Kevinstad | Idaho | 35031 | Starter | 2 | 19.00 | Standard | No | 57 | 09:00:00 | Annual | 12 | 15.00 | Billed once a year | No | Cancelled | 4 | 2 | 2026-08-17 | 2027-08-26 | 2026-10-29 08:28:57 | 168.15 | INV-747329 | 38.00 | 5.70 | 32.30 | 387.60 | 31.98 | 587.73 |
| SUB-00010 | 48683317-d73b-42b7-b32e-ea3715828c84 | Jimenez-Deleon | Joanna Levine | joanna.levine@ejemplo.test | 202-555-0135 | 58771 Cabrera Vista Apt. 301, Brewerchester, ND 88371 | North Michael | Hawaii | 46599 | Pro | 18 | 39.00 | Standard | No | 27 | 08:00:00 | Monthly | 1 | 0.00 | Billed every month | Yes | Active | 1 | 74 | 2025-05-13 | 2027-06-03 | 2026-10-19 11:46:06 | 104.38 | INV-710633 | 702.00 | 0.00 | 702.00 | 702.00 | 57.92 | 864.30 |

## Details

| | |
|---|---|
| Format | CSV |
| Level | Extreme |
| Domain | SaaS subscriptions |
| Rows | 1,000 |
| Seed | 2026 |
| Data locale | `en_US` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

> City, state and ZIP code show the three location types; they are drawn independently, because a coherent city, state and ZIP needs a country catalog installed in Ixim.

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Tabular → CSV** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
