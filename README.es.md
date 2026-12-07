<!-- translation-of: README.md; status: current -->
[English](README.md) · **Español**

# Ixim Datasets

[![DOI](https://zenodo.org/badge/github/1481456125.svg)](https://doi.org/10.5281/zenodo.24915201)

**Ixim — Blueprint-based Synthetic Data Generator**

[**Descarga Ixim Studio →**](https://software.coding5s.com/ixim)

Datasets gratuitos y ficticios hechos con Ixim Studio, cada uno con el **Plano Ixim** (`.iximx`) que lo produjo.
Usa los datos tal como están, o abre el plano en Ixim para cambiar filas, semillas, campos o formatos y generar los
tuyos. Todo es sintético: ninguna persona, empresa ni transacción real.

> **Versión preliminar: Ixim Studio sale el 1 de enero de 2027. Los datasets se regenerarán con la versión pública.**

## [📂 Ver todos los datasets y descargar los planos →](CATALOG.md)

| | Destacados | Plano |
|---|---|---|
| <a href="datasets/01-complete-store/"><img src="datasets/01-complete-store/preview/blueprint.png" width="160" alt="Complete Store"></a> | **[Complete Store](datasets/01-complete-store/)**: 8 tablas relacionadas | [⬇ .iximx (PostgreSQL)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/datasets/01-complete-store/complete-store.sql.iximx) · [⬇ .iximx (SQLite)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/datasets/01-complete-store/complete-store.sqlite.iximx) |
| <a href="datasets/02-dirty-data-lab/dirty/"><img src="datasets/02-dirty-data-lab/dirty/preview/blueprint.png" width="160" alt="Dirty Data Lab"></a> | **[Dirty Data Lab](datasets/02-dirty-data-lab/)**: los mismos pedidos, limpios y sucios | [⬇ .iximx (limpio)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/datasets/02-dirty-data-lab/clean/dirty-data-lab-clean.csv.iximx) · [⬇ .iximx (sucio)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/datasets/02-dirty-data-lab/dirty/dirty-data-lab-dirty.csv.iximx) |
| <a href="templates/blank-blueprint/"><img src="templates/blank-blueprint/preview/blueprint.png" width="160" alt="Blank Blueprint"></a> | **[Plano en blanco](templates/blank-blueprint/)**: un punto de partida de tres campos | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/templates/blank-blueprint/blank-blueprint.csv.iximx) |

## 🔥 Casos extremos

Archivos pequeños, planos extremos: anidación profunda, muchas tablas u hojas, un campo que decide muchos otros y valores que viajan entre niveles con pares de mensajeros. Cada caso está auditado: 0 incoherencias. [Cómo se miden los niveles →](docs/complexity-levels.es.md)

| | Formato | Caso | Por qué es extremo | Nivel | Números clave | Plano |
|---|---|---|---|---|---|---|
| <a href="datasets/01-complete-store/"><img src="datasets/01-complete-store/preview/blueprint.png" width="140" alt="Complete Store"></a> | SQL + SQLite | **[Complete Store](datasets/01-complete-store/)** | 8 tablas relacionadas cuyos totales cuadran en cascada con pares de mensajeros | ![Extreme](https://img.shields.io/badge/level-Extreme-d73a49) | 8 tablas · 28 pares de mensajeros | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/datasets/01-complete-store/complete-store.sql.iximx) |
| <a href="extreme/15-level-nested-document/"><img src="extreme/15-level-nested-document/preview/blueprint.png" width="140" alt="15-level nested document"></a> | JSON | **[15-level nested document](extreme/15-level-nested-document/)** | Una tarifa baja 14 niveles y los totales suben 14 niveles | ![Extreme](https://img.shields.io/badge/level-Extreme-d73a49) | 15 niveles · 57 pares de mensajeros | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/extreme/15-level-nested-document/15-level-nested-document.json.iximx) |
| <a href="extreme/every-field-type/"><img src="extreme/every-field-type/preview/blueprint.png" width="140" alt="Every field type"></a> | CSV | **[Every field type](extreme/every-field-type/)** | Los 20 tipos de campo, 16 relaciones y una cadena de seis fórmulas | ![Extreme](https://img.shields.io/badge/level-Extreme-d73a49) | 20 tipos de campo · 16 relaciones | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/extreme/every-field-type/every-field-type.csv.iximx) |
| <a href="extreme/multi-sheet-workbook/"><img src="extreme/multi-sheet-workbook/preview/blueprint.png" width="140" alt="Multi-sheet workbook"></a> | Excel (XLSX) | **[Multi-sheet workbook](extreme/multi-sheet-workbook/)** | 12 hojas, cada una con sus relaciones y cadenas de fórmulas | ![Extreme](https://img.shields.io/badge/level-Extreme-d73a49) | 12 hojas · 27 relaciones · 21 fórmulas | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/extreme/multi-sheet-workbook/multi-sheet-workbook.xlsx.iximx) |
| <a href="extreme/ml-ready-imbalanced/"><img src="extreme/ml-ready-imbalanced/preview/blueprint.png" width="140" alt="ML-ready imbalanced"></a> | Parquet | **[ML-ready imbalanced](extreme/ml-ready-imbalanced/)** | Una clase rara del 1 % que decide diez variables, más variables derivadas | ![Extreme](https://img.shields.io/badge/level-Extreme-d73a49) | clase rara del 1 % · 15 relaciones · 8 fórmulas | [⬇ .iximx](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/extreme/ml-ready-imbalanced/ml-ready-imbalanced.parquet.iximx) |

## Elige según tu perfil

| Eres… | Empieza por | Por qué |
|---|---|---|
| **QA / pruebas** | [Dirty Data Lab](datasets/02-dirty-data-lab/) · [Ejemplos CSV](CATALOG.md#csv) | duplicados, filas mal formadas o vacías, correos inválidos, a propósito |
| **Ciencia de datos** | [Dirty Data Lab](datasets/02-dirty-data-lab/) · [Parquet](CATALOG.md#parquet) · [NumPy](CATALOG.md#numpy) | una copia limpia y otra sucia de los mismos datos, listas para comparar |
| **Docentes** | [Complete Store](datasets/01-complete-store/) · [Dirty Data Lab](datasets/02-dirty-data-lab/) | un esquema relacional para clases de SQL y un ejercicio de limpieza con su respuesta |
| **Desarrolladores** | [Complete Store](datasets/01-complete-store/) · [JSON](CATALOG.md#json) · [SQL](CATALOG.md#sql) | llaves foráneas que existen, totales que cuadran, documentos anidados |

## Destacados

- **[Complete Store](datasets/01-complete-store/)**: 8 tablas relacionadas (PostgreSQL y SQLite); los totales de los
  pedidos suben desde sus líneas y los impuestos y descuentos bajan desde regiones y promociones.
- **[Dirty Data Lab](datasets/02-dirty-data-lab/)**: una tabla de pedidos en CSV y XLSX, generada limpia y sucia con
  el mismo plano y la misma semilla.
- **[Casos extremos](#-casos-extremos)**: cuatro archivos pequeños con planos extremos: 15 niveles de
  anidación, los 20 tipos de campo, 12 hojas y una clase rara del 1 %.
- **[Ejemplos de formato](CATALOG.md)**: 45 ejemplos, 15 formatos × 3 niveles (básico, intermedio, avanzado).
- **[Plano en blanco](templates/blank-blueprint/)**: un punto de partida de tres campos.

Lista completa con formatos, público y filas: **[CATALOG.md](CATALOG.md)**
(para máquinas: [`catalog/datasets.json`](catalog/datasets.json), [`catalog/datasets.csv`](catalog/datasets.csv)).

## ¿Qué es un Plano Ixim?

Un Plano Ixim es el diseño de un dataset: sus tablas o niveles, campos, relaciones, reglas, ruido y semilla, guardado
en un solo archivo `.iximx`. Los datos son el resultado; el plano es cómo volver a obtenerlos. Lee
[¿Qué es un Plano Ixim?](docs/what-is-an-ixim-blueprint.md) (en inglés) y la
[especificación abierta de `.iximx`](docs/iximx-specification.es.md).

## Conceptos de Ixim

Notas públicas y breves sobre lo que hace Ixim: vocabulario, reglas, comportamiento y ejemplos (CC BY 4.0).

- [Plano Ixim](docs/concepts/ixim-blueprint.es.md): el diseño que produce un dataset, y su ficha.
- [Relaciones de campos](docs/concepts/field-relations.es.md): un campo que decide los valores de otros.
- [Campos mensajeros](docs/concepts/messenger-fields.es.md): valores que viajan entre tablas y niveles.
- [Errores a propósito](docs/concepts/intentional-errors.es.md): ruido, escenarios de error, «limpio primero» y el interruptor.
- [La especificación `.iximx`](docs/iximx-specification.es.md): el formato abierto del archivo del plano.

## Reproducibilidad

Misma semilla + mismo plano + misma versión exacta de Ixim = los mismos bytes. El `metadata.json` de cada carpeta
anota la versión de Ixim, la semilla, el idioma regional de los datos y el SHA-256 de cada archivo, para que puedas
comprobar lo que generas.

## Cada carpeta contiene

- el plano (`.iximx`) y los datos generados (un ZIP cuando son muchos archivos);
- `preview/`: una captura del plano abierto en Ixim (y la primera página, en los PDF);
- un `README.md` corto (la primera línea lo dice cuando los datos son sucios a propósito);
- `card.md`: la ficha del plano exportada desde Ixim (lo que el plano garantiza, su estructura, columnas,
  errores a propósito y usos sugeridos; en inglés);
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
**Wilfredo Barrios (Coding5s), Ixim Datasets**, DOI [10.5281/zenodo.24915201](https://doi.org/10.5281/zenodo.24915201). Los datos para citar están en
[CITATION.cff](CITATION.cff) (GitHub muestra el botón «Cite this repository»). Por ejemplo:

> Barrios, W. (2026). *Ixim Datasets* (Version 0.2.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24915201

El programa Ixim Studio no es de código abierto; solo la especificación del formato `.iximx` es pública.

## Contribuir

Ideas y reportes son bienvenidos en Issues y Discussions. Por ahora no se aceptan archivos: ver
[CONTRIBUTING.md](CONTRIBUTING.md). Los cambios están en [CHANGELOG.md](CHANGELOG.md).

## Primeros pasos

[Primeros pasos](docs/getting-started.es.md) · [Preguntas frecuentes (en inglés)](docs/faq.md)

---

**Crea tus propios datasets:** [descarga Ixim Studio](https://software.coding5s.com/ixim).
