# Errores a propósito

Autor: Wilfredo Barrios, Coding5s, Guatemala · Fecha: 2026-12-06 · Licencia: CC BY 4.0

[English](intentional-errors.md)

## Por qué ensuciar los datos a propósito

Los archivos reales llegan con problemas: un nombre con espacios de más, una fecha escrita de dos formas, un pedido que
apunta a un cliente que no existe. Un programa que solo ha visto datos perfectos se rompe el primer día. Los **errores a
propósito** ponen esos problemas en los datos sintéticos, **a propósito y en el porcentaje que eliges**, sobre datos que
por lo demás son coherentes. Si tu importador falla, sabes que la falla es la que sembraste.

Ixim tiene dos clases de errores a propósito:

1. **Ruido por campo:** defectos pequeños dentro de las celdas.
2. **Escenarios de error por formato:** defectos en la estructura del archivo o de la base de datos.

Los dos son parte del [Plano Ixim](ixim-blueprint.es.md) y los dos son reproducibles: el mismo plano y la misma semilla
siembran los mismos errores en los mismos lugares.

## Ruido por campo

Cada campo puede encender una o varias clases de ruido, cada una con el **porcentaje de celdas** que afecta.

| Clase de ruido | Ejemplo (limpio → sucio) |
|---|---|
| Valores vacíos como error | `Tienda Central` → *(vacío)* |
| Espacios extra | `Tienda Central` → `"  Tienda Central "` |
| Mayúsculas y minúsculas mezcladas | `Tienda Central` → `tIENDA cENTRAL` |
| Fuera de rango | `cantidad` 1–20 → `21` o `0` |
| Duplicados | un `id_pedido` que repite uno anterior |
| Formato inválido | `2026-03-04` → `2026-13-45` |
| Formatos mezclados en la columna | `2026-03-04` y `04/03/2026` en la misma columna |
| Tipo de dato incorrecto | `cantidad` = `tres` |
| Valor inválido | `estado` = `Perdido` (no es uno de los valores permitidos) |
| Saltos en la secuencia | `1001, 1002, 1005` |
| Acentos mal codificados | `Petén` → `PetÃ©n` |
| Sintaxis inválida | un correo como `ana@@tienda` |

Las clases disponibles dependen del tipo del campo: una fecha puede tener formato inválido, un número puede salir de
rango, un texto puede recibir espacios extra.

**¿Vacío legítimo o vacío como error?** Un campo también puede tener un «% de valores vacíos» legítimo (un cliente que
no dejó teléfono). Eso es parte de los datos limpios. «Valores vacíos como error» es ruido: blancos que no deberían
estar.

## Escenarios de error por formato

Los escenarios rompen el archivo o la base de datos en conjunto, en un porcentaje de filas o registros. Cada formato
ofrece los suyos:

| Formato | Escenarios |
|---|---|
| CSV, TSV | Filas mal formadas (más o menos columnas), filas duplicadas por columna clave, filas en blanco, delimitador final (columna fantasma) |
| JSON, JSONL | Sintaxis rota, tipo de valor inconsistente entre registros, clave que falta o sobra, objetos duplicados por clave, objetos en blanco |
| XML | Marcado roto, elemento que falta o sobra, clave de registro duplicada, registro vacío |
| YAML | Sintaxis rota, tipo de valor inconsistente, clave que falta o sobra, clave de registro duplicada, registro vacío |
| XLSX | Referencias de fórmula rotas (`#REF!`), filas ocultas |
| SQL | Llave primaria duplicada, llave foránea sin fila padre (huérfana), NULL en columna NOT NULL |
| LOG | Ninguno: los archivos de log no admiten ruido ni escenarios |

Ejemplo en SQL, con un escenario de llave foránea huérfana del 2 % en `pedidos.id_tienda`:

```sql
INSERT INTO tiendas (id_tienda, nombre) VALUES (1, 'Tienda Central');
INSERT INTO tiendas (id_tienda, nombre) VALUES (2, 'Centro Comercial Norte');
INSERT INTO pedidos (id_pedido, id_tienda, total) VALUES (1001, 1, 152.40);
INSERT INTO pedidos (id_pedido, id_tienda, total) VALUES (1002, 7, 38.90);  -- la tienda 7 no existe
```

La llave huérfana tiene el tipo correcto y se garantiza que no existe entre las llaves del padre, así que prueba
exactamente la comprobación de llave foránea. Un NULL en una columna NOT NULL es un NULL real, y la restricción se queda
en el `CREATE TABLE`.

## La ley: limpio primero

> **Primero se calcula todo limpio. Después se aplica el ruido. Después, los escenarios de error.**

Las fórmulas, las [relaciones de campos](field-relations.es.md) y los totales de los
[campos mensajeros](messenger-fields.es.md) usan siempre los valores limpios. Ejemplo con un pedido:

| Paso | Importes de las líneas | Total del pedido |
|---|---|---|
| 1. Limpio | 21,00 · 5,25 · 12,30 | 38,55 |
| 2. Ruido en el importe de una línea | 21,00 · 5,25 · **12,80** | 38,55 |

El total sigue en 38,55, la verdad. La línea impresa es el defecto que tu sistema debe detectar: «las líneas no suman el
total». De la misma forma, si el ruido escribe `producto` como `"LAPTOP "`, `cantidad` sigue la regla de Laptop.

## El interruptor «Errores a propósito»

Cada plano tiene un interruptor general, **Aplicar errores a propósito**.

- **Encendido** (lo normal): el ruido y los escenarios se aplican en la vista previa y en los archivos exportados.
- **Apagado:** el mismo plano genera su **dataset perfecto**: sin ruido y sin ningún escenario, en ninguna hoja, tabla o
  nivel.

Lo que garantiza el interruptor:

1. **Byte a byte.** El dataset con el interruptor apagado es idéntico, byte a byte, al que obtendrías apagando a mano
   cada ruido y cada escenario.
2. **No se borra nada.** El ruido y los escenarios conservan su configuración, y se pueden seguir editando en pausa.
   Vuelve a encender el interruptor y regresan exactamente como estaban.
3. **Uno por plano.** En los formatos con varias hojas o tablas (XLSX, SQL, SQLite), cada hoja o tabla muestra el
   interruptor, pero es el mismo: cambiarlo en una lo cambia en todas.
4. **Se guarda solo cuando está apagado.** El plano guarda el interruptor solo cuando está apagado. Los planos que nunca
   lo tocaron quedan exactamente como estaban.
5. **Visible.** En pausa, el resumen de errores pasa a gris y dice «en pausa», para que nunca confundas un archivo limpio
   con uno sucio.

### Sucio y limpio desde un mismo diseño

```
pedidos_tienda.csv.iximx  + semilla 20261206  + interruptor ENCENDIDO  →  pedidos_sucio.csv
pedidos_tienda.csv.iximx  + semilla 20261206  + interruptor APAGADO    →  pedidos_limpio.csv
```

Los dos archivos salen de los mismos datos limpios; solo difieren en los errores sembrados. Compáralos y verás qué
valores se dañaron y cómo. Pasa tu proceso de limpieza por el archivo sucio y compara su resultado con el limpio.

## Buenas prácticas

- Empieza con porcentajes bajos (1 % a 5 %) y súbelos cuando tu proceso los maneje.
- Siembra una sola clase de error a la vez cuando pruebes una comprobación concreta.
- Conserva la versión limpia: con el interruptor no cuesta nada.
- Recuerda que un escritor de un mensajero no recibe ruido; ponle el ruido al campo visible que lo muestra.

---

© 2026 Wilfredo Barrios / Coding5s. Licensed under CC BY 4.0.
