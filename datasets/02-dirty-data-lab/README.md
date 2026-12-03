> **Contains intentional dirty data** in `dirty/` (the files in `clean/` have none).

# Dirty Data Lab

One online-store orders table (1,000 rows, `en_US`), generated twice from the same design and the same seed:

- `clean/` — noise and error scenarios turned off. Every relation holds (status vs. dates, product vs. price, email follows the customer's name).
- `dirty/` — the same rows with realistic problems added on purpose.

Each folder has the CSV and the XLSX output and the two blueprints (`.csv.iximx`, `.xlsx.iximx`).

## What is dirty, and how much

| Problem | Where | Share |
|---|---|---|
| Extra spaces and mixed casing | customer | about 3% of cells |
| Badly formatted emails | email | about 2% of cells |
| Out-of-range values | quantity | about 1% of cells |
| Mixed date formats | order_date | about 2% of cells |
| Empty values | phone, notes | about 5% and 30% of cells |
| Duplicated rows (same order_id) | whole row | about 3% of rows |
| Malformed rows (CSV) | whole row | about 2% of rows |
| Blank lines | whole row | about 1% of rows |

The affected cells are not listed on purpose: finding them is the exercise. Compare your cleaned result with `clean/`.

**Ixim does not clean data.** It generates clean and dirty scenarios so you can test and teach cleaning, validation and import code.

Regenerate with Ixim 2027.1.0. Checksums: `metadata.json`.
