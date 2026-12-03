# Codes Excel won't destroy

CSV · basic · Ixim Catalog format sample (data in Spanish, `es_MX`).

An online store's operations team exports its orders to CSV and opens them in Excel before importing them. Excel strips the leading zeros from postal codes and order numbers, and the importer receives different codes than the store sent. With this file you test your importer against those cases from day one.

- Leading zeros: padded order numbers (000101) and postal codes that can start with 0.
- UTF-8 with BOM, so Excel opens the file without garbling it.
- Product → quantity and price: every order is believable (a laptop costs 600 to 1500 and is ordered 1 or 2 at a time).

Open `codes-excel-wont-destroy.csv.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
