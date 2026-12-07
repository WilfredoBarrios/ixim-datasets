<!-- translation-of: iximx-specification.md; status: current -->

> Copia pública de la especificación vigente del formato `.iximx` (CC BY 4.0). Los esquemas JSON y los archivos de conformidad que menciona (`esquemas/`, `conformidad/`) se publicarán junto a ella en una versión posterior.

# Especificación del formato `.iximx` · versión 1.0

| | |
|---|---|
| Versión de la especificación | 1.0 (borrador publicable) |
| Fecha | 27 de noviembre de 2026 |
| Autor | Wil Barrios — Coding5s |
| URL canónica | https://software.coding5s.com/ixim |
| Licencia de este documento y de sus esquemas | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Versión en inglés | `ESPECIFICACION.en.md` (mismo contenido, se versionan juntas) |

## 1. Propósito

Un archivo `.iximx` guarda un **Plano Ixim**: el diseño que decide qué datos se generan (tablas o niveles, campos, relaciones, mensajeros, fórmulas, ruido, escenarios, catálogos, semilla, registros e idioma regional).

Un archivo `.iximx` es el **archivo de proyecto de Ixim Studio**. En un solo archivo guarda todo lo necesario para repetir una generación de datos sintéticos: la configuración del formato de salida, los catálogos de país que usa, el diseño de página y sus imágenes (PDF Formulario) y una ficha opcional con documentación.

Por fuera es un contenedor ZIP. Por dentro, los datos estructurados son JSON, con esquemas publicados, de modo que cualquier programa puede leerlos, compararlos y validarlos.

Esta especificación describe el contenedor y sus archivos. **No** describe cómo genera los datos Ixim Studio: el contenido de la configuración de cada formato se documenta tal como lo define la aplicación (§7.2).

## 2. Lenguaje normativo

**DEBE** y **NO DEBE** marcan requisitos obligatorios; **DEBERÍA** marca una recomendación fuerte; **PUEDE** marca algo opcional (en el sentido de RFC 2119).

- **Escritor:** el programa que crea un `.iximx`.
- **Lector:** el programa que lo abre.

## 3. Nombre, extensión y tipo MIME

- La extensión **DEBE** ser `.iximx`, sin distinguir mayúsculas.
- El nombre **DEBERÍA** ser `<nombre>.<segmento>.iximx` (por ejemplo `ventas.csv.iximx` o `factura.pdf-form.iximx`), con el segmento de la columna «Nombre recomendado» del §14 (con guion: `pdf-form`, `fixed-width`). Los alias del §14 (por ejemplo `pdf_form`) también se aceptan.
- **El tipo real lo dice el manifiesto, no el nombre.** Si el segmento anterior a `.iximx` es un tipo o alias conocido (§14) y no coincide con `manifiesto.tipo`, el lector **DEBE** avisar (`tipo_nombre`) y **DEBE** usar el tipo del manifiesto.
- El tipo MIME es `application/vnd.coding5s.iximx+zip`.

## 4. Contenedor

### 4.1 ZIP

1. El archivo **DEBE** ser un ZIP (APPNOTE de PKWARE), sin cifrado y sin varias partes.
2. Cada entrada **DEBE** usar el método 0 (sin compresión) o el 8 (Deflate).
3. La **primera** entrada **DEBE** llamarse `mimetype`, **DEBE** ir sin compresión y su contenido **DEBE** ser exactamente los bytes ASCII `application/vnd.coding5s.iximx+zip`, sin salto de línea.
4. Las rutas internas usan `/` como separador y están codificadas en UTF-8. Ninguna entrada **DEBE** ser un enlace simbólico.
5. Un escritor **NO DEBE** escribir entradas de carpeta. Un lector **PUEDE** aceptar entradas de carpeta vacías de las carpetas del §4.2 y las ignora.

### 4.2 Estructura

```
mi_proyecto.csv.iximx
├─ mimetype                 obligatorio, primera entrada, sin comprimir
├─ manifiesto.json          obligatorio (§6)
├─ config.json              obligatorio (§7)
├─ layout.json              obligatorio solo en el tipo pdf_form (§8)
├─ catalogos/<id>.json      catálogos que usa la configuración (§9)
├─ ficha/ficha.json         metadatos del proyecto (§10)
├─ ficha/LEEME.md           documentación libre en Markdown (§10)
├─ ficha/coherencia.json    reglas de coherencia declaradas, JSON libre (§10)
├─ ficha/resumen.json       copia de la ficha del plano, con su huella (§10; revisión 4)
├─ imagenes/<nombre>        imágenes del diseño, PNG o JPEG (§11)
├─ vista_previa/<nombre>    capturas, PNG o JPEG (§11)
├─ extensiones/<nombre>     archivos de versiones menores futuras (§11)
└─ firma/                   RESERVADA para una firma futura (§11)
```

Esas son las **únicas** rutas permitidas:

- **Archivos fijos:** `mimetype`, `manifiesto.json`, `config.json`, `layout.json` (solo `pdf_form`), `ficha/ficha.json`, `ficha/LEEME.md`, `ficha/coherencia.json` y `ficha/resumen.json`.
- **Carpetas, con un solo nivel:**
  - `catalogos/<id>.json`, donde `<id>` cumple `^[a-z0-9][a-z0-9_-]{0,63}$`.
  - `imagenes/`, `vista_previa/` y `extensiones/`: el nombre del archivo cumple `^[a-z0-9][a-z0-9_.-]{0,63}$`, en minúsculas.
  - `firma/`: lo mismo, con extensión `.json` o `.sig`.
- **Extensiones permitidas:** `.json`, `.md`, `.png`, `.jpg` y `.jpeg`, según la carpeta (`imagenes/` y `vista_previa/`: solo imágenes; `extensiones/`: las cinco).

Cualquier otra ruta **DEBE** rechazarse (`ruta_no_permitida`). Los ejecutables y los libros de oficina (`.exe`, `.dll`, `.bat`, `.ps1`, `.js`, `.py`, `.xlsx`, `.docx`, `.zip`…) **DEBEN** rechazarse (`tipo_archivo`).

### 4.3 Orden y escritura determinista

Un escritor **DEBE** escribir las entradas en este orden:

1. `mimetype`, `manifiesto.json`, `config.json` y `layout.json`;
2. `catalogos/`, ordenado por nombre;
3. `ficha/ficha.json`, `ficha/LEEME.md`, `ficha/coherencia.json` y `ficha/resumen.json`;
4. `imagenes/`, `vista_previa/` y `extensiones/`, cada una ordenada por nombre (por bytes).

Un escritor **DEBERÍA** escribir de forma determinista: el mismo proyecto da los mismos bytes. La implementación de referencia:

- usa en cada entrada la fecha 2026-01-05 00:00:00, `create_system = 3`, permisos `0644` y Deflate de nivel 9;
- serializa los JSON como en el §5;
- escribe un temporal en la misma carpeta y lo renombra sobre el destino (guardado atómico).

La compresión puede variar entre bibliotecas Deflate. Por eso **la integridad se comprueba sobre el contenido descomprimido**, nunca sobre los bytes del ZIP.

### Comentario del ZIP y fecha de las entradas

Son **informativos**: la implementación de referencia escribe un comentario fijo en el ZIP (UTF-8) y la misma fecha en todas las entradas. Los lectores **DEBEN** ignorarlos: un comentario distinto o ausente, u otra fecha, nunca es un error ni un aviso.

## 5. JSON

Cada archivo `.json`:

- **DEBE** estar en UTF-8, sin BOM, y ser un único valor JSON (RFC 8259);
- **NO DEBE** tener claves repetidas en un mismo objeto, ni `NaN`, `Infinity` o `-Infinity`, ni más de 64 niveles de anidación.

La implementación de referencia escribe:

- **en general:** sangría de 2 espacios, saltos de línea LF, un salto final, caracteres no ASCII sin escapar y las claves en el orden en que las recibe;
- **los catálogos:** cada elemento de las listas de filas en una sola línea.

El orden de las claves de los archivos propios del formato es fijo:

| Archivo | Orden de las claves |
|---|---|
| Manifiesto | `formato_iximx`, `tipo`, `generador`, `app_version`, `creado`, `id`, `idioma`, `autor`, `url`, `archivos`, `hash_conjunto` |
| `config.json` | `tipo`, `catalogo_ref`, `trabajo` |
| Ficha | `titulo`, `descripcion`, `escenario`, `autor`, `licencia`, `etiquetas`, `url`, `fecha`, `datos_ficticios` |
| Catálogo | `tipo`, `version_esquema`, `id`, `hash`, `metadatos`, `ubicaciones`, `nombres`, `apellidos` |

En todos, las claves desconocidas van después, en orden alfabético. La configuración del formato (`trabajo`) y `layout.json` conservan el orden en que los escribió la aplicación.

## 6. `manifiesto.json`

Esquema: `esquemas/manifiesto.schema.json`.

| Campo | Tipo | Obligatorio | Contenido |
|---|---|---|---|
| `formato_iximx` | texto `mayor.menor` | sí | Versión de esta especificación: `"1.0"`. |
| `tipo` | texto | sí | Uno de los tipos del §14. |
| `generador` | texto | sí | Programa que escribió el archivo (por ejemplo `"Ixim Studio 2027"`). |
| `app_version` | texto | sí | Versión de ese programa (por ejemplo `"2027.1.0"`). |
| `creado` | texto | sí | Fecha y hora de creación del proyecto, en UTC: `AAAA-MM-DDThh:mm:ssZ`. Se conserva al volver a guardar. |
| `id` | texto | sí | UUID en minúsculas que identifica el proyecto. Se conserva al volver a guardar. |
| `idioma` | texto | no | Idioma de los textos del proyecto (`es`, `en`, `pt`, `es-GT`…). |
| `autor` | texto | sí | Procedencia del formato: `"Wil Barrios — Coding5s"`. |
| `url` | texto | sí | `"https://software.coding5s.com/ixim"`. |
| `archivos` | lista | sí | Una entrada `{"ruta", "tamano", "hash"}` por cada archivo interno, salvo `mimetype`, `manifiesto.json` y `firma/`. `tamano` son los bytes descomprimidos y `hash` es `"sha256:<64 hex en minúsculas>"`. |
| `hash_conjunto` | texto | sí | `"sha256:<hex>"` de la concatenación UTF-8 de las líneas `"<hash> <tamano> <ruta>\n"` de `archivos`, ordenadas por `ruta` (por bytes). |

- `autor` y `url` declaran **procedencia, no autoría probada**: v1 no lleva firma (§11).
- Los campos desconocidos **DEBEN** conservarse al volver a guardar.

**Integridad.** El lector **DEBE** comprobar todo esto:

1. Cada archivo listado existe (`archivo_faltante`).
2. Cada archivo presente está listado (`archivo_no_declarado`).
3. `tamano` y `hash` coinciden con el contenido descomprimido (`hash_archivo`).
4. `hash_conjunto` coincide con `archivos` (`hash_conjunto`).

Cuando un archivo no coincide:

- en `config.json`, `layout.json`, `catalogos/` e `imagenes/`, es **error** y el proyecto **NO DEBE** cargarse;
- en `ficha/`, `vista_previa/` y `extensiones/`, es **aviso** (`archivo_descartado`): ese archivo se descarta y el resto se abre.

El hash prueba integridad, no autoría.

## 7. `config.json`

Esquema: `esquemas/config.schema.json`.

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

### 7.1 La envoltura

- `tipo` **DEBE** ser igual a `manifiesto.tipo` (`config_tipo`).
- `catalogo_ref` lista los catálogos que usa el trabajo, como máximo 16. Cada referencia lleva `id`, `tipo` y `hash`, y en los catálogos de país también `iso`, `version_catalogo` y `version_esquema`.
  - **Un proyecto que usa un catálogo lo lleva siempre completo.** Cada referencia **DEBE** tener su archivo `catalogos/<id>.json` y su `hash` **DEBE** coincidir (`catalogo_ref`). Un escritor **NO DEBE** producir un `.iximx` con una referencia sin su archivo, y un lector **DEBE** rechazarlo (`catalogo_faltante`).
  - Si un escritor no puede incluir completo un catálogo que usa el trabajo (no lo tiene, o su contenido no coincide con el hash de la referencia), **NO DEBE** guardar (`catalogo_no_disponible`). Ixim Studio pide entonces importarlo de nuevo en Ajustes → Catálogos de países.
- Las claves desconocidas se conservan.
- **`errores_a_proposito`** (opcional, booleano; revisión 3). El interruptor general «Errores a propósito» del plano.
  - `false`: el plano genera su dataset perfecto. No se aplica ningún ruido de campo ni ningún escenario de error, en ninguna hoja, tabla o nivel, ni en la vista previa ni al exportar. La configuración de cada ruido y cada escenario se conserva tal cual en `trabajo`.
  - Ausente o `true`: lo de siempre (se aplican). Un escritor **DEBERÍA** escribir la clave solo cuando vale `false`, así los proyectos de siempre no cambian ni un byte.
  - El dataset con `false` **DEBE** ser idéntico byte a byte al del mismo `trabajo` con cada ruido (`noise_enabled`) y cada escenario apagados a mano («limpio primero»).
  - Va en `config.json` y no dentro de `trabajo`: no cambia la versión del trabajo (5 o 6) ni `formato_iximx` (1.0). Un lector anterior la conserva como clave desconocida y genera con los errores encendidos.

### 7.2 El trabajo (`trabajo`)

`trabajo` es la configuración del formato **tal como la escribe Ixim Studio hoy**. Esta especificación no la redefine.

Para todos los tipos menos `pdf_form`, es un objeto con estas claves:

- `app`: `"ixim"` o `"xlsflow"`;
- `version`: 5, o 1 en `log`; 6 en un trabajo `json` con campos mensajeros (clave `messengers` en `config`, ver `docs/mensajeros/Definicion_Campos_Mensajeros_v0.4.md` §11). Un trabajo sin mensajeros sigue en 5;
- `format`: el identificador de configuración (`csv`…; en `numpy`, `"npy"` o `"npz"`);
- `job_name`;
- `saved_at`;
- `config`.

En `pdf_form`, es la configuración de la pestaña PDF Formulario: `job_name`, `settings`, `fields`, `pdf_form_options`, `error_scenarios`, `csv_references` y `field_relations`.

Por cada tipo se publica un esquema **informativo** (`esquemas/trabajo.<tipo>.schema.json`). Fija la envoltura y las claves de primer nivel de `config`. La validación completa de cada campo es la de la aplicación.

- **Los catálogos de país dentro del trabajo.** Un campo de tipo Ciudad, Región, Código postal o Nombre que usa un catálogo de país lleva `type_options.catalog = {"iso", "version_catalogo", "hash", "version_esquema"}`. Esa referencia **DEBE** tener su entrada en `catalogo_ref` con el mismo `iso` y `hash`.
- **La semilla** (`settings.seed`, o `seed` en `sql` y `sqlite`) junto con la versión de la aplicación hace que la generación sea reproducible.
- **`saved_at` al volver a guardar.** Si el archivo de destino ya contiene el mismo `trabajo` salvo `saved_at`, un escritor **DEBERÍA** conservar el `saved_at` original (y con él los mismos bytes); si algo cambió, lo actualiza. `id` y `creado` del manifiesto se conservan siempre al volver a guardar el mismo proyecto.
- **Ficha automática.** Ixim Studio escribe siempre `ficha/ficha.json` con `titulo` = nombre del trabajo, `autor` y `url` de la procedencia y `datos_ficticios: true`, salvo que el usuario la complete en «Propiedades del archivo».

## 8. `layout.json` (solo `pdf_form`)

- Es el diseño de página del PDF Formulario, tal como lo escribe la aplicación: `version`, `pages`, `images`, `calculos` y `pie_sintetico`.
- Cada imagen del diseño se nombra en `layout.images[<id>].archivo = "imagenes/<id>.<png|jpg>"` y **DEBE** existir en `imagenes/`.
- En los demás tipos, `layout.json` **NO DEBE** estar (`ruta_no_permitida`). En `pdf_form` es obligatorio (`layout_falta`).

## 9. Catálogos

### 9.1 Forma canónica de un catálogo de país

Esquema: `esquemas/catalogo_pais.schema.json`. Archivo: `catalogos/pais_<iso en minúsculas>.json`.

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

**Campos y valores**
- `metadatos` son los pares clave/valor de la hoja `Metadatos` de la plantilla:
  - obligatorias: `iso`, `nombre_pais`, `idioma`, `version_catalogo`, `version_esquema`, `fuente_*`, `licencia_*` y `atribucion_*`;
  - opcionales: `formato_cp` y `notas`.
- La hoja `LEEME` de la plantilla **no** se incrusta.
- Cada fila de `ubicaciones` tiene `region`, `ciudad`, `codigo_postal` y `peso`; cada fila de `nombres`, `nombre`, `genero` y `peso`; cada fila de `apellidos`, `apellido` y `peso`. Ninguna fila lleva otras claves.
- `codigo_postal` **DEBE** ser texto: los ceros a la izquierda se conservan (`"01001"`).
- `peso` es un entero ≥ 1. Un lector **DEBE** aceptar `null` como 1.
- `genero` es `M`, `F` o `X`.

**Límites**
- Cada texto tiene como máximo 200 caracteres.
- Cada lista tiene como máximo 200 000 filas.

**Normalización**
- Los textos **DEBERÍAN** ir normalizados: Unicode NFC, espacios en blanco (incluido el NBSP) colapsados a uno y recortados.
- Las filas **DEBERÍAN** ser únicas (sin distinguir mayúsculas) y quedan en su orden.

### 9.2 Hash del catálogo

`hash` se calcula **sobre el contenido normalizado, nunca sobre los bytes de un XLSX**:

```
contenido = {"esquema": 1, "iso": <metadatos.iso>, "formato_cp": <metadatos.formato_cp o "">,
             "ubicaciones": [[region, ciudad, codigo_postal, peso], …],
             "nombres": [[nombre, genero, peso], …],
             "apellidos": [[apellido, peso], …]}
hash = "sha256:" + hex(SHA-256(UTF-8(JSON compacto de contenido, en ese orden de claves,
                                      separadores "," y ":", caracteres no ASCII sin escapar)))
```

Las filas entran normalizadas, sin repetidos y en su orden. La fuente, la licencia, la atribución, las notas y `version_catalogo` **no** entran en el hash, pero los cubre el SHA-256 del archivo en el manifiesto.

Este hash es el mismo que usa Ixim Studio para reconocer un catálogo instalado. Por eso el mismo contenido da el mismo hash, venga del XLSX que venga.

### 9.3 Al abrir

1. El lector **DEBE** validar el catálogo con su esquema. Ixim Studio, además, lo pasa por **la misma validación que usa al importar la plantilla XLSX** (la función pública `core.catalog.reader.read_rows`, que recibe las hojas como filas). Los problemas se informan con hoja, fila y columna, donde la fila es la posición en la lista más 2, como en la hoja.
2. Si el `hash` calculado no coincide con el declarado: `catalogo_hash`.
3. Si `version_esquema` es mayor que la conocida: `catalogo_invalido`.
4. Al guardar, Ixim Studio arma el JSON desde el catálogo instalado (o el incluido en un proyecto abierto), lo vuelve a pasar por la validación de importación y comprueba que tiene **las mismas filas** (cuántas y cuáles) y el mismo `hash` que el de origen; si algo difiere, no guarda.
5. Si hay un catálogo **instalado** con el mismo `iso` y `hash`, se usa el instalado. Si difiere o falta, se usa el **incrustado, solo para ese proyecto**: el lector **NO DEBE** instalarlo ni sobrescribir el del usuario sin que el usuario lo pida.
6. Un catálogo con un `tipo` desconocido se avisa (`catalogo_tipo`), se conserva y no se usa.

## 10. Ficha (`ficha/`)

- `ficha/ficha.json` (esquema `esquemas/ficha.schema.json`) tiene:
  - `titulo`, obligatorio, de 1 a 200 caracteres;
  - opcionales: `descripcion`, `escenario`, `autor`, `licencia`, `etiquetas` (como máximo 50, de 60 caracteres cada una), `url`, `fecha` (`AAAA-MM-DD`) y `datos_ficticios` (booleano).

  Las claves desconocidas **DEBEN** conservarse. Una ficha que no cumple su esquema se avisa (`ficha_invalida`) y no se usa: no impide abrir el proyecto.
- `ficha/LEEME.md` es Markdown en UTF-8 sin caracteres NUL, de 1 MiB como máximo.
- `ficha/coherencia.json` es un JSON libre que declara reglas de coherencia. v1 no le da un significado.
- `ficha/resumen.json` (opcional; revisión 4) es la copia de la **ficha del plano** que calcula el escritor al guardar: lo que se deduce del plano, como códigos y números, sin textos de interfaz.
  - `version` (entero, hoy 1) y `huella`: `sha256:` seguido del SHA-256 en hexadecimal del plano tal como se guardó (formato y configuración, sin el nombre del plano ni las notas del autor).
  - `formato`, `numeros` (unidades, filas, columnas, llaves foráneas, relaciones y pares de mensajeros), `unidades` (nombre, clase, filas y columnas de cada tabla, hoja o nivel), `errores` (el interruptor, los escenarios y los campos con ruido con su %), `reglas`, `usos` y `advertencias` (códigos).
  - Es una copia: se recalcula al guardar y **nunca** manda sobre el plano. Al abrir, un lector que la conoce **PUEDE** comparar su `huella` con la del plano y avisar que la copia está desactualizada (se actualiza al volver a guardar). Un lector que no la conoce **DEBE** ignorarla; si no es un objeto JSON, se ignora.
  - Las notas del autor de la ficha del plano se guardan en `ficha/ficha.json` → `descripcion`.

## 11. Imágenes, vistas previas, extensiones y firma

- **`imagenes/`:** PNG (empieza con `89 50 4E 47 0D 0A 1A 0A`) o JPEG (empieza con `FF D8 FF`), de 10 MiB como máximo cada una. El contenido **DEBE** coincidir con la extensión.
- **`vista_previa/`:** las mismas reglas que `imagenes/`. Son capturas opcionales.
- **`extensiones/`:** archivos JSON, Markdown, PNG o JPEG que agregue una versión **menor** futura. Un lector de una versión anterior **DEBE** conservarlos tal cual al volver a guardar y **NO DEBE** interpretarlos.
- **`firma/`, reservada.**
  - v1 no la escribe.
  - Un lector v1 **PUEDE** encontrar archivos `.json` o `.sig` de 1 MiB como máximo. Los **DEBE** ignorar sin interpretarlos y **PUEDE** informarlo (`firma_ignorada`).
  - `firma/` no entra en `archivos` ni en `hash_conjunto`, y no se conserva al volver a guardar, porque una firma deja de valer cuando cambia el contenido.
  - Una versión futura definirá aquí una firma de procedencia sin romper los archivos v1.

## 12. Lectura segura y límites

Un lector **NUNCA DEBE** ejecutar contenido del archivo y **DEBE** rechazar:

- rutas con `..`, `.` o segmentos vacíos, rutas absolutas, rutas con `\`, `:`, caracteres de control, espacios o puntos al final de un segmento, o sin normalizar a NFC (`ruta_insegura`);
- entradas repetidas, sin distinguir mayúsculas (`entrada_duplicada`);
- enlaces simbólicos (`enlace`);
- entradas cifradas (`zip_cifrado`) y métodos de compresión distintos de 0 y 8 (`compresion`);
- tipos no permitidos, o contenido que no coincide con la extensión (`tipo_archivo`).

**Límites v1** (para protegerse de las «bombas ZIP»):

| Límite | Valor |
|---|---|
| Archivo `.iximx` en disco | 96 MiB |
| Número de entradas | 256 |
| Total descomprimido | 256 MiB |
| Cada JSON (manifiesto, config, layout, ficha, extensiones) | 16 MiB |
| Cada catálogo | 64 MiB |
| Número de catálogos | 16 |
| Cada Markdown | 1 MiB |
| Cada imagen | 10 MiB |
| Cada archivo de `firma/` | 1 MiB |
| Ruta interna | 160 caracteres |
| Anidación de un JSON | 64 niveles |

El lector **NO DEBE** confiar en los tamaños declarados del ZIP: **DEBE** cortar la lectura de cada entrada al pasar su límite.

Los mensajes al usuario **DEBERÍAN** decir qué pasó y en qué archivo, sin trazas internas.

## 13. Versiones y compatibilidad

- `formato_iximx` es `mayor.menor`.
  - Un lector de la mayor 1 **DEBE** abrir cualquier menor de la mayor 1.
  - Si la menor es más nueva que la suya, **DEBE** avisar (`version_menor`) y **DEBE** conservar lo que no conoce: campos desconocidos de los JSON y `extensiones/`.
  - Ante una **mayor desconocida**, el lector **DEBE** detenerse con un mensaje claro (`version_mayor`, «este archivo es de una versión más nueva»), nunca en silencio.
- Una versión menor solo **PUEDE** agregar campos opcionales, archivos en `extensiones/`, tipos de catálogo o valores de `tipo`. Cambiar el significado de algo existente exige una versión mayor nueva.
- No hay migración desde los formatos anteriores de Ixim Studio (`.ixim.json` y `.ixdoc`).

## 14. Tipos

| `tipo` | Formato que genera | Nombre recomendado | Alias aceptados en el nombre | `trabajo.format` |
|---|---|---|---|---|
| `csv` | CSV | `nombre.csv.iximx` | — | `csv` |
| `tsv` | TSV | `nombre.tsv.iximx` | — | `tsv` |
| `xlsx` | Excel (XLSX) | `nombre.xlsx.iximx` | — | `xlsx` |
| `json` | JSON | `nombre.json.iximx` | — | `json` |
| `jsonl` | JSON Lines | `nombre.jsonl.iximx` | — | `jsonl` |
| `xml` | XML | `nombre.xml.iximx` | — | `xml` |
| `yaml` | YAML | `nombre.yaml.iximx` | `yml` | `yaml` |
| `sql` | SQL | `nombre.sql.iximx` | — | `sql` |
| `sqlite` | SQLite | `nombre.sqlite.iximx` | `db` | `sqlite` |
| `parquet` | Parquet | `nombre.parquet.iximx` | — | `parquet` |
| `numpy` | NumPy (NPY o NPZ) | `nombre.numpy.iximx` | `npy`, `npz` | `npy` o `npz` |
| `pdf` | PDF de tablas | `nombre.pdf.iximx` | — | `pdf` |
| `pdf_form` | PDF Formulario | `nombre.pdf-form.iximx` | `pdf_form` | (sin envoltura, §7.2) |
| `fixed_width` | TXT de ancho fijo | `nombre.fixed-width.iximx` | `fixed_width`, `txt` | `fixed_width` |
| `log` | LOG | `nombre.log.iximx` | — | `log` |

## 15. Errores y avisos

**Errores** (el proyecto no se abre):

| Código | Qué pasó |
|---|---|
| `archivo_ilegible` | No se pudo leer el archivo. |
| `contenedor_grande` | El archivo pasa de 96 MiB. |
| `no_zip` | No es un ZIP válido. |
| `zip_cifrado` | Hay una entrada cifrada. |
| `compresion` | Hay un método de compresión no permitido. |
| `mimetype_falta` | No hay entrada `mimetype`. |
| `mimetype_invalido` | `mimetype` no es la primera entrada, está comprimida o su contenido es otro. |
| `demasiadas_entradas` | Hay más de 256 entradas. |
| `ruta_insegura` | Hay una ruta peligrosa (§12). |
| `ruta_no_permitida` | Hay una ruta fuera del §4.2. |
| `entrada_duplicada` | Hay una entrada repetida. |
| `enlace` | Hay un enlace simbólico. |
| `tipo_archivo` | Hay un archivo no permitido o cuyo contenido no coincide con su extensión. |
| `archivo_grande` | Un archivo pasa de su límite. |
| `total_grande` | El total descomprimido pasa de su límite. |
| `entrada_danada` | Una entrada no se puede descomprimir. |
| `manifiesto_falta` | Falta `manifiesto.json`. |
| `json_invalido` | Un JSON no cumple el §5. |
| `manifiesto_invalido` | El manifiesto no cumple su esquema. |
| `version_invalida` | `formato_iximx` no tiene la forma `mayor.menor`. |
| `version_mayor` | La versión mayor es desconocida. |
| `tipo_desconocido` | `tipo` no está en el §14. |
| `archivo_faltante` | Falta un archivo que el manifiesto declara. |
| `archivo_no_declarado` | Hay un archivo que el manifiesto no declara. |
| `hash_archivo` | Un archivo del cuerpo fue alterado. |
| `hash_conjunto` | La lista del manifiesto fue alterada. |
| `config_falta` | Falta `config.json`. |
| `config_invalida` | `config.json` no cumple su esquema. |
| `config_tipo` | `config.tipo` y `manifiesto.tipo` no coinciden. |
| `layout_falta` | Falta `layout.json` en `pdf_form`. |
| `demasiados_catalogos` | Hay más de 16 catálogos. |
| `catalogo_invalido` | Un catálogo no cumple su esquema o la validación de importación. |
| `catalogo_hash` | El contenido de un catálogo no coincide con su hash. |
| `catalogo_ref` | `catalogo_ref` y el catálogo incrustado tienen hashes distintos. |
| `catalogo_faltante` | `catalogo_ref` nombra un catálogo que el proyecto no trae dentro. |
| `danado` | Hay un fallo inesperado de lectura. |

**Errores al escribir:**

| Código | Qué pasó |
|---|---|
| `extension` | El nombre no termina en `.iximx`. |
| `valor_no_json` | Hay valores que no se pueden guardar en JSON. |
| `catalogo_no_disponible` | Un catálogo que usa el trabajo no está en esta computadora (o no coincide con su hash): no se guarda. |

**Avisos** (el proyecto se abre):

| Código | Qué pasó |
|---|---|
| `version_menor` | La versión menor es más nueva. |
| `tipo_nombre` | El nombre del archivo dice otro tipo. |
| `archivo_descartado` | Un archivo de `ficha/`, `vista_previa/` o `extensiones/` fue alterado y no se usa. |
| `ficha_invalida` | La ficha no cumple su esquema. |
| `catalogo_tipo` | Hay un catálogo de un tipo desconocido. |
| `catalogo_incrustado` | Se usa el catálogo incluido, solo para el proyecto. |

**Notas** (solo informan):

| Código | Qué pasó |
|---|---|
| `firma_ignorada` | El archivo trae `firma/`. |
| `catalogo_instalado` | Se usa el catálogo instalado, que coincide. |

Ixim Studio muestra estos mensajes traducidos (español, inglés y portugués).

## 16. Ejemplo mínimo completo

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
  "idioma": "es",
  "autor": "Wil Barrios — Coding5s",
  "url": "https://software.coding5s.com/ixim",
  "archivos": [
    {"ruta": "config.json", "tamano": 123, "hash": "sha256:…"},
    {"ruta": "ficha/ficha.json", "tamano": 45, "hash": "sha256:…"}
  ],
  "hash_conjunto": "sha256:…"
}
```

`config.json` (el `trabajo` va abreviado):

```json
{
  "tipo": "csv",
  "catalogo_ref": [],
  "trabajo": {"app": "ixim", "version": 5, "format": "csv", "job_name": "Clientes de prueba",
              "saved_at": "2026-01-01T00:00:00Z", "config": {"settings": {"rows": 100, "seed": 2026}, "…": "…"}}
}
```

`ficha/ficha.json`:

```json
{
  "titulo": "Clientes de prueba",
  "autor": "Equipo de ejemplo",
  "licencia": "CC BY 4.0",
  "datos_ficticios": true
}
```

## 17. Conformidad

La carpeta `conformidad/` trae archivos `.iximx` válidos e inválidos a propósito, generados con la implementación de referencia y con datos ficticios. Su `README.md` dice el resultado esperado de cada uno: válido, o el código de error o aviso del §15.

Un lector conforme **DEBE** rechazar cada archivo inválido. **DEBERÍA** hacerlo con el código indicado; los códigos de error son una recomendación de nombres, no un requisito de la interfaz.

## 18. Esquemas publicados

En `esquemas/`, todos en JSON Schema 2020-12:

- `manifiesto.schema.json`
- `config.schema.json`
- `ficha.schema.json`
- `catalogo_pais.schema.json`
- `trabajo.<tipo>.schema.json`, uno por tipo e informativo

El `$id` de cada esquema (`https://software.coding5s.com/ixim/iximx/1.0/<archivo>`) es un identificador; no promete que el archivo se pueda descargar en esa dirección.

## 19. Registro de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 1.0 | 2026-11-27 | Primera versión: contenedor, manifiesto con SHA-256 y hash del conjunto, `config.json` envolvente, catálogos de país canónicos con hash por contenido, ficha, `extensiones/`, `firma/` reservada, límites y códigos de error. |
| 1.0 (revisión) | 2026-11-28 | Sin cambios en el formato. Nombre recomendado con guion (`pdf-form`, `fixed-width`; el guion bajo queda como alias), regla de `saved_at` al volver a guardar, ficha automática y validación del catálogo con la función pública del importador. Ixim Studio guarda y abre solo `.iximx`. |
| 1.0 (revisión 2) | 2026-11-28 | El catálogo siempre va completo: una referencia sin su archivo en `catalogos/` pasa a ser error (`catalogo_faltante`), y un escritor no guarda si no puede incluir el catálogo (`catalogo_no_disponible`). Nuevo archivo de conformidad `invalido_referencia_sin_catalogo.csv.iximx`. |
| 1.0 (revisión 4) | 2026-12-07 | Archivo opcional `ficha/resumen.json` (§10): la copia de la ficha del plano con su huella. Sin cambio de `formato_iximx` ni de la versión del trabajo. Nota de compatibilidad: los lectores de Ixim anteriores a 2027.1.0 la rechazan como ruta no permitida. |
| 1.0 (revisión 3) | 2026-12-06 | Campo opcional `errores_a_proposito` en `config.json` (§7.1): el interruptor general «Errores a propósito». Sin cambio de `formato_iximx` ni de la versión del trabajo; sin la clave, encendido. |
