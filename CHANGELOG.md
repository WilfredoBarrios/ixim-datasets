# Changelog

## 0.2.0 — preview

Up to date with Ixim Studio 2027.1.0. **No dataset changed:** every data file is byte for byte the same as in 0.1.0
(regenerated from its blueprint and compared).

- **DOI:** archived on Zenodo, [10.5281/zenodo.24915201](https://doi.org/10.5281/zenodo.24915201) (all versions);
  badge in the README and DOI in `CITATION.cff`.
- **Ixim concepts** (`docs/concepts/`, English and Spanish, CC BY 4.0): Ixim Blueprint, field relations, messenger
  fields and intentional errors; linked from the README with the `.iximx` specification.
- **Blueprint cards:** every example has `card.md`, the blueprint card exported from Ixim (quality, rules that
  always hold, structure, how each column is generated, intentional errors, uses and warnings), linked from its
  README.
- **Dirty Data Lab** is now one blueprint with the *Intentional errors* switch: `clean/` has it off and `dirty/` has
  it on. The outputs did not change.
- **Blueprints** re-saved with Ixim 2027.1.0: each `.iximx` carries the card summary and its fingerprint
  (`ficha/resumen.json`, revision 4 of the specification). Checksums updated in every `metadata.json`.
- `.iximx` specification copy updated (§7.1 envelope and revision 4).

## 0.1.0 — preview

First public preview, generated from the Ixim Studio source before the public release.

- **Complete Store** (PostgreSQL and SQLite): 8 related tables, 28 messenger pairs.
- **Dirty Data Lab** (CSV and XLSX): the same orders blueprint, clean and dirty.
- **Format samples:** 45 samples, 15 formats × 3 levels.
- **Blank Blueprint** template.
- **Extreme cases:** a fourth level, Extreme, measured from each blueprint
  ([complexity levels](docs/complexity-levels.md)); four new cases in `extreme/` (15-level nested JSON, every field
  type in CSV, a 12-sheet workbook, an ML-ready Parquet with a 1% rare class) and Complete Store, all on the home
  page with why each one is extreme.
- Catalog (`CATALOG.md`, `catalog/datasets.json`, `catalog/datasets.csv`), getting-started guide, FAQ and the
  `.iximx` specification.
- Navigation: `CATALOG.md` lists every dataset with a thumbnail and direct `.iximx` and data downloads; each folder
  has a capture of its blueprint open in Ixim, a data preview and download links; shorter paths
  (`format-samples/csv-basic/`); PDF Form outputs also ship as a ZIP; Dirty Data Lab phones use only 555-0100 to
  555-0199.

The datasets will be regenerated with the public release of Ixim Studio (January 1, 2027) as version 1.0.0.
