# ScanTailor Forks and Pre-OCR Page Preparation Options

## Executive Summary

ShiroReader turns raw scanned book **Pages** into structured EPUBs via
online OCR APIs and visual layout editing. Choosing how to prepare raw
scans and PDFs before OCR is therefore a core v1 architecture decision.

Primary-source investigation shows that **delegating to an external
`scantailor-cli` binary is unsuitable as a ShiroReader v1 dependency**.
Most importantly, **ScanTailor Advanced**—the best-known maintained
fork—does **not** ship a standalone `scantailor-cli` executable
([`4lex4/scantailor-advanced` Issue #171](https://github.com/4lex4/scantailor-advanced/issues/171)).
Forks that retain a CLI (`scantailor-universal`,
`scantailor-experimental`, `scantailor-deviant`) use inconsistent binary
names, have uneven cross-platform packaging (especially on macOS), and
suffer occasional CLI regressions
([`scantailor-experimental` Issue #71](https://github.com/ImageProcessing-ElectronicPublications/scantailor-experimental/issues/71)).
Moreover, ScanTailor's 6-stage print/DjVu pipeline defaults to 600 DPI
1-bit binarization and margin padding, whereas modern cloud/VLM OCR
endpoints primarily need clean RGB/grayscale **Pages** with accurate
orientation, spread splitting, border cropping, and page ordering.

For ShiroReader v1, a **lightweight native Python/PySide6 pipeline**
built on **`pypdfium2`** (Apache-2.0 / BSD-3-Clause, ~3.5–5 MB wheel)
for PDF rasterization, **Pillow** (`PIL`) for EXIF normalization and
lossless crop/rotate/split transforms, and **PySide6**
(`QGraphicsView`/`QImage`) for interactive review gives full
cross-platform reliability with zero external binary friction. Users who
need heavy cylindrical dewarping or adaptive binarization for badly
degraded scans can still run ScanTailor Advanced externally and import
its output image folder into a ShiroReader **Project**.

---

## 1. ScanTailor Ecosystem and Maintained Forks

The original **ScanTailor** project (`scantailor/scantailor`, GPLv3,
C++/Qt) was created by Joseph Artsimovich and later maintained by Nate
Craun. Its last tagged upstream releases were `RELEASE_0_9_12` (April
18, 2016) and `RELEASE_0_9_12_1` (May 2, 2016), and the repository was
archived read-only on November 29, 2020
([`scantailor/scantailor` Releases](https://github.com/scantailor/scantailor/releases)).
Because upstream stalled, development fragmented across several
community forks:

- **ScanTailor Advanced (`4lex4/scantailor-advanced` and community
  continuations)**: Merged features from *Featured* and *Enhanced*,
  adding auto-margins, mixed-mode picture shape handling, and modern
  thresholding. Official tagged releases on `4lex4/scantailor-advanced`
  stopped around `v1.0.16` (July 16, 2018) and `2019.8.16_EA` (August
  16, 2019), after which `4lex4`'s upstream commits slowed
  ([`4lex4/scantailor-advanced` Releases](https://github.com/4lex4/scantailor-advanced/releases)).
  Community continuations under
  [`vigri/scantailor-advanced`](https://github.com/vigri/scantailor-advanced/releases)
  and
  [`ScanTailor-Advanced/scantailor-advanced`](https://github.com/ScanTailor-Advanced/scantailor-advanced/releases)
  (tracked alongside [`scantailor.net`](https://scantailor.net/) and
  [SourceForge](https://sourceforge.net/projects/scantailor-advanced/))
  continued through `v1.0.17`–`v1.0.19` (2022–2023), `v1.1.1` (April
  2026), and `v1.2.0`/`v1.2.1` (May 2026), adding Qt6 support,
  Wayland/X11 fixes, oblique deskew, relative `.ScanTailor` project
  paths, and Linux AppImage/`.deb` builds (renaming the Linux binary to
  `scantailor-advanced`).
- **ScanTailor Universal (`trufanov-nok/scantailor-universal`)**:
  Combines *Enhanced*, *Featured*, and *Master* with multi-page TIFF
  export, custom page sorting, and a dedicated
  `scantailor-universal-cli` target. Its latest tagged release is
  `0.2.14` (August 19, 2023), with ongoing `0.2.15` commits on `master`
  ([`trufanov-nok/scantailor-universal` Releases](https://github.com/trufanov-nok/scantailor-universal/releases)).
- **ScanTailor Experimental**
  ([`ImageProcessing-ElectronicPublications/scantailor-experimental`](https://github.com/ImageProcessing-ElectronicPublications/scantailor-experimental),
  STEX): Actively maintained fork using date-based tags (such as
  `1.2024.x` and `1.2025.05.05`, extending into `1.2026.x`), adding
  experimental cylindrical dewarping and thresholding algorithms
  (Singh, Fox/Wolf). Ships Windows Qt6 installers, macOS `.dmg` builds,
  and Flatpak, and retains `scantailor-cli`, though recent rolling tags
  have open CLI regression reports
  ([`scantailor-experimental` Releases](https://github.com/ImageProcessing-ElectronicPublications/scantailor-experimental/releases),
  [Issue #71](https://github.com/ImageProcessing-ElectronicPublications/scantailor-experimental/issues/71)).
- **ScanTailor Deviant**
  ([`ImageProcessing-ElectronicPublications/scantailor-deviant`](https://github.com/ImageProcessing-ElectronicPublications/scantailor-deviant),
  STD): Merges Universal and Experimental (including cylindrical
  dewarping and Gatos thresholding). Latest release is `v0.2.15`
  (September 3, 2025), shipping source `.tar.xz`, `.deb`, macOS `.dmg`,
  and Windows packages
  ([`scantailor-deviant`](https://github.com/ImageProcessing-ElectronicPublications/scantailor-deviant)).
- **Python Port (`adehad/py-scantailor`)**: A GPL-3.0-or-later
  Python/PySide6 port inspired by ScanTailor Advanced 1.2.1 that
  reimplements the full 6-stage pipeline and `scantailor-cli` in Python
  ([`adehad/py-scantailor`](https://github.com/adehad/py-scantailor)).
  While promising as a reference, it reproduces ScanTailor's full
  binarization/layout workflow rather than ShiroReader's lightweight
  pre-OCR scope.

### Fork Matrix

| Fork / Project | Maintenance Status | Latest Release / Tag | `scantailor-cli` Support | Cross-Platform Packaging |
| :--- | :--- | :--- | :--- | :--- |
| [ScanTailor (original)](https://github.com/scantailor/scantailor) | Archived (Nov 2020) | `0.9.12.1` (May 2016) | Yes (`scantailor-cli`) | Legacy distro packages / Windows builds |
| [ScanTailor Advanced (`4lex4`)](https://github.com/4lex4/scantailor-advanced) | Upstream slowed post-2019 | `v1.0.16` (Jul 2018), `2019.8.16_EA` (Aug 2019) | **No** (GUI only; Issues #1, #118, #171) | Windows portable ZIP; Linux AppImage / Flatpak / AUR |
| [ScanTailor Advanced (community / `v1.2.x`)](https://github.com/ScanTailor-Advanced/scantailor-advanced) | Active (community forks) | `v1.2.1` (May 2026) | **No** (GUI binary `scantailor-advanced`) | Windows ZIP (`vigri`/SF), Linux AppImage & `.deb`, macOS via 3rd-party `yb85` tap/DMG |
| [ScanTailor Universal](https://github.com/trufanov-nok/scantailor-universal) | Low-cadence active | `0.2.14` (Aug 2023) + `0.2.15` commits | Yes (`scantailor-universal-cli`) | Windows `.exe` installer, source `.tar.xz`; no official macOS `.dmg` |
| [ScanTailor Experimental](https://github.com/ImageProcessing-ElectronicPublications/scantailor-experimental) | Active (rolling dates) | Date tags (`1.2025.x`–`1.2026.x`) | Yes (`scantailor-cli`, recent bug reports #71) | Windows Qt6 installer, macOS `.dmg`, Linux Flatpak |
| [ScanTailor Deviant](https://github.com/ImageProcessing-ElectronicPublications/scantailor-deviant) | Active | `v0.2.15` (Sep 2025) | Yes (CLI target / `scantailor-deviant-cli` heritage) | Windows builds, macOS `.dmg`, `.deb`, source `.tar.xz` |

---

## 2. `scantailor-cli` Interface and Workflow Model

### Six-Stage Pipeline and `.ScanTailor` Project Format

ScanTailor models document cleanup as a fixed, six-stage sequential
assembly line backed by an XML `.ScanTailor` project file that stores
source paths, per-page decisions, and stage parameters:

1. **Fix Orientation**: 90°/180°/270° rotation per page or alternating
   odd/even pages.
2. **Split Pages**: Automatic or manual gutter line dividing two-page
   spreads into individual pages (supporting LTR and RTL order).
3. **Deskew**: Straightens small tilt angles on text lines/borders.
4. **Select Content**: Auto-detects or manually sets the content
   bounding box (`content-box`) to drop scanner shadows and dark edges.
5. **Page Layout (Margins)**: Pads uniform margins and aligns content
   across all pages for consistent print/PDF/DjVu pagination.
6. **Output**: Renders final raster files (commonly 600 DPI TIFFs in
   black-and-white, grayscale, or mixed foreground/background layers),
   optionally applying adaptive binarization and dewarping.

### CLI Synopsis and Flags

Where `scantailor-cli` exists (original `0.9.12`, Universal's
`scantailor-universal-cli`, Experimental, and Deviant), it runs as a
one-shot subprocess against an input image list/directory or an existing
`.ScanTailor` XML file
([`scantailor/scantailor`](https://github.com/scantailor/scantailor),
[`trufanov-nok/scantailor-universal`](https://github.com/trufanov-nok/scantailor-universal)):

```bash
scantailor-cli [options] <images | directory | -> <output_directory>
scantailor-cli [options] <project_file> [output_directory]
```

Key batch flags include:

- **Layout & split**: `-l` / `--layout=<0|1|1.5|2>` (auto, 1-page,
  1-page with cut, 2-page spread) and `-ld` /
  `--layout-direction=<lr|rl>`.
- **Orientation & skew**: `--orientation=<left|right|upsidedown|none>`,
  `--rotate=<deg>`, `--deskew=<auto|manual>`.
- **Content & margins**:
  `--content-detection=<cautious|normal|aggressive>`,
  `--content-box=<x>x<y>:<w>x<h>`, `--margins=<num>` (and per-side
  overrides), `--alignment=<center|...>`.
- **Resolution & pipeline control**: `--dpi=<num>` (default `600`),
  `--output-dpi=<num>`, `--color-mode=<...>`, `--start-filter=<1..6>`,
  `--end-filter=<1..6>`, and `-o` / `--output-project=<file>`.

### Friction Points for External Delegation in ShiroReader

1. **Missing in ScanTailor Advanced**: Because
   [`4lex4/scantailor-advanced`](https://github.com/4lex4/scantailor-advanced/issues/171)
   and its `v1.2.x` continuations omit `scantailor-cli` (only allowing a
   `.ScanTailor` path to skip the startup dialog in the GUI), any
   ShiroReader integration targeting `scantailor-cli` cannot use the
   fork most users already recognize or install.
2. **Packaging and Binary Discovery Fragmentation**: No ScanTailor fork
   ships via PyPI. Users on macOS must fetch third-party Homebrew taps
   (`yb85/homebrew-tap`) or `.dmg` bundles from Experimental/Deviant,
   while Linux users span AppImage, Flatpak (sandboxed filesystem
   access), `.deb`, and AUR—with differing binary names (`scantailor-cli`,
   `scantailor-universal-cli`, `scantailor-advanced`).
3. **No In-Process API and Split Project State**: All C++/Qt forks are
   GPLv3 standalone programs. Headless CLI runs have no interactive
   feedback inside ShiroReader's PySide6 UI; if auto-splitting or
   content detection misframes an illustration or margin, the user must
   debug a separate `.ScanTailor` XML file in ScanTailor's own GUI.
4. **Mismatch with Modern Online / VLM OCR**: ScanTailor's core value
   proposition—adaptive 1-bit binarization at 600 DPI and uniform print
   margins—targets physical printing, DjVu, and legacy local Tesseract.
   Modern cloud/VLM OCR providers handle moderate skew, paper tone, and
   uneven lighting natively, while 1-bit binarization can degrade thin
   CJK strokes, furigana, halftone plates, and subtle table rules.

---

## 3. Lightweight Native Python / PySide6 Page Preparation

A native Python/PySide6 stack handles the structural pre-OCR problems
that actually affect online OCR accuracy, token cost, and **Page**
modeling—PDF rasterization, EXIF normalization, rotation, margin
cropping, two-page spread splitting, and page reordering/deletion—inside
ShiroReader's own **Project** directory.

### PDF Rasterization: `pypdfium2` vs. `PyMuPDF` vs. `PySide6.QtPdf`

| Criterion | [`pypdfium2`](https://github.com/pypdfium2-team/pypdfium2) | [`PyMuPDF` (`pymupdf`)](https://github.com/pymupdf/pymupdf) | [`PySide6.QtPdf` (`QPdfDocument`)](https://doc.qt.io/qtforpython-6/PySide6/QtPdf/QPdfDocument.html) |
| :--- | :--- | :--- | :--- |
| **Underlying Engine** | Google PDFium (Chromium) | Artifex MuPDF | Google PDFium (bundled in Qt) |
| **License** | **Apache-2.0 / BSD-3-Clause** | **AGPL-3.0** / Commercial | **LGPLv3** / GPL / Commercial |
| **PyPI Wheel Footprint** | **~3.5–5.0 MB** | ~60–75 MB | ~35–130+ MB (`PySide6-Addons`) |
| **DPI / Scaling API** | `page.render(scale=dpi / 72, ...)` | `page.get_pixmap(dpi=300, alpha=False)` | `doc.render(page, QSize(...))` |
| **Pillow / Qt Interop** | `.to_pil()` (zero-copy for `RGBA`/`RGBX`/`L`); `bitmap.buffer` -> `QImage` | `Pixmap.samples` -> `QImage` / `PIL.Image` | Returns `QImage` directly |
| **Concurrency / Process Model** | **Not thread-safe**; use mutex on one thread or `ProcessPoolExecutor` saving to disk | Requires explicit `doc.close()` on large batches | Requires `QCoreApplication` / `QGuiApplication` |

#### Key Engineering Notes

- **Licensing & Packaging (`pypdfium2` wins)**: ShiroReader is licensed
  under GPL-3.0 (`LICENSE`). While GPL-3.0 Section 13 permits linking
  with AGPL-3.0 works, `pypdfium2`'s Apache-2.0/BSD-3-Clause license
  adds zero copyleft complexity and avoids pulling a ~65 MB MuPDF wheel
  or forcing the full `PySide6-Addons` package (~80–130 MB) solely for
  `QtPdf` when `PySide6-Essentials` already covers the core GUI.
- **PDFium Threading Constraint**: Per the
  [`pypdfium2` Python API docs](https://pypdfium2.readthedocs.io/en/stable/python_api.html)
  and [4.25.0 changelog](https://pypdfium2.readthedocs.io/en/stable/changelog.html),
  PDFium is **not thread-safe**—simultaneous calls across threads will
  crash even on separate documents. Furthermore, sending large rendered
  bitmaps back from worker processes over IPC hurts throughput and
  spikes memory. The recommended pattern is either:
  1. A single dedicated worker thread protected by a mutex for
     sequential interactive/background rendering, or
  2. A `ProcessPoolExecutor` where each worker opens the PDF, renders
     pages via `PdfPage.render(scale=dpi / 72)`, writes PNG/WebP files
     directly into the **Project** directory on disk, and returns only
     file paths.

### Image Transforms and Interactive PySide6 UI

- **Pillow (`PIL`, MIT-CMU license)**:
  - **Import normalization**: Call `ImageOps.exif_transpose(img)` so
    camera-captured book pages respect EXIF orientation tags before
    display or OCR
    ([Pillow docs](https://pillow.readthedocs.io/)).
  - **90°/180°/270° rotation**: Lossless pixel permutation via
    `img.transpose(Image.Transpose.ROTATE_90)` (and `ROTATE_180`,
    `ROTATE_270`), avoiding interpolation blur.
  - **Margin cropping & spread splitting**: Exact slice via
    `img.crop((left, top, right, bottom))`. Splitting a two-page spread
    at vertical divider `x` produces two independent **Pages** ordered
    `(left, right)` for LTR books or `(right, left)` for RTL books.
  - **Qt conversion**: `PIL.ImageQt` or direct `QImage` wrapping from
    `RGB`/`RGBA` byte buffers for crisp viewport previews.
- **PySide6 (`QGraphicsView`, `QGraphicsScene`, `QImage`, `QTransform`)**:
  - Using `from __feature__ import snake_case, true_property`,
    ShiroReader can render **Page** thumbnails (`QPixmap.from_image`)
    and a full-resolution zoomable `QGraphicsView` canvas
    ([`QGraphicsView` docs](https://doc.qt.io/qtforpython-6/PySide6/QtWidgets/QGraphicsView.html),
    [`QTransform` docs](https://doc.qt.io/qtforpython-6/PySide6/QtGui/QTransform.html)).
  - Cropping, split-line placement, rotation, and **Page**
    reordering/deletion are stored non-destructively in **Project**
    metadata and applied lazily when materializing the final **Page**
    image sent to the OCR provider.
- **Optional post-v1 vision helpers**: If user scans show frequent skew
  or black scanner borders that degrade OCR, small-angle deskew and
  border auto-crop can be added cleanly in Python via `numpy` or
  `opencv-python-headless` without rewriting the UI or adding external
  desktop binaries.

---

## 4. Comparison: External `scantailor-cli` vs. Native Python/PySide6

| Dimension | Optional External `scantailor-cli` Delegation | Lightweight Native Python / PySide6 (`pypdfium2` + `Pillow`) |
| :--- | :--- | :--- |
| **Installation & Distribution** | Heavy external C++/Qt binary; absent in ScanTailor Advanced; macOS packaging fragmented | Pure PyPI dependencies (`uv` managed); ~4 MB `pypdfium2` + `Pillow` + existing `PySide6` |
| **Cross-Platform Reliability** | Binary names and CLI flags vary by fork; CLI bugs reported in Experimental (#71) | Identical behavior on Linux, macOS, and Windows |
| **PDF Input Support** | **None natively** (ScanTailor ingests raster images only; still requires PDF rasterizer) | Built-in via `pypdfium2` (selectable DPI, headless worker safe) |
| **Core Prep (Rotate, Crop, Split, Reorder)** | Split across 6-stage CLI flags or `.ScanTailor` XML; no native page delete/reorder | Unified non-destructive **Project** model + instant `QGraphicsView` visual feedback |
| **OCR Output Quality (Modern VLM / Cloud)** | Defaults to 600 DPI 1-bit binarization (risks losing furigana, halftones, thin strokes) | Preserves clean RGB/grayscale **Pages** ideal for cloud/VLM OCR |
| **Dewarping & Heavy Binarization** | Strong (cylindrical dewarping, Sauvola/Wolf/Gatos thresholding) | Out of scope for v1 (deferrable to `opencv-python-headless` or external import) |
| **Maintenance Burden** | High (subprocess parsing, version/fork detection, PATH/Flatpak issues) | Low (small, well-documented Python modules owned in-repo) |

---

## 5. Recommendations for ShiroReader v1

1. **Do NOT implement `scantailor-cli` subprocess delegation in v1.**
   ScanTailor Advanced lacks a CLI, other forks have fragmented
   packaging/CLI stability, and ScanTailor does not even accept PDFs
   directly—ShiroReader would still need a Python PDF rasterizer either
   way.
2. **Adopt `pypdfium2` for PDF rasterization.** Prefer `pypdfium2` over
   `PyMuPDF` (60–75 MB wheel, AGPL-3.0) and `PySide6.QtPdf` (requires
   large `PySide6-Addons` and Qt app initialization). Render at a
   configurable OCR DPI (for example, 150 DPI thumbnails and 300 DPI
   canonical **Page** images) using a mutex-serialized worker or a
   `ProcessPoolExecutor` that writes rasterized images directly to the
   **Project** directory.
3. **Implement a focused, non-destructive native Page Prep stage in
   PySide6 + Pillow.** Scope v1 strictly to high-leverage structural
   operations:
   - EXIF orientation normalization on image import (`exif_transpose`)
   - 90°/180°/270° rotation (single **Page**, selection, or odd/even)
   - Rectangular margin cropping (per **Page** or batch-applied)
   - Two-page spread splitting with draggable vertical divider and
     LTR/RTL reading-order toggle
   - **Page** reordering and deletion/exclusion prior to OCR dispatch
4. **Support ScanTailor users via plain folder/image import.** Users
   digitizing badly curled or shadowed physical books who want
   ScanTailor Advanced's dewarping or thresholding can process scans in
   ScanTailor GUI externally and import the resulting image directory
   into a ShiroReader **Project** with zero integration code required.

---

## Primary Sources

- Original ScanTailor repository & releases: <https://github.com/scantailor/scantailor/releases>
- ScanTailor Advanced (`4lex4`) repository, releases, and CLI issues: <https://github.com/4lex4/scantailor-advanced>, <https://github.com/4lex4/scantailor-advanced/releases>, <https://github.com/4lex4/scantailor-advanced/issues/171>
- ScanTailor Advanced community continuations & packaging: <https://github.com/ScanTailor-Advanced/scantailor-advanced/releases>, <https://github.com/vigri/scantailor-advanced/releases>, <https://github.com/yb85/scantailor-advanced-osx/releases>, <https://sourceforge.net/projects/scantailor-advanced/>, <https://scantailor.net/>
- ScanTailor Universal: <https://github.com/trufanov-nok/scantailor-universal>, <https://github.com/trufanov-nok/scantailor-universal/releases>
- ScanTailor Experimental: <https://github.com/ImageProcessing-ElectronicPublications/scantailor-experimental>, <https://github.com/ImageProcessing-ElectronicPublications/scantailor-experimental/releases>, <https://github.com/ImageProcessing-ElectronicPublications/scantailor-experimental/issues/71>
- ScanTailor Deviant: <https://github.com/ImageProcessing-ElectronicPublications/scantailor-deviant>, <https://github.com/ImageProcessing-ElectronicPublications/scantailor-deviant/blob/main/CMakeLists.txt>
- Python ScanTailor port reference: <https://github.com/adehad/py-scantailor>
- `pypdfium2` repository, API, threading & changelog: <https://github.com/pypdfium2-team/pypdfium2>, <https://pypdfium2.readthedocs.io/en/stable/python_api.html>, <https://pypdfium2.readthedocs.io/en/stable/changelog.html>, <https://pypdfium2.readthedocs.io/en/stable/_modules/pypdfium2/_helpers/page.html>, <https://pypdfium2.readthedocs.io/en/stable/_modules/pypdfium2/_helpers/bitmap.html>
- `PyMuPDF` repository & rendering docs: <https://github.com/pymupdf/pymupdf>, <https://github.com/pymupdf/pymupdf/blob/main/docs/classes/page/images.rst>, <https://github.com/pymupdf/pymupdf/blob/main/docs/faq/index.rst>
- `Pillow` documentation: <https://pillow.readthedocs.io/>
- `PySide6` (`QImage`, `QPixmap`, `QTransform`, `QGraphicsView`, `QPdfDocument`) documentation: <https://doc.qt.io/qtforpython-6/PySide6/QtGui/QImage.html>, <https://doc.qt.io/qtforpython-6/PySide6/QtGui/QPixmap.html>, <https://doc.qt.io/qtforpython-6/PySide6/QtGui/QTransform.html>, <https://doc.qt.io/qtforpython-6/PySide6/QtWidgets/QGraphicsView.html>, <https://doc.qt.io/qtforpython-6/PySide6/QtPdf/QPdfDocument.html>
