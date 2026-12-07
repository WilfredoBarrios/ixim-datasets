# Intentional errors

Author: Wilfredo Barrios, Coding5s, Guatemala · Date: 2026-12-06 · License: CC BY 4.0

[Español](intentional-errors.es.md)

## Why make data dirty on purpose

Real files arrive with problems: a name with trailing spaces, a date written two ways, an order that points to a
customer who does not exist. A program that has only seen perfect data breaks the first day. **Intentional errors**
put those problems into synthetic data, **on purpose, at a percentage you choose**, on data that is otherwise
consistent. If your importer fails, you know the failure is the one you planted.

Ixim has two kinds of intentional errors:

1. **Noise per field:** small defects inside cells.
2. **Error scenarios per format:** defects in the structure of the file or of the database.

Both are part of the [Ixim Blueprint](ixim-blueprint.md) and both are reproducible: the same blueprint and seed plant
the same errors in the same places.

## Noise per field

Each field can turn on one or more kinds of noise, each with the **percentage of cells** it affects.

| Kind of noise | Example (clean → dirty) |
|---|---|
| Empty values as errors | `Central Store` → *(empty)* |
| Extra whitespace | `Central Store` → `"  Central Store "` |
| Mixed casing | `Central Store` → `cENTRAL sTORE` |
| Out of range | `quantity` 1–20 → `21` or `0` |
| Duplicates | an `order_id` that repeats an earlier one |
| Invalid format | `2026-03-04` → `2026-13-45` |
| Mixed formats within column | `2026-03-04` and `04/03/2026` in the same column |
| Wrong data type | `quantity` = `three` |
| Invalid value | `status` = `Lost` (not one of the allowed values) |
| Gaps in the sequence | `1001, 1002, 1005` |
| Badly encoded accents | `Petén` → `PetÃ©n` |
| Invalid syntax | an email such as `ana@@store` |

The kinds available depend on the field type: a date can have an invalid format, a number can be out of range, a text
can get extra whitespace.

**Empty on purpose or empty as an error?** A field can also have a legitimate "% of empty values" (a customer who did not
leave a phone number). That is part of the clean data. "Empty values as errors" is noise: blanks that should not be
there.

## Error scenarios per format

Scenarios break the file or the database as a whole, on a percentage of rows or records. Each format offers its own:

| Format | Scenarios |
|---|---|
| CSV, TSV | Malformed rows (more or fewer columns), duplicate rows by key column, blank rows, trailing delimiter (phantom column) |
| JSON, JSONL | Broken syntax, inconsistent value type across records, missing or extra key, duplicate objects by key, blank objects |
| XML | Broken markup, missing or extra element, duplicate record key, blank record |
| YAML | Broken syntax, inconsistent value type, missing or extra key, duplicate record key, empty record |
| XLSX | Broken formula references (`#REF!`), hidden rows |
| SQL | Duplicate primary key, foreign key with no parent row (orphan), NULL in a NOT NULL column |
| LOG | None: log files take neither noise nor scenarios |

Example in SQL, with a 2 % orphan foreign key scenario on `orders.store_id`:

```sql
INSERT INTO stores (store_id, name) VALUES (1, 'Central Store');
INSERT INTO stores (store_id, name) VALUES (2, 'North Mall');
INSERT INTO orders (order_id, store_id, total) VALUES (1001, 1, 152.40);
INSERT INTO orders (order_id, store_id, total) VALUES (1002, 7, 38.90);  -- store 7 does not exist
```

The orphan key has the right type and is guaranteed not to exist among the parent keys, so it tests exactly the
foreign key check. A NULL in a NOT NULL column is a real NULL, and the constraint stays in `CREATE TABLE`.

## The law: clean first

> **Everything is calculated clean first. Then noise is applied. Then the error scenarios.**

Formulas, [field relations](field-relations.md) and [messenger field](messenger-fields.md) totals always use the clean
values. Example with an order:

| Step | Line amounts | Order total |
|---|---|---|
| 1. Clean | 21.00 · 5.25 · 12.30 | 38.55 |
| 2. Noise on one line amount | 21.00 · 5.25 · **12.80** | 38.55 |

The total stays 38.55, the truth. The printed line is the defect your system has to detect: "the lines do not add up to
the total". Likewise, if noise writes `product` as `"LAPTOP "`, `quantity` still follows the Laptop rule.

## The "Intentional errors" switch

Each blueprint has one general switch, **Apply intentional errors**.

- **On** (normal): noise and scenarios are applied in the preview and in the exported files.
- **Off:** the same blueprint generates its **perfect dataset**: no noise and no scenario, in any sheet, table or level.

What the switch guarantees:

1. **Byte for byte.** The dataset with the switch off is identical, byte for byte, to the one you would get by turning
   off every noise and every scenario by hand.
2. **Nothing is deleted.** Noise and scenarios keep their settings, and you can still edit them while paused. Turn the
   switch back on and they return exactly as they were.
3. **One per blueprint.** In formats with several sheets or tables (XLSX, SQL, SQLite), every sheet or table shows the
   switch, but it is the same one: changing it in one changes it in all.
4. **Saved only when off.** The blueprint stores the switch only when it is off. Blueprints that never touched it stay
   exactly as they were.
5. **Visible.** While paused, the error summary turns grey and says "paused", so you never mistake a clean file for a
   dirty one.

### Dirty and clean from one design

```
store_orders.csv.iximx  + seed 20261206  + switch ON   →  orders_dirty.csv
store_orders.csv.iximx  + seed 20261206  + switch OFF  →  orders_clean.csv
```

Both files come from the same clean data; they differ only in the planted errors. Compare them and you
see which values were damaged and how. Run your cleaning process on the dirty file and check its
result against the clean one.

## Good practice

- Start with low percentages (1 % to 5 %) and raise them once your process handles them.
- Plant one kind of error at a time when you are testing a specific check.
- Keep the clean version: with the switch, it costs nothing.
- Remember that a messenger writer receives no noise; put the noise on the visible field that shows it.

---

© 2026 Wilfredo Barrios / Coding5s. Licensed under CC BY 4.0.
