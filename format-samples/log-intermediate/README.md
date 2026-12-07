# Web server with requests

Testing a monitoring dashboard needs requests with a believable method, path and status code.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/log-intermediate/web-server-with-requests.log.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/format-samples/log-intermediate/data/web-server-with-requests.log)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Data preview

First 15 lines:

```text
192.0.2.211 - - [24/Nov/2026:00:00:00 +0000] "GET /assets/logo.svg HTTP/1.0" 400 - "https://example.test/" "-"
192.0.2.35 - - [24/Nov/2026:00:01:00 +0000] "GET /products HTTP/1.1" 200 - "https://docs.example.test/guide" "-"
192.0.2.125 - - [24/Nov/2026:00:02:00 +0000] "GET /assets/logo.svg HTTP/2.0" 301 - "-" "-"
198.51.100.74 - - [24/Nov/2026:00:03:00 +0000] "GET /api/v1/items HTTP/1.0" 400 - "-" "-"
198.51.100.206 - - [24/Nov/2026:00:04:00 +0000] "GET /products HTTP/2.0" 200 - "https://example.test/" "IximDemo/1.0"
203.0.113.105 - - [24/Nov/2026:00:05:00 +0000] "GET /search?q=ixim HTTP/1.1" 304 - "https://example.test/" "-"
192.0.2.217 - - [24/Nov/2026:00:06:00 +0000] "GET /assets/logo.svg HTTP/1.0" 429 - "-" "IximDemo/1.0"
203.0.113.176 - - [24/Nov/2026:00:07:00 +0000] "GET /assets/logo.svg HTTP/1.1" 429 - "https://example.test/" "Mozilla/5.0 (Synthetic Data)"
192.0.2.108 - - [24/Nov/2026:00:08:00 +0000] "GET /api/v1/items HTTP/2.0" 429 - "-" "IximDemo/1.0"
192.0.2.115 - - [24/Nov/2026:00:09:00 +0000] "GET /search?q=ixim HTTP/2.0" 201 - "https://example.test/" "-"
203.0.113.119 - - [24/Nov/2026:00:10:00 +0000] "GET / HTTP/1.1" 201 - "-" "-"
203.0.113.219 - - [24/Nov/2026:00:11:00 +0000] "GET /assets/logo.svg HTTP/1.0" 429 - "-" "-"
192.0.2.177 - - [24/Nov/2026:00:12:00 +0000] "GET /api/v1/items HTTP/1.0" 200 - "https://docs.example.test/guide" "-"
192.0.2.73 - - [24/Nov/2026:00:13:00 +0000] "GET /assets/logo.svg HTTP/1.0" 200 - "-" "Mozilla/5.0 (Synthetic Data)"
203.0.113.211 - - [24/Nov/2026:00:14:00 +0000] "GET / HTTP/2.0" 200 - "https://docs.example.test/guide" "-"
```

## Details

| | |
|---|---|
| Format | Log |
| Level | Intermediate |
| Domain | Web server |
| Rows | 1,000 |
| Seed | 2026 |
| Data locale | `es_MX` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

Testing a monitoring dashboard needs requests with a believable method, path and status code. Random logs mix a DELETE on an image or a 204 response with a body.

> Field names and values are in Spanish (es_MX): this is the format library as shipped with Ixim's Catalog.

## Complexity

Counted from the blueprint; level **Intermediate** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 1 |
| Fields | 0 |
| Relations | 0 |
| Messenger pairs | 0 |
| Formulas | 0 |
| Noisy fields and error scenarios | 0 |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Logs → LOG** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)
