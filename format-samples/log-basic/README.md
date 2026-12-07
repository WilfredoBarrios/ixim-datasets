# Lines with a stable format

An operations team tests its log analyzer, and production logs carry sensitive data and are hard to reproduce.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/log-basic/lines-with-a-stable-format.log.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/log-basic/data/lines-with-a-stable-format.log)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

First 15 lines:

```text
2026-11-24T08:00:00+0000 INFO tienda - Solicitud completada
2026-11-24T08:00:30+0000 INFO tienda - Caché actualizada
2026-11-24T08:01:00+0000 INFO tienda - Pedido registrado
2026-11-24T08:01:30+0000 INFO tienda - Solicitud completada
2026-11-24T08:02:00+0000 INFO tienda - Solicitud completada
2026-11-24T08:02:30+0000 INFO tienda - Sesión iniciada
2026-11-24T08:03:00+0000 INFO tienda - Solicitud completada
2026-11-24T08:03:30+0000 INFO tienda - Pedido registrado
2026-11-24T08:04:00+0000 INFO tienda - Pedido registrado
2026-11-24T08:04:30+0000 INFO tienda - Pedido registrado
2026-11-24T08:05:00+0000 INFO tienda - Pedido registrado
2026-11-24T08:05:30+0000 INFO tienda - Pedido registrado
2026-11-24T08:06:00+0000 INFO tienda - Solicitud completada
2026-11-24T08:06:30+0000 INFO tienda - Solicitud completada
2026-11-24T08:07:00+0000 INFO tienda - Pedido registrado
```

## Details

| | |
|---|---|
| Format | Log |
| Level | Basic |
| Domain | Web server |
| Rows | 1,000 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

An operations team tests its log analyzer, and production logs carry sensitive data and are hard to reproduce. This log has a fixed, believable format with fictitious data.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Basic** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 1 |
| Fields | 0 |
| Relations | 0 |
| Messenger pairs | 0 |
| Formulas | 0 |
| Noisy fields and error scenarios | 0 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Logs → LOG** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
