**English** · [Español](README.es.md)

# Ixim Datasets

**Ixim — Blueprint-based Synthetic Data Generator**

[**Download Ixim Studio →**](https://software.coding5s.com/ixim)

Free, fictional datasets made with Ixim Studio, each shipped with the **Ixim Blueprint** (`.iximx`) that produced it.
Use the data as it is, or open the blueprint in Ixim to change rows, seeds, fields or formats and generate your own.
Everything here is synthetic: no real people, companies or transactions.

> **Preview — Ixim Studio launches January 1, 2027. Datasets will be regenerated with the public release.**

## [📂 Browse all datasets and download blueprints →](CATALOG.md)

| | Featured | Blueprint |
|---|---|---|
| <a href="datasets/01-complete-store/"><img src="datasets/01-complete-store/preview/blueprint.png" width="160" alt="Complete Store"></a> | **[Complete Store](datasets/01-complete-store/)** — 8 related tables | [⬇ .iximx (PostgreSQL)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/datasets/01-complete-store/complete-store.sql.iximx) · [⬇ .iximx (SQLite)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/datasets/01-complete-store/complete-store.sqlite.iximx) |
| <a href="datasets/02-dirty-data-lab/dirty/"><img src="datasets/02-dirty-data-lab/dirty/preview/blueprint.png" width="160" alt="Dirty Data Lab"></a> | **[Dirty Data Lab](datasets/02-dirty-data-lab/)** — the same orders, clean and dirty | [⬇ .iximx (clean)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/datasets/02-dirty-data-lab/clean/dirty-data-lab-clean.csv.iximx) · [⬇ .iximx (dirty)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/datasets/02-dirty-data-lab/dirty/dirty-data-lab-dirty.csv.iximx) |
| <a href="templates/blank-blueprint/"><img src="templates/blank-blueprint/preview/blueprint.png" width="160" alt="Blank Blueprint"></a> | **[Blank Blueprint](templates/blank-blueprint/)** — a three-field starting point | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/templates/blank-blueprint/blank-blueprint.csv.iximx) |

## Choose by profile

| You are… | Start with | Why |
|---|---|---|
| **QA / testing** | [Dirty Data Lab](datasets/02-dirty-data-lab/) · [CSV samples](CATALOG.md#csv) | duplicates, malformed and blank rows, bad emails — on purpose |
| **Data science** | [Dirty Data Lab](datasets/02-dirty-data-lab/) · [Parquet](CATALOG.md#parquet) · [NumPy](CATALOG.md#numpy) | a clean and a dirty copy of the same data, ready to compare |
| **Teachers** | [Complete Store](datasets/01-complete-store/) · [Dirty Data Lab](datasets/02-dirty-data-lab/) | a relational schema for SQL classes and a cleaning exercise with its answer |
| **Developers** | [Complete Store](datasets/01-complete-store/) · [JSON](CATALOG.md#json) · [SQL](CATALOG.md#sql) | foreign keys that resolve, totals that add up, nested documents |

## Featured

- **[Complete Store](datasets/01-complete-store/)** — 8 related tables (PostgreSQL and SQLite) whose order totals add
  up from their lines, with taxes and discounts coming down from regions and promotions.
- **[Dirty Data Lab](datasets/02-dirty-data-lab/)** — one orders table in CSV and XLSX, generated clean and dirty
  from the same blueprint and seed.
- **[Format samples](CATALOG.md)** — 45 samples: 15 formats × 3 levels (basic, intermediate, advanced).
- **[Blank Blueprint](templates/blank-blueprint/)** — a three-field starting point.

Full list with formats, audiences and row counts: **[CATALOG.md](CATALOG.md)**
(machine-readable: [`catalog/datasets.json`](catalog/datasets.json), [`catalog/datasets.csv`](catalog/datasets.csv)).

## What is an Ixim Blueprint?

An Ixim Blueprint is the design of a dataset: its tables or levels, fields, relations, rules, noise and seed, saved
as one `.iximx` file. The data is the result; the blueprint is how to get it again. Read
[What is an Ixim Blueprint?](docs/what-is-an-ixim-blueprint.md) and the open
[`.iximx` specification](docs/iximx-specification.md).

## Reproducibility

Same seed + same blueprint + same exact Ixim version = the same bytes. Each folder's `metadata.json` records the
Ixim version, the seed, the data locale and the SHA-256 of every file, so you can check what you generate.

## Each folder contains

- the blueprint (`.iximx`) and the generated data (a ZIP when there are many files);
- `preview/`: a capture of the blueprint open in Ixim (and the first page, for PDFs);
- a short `README.md` (the first line says so when the data is dirty on purpose);
- `metadata.json`: title, audience, difficulty, formats, tables and rows, seed, data locale, Ixim version,
  dirty-data details and checksums.

## Ixim licenses

Every table here has 2,000 rows or fewer. Ixim limits the rows per table by license:

| License | Rows per table |
|---|---|
| Trial | up to 50,000 |
| Free | up to 2,000 |
| Pro | no limit |

Details: [software.coding5s.com/ixim](https://software.coding5s.com/ixim).

## All data is fictional

Names, addresses, emails, phone numbers, companies and amounts are generated. Email addresses use reserved example
domains. Any resemblance to real people or businesses is coincidental.

## License and citation

Datasets, blueprints and documentation: [CC BY 4.0](LICENSE). You may use them commercially; please credit
**Wilfredo Barrios (Coding5s), Ixim Datasets**. Citation details are in [CITATION.cff](CITATION.cff) (GitHub shows a
"Cite this repository" button); a Zenodo DOI will be added with the first release.

The Ixim Studio program is not open source; only the `.iximx` file format specification is public.

## Contributing

Ideas and problem reports are welcome through Issues and Discussions. Files are not accepted for now — see
[CONTRIBUTING.md](CONTRIBUTING.md). Changes are listed in [CHANGELOG.md](CHANGELOG.md).

## Getting started

[Getting started](docs/getting-started.md) · [FAQ](docs/faq.md)

---

**Make your own datasets:** [download Ixim Studio](https://software.coding5s.com/ixim).
