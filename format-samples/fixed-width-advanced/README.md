# Complete bank export

A bank processes payroll batches in a fixed-position format with many fields, and one misplaced column rejects the whole batch.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/fixed-width-advanced/complete-bank-export.fixed-width.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/fixed-width-advanced/data/complete-bank-export.txt)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

## Data preview

First 10 rows (fixed-width text):

```text
000001Zacarías Ferrer                         MasculinoOperaciones         18/05/2017         1132.36Operador de almacén N1                  Activo                    CC9310        Banco Central Cooperativo720859440269  Indefinido          448.26          249.26         1331.36Alvaro Piña                             Sin novedad           
000002Teresa Vélez                            Femenino Finanzas            02/08/2018         2897.09Contador            N3                  Baja  10/11/2026          CC6830        Banco Rural              173149106544  Indefinido          312.89          163.87         3046.11Héctor Urías                            Incluye horas extra   
000003Mateo Lara                              MasculinoFinanzas            05/05/2019         2098.34Contador            N3                  Activo                    CC3119        Banco Rural              588870954720  Indefinido          435.46           24.35         2509.45Mateo Gil                               Sin novedad           
000004Miguel Bueno                            MasculinoSistemas            09/10/2017         3287.15Analista de sistemasN3                  Activo                    CC7531        Banco del Valle          782505236054  Indefinido          460.78          115.31         3632.62José Carlos Rodríguez                   Sin novedad           
000005Mauricio Valenzuela                     MasculinoFinanzas            07/05/2021         1848.29Contador            N3                  Activo                    CC5884        Banco del Valle          603726808782  Indefinido           34.33           55.42         1827.20Zeferino Samaniego                      Pago por transferencia
000006Rufino Fonseca                          MasculinoOperaciones         02/01/2017          983.80Operador de almacén N1                  Activo                    CC6483        Banco Rural              239640568846  Indefinido          217.09          217.75          983.14Sessa Carreón                           Incluye horas extra   
000007Julia Portillo                          Femenino Operaciones         07/01/2024          803.84Operador de almacén N1                  Baja  12/08/2026          CC5239        Banco Central Cooperativo617554258338  Indefinido          344.82          105.82         1042.84Jacobo Trujillo                         Sin novedad           
000008Felipe Valle                            MasculinoOperaciones         16/09/2023         1290.72Operador de almacén N1                  Activo                    CC0221        Banco del Valle          207335725892  Indefinido          399.45           93.81         1596.36Luis Manuel Farías                      Pago por transferencia
000009Alberto Gollum                          MasculinoOperaciones         06/07/2025         6124.94Gerente de área     N4                  Activo                    CC0151        Banco Rural              633493934024  Indefinido          437.88          198.05         6364.77Julia Ochoa                             Sin novedad           
000010Roberto Córdova                         MasculinoVentas              14/06/2023         1851.83Ejecutivo de ventas N2                  Activo                    CC4171        Banco Rural              704413876174  Temporal             39.00           81.05         1809.78Elena Jurado                            Sin novedad           
000011Pedro Quintana                          MasculinoVentas              23/03/2021         2053.53Ejecutivo de ventas N2                  Activo                    CC3092        Banco Rural              692990897115  Temporal            423.26          155.20         2321.59Reina Alcántar                          Sin novedad           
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
