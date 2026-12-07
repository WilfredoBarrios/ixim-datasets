# Columns in their place

A legacy system only reads files where each field takes exact positions: a one-character shift moves all the data.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/fixed-width-basic/columns-in-their-place.fixed-width.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/fixed-width-basic/data/columns-in-their-place.txt)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

First 10 rows (fixed-width text):

```text
000001Minerva Abreu                           Femenino Operaciones18/07/2017         4145.65
000002Susana Montez                           Femenino Ventas     05/09/2019          914.49
000003Hugo Duarte                             MasculinoOperaciones10/08/2023          830.83
000004Noelia Leiva                            Femenino Operaciones07/05/2019         2954.78
000005María Cristina Guillen                  Femenino Finanzas   29/03/2017         3648.86
000006Amelia Jurado                           Femenino Sistemas   08/09/2018         2771.99
000007María Elena Bañuelos                    Femenino Operaciones12/11/2022         5056.04
000008Agustín Blanco                          MasculinoOperaciones25/05/2018         5928.02
000009Jaime Mireles                           MasculinoVentas     14/07/2024         6959.56
000010Darío Zedillo                           MasculinoSistemas   03/06/2019         6967.14
000011Pamela Sauceda                          Femenino Finanzas   18/09/2018         4828.18
```

## Details

| | |
|---|---|
| Format | Fixed width |
| Level | Basic |
| Domain | Banking |
| Rows | 1,000 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

A legacy system only reads files where each field takes exact positions: a one-character shift moves all the data. This file respects every position, padding and aligning as the system requires.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Basic** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 1 |
| Fields | 6 |
| Relations | 1 |
| Messenger pairs | 0 |
| Formulas | 0 |
| Noisy fields and error scenarios | 0 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Logs → Fixed-Width TXT** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
