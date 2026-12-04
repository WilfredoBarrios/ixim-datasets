# Quotes that add up

The ERP's test quotes have discounts that don't match the customer type, validity dates before the quote and statuses that don't match the dates.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/xlsx-intermediate/quotes-that-add-up.xlsx.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/xlsx-intermediate/data/quotes-that-add-up.xlsx)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

## Data preview

Sheet **Cotizaciones**, first 10 rows:

| cotizacion_id | fecha_cotizacion | cliente | segmento | sexo | vendedor | producto | cantidad | precio_unitario | descuento_pct | subtotal | total | estado | fecha_vigencia |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 5001 | 2026-10-18 00:00:00 | Maya-Sandoval | Pyme | Femenino | Abigail Matías | Módulo de inventario | 1 | 1478.64 | 5 | 1478.64 | 1404.71 | Aceptada | 2026-11-02 00:00:00 |
| 5002 | 2026-10-26 00:00:00 | Garica-Zaragoza | Pyme | Masculino | Rolando Véliz | Capacitación por persona | 3 | 199.43 | 7 | 598.29 | 556.41 | Aceptada | 2026-11-19 00:00:00 |
| 5003 | 2026-06-09 00:00:00 | Vega, Trujillo y Salas | Corporativo | Femenino | Blanca Vélez | Módulo de inventario | 1 | 1695.17 | 11 | 1695.17 | 1508.7 | Vencida | 2026-06-28 00:00:00 |
| 5004 | 2026-02-20 00:00:00 | Grijalva y Acevedo S. R.L. de C.V. | Corporativo | Masculino | Gregorio Morales | Soporte anual | 1 | 2429.1 | 7 | 2429.1 | 2259.06 | Aceptada | 2026-03-12 00:00:00 |
| 5005 | 2026-02-27 00:00:00 | Carranza-Loera | Corporativo | Femenino | Claudia Avilés | Licencia de usuario | 77 | 52.68 | 11 | 4056.36 | 3610.16 | Aceptada | 2026-04-08 00:00:00 |
| 5006 | 2026-07-14 00:00:00 | Rascón-Alba | Corporativo | Femenino | Lourdes Caballero | Horas de consultoría | 66 | 83.87 | 15 | 5535.42 | 4705.11 | Vencida | 2026-08-20 00:00:00 |
| 5007 | 2026-07-12 00:00:00 | Martínez y Gaitán S.C. | Corporativo | Femenino | Paola Preciado | Horas de consultoría | 77 | 147.98 | 7 | 11394.46 | 10596.85 | Vencida | 2026-08-04 00:00:00 |
| 5008 | 2026-02-26 00:00:00 | Corporacin Munguía, Ocampo y Serna | Gobierno | Masculino | Vicente Olivares | Licencia de usuario | 59 | 69.58 | 10 | 4105.22 | 3694.7 | Vencida | 2026-03-18 00:00:00 |
| 5009 | 2026-06-07 00:00:00 | Molina-Burgos | Pyme | Femenino | Karla Collazo | Licencia de usuario | 15 | 67.97 | 7 | 1019.55 | 948.18 | Aceptada | 2026-06-27 00:00:00 |
| 5010 | 2026-08-16 00:00:00 | Corporacin Reyna, Cisneros y Vélez | Corporativo | Masculino | Renato Zarate | Licencia de usuario | 13 | 65 | 13 | 845 | 735.15 | Aceptada | 2026-09-04 00:00:00 |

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
