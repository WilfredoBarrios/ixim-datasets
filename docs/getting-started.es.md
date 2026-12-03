<!-- translation-of: getting-started.md; status: current -->
[English](getting-started.md) · **Español**

# Primeros pasos

## Usar los datos tal como están

1. Elige un dataset en [CATALOG.md](../CATALOG.md) o en la tabla de perfiles del [README](../README.es.md).
2. Descarga su carpeta (o clona el repositorio). Los archivos generados están en la carpeta misma o en `data/`.
3. Lee primero su `README.md`: dice los formatos, las filas y si los datos son sucios a propósito.
4. Opcional: comprueba los archivos con los SHA-256 de `metadata.json`.

## Regenerarlo o cambiarlo con Ixim

1. Instala Ixim Studio desde [software.coding5s.com/ixim](https://software.coding5s.com/ixim).
2. Abre la pestaña del formato del dataset (CSV, SQL, JSON…) y elige **Cargar plano**.
3. Escoge el archivo `.iximx` del dataset.
4. Pulsa **Generar y exportar**. Con la misma versión de Ixim que anota `metadata.json` (`ixim_version`), obtienes los mismos
   bytes.
5. Ahora cambia lo que necesites (filas, semilla, campos, relaciones, ruido, idioma regional de los datos) y vuelve a
   generar.
6. Guarda tu versión con **Guardar plano**: es un `.iximx` nuevo que puedes conservar o compartir.

## Empezar desde cero

Abre [`templates/blank-blueprint/`](../templates/blank-blueprint/), un plano CSV de tres campos, y construye desde
ahí.

## Para saber más

- [¿Qué es un Plano Ixim?](what-is-an-ixim-blueprint.md) (en inglés)
- [La especificación de `.iximx`](iximx-specification.es.md)
- [Preguntas frecuentes](faq.md) (en inglés)
