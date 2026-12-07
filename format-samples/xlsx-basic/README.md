# Sales sheet with real types

An ERP consultant is preparing a demo and needs a quotes sheet where dates are dates, numbers are numbers and the subtotal matches quantity and price.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/xlsx-basic/sales-sheet-with-real-types.xlsx.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/xlsx-basic/data/sales-sheet-with-real-types.xlsx)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

Sheet **Cotizaciones**, first 10 rows:

| cotizacion_id | fecha_cotizacion | cliente | producto | cantidad | precio_unitario | subtotal |
|---|---|---|---|---|---|---|
| 5001 | 2026-10-15 00:00:00 | Grupo Villagómez-Miranda | Horas de consultoría | 53 | 134.88 | 7148.64 |
| 5002 | 2026-07-28 00:00:00 | Laureano-Zayas S.A. | Horas de consultoría | 42 | 108.29 | 4548.18 |
| 5003 | 2025-12-03 00:00:00 | Bravo e Hijos | Horas de consultoría | 65 | 140.01 | 9100.65 |
| 5004 | 2026-09-22 00:00:00 | Terán-Gaytán A.C. | Horas de consultoría | 39 | 70.86 | 2763.54 |
| 5005 | 2026-05-17 00:00:00 | Benítez-Santillán | Licencia de usuario | 15 | 80.94 | 1214.1 |
| 5006 | 2026-02-08 00:00:00 | Badillo-Montero | Módulo de inventario | 1 | 2412.25 | 2412.25 |
| 5007 | 2025-12-29 00:00:00 | Despacho Lara y Morales | Módulo de inventario | 1 | 2173.37 | 2173.37 |
| 5008 | 2025-12-16 00:00:00 | Rodríquez S. R.L. de C.V. | Capacitación por persona | 3 | 149.83 | 449.49 |
| 5009 | 2026-09-14 00:00:00 | de la Fuente-Sanabria | Licencia de usuario | 31 | 89.07 | 2761.17 |
| 5010 | 2026-10-23 00:00:00 | Mesa y Asociados | Capacitación por persona | 15 | 137.67 | 2065.05 |

## Details

| | |
|---|---|
| Format | Excel (XLSX) |
| Level | Basic |
| Domain | Sales & quotes |
| Rows | 1,000 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

An ERP consultant is preparing a demo and needs a quotes sheet where dates are dates, numbers are numbers and the subtotal matches quantity and price. Building it by hand takes an afternoon and a value always slips in as text.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Basic** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 1 |
| Fields | 7 |
| Relations | 2 |
| Messenger pairs | 0 |
| Formulas | 1 |
| Noisy fields and error scenarios | 0 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Tabular → XLSX** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
