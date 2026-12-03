# Columns in their place

A legacy system only reads files where each field takes exact positions: a one-character shift moves all the data.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/fixed-width-basic/columns-in-their-place.fixed-width.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/fixed-width-basic/data/columns-in-their-place.txt)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

## Data preview

First 10 rows (fixed-width text):

```text
000001Barbara Gollum                          Femenino Finanzas   05/03/2020         3239.47
000002Felipe Almonte                          MasculinoVentas     04/06/2025         4926.26
000003Zoé Espinoza                            Femenino Sistemas   10/08/2017         2668.27
000004Jesús Villegas                          MasculinoVentas     28/04/2017         4810.01
000005Mateo Barragán                          MasculinoFinanzas   30/12/2018         4110.91
000006Yuridia Luevano                         Femenino Operaciones25/05/2022         1881.95
000007Barbara Montero                         Femenino Finanzas   25/02/2018         3264.53
000008Verónica Borrego                        Femenino Finanzas   06/11/2021         6301.91
000009Eric Orellana                           MasculinoFinanzas   01/03/2021         6742.56
000010Daniel Ávila                            MasculinoOperaciones20/08/2021         2354.75
000011Rafaél Benavídez                        MasculinoOperaciones04/07/2021         3334.78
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
