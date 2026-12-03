# Special characters without surprises

XML · basic · Ixim Catalog format sample (data in Spanish, `es_MX`).

The integrations team receives invoices in XML, and company names bring &, <, accents and quotes that break strict parsers when someone forgets to escape them. This file brings them on purpose and properly escaped, to test that your parser survives them.

- Fictitious company names with &, <, >, quotes and accents, correctly escaped.
- Document type → series: invoice INV, credit note CN, debit note DN.
- A well-formed XML document, ready for your validator.

Open `special-characters-without-surprises.xml.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
