**English** · [Español](getting-started.es.md)

# Getting started

## Use the data as it is

1. Pick a dataset in [CATALOG.md](../CATALOG.md) or in the profile table of the [README](../README.md).
2. Download its folder (or clone the repository). The generated files are in the folder itself or in `data/`.
3. Read its `README.md` first: it tells you the formats, the rows and whether the data is dirty on purpose.
4. Optional: check the files against the SHA-256 values in `metadata.json`.

## Regenerate or change it with Ixim

1. Install Ixim Studio from [software.coding5s.com/ixim](https://software.coding5s.com/ixim).
2. Open the tab of the dataset's format (CSV, SQL, JSON…) and choose **Load blueprint**.
3. Pick the `.iximx` file of the dataset.
4. Press **Generate & Export**. With the same Ixim version recorded in `metadata.json` (`ixim_version`), you get the same bytes.
5. Now change what you need — rows, seed, fields, relations, noise, the data locale — and generate again.
6. Save your version with **Save blueprint**: it is a new `.iximx` you can keep or share.

## Start from scratch

Open [`templates/blank-blueprint/`](../templates/blank-blueprint/) — a CSV blueprint with three fields — and build
from there.

## Learn more

- [What is an Ixim Blueprint?](what-is-an-ixim-blueprint.md)
- [The `.iximx` specification](iximx-specification.md)
- [FAQ](faq.md)
