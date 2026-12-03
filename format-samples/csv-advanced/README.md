# Importer under attack

An online store's data team receives thousands of orders by CSV every night. ⚠ **Contains intentional noise.**

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/csv-advanced/importer-under-attack.csv.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/csv-advanced/data/importer-under-attack.csv)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

## Data preview

First 10 rows:

| pedido_id | fecha_pedido | cliente | codigo_postal | segmento | metodo_pago | envio_gratis | producto | cantidad | precio_unitario | total | descuento_pct | estado | calificacion | fecha_entrega_estimada | correo | telefono | canal_venta | notas |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 000101 | 2026-03-10 | Noelia Serrato | 02718 | Estándar | Efectivo | No | Teclado | 2 | 53 | 104.94 | 1 | Entregado | 2 | 2026-03-18 | noelia.serrato@correo.test | 05881399869 | App | Envolver para regalo |
| 000102 | 2025-12-13 | Miguel Murillo | 19078 | Premium | Débito | Sí | Monitor | 3 | 382 | 1031.40 | 10 | Entregado | 1 | 2025-12-23 | miguel.murillo@example.org | (797)309-1141x7075 | App |  |
| 000103 | 2026-03-31 | Alvaro Mata | 02363 | Estándar | Crédito | No | Laptop | 2 | 1024 | 2048.00 | 0 | Entregado | 5 | 2026-04-09 | alvaro.mata@ejemplo.test | 1-645-568-1518 | Web | Entregar en recepción |
| 000104 | 2026-05-07 | Iván Villalpando | 85170 | Estándar | Efectivo | No | Laptop | 2 | 764 | 1528.00 | 0 | Entregado | 3 | 2026-05-16 | ivan.villalpando@example.net | (447)294-0557x6169 | App | Entregar por la tarde |
| 000105 | 2026-08-25 | Jerónimo de la Rosa | 05116 | Estándar | Efectivo | No | Silla | 2 | 384 | 752.64 | 2 | Entregado | 5 | 2026-08-29 | jeronimo.delarosa@example.net | (716)897-6846x9788 | Tienda |  |
| 000106 | 2026-07-07 | Arturo Meraz | 09094 | Estándar | Crédito | No | Laptop | 1 | 735 | 712.95 | 3 | Entregado | 1 | 2026-07-13 | arturo.meraz@example.org | '+93(2)0819672731 | Web | Llamar antes de entregar |
| 000107 | 2026-01-27 | Silvia Marroquín | 09863 | Estándar | Crédito | No | Monitor | 1 | 426 | 408.96 | 4 | Entregado | 2 | 2026-02-03 | silvia.marroquin@example.org | 778-486-4887x66344 | Web | Llamar antes de entregar |
| 000108 | 2026-01-27 | Hernán Soliz | 46041 | Estándar | Crédito | No | Monitor | 3 | 375 | 1091.25 | 3 | Entregado | 4 | 2026-02-01 | hernan.soliz@example.org | '+02(9)7875347787 | App |  |
| 000109 | 2026-02-06 | Porfirio Guillen | 01090 | Premium | Crédito | Sí | Monitor | 1 | 452 | 384.20 | 15 | Entregado | 4 | 2026-02-10 | porfirio.guillen@example.org | (804)571-7847x267 | Web | Envolver para regalo |
| 000110 | 2026-06-11 | Rocío Benítez | 05925 | Premium | Crédito | Sí | Laptop | 1 | 1322 | 1123.70 | 15 | Entregado | 1 | 2026-06-20 | rocio.benitez@correo.test | 04751362701 | App | Revisar el paquete al recibir |

## Details

| | |
|---|---|
| Format | CSV |
| Level | Advanced |
| Domain | E-commerce orders |
| Rows | 1,000 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

An online store's data team receives thousands of orders by CSV every night. One duplicated row, an extra column or a blank line stops the load halfway and leaves the database inconsistent. This file brings those defects on purpose, at a percentage you choose, on data that is otherwise consistent.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Advanced** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 1 |
| Fields | 20 |
| Relations | 10 |
| Messenger pairs | 0 |
| Formulas | 1 |
| Noisy fields and error scenarios | 5 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Tabular → CSV** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
