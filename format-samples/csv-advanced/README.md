# Importer under attack

An online store's data team receives thousands of orders by CSV every night. ⚠ **Contains intentional noise.**

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/csv-advanced/importer-under-attack.csv.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/csv-advanced/data/importer-under-attack.csv)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

First 10 rows:

| pedido_id | fecha_pedido | cliente | codigo_postal | segmento | metodo_pago | envio_gratis | producto | cantidad | precio_unitario | total | descuento_pct | estado | calificacion | fecha_entrega_estimada | correo | telefono | canal_venta | notas |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 000101 | 2026-08-20 | Raquel Rojas | 09517 | Premium | Débito | Sí | Monitor | 1 | 442 | 384.54 | 13 | Entregado | 2 | 2026-08-30 | raquel.rojas@correo.test | 05881399869 | Web | Llamar antes de entregar |
| 000102 | 2026-03-07 | Darío Esquivel | 04865 | Estándar | Crédito | Sí | Silla | 2 | 82 | 157.44 | 4 | Entregado | 3 | 2026-03-14 | dario.esquivel@example.net | (797)309-1141x7075 | Tienda |  |
| 000103 | 2026-04-21 | Mateo Juárez | 08456 | Premium | Crédito | Sí | Laptop | 2 | 604 | 1038.88 | 14 | Entregado | 2 | 2026-04-26 | mateo.juarez@example.com | 1-645-568-1518 | Tienda | Revisar el paquete al recibir |
| 000104 | 2026-11-14 | Homero Corrales | 03531 | Premium | Crédito | Sí | Laptop | 2 | 1038 | 1764.60 | 15 | Entregado |  | 2026-11-21 | homero.corrales@example.com | (447)294-0557x6169 | Web |  |
| 000105 | 2026-09-11 | María Elena Polanco | 04480 | Estándar | Crédito | Sí | Monitor | 3 | 177 | 504.45 | 5 | Entregado | 1 | 2026-09-15 | maria.elena@example.com | (716)897-6846x9788 | App | Entregar en recepción |
| 000106 | 2026-11-18 | Laura Colunga | 88242 | Empresa | Transferencia | Sí | Silla | 2 | 373 | 566.96 | 24 | Enviado |  | 2026-11-24 | laura.colunga@correo.test | '+93(2)0819672731 | Web | Dejar con el vigilante |
| 000107 | 2026-11-25 | Pablo Olivera | 62225 | Premium | Crédito | Sí | Teclado | 4 | 62 | 218.24 | 12 | Pendiente |  | 2026-12-02 | pablo.olivera@example.net | 778-486-4887x66344 | Teléfono | Revisar el paquete al recibir |
| 000108 | 2026-03-15 | Amalia Soria | 01846 | Estándar | Débito | No | Silla | 1 | 317 | 317.00 | 0 | Entregado | 5 | 2026-03-25 | amalia.soria@example.org | '+02(9)7875347787 | App | Revisar el paquete al recibir |
| 000109 | 2026-10-28 | Ariadna Maestas | 29613 | Premium | Crédito | Sí | Laptop | 1 | 605 | 544.50 | 10 | Entregado |  | 2026-11-01 | ariadna.maestas@example.com | (804)571-7847x267 | Web | Revisar el paquete al recibir |
| 000110 | 2026-03-17 | Graciela Bonilla | 38722 | Estándar | Efectivo | No | Teclado | 4 | 53 | 205.64 | 3 | Entregado | 2 | 2026-03-20 | graciela.bonilla@example.net | 04751362701 | App | Dejar con el vigilante |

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
