# Codes Excel won't destroy

An online store's operations team exports its orders to CSV and opens them in Excel before importing them.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/csv-basic/codes-excel-wont-destroy.csv.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/csv-basic/data/codes-excel-wont-destroy.csv)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

## Data preview

First 10 rows:

| pedido_id | fecha_pedido | cliente | codigo_postal | producto | cantidad | precio_unitario |
|---|---|---|---|---|---|---|
| 000101 | 2026-10-28 | Amelia Zamudio | 05528 | Ratón | 4 | 43 |
| 000102 | 2026-08-21 | Bernabé Salcedo | 99437 | Silla | 1 | 196 |
| 000103 | 2026-10-29 | María José Cintrón | 02200 | Silla | 2 | 118 |
| 000104 | 2026-05-23 | Cynthia Bahena | 43194 | Silla | 1 | 189 |
| 000105 | 2026-11-24 | Catalina Puente | 44210 | Silla | 2 | 195 |
| 000106 | 2026-11-23 | Guadalupe Hernández | 30382 | Ratón | 1 | 10 |
| 000107 | 2026-01-27 | Salvador Reséndez | 61974 | Silla | 2 | 68 |
| 000108 | 2026-04-21 | Adán Medrano | 09150 | Teclado | 1 | 119 |
| 000109 | 2026-10-31 | Yeni Colón | 01567 | Ratón | 2 | 46 |
| 000110 | 2026-11-19 | Cornelio Estrada | 83397 | Ratón | 1 | 45 |

## Details

| | |
|---|---|
| Format | CSV |
| Level | Basic |
| Domain | E-commerce orders |
| Rows | 1,000 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

An online store's operations team exports its orders to CSV and opens them in Excel before importing them. Excel strips the leading zeros from postal codes and order numbers, and the importer receives different codes than the store sent. With this file you test your importer against those cases from day one.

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
| Formulas | 0 |
| Noisy fields and error scenarios | 0 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Tabular → CSV** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
