# Split OCR protocols and adaptive chunked MinerU batches

ShiroReader models OCR engines through a single capability-flagged
adapter registry exposing separate full-**Page** (`PageOCR`) and
single-**Region** (`RegionOCR`) protocols, configured via named **OCR
Profiles** whose secrets are resolved strictly through a
`CredentialResolver` seam with same-origin-only `Authorization` headers.
In v1, full-**Page** OCR ships **MinerU Cloud v4** and **Self-hosted
MinerU 4.x** (submitting contiguous multi-**Page** runs as adaptive
bounded multi-**Page** PDF chunks conforming initially to MinerU's
200-**Page** / 200 MB limits, configurable down to `1` for single-image
uploads), orchestrated via polling-only durable **OCR Batches**, while
single-**Region** re-OCR routes padded crops to an **OpenAI-compatible
VLM** adapter or two optional prose-only local fallbacks (**RapidOCR**
and a thin user-supplied **Tesseract CLI** subprocess adapter).

## Considered Options

- **Monolithic provider interface or routing tight crops to MinerU**:
  Rejected because MinerU wraps every raster image into a 1-page PDF and
  runs full-page `PP-DocLayoutV2` layout segmentation, which
  misclassifies or fragments isolated **Region** crops, while VLM and
  local engines lack MinerU's full-**Page** structured layout geometry.
- **Always uploading one prepared Page image per file to MinerU**:
  Isolates failures per **Page** and avoids MinerU's default
  `cross_page_table_merge`, but consumes per-minute submission and daily
  file-count quotas on MinerU Cloud (such as 50 files/min and 5,000
  files/day) across 500–1000+ **Page** books. Keeping `pages_per_chunk`
  configurable down to `1` preserves per-**Page** image submission for
  single-**Page** runs, scattered selections, and self-hosted MinerU
  deployments seeking finer worker parallelism.
- **Legacy MinerU 2.x/3.x support or inbound MinerU Cloud webhooks**:
  MinerU 4.1 removed legacy `/file_parse` and `/tasks`, and an inbound
  HTTPS webhook listener is impractical for a desktop GUI behind NAT.
- **Skipping Tesseract CLI or forcing RapidOCR as a mandatory core
  dependency**: RapidOCR (`onnxruntime`) adds sizable wheels for users
  relying purely on online engines, so keeping it runtime-detected while
  including a minimal user-supplied **Tesseract CLI** adapter avoids
  bloated installs without sacrificing offline prose fallback choices.

## Consequences

- Full-**Page** MinerU adapters parse both `middle_json.json`
  (`[0.0, 1.0]`, self-hosted 4.x) and `*_content_list.json` (`[0, 1000]`,
  Cloud v4) into ShiroReader's 14 flat **Region** types and
  `caption_of`/`note_for` **Region Links**, defaulting live `figure`
  **Regions** to `page_crop`.
- Multi-**Page** PDF chunks report live `extracted_pages / total_pages`
  progress while running, commit all contained **Pages** as individual
  **Page**-scoped **OCR Runs** upon chunk completion (marking any
  **Page** whose prepared-image fingerprint changed mid-flight as stale
  without auto-applying), and bisect automatically down to per-**Page**
  images on permanent chunk failure.
- Single-**Region** re-OCR never submits tight crops to MinerU, enforces
  a **Region**-type-aware single-payload contract, and gates prose-only
  local fallbacks away from `formula` and `table` **Regions** by
  default.
