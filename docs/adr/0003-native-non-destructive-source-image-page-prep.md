# Native non-destructive page preparation over Source Images

ShiroReader v1 implements input ingestion and structural page
preparation natively with `pypdfium2`, `Pillow`, and `PySide6`—without
delegating to `scantailor-cli`—and models ingested raster assets as
immutable **Source Images** separated from **Pages** via two-stage
non-destructive transforms (source-level orientation and spread split,
followed by per-**Page** fine rotation and margin crop). Native Python
avoids external C++/Qt binary fragmentation (`scantailor-advanced` omits
a CLI and no fork ingests PDFs directly), per-page lossless PDF image
extraction preserves native scan pixels on image-only and searchable
scanned PDFs without resampling, and two-stage normalized transforms let
users adjust gutters, batch-apply odd/even margin crops across shifted
spreads, and refine prep after OCR without re-importing.

## Considered Options

- **External `scantailor-cli` delegation (full or hybrid)**: Rejected
  because ScanTailor Advanced does not ship a CLI binary, forks that
  keep a CLI have fragmented cross-platform packaging and regressions,
  and ScanTailor's 600 DPI 1-bit binarization targets print/DjVu rather
  than modern cloud/VLM OCR. Users needing cylindrical dewarping or
  adaptive binarization can still run ScanTailor Advanced externally and
  import its output image folder.
- **Baked rasterized Page images or single-stage per-Page crop rects**:
  Baking edits destructively blocks recovering from over-cropped margins
  or misplaced spread gutters; storing only a single flat crop rectangle
  per **Page** breaks odd/even batch margin cropping whenever individual
  spreads have slightly different gutter positions.
- **Always rasterize PDFs or link external files on disk**: Always
  rasterizing re-samples and degrades native image-only scanned PDFs,
  while linking external paths breaks **Project** portability when
  source files move.

## Consequences

- Each PDF page is inspected independently via `pypdfium2` to extract
  single full-page images losslessly (ignoring invisible OCR text layers
  and normalizing `/Rotate`) and falls back to configurable-DPI
  rasterization (default 300 DPI) on vector, tiled, MRC, or clipped
  pages; all ingested images are normalized to upright 8-bit `RGB` or
  `L` inside the **Project**.
- Editing rotation or margin crop on an already-OCRed **Page** marks
  prior **OCR Runs** stale via prepared-image fingerprint mismatch and
  mathematically remaps live **Region** bounding boxes (flagging clipped
  **Regions**); splitting or unsplitting an already-OCRed **Page**
  requires explicit confirmation.
- Deleting or excluding a **Page** preserves **Book Structure**
  **Divisions** in a **detached** state (per ADR-0002), cleans up or
  flags broken cross-page `continues_from` **Region Links**, and retains
  a split **Source Image** until no **Page** references it.
