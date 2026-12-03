[English](complexity-levels.md) · **Español**

# Niveles de complejidad

Cada dataset de este repositorio tiene un nivel: **Básico**, **Intermedio**, **Avanzado** o **Extremo**. El nivel
habla de lo complejo que es el plano, nunca de cuántas filas tiene. Los casos extremos son pequeños (2,000 filas o
menos por tabla, ningún archivo de más de 5 MB); lo que los hace extremos es su estructura y sus reglas.

## Qué se cuenta

Los números se leen de cada plano `.iximx` con un script, nunca a mano, y se guardan en el `metadata.json` del
dataset, bajo `complexity`.

| Medida | Qué cuenta |
|---|---|
| `tables` | Tablas (SQL, SQLite) u hojas (Excel); 1 en los demás formatos. |
| `levels` | Niveles de anidación de los campos: 1 es una tabla plana; cada lista u objeto con hijos suma uno. |
| `fields` | Todos los campos, contando los hijos y todas las tablas u hojas. |
| `relations` | Relaciones de campos de todo el plano, más las llaves foráneas. |
| `messenger_pairs` | Pares de mensajeros: valores que suben o bajan entre niveles o tablas. |
| `formulas` | Campos calculados con una fórmula. |
| `noisy_fields` | Campos con ruido, más los escenarios de error activos. |

También se usan dos medidas combinadas:

- **estructura** = tablas + niveles − 1 (una tabla plana vale 1; 8 tablas o 15 niveles valen 8 o 15);
- **valores derivados** = pares de mensajeros + fórmulas.

## Los criterios

Un dataset recibe el nivel más alto cuyos criterios cumple por completo.

| Nivel | Relaciones | Campos | Y además |
|---|---|---|---|
| Básico | — | — | — |
| Intermedio | ≥ 3 | ≥ 10 | — |
| Avanzado | ≥ 5 | ≥ 17 | — |
| **Extremo** | **≥ 15** | **≥ 20** | **estructura ≥ 4** o **valores derivados ≥ 6** |

## Los números medidos

| Dataset | Nivel publicado | Tablas / hojas | Niveles | Campos | Relaciones | Pares de mensajeros | Fórmulas | Campos con ruido | Nivel según los números |
|---|---|---|---|---|---|---|---|---|---|
| [Complete Store](../datasets/01-complete-store/) | Extremo | 8 | 1 | 132 | 17 | 28 | 36 | 2 | Extremo |
| [15-level nested document](../extreme/15-level-nested-document/) | Extremo | 1 | 15 | 220 | 16 | 57 | 58 | 0 | Extremo |
| [Every field type](../extreme/every-field-type/) | Extremo | 1 | 1 | 37 | 16 | 0 | 6 | 0 | Extremo |
| [ML-ready imbalanced](../extreme/ml-ready-imbalanced/) | Extremo | 1 | 1 | 27 | 15 | 0 | 8 | 2 | Extremo |
| [Multi-sheet workbook](../extreme/multi-sheet-workbook/) | Extremo | 12 | 1 | 76 | 27 | 0 | 21 | 0 | Extremo |
| [Importer under attack](../format-samples/csv-advanced/) | Avanzado | 1 | 1 | 20 | 10 | 0 | 1 | 5 | Avanzado |
| [Complete bank export](../format-samples/fixed-width-advanced/) | Avanzado | 1 | 1 | 19 | 5 | 0 | 1 | 0 | Avanzado |
| [Customer with orders and lines](../format-samples/json-advanced/) | Avanzado | 1 | 3 | 23 | 7 | 2 | 3 | 4 | Avanzado |
| [Ingestion with broken lines](../format-samples/jsonl-advanced/) | Avanzado | 1 | 2 | 20 | 8 | 0 | 0 | 4 | Avanzado |
| [Incident with a burst of errors](../format-samples/log-advanced/) | Avanzado | 1 | 1 | 0 | 0 | 0 | 0 | 0 | Básico ¹ |
| [A set with dates and missing values](../format-samples/numpy-advanced/) | Avanzado | 1 | 1 | 19 | 6 | 0 | 0 | 0 | Avanzado |
| [A noisy batch to train and clean](../format-samples/parquet-advanced/) | Avanzado | 1 | 1 | 19 | 7 | 0 | 1 | 2 | Avanzado |
| [Batch with cards and pagination](../format-samples/pdf-advanced/) | Avanzado | 1 | 1 | 17 | 7 | 0 | 0 | 0 | Avanzado |
| [Invoice with detail lines and totals](../format-samples/pdf-form-advanced/) | Avanzado | 1 | 2 | 24 | 8 | 2 | 4 | 0 | Avanzado |
| [Schema ready to migrate](../format-samples/sql-advanced/) | Avanzado | 3 | 1 | 24 | 7 | 2 | 3 | 0 | Avanzado |
| [Multi-table database with integrity](../format-samples/sqlite-advanced/) | Avanzado | 3 | 1 | 24 | 7 | 2 | 2 | 0 | Avanzado |
| [Export from a legacy system](../format-samples/tsv-advanced/) | Avanzado | 1 | 1 | 19 | 7 | 0 | 1 | 4 | Avanzado |
| [Two-sheet audit workbook](../format-samples/xlsx-advanced/) | Avanzado | 2 | 1 | 20 | 7 | 0 | 2 | 4 | Avanzado |
| [B2B messages against a schema](../format-samples/xml-advanced/) | Avanzado | 1 | 2 | 23 | 6 | 2 | 4 | 4 | Avanzado |
| [Faulty manifests](../format-samples/yaml-advanced/) | Avanzado | 1 | 2 | 20 | 8 | 0 | 0 | 4 | Avanzado |
| [Dirty Data Lab (clean)](../datasets/02-dirty-data-lab/clean/) | Intermedio | 1 | 1 | 20 | 10 | 0 | 1 | 0 | Avanzado ¹ |
| [Dirty Data Lab (dirty)](../datasets/02-dirty-data-lab/dirty/) | Intermedio | 1 | 1 | 20 | 10 | 0 | 1 | 9 | Avanzado ¹ |
| [Orders that add up](../format-samples/csv-intermediate/) | Intermedio | 1 | 1 | 16 | 9 | 0 | 1 | 0 | Intermedio |
| [Records that make sense](../format-samples/fixed-width-intermediate/) | Intermedio | 1 | 1 | 12 | 5 | 0 | 0 | 0 | Intermedio |
| [Orders with totals](../format-samples/json-intermediate/) | Intermedio | 1 | 2 | 21 | 3 | 3 | 6 | 0 | Intermedio |
| [Events that make sense](../format-samples/jsonl-intermediate/) | Intermedio | 1 | 1 | 12 | 5 | 0 | 0 | 0 | Intermedio |
| [Web server with requests](../format-samples/log-intermediate/) | Intermedio | 1 | 1 | 0 | 0 | 0 | 0 | 0 | Básico ¹ |
| [Features and label](../format-samples/numpy-intermediate/) | Intermedio | 1 | 1 | 11 | 3 | 0 | 0 | 0 | Intermedio |
| [Sales with totals and real nulls](../format-samples/parquet-intermediate/) | Intermedio | 1 | 1 | 12 | 5 | 0 | 1 | 0 | Intermedio |
| [Payment receipt that adds up](../format-samples/pdf-form-intermediate/) | Intermedio | 1 | 1 | 10 | 5 | 0 | 0 | 0 | Intermedio |
| [Transactions that add up](../format-samples/pdf-intermediate/) | Intermedio | 1 | 1 | 11 | 4 | 0 | 0 | 0 | Intermedio |
| [Two tables with a foreign key](../format-samples/sql-intermediate/) | Intermedio | 2 | 1 | 18 | 5 | 1 | 2 | 0 | Avanzado ¹ |
| [Visits that make sense](../format-samples/sqlite-intermediate/) | Intermedio | 2 | 1 | 16 | 5 | 1 | 1 | 0 | Intermedio |
| [Samples that make sense](../format-samples/tsv-intermediate/) | Intermedio | 1 | 1 | 13 | 6 | 0 | 0 | 0 | Intermedio |
| [Quotes that add up](../format-samples/xlsx-intermediate/) | Intermedio | 1 | 1 | 14 | 6 | 0 | 2 | 0 | Intermedio |
| [Invoices that add up](../format-samples/xml-intermediate/) | Intermedio | 1 | 2 | 23 | 6 | 2 | 5 | 0 | Avanzado ¹ |
| [Configuration per environment](../format-samples/yaml-intermediate/) | Intermedio | 1 | 1 | 13 | 7 | 0 | 0 | 0 | Intermedio |
| [Codes Excel won't destroy](../format-samples/csv-basic/) | Básico | 1 | 1 | 7 | 2 | 0 | 0 | 0 | Básico |
| [Columns in their place](../format-samples/fixed-width-basic/) | Básico | 1 | 1 | 6 | 1 | 0 | 0 | 0 | Básico |
| [Customer fixture with stable types](../format-samples/json-basic/) | Básico | 1 | 1 | 6 | 2 | 0 | 0 | 0 | Básico |
| [Events line by line](../format-samples/jsonl-basic/) | Básico | 1 | 1 | 6 | 1 | 0 | 0 | 0 | Básico |
| [Lines with a stable format](../format-samples/log-basic/) | Básico | 1 | 1 | 0 | 0 | 0 | 0 | 0 | Básico |
| [Numeric matrix ready to load](../format-samples/numpy-basic/) | Básico | 1 | 1 | 6 | 0 | 0 | 0 | 0 | Básico |
| [Types that travel intact](../format-samples/parquet-basic/) | Básico | 1 | 1 | 6 | 2 | 0 | 0 | 0 | Básico |
| [Clean, readable table](../format-samples/pdf-basic/) | Básico | 1 | 1 | 6 | 2 | 0 | 0 | 0 | Básico |
| [Certificate with letterhead and signature](../format-samples/pdf-form-basic/) | Básico | 1 | 1 | 6 | 1 | 0 | 0 | 0 | Básico |
| [A script that runs the first time](../format-samples/sql-basic/) | Básico | 1 | 1 | 6 | 2 | 0 | 0 | 0 | Básico |
| [A database ready to open](../format-samples/sqlite-basic/) | Básico | 1 | 1 | 6 | 1 | 0 | 0 | 0 | Básico |
| [Results ready for your pipeline](../format-samples/tsv-basic/) | Básico | 1 | 1 | 6 | 2 | 0 | 0 | 0 | Básico |
| [Sales sheet with real types](../format-samples/xlsx-basic/) | Básico | 1 | 1 | 7 | 2 | 0 | 1 | 0 | Básico |
| [Special characters without surprises](../format-samples/xml-basic/) | Básico | 1 | 1 | 7 | 1 | 0 | 0 | 0 | Básico |
| [Services with clear types](../format-samples/yaml-basic/) | Básico | 1 | 1 | 6 | 1 | 0 | 0 | 0 | Básico |
| [Blank Blueprint](../templates/blank-blueprint/) | Básico | 1 | 1 | 3 | 0 | 0 | 0 | 0 | Básico |

¹ El nivel calculado con los números no coincide con el publicado. Se conserva el publicado: esos ejemplos se
escribieron para un nivel antes de que existieran estos criterios, y los números quedan a la vista para que juzgues
tú. Los ejemplos de logs no tienen modelo de campos, así que siempre miden Básico.
