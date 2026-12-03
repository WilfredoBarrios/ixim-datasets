# Sales sheet with real types

An ERP consultant is preparing a demo and needs a quotes sheet where dates are dates, numbers are numbers and the subtotal matches quantity and price.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/xlsx-basic/sales-sheet-with-real-types.xlsx.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/xlsx-basic/data/sales-sheet-with-real-types.xlsx)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

## Data preview

Sheet **Cotizaciones**, first 10 rows:

| cotizacion_id | fecha_cotizacion | cliente | producto | cantidad | precio_unitario | subtotal |
|---|---|---|---|---|---|---|
| 5001 | 2026-04-04 00:00:00 | Maya-Sandoval | Licencia de usuario | 44 | 48.84 | 2148.96 |
| 5002 | 2026-08-05 00:00:00 | Garica-Zaragoza | Licencia de usuario | 77 | 56.91 | 4382.07 |
| 5003 | 2026-05-08 00:00:00 | Vega, Trujillo y Salas | Licencia de usuario | 45 | 49.07 | 2208.15 |
| 5004 | 2026-11-12 00:00:00 | Grijalva y Acevedo S. R.L. de C.V. | Soporte anual | 1 | 2281.63 | 2281.63 |
| 5005 | 2026-02-17 00:00:00 | Carranza-Loera | Horas de consultoría | 37 | 123.84 | 4582.08 |
| 5006 | 2026-11-21 00:00:00 | Rascón-Alba | Licencia de usuario | 49 | 52.44 | 2569.56 |
| 5007 | 2026-02-05 00:00:00 | Martínez y Gaitán S.C. | Licencia de usuario | 45 | 52.4 | 2358 |
| 5008 | 2026-11-25 00:00:00 | Corporacin Munguía, Ocampo y Serna | Módulo de inventario | 1 | 1751.87 | 1751.87 |
| 5009 | 2026-03-04 00:00:00 | Molina-Burgos | Horas de consultoría | 53 | 127.19 | 6741.07 |
| 5010 | 2026-03-20 00:00:00 | Corporacin Reyna, Cisneros y Vélez | Horas de consultoría | 54 | 145.57 | 7860.78 |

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
