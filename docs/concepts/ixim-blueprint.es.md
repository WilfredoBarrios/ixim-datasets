# Plano Ixim

Autor: Wilfredo Barrios, Coding5s, Guatemala · Fecha: 2026-12-06 · Licencia: CC BY 4.0

[English](ixim-blueprint.md)

## En una frase

Un **Plano Ixim** es el diseño de un dataset: todo lo que decide qué datos se generan, guardado en un solo archivo
`.iximx` para que cualquiera pueda volver a construir los mismos datos, o cambiarlos.

Piensa en el plano de un arquitecto. El edificio son los datos que obtienes (un CSV, un JSON, un script SQL…). El plano
es el dibujo que permite construir ese mismo edificio otra vez, o una versión modificada.

## Qué guarda un plano

| Parte | Qué decide | Ejemplo pequeño |
|---|---|---|
| Estructura | Tablas, hojas o niveles, y los campos de cada uno | `pedidos` con `id_pedido`, `tienda`, `fecha_pedido`, `total` |
| Configuración de campos | Tipo, rangos, categorías, porcentaje de valores vacíos | `cantidad` es un entero de 1 a 20 |
| Relaciones de campos | Cómo un campo decide otro en la misma fila | `tienda` decide `dias_entrega` |
| Campos mensajeros | Valores que viajan entre niveles | la suma de las líneas llega al total del pedido |
| Fórmulas | Valores calculados a partir de otros campos | `importe = cantidad * precio_unitario` |
| Errores a propósito | Ruido por campo y escenarios de error por formato | 3 % de `tienda` con espacios de más |
| Catálogos | Datos de país que usan nombres, ciudades y regiones | regiones y ciudades de Guatemala |
| Semilla y registros | Qué secuencia aleatoria se usa y cuántos registros | semilla `20261206`, 5 000 filas |
| Idioma regional | Cómo se escriben fechas, números y textos | `es-GT`, `en`, `pt` |

Ver también: [Relaciones de campos](field-relations.es.md) · [Campos mensajeros](messenger-fields.es.md) ·
[Errores a propósito](intentional-errors.es.md).

## El archivo `.iximx`

Un plano se guarda en un archivo con extensión `.iximx`. Su nombre suele decir el formato de salida:

```
pedidos_tienda.csv.iximx
facturas.json.iximx
inventario.sql.iximx
```

Por fuera es un contenedor ZIP. Por dentro, las partes estructuradas son archivos JSON con esquemas publicados, así que
cualquier programa puede leer, comparar y validar un plano sin Ixim. Además del diseño, el archivo puede llevar:

- los catálogos de país que usa el diseño, completos (un plano nunca depende de un catálogo que no lleve dentro);
- una ficha con título, descripción, autor, licencia y etiquetas;
- documentación libre en Markdown;
- imágenes de vista previa y, en PDF Formulario, el diseño de página y sus imágenes.

El formato se describe en detalle en [la especificación de `.iximx`](../iximx-specification.es.md).

## La semilla y el determinismo

Los datos sintéticos parecen aleatorios, pero en Ixim son **reproducibles**. Cada plano tiene una **semilla**: un número
que fija toda la secuencia aleatoria con que se generan los datos.

La ley central:

> **Mismo plano + misma semilla + misma versión de Ixim = los mismos bytes.**

No «datos parecidos». El mismo archivo, byte a byte. Dos personas en dos computadoras que abren el mismo plano, conservan
la semilla y generan con la misma versión obtienen archivos idénticos, y pueden comprobarlo con un hash SHA-256.

Ejemplo con un dataset pequeño de una tienda:

```
Plano: pedidos_tienda.csv.iximx   Semilla: 20261206   Filas: 3

id_pedido,tienda,fecha_pedido,total
1001,Tienda Central,2026-03-04,152.40
1002,Centro Comercial Norte,2026-03-04,38.90
1003,Tienda Central,2026-03-05,410.00
```

Genéralo mañana otra vez, con el mismo plano y la misma semilla: obtienes exactamente estas tres filas. Cambia la
semilla a `20261207` y obtienes otros pedidos, igual de válidos e igual de reproducibles.

### Qué cambia los datos y qué no

| Cambio | ¿Cambian los datos? |
|---|---|
| Generar otra vez sin cambiar nada | No |
| Cambiar la semilla | Sí, todos |
| Cambiar el número de filas | Sí, es otro archivo; el diseño es el mismo |
| Cambiar la regla de un grupo en una relación | Solo las filas de ese grupo |
| Renombrar un campo | No, solo el encabezado de la columna |
| Apagar «Errores a propósito» | Desaparecen los errores; los datos limpios son los mismos |
| Abrir con otra versión de Ixim | Puede cambiar; por eso la versión es parte de la ley |

## La ficha del plano

Ixim muestra una ficha de cualquier plano (**ⓘ Ficha del plano**, junto a **Guardar plano**, o Ctrl+I). Se
calcula del plano mismo, sin generar datos:

- **calidad:** perfecto, o qué errores a propósito lleva y si el interruptor está encendido;
- **reglas que siempre se cumplen:** llaves foráneas que apuntan a padres existentes, totales que cuadran por
  campos mensajeros, fechas en orden;
- **identidad:** formato, semilla, idioma regional de los datos y la huella del plano (un SHA-256 del diseño);
- **estructura y columnas:** un mapa de tablas, hojas o niveles, y cómo se genera cada columna;
- **usos y advertencias:** para qué sirve el dataset y qué cuidar.

La ficha se exporta a Markdown y PDF. Al guardar el plano, una copia de su resumen y de su huella viaja dentro
del `.iximx`; si el plano cambia después, la ficha avisa que la copia guardada está desactualizada.
Cada ejemplo de este repositorio incluye su ficha como `card.md` (en inglés).

## Por qué importa

- **Pruebas que se comparten.** Un equipo puede adjuntar un plano a un reporte de falla en lugar de un archivo de
  200 MB. Cualquiera regenera los datos exactos que causaron el problema.
- **Limpio frente a sucio.** El mismo plano da un dataset con errores a propósito y, con un interruptor, su versión
  perfecta. Las dos son reproducibles, así que puedes medir exactamente qué corrigió tu proceso de limpieza.
- **Pequeño de guardar.** Un plano pesa kilobytes; los datos que describe pueden ser millones de filas.
- **Legible.** Como el contenido es JSON con esquemas, un plano se revisa y se compara como cualquier archivo de texto.

## Un plano no son los datos

Un plano nunca contiene las filas generadas. Contiene las instrucciones para producirlas. Abrir un plano y generar es
como se obtienen los datos; publicar un plano junto a sus datos permite que otros comprueben que esos datos salen de
verdad de ese diseño.

Todos los datos generados con un plano son ficticios. Nombres, tiendas, pedidos e importes son inventados, aunque
parezcan reales.

## Glosario rápido

| Término | Significado |
|---|---|
| Plano Ixim | El diseño de un dataset |
| `.iximx` | El archivo que guarda un plano |
| Campo | Una columna, clave o elemento de la salida |
| Nivel | Una tabla, hoja o lista anidada dentro de los datos (pedidos y sus líneas) |
| Semilla | El número que fija la secuencia aleatoria |
| Determinista | Mismas entradas, mismos bytes |

---

© 2026 Wilfredo Barrios / Coding5s. Licensed under CC BY 4.0.
