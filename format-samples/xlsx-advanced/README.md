# Two-sheet audit workbook

An auditor receives a workbook with customers and quotes and must detect duplicates, blank rows, broken formulas and hidden rows nobody sees. ⚠ **Contains intentional noise.**

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/xlsx-advanced/two-sheet-audit-workbook.xlsx.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/xlsx-advanced/data/two-sheet-audit-workbook.xlsx)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

Sheet **Clientes**, first 10 rows:

| cliente_id | empresa | segmento | ciudad | fecha_alta | activo |
|---|---|---|---|---|---|
| 1 | Grupo Villagómez-Miranda | Gobierno | Ciudad de México | 2024-02-24 00:00:00 | True |
| 2 | Laureano-Zayas S.A. | Pyme | Guadalajara | 2025-04-26 00:00:00 | False |
| 3 | Bravo e Hijos | Gobierno | Mérida | 2024-06-23 00:00:00 | True |
| 4 | Terán-Gaytán A.C. | Pyme | Ciudad de México | 2025-02-02 00:00:00 | True |
| 5 | Benítez-Santillán | Gobierno | Ciudad de México | 2024-07-22 00:00:00 | True |
| 6 | Badillo-Montero | Corporativo | Mérida | 2024-08-12 00:00:00 | True |
| 7 | Despacho Lara y Morales | Pyme | Querétaro | 2023-12-13 00:00:00 | True |
| 8 | Rodríquez S. R.L. de C.V. | Pyme | Querétaro | 2022-11-09 00:00:00 | True |
| 9 | de la Fuente-Sanabria | Gobierno | Puebla | 2024-08-20 00:00:00 | True |
| 10 | Mesa y Asociados | Corporativo | Puebla | 2021-12-18 00:00:00 | True |

Sheet **Cotizaciones**, first 10 rows:

| cotizacion_id | fecha_cotizacion | cliente_id | vendedor | producto | cantidad | precio_unitario | descuento_pct | subtotal | total | estado | fecha_vigencia | observaciones |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 5001 | 2026-10-15 00:00:00 | 110 | Gerónimo Bétancourt | Licencia de usuario | 57 | 74.5 | 11 | 4246.5 | 3779.39 | Aceptada | 2026-11-16 00:00:00 | Requiere orden de compra |
| 5002 | 2026-04-10 00:00:00 | 31 | Frida Ceballos | Módulo de inventario | 1 | 1649.1 | 0 | 1649.1 | 1649.1 | Aceptada | 2026-05-22 00:00:00 | Precio sujeto a tipo de cambio |
| 5003 | 2026-05-02 00:00:00 | 124 | Cristal Palomino | Licencia de usuario | 56 | 73.58 | 15 | 4120.48 | 3502.41 | Vencida | 2026-06-06 00:00:00 | Pago a 30 días |
| 5004 | 2026-04-16 00:00:00 | 168 | Mayte Ramón | Licencia de usuario | 15 | 71.06 | 13 | 1065.9 | 927.33 | Aceptada | 2026-05-06 00:00:00 | Precio sujeto a tipo de cambio |
| 5005 | 2026-10-07 00:00:00 | 7 | Natividad Vanegas | Capacitación por persona | 24 | 236.02 | 5 | 5664.48 | 5381.26 | Vencida | 2026-11-14 00:00:00 | Precio sujeto a tipo de cambio |
| 5006 | 2026-07-23 00:00:00 | 31 | Eloisa Cabán | Soporte anual | 1 | 1997.97 | 0 | 1997.97 | 1997.97 | Vencida | 2026-09-04 00:00:00 | Requiere orden de compra |
| 5007 | 2025-12-09 00:00:00 | 74 | Blanca Elizondo | Soporte anual | 1 | 1355.71 | 0 | 1355.71 | 1355.71 | Aceptada | 2026-01-12 00:00:00 | Precio sujeto a tipo de cambio |
| 5008 | 2026-01-09 00:00:00 | 33 | Rubén Caldera | Licencia de usuario | 106 | 85.53 | 14 | 9066.18 | 7796.91 | Aceptada | 2026-01-25 00:00:00 | Requiere orden de compra |
| 5009 | 2025-11-28 00:00:00 | 170 | Susana Tirado | Horas de consultoría | 29 | 93.14 | 2 | 2701.06 | 2647.04 | Aceptada | 2025-12-27 00:00:00 | Requiere orden de compra |
| 5010 | 2026-09-26 00:00:00 | 37 | Noemí Lira | Licencia de usuario | 93 | 80.78 | 13 | 7512.54 | 6535.91 | Vencida | 2026-10-23 00:00:00 | Precio sujeto a tipo de cambio |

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
