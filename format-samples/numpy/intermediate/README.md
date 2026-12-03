# Features and label

NumPy · intermediate · Ixim Catalog format sample (data in Spanish, `es_MX`).

To train a classifier you need the features and the churn label, and the label must carry signal: basic-plan customers churn more than premium ones. Random data has no signal and the model learns nothing.

- NPZ file: one array per feature, with the churned label (bool).
- The plan (auxiliary field, not written) decides monthly fee, data limit and churn rate: 30% on Basic, 15% on Standard, 6% on Premium.
- Numbers and booleans only.

Open `features-and-label.numpy.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
