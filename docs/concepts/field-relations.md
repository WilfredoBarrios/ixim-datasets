# Field relations

Author: Wilfredo Barrios, Coding5s, Guatemala · Date: 2026-12-06 · License: CC BY 4.0

[Español](field-relations.es.md)

## What a relation is

A **field relation** makes one field decide how another field is generated **in the same row**. Without relations,
each field is random on its own: a laptop could be ordered 500 times and a cancelled order could have a delivery date.
With relations, the data follows the rules of the business.

Every relation has two ends:

- the **source**: the field whose value decides (for example `product`);
- the **receiver**: the field that is generated according to that value (for example `quantity`).

```
product  ──►  quantity
(source)      (receiver)
```

Relations live inside an [Ixim Blueprint](ixim-blueprint.md) and work inside one table, sheet or level. To carry values
between levels (an order and its lines), use [messenger fields](messenger-fields.md) instead.

## Letters: one source, several receivers

Each source gets a **letter** (A, B, C… Z, then AA, AB…). All the relations of that source share its letter and are
numbered:

| Relation | Source | Receiver |
|---|---|---|
| A·1 | `product` | `quantity` |
| A·2 | `product` | `unit_price` |
| A·3 | `product` | `warranty_months` |
| B·1 | `store` | `delivery_days` |

A source keeps its letter for good, even when other relations are created or deleted. The numbers after the dot are
renumbered when a relation is deleted.

## The laws

These rules always hold. The screen does not let you break them.

1. **Two fields, one direction.** A relation goes from the source to the receiver, never back.
2. **One receiver, one source.** A receiver listens to a single source. If `quantity` depends on `product`, it cannot
   also depend on `store`.
3. **One source, many receivers.** A source can decide several fields at once (A·1, A·2, A·3 above).
4. **Source or receiver, never both.** A field that receives cannot be the source of another relation.
5. **No chains, no cycles.** `region → city → postal_code` cannot be built as a chain; `A → B → A` never.
6. **A formula result does not take part.** A field calculated by a formula is neither source nor receiver. A field
   that a formula only *uses* can be either: the formula sees the value the relation decided.
7. **The receiver does not ask for unique values.** A rule limits values per group, so uniqueness could not be kept.
8. **The receiver does not sort its values.** A sorted column cannot obey a different rule in every row.

## What can be a source

| Source type | How its rows are organized |
|---|---|
| Category | One row per group and one per value |
| Boolean | Two rows: true and false |
| Integer, Decimal or Date (in Groups mode) | One row per group of the field |
| Time or Date-time (with time bands) | One row per time band |

## Rules: by value, by group, by default

In the relation editor each row of the source gets a **rule**. In every generated row, Ixim applies the most specific
rule available:

> **value rule › group rule › the receiver's own settings**

Example with `product` (grouped) deciding `quantity`:

| Source row | Rule for `quantity` |
|---|---|
| Group *Computing* | Own range: 1 to 3 |
| Value *Laptop* (in Computing) | Fixed value: 1 |
| Group *Furniture* | Use the field's own setting (1 to 20) |
| Group *Cancelled* | Empty cell |

Result: a Monitor (Computing) gets 1, 2 or 3; a Laptop always gets 1; a chair (Furniture) gets 1 to 20; a cancelled
order leaves `quantity` empty.

### The four rule modes

| Mode | What comes out |
|---|---|
| Use the field's own setting | The receiver as configured, as if there were no relation |
| Own configuration | A range, a % true, dates, times, or values with percentages |
| Fixed value | Always the same value |
| Empty cell | The cell is left blank on purpose |

**Conditional empty.** "Empty cell" is how you express "this field must be empty when…". For example, `delivery_date`
is empty when `status` is *Cancelled*, and filled otherwise. The receiver's own "% of empty values" only applies in rows
without a rule, so a rule with its own configuration never leaves surprise blanks.

## Rules per receiver type

| Receiver | What a rule can say | Example |
|---|---|---|
| Integer | A range, step or fixed number | Computing: 1–3 |
| Decimal | A range (values spread evenly; the field's ending such as .99 is kept) | Computing: 600.00–1 800.99 |
| Boolean | A % true, or fixed true/false | VIP: 90 % `active` |
| Date | A date range, weekdays, months | Furniture: only June and December |
| Time, Date-time | A time window or range | Night shift: 22:00–06:00, crossing midnight |
| Category | Values of the receiver with their percentages (adding up to 100 %) | Business: Credit 75 %, Cash 25 % |
| Text | Phrases with their percentages | Free plan: "Try the Pro plan" 60 % |

### Date ranges and date offsets

A Date receiver can follow a **date range** (from 2026-01-01 to 2026-03-31, Monday to Friday). When both ends are dates,
the rule can instead be an **offset in days**:

```
first_order_date = signup_date + 0 to 30 days
```

A negative offset means "before". If the source date is empty, the receiver uses its own settings.

## Relations and intentional errors

Relations are decided on **clean** values. If noise later writes `product` as `"LAPTOP "`, `quantity` still follows the
Laptop rule. Noise on a receiver respects its row's rule: "out of range" for Computing (1–3) gives values just outside,
such as 0 or 4, never 500, and cells that a rule leaves empty stay empty. See
[Intentional errors](intentional-errors.md).

## Reproducibility

With the same seed and the same rows, the same file comes out. Editing the rule of one group only changes the rows of
that group; changing Furniture does not touch a single Computing row. Renaming a field keeps its relations, because
relations follow the field, not its name.

---

© 2026 Wilfredo Barrios / Coding5s. Licensed under CC BY 4.0.
