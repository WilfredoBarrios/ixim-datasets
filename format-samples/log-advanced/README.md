# Incident with a burst of errors

A security and operations team rehearses incident detection: it needs a log excerpt where a service produces a burst of errors within minutes.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/log-advanced/incident-with-a-burst-of-errors.log.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/log-advanced/data/incident-with-a-burst-of-errors.log)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

First 15 lines:

```text
2026-11-24T02:00:00+0000 ERROR pagos - Tiempo de espera agotado con el procesador de pagos
2026-11-24T02:00:01+0000 ERROR pagos - Reintento fallido tras 3 intentos
2026-11-24T02:00:02+0000 ERROR pagos - Conexión rechazada por la pasarela de pagos
2026-11-24T02:00:03+0000 ERROR pagos - Tiempo de espera agotado con el procesador de pagos
2026-11-24T02:00:04+0000 ERROR pagos - Tiempo de espera agotado con el procesador de pagos
2026-11-24T02:00:05+0000 ERROR pagos - Conexión rechazada por la pasarela de pagos
2026-11-24T02:00:06+0000 ERROR pagos - Tiempo de espera agotado con el procesador de pagos
2026-11-24T02:00:07+0000 ERROR pagos - Transacción revertida por un error interno
2026-11-24T02:00:08+0000 ERROR pagos - Transacción revertida por un error interno
2026-11-24T02:00:09+0000 ERROR pagos - Transacción revertida por un error interno
2026-11-24T02:00:10+0000 ERROR pagos - Conexión rechazada por la pasarela de pagos
2026-11-24T02:00:11+0000 ERROR pagos - Transacción revertida por un error interno
2026-11-24T02:00:12+0000 ERROR pagos - Tiempo de espera agotado con el procesador de pagos
2026-11-24T02:00:13+0000 ERROR pagos - Tiempo de espera agotado con el procesador de pagos
2026-11-24T02:00:14+0000 ERROR pagos - Transacción revertida por un error interno
```

## Details

| | |
|---|---|
| Format | Log |
| Level | Advanced |
| Domain | Web server |
| Rows | 1,800 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

A security and operations team rehearses incident detection: it needs a log excerpt where a service produces a burst of errors within minutes. Building it by hand with temporal sense takes hours.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Advanced** ([how levels are defined](../../docs/complexity-levels.md)).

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
