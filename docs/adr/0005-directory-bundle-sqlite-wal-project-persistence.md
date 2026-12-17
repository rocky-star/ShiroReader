# Directory-bundle SQLite WAL Project persistence with hybrid assets

ShiroReader persists each **Project** as a `<BookName>.shiro/`
directory bundle pairing a single SQLite database in WAL mode
(`project.sqlite`) with content-addressed immutable **Source Images**
(keeping already-upright 8-bit `RGB`/`L` JPEGs verbatim as `.jpg` and
storing lossless, rasterized, or pixel-normalized scans as `.png`),
selective compressed raw **OCR Run** payloads, and disposable caches,
using implicit live persistence and a session-only in-memory Undo/Redo
stack. A directory bundle with SQLite WAL delivers atomic cross-**Page**
transactions, lazy per-**Page** loading, crash-safe background **OCR
Batch** commits, and direct OS-level image streaming across 500–1000+
**Page** books without multi-gigabyte archive rewrites or RAM blowup.

## Considered Options

- **Single monolithic archive (`.zip`) or all-BLOB SQLite file**:
  Multi-gigabyte scanned books (1–5 GB) make rewriting a `.zip` on save
  impractical and turn SQLite BLOB storage into a bottleneck for
  vacuuming, backups, and direct `Pillow`/`QImageReader` streaming.
- **Root `project.json` plus one JSON file per Page**: Human-readable,
  but lacks cross-**Page** atomic transactions for spread splits,
  **Page** deletions, `continues_from` **Region Links**, detached
  **Divisions**, and mid-flight **OCR Batch** commits, while slowing
  full-book queries and search.
- **Always lossless WebP or always lossless JPEG XL for Source Images**:
  Re-encoding already-JPEG scanned PDFs to lossless WebP inflates file
  size 5×–20×+, drops native 8-bit grayscale (`L` reloads as 3× RAM
  `RGB`), and hits a 16,383 px dimension cap. Lossless JPEG XL supports
  both bitstream JPEG transcoding and Modular lossless encoding, but
  requires a third-party native plugin (`pillow-jxl-plugin`), forces
  Python-side decoding before `QImage`, and silently inflates JPEGs if
  pixel-rotated before save.
- **Explicit `Ctrl+S` dirty-buffer save or persisted Undo logs**:
  Explicit save conflicts with durable background **OCR Batches** and
  **Source Image** ingestion when users discard unsaved edits, while
  persisting serialized Undo commands across sessions creates brittle
  schema-migration coupling when **Region** structures evolve.

## Consequences

- `project.sqlite` uses normalized relational tables (`PRAGMA
  foreign_keys = ON`, `PRAGMA user_version`, `PRAGMA application_id`)
  with structured JSON payload columns, lazy per-**Page** hydration,
  serialized WAL writes (`BEGIN IMMEDIATE`, `busy_timeout = 5000`),
  strictly **Project**-relative or content-addressed references, and
  automatic pre-migration backups via SQLite's Online Backup API.
- Full-book search uses a strictly derived, rebuildable SQLite FTS5
  `trigram` index (`regions_fts`) with automatic substring fallback for
  1–2 character queries, supporting unsegmented Chinese/Japanese, Latin,
  and LaTeX math out of the box without native C tokenizer extensions.
- Prepared **Page** rendering uses a three-tier pipeline: persistent
  on-disk thumbnails (`cache/thumbs/`, marked with `CACHEDIR.TAG`),
  on-the-fly full-resolution materialization into a bounded ~512 MB RAM
  LRU cache with `current ± 2` async prefetch, and single-**Page**
  streaming for ingestion, MinerU chunking, and EPUB export.
- Deleting **Pages** or pruning unreferenced **OCR Runs** only removes
  database references during an active session so `Ctrl+Z` can restore
  them; unreferenced files in `assets/sources/` and `assets/ocr/` are
  reclaimed only via explicit **Compact Project**, which also respects
  assets referenced by retained lightweight metadata-only checkpoints in
  `backups/`.
