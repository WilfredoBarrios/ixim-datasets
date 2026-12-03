# Two-sheet audit workbook

An auditor receives a workbook with customers and quotes and must detect duplicates, blank rows, broken formulas and hidden rows nobody sees. ⚠ **Contains intentional noise.**

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/xlsx-advanced/two-sheet-audit-workbook.xlsx.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/xlsx-advanced/data/two-sheet-audit-workbook.xlsx)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

## Data preview

Sheet **Clientes**, first 10 rows:

| cliente_id | empresa | segmento | ciudad | fecha_alta | activo |
|---|---|---|---|---|---|
| 1 | Maya-Sandoval | Pyme | Mérida | 2022-05-07 00:00:00 | True |
| 2 | Garica-Zaragoza | Corporativo | Querétaro | 2025-07-02 00:00:00 | True |
| 3 | Vega, Trujillo y Salas | Pyme | Querétaro | 2025-10-08 00:00:00 | False |
| 4 | Grijalva y Acevedo S. R.L. de C.V. | Corporativo | Puebla | 2024-07-20 00:00:00 | False |
| 5 | Carranza-Loera | Corporativo | Guadalajara | 2024-05-16 00:00:00 | True |
| 6 | Rascón-Alba | Pyme | Querétaro | 2022-01-10 00:00:00 | False |
| 7 | Martínez y Gaitán S.C. | Pyme | Ciudad de México | 2023-08-30 00:00:00 | True |
| 8 | Corporacin Munguía, Ocampo y Serna | Corporativo | Querétaro | 2024-03-26 00:00:00 | True |
| 9 | Molina-Burgos | Pyme | Guadalajara | 2023-11-26 00:00:00 | True |
| 10 | Corporacin Reyna, Cisneros y Vélez | Gobierno | Puebla | 2024-03-21 00:00:00 | True |

Sheet **Cotizaciones**, first 10 rows:

| cotizacion_id | fecha_cotizacion | cliente_id | vendedor | producto | cantidad | precio_unitario | descuento_pct | subtotal | total | estado | fecha_vigencia | observaciones |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 5001 | 2026-08-06 00:00:00 | 197 | Adalberto Robles | Módulo de inventario | 1 | 3267.95 | 0 | 3267.95 | 3267.95 | Vencida | 2026-09-15 00:00:00 | Precio sujeto a tipo de cambio |
| 5002 | 2026-05-15 00:00:00 | 146 | María Elena Treviño | Licencia de usuario | 72 | 68.56 | 16 | 4936.32 | 4146.51 | Aceptada | 2026-06-24 00:00:00 | Precio sujeto a tipo de cambio |
| 5003 | 2026-11-16 00:00:00 | 124 | Ilse Ramón | Licencia de usuario | 32 | 62.21 | 13 | 1990.72 | 1731.93 | Aceptada | 2026-12-21 00:00:00 | Incluye instalación remota |
| 5004 | 2026-11-22 00:00:00 | 68 | Indira Colón | Módulo de inventario | 1 | 2437.66 | 5 | 2437.66 | 2315.78 | Aceptada | 2026-12-20 00:00:00 | Incluye instalación remota |
| 5005 | 2026-11-13 00:00:00 | 174 | Pascual Ortiz | Licencia de usuario | 8 | 64.67 | 12 | 517.36 | 455.28 | Abierta | 2026-12-01 00:00:00 | Pago a 30 días |
| 5006 | 2026-08-18 00:00:00 | 162 | Gabriela Hidalgo | Licencia de usuario | 58 | 71.74 | 19 | 4160.92 | 3370.35 | Vencida | 2026-09-13 00:00:00 | Incluye instalación remota |
| 5007 | 2025-12-23 00:00:00 | 2 | Reynaldo Valdés | Horas de consultoría | 74 | 89.66 | 9 | 6634.84 | 6037.7 | Vencida | 2026-02-06 00:00:00 | Requiere orden de compra |
| 5008 | 2026-04-28 00:00:00 | 170 | Maximiliano Abrego | Licencia de usuario | 77 | 78.04 | 12 | 6009.08 | 5287.99 | Aceptada | 2026-06-02 00:00:00 | Requiere orden de compra |
| 5009 | 2026-06-25 00:00:00 | 32 | Gloria Yáñez | Módulo de inventario | 1 | 2357.49 | 3 | 2357.49 | 2286.77 | Vencida | 2026-07-21 00:00:00 | Precio sujeto a tipo de cambio |
| 5010 | 2026-11-22 00:00:00 | 134 | Daniel Quintanilla | Soporte anual | 1 | 847.04 | 0 | 847.04 | 847.04 | Aceptada | 2027-01-05 00:00:00 | Requiere orden de compra |

## Details

| | |
|---|---|
| Format | Excel (XLSX) |
| Level | Advanced |
| Domain | Sales & quotes |
| Rows | Clientes: 200, Cotizaciones: 1,000 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

An auditor receives a workbook with customers and quotes and must detect duplicates, blank rows, broken formulas and hidden rows nobody sees. To test their tool they need a workbook full of those known problems, on consistent data.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Advanced** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 2 |
| Nesting levels | 1 |
| Fields | 20 |
| Relations | 7 |
| Messenger pairs | 0 |
| Formulas | 2 |
| Noisy fields and error scenarios | 4 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Tabular → XLSX** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
