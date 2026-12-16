# MinerU Cloud and Self-Hosted API Contracts

This note documents the HTTP API contracts, input constraints, job
lifecycles, and raw output schemas for **MinerU Cloud** (`mineru.net`)
and **self-hosted MinerU** (`opendatalab/MinerU`), and derives concrete
integration implications for **ShiroReader** v1.

Because MinerU evolved rapidly across versions 2.x/3.x and 4.x, this
report separates verified facts from version-dependent behavior across
three distinct API surfaces:

1. **MinerU Cloud (`mineru.net`)**: Precision Extract API (`/api/v4/*`)
   and Agent Lightweight Extract API (`/api/v1/agent/*`).
2. **Self-hosted MinerU 4.x (`mineru-kit`)**: V1 Tasks API (`/v1/tasks`)
   and V1 File-Parse wrapper (`/v1/file_parse`).
3. **Self-hosted Legacy MinerU 2.x/3.x (`mineru-api`)**: Deprecated
   `/file_parse` and `/tasks` routes removed in MinerU 4.1.

---

## 1. Endpoints and Authentication

### 1.1 MinerU Cloud (`mineru.net`)

MinerU Cloud exposes two separate extraction APIs documented at
<https://mineru.net/apiManage/docs>:

| Surface | Method & Endpoint | Purpose | Auth |
|---|---|---|---|
| Precision v4 | `POST /api/v4/extract/task` | Submit single public URL | `Bearer <token>` |
| Precision v4 | `GET /api/v4/extract/task/{task_id}` | Poll single task status/result | `Bearer <token>` |
| Precision v4 | `POST /api/v4/extract/task/batch` | Submit batch of public URLs | `Bearer <token>` |
| Precision v4 | `POST /api/v4/file-urls/batch` | Request pre-signed PUT upload URLs | `Bearer <token>` |
| Precision v4 | `GET /api/v4/extract-results/batch/{batch_id}` | Poll batch status/results | `Bearer <token>` |
| Precision v4 | `PUT <pre-signed-url>` | Upload raw file bytes to OSS | Pre-signed query params |
| Agent v1 | `POST /api/v1/agent/parse/url` | Submit single URL (Markdown only) | None (IP rate-limited) |
| Agent v1 | `POST /api/v1/agent/parse/file` | Request upload URL for single file | None (IP rate-limited) |
| Agent v1 | `GET /api/v1/agent/parse/{task_id}` | Poll lightweight task status | None (IP rate-limited) |

**Authentication flow (Precision Extract v4):**

- Users generate a static API token in the MinerU dashboard
  (<https://mineru.net/apiManage/token>).
- Every `/api/v4/*` request must include
  `Authorization: Bearer <API_TOKEN>`.
- For local file uploads via `/api/v4/file-urls/batch`, the client
  receives pre-signed OSS URLs and uploads raw file bytes with HTTP
  `PUT`. Clients must **not** attach extra headers such as
  `Content-Type` to the OSS `PUT` request unless specified, as extra
  signed/unsigned headers break OSS signature validation and return
  `403 Forbidden` (documented in MinerU user reports and upload guides;
  exact signed-header behavior depends on the OSS URL returned).

### 1.2 Self-Hosted MinerU 4.x (`mineru-kit`)

Self-hosted MinerU 4.x replaces legacy `mineru-api` with two FastAPI
services under `mineru/parser/api_server.py` and `mineru/tasks/http.py`
(<https://github.com/opendatalab/mineru/blob/master/docs/en/usage/http_api.md>,
<https://github.com/opendatalab/mineru/blob/master/docs/en/usage/tasks.md>,
<https://github.com/opendatalab/mineru/blob/master/docs/en/usage/file_parse.md>):

| Surface | Method & Endpoint | Purpose | Auth |
|---|---|---|---|
| `api-server` | `GET /v1/health` | Health, features, runtime device | Public |
| `api-server` | `GET /v1/tiers` | Available quality tiers | Public |
| `api-server` | `GET /v1/models` | Exposed model catalog | Public |
| `api-server` | `POST /v1/tasks` | Create async task (`application/json`) | Optional Bearer |
| `api-server` | `PUT /v1/tasks/{task_id}/uploads/{file_id}` | Upload raw bytes (`application/octet-stream`) | Optional Bearer |
| `api-server` | `GET /v1/tasks/{task_id}` | Poll task & per-file status | Optional Bearer |
| `api-server` | `POST /v1/tasks/{task_id}/cancel` | Cancel unfinished files in task | Optional Bearer |
| `api-server` | `GET /v1/files/{file_id}/content` | Download completed file result | Optional Bearer |
| `file-parse-server` | `POST /v1/file_parse` | Single-file `multipart/form-data` wrapper | Optional Bearer |

Interactive OpenAPI schemas are exposed at `/docs`, `/redoc`, and
`/openapi.json`.

**Authentication flow (Self-hosted 4.x):**

- `mineru-kit api-server` accepts a single optional `--api-key` flag.
- When `--api-key` is omitted or empty, all routes are unauthenticated.
- When `--api-key` is set, middleware in
  `mineru/parser/api_server.py` enforces exact equality
  (`Authorization: Bearer <key>`) on all non-public paths (public paths:
  `/v1/health`, `/v1/models`, `/v1/models/*`, `/v1/tiers`, `/openapi*`,
  `/docs*`, `/redoc*`)
  (<https://github.com/opendatalab/mineru/blob/master/mineru/parser/api_server.py>).
- Clients must only send `Authorization` to same-origin API requests and
  must not forward it on redirects to signed object-storage URLs
  (<https://github.com/opendatalab/mineru/blob/master/docs/en/usage/tasks.md>).

### 1.3 Legacy Self-Hosted MinerU 2.x/3.x (`mineru-api`)

Older self-hosted deployments run `mineru-api` (`mineru/cli/fast_api.py`),
which exposed `POST /file_parse` (`multipart/form-data` accepting `files`
list, `backend`, `return_md`, `return_middle_json`,
`return_content_list`, `return_model_output`, `return_images`, and
`response_format_zip`). MinerU 4.1 explicitly **removed** `/file_parse`
and `/tasks` in favor of `/v1/tasks` and `/v1/file_parse`, and rejects
the removed `include_model_output` option with HTTP `400`
(<https://github.com/opendatalab/mineru/blob/master/docs/en/reference/migration_4_1.md>,
<https://github.com/opendatalab/mineru/blob/master/docs/en/usage/cli_tools.md>).

---

## 2. Input Constraints and File/Page Limits

### 2.1 Supported Formats: PDF vs. Single-Page Image vs. Cropped Region

| Input Kind | MinerU Cloud v4 (`mineru.net`) | Self-Hosted 4.x (`/v1/tasks`, `/v1/file_parse`) |
|---|---|---|
| PDF | `.pdf` (supports `page_ranges`) | `.pdf` (supports `page_range`: `1-5,8,r3-r1`, `all`) |
| Raster images | `.png`, `.jpg`, `.jpeg`, `.jp2`, `.webp`, `.gif`, `.bmp` | `.png`, `.jpg`, `.jpeg`, `.webp`, `.gif`, `.bmp`, `.tiff`, `.jp2` |
| Office / Web / Ebook | `.doc`, `.docx`, `.ppt`, `.pptx`, `.xls`, `.xlsx`, `.html` | `.doc/x`, `.ppt/x`, `.xls/x`, `.rtf`, `.odt/s/p`, `.epub`, `.ofd`, `.html/mhtml`, `.csv/tsv` |
| Cropped Region image | **Not natively supported** | **Not natively supported** |

**Critical image-handling behavior (verified in source):**

- MinerU treats every raster image as a **single-page document**. In
  `MinerUParser._PreparedInput` (`mineru/parser/mineru_parser.py`) and
  `cli/common.py`, input bytes matching `IMAGE_EXTENSIONS` are wrapped
  into an internal 1-page PDF via `images_bytes_to_pdf_bytes()` before
  entering layout detection (`PP-DocLayoutV2`), OCR, formula, and table
  pipelines
  (<https://github.com/opendatalab/mineru/blob/master/cli/common.py>,
  <https://deepwiki.com/opendatalab/MinerU/2.1-parser-contracts:-documentparser-and-parseresult>).
- Passing `page_range` for any non-PDF format (including images) fails
  on self-hosted 4.x with `400 page_range_invalid`
  (<https://deepwiki.com/opendatalab/MinerU/2.1-parser-contracts:-documentparser-and-parseresult>).
- **Cropped Region images:** Neither `mineru.net` nor self-hosted
  MinerU provides a region-level or crop-level OCR endpoint that skips
  page layout segmentation. Submitting a tightly cropped **Region**
  (for example, one paragraph, table cell, or caption snippet) still
  runs full-page layout analysis and reading-order grouping, which can
  misclassify isolated fragments or drop surrounding context.

### 2.2 Size, Page, and Batch Limits

| Limit | Cloud Precision v4 (`mineru.net`) | Cloud Agent (`v1/agent`) | Self-Hosted 4.x (`/v1/tasks`) |
|---|---|---|---|
| Max file size | **200 MB** (209,715,200 bytes) | **10 MB** | No hardcoded limit in API spec (bounded by RAM/disk/proxy) |
| Max pages/file | **200 pages** (up to **600 pages** in newer v4 tiers; version/plan-dependent) | **20 pages** | No hardcoded limit in API spec |
| Max files/batch | **200 files** (`/file-urls/batch`); **50 URLs** (`/extract/task/batch` docs) | **1 file** (no batch) | **1–100 files** per `POST /v1/tasks` |
| Daily high-priority quota | **1,000–2,000 pages/day** (varies across doc revisions; overflow deprioritized) | IP rate-limited | Unbounded (hardware/worker concurrency) |
| Upload URL TTL | Pre-signed OSS expiry | Pre-signed OSS expiry | **3,600 seconds** (not renewed by polling) |
| Filename rules | Must retain valid extension; long (>128 char) names reported fragile | Must retain extension | Basename 1–1024 chars; no paths (`../`), `:`, `\`, or control chars |

Sources: <https://mineru.net/apiManage/docs>,
<https://github.com/opendatalab/mineru/blob/master/tests/unittest/test_remote_usage.py>,
<https://github.com/opendatalab/mineru/blob/master/docs/en/usage/tasks.md>.

*Uncertainty note:* `mineru.net` documentation across revisions states
both `200 pages` and `600 pages` per file, and both `1,000` and `2,000`
daily high-priority pages; the remote usage contract test fixture in
`opendatalab/MinerU` (`tests/unittest/test_remote_usage.py`) reflects
`max_pages_per_file: 200`, `max_file_size_bytes: 209715200`,
`max_files_per_job: 200`, `max_concurrent_jobs: 500`, and
`max_file_retention_days: 30`.

---

## 3. Job Lifecycle, Webhooks, Rate Limits, and Error Codes

### 3.1 Sync vs. Async Execution

- **MinerU Cloud v4 & Agent v1:** Strictly **asynchronous** (submit or
  request upload URL -> optional `PUT` upload -> poll status or receive
  webhook callback -> download result ZIP / Markdown).
- **Self-hosted 4.x `POST /v1/tasks`:** Strictly **asynchronous**.
  Returns HTTP `202` with `task_id` and per-file `file_id` entries
  (plus `upload` objects for files requiring
  `PUT /v1/tasks/{task_id}/uploads/{file_id}` with
  `Content-Type: application/octet-stream`, *not* multipart).
- **Self-hosted 4.x `POST /v1/file_parse`:** **Sync-with-timeout**
  (`wait_timeout`, `0..3600`, default `3600` seconds). If parsing finishes
  within `wait_timeout`, it returns HTTP `200` with raw attachment bytes;
  if `wait_timeout=0` or the wait expires, it returns HTTP `202` with a
  `StatusResponse` (<https://github.com/opendatalab/mineru/blob/master/docs/en/usage/file_parse.md>).

### 3.2 Task States and Progress

- **MinerU Cloud v4 (`/api/v4/extract/task/{task_id}`):**
  - States: `waiting-file`, `uploading`, `pending`, `running`,
    `converting`, `done`, `failed`.
  - When `running`, `data.extract_progress` reports `extracted_pages`,
    `total_pages`, and `start_time`.
  - When `done`, `data.full_zip_url` gives the result ZIP URL.
- **Self-hosted 4.x (`GET /v1/tasks/{task_id}`):**
  - Parent `status`: `waiting-file`, `pending`, `running`, `completed`,
    `partial`, `failed`, `canceled`.
  - Per-file `files[].status`: same states except `partial`.
  - `progress`: `{completed, failed, total}`.
  - Each completed file provides its own `files[].result_url` (usually
    `/v1/files/{file_id}/content`) plus `files[].parse` (`tier`,
    `duration_ms`, `parser_version`). There is **no** combined batch ZIP
    or top-level `result_url`
    (<https://github.com/opendatalab/mineru/blob/master/docs/en/usage/tasks.md>).

### 3.3 Webhooks (MinerU Cloud v4 Only)

- Self-hosted MinerU 4.x has **no** webhook/callback mechanism; clients
  must poll `GET /v1/tasks/{task_id}` or use `POST /v1/file_parse`.
- MinerU Cloud v4 (`POST /api/v4/extract/task`, `/extract/task/batch`,
  `/file-urls/batch`) supports optional `callback` (HTTPS URL) and
  `seed` (random string).
- On completion, MinerU sends an HTTP `POST` (UTF-8 JSON) with a
  `checksum` computed as `SHA256(uid + seed + content)` so the receiver
  can verify payload integrity.
- If the webhook does not return HTTP `200`, MinerU retries up to **5
  times** (<https://mineru.net/apiManage/docs>).

### 3.4 Rate Limits and Error Codes

**MinerU Cloud (`mineru.net`):**

- Exceeding IP/request limits returns HTTP `429 Too Many Requests` (both
  Agent Lightweight API and rate-limited Precision endpoints).
- JSON responses use `code` (`0` = success, `msg`, `trace_id`, `data`):
  - Auth: `A0202` (invalid/malformed token or missing `Bearer ` prefix),
    `A0211` (expired token).
  - Request/Server: `-500` (parameter error), `-10001` (service error),
    `-10002` (invalid request parameter format).
  - File/Task: `-60001` (failed to generate upload URL), `-60002`
    (unsupported/unmatched file format), `-60003` (file read failed),
    `-60004` (empty file), `-60005` (file size exceeded), `-60007`
    (model service temporarily unavailable), `-60008` (URL read timeout),
    `-60009` (task queue full), `-60010` (parsing failed), `-60012`
    (task not found), `-60013` (no permission for task), `-60014`
    (cannot delete running task), `-60015` / `-60016` (format conversion
    failed), `-60019` (daily HTML quota exhausted), `-60020` (file split
    failed).

**Self-hosted MinerU 4.x (`/v1/*`):**

- Request-level errors return non-2xx HTTP status with
  `{"error": {"code": "...", "message": "...", "param": "..."}}` (no
  `type` field).
- Documented HTTP/code pairs (`docs/en/usage/tasks.md`):
  - `400`: `invalid_request`, `page_range_invalid`,
    `upload_size_mismatch`, `file_hash_mismatch`, `upload_interrupted`
  - `401`: `invalid_api_key`
  - `404`: `task_not_found`, `upload_not_found`
  - `409`: `task_already_terminal`, `file_already_terminal`
  - `410`: `upload_expired`
  - `415`: `invalid_request` (when `POST /v1/tasks` is not JSON)
  - `503`: `quality_tier_unavailable`, `server_shutting_down`, or model
    preload codes.
- Per-file parsing/download failures are reported in `files[].error`
  inside an HTTP `200` `GET /v1/tasks/{task_id}` payload; HTTP `200` does
  not imply all files succeeded.
- `result_packaging_failed` occurs if any requested format in
  `output_formats` fails during packaging.

---

## 4. Raw Output Schemas

### 4.1 Archive Files Across Surfaces

| Surface | Output Artifacts (`default` / non-HTML) |
|---|---|
| MinerU Cloud v4 (`full_zip_url`) | `full.md`, `content_list.json`, `layout.json`, `model.json`, `images/` (plus optional `extra_formats`: `docx`, `html`, `latex`) |
| MinerU Cloud Agent (`markdown_url`) | Single Markdown file (`full.md`) only |
| Self-hosted 4.x `/v1/tasks` (`default`) | ZIP containing `markdown.md`, `middle_json.json`, `structured_content.json`, `images/` (plus optional `docx`, `html`, `latex` flat in ZIP) |
| Self-hosted 4.x Python/CLI `mineru.render` | Can additionally render `content_list` (V1) and `content_list_v2` (V2) from `middle_json.json` |

*Key API contract difference:* Self-hosted 4.x `/v1/tasks` does **not**
serve `content_list.json` or `model.json` over HTTP (`ModelJson` is
internal and `include_model_output` returns `400`). Clients consuming
self-hosted 4.x HTTP APIs receive `middle_json.json` and
`structured_content.json` instead, whereas `mineru.net` Cloud v4 still
delivers `layout.json`, `model.json`, and `content_list.json`
(<https://github.com/opendatalab/mineru/blob/master/docs/en/usage/tasks.md>,
<https://github.com/opendatalab/mineru/blob/master/mineru/render/contracts.py>,
<https://mineru.net/apiManage/docs>).

### 4.2 Bounding-Box Coordinate Systems

All MinerU bounding boxes use top-left origin `[x0, y0, x1, y1]` (left,
top, right, bottom), **but the scale depends on the schema/file**:

1. **`middle_json.json` (MinerU 4.x `docvortex.middle`,
   `schema_version: "2.0"`):**
   - `bbox` values are **normalized floats in `[0.0, 1.0]`** relative to
     page width and height
     (<https://github.com/opendatalab/mineru/blob/master/mineru/render/_internal/content_list/common.py>,
     <https://deepwiki.com/opendatalab/MinerU/2.2-middle_json-schema-2.0>).
   - For PDF inputs, `extensions.docvortex_layout.pages[]` supplies
     `page_idx`, `width_pt`, `height_pt`, and optional
     `image_rotations` sharing the same orientation as `bbox`
     (<https://github.com/opendatalab/mineru/blob/master/docs/en/reference/output_files.md>).
2. **`content_list.json` (V1 and V2, including `mineru.net` Cloud):**
   - `bbox` values are **normalized integers in `[0, 1000]`**, computed
     directly by `normalize_bbox()` as `[int(v * 1000) for v in bbox]`
     (<https://github.com/opendatalab/mineru/blob/master/mineru/render/_internal/content_list/common.py>).
   - To convert back to source **Page** pixel coordinates `(W, H)`:
     `px = round(coord * dimension / 1000)` (or `coord * dimension` for
     `[0.0, 1.0]` `middle_json.json`).
3. **Legacy MinerU `<=3.4.5` `middle.json` (`pdf_info` / `layout.json`):**
   - Pages use `page_size: [width_pt, height_pt]` and `para_blocks` /
     `preproc_blocks` with `bbox` in **PDF points (72 DPI)**
     (<https://github.com/opendatalab/mineru/blob/master/mineru/backend/postprocess/legacy_schema_adapter.py>).
   - *Uncertainty note:* `mineru.net` v4 documentation names `layout.json`
     and `model.json` inside `full_zip_url` without publishing a formal
     OpenAPI/JSON Schema for `layout.json`; treat `layout.json` as
     version-dependent (check whether `pdf_info` vs
     `schema: "docvortex.middle"` is present before parsing).

### 4.3 Reading Order, Block Types, and Content Conventions

**Reading order:**

- In `middle_json.json` (Schema 2.0), `pages[]` is ordered by `page_idx`
  (0-based), and each page's `blocks[]` is ordered in reading sequence
  with unique, strictly increasing `index` integers.
- In `content_list.json` V1, the JSON root is a flat `list[dict]` in
  document reading order across pages, with `page_idx` (0-based) and
  `bbox` on each item. In `content_list_v2.json`, items are grouped per
  page (`list[list[dict]]`).

**Block types and semantic representations:**

| Concept | `middle_json.json` (Schema 2.0) | `content_list.json` V1 (`mineru/render/_internal/content_list/v1.py`) |
|---|---|---|
| Body paragraph | `text` (`content: list[InlineSpan]`) | `{"type": "text", "text": "..."}` |
| Document / section heading | `doc_title`, `paragraph_title` (with `level`) | `{"type": "text", "text": "...", "text_level": <int>}` (V2 uses `"type": "title"`) |
| List / bibliography | `list` (optional `sub_type: "ref_text"`) | `{"type": "list", "sub_type": "text" \| "ref_text", "list_items": [...]}` |
| Index / TOC | `index` | `{"type": "index", "list_items": [...]}` |
| Table | `table` container (`table_body`, `table_caption`, `table_footnote`) | `{"type": "table", "img_path": "...", "table_body": "<table>...</table>", "table_caption": [...], "table_footnote": [...]}` |
| Figure / image | `image` container (`image_body`, `image_caption`, `image_footnote`) | `{"type": "image", "img_path": "...", "image_caption": [...], "image_footnote": [...]}` |
| Chart / Code | `chart`, `code` (`code_body` / `algorithm_body`) | Dispatched via `_render_chart` / `_render_code` |
| Display equation | `equation` (`content` stores LaTeX string) | `{"type": "equation", "img_path": "...", "text": "<latex>", "text_format": "latex"}` |
| Inline math | `EquationInlineSpan` (LaTeX without outer `$`/`\(`) | Rendered inside `text` with configured `latex_delimiters` |
| Page footnote | `page_footnote` | `{"type": "page_footnote", "text": "..."}` |
| Page chrome | `header`, `footer`, `page_number`, `aside_text` | `{"type": "<type>", "text": "..."}` (V2 prefixes `page_header`, `page_footer`, `page_aside_text`) |

Sources: <https://github.com/opendatalab/mineru/blob/master/mineru/render/_internal/content_list/v1.py>,
<https://github.com/opendatalab/mineru/blob/master/mineru/render/_internal/content_list/v2.py>,
<https://deepwiki.com/opendatalab/MinerU/2.2-middle_json-schema-2.0>.

**Important edge cases in tables, math, and captions:**

- **Tables:** `table_body` emits raw HTML (`<table>...</table>` with
  `rowspan`/`colspan` preserved; empty cells normalized to `<td></td>`
  in `slanet_plus` matcher).
- **Display equations in `flash` tier:** In MinerU 4.x, `flash` mode
  (both TXT and OCR) intentionally clears display equation `content` and
  retains only `bbox`, orientation, cropped equation image, and equation
  number region. Use `standard` or `advanced` tiers when LaTeX text for
  display equations is required
  (<https://github.com/opendatalab/mineru/blob/master/docs/en/reference/output_files.md>).
- **Captions and footnotes:** In Schema 2.0 `MiddleJson` and
  `content_list.json`, `image_caption`, `image_footnote`,
  `table_caption`, and `table_footnote` are attached inside the parent
  `image` or `table` unit rather than appearing as standalone `text`
  blocks, whereas `page_footnote` is a top-level page block.

---

## 5. Implications for ShiroReader v1

1. **Full-page upload only (no cropped-Region re-OCR via MinerU):**
   Because MinerU wraps any raster image into a 1-page PDF and runs
   full-page `PP-DocLayoutV2` segmentation, ShiroReader v1 should submit
   full **Page** images (PNG/JPEG) or multi-page source PDFs to MinerU,
   never cropped **Region** snippets. If a user draws or edits a single
   **Region** manually and needs re-OCR of just that crop, route that to
   a crop-capable OCR provider rather than MinerU.
2. **Batching and tier defaults:**
   - For **MinerU Cloud v4**, use `POST /api/v4/file-urls/batch` (up to
     200 files, <=200 MB, <=200 pages/file) + raw `PUT` (no extra
     headers) + `GET /api/v4/extract-results/batch/{batch_id}` polling,
     selecting `model_version="vlm"` or `"pipeline"` (not Agent
     Lightweight, which lacks bounding-box JSON).
   - For **self-hosted MinerU 4.x**, use `POST /v1/tasks` + raw `PUT` +
     `GET /v1/tasks/{task_id}` + `GET /v1/files/{file_id}/content`,
     defaulting `tier="standard"` (avoiding `flash` because `flash`
     drops display-equation LaTeX strings) and keeping
     `output_formats=["default"]`.
3. **Dual-schema parser for raw JSON:**
   ShiroReader's MinerU adapter must inspect the downloaded ZIP and
   support both:
   - `middle_json.json` (`schema == "docvortex.middle"`): read `bbox`
     as `[0.0, 1.0]` floats, scale by **Page** pixel width/height, and
     preserve `InlineSpan` / `styles` / `EquationInlineSpan`.
   - `*_content_list.json` (from `mineru.net` Cloud v4): read `bbox` as
     `[0, 1000]` ints (`coord / 1000.0`), fallback-checking `layout.json`
     only if `content_list.json` is absent.
4. **Mapping MinerU block types to ShiroReader Regions:**
   - `text`, `list` -> body/list **Regions** (preserve `text_level` for
     `doc_title`/`paragraph_title` to seed **Book Structure** headings).
   - `table` -> table **Region** storing `table_body` HTML; emit
     `table_caption` and `table_footnote` as linked/adjacent **Regions**
     so users can edit captions independently while keeping table linkage.
   - `image` / `chart` -> figure **Region** referencing the cropped
     `images/*.jpg` asset plus extracted `image_caption`/`image_footnote`.
   - `equation` -> display math **Region** preserving `text` (LaTeX) and
     fallback `img_path`.
   - `page_footnote` -> footnote **Region**; `header`, `footer`,
     `page_number`, `aside_text` -> auxiliary/artifact **Regions**
     excluded from default **Book Structure** export unless opted in.
5. **Security and error handling:**
   - Only send `Authorization: Bearer` to the configured MinerU API
     origin; never forward it to pre-signed `upload.url` or `result_url`
     object-storage redirects.
   - Treat HTTP `200` on task polling as transport success only; inspect
     per-file `state`/`status` and handle `429` with exponential backoff
     plus jitter.
