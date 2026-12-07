# Export from a legacy system

The lab system exports TSV with broken rows, the odd repeated sample and missing barcodes. ⚠ **Contains intentional noise.**

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/tsv-advanced/export-from-a-legacy-system.tsv.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/tsv-advanced/data/export-from-a-legacy-system.tsv)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

First 10 rows:

| muestra_id | fecha_toma | paciente | edad | analito | tipo_muestra | valor | unidad | estado | motivo_repeticion | fecha_resultado | laboratorio | codigo_barras | sede | responsable | observaciones | ref_max | fuera_de_rango |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| M-000001 | 2026-01-08 | Hugo Dávila | 37 | Hemoglobina | Sangre total | 15.00 | g/dL | Validado |  | 2026-01-08 | Norte | LAB13579802 | Mérida | Cristina Guajardo | Muestra urgente | 17.50 | false |
| M-000002 | 2026-02-08 | Luis Miguel Sosa | 47 | Glucosa | Plasma | 79.49 | mg/dL | Repetido | Muestra hemolizada | 2026-02-09 | Central | LAB68593488 | Querétaro | Ana Luisa Mejía |  | 99.00 | false |
| M-000003 | 2026-08-08 | Pilar Urías | 41 | Colesterol | Suero | 160.48 | mg/dL | Validado |  | 2026-08-10 | Central | LAB65911321 | Guadalajara | Camila Ríos | Muestra urgente | 200.00 | false |
| M-000004 | 2026-10-09 | Daniela Solorio | 26 | Glucosa | Plasma | 108.35 | mg/dL | Validado |  | 2026-10-10 | Central | LAB18990924 | Ciudad de México | Francisco Javier Alfaro | Toma a domicilio | 99.00 | true |
| M-000005 | 2026-04-17 | Abel Longoria | 17 | Hemoglobina | Sangre total | 15.61 | g/dL | Validado |  | 2026-04-19 | Central | LAB56787492 | Mérida | Manuel Ordóñez | Muestra urgente | 17.50 | false |
| M-000006 | 2026-04-25 | Araceli Terrazas | 3 | Glucosa | Plasma | 77.07 | mg/dL | Validado |  | 2026-04-25 | Norte | LAB37981782 | Guadalajara | Jacobo Molina |  | 99.00 | false |
| M-000007 | 2026-10-22 | Delia Barrios | 22 | Glucosa | Plasma | 117.44 | mg/dL | Validado |  | 2026-10-25 | Central | LAB89114857 | Querétaro | Patricia Herrera | Control de seguimiento | 99.00 | true |
| M-000008 | 2026-05-08 | José Abreu | 64 | Hemoglobina | Sangre total | 11.12 | g/dL | Validado |  | 2026-05-08 | Central | LAB17637537 | Mérida | Miriam Medrano |  | 17.50 | false |
| M-000009 | 2026-06-17 | Gerardo Mares | 62 | Hemoglobina | Sangre total | 13.26 | g/dL | Validado |  | 2026-06-17 | Central | LAB02630934 | Ciudad de México | Natalia Gallegos | Paciente en ayunas | 17.50 | false |
| M-000010 | 2026-08-16 | Ana Luisa Luevano | 40 | Colesterol | Suero | 217.54 | mg/dL | Validado |  | 2026-08-16 | Central | LAB47029011 | Mérida | Oswaldo Luevano | Toma a domicilio | 200.00 | true |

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
