> Public copy of the current `.iximx` specification (CC BY 4.0). The JSON schemas and conformance files it mentions (`esquemas/`, `conformidad/`) will be published alongside it in a later release.

# The `.iximx` format specification · version 1.0

| | |
|---|---|
| Specification version | 1.0 (publishable draft) |
| Date | 27 November 2026 |
| Author | Wil Barrios — Coding5s |
| Canonical URL | https://software.coding5s.com/ixim |
| License of this document and its schemas | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Spanish version | `ESPECIFICACION.es.md` (same content, versioned together) |

Field names, file names and error codes are in Spanish in both versions: they are part of the format.

## 1. Purpose

An `.iximx` file stores an **Ixim Blueprint**: the design that decides which data is generated (tables or levels, fields, relations, messengers, formulas, noise, scenarios, catalogs, seed, records and regional language).

An `.iximx` file is the **Ixim Studio project file**. A single file holds everything needed to repeat a synthetic-data generation: the output-format configuration, the country catalogs it uses, the page layout and its images (PDF Form), and an optional card with documentation.

On the outside it is a ZIP container. Inside, the structured data is JSON with published schemas, so any program can read, compare and validate it.

This specification describes the container and its files. It does **not** describe how Ixim Studio generates data: the content of each format's configuration is documented as the application defines it (§7.2).

## 2. Normative language

**MUST** and **MUST NOT** mark mandatory requirements; **SHOULD** marks a strong recommendation; **MAY** marks something optional (in the sense of RFC 2119).

- **Writer:** the program that creates an `.iximx`.
- **Reader:** the program that opens it.

## 3. Name, extension and MIME type

- The extension **MUST** be `.iximx`, case-insensitive.
- The name **SHOULD** be `<name>.<segment>.iximx` (for example `sales.csv.iximx` or `invoice.pdf-form.iximx`), with the segment from the "Recommended name" column in §14 (hyphenated: `pdf-form`, `fixed-width`). The aliases in §14 (for example `pdf_form`) are also accepted.
- **The real type is the one in the manifest, not the name.** If the segment before `.iximx` is a known type or alias (§14) that differs from `manifiesto.tipo`, the reader **MUST** warn (`tipo_nombre`) and **MUST** use the manifest's type.
- The MIME type is `application/vnd.coding5s.iximx+zip`.

## 4. Container

### 4.1 ZIP

1. The file **MUST** be a ZIP (PKWARE APPNOTE), neither encrypted nor split.
2. Each entry **MUST** use method 0 (stored) or 8 (Deflate).
3. The **first** entry **MUST** be named `mimetype`, **MUST** be stored without compression, and its content **MUST** be exactly the ASCII bytes `application/vnd.coding5s.iximx+zip`, with no line break.
4. Internal paths use `/` as the separator and are UTF-8 encoded. No entry **MUST** be a symbolic link.
5. A writer **MUST NOT** write folder entries. A reader **MAY** accept empty folder entries for the folders in §4.2 and ignores them.

### 4.2 Structure

```
my_project.csv.iximx
├─ mimetype                 required, first entry, stored
├─ manifiesto.json          required (§6)
├─ config.json              required (§7)
├─ layout.json              required only for the pdf_form type (§8)
├─ catalogos/<id>.json      catalogs used by the configuration (§9)
├─ ficha/ficha.json         project metadata (§10)
├─ ficha/LEEME.md           free documentation in Markdown (§10)
├─ ficha/coherencia.json    declared coherence rules, free JSON (§10)
├─ ficha/resumen.json       copy of the blueprint card, with its fingerprint (§10; revision 4)
├─ imagenes/<name>          layout images, PNG or JPEG (§11)
├─ vista_previa/<name>      screenshots, PNG or JPEG (§11)
├─ extensiones/<name>       files from future minor versions (§11)
└─ firma/                   RESERVED for a future signature (§11)
```

These are the **only** allowed paths:

- **Fixed files:** `mimetype`, `manifiesto.json`, `config.json`, `layout.json` (only `pdf_form`), `ficha/ficha.json`, `ficha/LEEME.md`, `ficha/coherencia.json` and `ficha/resumen.json`.
- **Folders, one level deep:**
  - `catalogos/<id>.json`, where `<id>` matches `^[a-z0-9][a-z0-9_-]{0,63}$`.
  - `imagenes/`, `vista_previa/` and `extensiones/`: the file name matches `^[a-z0-9][a-z0-9_.-]{0,63}$`, lowercase.
  - `firma/`: the same, with a `.json` or `.sig` extension.
- **Allowed extensions:** `.json`, `.md`, `.png`, `.jpg` and `.jpeg`, depending on the folder (`imagenes/` and `vista_previa/`: images only; `extensiones/`: all five).

Any other path **MUST** be rejected (`ruta_no_permitida`). Executables and office documents (`.exe`, `.dll`, `.bat`, `.ps1`, `.js`, `.py`, `.xlsx`, `.docx`, `.zip`…) **MUST** be rejected (`tipo_archivo`).

### 4.3 Order and deterministic writing

A writer **MUST** write the entries in this order:

1. `mimetype`, `manifiesto.json`, `config.json` and `layout.json`;
2. `catalogos/`, sorted by name;
3. `ficha/ficha.json`, `ficha/LEEME.md`, `ficha/coherencia.json` and `ficha/resumen.json`;
4. `imagenes/`, `vista_previa/` and `extensiones/`, each sorted by name (bytewise).

A writer **SHOULD** write deterministically: the same project gives the same bytes. The reference implementation:

- uses for every entry the date 2026-01-05 00:00:00, `create_system = 3`, permissions `0644` and Deflate level 9;
- serializes JSON as in §5;
- writes a temporary file in the same folder and renames it over the target (atomic save).

Compression may vary between Deflate libraries. That is why **integrity is checked on the uncompressed content**, never on the ZIP bytes.

### ZIP comment and entry date

Both are **informative**: the reference implementation writes a fixed ZIP comment (UTF-8) and the same date on every entry. Readers **MUST** ignore them: a different or missing comment, or another date, is never an error or a warning.

## 5. JSON

Every `.json` file:

- **MUST** be UTF-8 without a BOM and a single JSON value (RFC 8259);
- **MUST NOT** contain repeated keys in one object, `NaN`, `Infinity` or `-Infinity`, or more than 64 levels of nesting.

The reference implementation writes:

- **in general:** 2-space indentation, LF line endings, a final line break, non-ASCII characters unescaped and keys in the order it receives them;
- **catalogs:** each element of the row lists on a single line.

The key order of the format's own files is fixed:

| File | Key order |
|---|---|
| Manifest | `formato_iximx`, `tipo`, `generador`, `app_version`, `creado`, `id`, `idioma`, `autor`, `url`, `archivos`, `hash_conjunto` |
| `config.json` | `tipo`, `catalogo_ref`, `trabajo` |
| Card | `titulo`, `descripcion`, `escenario`, `autor`, `licencia`, `etiquetas`, `url`, `fecha`, `datos_ficticios` |
| Catalog | `tipo`, `version_esquema`, `id`, `hash`, `metadatos`, `ubicaciones`, `nombres`, `apellidos` |

In all of them, unknown keys come afterwards, in alphabetical order. The format configuration (`trabajo`) and `layout.json` keep the order in which the application wrote them.

## 6. `manifiesto.json`

Schema: `esquemas/manifiesto.schema.json`.

| Field | Type | Required | Content |
|---|---|---|---|
| `formato_iximx` | `major.minor` text | yes | Version of this specification: `"1.0"`. |
| `tipo` | text | yes | One of the types in §14. |
| `generador` | text | yes | Program that wrote the file (for example `"Ixim Studio 2027"`). |
| `app_version` | text | yes | Version of that program (for example `"2027.1.0"`). |
| `creado` | text | yes | Project creation date and time, UTC: `YYYY-MM-DDThh:mm:ssZ`. Kept when saving again. |
| `id` | text | yes | Lowercase UUID that identifies the project. Kept when saving again. |
| `idioma` | text | no | Language of the project's texts (`es`, `en`, `pt`, `es-GT`…). |
| `autor` | text | yes | Origin of the format: `"Wil Barrios — Coding5s"`. |
| `url` | text | yes | `"https://software.coding5s.com/ixim"`. |
| `archivos` | list | yes | One `{"ruta", "tamano", "hash"}` entry for each internal file, except `mimetype`, `manifiesto.json` and `firma/`. `tamano` is the uncompressed size in bytes and `hash` is `"sha256:<64 lowercase hex>"`. |
| `hash_conjunto` | text | yes | `"sha256:<hex>"` of the UTF-8 concatenation of the lines `"<hash> <tamano> <ruta>\n"` of `archivos`, sorted by `ruta` (bytewise). |

- `autor` and `url` declare **provenance, not proven authorship**: v1 carries no signature (§11).
- Unknown fields **MUST** be kept when saving again.

**Integrity.** The reader **MUST** check all of this:

1. Every listed file exists (`archivo_faltante`).
2. Every present file is listed (`archivo_no_declarado`).
3. `tamano` and `hash` match the uncompressed content (`hash_archivo`).
4. `hash_conjunto` matches `archivos` (`hash_conjunto`).

When a file does not match:

- in `config.json`, `layout.json`, `catalogos/` and `imagenes/`, it is an **error** and the project **MUST NOT** be loaded;
- in `ficha/`, `vista_previa/` and `extensiones/`, it is a **warning** (`archivo_descartado`): that file is discarded and the rest opens.

The hash proves integrity, not authorship.

## 7. `config.json`

Schema: `esquemas/config.schema.json`.

```json
{
  "tipo": "csv",
  "catalogo_ref": [
    {"id": "pais_gt", "tipo": "catalogo_pais", "iso": "GT", "version_catalogo": "0.2",
     "version_esquema": 1, "hash": "sha256:…"}
  ],
  "trabajo": { … }
}
```

### 7.1 The envelope

- `tipo` **MUST** equal `manifiesto.tipo` (`config_tipo`).
- `catalogo_ref` lists the catalogs used by the job, at most 16. Each reference has `id`, `tipo` and `hash`, and country catalogs also have `iso`, `version_catalogo` and `version_esquema`.
  - **A project that uses a catalog always carries it in full.** Every reference **MUST** have its `catalogos/<id>.json` file and its `hash` **MUST** match (`catalogo_ref`). A writer **MUST NOT** produce an `.iximx` with a reference without its file, and a reader **MUST** reject it (`catalogo_faltante`).
  - If a writer cannot include in full a catalog the job uses (it does not have it, or its content does not match the reference's hash), it **MUST NOT** save (`catalogo_no_disponible`). Ixim Studio then asks to import it again in Settings → Country catalogs.
- Unknown keys are kept.
- **`errores_a_proposito`** (optional, boolean; revision 3). The blueprint's general "Intentional errors" switch.
  - `false`: the blueprint generates its perfect dataset. No field noise and no error scenario is applied, in any sheet, table or level, neither in the preview nor on export. Each noise and scenario keeps its settings in `trabajo` as they are.
  - Absent or `true`: as always (they are applied). A writer **SHOULD** write the key only when it is `false`, so existing projects do not change by a single byte.
  - The dataset with `false` **MUST** be byte-for-byte identical to that of the same `trabajo` with every noise (`noise_enabled`) and every scenario turned off by hand ("clean first").
  - It lives in `config.json`, not inside `trabajo`: it changes neither the job version (5 or 6) nor `formato_iximx` (1.0). An older reader keeps it as an unknown key and generates with errors on.

### 7.2 The job (`trabajo`)

`trabajo` is the format configuration **exactly as Ixim Studio writes it today**. This specification does not redefine it.

For every type except `pdf_form`, it is an object with these keys:

- `app`: `"ixim"` or `"xlsflow"`;
- `version`: 5, or 1 for `log`; 6 for a `json` job with messenger fields (key `messengers` in `config`, see `docs/mensajeros/Definicion_Campos_Mensajeros_v0.4.md` §11). A job without messengers stays at 5;
- `format`: the configuration identifier (`csv`…; for `numpy`, `"npy"` or `"npz"`);
- `job_name`;
- `saved_at`;
- `config`.

For `pdf_form`, it is the configuration of the PDF Form tab: `job_name`, `settings`, `fields`, `pdf_form_options`, `error_scenarios`, `csv_references` and `field_relations`.

An **informative** schema is published for each type (`esquemas/trabajo.<tipo>.schema.json`). It fixes the envelope and the top-level keys of `config`. Full validation of each field is the application's.

- **Country catalogs inside the job.** A City, Region, Postal code or Name field that uses a country catalog carries `type_options.catalog = {"iso", "version_catalogo", "hash", "version_esquema"}`. That reference **MUST** have its entry in `catalogo_ref` with the same `iso` and `hash`.
- **The seed** (`settings.seed`, or `seed` for `sql` and `sqlite`), together with the application version, makes the generation reproducible.
- **`saved_at` when saving again.** If the target file already holds the same `trabajo` except for `saved_at`, a writer **SHOULD** keep the original `saved_at` (and with it the same bytes); if anything changed, it updates it. The manifest's `id` and `creado` are always kept when saving the same project again.
- **Automatic card.** Ixim Studio always writes `ficha/ficha.json` with `titulo` = the job name, `autor` and `url` from the provenance and `datos_ficticios: true`, unless the user fills it in under "File properties".

## 8. `layout.json` (only `pdf_form`)

- It is the PDF Form page layout, as the application writes it: `version`, `pages`, `images`, `calculos` and `pie_sintetico`.
- Each layout image is named in `layout.images[<id>].archivo = "imagenes/<id>.<png|jpg>"` and **MUST** exist in `imagenes/`.
- For any other type, `layout.json` **MUST NOT** be present (`ruta_no_permitida`). For `pdf_form` it is required (`layout_falta`).

## 9. Catalogs

### 9.1 Canonical form of a country catalog

Schema: `esquemas/catalogo_pais.schema.json`. File: `catalogos/pais_<lowercase iso>.json`.

```json
{
  "tipo": "catalogo_pais",
  "version_esquema": 1,
  "id": "pais_zz",
  "hash": "sha256:…",
  "metadatos": {"iso": "ZZ", "nombre_pais": "País de Prueba", "idioma": "es", "version_catalogo": "1.0",
                "version_esquema": 1, "fuente_ubicaciones": "Propia", "licencia_ubicaciones": "CC BY 4.0",
                "atribucion_ubicaciones": "", "fuente_nombres": "Propia", "licencia_nombres": "CC BY 4.0",
                "atribucion_nombres": "", "formato_cp": ""},
  "ubicaciones": [
    {"region": "Región Norte", "ciudad": "Villa Ejemplo", "codigo_postal": "01001", "peso": 3}
  ],
  "nombres": [
    {"nombre": "Ana", "genero": "F", "peso": 1}
  ],
  "apellidos": [
    {"apellido": "Prueba", "peso": 1}
  ]
}
```

**Fields and values**
- `metadatos` are the key/value pairs of the template's `Metadatos` sheet:
  - required: `iso`, `nombre_pais`, `idioma`, `version_catalogo`, `version_esquema`, `fuente_*`, `licencia_*` and `atribucion_*`;
  - optional: `formato_cp` and `notas`.
- The template's `LEEME` sheet is **not** embedded.
- Each row of `ubicaciones` has `region`, `ciudad`, `codigo_postal` and `peso`; each row of `nombres`, `nombre`, `genero` and `peso`; each row of `apellidos`, `apellido` and `peso`. No row carries other keys.
- `codigo_postal` **MUST** be text: leading zeros are kept (`"01001"`).
- `peso` is an integer ≥ 1. A reader **MUST** accept `null` as 1.
- `genero` is `M`, `F` or `X`.

**Limits**
- Each text has at most 200 characters.
- Each list has at most 200,000 rows.

**Normalization**
- Texts **SHOULD** be normalized: Unicode NFC, whitespace (including NBSP) collapsed to one space and trimmed.
- Rows **SHOULD** be unique (case-insensitive) and stay in their order.

### 9.2 Catalog hash

`hash` is computed **on the normalized content, never on the bytes of an XLSX**:

```
content = {"esquema": 1, "iso": <metadatos.iso>, "formato_cp": <metadatos.formato_cp or "">,
           "ubicaciones": [[region, ciudad, codigo_postal, peso], …],
           "nombres": [[nombre, genero, peso], …],
           "apellidos": [[apellido, peso], …]}
hash = "sha256:" + hex(SHA-256(UTF-8(compact JSON of content, in that key order,
                                     separators "," and ":", non-ASCII characters unescaped)))
```

Rows go in normalized, without duplicates and in their order. Source, license, attribution, notes and `version_catalogo` are **not** part of the hash, but the file's SHA-256 in the manifest covers them.

This is the same hash Ixim Studio uses to recognize an installed catalog. That is why the same content gives the same hash, whichever XLSX it came from.

### 9.3 On opening

1. The reader **MUST** validate the catalog against its schema. Ixim Studio also runs it through **the same validation it uses when importing the XLSX template** (the public function `core.catalog.reader.read_rows`, which takes the sheets as rows). Problems are reported with sheet, row and column, where the row is the position in the list plus 2, as in the sheet.
2. If the computed `hash` differs from the declared one: `catalogo_hash`.
3. If `version_esquema` is newer than the known one: `catalogo_invalido`.
4. When saving, Ixim Studio builds the JSON from the installed catalog (or the one included in an open project), runs it again through the import validation and checks that it has **the same rows** (how many and which) and the same `hash` as the source; if anything differs, it does not save.
5. If an **installed** catalog has the same `iso` and `hash`, the installed one is used. If it differs or is missing, the **embedded one is used for that project only**: the reader **MUST NOT** install it or overwrite the user's catalog unless the user asks.
6. A catalog with an unknown `tipo` is warned about (`catalogo_tipo`), kept, and not used.

## 10. Card (`ficha/`)

- `ficha/ficha.json` (schema `esquemas/ficha.schema.json`) has:
  - `titulo`, required, 1 to 200 characters;
  - optional: `descripcion`, `escenario`, `autor`, `licencia`, `etiquetas` (at most 50, 60 characters each), `url`, `fecha` (`YYYY-MM-DD`) and `datos_ficticios` (boolean).

  Unknown keys **MUST** be kept. A card that does not match its schema is warned about (`ficha_invalida`) and not used: it does not prevent opening the project.
- `ficha/LEEME.md` is UTF-8 Markdown with no NUL characters, at most 1 MiB.
- `ficha/coherencia.json` is free JSON that declares coherence rules. v1 gives it no meaning.
- `ficha/resumen.json` (optional; revision 4) is the copy of the **blueprint card** that the writer computes on save: what is deduced from the blueprint, as codes and numbers, with no interface texts.
  - `version` (integer, 1 today) and `huella`: `sha256:` followed by the hexadecimal SHA-256 of the blueprint as saved (format and configuration, without the blueprint name or the author notes).
  - `formato`, `numeros` (units, rows, columns, foreign keys, relations and messenger pairs), `unidades` (name, kind, rows and columns of each table, sheet or level), `errores` (the switch, the scenarios and the noisy fields with their %), `reglas`, `usos` and `advertencias` (codes).
  - It is a copy: it is recomputed on save and **never** overrides the blueprint. On open, a reader that knows it **MAY** compare its `huella` with the blueprint's and warn that the copy is out of date (it is updated on the next save). A reader that does not know it **MUST** ignore it; if it is not a JSON object, it is ignored.
  - The author notes of the blueprint card are saved in `ficha/ficha.json` → `descripcion`.

## 11. Images, previews, extensions and signature

- **`imagenes/`:** PNG (starts with `89 50 4E 47 0D 0A 1A 0A`) or JPEG (starts with `FF D8 FF`), at most 10 MiB each. The content **MUST** match the extension.
- **`vista_previa/`:** the same rules as `imagenes/`. These are optional screenshots.
- **`extensiones/`:** JSON, Markdown, PNG or JPEG files added by a future **minor** version. A reader of an earlier version **MUST** keep them as they are when saving again and **MUST NOT** interpret them.
- **`firma/`, reserved.**
  - v1 does not write it.
  - A v1 reader **MAY** find `.json` or `.sig` files of at most 1 MiB. It **MUST** ignore them without interpreting them and **MAY** report it (`firma_ignorada`).
  - `firma/` is not part of `archivos` or `hash_conjunto`, and it is not kept when saving again, because a signature stops being valid when the content changes.
  - A future version will define a provenance signature here without breaking v1 files.

## 12. Safe reading and limits

A reader **MUST NEVER** execute content from the file and **MUST** reject:

- paths with `..`, `.` or empty segments, absolute paths, paths with `\`, `:`, control characters, trailing spaces or dots in a segment, or not normalized to NFC (`ruta_insegura`);
- repeated entries, case-insensitive (`entrada_duplicada`);
- symbolic links (`enlace`);
- encrypted entries (`zip_cifrado`) and compression methods other than 0 and 8 (`compresion`);
- disallowed types, or content that does not match the extension (`tipo_archivo`).

**v1 limits** (to protect against "ZIP bombs"):

| Limit | Value |
|---|---|
| `.iximx` file on disk | 96 MiB |
| Number of entries | 256 |
| Total uncompressed | 256 MiB |
| Each JSON (manifest, config, layout, card, extensions) | 16 MiB |
| Each catalog | 64 MiB |
| Number of catalogs | 16 |
| Each Markdown file | 1 MiB |
| Each image | 10 MiB |
| Each file in `firma/` | 1 MiB |
| Internal path | 160 characters |
| JSON nesting | 64 levels |

The reader **MUST NOT** trust the sizes declared in the ZIP: it **MUST** stop reading each entry once it passes its limit.

Messages to the user **SHOULD** say what happened and in which file, with no internal traces.

## 13. Versions and compatibility

- `formato_iximx` is `major.minor`.
  - A reader for major 1 **MUST** open any minor of major 1.
  - If the minor is newer than its own, it **MUST** warn (`version_menor`) and **MUST** keep what it does not know: unknown JSON fields and `extensiones/`.
  - Faced with an **unknown major**, the reader **MUST** stop with a clear message (`version_mayor`, "this file comes from a newer version"), never silently.
- A minor version **MAY** only add optional fields, files in `extensiones/`, catalog types or `tipo` values. Changing the meaning of something that exists requires a new major version.
- There is no migration from earlier Ixim Studio formats (`.ixim.json` and `.ixdoc`).

## 14. Types

| `tipo` | Output format | Recommended name | Aliases accepted in the name | `trabajo.format` |
|---|---|---|---|---|
| `csv` | CSV | `name.csv.iximx` | — | `csv` |
| `tsv` | TSV | `name.tsv.iximx` | — | `tsv` |
| `xlsx` | Excel (XLSX) | `name.xlsx.iximx` | — | `xlsx` |
| `json` | JSON | `name.json.iximx` | — | `json` |
| `jsonl` | JSON Lines | `name.jsonl.iximx` | — | `jsonl` |
| `xml` | XML | `name.xml.iximx` | — | `xml` |
| `yaml` | YAML | `name.yaml.iximx` | `yml` | `yaml` |
| `sql` | SQL | `name.sql.iximx` | — | `sql` |
| `sqlite` | SQLite | `name.sqlite.iximx` | `db` | `sqlite` |
| `parquet` | Parquet | `name.parquet.iximx` | — | `parquet` |
| `numpy` | NumPy (NPY or NPZ) | `name.numpy.iximx` | `npy`, `npz` | `npy` or `npz` |
| `pdf` | Table PDF | `name.pdf.iximx` | — | `pdf` |
| `pdf_form` | PDF Form | `name.pdf-form.iximx` | `pdf_form` | (no envelope, §7.2) |
| `fixed_width` | Fixed-width TXT | `name.fixed-width.iximx` | `fixed_width`, `txt` | `fixed_width` |
| `log` | LOG | `name.log.iximx` | — | `log` |

## 15. Errors and warnings

**Errors** (the project does not open):

| Code | What happened |
|---|---|
| `archivo_ilegible` | The file could not be read. |
| `contenedor_grande` | The file is larger than 96 MiB. |
| `no_zip` | It is not a valid ZIP. |
| `zip_cifrado` | There is an encrypted entry. |
| `compresion` | There is a disallowed compression method. |
| `mimetype_falta` | There is no `mimetype` entry. |
| `mimetype_invalido` | `mimetype` is not the first entry, is compressed, or has other content. |
| `demasiadas_entradas` | There are more than 256 entries. |
| `ruta_insegura` | There is a dangerous path (§12). |
| `ruta_no_permitida` | There is a path outside §4.2. |
| `entrada_duplicada` | There is a repeated entry. |
| `enlace` | There is a symbolic link. |
| `tipo_archivo` | There is a disallowed file, or one whose content does not match its extension. |
| `archivo_grande` | A file is over its limit. |
| `total_grande` | The total uncompressed size is over its limit. |
| `entrada_danada` | An entry cannot be decompressed. |
| `manifiesto_falta` | `manifiesto.json` is missing. |
| `json_invalido` | A JSON file does not follow §5. |
| `manifiesto_invalido` | The manifest does not match its schema. |
| `version_invalida` | `formato_iximx` is not in the `major.minor` form. |
| `version_mayor` | The major version is unknown. |
| `tipo_desconocido` | `tipo` is not in §14. |
| `archivo_faltante` | A file listed in the manifest is missing. |
| `archivo_no_declarado` | There is a file the manifest does not list. |
| `hash_archivo` | A body file was altered. |
| `hash_conjunto` | The manifest's list was altered. |
| `config_falta` | `config.json` is missing. |
| `config_invalida` | `config.json` does not match its schema. |
| `config_tipo` | `config.tipo` and `manifiesto.tipo` differ. |
| `layout_falta` | `layout.json` is missing in `pdf_form`. |
| `demasiados_catalogos` | There are more than 16 catalogs. |
| `catalogo_invalido` | A catalog does not match its schema or the import validation. |
| `catalogo_hash` | A catalog's content does not match its hash. |
| `catalogo_ref` | `catalogo_ref` and the embedded catalog have different hashes. |
| `catalogo_faltante` | `catalogo_ref` names a catalog the project does not carry. |
| `danado` | There was an unexpected read failure. |

**Errors when writing:**

| Code | What happened |
|---|---|
| `extension` | The name does not end in `.iximx`. |
| `valor_no_json` | There are values that cannot be saved as JSON. |
| `catalogo_no_disponible` | A catalog the job uses is not on this computer (or does not match its hash): nothing is saved. |

**Warnings** (the project opens):

| Code | What happened |
|---|---|
| `version_menor` | The minor version is newer. |
| `tipo_nombre` | The file name says another type. |
| `archivo_descartado` | A file in `ficha/`, `vista_previa/` or `extensiones/` was altered and is not used. |
| `ficha_invalida` | The card does not match its schema. |
| `catalogo_tipo` | There is a catalog of an unknown type. |
| `catalogo_incrustado` | The included catalog is used, for the project only. |

**Notes** (information only):

| Code | What happened |
|---|---|
| `firma_ignorada` | The file has `firma/`. |
| `catalogo_instalado` | The installed catalog, which matches, is used. |

Ixim Studio shows these messages translated (Spanish, English and Portuguese).

## 16. Minimal complete example

```
mimetype            application/vnd.coding5s.iximx+zip
manifiesto.json
config.json
ficha/ficha.json
```

`manifiesto.json`:

```json
{
  "formato_iximx": "1.0",
  "tipo": "csv",
  "generador": "Ixim Studio 2027",
  "app_version": "2027.1.0",
  "creado": "2026-01-01T00:00:00Z",
  "id": "00000000-0000-4000-8000-000000000001",
  "idioma": "en",
  "autor": "Wil Barrios — Coding5s",
  "url": "https://software.coding5s.com/ixim",
  "archivos": [
    {"ruta": "config.json", "tamano": 123, "hash": "sha256:…"},
    {"ruta": "ficha/ficha.json", "tamano": 45, "hash": "sha256:…"}
  ],
  "hash_conjunto": "sha256:…"
}
```

`config.json` (the `trabajo` is abbreviated):

```json
{
  "tipo": "csv",
  "catalogo_ref": [],
  "trabajo": {"app": "ixim", "version": 5, "format": "csv", "job_name": "Test customers",
              "saved_at": "2026-01-01T00:00:00Z", "config": {"settings": {"rows": 100, "seed": 2026}, "…": "…"}}
}
```

`ficha/ficha.json`:

```json
{
  "titulo": "Test customers",
  "autor": "Example team",
  "licencia": "CC BY 4.0",
  "datos_ficticios": true
}
```

## 17. Conformance

The `conformidad/` folder contains valid `.iximx` files and deliberately invalid ones, generated with the reference implementation and with fictitious data. Its `README.md` gives the expected result of each one: valid, or the error or warning code from §15.

A conforming reader **MUST** reject every invalid file. It **SHOULD** do so with the indicated code; the error codes are a naming recommendation, not a user-interface requirement.

## 18. Published schemas

In `esquemas/`, all in JSON Schema 2020-12:

- `manifiesto.schema.json`
- `config.schema.json`
- `ficha.schema.json`
- `catalogo_pais.schema.json`
- `trabajo.<tipo>.schema.json`, one per type and informative

Each schema's `$id` (`https://software.coding5s.com/ixim/iximx/1.0/<file>`) is an identifier; it does not promise that the file can be downloaded at that address.

## 19. Change log

| Version | Date | Changes |
|---|---|---|
| 1.0 | 2026-11-27 | First version: container, manifest with SHA-256 and set hash, enveloping `config.json`, canonical country catalogs with content hash, card, `extensiones/`, reserved `firma/`, limits and error codes. |
| 1.0 (revision) | 2026-11-28 | No change to the format. Hyphenated recommended name (`pdf-form`, `fixed-width`; the underscore stays as an alias), `saved_at` rule when saving again, automatic card and catalog validation with the importer's public function. Ixim Studio saves and opens only `.iximx`. |
| 1.0 (revision 2) | 2026-11-28 | The catalog always travels in full: a reference without its file in `catalogos/` becomes an error (`catalogo_faltante`), and a writer does not save if it cannot include the catalog (`catalogo_no_disponible`). New conformance file `invalido_referencia_sin_catalogo.csv.iximx`. |
| 1.0 (revision 4) | 2026-12-07 | Optional file `ficha/resumen.json` (§10): the copy of the blueprint card with its fingerprint. No change to `formato_iximx` or to the job version. Compatibility note: Ixim readers before 2027.1.0 reject it as a path that is not allowed. |
| 1.0 (revision 3) | 2026-12-06 | Optional field `errores_a_proposito` in `config.json` (§7.1): the general "Intentional errors" switch. No change to `formato_iximx` or to the job version; without the key, on. |
