# ShiroReader

Precise book digitalization from scanned pages through online OCR,
visual layout and content editing, and structured EPUB authoring.

## Language

**Project**:
A single book digitalization effort saved on disk, containing its
**Source Images**, **Pages**, preserved **OCR Runs**, manual edits, and
**Book Structure**.
_Avoid_: Document, workspace, job

**Source Image**:
An immutable ingested image within a **Project** (imported from a raster
file or PDF page) that backs one **Page** or a split two-page spread.
_Avoid_: Raw scan, input file, sheet, scan

**Page**:
A single logical book page within a **Project**, derived from a
**Source Image** (full or split half) with its non-destructive
preparation transforms, layout **Regions**, **Reading Order**, and
**OCR Run** history.
_Avoid_: Sheet, scan, frame

**OCR Run**:
An immutable record of a single OCR invocation for a **Page** or
**Region**, preserving the raw provider payload and extracted output
separately from manual edits.
_Avoid_: OCR job, OCR pass, OCR snapshot

**OCR Profile**:
A named, user-configured OCR engine setup binding a provider adapter to
an endpoint, model or tier, credential reference, and execution options,
selectable as a **Project** default or per-**Region**-type override.
_Avoid_: Provider config, engine preset, API account

**OCR Batch**:
A durable, resumable multi-**Page** submission orchestrated against an
**OCR Profile**, tracking per-unit remote progress and producing
immutable **OCR Runs** as submission units complete.
_Avoid_: OCR job, queue job, bulk task

**Region**:
An editable bounding-box unit on a **Page** that carries a semantic
type, editable content, and optional position in **Reading Order**.
_Avoid_: Area, block, box, zone

**Reading Order**:
The explicit, user-editable sequence of included flow **Regions** on
a **Page** that determines prose flow for editing and export.
_Avoid_: Z-order, layout order, block order

**Region Link**:
A typed, explicit relationship between two **Regions**, such as
attaching a caption or note to a figure or table, or chaining a
cross-page continuation.
_Avoid_: Edge, relation, parent-child box

**Book Structure**:
The logical hierarchy of **Divisions** (such as front matter, parts,
chapters, sections, and back matter) anchored across a **Project** for
export.
_Avoid_: Outline, TOC tree, document tree

**Division**:
A single node in **Book Structure** representing a logical book unit
(such as a part, chapter, section, or appendix), start-anchored to a
**Region**, a **Page**, or a virtual container.
_Avoid_: Section node, TOC entry, outline item
