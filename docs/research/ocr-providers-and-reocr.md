# Alternative Online OCR APIs and Single-Region Re-OCR Options

This report evaluates contrasting online OCR APIs and lightweight
local fallback engines for ShiroReader. The analysis focuses on two
core workflows: full-**Page** layout parsing (extracting **Regions**,
semantic labels, reading order, tables, and mathematical formulas) and
single-image or cropped-**Region** re-OCR when a user repairs an
individual **Region**.

## Executive Comparison: Online OCR APIs

| Provider / Endpoint | Hosting & Auth | Layout **Regions** & Geometry | Reading Order | Tables | Math Formulas | Cropped-**Region** Re-OCR | Published Pricing |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **PaddleOCR `PP-StructureV3`** | Self-hosted PaddleX (`POST /layout-parsing`) or Baidu AI Studio async (`POST /api/v2/ocr/jobs`) | `parsing_res_list[]` with `block_label`, `block_bbox`, `block_content` (23 layout categories) | List order + `block_id` / `block_order` | HTML (`pred_html` in `table_res_list`) + cell boxes | LaTeX (`rec_formula` in `formula_res_list`; `$$...$$` in Markdown) | Accepts single image (`fileType: 1`); sub-pipelines target OCR/table/formula | Self-hosted Apache 2.0; AI Studio cloud pricing not verified |
| **PaddleOCR-VL (`PaddleOCR-VL-1.8`)** | Self-hosted PaddleX / vLLM+Triton or Baidu AI Studio async | `PP-DocLayoutV2`/`V4` predicts categories + quad/box `block_bbox` before 0.9B VLM crop OCR | D²RO reading order in `parsing_res_list` | HTML / Markdown grids (`save_to_html`, `save_to_markdown`) | Native LaTeX (`$$...$$`) | `use_layout_detection=False` runs `PaddleOCR-VL-0.9B` directly on a crop | Self-hosted Apache 2.0; third-party VLM gateways ~$0.02–$0.80 / 1M tokens |
| **DeepSeek-OCR (`DeepSeek-OCR` / `-2`)** | Open weights via vLLM (`chat/completions` + `image_url`) | `<\|ref\|>label<\|/ref\|><\|det\|>[[x1,y1,x2,y2]]<\|/det\|>` normalized `0–999` | Implicit in token stream order | HTML `<table>`/`<td>` or Markdown | LaTeX (`\[...\]`) | `<image>\nFree OCR.` omits grounding tags for clean crop text | Self-hosted GPU cost |
| **DeepSeek Hosted OCR (`/v1/tools/ocr`)** | Managed DeepSeek API (`multipart/form-data`) | `purpose="rich_layout_recognition"` (exact box schema unverified) | Per-page `pages[].text` (Markdown) | Markdown in `pages[].text` | Markdown/LaTeX in `pages[].text` | Accepts single image (`PNG`/`JPEG`/`WebP`/etc.) | `$0.225 / 1,000 pages` |
| **OpenAI-Compatible VLM Endpoints** | OpenAI (`chat/completions`), vLLM, or compatible hosts | Prompted `json_schema` `box_2d` (precision varies by model/aspect ratio) | Schema array or generated Markdown order | Prompted Markdown or HTML | Prompted LaTeX (`$...$` / `$$...$$`) | Strong fit: prompt directly for prose, table, or LaTeX on cropped image | Varies by VLM token pricing |
| **Mistral OCR (`POST /v1/ocr`)** | Managed Mistral API (`mistral-ocr-4-1` / `2512`) | `include_blocks=true` returns `pages[].blocks[]` with 13 `type` values + pixel coords | `blocks[]` returned in reading order | `pages[].tables[]` (`markdown` or `html`) via `table_id` | LaTeX; blocks tagged `type: "equation"` | Accepts `document: {"type": "image_url", ...}` (URL or base64 data URI) | `$4 / 1k pages` (`ocr-4-1`), `$2 / 1k` (`ocr-2512`); 50% off Batch |
| **Azure Document Intelligence (`prebuilt-layout`)** | Managed Azure Foundry (`api-version=2024-11-30`, LRO) | `paragraphs[]` (`role`), `tables[]`, `figures[]` with `boundingRegions` polygons | `content` + `spans[]` offsets (page-scoped) | `tables[]` with `cells[]`, row/col spans, headers | Requires `features=formulas` (`formulas[]` LaTeX `inline`/`display`) | Accepts single images, but async LRO + per-page billing are heavy | `$10.00 / 1,000 pages` (S0); F0 free 500 pages/mo (2 pages/doc max) |
| **Mathpix (`POST /v3/text`)** | Managed Mathpix OCR API | `include_line_data=true` gives `line_data[]` (`type`, 4-pt `cnt`, tree IDs) | Hierarchical `id` / `parent_id` / `children_ids` | HTML, TSV, Markdown, XLSX (handles math in cells) | Native LaTeX (`latex_styled`, `\(..\)`, `\[..\]`) & AsciiMath | Built specifically for single-image / cropped-**Region** STEM & text OCR | `$0.002 / image` (`<=1M`), `$0.0015` (`>1M`); `$19.99` activation fee |

## Detailed Online OCR Provider Findings

### 1. PaddleOCR (`PP-StructureV3` and `PaddleOCR-VL`)

PaddleOCR v3.x exposes two complementary document-parsing pipelines: the
modular `PP-StructureV3` pipeline and the VLM-hybrid `PaddleOCR-VL`
pipeline (latest `PaddleOCR-VL-1.8`). Both can be deployed synchronously
via PaddleX serving (`POST /layout-parsing`, accepting base64 or URL
`file` plus `fileType: 1` for images and `0` for PDFs) or invoked
through Baidu AI Studio's hosted asynchronous job API
(`POST https://paddleocr.aistudio-app.com/api/v2/ocr/jobs` with
`model="PP-StructureV3"` or `"PaddleOCR-VL-1.8"`).

- **Layout Regions and reading order**: Both pipelines return
  `result.layoutParsingResults[]` over HTTP (wrapping `prunedResult` and
  `markdown`). Inside `prunedResult`, `parsing_res_list` is an ordered
  list of **Region** dicts sorted in restored reading order, carrying
  `block_label`, `block_bbox`, `block_content`, `block_id`, and
  `block_order`. The underlying layout detector covers 23 document
  categories (`document title`, `paragraph title`, `text`, `page number`,
  `abstract`, `table of contents`, `references`, `footnotes`, `header`,
  `footer`, `algorithm`, `formula`, `formula number`, `image`, `table`,
  `table title`, `chart`, `chart title`, `seal`, `header image`,
  `footer image`, and `sidebar text`). `PaddleOCR-VL-1.8` pairs
  `PP-DocLayoutV4`—which predicts categories, quadrilateral boundaries,
  deformation hints, and D²RO reading order in one forward pass—with the
  `PaddleOCR-VL-0.9B` recognizer.
- **Tables and math formulas**: `PP-StructureV3` outputs structured table
  predictions in `table_res_list` (`pred_html` HTML markup,
  `cell_box_list`, and per-cell `table_ocr_pred`) and formula strings in
  `formula_res_list` (`rec_formula` LaTeX, `rec_polys`,
  `formula_region_id`). Markdown recovery serializes tables as HTML and
  equations as `$$...$$` blocks.
- **Single-Region re-OCR**: Passing a cropped **Region** image works via
  `fileType: 1`. Crucially, the `PaddleOCR-VL` docs explicitly recommend
  disabling layout detection (`use_layout_detection=False`) when running
  on pre-cropped or non-standard inputs so `PaddleOCR-VL-0.9B` runs
  directly without re-segmenting the crop.
- **Gap**: Official per-page pricing tiers for Baidu AI Studio's hosted
  `paddleocr.aistudio-app.com` endpoint were not verified in retrieved
  documentation.

Sources:
[PP-StructureV3 Guide](https://github.com/paddlepaddle/paddleocr/blob/main/docs/version3.x/pipeline_usage/PP-StructureV3.en.md),
[PaddleOCR-VL Guide](https://github.com/paddlepaddle/paddleocr/blob/main/docs/version3.x/pipeline_usage/PaddleOCR-VL.en.md),
[PaddleOCR-VL FAQ](https://github.com/paddlepaddle/paddleocr/blob/main/docs/version3.x/algorithm/PaddleOCR-VL/PaddleOCR-VL.en.md),
[PaddleOCR-VL-1.8 Architecture](https://github.com/paddlepaddle/paddleocr/blob/main/docs/version3.x/algorithm/PaddleOCR-VL/PaddleOCR-VL-1.8.en.md),
[Layout Categories](https://github.com/paddlepaddle/paddleocr/blob/main/docs/version3.x/pipeline_usage/seal_recognition.en.md),
[Markdown Recovery](https://github.com/paddlepaddle/paddleocr/blob/main/ppstructure/recovery/recovery_to_markdown.py),
[Baidu AI Studio Async API](https://aistudio.baidu.com/index.html#/help/doc?help_id=3616).

### 2. DeepSeek-OCR and OpenAI-Compatible VLM OCR Endpoints

DeepSeek exposes two distinct paths alongside generic OpenAI-compatible
VLM endpoints:

- **Open-weights `DeepSeek-OCR` / `DeepSeek-OCR-2` via vLLM**: Integrated
  upstream in vLLM and queryable over an OpenAI-compatible
  `/v1/chat/completions` server with `image_url`. Prompt prefixes govern
  the output structure:
  - `<image>\n<|grounding|>Convert the document to markdown.` emits
    reading-ordered Markdown interleaved with grounding tags matching
    `<|ref|>(.*?)<|/ref|><|det|>(.*?)<|/det|>`. Coordinates are Python
    list literals `[[x1, y1, x2, y2], ...]` normalized to `0–999`
    (`int(x / 999 * image_width)`).
  - `<image>\nFree OCR.` omits layout/grounding tokens and returns clean
    transcribed text, making it well suited for cropped single-**Region**
    re-OCR.
  - Tables render as HTML `<table>`/`<td>` or Markdown, and display math
    uses LaTeX (`\[...\]`). Over an OpenAI-compatible vLLM endpoint,
    callers must pass `extra_body={"skip_special_tokens": False, ...}`
    and configure `NGramPerReqLogitsProcessor` with `whitelist_token_ids`
    `{128821, 128822}` (`<td>`, `</td>`) so special grounding tags survive
    and repeated table cells are not suppressed.
- **DeepSeek Hosted OCR API (`POST https://api.deepseek.com/v1/tools/ocr`)**:
  Accepts `multipart/form-data` with `file` (up to 100 MiB, 1,000 pages,
  180s total timeout) and `purpose` set to `"text_recognition"` or
  `"rich_layout_recognition"`, returning `pages[].text` in Markdown at a
  flat `$0.225 / 1,000 pages`. *Gap*: whether `rich_layout_recognition`
  returns separate bounding-box JSON fields inside `pages[]` or encodes
  structure solely inside `pages[].text` was not verified from primary
  docs.
- **Generic OpenAI-compatible VLM endpoints**: Standard Chat Completions
  (`image_url` + `response_format` JSON Schema via Structured Outputs)
  work cleanly for cropped-**Region** re-OCR—returning Markdown, HTML
  tables, or LaTeX formulas reliably on frontier VLMs. However,
  full-**Page** bounding-box localization relies on prompted `box_2d`
  coordinates whose pixel fidelity varies with model tier, image
  tiling, and aspect ratio.

Sources:
[DeepSeek-OCR Repo](https://github.com/deepseek-ai/deepseek-ocr/blob/main/README.md),
[DeepSeek-OCR Config](https://github.com/deepseek-ai/deepseek-ocr/blob/main/DeepSeek-OCR-master/DeepSeek-OCR-vllm/config.py),
[Entry Scripts Reference](https://github.com/deepseek-ai/deepseek-ocr/blob/main/_autodocs/api-reference/entry-scripts.md),
[N-Gram Processor](https://github.com/deepseek-ai/deepseek-ocr/blob/main/_autodocs/api-reference/ngram_norepeat.md),
[DeepSeek-OCR-2 Repo](https://github.com/deepseek-ai/deepseek-ocr-2),
[DeepSeek-OCR Paper (arXiv:2510.18234)](https://arxiv.org/abs/2510.18234),
[DeepSeek API Docs](https://api-docs.deepseek.com/),
[OpenAI Structured Outputs + Vision](https://platform.openai.com/docs/guides/structured-outputs).

### 3. Mistral OCR (`POST https://api.mistral.ai/v1/ocr`)

Mistral's managed OCR service (`mistral-ocr-4-1` / `mistral-ocr-latest`
at `$4 / 1,000 pages` and `mistral-ocr-2512` at `$2 / 1,000 pages`;
`mistral-ocr-2505` is deprecated with retirement on 2026-05-31) provides
first-class structured **Region** output alongside Markdown:

- **Layout Regions and reading order**: Setting `include_blocks=true`
  (documented as default `true` in `/v1/ocr`) populates `pages[].blocks[]`
  in **reading order**. Each block exposes `type` (`text`, `title`,
  `list`, `table`, `image`, `equation`, `caption`, `code`, `references`,
  `aside_text`, `header`, `footer`, `signature`), pixel coordinates
  (`top_left_x`, `top_left_y`, `bottom_right_x`, `bottom_right_y`), and
  `content`. Setting `confidence_scores_granularity="block"` adds
  `average_content_confidence_score`, `minimum_content_confidence_score`,
  and `block_type_confidence_score`.
- **Tables, math, and headers/footers**: `table_format` (`"markdown"` or
  `"html"`) populates `pages[].tables[]` linked by `table_id` on table
  blocks. Equations emit LaTeX and receive `type: "equation"`. Flags
  `extract_header` and `extract_footer` isolate running headers/footers
  into dedicated fields removed from body Markdown.
  `bbox_annotation_format` and `document_annotation_format` enforce
  strict JSON schemas on extracted figures
  (`pages[].images[].image_annotation`) and whole documents (`$5` / `$3`
  per 1,000 annotated pages).
- **Single-Region re-OCR**: Accepts single images directly via
  `document: {"type": "image_url", "image_url": "data:image/jpeg;base64,..."}`.
  Mistral documentation states native multilingual support including CJK
  and LaTeX formula transcription.

Sources:
[Mistral OCR Endpoint](https://docs.mistral.ai/api/endpoint/ocr),
[Basic OCR & Blocks](https://docs.mistral.ai/studio/document-processing/basic_ocr),
[Annotations](https://docs.mistral.ai/studio/document-processing/annotations),
[OCR 4.1 Model](https://docs.mistral.ai/models/ocr-4-1),
[OCR 3 (25.12)](https://docs.mistral.ai/models/ocr-3-25-12),
[Mistral Pricing](https://docs.mistral.ai/inference/pricing).

### 4. Azure AI Document Intelligence (`prebuilt-layout`)

Azure's `prebuilt-layout` (`api-version=2024-11-30`) delivers detailed
structural geometry but carries enterprise latency and cost:

- **Layout Regions and reading order**: Returns `AnalyzeResult` with
  top-level `content` (plain text or Markdown via
  `outputContentFormat=markdown`), `paragraphs[]` (each with `role`:
  `pageHeader`, `pageFooter`, `pageNumber`, `title`, `sectionHeading`,
  `footnote`, `formulaBlock`, plus `boundingRegions[]` polygons and
  `spans[]`), `figures[]`, and `sections[]`. Reading order is resolved
  page-by-page via character `spans[]` indexing into `content` (cross-page
  reading order is not bridged automatically).
- **Tables and math formulas**: `tables[]` provides `rowCount`,
  `columnCount`, and `cells[]` (`kind` distinguishing `columnHeader`,
  `rowHeader`, `stubHead`, `description`, `content`, with `rowSpan` /
  `columnSpan` and cell `boundingRegions`). Formula extraction requires
  explicitly requesting `features=formulas`
  (`DocumentAnalysisFeature.FORMULAS`), returning `formulas[]` (`kind`:
  `"inline"` or `"display"`, `value` in LaTeX, `polygon`, `span`,
  `confidence`) and `$...$` / `$$...$$` in Markdown mode.
- **Single-Region re-OCR fit**: Accepts single images, but asynchronous
  LRO polling (`begin_analyze_document`) and `$10.00 / 1,000 pages`
  pricing make it poorly suited for interactive single-**Region** crops.

Sources:
[Azure SDK Models](https://azuresdkdocs.z19.web.core.windows.net/python/azure-ai-documentintelligence/latest/azure.ai.documentintelligence.models.html),
[Azure Layout Example](https://azuresdkdocs.z19.web.core.windows.net/python/azure-ai-documentintelligence/latest/index.html),
[Azure Prebuilt Layout Docs](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/prebuilt/layout).

### 5. Mathpix (`POST https://api.mathpix.com/v3/text`)

Mathpix is specialized for STEM notation, equations, and complex tables:

- **Layout and single-Region design**: `v3/text` targets single images
  (URL, base64, or multipart) at `$0.002 / image` (`<=1M` images, plus
  `$19.99` activation fee; images exceeding 12 rows of text may bill at
  the `v3/pdf` rate of `$0.005 / page`). With `include_line_data=true`,
  `line_data[]` exposes `type` (`text`, `latex`, `diagram`, `table`),
  4-point polygon contours `cnt`, `conversion_output` flags, and tree
  links (`id`, `parent_id`, `children_ids`). However, `v3/text` treats the
  input as a single image and does not emit separate cropped figure URLs
  (which require `v3/pdf`).
- **Tables and math**: Leading accuracy on printed and handwritten math
  (`latex_styled`, `\(..\)`, `\[..\]`, AsciiMath) and complex tables
  containing inline math and merged cells (exportable as Markdown, HTML,
  TSV, or XLSX).

Sources:
[Mathpix Docs](https://docs.mathpix.com/#process-images),
[Mathpix Pricing](https://mathpix.com/pricing).

## Lightweight Local Fallbacks for Single-Region Re-OCR

When an offline or zero-cost local fallback is desired strictly for
re-OCRing a user-selected **Region** crop, **Tesseract** and **RapidOCR**
exhibit sharply different packaging and accuracy trade-offs:

| Dimension | Tesseract (`pytesseract` / `tesserocr`) | RapidOCR (`rapidocr` + `onnxruntime`) |
| --- | --- | --- |
| **Packaging & Dependencies** | `pytesseract` (~hundreds KB) requires external `tesseract` binary + Leptonica on `PATH` and spawns a subprocess per call; `tesserocr` binds `libtesseract` in-process via Cython (sdist ~58–80 KB; binary wheels exist for select platforms). Both require `.traineddata` files on disk. | Pure Python wheel (`rapidocr` ~27.3 MB) + `onnxruntime` (~27–50+ MB depending on OS/arch). Zero system binaries; fits `uv` + PySide6 packaging cleanly. Models auto-download from ModelScope or pre-fetch via `rapidocr download_models`. |
| **Model Footprint** | `tessdata_fast` (integer LSTM, distro default) or `tessdata_best` (float LSTM, slower, higher accuracy) per language pack. | Compact ONNX weights: PP-OCRv6 det is `1.83 MB` (`tiny`), `9.93 MB` (`small`), or `62.12 MB` (`medium`); mobile cls is `~0.56 MB`; PP-OCRv4/v5 rec models span tens of MB. |
| **Cropped-Region Controls** | Requires `--psm` tuning (`--psm 6` uniform block, `--psm 7` single line, `--psm 8` word, `--psm 11` sparse, `--psm 13` raw line). Official docs recommend adding a white border around tightly cropped regions. | Per-call `use_det`, `use_cls`, `use_rec`, `box_thresh`, `unclip_ratio`, `text_score`, `return_word_box`. **Critical**: `use_det=False` assumes a **single text line**; multi-line **Regions** must keep `use_det=True`. |
| **CJK & Vertical Text** | Supports `chi_sim`, `chi_tra`, `jpn`, `kor`, plus dedicated vertical models (`jpn_vert`, `chi_tra_vert`, `chi_sim_vert`) and `--psm 5`. Legacy LSTM accuracy lags modern neural OCR on dense or degraded scans. | Strong printed CJK accuracy: `PP-OCRv5` `ch` covers mixed Chinese/English/Japanese (`PP-OCRv4` has dedicated `japan`, `korean`, `chinese_cht`, `ch_doc`). However, `Cls` (`label_list=["0", "180"]`) only handles 0°/180° flips—not 90°/270° rotated or vertical CJK columns without explicit pre-rotation. |
| **Math Formulas** | **Not viable**: `equ.traineddata` is a legacy Tesseract 3.0x (`--oem 0`) model incompatible with LSTM-only `tessdata_fast`/`tessdata_best` and does not produce LaTeX. | **Not built-in**: standard PP-OCR pipelines treat math expressions as ordinary text lines and do not emit LaTeX (requires a separate formula model). |

Sources:
[Tesseract ImproveQuality](https://github.com/tesseract-ocr/tessdoc/blob/main/ImproveQuality.md),
[Tesseract Data Files](https://github.com/tesseract-ocr/tessdoc/blob/main/Data-Files.md),
[Tesseract tessdata_fast](https://github.com/tesseract-ocr/tessdoc/blob/main/Data-Files-in-tessdata_fast.md),
[Tesseract Installation](https://github.com/tesseract-ocr/tessdoc/blob/main/Installation.md),
[Tesseract AddOns](https://github.com/tesseract-ocr/tessdoc/blob/main/AddOns.md),
[RapidOCR Repo](https://github.com/rapidai/rapidocr/blob/main/README.md),
[RapidOCR Entrypoint](https://github.com/rapidai/rapidocr/blob/main/python/rapidocr/main.py),
[RapidOCR Usage](https://rapidai.github.io/RapidOCRDocs/latest/install_usage/rapidocr/usage/),
[RapidOCR Parameters](https://rapidai.github.io/RapidOCRDocs/latest/install_usage/rapidocr/parameters/),
[RapidOCR Model List](https://rapidai.github.io/RapidOCRDocs/latest/model_list/),
[RapidOCR PP-OCRv6 Det Benchmarks](https://rapidai.github.io/RapidOCRDocs/latest/blog/2026/06/17/rapidocr-%E9%9B%86%E6%88%90-pp-ocrv6-det-%E6%A8%A1%E5%9E%8B%E8%AE%B0%E5%BD%95/).

## Implications for ShiroReader Architecture

1. **Decouple full-Page parsing from single-Region re-OCR in the
   provider interface**:
   - Full-**Page** providers (`PP-StructureV3`, `PaddleOCR-VL`, Mistral
     OCR with `include_blocks=true`, Azure `prebuilt-layout`, and
     grounded `DeepSeek-OCR`) should implement a `parse_page(image)`
     contract returning ordered **Regions** with normalized bounding
     polygons/boxes, mapped semantic types (`title`, `text`, `list`,
     `table`, `formula`, `figure`, `caption`, `header`, `footer`,
     `aside`), and type-specific payloads (HTML/Markdown for tables,
     LaTeX for formulas).
   - Coordinate normalization must abstract provider scales (`0–999`
     `[x1, y1, x2, y2]` in `DeepSeek-OCR`, pixel
     `top_left_x`..`bottom_right_y` in Mistral OCR, pixel `block_bbox`
     in PaddleOCR, and unit-scaled polygons in Azure) into ShiroReader's
     canonical **Page**-relative **Region** coordinates.
2. **Tailor single-Region re-OCR routing by Region semantic type**:
   - **Prose / mixed CJK Regions**: `Mistral OCR` (`image_url` +
     `include_blocks`), `PaddleOCR-VL` (`use_layout_detection=False`), or
     `DeepSeek-OCR` (`Free OCR.`) provide high-accuracy text recovery on
     cropped images without full-**Page** layout confusion.
   - **Formula Regions**: Route to `Mathpix /v3/text` (`$0.002 / crop`),
     `PaddleOCR-VL` (`use_layout_detection=False`), or an
     OpenAI-compatible VLM prompt requesting LaTeX.
   - **Table Regions**: Route to `PP-StructureV3` / `PaddleOCR-VL`,
     `Mistral OCR` (`table_format="html"`), or an OpenAI-compatible VLM
     prompt requesting HTML/Markdown tables.
   - Avoid routing single-**Region** crops to Azure Document Intelligence
     (`$10 / 1,000` per request + LRO polling) or `DeepSeek /v1/tools/ocr`
     if a lightweight synchronous single-image endpoint is available.
3. **Select RapidOCR as the default local fallback for prose Regions**:
   - `rapidocr` + `onnxruntime` installs cleanly via `uv` across Windows,
     macOS, and Linux without requiring users to install system
     `tesseract` binaries. Keep `use_det=True` when re-OCRing multi-line
     **Regions** (reserving `use_det=False` strictly for single-line
     selections), add optional 90°/270° rotation preprocessing for
     vertical CJK **Regions**, and explicitly gate `formula` and `table`
     **Regions** away from local fallback (or warn the user that local
     fallback outputs plain text rather than LaTeX or structured HTML).
   - Treat Tesseract only as an optional user-supplied external binary
     adapter (useful mainly if a user relies on `jpn_vert` /
     `chi_tra_vert` offline without cloud access).
