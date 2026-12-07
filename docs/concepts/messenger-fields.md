# Messenger fields

Author: Wilfredo Barrios, Coding5s, Guatemala · Date: 2026-12-06 · License: CC BY 4.0

[Español](messenger-fields.es.md)

## The problem they solve

Some datasets have **levels**: an order with its lines, an invoice with its sections, a table with its child table. If
each level is generated on its own, the order total has nothing to do with its lines, and a line cannot know the
currency of its order.

A **messenger field** carries a value or a calculation from one level to another inside the same dataset. With
messengers, totals add up to the cent and the lines share the facts of their order.

[Field relations](field-relations.md) work inside one row; messengers work **between levels**.

## Vocabulary

| Term | Meaning |
|---|---|
| Upper level / lower level | The one that contains and the one contained (an order and its lines) |
| Boundary | What joins two levels: a list or object field in JSON, XML or YAML; a foreign key column in SQL |
| Reader | The field that reads or calculates on its level and sends the message |
| Writer | The field that receives the message on the other level and publishes it |
| Pair | A reader and its writer, always created, copied and deleted together |
| Message | What travels, with its type |

Readers and writers are **auxiliary**: they never appear in the output file. To show a message, you create a normal
field that uses the writer in a formula.

## Directions: up and down

Each pair travels in one direction across one boundary.

- **Up:** reader on the lower level, writer on the upper level. *The sum of the line amounts goes up to the order.*
- **Down:** reader on the upper level, writer on the lower level. *The order currency goes down to every line.*

When a message goes down, it can only be copied as it is (operation "value").

## Operations

| Operation | What the writer receives | Works with |
|---|---|---|
| Value | The value itself (copy) | Any single value; the only option going down |
| Sum | The total | Integer, Decimal |
| Count | How many values are not empty | Any single value |
| Count records | How many records the lower level has (needs no field) | — |
| Average | The mean, rounded half up | Integer, Decimal |
| Min / Max | The smallest / largest value | Numbers, dates, times, texts |
| First / Last | The first / last value in generation order | Any single value |
| Concatenate | Values joined with a separator | Texts and categories |

Empty values of the source are skipped. "First", "last" and "concatenate" follow the order in which records are
generated (their position in the list).

## Example: an order and its lines

Order P-001, currency USD, tax 12 %.

| Line | quantity | unit_price | amount = quantity × unit_price |
|---|---|---|---|
| 1 | 2 | 10.50 | 21.00 |
| 2 | 1 | 5.25 | 5.25 |
| 3 | 3 | 4.10 | 12.30 |

Pairs and results:

```
SUM(amount)      ─up─►  lines_subtotal = 38.55
COUNT RECORDS    ─up─►  line_count     = 3
VALUE(currency)  ─down► order_currency = USD   (in every line)

tax   = ROUND(lines_subtotal × 0.12, 2) = 4.63
total = lines_subtotal + tax            = 43.18
```

Amounts are rounded to the decimals they are printed with **before** adding, so the total always matches what you
read in the file.

## The summary package

The normal mode sends **one calculated value**. For numeric sources there is a second mode, the **summary package**,
which sends six results at once: count, sum, minimum, maximum, first and last. The writer publishes seven outputs:
those six plus the **average**.

Why it exists: an average of averages is wrong. An invoice with two sections:

```
Section A: 10.00 and 20.00   (average 15.00)
Section B: 5.50              (average 5.50)

Average of averages: (15.00 + 5.50) / 2 = 10.25   ✗ wrong
With packages:       35.50 / 3          = 11.83   ✓ right
```

Packages are combined level by level (counts and sums are added, the smallest minimum and the largest maximum are
kept), and the average is calculated only once, at the top. Ixim warns when two pairs would average an average and
proposes switching them to packages.

## Chained values: crossing several levels

A message crosses **one** boundary. To cross more, pairs are chained: the reader of a level can read the writer that
another pair published on that same level.

```
Invoice ◄─ sum ─ Section ◄─ sum ─ Line
```

Sum of sums, count of counts, min of mins and max of maxes are correct this way. A message can also go down and then
come back up: the tax rate goes down to each line, each line calculates its amount with tax, and the sum goes back up
to the order. What is never allowed is a **cycle**; Ixim rejects it and shows the full chain of fields.

## When there is no data

An order without lines, or a source whose values are all empty, has **no data**. Each pair chooses what its writer
publishes then: **empty**, or a **value** valid for its type.

| Operation | Default when there is no data |
|---|---|
| Sum, count, count records | 0 |
| Everything else | Empty |

Examples: an order without lines gets `lines_subtotal = 0.00` and `line_count = 0`. With "If there is no data =
No labels", a concatenation of empty labels publishes `No labels`. Ixim warns when a writer can be empty and a formula
uses it, or can be 0 and a formula divides by it.

## Laws worth remembering

- A pair exists only along a boundary; flat formats without levels (CSV, for example) have no messengers.
- One reader feeds exactly one writer, and a writer receives from exactly one reader.
- Readers are private: no formula or relation can read them; they read the writer instead.
- Writers receive no noise and their type is fixed by the reader.
- Messengers use no random numbers: adding or removing a pair does not change any other value of the
  [Ixim Blueprint](ixim-blueprint.md).
- **Clean first:** every message is calculated on clean values; [intentional errors](intentional-errors.md) are
  applied afterwards. If noise later changes a printed line amount, the order total stays the clean 43.18, and Ixim
  warns that it may not match the printed lines.

---

© 2026 Wilfredo Barrios / Coding5s. Licensed under CC BY 4.0.
