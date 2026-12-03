# Records that make sense

The payroll system checks that the salary is within its job's range and that there is no termination date if the employee is active.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/fixed-width-intermediate/records-that-make-sense.fixed-width.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/fixed-width-intermediate/data/records-that-make-sense.txt)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

## Data preview

First 10 rows (fixed-width text):

```text
000001Felix Báez                              MasculinoFinanzas            16/10/2022         3158.40Contador            N3                  Baja  24/07/2026          CC5966        Banco Central Cooperativo
000002Lourdes Ozuna                           Femenino Operaciones         14/02/2022          925.91Operador de almacén N1                  Activo                    CC8240        Banco del Valle          
000003Josefina Saldaña                        Femenino Operaciones         18/02/2017         1208.16Operador de almacén N1                  Activo                    CC4779        Banco Central Cooperativo
000004Sandra Olivares                         Femenino Operaciones         12/10/2024         5085.27Gerente de área     N4                  Activo                    CC0190        Banco Central Cooperativo
000005Luis Sanches                            MasculinoFinanzas            27/11/2019         2361.56Contador            N3                  Activo                    CC6037        Banco Rural              
000006Linda Abreu                             Femenino Ventas              14/07/2021         2423.87Ejecutivo de ventas N2                  Activo                    CC1998        Banco del Valle          
000007Óscar Espino                            MasculinoOperaciones         15/12/2019         1090.48Operador de almacén N1                  Activo                    CC8057        Banco del Valle          
000008Trinidad Gaytán                         Femenino Ventas              02/11/2019         1788.26Ejecutivo de ventas N2                  Activo                    CC8546        Banco Rural              
000009Abigail Urrutia                         Femenino Sistemas            12/01/2018         2611.91Analista de sistemasN3                  Activo                    CC7312        Banco Central Cooperativo
000010Rocío Narváez                           Femenino Finanzas            29/12/2016         2122.13Contador            N3                  Activo                    CC5982        Banco del Valle          
000011Yeni Mares                              Femenino Operaciones         03/05/2020         1144.37Operador de almacén N1                  Activo                    CC7688        Banco del Valle          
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
