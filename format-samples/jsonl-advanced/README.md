# Ingestion with broken lines

A single line with truncated JSON stops the ingestion of millions of events, and a schema change halfway through the file breaks the data lake's automatic inference. ⚠ **Contains intentional noise.**

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/jsonl-advanced/ingestion-with-broken-lines.jsonl.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/jsonl-advanced/data/ingestion-with-broken-lines.jsonl)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

## Data preview

First record:

```json
{
  "evento_id": "f789043f-7a00-4220-b7cb-02d4ebd1ea43",
  "usuario_id": 1541,
  "tipo_evento": "buscar",
  "plataforma": "Android",
  "version_app": "android-5.2.3",
  "fecha_hora": "2026-11-22T15:05:18",
  "dispositivo": "Galaxy",
  "sesion_id": "cc6e108e-5a1e-4108-a847-32143ae5b821",
  "producto": null,
  "monto": null,
  "busqueda": "cargador rápido",
  "canal_adquisicion": "orgánico",
  "contexto": {
    "ciudad": "Monterrey",
    "region": "Nuevo León"
  },
  "etiquetas": [
    "recurrente",
    "promocion"
  ],
  "experimento": "variante_a",
  "latencia_ms": 189,
  "exito": true
}
```

## Details

| | |
|---|---|
| Format | JSON Lines |
| Level | Advanced |
| Domain | App events |
| Rows | 1,000 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

A single line with truncated JSON stops the ingestion of millions of events, and a schema change halfway through the file breaks the data lake's automatic inference. The data team needs files with those defects on purpose to test that the pipeline isolates them and keeps going.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Advanced** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 2 |
| Fields | 20 |
| Relations | 8 |
| Messenger pairs | 0 |
| Formulas | 0 |
| Noisy fields and error scenarios | 4 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Structured → JSONL** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
