# Blueprint card: Tienda de prueba

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

⚠ With intentional errors · switch on

- Scenario · lineas.pedido_id: Foreign key with no parent row, 2%
- Noise · lineas.cantidad: Out of range, 30%

turn it off to get the perfect dataset from the same blueprint

Rules that always hold in this blueprint:

- every total computed with messengers matches its detail
- in pedidos, “fecha_entrega” is never earlier than “fecha_pedido”
- values sent down by messengers are those of their parent

### Identity

- **Format:** SQL · PostgreSQL
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 20261201 🔒 locked
- **Data locale:** es_MX
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** e261…c252  ✓ matches the copy saved in the .iximx
- **Author · saved:** Wil Barrios — Coding5s · 2026-12-07

### In numbers

- **tables:** 8
- **rows in total:** 3 287
- **columns:** 76
- **foreign keys:** 9
- **relations:** 8
- **messenger pairs:** 28

### Map (foreign key: child → parent)

- regiones · 4 rows · 7 col.
- empleados · 10 rows · 8 col.
- promociones · 8 rows · 4 col.
- productos · 25 rows · 6 col.
- clientes · 120 rows · 10 col.
- pedidos · 480 rows · 29 col.
- lineas · 1 920 rows · 27 col.
- pagos · 720 rows · 5 col.
- empleados.region_id → regiones
- clientes.region_id → regiones
- pedidos.cliente_id → clientes
- pedidos.vendedor_id → empleados
- pedidos.cajero_id → empleados
- lineas.pedido_id → pedidos
- lineas.producto_id → productos
- lineas.promocion_id → promociones
- pagos.pedido_id → pedidos
- ↑ 20 go up · ↓ 8 go down

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### Tables, keys and messengers

- regiones · 4 rows · 7 col.
- empleados · 10 rows · 8 col.
- promociones · 8 rows · 4 col.
- productos · 25 rows · 6 col.
- clientes · 120 rows · 10 col.
- pedidos · 480 rows · 29 col.
- lineas · 1 920 rows · 27 col.
- pagos · 720 rows · 5 col.
- empleados.region_id → regiones
- clientes.region_id → regiones
- pedidos.cliente_id → clientes
- pedidos.vendedor_id → empleados
- pedidos.cajero_id → empleados
- lineas.pedido_id → pedidos
- lineas.producto_id → productos
- lineas.promocion_id → promociones
- pagos.pedido_id → pedidos
- ↑ 20 go up · ↓ 8 go down

### Field relations (8)

- A · regiones.pais → moneda, tasa_impuesto (category → category · by group · 4 groups)
- A · empleados.sexo → nombre (category → name · by value)
- A · productos.nombre_producto → categoria, precio_lista (category → category · by group · 5 groups)
- A · clientes.sexo → nombre, correo (category → name · by value)
- A · pedidos.fecha_pedido → fecha_entrega (date → date · by group · 1 group)

### Messengers (28 pairs)

- ↓ regiones.tasa_impuesto → clientes.w_tasa_cliente (value · if there is no data: empty)
- ↓ clientes.w_tasa_cliente → pedidos.w_tasa_pedido (value · if there is no data: empty)
- ↓ pedidos.w_tasa_pedido → lineas.w_tasa_linea (value · if there is no data: empty)
- ↓ regiones.moneda → clientes.w_moneda_cliente (value · if there is no data: empty)
- ↓ pedidos.fecha_pedido → lineas.w_fecha_linea (value · if there is no data: empty)
- ↓ productos.precio_lista → lineas.w_precio_linea (value · if there is no data: empty)
- ↓ productos.nombre_producto → lineas.w_producto_linea (value · if there is no data: empty)
- ↓ promociones.descuento_pct → lineas.w_descuento_linea (value · if there is no data: 0)
- ↑ lineas.importe → pedidos.w_subtotal (sum · if there is no data: 0)
- ↑ lineas.cargo_express → pedidos.w_lineas_express (count · if there is no data: 0)
- ↑ lineas → pedidos.w_num_lineas (count records · if there is no data: 0)
- ↑ lineas.importe → pedidos.w_importe_min (minimum · if there is no data: empty)
- ↑ lineas.importe → pedidos.w_importe_max (maximum · if there is no data: empty)
- ↑ lineas.importe → pedidos.w_importe_prom (average · if there is no data: empty)
- ↑ lineas.w_producto_linea → pedidos.w_primer_producto (first · if there is no data: empty)
- ↑ lineas.w_producto_linea → pedidos.w_ultimo_producto (last · if there is no data: empty)
- ↑ lineas.w_producto_linea → pedidos.w_productos (concatenate · if there is no data: empty)
- ↑ lineas.importe → pedidos.w_resumen_pedido (summary package · if there is no data: empty)
- ↑ pedidos.w_resumen_pedido → clientes.w_resumen_cliente (summary package · if there is no data: empty)
- ↑ clientes.w_resumen_cliente → regiones.w_resumen_region (summary package · if there is no data: empty)
- ↑ lineas.importe_con_impuesto → pedidos.w_con_impuesto (sum · if there is no data: 0)
- ↑ lineas.cantidad → productos.w_unidades (sum · if there is no data: 0)
- ↑ lineas.importe → productos.w_vendido (sum · if there is no data: 0)
- ↑ lineas → promociones.w_usos (count records · if there is no data: 0)
- ↑ pedidos → empleados.w_pedidos_vendidos (count records · if there is no data: 0)
- ↑ pedidos → empleados.w_pedidos_cobrados (count records · if there is no data: 0)
- ↑ pagos.monto → pedidos.w_pagado (sum · if there is no data: empty)
- ↑ pedidos.total_pedido → clientes.w_total_compras (sum · if there is no data: 0)

## Columns

### Table · regiones

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| region_id | Sequence | primary key | from 1 | — | — |  |
| pais | Category | relation A | 4 values (México, Colombia, Chile…) | — | — |  |
| moneda | Category | relation A | 4 values (MXN, COP, CLP…) | — | — |  |
| tasa_impuesto | Decimal | relation A | — | — | — |  |
| ventas_region | Text | formula · messenger | [w_resumen_region.suma] | — | — | computed with the clean row |
| lineas_region | Text | formula · messenger | [w_resumen_region.conteo] | — | — | computed with the clean row |
| promedio_linea_region | Text | formula · messenger | [w_resumen_region.promedio] | — | — | computed with the clean row |

### Table · empleados

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| empleado_id | Sequence | primary key | from 1 | — | — |  |
| region_id | Sequence | key → regiones | → regiones (4 rows) | — | — |  |
| nombre | Name | relation A | — | — | — |  |
| sexo | Category | relation A | 2 values (Femenino, Masculino) | — | — |  |
| puesto | Category | random | 3 values (Vendedor, Cajero, Supervisor) | — | — |  |
| fecha_ingreso | Date | random | 2019-01-01 – 2024-12-31 | — | — |  |
| pedidos_vendidos | Text | formula · messenger | [w_pedidos_vendidos] | — | — | computed with the clean row |
| pedidos_cobrados | Text | formula · messenger | [w_pedidos_cobrados] | — | — | computed with the clean row |

### Table · promociones

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| promocion_id | Sequence | primary key | from 1 | — | — |  |
| promocion | Category | random | 8 values (Buen Fin, Hot Sale, Regreso a clases…) | — | — |  |
| descuento_pct | Integer | random | — | — | — |  |
| usos | Text | formula · messenger | [w_usos] | — | — | computed with the clean row |

### Table · productos

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| producto_id | Sequence | primary key | from 1 | — | — |  |
| nombre_producto | Category | relation A | 5 values (Laptop, Monitor, Teclado…) | — | — |  |
| categoria | Category | relation A | 3 values (Cómputo, Periféricos, Muebles) | — | — |  |
| precio_lista | Decimal | relation A | — | — | — |  |
| unidades_vendidas | Text | formula · messenger | [w_unidades] | — | — | computed with the clean row |
| total_vendido | Text | formula · messenger | [w_vendido] | — | — | computed with the clean row |

### Table · clientes

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| cliente_id | UUID | primary key | — | — | — |  |
| region_id | Sequence | key → regiones | → regiones (4 rows) | — | — |  |
| nombre | Name | relation A | — | — | — |  |
| sexo | Category | relation A | 2 values (Femenino, Masculino) | — | — |  |
| correo | Email | relation A | — | — | — |  |
| fecha_alta | Date | random | 2025-01-01 – 2025-06-30 | — | — |  |
| moneda | Text | formula · messenger | [w_moneda_cliente] | — | — | computed with the clean row |
| total_compras | Text | formula · messenger | [w_total_compras] | — | — | computed with the clean row |
| lineas_cliente | Text | formula · messenger | [w_resumen_cliente.conteo] | — | — | computed with the clean row |
| (→ regiones) | summary package | messenger ↑ | w_resumen_cliente → w_resumen_region | — | — |  |

### Table · pedidos

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| pedido_id | Sequence | primary key | from 1001 | — | — |  |
| cliente_id | UUID | key → clientes | → clientes (120 rows) | — | — |  |
| vendedor_id | Sequence | key → empleados | → empleados (10 rows) | — | — |  |
| cajero_id | Sequence | key → empleados | → empleados (10 rows) | — | — |  |
| fecha_pedido | Date | relation A | 2025-07-01 – 2026-06-30 | — | — |  |
| fecha_entrega | Date | relation A | 2025-07-02 – 2026-07-10 | — | — |  |
| estado | Category | random | 3 values (Entregado, Enviado, Pendiente) | — | — |  |
| num_lineas | Text | formula · messenger | [w_num_lineas] | — | — | computed with the clean row |
| lineas_express | Text | formula · messenger | [w_lineas_express] | — | — | computed with the clean row |
| subtotal | Text | formula · messenger | [w_subtotal] | — | — | computed with the clean row |
| impuesto | Text | formula | ROUND(w_subtotal * w_tasa_pedido, 2) | — | — | computed with the clean row |
| total_pedido | Text | formula | subtotal + impuesto | — | — | computed with the clean row |
| total_con_impuesto | Text | formula · messenger | [w_con_impuesto] | — | — | computed with the clean row |
| importe_min | Text | formula · messenger | [w_importe_min] | — | — | computed with the clean row |
| importe_max | Text | formula · messenger | [w_importe_max] | — | — | computed with the clean row |
| importe_prom | Text | formula · messenger | [w_importe_prom] | — | — | computed with the clean row |
| primer_producto | Text | formula · messenger | [w_primer_producto] | — | — | computed with the clean row |
| ultimo_producto | Text | formula · messenger | [w_ultimo_producto] | — | — | computed with the clean row |
| productos | Text | formula · messenger | [w_productos] | — | — | computed with the clean row |
| resumen_suma | Text | formula · messenger | [w_resumen_pedido.suma] | — | — | computed with the clean row |
| resumen_promedio | Text | formula · messenger | [w_resumen_pedido.promedio] | — | — | computed with the clean row |
| rango_importe | Text | formula · messenger | [w_resumen_pedido.maximo] - [w_resumen_pedido.minimo] | — | — | computed with the clean row |
| precio_medio_linea | Text | formula | IF(w_num_lineas == 0, 0, w_subtotal / w_num_lineas) | — | — | computed with the clean row |
| pagado | Text | formula · messenger | SIVACIO([w_pagado], 0) | — | — | computed with the clean row |
| saldo | Text | formula · messenger | total_pedido - SIVACIO([w_pagado], 0) | — | — | computed with the clean row |
| (→ clientes) | summary package | messenger ↑ | w_resumen_pedido → w_resumen_cliente | — | — |  |
| (→ empleados) | count records | messenger ↑ | w_pedidos_vendidos | — | — |  |
| (→ empleados) | count records | messenger ↑ | w_pedidos_cobrados | — | — |  |
| (→ clientes) | sum | messenger ↑ | total_pedido → w_total_compras | — | — |  |

### Table · lineas

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| linea_id | Sequence | primary key | from 1 | — | — |  |
| pedido_id | Sequence | key → pedidos | → pedidos (480 rows) | — | — | 2% orphans on purpose |
| producto_id | Sequence | key → productos | → productos (25 rows) | — | — |  |
| promocion_id | Sequence | key → promociones | → promociones (8 rows) | — | — | 40% legitimate empties |
| cantidad | Integer | noise 30% | — | — | — | 30% Out of range on purpose |
| cargo_express | Decimal | random | — | — | — |  |
| fecha_pedido | Text | formula · messenger | "" + [w_fecha_linea] | — | — | computed with the clean row |
| producto | Text | formula · messenger | [w_producto_linea] | — | — | computed with the clean row |
| precio_unitario | Text | formula · messenger | [w_precio_linea] | — | — | computed with the clean row |
| descuento_pct | Text | formula · messenger | [w_descuento_linea] | — | — | computed with the clean row |
| importe | Text | formula | ROUND(cantidad * w_precio_linea * (100 - w_descuento_linea) / 100, 2) | — | — | computed with the clean row |
| tasa_impuesto | Text | formula · messenger | [w_tasa_linea] | — | — | computed with the clean row |
| importe_con_impuesto | Text | formula | ROUND(importe * (1 + w_tasa_linea), 2) | — | — | computed with the clean row |
| (→ pedidos) | sum | messenger ↑ | importe → w_subtotal | — | — | includes rows that later become orphans |
| (→ pedidos) | count | messenger ↑ | cargo_express → w_lineas_express | — | — | includes rows that later become orphans |
| (→ pedidos) | count records | messenger ↑ | w_num_lineas | — | — | includes rows that later become orphans |
| (→ pedidos) | minimum | messenger ↑ | importe → w_importe_min | — | — | includes rows that later become orphans |
| (→ pedidos) | maximum | messenger ↑ | importe → w_importe_max | — | — | includes rows that later become orphans |
| (→ pedidos) | average | messenger ↑ | importe → w_importe_prom | — | — | includes rows that later become orphans |
| (→ pedidos) | first | messenger ↑ | w_producto_linea → w_primer_producto | — | — | includes rows that later become orphans |
| (→ pedidos) | last | messenger ↑ | w_producto_linea → w_ultimo_producto | — | — | includes rows that later become orphans |
| (→ pedidos) | concatenate | messenger ↑ | w_producto_linea → w_productos | — | — | includes rows that later become orphans |
| (→ pedidos) | summary package | messenger ↑ | importe → w_resumen_pedido | — | — | includes rows that later become orphans |
| (→ pedidos) | sum | messenger ↑ | importe_con_impuesto → w_con_impuesto | — | — | includes rows that later become orphans |
| (→ productos) | sum | messenger ↑ | cantidad → w_unidades | — | — | includes rows that later become orphans |
| (→ productos) | sum | messenger ↑ | importe → w_vendido | — | — | includes rows that later become orphans |
| (→ promociones) | count records | messenger ↑ | w_usos | — | — | includes rows that later become orphans |

### Table · pagos

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| pago_id | Sequence | primary key | from 1 | — | — |  |
| pedido_id | Sequence | key → pedidos | → pedidos (480 rows) | — | — |  |
| monto | Decimal | random | — | — | — |  |
| metodo | Category | random | 3 values (Tarjeta, Efectivo, Transferencia) | — | — |  |
| (→ pedidos) | sum | messenger ↑ | monto → w_pagado | — | — |  |

## Intentional errors

### State

Intentional errors: on

Off, the same blueprint generates the perfect dataset (byte-identical to turning off each error by hand). Nothing is deleted.

- 1 scenario in the records: They break the structure: orphan keys, duplicate, blank or malformed rows.
- 1 field with noise: They dirty a cell's content: out of range, invalid format, empties…
- ≈ 18.3% of rows affected: Estimated from the blueprint's percentages: about 602 of 3 287 rows have at least one error.

### Detail

| Family | Where | What it does | How much | Impact (estimated) | When used |
|---|---|---|---|---|---|
| Scenario | lineas.pedido_id | Foreign key with no parent row | 2 % | ≈ 38 of 1 920 | An INSERT with active keys will fail: on purpose. |
| Noise | lineas.cantidad | Out of range | 30 % | ≈ 576 of 1 920 | Formulas and messengers use the clean value. |

## Uses and warnings

### What it is for (based on what the blueprint has)

- Database integrity tests: 9 foreign keys and orphans on purpose to test constraints.
- Teaching JOINs and aggregations: totals that match their detail thanks to messengers.
- Testing data cleaning: intentional errors with their exact percentage.
- Reports and dashboards: 10 category columns and 4 date columns.

### Warnings

- ⚠ With errors on, loading the file into a database with active keys will fail. Turn the switch off for a dataset that loads without errors.
- ⚠ The totals of pedidos include rows that later become orphans on purpose.
- ⚠ Formulas are computed with the clean row: a noisy value does not change the total.

### How to reproduce it exactly

```
Ixim Studio 2027 · 2027.1.0 · seed 20261201 · fingerprint e261…c252
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

—

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.
