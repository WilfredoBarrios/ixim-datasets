# Dirty Data Lab

One online-store orders table (1,000 rows, `en_US`) and **one blueprint**, generated twice with the same seed:
once with the **Intentional errors** switch off and once with it on.

| Output | Switch | What it is | Open |
|---|---|---|---|
| **Clean** | off | the blueprint's perfect version; every relation holds | [clean/](clean/) |
| **Dirty** ⚠ | on | the same rows with realistic problems added on purpose | [dirty/](dirty/) |

The blueprint in `clean/` and the one in `dirty/` are the same design; only the switch differs. With the switch off, Ixim keeps the noise and error settings but does not apply them, and the result is identical, byte for byte, to a blueprint without them. Open either one in Ixim and flip the switch (above the **Intentional errors** tab, or in the blueprint card) to get the other output. [How the switch works →](../../docs/concepts/intentional-errors.md)

Each output has its CSV and XLSX blueprints (`.iximx`), its data and its blueprint card (`card.md`), with direct downloads in its README.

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

The affected cells are not listed on purpose: finding them is the exercise. Compare your cleaned result with the clean output. Phone numbers use only the fictional 555-0100 to 555-0199 range.

**Ixim does not clean data.** It generates clean and dirty scenarios so you can test and teach cleaning, validation and import code.
