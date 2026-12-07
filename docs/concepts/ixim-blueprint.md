# Ixim Blueprint

Author: Wilfredo Barrios, Coding5s, Guatemala · Date: 2026-12-06 · License: CC BY 4.0

[Español](ixim-blueprint.es.md)

## In one sentence

An **Ixim Blueprint** is the design of a dataset: everything that decides which data is generated, saved in a single
`.iximx` file so that anyone can build the same data again, or change it.

Think of an architect's plan. The building is the data you get (a CSV, a JSON, an SQL script…). The blueprint is the
drawing that lets anyone build that exact building again, or a modified version of it.

## What a blueprint holds

| Part | What it decides | Small example |
|---|---|---|
| Structure | Tables, sheets or levels, and the fields of each one | `orders` with `order_id`, `store`, `order_date`, `total` |
| Field settings | Type, ranges, categories, percentages of empty values | `quantity` is an integer from 1 to 20 |
| Field relations | How one field decides another in the same row | `store` decides `delivery_days` |
| Messenger fields | Values that travel between levels | the sum of the lines becomes the order total |
| Formulas | Values calculated from other fields | `amount = quantity * unit_price` |
| Intentional errors | Noise per field and error scenarios per format | 3 % of `store` with extra spaces |
| Catalogs | Country data used by names, cities and regions | regions and cities of Guatemala |
| Seed and rows | Which random sequence is used and how many records | seed `20261206`, 5 000 rows |
| Regional language | How dates, numbers and texts are written | `es-GT`, `en`, `pt` |

See also: [Field relations](field-relations.md) · [Messenger fields](messenger-fields.md) ·
[Intentional errors](intentional-errors.md).

## The `.iximx` file

A blueprint is saved as one file with the `.iximx` extension. Its name usually says the output format:

```
store_orders.csv.iximx
invoices.json.iximx
inventory.sql.iximx
```

From the outside it is a ZIP container. Inside, the structured parts are JSON files with published schemas, so any
program can read, compare and validate a blueprint without Ixim. Besides the design itself, the file can carry:

- the country catalogs the design uses, in full (a blueprint never depends on a catalog that is not inside it);
- a card with a title, description, author, license and tags;
- free documentation in Markdown;
- preview images and, for PDF Form, the page design and its images.

The format is described in detail in [the `.iximx` specification](../iximx-specification.md).

## The seed and determinism

Synthetic data looks random, but in Ixim it is **reproducible**. Every blueprint has a **seed**: a number that fixes the
whole random sequence used to generate the data.

The central law:

> **Same blueprint + same seed + same Ixim version = the same bytes.**

Not "similar data". The same file, byte for byte. Two people on two computers who open the same blueprint, keep the
seed and generate with the same version get identical files, and can check it with a SHA-256 hash.

Example with a small store dataset:

```
Blueprint: store_orders.csv.iximx   Seed: 20261206   Rows: 3

order_id,store,order_date,total
1001,Central Store,2026-03-04,152.40
1002,North Mall,2026-03-04,38.90
1003,Central Store,2026-03-05,410.00
```

Generate it again tomorrow, with the same blueprint and seed: you get exactly these three rows. Change the seed to
`20261207` and you get another set of orders, equally valid, and equally reproducible.

### What changes the data, and what does not

| Change | Does the data change? |
|---|---|
| Generate again with nothing changed | No |
| Change the seed | Yes, all of it |
| Change the number of rows | Yes, it is a different file; the design is the same |
| Change the rule of one group in a relation | Only the rows of that group |
| Rename a field | No, only the column header |
| Turn "Intentional errors" off | The errors disappear; the clean data stays the same |
| Open with a different Ixim version | It may change; that is why the version is part of the law |

## The blueprint card

Ixim shows a card for any blueprint (**ⓘ Blueprint card**, next to **Save blueprint**, or Ctrl+I). It is
computed from the blueprint itself, without generating data:

- **quality:** perfect, or which intentional errors it carries and whether the switch is on;
- **rules that always hold:** foreign keys that point to existing parents, totals that add up through messenger
  fields, dates in order;
- **identity:** format, seed, data locale and the blueprint fingerprint (a SHA-256 of the design);
- **structure and columns:** a map of tables, sheets or levels, and how each column is generated;
- **uses and warnings:** what the dataset is good for, and what to watch out for.

The card exports to Markdown and PDF. When the blueprint is saved, a copy of its summary and fingerprint
travels inside the `.iximx`; if the blueprint changes afterwards, the card says the saved copy is out of date.
Every example in this repository includes its card as `card.md`.

## Why this matters

- **Shareable tests.** A team can attach a blueprint to a bug report instead of a 200 MB file. Anyone regenerates the
  exact data that caused the failure.
- **Clean versus dirty.** The same blueprint gives a dataset with intentional errors and, with one switch, its perfect
  version. Both are reproducible, so you can measure exactly what your cleaning process fixed.
- **Small to store.** A blueprint weighs kilobytes; the data it describes can be millions of rows.
- **Readable.** Because the content is JSON with schemas, a blueprint can be reviewed and compared like any text file.

## A blueprint is not the data

A blueprint never contains the generated rows. It contains the instructions to produce them. Opening a blueprint and
generating is how you get the data; publishing a blueprint next to its data lets others verify that the data really
comes from that design.

All data generated from a blueprint is fictitious. Names, stores, orders and amounts are invented, even when they look
real.

## Quick glossary

| Term | Meaning |
|---|---|
| Ixim Blueprint | The design of a dataset |
| `.iximx` | The file that stores a blueprint |
| Field | A column, key or element of the output |
| Level | A table, sheet or nested list inside the data (orders and their lines) |
| Seed | The number that fixes the random sequence |
| Deterministic | Same inputs, same bytes |

---

© 2026 Wilfredo Barrios / Coding5s. Licensed under CC BY 4.0.
