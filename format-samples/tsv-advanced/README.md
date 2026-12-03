# Export from a legacy system

The lab system exports TSV with broken rows, the odd repeated sample and missing barcodes. ⚠ **Contains intentional noise.**

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/tsv-advanced/export-from-a-legacy-system.tsv.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/tsv-advanced/data/export-from-a-legacy-system.tsv)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

## Data preview

First 10 rows:

| muestra_id | fecha_toma | paciente | edad | analito | tipo_muestra | valor | unidad | estado | motivo_repeticion | fecha_resultado | laboratorio | codigo_barras | sede | responsable | observaciones | ref_max | fuera_de_rango |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| M-000001 | 2026-07-02 | Frida Fierro | 6 | Colesterol | Suero | 150.91 | mg/dL | Validado |  | 2026-07-05 | Central | LAB52576617 | Ciudad de México | Jonás Tejeda | Toma a domicilio | 200.00 | false |
| M-000002 | 2026-01-30 | Germán Luna | 37 | Glucosa | Plasma | 125.53 | mg/dL | Validado |  | 2026-01-30 | Central | LAB80503483 | Puebla | Yolanda Madera | Toma en consulta externa | 99.00 | true |
| M-000003 | 2026-04-28 | Esperanza Carrillo | 81 | Glucosa | Plasma | 95.13 | mg/dL | Validado |  | 2026-04-29 | Norte | LAB20820687 | Puebla | Renato Saiz | Paciente en ayunas | 99.00 | false |
| M-000004 | 2026-10-29 | Zeferino Valdivia | 19 | Hemoglobina | Sangre total | 13.25 | g/dL | Validado |  | 2026-10-30 | Sur | LAB58657054 | Querétaro | Serafín Sierra | Toma a domicilio | 17.50 | false |
| M-000005 | 2026-02-04 | Frida Alcántar | 57 | Colesterol | Suero | 172.89 | mg/dL | Validado |  | 2026-02-06 | Central | LAB03201133 | Querétaro | Rufino Sánchez | Paciente en ayunas | 200.00 | false |
| M-000006 | 2026-05-11 | María Razo | 11 | Glucosa | Plasma | 74.67 | mg/dL | Repetido | Muestra hemolizada | 2026-05-11 | Central | LAB30042214 | Monterrey | Luisa Cantú | Toma a domicilio | 99.00 | false |
| M-000007 | 2026-03-08 | Zacarías Puente | 79 | Hemoglobina | Sangre total | 11.42 | g/dL | Validado |  | 2026-03-10 | Norte | LAB66711900 | Mérida | Irma Fajardo | Control de seguimiento | 17.50 | false |
| M-000008 | 2026-02-19 | Estefanía Ramírez | 14 | Glucosa | Plasma | 113.47 | mg/dL | Validado |  | 2026-02-20 | Central | LAB83677836 | Puebla | Darío Ríos |  | 99.00 | true |
| M-000009 | 2026-01-28 | Ariadna Guzmán | 90 | Colesterol | Suero | 197.34 | mg/dL | Validado |  | 2026-01-29 | Sur | LAB41683453 | Ciudad de México | Citlali Olmos |  | 200.00 | false |
| M-000010 | 2026-02-21 | Fernando Rendón | 94 | Glucosa | Plasma | 79.35 | mg/dL | Repetido | Volumen insuficiente | 2026-02-21 | Central | LAB32881037 | Puebla | Samuel Rivero | Control de seguimiento | 99.00 | false |

## Details

| | |
|---|---|
| Format | TSV |
| Level | Advanced |
| Domain | Clinical lab |
| Rows | 1,000 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

The lab system exports TSV with broken rows, the odd repeated sample and missing barcodes. Your ETL has to survive all of it without losing a single sample. This dataset reproduces those defects at the proportions you control, on results that are otherwise consistent.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Advanced** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 1 |
| Fields | 19 |
| Relations | 7 |
| Messenger pairs | 0 |
| Formulas | 1 |
| Noisy fields and error scenarios | 4 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Tabular → TSV** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
