# A set with dates and missing values

NumPy · advanced · Ixim Catalog format sample (data in Spanish, `es_MX`).

A machine learning team needs a set with dates, missing values and several arrays to test its preprocessing: imputation, scaling and train/test split. Building it by hand with statistical sense takes days.

- Dates as datetime64: tenure in months comes from the signup date, and the first payment is 30 to 60 days later.
- Missing values (NaN) in app usage and satisfaction (3%).
- Auxiliary fields that add structure without being written: plan, region and gender; the region decides the risk level.

Open `a-set-with-dates-and-missing-values.numpy.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
