# Samples that make sense

TSV · intermediate · Ixim Catalog format sample (data in Spanish, `es_MX`).

The clinical lab wants to test the results importer with believable samples: each analyte comes with its sample type, a repeated result carries its reason and the result never arrives before the collection. Random data breaks those rules and nobody knows whether the failure is in the system or in the file.

- Analyte → sample type, value and unit: hemoglobin is measured in whole blood; cholesterol, in serum.
- Status → repeat reason: only repeated results carry one.
- Collection → result: the result date is 0 to 3 days after collection.

Open `samples-that-make-sense.tsv.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
