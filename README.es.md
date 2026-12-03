<!-- translation-of: README.md; status: current -->
[English](README.md) · **Español**

# Ixim Datasets

**Ixim — Blueprint-based Synthetic Data Generator**

[**Descarga Ixim Studio →**](https://software.coding5s.com/ixim)

Datasets gratuitos y ficticios hechos con Ixim Studio, cada uno con el **Plano Ixim** (`.iximx`) que lo produjo.
Usa los datos tal como están, o abre el plano en Ixim para cambiar filas, semillas, campos o formatos y generar los
tuyos. Todo es sintético: ninguna persona, empresa ni transacción real.

> **Versión preliminar: Ixim Studio sale el 1 de enero de 2027. Los datasets se regenerarán con la versión pública.**

## Elige según tu perfil

| Eres… | Empieza por | Por qué |
|---|---|---|
| **QA / pruebas** | [Dirty Data Lab](datasets/02-dirty-data-lab/) · [Ejemplos CSV](format-samples/csv/) | duplicados, filas mal formadas o vacías, correos inválidos, a propósito |
| **Ciencia de datos** | [Dirty Data Lab](datasets/02-dirty-data-lab/) · [Parquet](format-samples/parquet/) · [NumPy](format-samples/numpy/) | una copia limpia y otra sucia de los mismos datos, listas para comparar |
| **Docentes** | [Complete Store](datasets/01-complete-store/) · [Dirty Data Lab](datasets/02-dirty-data-lab/) | un esquema relacional para clases de SQL y un ejercicio de limpieza con su respuesta |
| **Desarrolladores** | [Complete Store](datasets/01-complete-store/) · [JSON](format-samples/json/) · [SQL](format-samples/sql/) | llaves foráneas que existen, totales que cuadran, documentos anidados |

## Destacados

- **[Complete Store](datasets/01-complete-store/)**: 8 tablas relacionadas (PostgreSQL y SQLite); los totales de los
  pedidos suben desde sus líneas y los impuestos y descuentos bajan desde regiones y promociones.
- **[Dirty Data Lab](datasets/02-dirty-data-lab/)**: una tabla de pedidos en CSV y XLSX, generada limpia y sucia con
  el mismo plano y la misma semilla.
- **[Ejemplos de formato](format-samples/)**: 45 ejemplos, 15 formatos × 3 niveles (básico, intermedio, avanzado).
- **[Plano en blanco](templates/blank-blueprint/)**: un punto de partida de tres campos.

Lista completa con formatos, público y filas: **[CATALOG.md](CATALOG.md)**
(para máquinas: [`catalog/datasets.json`](catalog/datasets.json), [`catalog/datasets.csv`](catalog/datasets.csv)).

## ¿Qué es un Plano Ixim?

Un Plano Ixim es el diseño de un dataset: sus tablas o niveles, campos, relaciones, reglas, ruido y semilla, guardado
en un solo archivo `.iximx`. Los datos son el resultado; el plano es cómo volver a obtenerlos. Lee
[¿Qué es un Plano Ixim?](docs/what-is-an-ixim-blueprint.md) (en inglés) y la
[especificación abierta de `.iximx`](docs/iximx-specification.es.md).

## Reproducibilidad

Misma semilla + mismo plano + misma versión exacta de Ixim = los mismos bytes. El `metadata.json` de cada carpeta
anota la versión de Ixim, la semilla, el idioma regional de los datos y el SHA-256 de cada archivo, para que puedas
comprobar lo que generas.

## Cada carpeta contiene

- el plano (`.iximx`) y los datos generados;
- un `README.md` corto (la primera línea lo dice cuando los datos son sucios a propósito);
- `metadata.json`: título, público, dificultad, formatos, tablas y filas, semilla, idioma regional, versión de Ixim,
  detalle de la suciedad y sumas de comprobación.

## Licencias de Ixim

Cada tabla de aquí tiene 2 000 filas o menos. Ixim limita las filas por tabla según la licencia:

| Licencia | Filas por tabla |
|---|---|
| Prueba | hasta 50 000 |
| Gratuita | hasta 2 000 |
| Pro | sin límite |

Detalles: [software.coding5s.com/ixim](https://software.coding5s.com/ixim).

## Todos los datos son ficticios

Nombres, direcciones, correos, teléfonos, empresas e importes son generados. Los correos usan dominios reservados para
ejemplos. Cualquier parecido con personas o negocios reales es coincidencia.

## Licencia y cita

Datasets, planos y documentación: [CC BY 4.0](LICENSE). Puedes usarlos con fines comerciales; da crédito a
**Wilfredo Barrios (Coding5s), Ixim Datasets**. Los datos para citar están en [CITATION.cff](CITATION.cff) (GitHub
muestra el botón «Cite this repository»); el DOI de Zenodo se agregará con la primera versión publicada.

El programa Ixim Studio no es de código abierto; solo la especificación del formato `.iximx` es pública.

## Contribuir

Ideas y reportes son bienvenidos en Issues y Discussions. Por ahora no se aceptan archivos: ver
[CONTRIBUTING.md](CONTRIBUTING.md). Los cambios están en [CHANGELOG.md](CHANGELOG.md).

## Primeros pasos

[Primeros pasos](docs/getting-started.es.md) · [Preguntas frecuentes (en inglés)](docs/faq.md)

---

**Crea tus propios datasets:** [descarga Ixim Studio](https://software.coding5s.com/ixim).
