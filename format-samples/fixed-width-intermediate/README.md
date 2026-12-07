# Records that make sense

The payroll system checks that the salary is within its job's range and that there is no termination date if the employee is active.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/fixed-width-intermediate/records-that-make-sense.fixed-width.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/fixed-width-intermediate/data/records-that-make-sense.txt)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

First 10 rows (fixed-width text):

```text
000001Miguel Ángel Soliz                      MasculinoOperaciones         07/07/2019          976.86Operador de almacén N1                  Activo                    CC9998        Banco del Valle          
000002Berta Villaseñor                        Femenino Operaciones         08/07/2019         6536.88Gerente de área     N4                  Activo                    CC5427        Banco Rural              
000003Octavio Ávalos                          MasculinoVentas              22/07/2023         2293.16Ejecutivo de ventas N2                  Activo                    CC7884        Banco del Valle          
000004Lilia Limón                             Femenino Sistemas            02/04/2023         4018.05Analista de sistemasN3                  Activo                    CC1701        Banco del Valle          
000005Lourdes Prieto                          Femenino Operaciones         11/06/2017         1046.05Operador de almacén N1                  Activo                    CC7720        Banco del Valle          
000006Joaquín Collado                         MasculinoSistemas            21/06/2024         3378.67Analista de sistemasN3                  Activo                    CC4116        Banco Rural              
000007Rubén León                              MasculinoVentas              27/11/2024         2481.26Ejecutivo de ventas N2                  Activo                    CC6915        Banco del Valle          
000008Gonzalo Toledo                          MasculinoSistemas            12/01/2021         2800.89Analista de sistemasN3                  Activo                    CC6262        Banco Rural              
000009Homero Ávila                            MasculinoOperaciones         21/01/2019         1278.46Operador de almacén N1                  Activo                    CC4864        Banco Rural              
000010Miguel Candelaria                       MasculinoFinanzas            07/12/2016         2779.22Contador            N3                  Activo                    CC3191        Banco Central Cooperativo
000011Lorenzo Velázquez                       MasculinoVentas              09/05/2023         1467.88Ejecutivo de ventas N2                  Baja  25/02/2026          CC6416        Banco Central Cooperativo
```

## Details

| | |
|---|---|
| Format | Fixed width |
| Level | Intermediate |
| Domain | Banking |
| Rows | 1,000 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

The payroll system checks that the salary is within its job's range and that there is no termination date if the employee is active. With random data the system rejects the whole batch.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Intermediate** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 1 |
| Fields | 12 |
| Relations | 5 |
| Messenger pairs | 0 |
| Formulas | 0 |
| Noisy fields and error scenarios | 0 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Logs → Fixed-Width TXT** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
