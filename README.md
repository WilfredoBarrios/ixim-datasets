**English** · [Español](README.es.md)

# Ixim Datasets

[![DOI](https://zenodo.org/badge/github/1481456125.svg)](https://doi.org/10.5281/zenodo.24915201)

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

## 🔥 Extreme cases

Small files, extreme blueprints: deep nesting, many tables or sheets, one field deciding many others, and values that flow between levels through messenger pairs. Every case is audited: 0 incoherences. [How levels are measured →](docs/complexity-levels.md)

| | Format | Case | Why it's extreme | Level | Key numbers | Blueprint |
|---|---|---|---|---|---|---|
| <a href="datasets/01-complete-store/"><img src="datasets/01-complete-store/preview/blueprint.png" width="140" alt="Complete Store"></a> | SQL + SQLite | **[Complete Store](datasets/01-complete-store/)** | 8 related tables whose totals add up in cascade through messenger pairs | ![Extreme](https://img.shields.io/badge/level-Extreme-d73a49) | 8 tables · 28 messenger pairs | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/datasets/01-complete-store/complete-store.sql.iximx) |
| <a href="extreme/15-level-nested-document/"><img src="extreme/15-level-nested-document/preview/blueprint.png" width="140" alt="15-level nested document"></a> | JSON | **[15-level nested document](extreme/15-level-nested-document/)** | A rate flows down 14 levels and totals add up 14 levels | ![Extreme](https://img.shields.io/badge/level-Extreme-d73a49) | 15 levels · 57 messenger pairs | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/extreme/15-level-nested-document/15-level-nested-document.json.iximx) |
| <a href="extreme/every-field-type/"><img src="extreme/every-field-type/preview/blueprint.png" width="140" alt="Every field type"></a> | CSV | **[Every field type](extreme/every-field-type/)** | All 20 field types, 16 relations and a six-step formula chain | ![Extreme](https://img.shields.io/badge/level-Extreme-d73a49) | 20 field types · 16 relations | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/extreme/every-field-type/every-field-type.csv.iximx) |
| <a href="extreme/multi-sheet-workbook/"><img src="extreme/multi-sheet-workbook/preview/blueprint.png" width="140" alt="Multi-sheet workbook"></a> | Excel (XLSX) | **[Multi-sheet workbook](extreme/multi-sheet-workbook/)** | 12 sheets, each with its own relations and formula chains | ![Extreme](https://img.shields.io/badge/level-Extreme-d73a49) | 12 sheets · 27 relations · 21 formulas | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/extreme/multi-sheet-workbook/multi-sheet-workbook.xlsx.iximx) |
| <a href="extreme/ml-ready-imbalanced/"><img src="extreme/ml-ready-imbalanced/preview/blueprint.png" width="140" alt="ML-ready imbalanced"></a> | Parquet | **[ML-ready imbalanced](extreme/ml-ready-imbalanced/)** | A 1% rare class that decides ten features, plus engineered features | ![Extreme](https://img.shields.io/badge/level-Extreme-d73a49) | 1% rare class · 15 relations · 8 formulas | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/extreme/ml-ready-imbalanced/ml-ready-imbalanced.parquet.iximx) |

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
- **[Extreme cases](#-extreme-cases)** — four small files with extreme blueprints: 15 nesting levels, all 20
  field types, 12 sheets and a 1% rare class.
- **[Format samples](CATALOG.md)** — 45 samples: 15 formats × 3 levels (basic, intermediate, advanced).
- **[Blank Blueprint](templates/blank-blueprint/)** — a three-field starting point.

Full list with formats, audiences and row counts: **[CATALOG.md](CATALOG.md)**
(machine-readable: [`catalog/datasets.json`](catalog/datasets.json), [`catalog/datasets.csv`](catalog/datasets.csv)).

## What is an Ixim Blueprint?

An Ixim Blueprint is the design of a dataset: its tables or levels, fields, relations, rules, noise and seed, saved
as one `.iximx` file. The data is the result; the blueprint is how to get it again. Read
[What is an Ixim Blueprint?](docs/what-is-an-ixim-blueprint.md) and the open
[`.iximx` specification](docs/iximx-specification.md).

## Ixim concepts

Short public notes on what Ixim does: vocabulary, rules, behavior and examples (CC BY 4.0).

- [Ixim Blueprint](docs/concepts/ixim-blueprint.md): the design that produces a dataset, and its blueprint card.
- [Field relations](docs/concepts/field-relations.md): one field deciding the values of others.
- [Messenger fields](docs/concepts/messenger-fields.md): values that travel between tables and levels.
- [Intentional errors](docs/concepts/intentional-errors.md): noise, error scenarios, «clean first» and the on/off switch.
- [The `.iximx` specification](docs/iximx-specification.md): the open format of the blueprint file.

## Reproducibility

Same seed + same blueprint + same exact Ixim version = the same bytes. Each folder's `metadata.json` records the
Ixim version, the seed, the data locale and the SHA-256 of every file, so you can check what you generate.

## Each folder contains

- the blueprint (`.iximx`) and the generated data (a ZIP when there are many files);
- `preview/`: a capture of the blueprint open in Ixim (and the first page, for PDFs);
- a short `README.md` (the first line says so when the data is dirty on purpose);
- `card.md`: the blueprint card exported from Ixim (what the blueprint guarantees, its structure, columns,
  intentional errors and suggested uses);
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
**Wilfredo Barrios (Coding5s), Ixim Datasets**, DOI [10.5281/zenodo.24915201](https://doi.org/10.5281/zenodo.24915201). Citation details are in
[CITATION.cff](CITATION.cff) (GitHub shows a "Cite this repository" button). For example:

> Barrios, W. (2026). *Ixim Datasets* (Version 0.2.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24915201

The Ixim Studio program is not open source; only the `.iximx` file format specification is public.

## Contributing

Ideas and problem reports are welcome through Issues and Discussions. Files are not accepted for now — see
[CONTRIBUTING.md](CONTRIBUTING.md). Changes are listed in [CHANGELOG.md](CHANGELOG.md).

## Getting started

[Getting started](docs/getting-started.md) · [FAQ](docs/faq.md)

---

**Make your own datasets:** [download Ixim Studio](https://software.coding5s.com/ixim).
