# Complete bank export

A bank processes payroll batches in a fixed-position format with many fields, and one misplaced column rejects the whole batch.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/fixed-width-advanced/complete-bank-export.fixed-width.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/fixed-width-advanced/data/complete-bank-export.txt)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

First 10 rows (fixed-width text):

```text
000001Rocío Galarza                           Femenino Operaciones         14/08/2017         5511.60Gerente de área     N4                  Activo                    CC4457        Banco Central Cooperativo657241181416  Indefinido          291.62          231.76         5571.46Bernardo Zamora                         Sin novedad           
000002Anabel Marroquín                        Femenino Sistemas            31/03/2023         2989.30Analista de sistemasN3                  Activo                    CC8708        Banco Rural              709303789032  Indefinido          390.60          170.71         3209.19Tomás Prieto                            Sin novedad           
000003Carolina Garica                         Femenino Ventas              12/08/2019         1972.37Ejecutivo de ventas N2                  Baja  13/03/2026          CC1776        Banco del Valle          807232437161  Temporal             73.07          108.74         1936.70Linda Casares                           Sin novedad           
000004Armando Pabón                           MasculinoOperaciones         12/06/2017          866.97Operador de almacén N1                  Activo                    CC4629        Banco Central Cooperativo974303639801  Indefinido          279.21          145.75         1000.43Karla Galarza                           Pago por transferencia
000005Noemí Tovar                             Femenino Operaciones         25/05/2017         1377.28Operador de almacén N1                  Activo                    CC5159        Banco Central Cooperativo380604770017  Indefinido          115.97          271.19         1222.06Tania Solís                             Sin novedad           
000006María Elena Venegas                     Femenino Operaciones         11/08/2021         1293.37Operador de almacén N1                  Activo                    CC3263        Banco Central Cooperativo345682568582  Indefinido           76.02          141.92         1227.47Eloisa Velázquez                        Sin novedad           
000007Virginia Solano                         Femenino Ventas              05/08/2019         1867.77Ejecutivo de ventas N2                  Activo                    CC5938        Banco del Valle          452241625028  Indefinido          240.74           87.56         2020.95Samuel Duarte                           Sin novedad           
000008Irene Gómez                             Femenino Ventas              20/10/2022         1905.19Ejecutivo de ventas N2                  Baja  08/06/2026          CC5726        Banco Rural              236713207173  Temporal            439.57           63.93         2280.83Wendolin Iglesias                       Incluye horas extra   
000009Teresa Marín                            Femenino Sistemas            23/08/2017         3981.55Analista de sistemasN3                  Baja  22/06/2026          CC5293        Banco Central Cooperativo445365667201  Temporal            327.23          130.94         4177.84Florencia Regalado                      Sin novedad           
000010Zeferino Godoy                          MasculinoVentas              22/10/2022         1336.33Ejecutivo de ventas N2                  Baja  28/12/2025          CC8547        Banco Central Cooperativo946439601338  Indefinido          256.32          269.44         1323.21Paola Bermúdez                          Pago por transferencia
000011Lourdes Piña                            Femenino Operaciones         25/09/2017          871.54Operador de almacén N1                  Activo                    CC4446        Banco Central Cooperativo591030358481  Temporal            430.70           57.82         1244.42Guillermina Loya                        Sin novedad           
```

## Details

| | |
|---|---|
| Format | Fixed width |
| Level | Advanced |
| Domain | Banking |
| Rows | 1,000 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

A bank processes payroll batches in a fixed-position format with many fields, and one misplaced column rejects the whole batch. The team wants to test its load with a consistent batch that has the format's quirks.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Advanced** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 1 |
| Fields | 19 |
| Relations | 5 |
| Messenger pairs | 0 |
| Formulas | 1 |
| Noisy fields and error scenarios | 0 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Logs → Fixed-Width TXT** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
