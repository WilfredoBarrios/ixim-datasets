# Two-sheet audit workbook

An auditor receives a workbook with customers and quotes and must detect duplicates, blank rows, broken formulas and hidden rows nobody sees. ⚠ **Contains intentional noise.**

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/xlsx-advanced/two-sheet-audit-workbook.xlsx.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/xlsx-advanced/data/two-sheet-audit-workbook.xlsx)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

## Data preview

Sheet **Clientes**, first 10 rows:

| cliente_id | empresa | segmento | ciudad | fecha_alta | activo |
|---|---|---|---|---|---|
| 1 | Maya-Sandoval | Pyme | Guadalajara | 2025-09-19 00:00:00 | False |
| 2 | Garica-Zaragoza | Corporativo | Guadalajara | 2025-06-21 00:00:00 | True |
| 3 | Vega, Trujillo y Salas | Corporativo | Querétaro | 2024-06-18 00:00:00 | True |
| 4 | Grijalva y Acevedo S. R.L. de C.V. | Corporativo | Querétaro | 2022-04-06 00:00:00 | True |
| 5 | Carranza-Loera | Gobierno | Mérida | 2023-03-08 00:00:00 | True |
| 6 | Rascón-Alba | Corporativo | Monterrey | 2023-02-28 00:00:00 | True |
| 7 | Martínez y Gaitán S.C. | Gobierno | Monterrey | 2025-03-01 00:00:00 | True |
| 8 | Corporacin Munguía, Ocampo y Serna | Corporativo | Querétaro | 2024-03-30 00:00:00 | True |
| 9 | Molina-Burgos | Corporativo | Ciudad de México | 2025-03-31 00:00:00 | True |
| 10 | Corporacin Reyna, Cisneros y Vélez | Pyme | Mérida | 2025-07-11 00:00:00 | False |

Sheet **Cotizaciones**, first 10 rows:

| cotizacion_id | fecha_cotizacion | cliente_id | vendedor | producto | cantidad | precio_unitario | descuento_pct | subtotal | total | estado | fecha_vigencia | observaciones |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 5001 | 2026-08-25 00:00:00 | 176 | María Teresa Carvajal | Horas de consultoría | 31 | 138.51 | 7 | 4293.81 | 3993.24 | Vencida | 2026-10-07 00:00:00 | Precio sujeto a tipo de cambio |
| 5002 | 2026-11-22 00:00:00 | 68 | Cristina Garibay | Horas de consultoría | 52 | 85.22 | 6 | 4431.44 | 4165.55 | Abierta | 2026-12-16 00:00:00 | Requiere orden de compra |
| 5003 | 2026-02-02 00:00:00 | 18 | Pamela Soria | Licencia de usuario | 115 | 78.29 | 10 | 9003.35 | 8103.02 | Vencida | 2026-03-16 00:00:00 | Pago a 30 días |
| 5004 | 2026-11-07 00:00:00 | 19 | José Manuél Navarro | Licencia de usuario | 82 | 51.05 | 18 | 4186.1 | 3432.6 | Aceptada | 2026-12-05 00:00:00 | Precio sujeto a tipo de cambio |
| 5005 | 2026-01-31 00:00:00 | 164 | José Emilio Jaime | Licencia de usuario | 109 | 77.04 | 7 | 8397.36 | 7809.54 | Aceptada | 2026-03-12 00:00:00 | Pago a 30 días |
| 5006 | 2026-11-13 00:00:00 | 82 | Tania Peres | Licencia de usuario | 106 | 88.14 | 20 | 9342.84 | 7474.27 | Aceptada | 2026-12-12 00:00:00 | Incluye instalación remota |
| 5007 | 2026-09-08 00:00:00 | 168 | Victoria Guerrero | Horas de consultoría | 80 | 123.6 | 6 | 9888 | 9294.72 | Aceptada | 2026-10-10 00:00:00 | Pago a 30 días |
| 5008 | 2026-11-04 00:00:00 | 84 | Juan Carlos Marrero | Horas de consultoría | 11 | 128.42 | 4 | 1412.62 | 1356.12 | Aceptada | 2026-12-12 00:00:00 | Precio sujeto a tipo de cambio |
| 5009 | 2026-08-24 00:00:00 | 153 | Jacobo Salgado | Licencia de usuario | 67 | 84.48 | 11 | 5660.16 | 5037.54 | Vencida | 2026-09-23 00:00:00 | Pago a 30 días |
| 5010 | 2026-06-05 00:00:00 | 173 | Noelia Valverde | Licencia de usuario | 113 | 89.86 | 12 | 10154.18 | 8935.68 | Aceptada | 2026-06-26 00:00:00 | Precio sujeto a tipo de cambio |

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
