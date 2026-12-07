# Campos mensajeros

Autor: Wilfredo Barrios, Coding5s, Guatemala · Fecha: 2026-12-06 · Licencia: CC BY 4.0

[English](messenger-fields.md)

## El problema que resuelven

Algunos datasets tienen **niveles**: un pedido con sus líneas, una factura con sus secciones, una tabla con su tabla
hija. Si cada nivel se genera por su cuenta, el total del pedido no tiene nada que ver con sus líneas, y una línea no
puede saber la moneda de su pedido.

Un **campo mensajero** lleva un valor o un cálculo de un nivel a otro dentro del mismo dataset. Con mensajeros, los
totales cuadran al centavo y las líneas comparten los datos de su pedido.

Las [relaciones de campos](field-relations.es.md) trabajan dentro de una fila; los mensajeros, **entre niveles**.

## Vocabulario

| Término | Significado |
|---|---|
| Nivel superior / nivel inferior | El que contiene y el contenido (un pedido y sus líneas) |
| Frontera | Lo que une dos niveles: un campo lista u objeto en JSON, XML o YAML; una columna de llave foránea en SQL |
| Lector | El campo que lee o calcula en su nivel y envía el mensaje |
| Escritor | El campo que recibe el mensaje en el otro nivel y lo publica |
| Par | Un lector y su escritor, que siempre se crean, copian y borran juntos |
| Mensaje | Lo que viaja, con su tipo |

Lectores y escritores son **auxiliares**: nunca aparecen en el archivo de salida. Para mostrar un mensaje se crea un
campo normal que usa el escritor en una fórmula.

## Direcciones: sube y baja

Cada par viaja en una dirección a través de una frontera.

- **Sube:** lector en el nivel inferior, escritor en el superior. *La suma de los importes de las líneas sube al pedido.*
- **Baja:** lector en el nivel superior, escritor en el inferior. *La moneda del pedido baja a cada línea.*

Cuando un mensaje baja, solo se puede copiar tal cual (operación «valor»).

## Operaciones

| Operación | Qué recibe el escritor | Sirve con |
|---|---|---|
| Valor | El valor mismo (copia) | Cualquier valor simple; la única opción al bajar |
| Suma | El total | Entero, Decimal |
| Conteo | Cuántos valores no están vacíos | Cualquier valor simple |
| Contar registros | Cuántos registros tiene el nivel inferior (no necesita campo) | — |
| Promedio | La media, redondeada «medio hacia arriba» | Entero, Decimal |
| Mínimo / Máximo | El valor menor / mayor | Números, fechas, horas, textos |
| Primero / Último | El primer / último valor en el orden de generación | Cualquier valor simple |
| Concatenar | Los valores unidos con un separador | Textos y categorías |

Los valores vacíos del origen se saltan. «Primero», «último» y «concatenar» siguen el orden en que se generan los
registros (su posición en la lista).

## Ejemplo: un pedido y sus líneas

Pedido P-001, moneda USD, impuesto 12 %.

| Línea | cantidad | precio_unitario | importe = cantidad × precio_unitario |
|---|---|---|---|
| 1 | 2 | 10,50 | 21,00 |
| 2 | 1 | 5,25 | 5,25 |
| 3 | 3 | 4,10 | 12,30 |

Pares y resultados:

```
SUMA(importe)      ─sube─►  subtotal_lineas = 38,55
CONTAR REGISTROS   ─sube─►  num_lineas      = 3
VALOR(moneda)      ─baja─►  moneda_pedido   = USD   (en cada línea)

impuesto = ROUND(subtotal_lineas × 0,12; 2)    = 4,63
total    = subtotal_lineas + impuesto           = 43,18
```

Los importes se redondean a los decimales con que se imprimen **antes** de sumar, así que el total coincide siempre con
lo que se lee en el archivo.

## El paquete resumen

El modo normal envía **un valor calculado**. Para orígenes numéricos hay un segundo modo, el **paquete resumen**, que
envía seis resultados a la vez: conteo, suma, mínimo, máximo, primero y último. El escritor publica siete salidas: esas
seis más el **promedio**.

Por qué existe: un promedio de promedios es incorrecto. Una factura con dos secciones:

```
Sección A: 10,00 y 20,00   (promedio 15,00)
Sección B: 5,50            (promedio 5,50)

Promedio de promedios: (15,00 + 5,50) / 2 = 10,25   ✗ incorrecto
Con paquetes:          35,50 / 3          = 11,83   ✓ correcto
```

Los paquetes se combinan nivel por nivel (conteos y sumas se suman; se queda el mínimo menor y el máximo mayor), y el
promedio se calcula una sola vez, arriba. Ixim avisa cuando dos pares promediarían un promedio y propone cambiarlos a
paquete.

## Valores encadenados: cruzar varios niveles

Un mensaje cruza **una** frontera. Para cruzar más, los pares se encadenan: el lector de un nivel puede leer el escritor
que otro par publicó en ese mismo nivel.

```
Factura ◄─ suma ─ Sección ◄─ suma ─ Renglón
```

Suma de sumas, conteo de conteos, mínimo de mínimos y máximo de máximos son correctos así. Un mensaje también puede bajar
y luego volver a subir: la tasa de impuesto baja a cada línea, cada línea calcula su importe con impuesto y la suma vuelve
a subir al pedido. Lo que nunca se permite es un **ciclo**; Ixim lo rechaza y muestra la cadena completa de campos.

## Cuando no hay datos

Un pedido sin líneas, o un origen cuyos valores están todos vacíos, **no tiene datos**. Cada par elige qué publica
entonces su escritor: **vacío**, o un **valor** válido para su tipo.

| Operación | Valor por defecto sin datos |
|---|---|
| Suma, conteo, contar registros | 0 |
| Todo lo demás | Vacío |

Ejemplos: un pedido sin líneas recibe `subtotal_lineas = 0,00` y `num_lineas = 0`. Con «Si no hay datos = Sin
etiquetas», concatenar etiquetas vacías publica `Sin etiquetas`. Ixim avisa cuando un escritor puede quedar vacío y lo
usa una fórmula, o cuando puede valer 0 y una fórmula divide entre él.

## Leyes que conviene recordar

- Un par solo existe a lo largo de una frontera; los formatos planos sin niveles (CSV, por ejemplo) no tienen
  mensajeros.
- Un lector alimenta exactamente a un escritor, y un escritor recibe de exactamente un lector.
- Los lectores son privados: ninguna fórmula ni relación puede leerlos; se lee su escritor.
- Los escritores no reciben ruido y su tipo lo fija el lector.
- Los mensajeros no usan números aleatorios: añadir o quitar un par no cambia ningún otro valor del
  [Plano Ixim](ixim-blueprint.es.md).
- **Limpio primero:** todo mensaje se calcula con valores limpios; los [errores a propósito](intentional-errors.es.md)
  se aplican después. Si el ruido cambia luego el importe impreso de una línea, el total del pedido sigue en el 43,18
  limpio, e Ixim avisa que puede no coincidir con las líneas impresas.

---

© 2026 Wilfredo Barrios / Coding5s. Licensed under CC BY 4.0.
