# Quotes that add up

The ERP's test quotes have discounts that don't match the customer type, validity dates before the quote and statuses that don't match the dates.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/xlsx-intermediate/quotes-that-add-up.xlsx.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/xlsx-intermediate/data/quotes-that-add-up.xlsx)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

## Data preview

Sheet **Cotizaciones**, first 10 rows:

| cotizacion_id | fecha_cotizacion | cliente | segmento | sexo | vendedor | producto | cantidad | precio_unitario | descuento_pct | subtotal | total | estado | fecha_vigencia |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 5001 | 2026-10-18 00:00:00 | Maya-Sandoval | Pyme | Masculino | Augusto Bañuelos | Licencia de usuario | 83 | 89.48 | 7 | 7426.84 | 6906.96 | Aceptada | 2026-11-05 00:00:00 |
| 5002 | 2026-07-16 00:00:00 | Garica-Zaragoza | Gobierno | Femenino | Leticia Serna | Licencia de usuario | 67 | 50.45 | 11 | 3380.15 | 3008.33 | Aceptada | 2026-08-05 00:00:00 |
| 5003 | 2026-06-18 00:00:00 | Vega, Trujillo y Salas | Corporativo | Masculino | Jorge Luis Luna | Licencia de usuario | 27 | 79.76 | 10 | 2153.52 | 1938.17 | Vencida | 2026-07-10 00:00:00 |
| 5004 | 2026-11-06 00:00:00 | Grijalva y Acevedo S. R.L. de C.V. | Corporativo | Femenino | Esparta Acosta | Capacitación por persona | 21 | 216.23 | 9 | 4540.83 | 4132.16 | Aceptada | 2026-12-15 00:00:00 |
| 5005 | 2026-03-28 00:00:00 | Carranza-Loera | Gobierno | Femenino | Ana Pelayo | Soporte anual | 1 | 1845.78 | 19 | 1845.78 | 1495.08 | Aceptada | 2026-04-30 00:00:00 |
| 5006 | 2026-02-06 00:00:00 | Rascón-Alba | Corporativo | Femenino | Itzel Salazar | Horas de consultoría | 69 | 126.68 | 7 | 8740.92 | 8129.06 | Aceptada | 2026-03-07 00:00:00 |
| 5007 | 2026-10-24 00:00:00 | Martínez y Gaitán S.C. | Pyme | Femenino | Natalia Véliz | Módulo de inventario | 1 | 1252.25 | 3 | 1252.25 | 1214.68 | Aceptada | 2026-11-11 00:00:00 |
| 5008 | 2026-08-31 00:00:00 | Corporacin Munguía, Ocampo y Serna | Corporativo | Femenino | Wendolin Estévez | Soporte anual | 1 | 948.79 | 12 | 948.79 | 834.94 | Vencida | 2026-09-27 00:00:00 |
| 5009 | 2026-03-20 00:00:00 | Molina-Burgos | Corporativo | Femenino | Elena Toro | Horas de consultoría | 33 | 131.82 | 9 | 4350.06 | 3958.55 | Aceptada | 2026-04-04 00:00:00 |
| 5010 | 2026-11-24 00:00:00 | Corporacin Reyna, Cisneros y Vélez | Corporativo | Masculino | Claudio Zayas | Módulo de inventario | 1 | 2666.63 | 15 | 2666.63 | 2266.64 | Aceptada | 2026-12-27 00:00:00 |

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
