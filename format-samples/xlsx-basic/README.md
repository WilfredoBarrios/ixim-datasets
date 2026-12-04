# Sales sheet with real types

An ERP consultant is preparing a demo and needs a quotes sheet where dates are dates, numbers are numbers and the subtotal matches quantity and price.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/xlsx-basic/sales-sheet-with-real-types.xlsx.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/xlsx-basic/data/sales-sheet-with-real-types.xlsx)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

## Data preview

Sheet **Cotizaciones**, first 10 rows:

| cotizacion_id | fecha_cotizacion | cliente | producto | cantidad | precio_unitario | subtotal |
|---|---|---|---|---|---|---|
| 5001 | 2026-08-12 00:00:00 | Maya-Sandoval | Licencia de usuario | 55 | 79.67 | 4381.85 |
| 5002 | 2026-06-05 00:00:00 | Garica-Zaragoza | Soporte anual | 1 | 1848.15 | 1848.15 |
| 5003 | 2026-08-18 00:00:00 | Vega, Trujillo y Salas | Módulo de inventario | 1 | 1868.15 | 1868.15 |
| 5004 | 2025-12-04 00:00:00 | Grijalva y Acevedo S. R.L. de C.V. | Licencia de usuario | 53 | 82.41 | 4367.73 |
| 5005 | 2026-08-16 00:00:00 | Carranza-Loera | Licencia de usuario | 89 | 84.06 | 7481.34 |
| 5006 | 2026-11-14 00:00:00 | Rascón-Alba | Licencia de usuario | 67 | 78.17 | 5237.39 |
| 5007 | 2026-10-22 00:00:00 | Martínez y Gaitán S.C. | Horas de consultoría | 15 | 72.47 | 1087.05 |
| 5008 | 2026-10-09 00:00:00 | Corporacin Munguía, Ocampo y Serna | Capacitación por persona | 6 | 292.38 | 1754.28 |
| 5009 | 2026-11-12 00:00:00 | Molina-Burgos | Licencia de usuario | 77 | 49.2 | 3788.4 |
| 5010 | 2026-10-17 00:00:00 | Corporacin Reyna, Cisneros y Vélez | Módulo de inventario | 1 | 2039.18 | 2039.18 |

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
