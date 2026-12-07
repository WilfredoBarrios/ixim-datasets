# Relaciones de campos

Autor: Wilfredo Barrios, Coding5s, Guatemala · Fecha: 2026-12-06 · Licencia: CC BY 4.0

[English](field-relations.md)

## Qué es una relación

Una **relación de campos** hace que un campo decida cómo se genera otro **en la misma fila**. Sin relaciones, cada campo
es aleatorio por su cuenta: una laptop podría pedirse 500 veces y un pedido cancelado podría tener fecha de entrega. Con
relaciones, los datos siguen las reglas del negocio.

Toda relación tiene dos extremos:

- el **origen**: el campo cuyo valor decide (por ejemplo `producto`);
- el **receptor**: el campo que se genera según ese valor (por ejemplo `cantidad`).

```
producto  ──►  cantidad
(origen)       (receptor)
```

Las relaciones viven dentro de un [Plano Ixim](ixim-blueprint.es.md) y trabajan dentro de una tabla, hoja o nivel. Para
llevar valores entre niveles (un pedido y sus líneas) se usan los [campos mensajeros](messenger-fields.es.md).

## Letras: un origen, varios receptores

Cada origen recibe una **letra** (A, B, C… Z, y después AA, AB…). Todas las relaciones de ese origen comparten su letra
y se numeran:

| Relación | Origen | Receptor |
|---|---|---|
| A·1 | `producto` | `cantidad` |
| A·2 | `producto` | `precio_unitario` |
| A·3 | `producto` | `meses_garantia` |
| B·1 | `tienda` | `dias_entrega` |

Un origen conserva su letra para siempre, aunque se creen o borren otras relaciones. Los números después del punto se
reordenan al borrar una relación.

## Las leyes

Estas reglas se cumplen siempre. La pantalla no deja romperlas.

1. **Dos campos, una dirección.** Una relación va del origen al receptor, nunca al revés.
2. **Un receptor, un solo origen.** Un receptor escucha a un único origen. Si `cantidad` depende de `producto`, no
   puede depender también de `tienda`.
3. **Un origen, varios receptores.** Un origen puede decidir varios campos a la vez (A·1, A·2, A·3 arriba).
4. **Origen o receptor, nunca ambos.** Un campo que recibe no puede ser origen de otra relación.
5. **Sin cadenas ni ciclos.** `region → ciudad → codigo_postal` no se arma como cadena; `A → B → A`, nunca.
6. **El resultado de una fórmula no participa.** Un campo calculado con una fórmula no es origen ni receptor. Un campo
   que una fórmula solo *usa* sí puede serlo: la fórmula ve el valor que decidió la relación.
7. **El receptor no pide valores únicos.** Una regla limita los valores por grupo, así que no podrían ser únicos.
8. **El receptor no ordena sus valores.** Una columna ordenada no puede obedecer una regla distinta en cada fila.

## Qué puede ser origen

| Tipo de origen | Cómo se organizan sus filas |
|---|---|
| Categoría | Una fila por grupo y una por valor |
| Booleano | Dos filas: verdadero y falso |
| Entero, Decimal o Fecha (en modo Grupos) | Una fila por grupo del campo |
| Hora o Fecha y hora (con franjas horarias) | Una fila por franja |

## Reglas: por valor, por grupo, por defecto

En el editor de la relación cada fila del origen recibe una **regla**. En cada fila generada, Ixim aplica la regla más
específica que haya:

> **regla del valor › regla del grupo › configuración propia del receptor**

Ejemplo con `producto` (con grupos) decidiendo `cantidad`:

| Fila del origen | Regla para `cantidad` |
|---|---|
| Grupo *Cómputo* | Rango propio: 1 a 3 |
| Valor *Laptop* (dentro de Cómputo) | Valor fijo: 1 |
| Grupo *Muebles* | Usa la del campo (1 a 20) |
| Grupo *Cancelado* | Celda vacía |

Resultado: un Monitor (Cómputo) recibe 1, 2 o 3; una Laptop siempre 1; una silla (Muebles) de 1 a 20; un pedido
cancelado deja `cantidad` vacía.

### Los cuatro modos de regla

| Modo | Qué sale |
|---|---|
| Usa la del campo | El receptor tal como está configurado, como si no hubiera relación |
| Configuración propia | Un rango, un % verdadero, fechas, horas o valores con porcentaje |
| Valor fijo | Siempre el mismo valor |
| Celda vacía | La celda sale en blanco a propósito |

**Vacío condicional.** «Celda vacía» es la forma de decir «este campo va vacío cuando…». Por ejemplo, `fecha_entrega`
queda vacía cuando `estado` es *Cancelado*, y llena en los demás casos. El «% de valores vacíos» del propio receptor
solo se aplica en las filas sin regla, así que una regla con configuración propia nunca deja vacíos por sorpresa.

## Reglas por tipo de receptor

| Receptor | Qué puede decir una regla | Ejemplo |
|---|---|---|
| Entero | Un rango, un paso o un número fijo | Cómputo: 1–3 |
| Decimal | Un rango (valores repartidos por igual; se conserva la terminación del campo, como .99) | Cómputo: 600.00–1 800.99 |
| Booleano | Un % verdadero, o fijo verdadero/falso | VIP: 90 % `activo` |
| Fecha | Un rango de fechas, días de la semana, meses | Muebles: solo junio y diciembre |
| Hora, Fecha y hora | Una franja o un rango | Turno de noche: 22:00–06:00, cruzando medianoche |
| Categoría | Valores del receptor con su porcentaje (que sumen 100 %) | Empresas: Crédito 75 %, Efectivo 25 % |
| Texto | Frases con su porcentaje | Plan gratis: «Prueba el plan Pro» 60 % |

### Rangos de fecha y desfases de fecha

Un receptor Fecha puede seguir un **rango de fechas** (del 2026-01-01 al 2026-03-31, de lunes a viernes). Cuando los dos
extremos son fechas, la regla puede ser en cambio un **desfase en días**:

```
fecha_primer_pedido = fecha_registro + 0 a 30 días
```

Un desfase negativo significa «antes». Si la fecha del origen está vacía, el receptor usa su propia configuración.

## Relaciones y errores a propósito

Las relaciones se deciden con los valores **limpios**. Si después el ruido escribe `producto` como `"LAPTOP "`,
`cantidad` sigue la regla de Laptop. El ruido de un receptor respeta la regla de su fila: «fuera de rango» en Cómputo
(1–3) da valores justo fuera, como 0 o 4, nunca 500, y las celdas que una regla deja vacías siguen vacías. Ver
[Errores a propósito](intentional-errors.es.md).

## Reproducibilidad

Con la misma semilla y las mismas filas sale el mismo archivo. Editar la regla de un grupo solo cambia las filas de ese
grupo; cambiar Muebles no toca ninguna fila de Cómputo. Renombrar un campo conserva sus relaciones, porque las
relaciones siguen al campo, no a su nombre.

---

© 2026 Wilfredo Barrios / Coding5s. Licensed under CC BY 4.0.
