> **Contains intentional dirty data:** noise on edad_cliente (nulls, out_of_range 4.0%); noise on puntuacion (nulls 3.0%).
# A noisy batch to train and clean

Parquet · advanced · Ixim Catalog format sample (data in Spanish, `es_MX`).

The data science team trains and validates a cleaning pipeline; it needs a realistic dataset with controlled noise (missing values and outliers) and exact types, not a perfect file. Here the noise is configurable and reproducible.

- Controlled noise with a fixed seed: empty or outlier ages (4%) and empty scores (3%).
- Returned → return reason: only returned sales carry one.
- City → state.

Open `a-noisy-batch-to-train-and-clean.parquet.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
