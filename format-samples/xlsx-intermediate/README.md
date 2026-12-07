# Quotes that add up

The ERP's test quotes have discounts that don't match the customer type, validity dates before the quote and statuses that don't match the dates.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/xlsx-intermediate/quotes-that-add-up.xlsx.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/xlsx-intermediate/data/quotes-that-add-up.xlsx)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

Sheet **Cotizaciones**, first 10 rows:

| cotizacion_id | fecha_cotizacion | cliente | segmento | sexo | vendedor | producto | cantidad | precio_unitario | descuento_pct | subtotal | total | estado | fecha_vigencia |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 5001 | 2026-04-25 00:00:00 | Grupo Villagómez-Miranda | Corporativo | Masculino | Pascual Báez | Módulo de inventario | 1 | 1910.58 | 13 | 1910.58 | 1662.2 | Aceptada | 2026-05-28 00:00:00 |
| 5002 | 2026-05-06 00:00:00 | Laureano-Zayas S.A. | Gobierno | Femenino | Irene Estévez | Horas de consultoría | 52 | 144.26 | 20 | 7501.52 | 6001.22 | Vencida | 2026-06-01 00:00:00 |
| 5003 | 2026-10-15 00:00:00 | Bravo e Hijos | Gobierno | Masculino | Alvaro Quiñónez | Capacitación por persona | 24 | 191.06 | 20 | 4585.44 | 3668.35 | Aceptada | 2026-11-16 00:00:00 |
| 5004 | 2026-11-04 00:00:00 | Terán-Gaytán A.C. | Pyme | Masculino | Omar Díaz | Capacitación por persona | 13 | 165.11 | 8 | 2146.43 | 1974.72 | Aceptada | 2026-11-26 00:00:00 |
| 5005 | 2025-12-31 00:00:00 | Benítez-Santillán | Corporativo | Femenino | Beatriz Gollum | Horas de consultoría | 73 | 104.12 | 14 | 7600.76 | 6536.65 | Aceptada | 2026-01-20 00:00:00 |
| 5006 | 2026-10-28 00:00:00 | Badillo-Montero | Corporativo | Masculino | Fidel Arellano | Licencia de usuario | 15 | 58.96 | 8 | 884.4 | 813.65 | Aceptada | 2026-11-21 00:00:00 |
| 5007 | 2026-01-25 00:00:00 | Despacho Lara y Morales | Pyme | Femenino | Tania Márquez | Licencia de usuario | 46 | 87.16 | 7 | 4009.36 | 3728.7 | Aceptada | 2026-03-09 00:00:00 |
| 5008 | 2026-10-01 00:00:00 | Rodríquez S. R.L. de C.V. | Pyme | Masculino | Luis Miguel Marín | Licencia de usuario | 37 | 64.07 | 4 | 2370.59 | 2275.77 | Aceptada | 2026-10-29 00:00:00 |
| 5009 | 2026-09-01 00:00:00 | de la Fuente-Sanabria | Gobierno | Femenino | Silvia García | Soporte anual | 1 | 1142.34 | 14 | 1142.34 | 982.41 | Vencida | 2026-09-28 00:00:00 |
| 5010 | 2026-06-20 00:00:00 | Mesa y Asociados | Pyme | Masculino | Emilio Melgar | Licencia de usuario | 26 | 75.74 | 2 | 1969.24 | 1929.86 | Aceptada | 2026-07-22 00:00:00 |

## Details

| | |
|---|---|
| Format | Excel (XLSX) |
| Level | Intermediate |
| Domain | Sales & quotes |
| Rows | 1,000 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

The ERP's test quotes have discounts that don't match the customer type, validity dates before the quote and statuses that don't match the dates. The consultant loses hours chasing false errors. Here everything adds up: if something fails, it's the system.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Intermediate** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 1 |
| Fields | 14 |
| Relations | 6 |
| Messenger pairs | 0 |
| Formulas | 2 |
| Noisy fields and error scenarios | 0 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Tabular → XLSX** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
