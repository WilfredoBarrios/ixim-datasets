# Codes Excel won't destroy

An online store's operations team exports its orders to CSV and opens them in Excel before importing them.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/csv-basic/codes-excel-wont-destroy.csv.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/csv-basic/data/codes-excel-wont-destroy.csv)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

First 10 rows:

| pedido_id | fecha_pedido | cliente | codigo_postal | producto | cantidad | precio_unitario |
|---|---|---|---|---|---|---|
| 000101 | 2026-01-05 | Mariana Venegas | 05881 | Monitor | 1 | 379 |
| 000102 | 2026-04-24 | Raúl Gracia | 03553 | Ratón | 2 | 23 |
| 000103 | 2026-06-07 | María Luisa Pulido | 01100 | Teclado | 4 | 44 |
| 000104 | 2026-07-17 | Mauro Cardona | 62220 | Monitor | 4 | 356 |
| 000105 | 2026-11-14 | Victoria Echeverría | 51089 | Teclado | 4 | 103 |
| 000106 | 2026-11-25 | Francisca Mota | 37845 | Ratón | 1 | 27 |
| 000107 | 2026-07-12 | Amelia Trejo | 02880 | Silla | 1 | 277 |
| 000108 | 2026-11-20 | Juan Carlos Zarate | 06344 | Ratón | 1 | 60 |
| 000109 | 2025-12-16 | Salma Munguía | 07008 | Silla | 1 | 224 |
| 000110 | 2026-08-04 | Lucas Loya | 97180 | Laptop | 1 | 1407 |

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
