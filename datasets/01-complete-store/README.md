> **Contains intentional dirty data:** noise on cantidad (out_of_range 30.0%); orphan fk 2.0% (SQL script only).
# Complete Store

An online store in 8 related tables whose totals add up: order subtotals come up from their lines, taxes and discounts come down from regions and promotions, and every foreign key points to a real row.

- **Formats:** PostgreSQL script (`data/complete-store.postgresql.sql`) and SQLite (`data/complete-store.sqlite`), one blueprint each.
- **Rows:** regiones 4, empleados 10, promociones 8, productos 25, clientes 120, pedidos 480, lineas 1920, pagos 720.
- **Messenger pairs:** 28 (values that travel up or down between tables).
- **Data locale:** `es_MX` — table and column names are in Spanish in this preview.

## Schema

```mermaid
erDiagram
    regiones ||--o{ empleados : "region_id"
    regiones ||--o{ clientes : "region_id"
    clientes ||--o{ pedidos : "cliente_id"
    empleados ||--o{ pedidos : "vendedor_id"
    empleados ||--o{ pedidos : "cajero_id"
    pedidos ||--o{ lineas : "pedido_id"
    productos ||--o{ lineas : "producto_id"
    promociones ||--o{ lineas : "promocion_id"
    pedidos ||--o{ pagos : "pedido_id"
```

## What travels up or down

| Written field | Direction | Read from | Written in |
|---|---|---|---|
| `w_tasa_cliente` | down | `regiones.tasa_impuesto` (value) → `clientes` |
| `w_tasa_pedido` | down | `clientes.w_tasa_cliente` (value) → `pedidos` |
| `w_tasa_linea` | down | `pedidos.w_tasa_pedido` (value) → `lineas` |
| `w_moneda_cliente` | down | `regiones.moneda` (value) → `clientes` |
| `w_fecha_linea` | down | `pedidos.fecha_pedido` (value) → `lineas` |
| `w_precio_linea` | down | `productos.precio_lista` (value) → `lineas` |
| `w_producto_linea` | down | `productos.nombre_producto` (value) → `lineas` |
| `w_descuento_linea` | down | `promociones.descuento_pct` (value) → `lineas` |
| `w_subtotal` | up | `lineas.importe` (sum) → `pedidos` |
| `w_lineas_express` | up | `lineas.cargo_express` (count) → `pedidos` |
| `w_num_lineas` | up | `lineas.?` (count_records) → `pedidos` |
| `w_importe_min` | up | `lineas.importe` (min) → `pedidos` |
| `w_importe_max` | up | `lineas.importe` (max) → `pedidos` |
| `w_importe_prom` | up | `lineas.importe` (average) → `pedidos` |
| `w_primer_producto` | up | `lineas.w_producto_linea` (first) → `pedidos` |
| `w_ultimo_producto` | up | `lineas.w_producto_linea` (last) → `pedidos` |
| `w_productos` | up | `lineas.w_producto_linea` (concat) → `pedidos` |
| `w_resumen_pedido` | up | `lineas.importe` (None) → `pedidos` |
| `w_resumen_cliente` | up | `pedidos.w_resumen_pedido` (combine) → `clientes` |
| `w_resumen_region` | up | `clientes.w_resumen_cliente` (combine) → `regiones` |
| `w_con_impuesto` | up | `lineas.importe_con_impuesto` (sum) → `pedidos` |
| `w_unidades` | up | `lineas.cantidad` (sum) → `productos` |
| `w_vendido` | up | `lineas.importe` (sum) → `productos` |
| `w_usos` | up | `lineas.?` (count_records) → `promociones` |
| `w_pedidos_vendidos` | up | `pedidos.?` (count_records) → `empleados` |
| `w_pedidos_cobrados` | up | `pedidos.?` (count_records) → `empleados` |
| `w_pagado` | up | `pagos.monto` (sum) → `pedidos` |
| `w_total_compras` | up | `pedidos.total_pedido` (sum) → `clientes` |

Regenerate it by opening the `.iximx` in Ixim 2027.1.0. Checksums: `metadata.json`.
