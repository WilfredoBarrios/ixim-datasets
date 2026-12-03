# What is an Ixim Blueprint?

<!-- infographic -->

An **Ixim Blueprint** is the design of a dataset, saved as a single `.iximx` file. Think of it as an architect's
plan: the building is the data you generate; the blueprint is what lets anyone build it again, or change it.

## What a blueprint holds

- **Structure:** the tables (SQL, SQLite), sheets (XLSX) or levels (JSON, XML, YAML) and their fields.
- **Fields:** type, ranges, categories with their shares, dates, formats, formulas.
- **Relations:** rules between fields (a status that decides the dates, a product that decides the price) and keys
  between tables.
- **Messenger fields:** values that travel between levels or tables — an order total that comes up from its lines,
  a tax rate that comes down from the region.
- **Noise and error scenarios:** dirty data on purpose (empty cells, bad formats, duplicates, orphan keys), with the
  share you choose.
- **Seed and data locale:** the seed makes the result repeatable; the locale decides names, cities and phone formats.

## Why it matters

- **Reproducible:** same seed + same blueprint + same exact Ixim version = the same bytes.
- **Editable:** change one rule and regenerate, instead of editing thousands of rows.
- **Shareable:** a `.iximx` is a small ZIP with JSON inside; it travels better than the data it produces.
- **Open format:** the [`.iximx` specification](iximx-specification.md) is public under CC BY 4.0.

Ixim does not clean or anonymize real data. It generates fictional data — clean, or dirty on purpose — from a design.
