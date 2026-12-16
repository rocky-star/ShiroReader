# EPUB 3.3 Publishing Constraints and Reader Compatibility

This report documents W3C EPUB 3.3 specification requirements and
real-world rendering constraints across major reading systems—Apple
Books, Amazon Kindle (Enhanced Typesetting / KFX), Kobo (RMSDK and
KePub), KOReader (CREngine), Foliate (`foliate-js`), and Calibre—to
inform ShiroReader's **Book Structure** model and EPUB 3 exporter.

## Executive Summary

- **Dual-attribute semantics**: Emit both `epub:type` (for reading
  system UI behaviors such as landmarks and popup footnotes) and
  matching DPUB-ARIA `role` attributes (required by EPUB Accessibility
  1.1 for screen-reader exposure). Avoid deprecated EPUB 3 Structural
  Semantics Vocabulary (SSV) 1.1 terms such as `subchapter`, `rearnote`,
  `rearnotes`, `note`, and `sidebar`.
- **Dual navigation (`nav.xhtml` + `toc.ncx`)**: EPUB 3.3 requires an
  XHTML Navigation Document (`nav.xhtml`) containing `<nav
  epub:type="toc">`, while treating `toc.ncx` as a superseded legacy
  facility. However, emitting both `nav.xhtml` (with `toc` and
  `hidden` `landmarks`) and a backward-compatible `toc.ncx` (up to two
  nesting levels for Kindle) maximizes compatibility across EPUB 3
  stores, Kobo RMSDK sideloads, and legacy readers.
- **Pop-up footnotes via `<aside>` at chapter/section end**: Pair `<a
  href="..." epub:type="noteref" role="doc-noteref">` with `<aside
  id="..." epub:type="footnote" role="doc-footnote">` (or `endnote` /
  `doc-endnote`) plus a bidirectional backlink, grouped at the end of
  each chapter file or in a dedicated back-matter notes document.
  Never place `<aside>` blocks mid-prose, because readers that do not
  hide footnote `<aside>` elements (such as Calibre Viewer or desktop
  Kobo) render them inline.
- **Strict table and figure limits on Kindle**: Kindle Enhanced
  Typesetting rejects tables exceeding 1,800 cells and 20,000
  characters, disallows nested tables and negative margins, and
  recommends fewer than 100 rows and 10 columns. Kindle also frequently
  splits `<figure>` images from `<figcaption>` across page breaks unless
  mitigated with `break-inside: avoid` / `page-break-inside: avoid`.
- **No single universal math format**: Native Presentation MathML works
  on Apple Books, Kindle KFX (strict tag subset), Foliate, Calibre
  (via MathJax), and modern Kobo KePub, but fails completely on
  KOReader (CREngine) and Kobo RMSDK. Outlined SVG (with no `<text>`
  elements) works on KOReader, Apple Books, Foliate, and Calibre, but
  carries Kindle baseline and conversion risks. ShiroReader's exporter
  should support selectable math output profiles rather than relying on
  deprecated `epub:switch` or unreliable `altimg` attributes.

## Real-World Compatibility Matrix

| Feature | W3C EPUB 3.3 | Apple Books | Kindle / KFX | Kobo (RMSDK / KePub) | KOReader (CREngine) | Foliate (`foliate-js`) | Calibre |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `epub:type` partitions (`frontmatter`, `bodymatter`, `backmatter`, `part`, `chapter`) | Standard (`epub-ssv-11`); `subchapter` deprecated | Used in `landmarks` (`bodymatter`, `toc`) for start page | Used in `landmarks` for Start Reading Location / Go To | Used in `landmarks` / UI navigation | Ignored visually; structure via TOC | Parsed in `landmarks` (`epub.js`) | Preserved; ignored visually |
| Navigation (`nav.xhtml` vs. `toc.ncx`) | `nav.xhtml` mandatory; `toc.ncx` legacy/superseded | `nav.xhtml` (`toc`, `landmarks`) | Both `nav.xhtml` and `toc.ncx` (<=2 NCX levels) | EPUB 3 uses `nav.xhtml`; RMSDK EPUB 2 uses `toc.ncx` | Parses both `nav.xhtml` and `toc.ncx` | Parses `nav.xhtml` with `toc.ncx` / `guide` fallback | Parses both `nav.xhtml` and `toc.ncx` |
| Popup footnotes (`noteref` + `<aside epub:type="footnote">`) | Standard (`footnote` / `endnote`; `rearnote` deprecated) | Native popup; `<aside epub:type="footnote">` hidden from flow | Native popup in KFX; bidirectional backlink required | Popup on eInk & iOS; plain link on Desktop/Android | Popup or in-page footnote (`-cr-hint: footnote-inpage`) | Popup via `footnotes.js` (`noteref` + heuristics) | Popup in Viewer; `<aside>` not hidden from flow |
| Complex HTML tables | Full HTML5 `<table>`, `<caption>`, `<thead>`, `<th>` | Full support | Hard cap: <=1,800 cells, <=20,000 chars; no nested tables | Supported; wide tables overflow narrow eInk screens | Supported; wide tables may overflow narrow screens | Full WebKitGTK support | Full Chromium/Qt WebEngine support |
| `<figure>` + `<figcaption>` | Standard HTML5 | Full support; keeps grouped | Supported, but often splits image and caption at page break | Supported across RMSDK and KePub | Supported | Full support | Full support |
| Presentation MathML | Core spec (`properties="mathml"` required) | Native WebKit support (best store support) | KFX subset only (no `annotation`, `maction`, `mglyph`, `mstack`) | Supported in KePub/mobile; weak or absent on RMSDK eInk | Not supported; ignores `altimg` and `epub:case` | Native WebKitGTK support | Rendered via built-in MathJax |
| SVG (`<svg>` / `.svg`) | Core spec (`properties="svg"` when in XHTML) | First-class support; avoid `svg:image` for rasters | Strict rules: integer `viewBox="0 0 w h"`, no `<text>`, no `svg:` prefix | Supported; heavy inline SVGs can slow eInk pagination | NanoSVG: no `<text>` support (paths only) | Full WebKitGTK support | Full support |

## Structural Semantics and Accessibility

### `epub:type` Vocabulary and Deprecated Terms

W3C EPUB 3.3 content documents declare the EPUB namespace on the root
element (`xmlns:epub="http://www.idpf.org/2007/ops"`) and attach
semantic tokens from the EPUB 3 Structural Semantics Vocabulary 1.1
(`epub-ssv-11`) via `epub:type` ([W3C EPUB 3.3][1], [EPUB SSV 1.1][2]).
Relevant terms for ShiroReader's **Book Structure** hierarchy include:

- **Partitions** (`<section>` or `<body>`): `frontmatter`,
  `bodymatter`, `backmatter`.
- **Front matter**: `cover`, `halftitlepage`, `titlepage`,
  `copyright-page`, `dedication`, `foreword`, `preface`, `introduction`,
  `acknowledgments`, `toc`.
- **Body divisions**: `volume`, `part`, `chapter`, `division`,
  `epigraph`.
- **Back matter**: `appendix`, `afterword`, `colophon`, `bibliography`,
  `glossary`, `index`, `endnotes`, `footnotes`.

Several older EPUB 3 terms are **formally deprecated** in SSV 1.1 and
trigger warnings or deprecation notices in EPUBCheck ([EPUB SSV 1.1][2],
[EPUBCheck][7]):

- `subchapter`: deprecated; represent sub-chapter headings and
  subsections using nested HTML `<section>` elements with ordered
  headings (`<h2>`–`<h6>`) or `division` where appropriate.
- `rearnote` and `rearnotes`: deprecated in favor of `endnote` and
  `endnotes`.
- `note`: deprecated in favor of `footnote` (or `endnote`).
- `sidebar`: deprecated in favor of the native HTML `<aside>` element.

### Pairing `epub:type` with DPUB-ARIA `role`

Per the W3C EPUB Accessibility 1.1 specification and the EPUB Type to
ARIA Role Authoring Guide, `epub:type` is intended for publisher
workflows, reading-system behaviors (landmarks, popup footnotes, Media
Overlays), and legacy tooling; **reading systems do not reliably expose
`epub:type` to assistive technologies** ([EPUB Accessibility 1.1][3],
[EPUB ARIA Authoring][5]). Screen readers require Digital Publishing
WAI-ARIA (`DPUB-ARIA`) `role` attributes ([DPUB-ARIA][6]):

| Structural Concept | `epub:type` | DPUB-ARIA `role` | Recommended Element |
| --- | --- | --- | --- |
| Part | `part` | `doc-part` | `<section>` |
| Chapter | `chapter` | `doc-chapter` | `<section>` |
| Foreword / Preface / Intro | `foreword` / `preface` / `introduction` | `doc-foreword` / `doc-preface` / `doc-introduction` | `<section>` |
| Appendix / Afterword / Colophon | `appendix` / `afterword` / `colophon` | `doc-appendix` / `doc-afterword` / `doc-colophon` | `<section>` |
| Bibliography / Glossary / Index | `bibliography` / `glossary` / `index` | `doc-bibliography` / `doc-glossary` / `doc-index` | `<section>` |
| Dedication / Epigraph | `dedication` / `epigraph` | `doc-dedication` / `doc-epigraph` | `<section>` |
| Note reference | `noteref` | `doc-noteref` | `<a href="...">` |
| Footnote / Endnote | `footnote` / `endnote` | `doc-footnote` / `doc-endnote` | `<aside>` |
| Page break marker | `pagebreak` | `doc-pagebreak` | `<span>` or `<hr>` |

Unlike `epub:type`, ARIA `role` attributes obey strict HTML-ARIA host
element rules ([EPUB ARIA Authoring][5]). For example, do not override
`role="doc-noteref"` with `role="button"` on an `<a>` element, because
`doc-noteref` inherits link semantics (`xhv:link`).

### Real-World Reading System Behavior

Most reading systems ignore structural `epub:type` values on `<section>`
elements for visual styling, relying instead on CSS classes and heading
hierarchy. The key exceptions are:

- **Landmarks** (`cover`, `toc`, `bodymatter`): Apple Books uses
  landmarks (or `ibooks:reader-start-page`) to decide where the reader
  opens and where store samples begin ([Apple Books Asset Guide][10]).
  Kindle uses landmarks to populate "Go To" menus and Start Reading
  Location ([KDP Guidelines][8]). Foliate and Kobo expose landmarks in
  their navigation drawers ([Foliate-js][14], [Kobo EPUB Spec][11]).
- **Notes** (`noteref`, `footnote`, `endnote`): Used by Apple Books,
  Kindle KFX, Kobo, KOReader, Foliate, and Calibre for popup or
  in-page footnote detection.

## Navigation (`nav.xhtml`) and EPUB 2 NCX Compatibility

### W3C EPUB 3.3 Requirements

Every EPUB 3 publication **must** include an EPUB Navigation Document
(commonly `nav.xhtml`), declared in the OPF `<manifest>` with
`properties="nav"` ([W3C EPUB 3.3][1]). Inside it:

- `<nav epub:type="toc">` is **mandatory** and must use nested `<ol>`
  and `<li>` elements containing `<a>` links to spine documents or
  fragment IDs.
- `<nav epub:type="landmarks">` is optional in the spec, strongly
  recommended in practice for `cover`, `toc`, and `bodymatter`.
- `<nav epub:type="page-list">` maps print-edition page numbers to
  `<span epub:type="pagebreak" role="doc-pagebreak" id="...">` anchors
  when preserving source **Page** numbers from scanned books.
- If `nav.xhtml` is placed in the OPF `<spine>` (so users can browse the
  TOC as a page), `<nav epub:type="landmarks" hidden="">` and `<nav
  epub:type="page-list" hidden="">` should carry the HTML `hidden`
  attribute rather than CSS `display: none`, ensuring they are omitted
  from linear reading flow while remaining accessible to reading system
  menus ([W3C EPUB 3.3][1]).

### Legacy `toc.ncx` Compatibility

In EPUB 3.3, the EPUB 2 `toc.ncx`
(`media-type="application/x-dtbncx+xml"`, referenced via `<spine
toc="ncx">`) is **officially superseded** by `nav.xhtml` and marked as
a legacy backward-compatibility feature; EPUBCheck still validates NCX
structure via `NCXChecker` when present ([W3C EPUB 3.3][1],
[EPUBCheck][7]).

Real-world reader expectations vary:

- **Apple Books**: Uses `nav.xhtml` (`toc` and `landmarks`); does not
  depend on `toc.ncx` ([Apple Books Asset Guide][10]).
- **Kindle / KFX**: Accepts EPUB 3 `nav.xhtml` (`toc` and `landmarks`),
  but Kindle Publishing Guidelines still reference NCX for logical TOC
  menu compatibility (supporting up to two levels of NCX nesting) and
  require the inline HTML TOC near the front of the book for sample
  generation ([KDP Guidelines][8], [KDP Help][9]).
- **Kobo**: Per `kobolabs/epub-spec`, Kobo's EPUB 3 pipeline reads
  `<nav epub:type="toc">` and ignores `.ncx` for EPUB 3 packages,
  whereas sideloaded `.epub` files rendered by RMSDK as EPUB 2 rely on
  `toc.ncx` `navMap` ([Kobo EPUB Spec][11]).
- **KOReader, Foliate, and Calibre**: All parse `nav.xhtml` first and
  fall back to `toc.ncx` when needed ([KOReader][12], [Foliate-js][14],
  [Calibre Manual][16]). Note that Calibre's `ebook-convert` still
  warns that EPUB 2 is the more broadly compatible default unless
  `--epub-version 3` is specified ([Calibre `ebook-convert`][17]).

**Practical rule**: Generate a compliant `nav.xhtml` (`toc`,
`landmarks`, and optional `page-list`) **and** include a synchronized
`toc.ncx` (with `<spine toc="ncx">` and <= 2 nesting levels for Kindle)
so legacy devices, RMSDK, and KDP pipelines remain happy while passing
EPUBCheck.

## Footnotes and Endnotes

### Canonical EPUB 3.3 Markup

To trigger interactive popups across modern readers while preserving
clean fallback navigation on non-popup readers:

```xml
<!-- In body prose -->
<p>Sentence requiring citation.<a id="fnref-1" href="#fn-1"
   epub:type="noteref" role="doc-noteref">1</a></p>

<!-- Grouped at end of chapter file (or in endnotes.xhtml) -->
<aside id="fn-1" epub:type="footnote" role="doc-footnote">
  <p><a href="#fnref-1">1.</a> Citation text here.
     <a href="#fnref-1" aria-label="Back to text">&#x21A9;</a></p>
</aside>
```

For back-of-book or end-of-chapter endnotes, use `epub:type="endnote"`
and `role="doc-endnote"` rather than deprecated `rearnote` ([EPUB SSV
1.1][2], [EPUBCheck][7]).

### Cross-Reader Behavior and Pitfalls

- **Apple Books**: Recognizes `epub:type="noteref"` paired with `<aside
  epub:type="footnote">` in both reflowable and fixed-layout books,
  hides the `<aside>` from inline prose flow, and displays the note in
  a popup card ([Apple Books Asset Guide][10]).
- **Kindle / KFX**: Enhanced Typesetting generates popup footnotes from
  `epub:type="noteref"` + `<aside>` containers, and Kindle QA enforces
  bidirectional hyperlinking (each note must link back to its callout
  so non-popup fallback devices return cleanly) ([KDP Guidelines][8],
  [KDP Help][9]).
- **Kobo**: eInk devices (except earliest models) and Kobo iOS render
  popup footnotes when `epub:type="noteref"` / `footnote` / `endnote`
  are used; Desktop, Android, and Windows apps follow the link directly
  ([Kobo EPUB Spec][11]). Kobo heuristics can accidentally treat short
  non-footnote internal links as popups unless kept clearly distinct.
- **KOReader**: `readerlink.lua` and CREngine detect
  `epub:type="noteref"`, `role="doc-noteref"`, `footnote`, and
  `endnotes`, supporting either popups or bottom-of-page rendering
  (`-cr-hint: footnote-inpage`) ([KOReader][12], [CREngine][13]). Inline
  `<aside>` placement inside a chapter can duplicate display if styles
  conflict; grouping `<aside>` blocks at chapter end avoids
  mid-paragraph clutter.
- **Foliate (`foliate-js`)**: `footnotes.js` detects `noteref` /
  `doc-noteref` (supplemented by superscript link heuristics) to display
  popup footnotes ([Foliate-js][14]).
- **Calibre**: E-book Viewer detects footnote links for popups, **but
  does not hide `<aside epub:type="footnote">` from the main reading
  flow** ([Calibre][18]). Grouping notes in a labeled "Notes" section at
  the end of each chapter (or in an endnotes file) keeps Calibre,
  Kobo Desktop, and EPUB 2 fallbacks clean and readable.

## Complex Tables

EPUB 3.3 supports full HTML5 tables (`<table>`, `<caption>`, `<thead>`,
`<tbody>`, `<tfoot>`, `<tr>`, `<th scope="col|row">`, `<td>`) ([W3C
EPUB 3.3][1]). Across reading systems, the primary constraint is
**Amazon Kindle Enhanced Typesetting**, alongside narrow eInk screens:

- **Kindle hard limits**: KDP documentation specifies that tables with
  more than **1,800 cells and 20,000 characters** are not supported by
  Enhanced Typesetting, and recommends keeping tables under **100 rows
  and 10 columns** ([KDP Help][9]). Exceeding limits can disable
  Enhanced Typesetting for the entire book.
- **Kindle structural bans**: Enhanced Typesetting does **not** support
  **nested tables** or **negative margins** inside tables, and requires
  `colspan`/`rowspan` values not to exceed total columns/rows ([KDP
  Help][9]). Very wide tables may open in Kindle's pan/zoom table
  viewer, while overly complex tables are candidates for splitting or
  exporting as high-resolution images with accessible descriptions.
- **Apple Books, Kobo, KOReader, Foliate, Calibre**: All render
  standard HTML tables, though wide multi-column tables (> 4–6 columns)
  squish text or overflow horizontally on 6-inch eInk displays. Use
  `max-width: 100%`, avoid fixed pixel column widths, and never use
  `<table>` for page layout.

## Figures and Captions

EPUB 3.3 models illustrated figures using HTML5 `<figure>` and
`<figcaption>` wrapping `<img>` (with `alt` text for EPUB Accessibility
1.1) ([W3C EPUB 3.3][1], [EPUB Accessibility 1.1][3]):

```xml
<figure>
  <img src="images/fig-1.png" alt="Schematic of ..." />
  <figcaption>Figure 1: Schematic caption.</figcaption>
</figure>
```

Compatibility notes:

- **Apple Books, Kobo, KOReader, Foliate, Calibre**: Support `<figure>`
  and `<figcaption>` reliably. Apple Books Asset Guide explicitly warns
  against wrapping standard raster images inside `svg:image` tags; use
  plain `<img>` elements styled with CSS (`max-width: 100%; height:
  auto;`) ([Apple Books Asset Guide][10]).
- **Kindle / KFX**: Technically supports `<figure>` and
  `<figcaption>`, but reflowable Kindle engines frequently split an
  image from its caption across a page break. Applying `break-inside:
  avoid; page-break-inside: avoid;` on `<figure>` reduces splits,
  though tall images may still force a break if image + caption exceed
  available viewport height ([KDP Guidelines][8]).

## Math Formulas: MathML vs. SVG vs. Raster Images

### Specification Requirements and Deprecated Fallbacks

- **Presentation MathML** is the official EPUB 3.3 math standard. Any
  XHTML Content Document containing `<math>` **must** declare
  `properties="mathml"` on its OPF `<manifest>` `<item>` ([W3C EPUB
  3.3][1]). Declaring `xmlns="http://www.w3.org/1998/Math/MathML"`
  directly on each `<math>` element improves parser compatibility.
- **SVG** embedded or referenced in XHTML **must** declare
  `properties="svg"` on the OPF `<manifest>` `<item>` ([W3C EPUB
  3.3][1]).
- **`epub:switch` / `epub:case` is deprecated** in EPUB 3.3 due to
  near-zero reading system support ([W3C EPUB 3.3][1]), and fails or
  leaks raw text in readers such as KOReader ([KOReader #6678][19]).
- **`altimg` / `alttext` on `<math>`**: Discouraged by accessibility
  guidelines because screen readers can double-read expressions, and
  ignored by non-MathML readers such as KOReader ([KOReader #6678][19]).

### Comparison of Export Formats Across Readers

1. **Native Presentation MathML**:
   - *Pros*: Reflows and scales with user font size, adapts to
     dark/sepia themes, and preserves full screen-reader accessibility
     (Apple VoiceOver, Kindle VoiceView/NVDA).
   - *Cons*:
     - **KOReader (CREngine)** has **no native MathML renderer** and
       does not fall back to `altimg` ([KOReader #1367][20], [KOReader
       #6678][19]).
     - **Kobo** supports MathML in KePub/mobile apps, while sideloaded
       `.epub` files via RMSDK lack reliable MathML rendering on eInk
       ([Kobo EPUB Spec][11]).
     - **Kindle KFX** supports only a **strict tag subset**: `math`,
       `mrow`, `mfrac`, `menclose`, `msqrt`, `mroot`, `mfenced`,
       `mstyle`, `mi`, `mo`, `mn`, `ms`, `mtext`, `mspace`, `msub`,
       `msup`, `msubsup`, `munder`, `mover`, `munderover`, `mtable`,
       `mtr`, `mtd`, `mlabeledtr`, `semantics`, `malignmark`,
       `maligngroup`, `mpadded`, `mphantom`, `mmultiscripts`. Kindle
       **does not support** `annotation` (common inside `<semantics>`
       for LaTeX), `maction`, `mglyph`, `mlongdiv`, `msgroup`, or
       `mstack`, and legacy non-KFX Kindle devices do not render MathML
       ([KDP Guidelines][8]).
     - **Calibre** renders MathML via built-in MathJax (triggered when
       math markup or `<script type="text/x-mathjax-config"></script>`
       is present) ([Calibre Math][15]).
2. **Outlined Vector SVG (no `<text>` elements)**:
   - *Pros*: Crisp scaling at any DPI; works on Apple Books, Foliate,
     Calibre, Kobo, and KOReader (NanoSVG) **provided all glyphs are
     converted to `<path>` outlines**, because neither KOReader's
     NanoSVG nor Kindle supports `<text>` inside `<svg>`
     ([CREngine][13], [KDP Guidelines][8]).
   - *Cons*: Kindle requires integer `viewBox="0 0 w h"` starting at `0
     0`, forbids `svg:` namespace prefixes, warns that inline SVGs can
     cause conversion errors, and often misaligns inline equation
     baselines; loses native dark-mode recoloring unless `currentColor`
     is respected (not reliable in raster/KFX conversion) and requires
     `alt` / `aria-label` (e.g. via `<img src="eq.svg" alt="...">` or
     `<svg role="img" aria-label="...">`) for screen readers.
3. **High-DPI Raster Images (`<img>` PNG)**:
   - *Pros*: 100% compatibility across every reader including KOReader,
     Kobo RMSDK, and legacy Kindle devices; simple `alt` attribute holds
     LaTeX/spoken description.
   - *Cons*: Fixed resolution; does not scale smoothly with user text
     size; black-on-transparent PNGs become unreadable in dark mode
     unless given a light background or handled carefully.

## Implications for ShiroReader

### Book Structure Model

- **Partition and division taxonomy**: ShiroReader's **Book Structure**
  should model explicit top-level partitions (`frontmatter`,
  `bodymatter`, `backmatter`) and typed division nodes (`cover`,
  `halftitlepage`, `titlepage`, `copyright-page`, `dedication`,
  `foreword`, `preface`, `introduction`, `acknowledgments`, `part`,
  `chapter`, `division`, `appendix`, `afterword`, `bibliography`,
  `glossary`, `index`, `colophon`), with nested subsections modeled as
  hierarchical child sections (`<section>` + heading level) rather than
  deprecated `subchapter`.
- **Page-break anchoring**: Because each **Page** in a **Project**
  already corresponds to a scanned source page, preserving optional
  source page numbers on **Regions** lets the exporter emit `<span
  epub:type="pagebreak" role="doc-pagebreak" id="page-N" title="N"/>`
  and `<nav epub:type="page-list" hidden="">` automatically for
  academic and citation-heavy books.
- **Note linking**: Model footnote/endnote **Regions** as explicit
  target items linked from inline callout markers (`noteref`), tracking
  whether a note is a chapter-level `footnote` or book-level `endnote`
  (never emitting deprecated `rearnote` or `note`).
- **Complex table validation warnings**: Surface non-blocking export
  preflight warnings in the UI when a table **Region** exceeds Kindle
  limits (> 100 rows, > 10 columns, > 1,800 cells, > 20,000 chars, or
  contains nested tables), offering a per-table fallback option to
  export as a cropped high-resolution figure image.

### EPUB 3 Exporter

- **Standards-compliant packaging**: Always emit `nav.xhtml`
  (`properties="nav"`) with `<nav epub:type="toc">`, `<nav
  epub:type="landmarks" hidden="">` (including `cover`, `toc`,
  `bodymatter`), and optional `<nav epub:type="page-list" hidden="">`,
  **plus** a legacy `toc.ncx` (`<spine toc="ncx">`, capped at 2 nesting
  levels if strict Kindle mode is enabled) for EPUB 2 / RMSDK / KDP
  compatibility.
- **Dual semantic attributes**: Emit both `epub:type` and DPUB-ARIA
  `role` on sectioning elements, note references, note bodies, and
  page breaks, and validate every exported archive with EPUBCheck
  during CI/export verification.
- **Footnote serialization**: Emit `<aside epub:type="footnote"
  role="doc-footnote">` (or `endnote` / `doc-endnote`) with a
  bidirectional backlink, grouped at the end of each chapter XHTML file
  (or in a dedicated back-matter file for endnotes) rather than inline.
- **Figure serialization**: Wrap image + caption **Regions** in
  `<figure>` + `<figcaption>` with `break-inside: avoid;
  page-break-inside: avoid;`, using `<img>` (never `svg:image`) with
  non-empty `alt` text.
- **Configurable math export profile**: Provide an exporter setting for
  math **Regions** rather than relying on deprecated `epub:switch`:
  1. **MathML (EPUB 3 / KFX / Apple Books / Calibre / Foliate)**: Emit
     Presentation MathML restricted to the Kindle KFX-supported tag
     subset (omitting `<annotation>`, `<maction>`, `<mglyph>`,
     `<mstack>`), declare `xmlns="http://www.w3.org/1998/Math/MathML"`
     on `<math>`, and set `properties="mathml"` in the OPF manifest.
  2. **Outlined SVG (KOReader / Kobo / Universal Vector)**: Convert
     math formulas to path-only SVGs (zero `<text>` tags, integer
     `viewBox="0 0 w h"`, no `svg:` namespace prefix), attach accessible
     descriptions, and set `properties="svg"` when inline.
  3. **High-DPI PNG (Maximum Compatibility)**: Render formulas as
     `<img>` PNG assets with accessible `alt` descriptions for legacy
     eInk and non-KFX Kindle targets.

## Primary Sources

1. W3C EPUB 3.3 Recommendation —
   <https://www.w3.org/TR/epub-33/>
2. W3C EPUB 3 Structural Semantics Vocabulary 1.1 —
   <https://www.w3.org/TR/epub-ssv-11/>
3. W3C EPUB Accessibility 1.1 Recommendation —
   <https://www.w3.org/TR/epub-a11y-11/>
4. W3C EPUB Accessibility Techniques —
   <https://www.w3.org/TR/epub-a11y-tech/>
5. W3C EPUB Type to ARIA Role Authoring Guide —
   <https://www.w3.org/TR/epub-aria-authoring/>
6. W3C Digital Publishing WAI-ARIA Module (DPUB-ARIA) —
   <https://www.w3.org/TR/dpub-aria/>
7. W3C / DAISY EPUBCheck —
   <https://www.w3.org/publishing/epubcheck/> and
   <https://github.com/w3c/epubcheck>
8. Amazon Kindle Publishing Guidelines (PDF) —
   <https://kindlegen.s3.amazonaws.com/AmazonKindlePublishingGuidelines.pdf>
9. Amazon KDP Help Portal (Enhanced Typesetting, Tables, MathML,
   Navigation) — <https://kdp.amazon.com/en_US/help/topic/G200673180>
10. Apple Books Asset Guide —
    <https://help.apple.com/itc/booksassetguide/en.lproj/static.html>
11. Kobo EPUB Specification (`kobolabs/epub-spec`) —
    <https://github.com/kobolabs/epub-spec/blob/master/README.md>
12. KOReader Repository (`koreader/koreader`) —
    <https://github.com/koreader/koreader>
13. KOReader CREngine (`koreader/crengine`) —
    <https://github.com/koreader/crengine>
14. Foliate and `foliate-js` (`johnfactotum/foliate`,
    `johnfactotum/foliate-js`) —
    <https://github.com/johnfactotum/foliate> and
    <https://github.com/johnfactotum/foliate-js>
15. Calibre User Manual: Typesetting Math —
    <https://manual.calibre-ebook.com/typesetting_math.html>
16. Calibre User Manual —
    <https://manual.calibre-ebook.com/>
17. Calibre User Manual: `ebook-convert` —
    <https://manual.calibre-ebook.com/generated/en/ebook-convert.html>
18. Calibre Source Repository (`kovidgoyal/calibre`) —
    <https://github.com/kovidgoyal/calibre>
19. KOReader Issue #6678 (MathML and `altimg` fallback) —
    <https://github.com/koreader/koreader/issues/6678>
20. KOReader Issue #1367 (MathML and EPUB) —
    <https://github.com/koreader/koreader/issues/1367>

[1]: https://www.w3.org/TR/epub-33/
[2]: https://www.w3.org/TR/epub-ssv-11/
[3]: https://www.w3.org/TR/epub-a11y-11/
[4]: https://www.w3.org/TR/epub-a11y-tech/
[5]: https://www.w3.org/TR/epub-aria-authoring/
[6]: https://www.w3.org/TR/dpub-aria/
[7]: https://www.w3.org/publishing/epubcheck/
[8]: https://kindlegen.s3.amazonaws.com/AmazonKindlePublishingGuidelines.pdf
[9]: https://kdp.amazon.com/en_US/help/topic/G200673180
[10]: https://help.apple.com/itc/booksassetguide/en.lproj/static.html
[11]: https://github.com/kobolabs/epub-spec/blob/master/README.md
[12]: https://github.com/koreader/koreader
[13]: https://github.com/koreader/crengine
[14]: https://github.com/johnfactotum/foliate-js
[15]: https://manual.calibre-ebook.com/typesetting_math.html
[16]: https://manual.calibre-ebook.com/
[17]: https://manual.calibre-ebook.com/generated/en/ebook-convert.html
[18]: https://github.com/kovidgoyal/calibre
[19]: https://github.com/koreader/koreader/issues/6678
[20]: https://github.com/koreader/koreader/issues/1367
