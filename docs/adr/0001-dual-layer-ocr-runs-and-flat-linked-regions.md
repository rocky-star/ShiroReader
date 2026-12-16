# Dual-layer OCR Runs and flat linked Regions

ShiroReader keeps an append-only history of immutable **OCR Runs**
(scoped to a single **Page** or **Region**, recording raw provider
payloads and the prepared **Page** image fingerprint) strictly separate
from each **Page**'s live editable **Regions**, and flattens
provider-nested units such as captions and table or figure notes into
peer **Regions** connected by typed **Region Links** (`caption_of`,
`note_for`, `continues_from`). Preserving raw OCR output in an
immutable layer prevents manual proofreading from being lost during
re-OCR, while flat linked **Regions** match how captions and notes
physically sit on book **Pages** and keep selection, resizing,
retyping, and single-**Region** re-OCR uniform across every **Region**
type.

## Considered Options

- **Mutating OCR JSON in place**: Simpler initially, but loses raw
  provider output on edit, couples ShiroReader's schema to a single
  provider, and breaks safe full-**Page** or single-**Region** re-OCR.
- **Nested container Regions for figures and tables**: Mirrors MinerU's
  `image` and `table` JSON containers, but complicates visual editing
  when captions sit across column or margin gaps, when OCR
  misclassifies a caption as a `paragraph`, or when a user re-OCRs only
  a caption or table note.

## Consequences

- Every live **Region** carries provenance (`origin`, list-based
  `source_refs` surviving splits and merges, `content_edited`,
  `geometry_edited`, and `locked`) so users can inspect or revert to
  raw OCR and preserve manual edits during full-**Page** re-OCR.
- Attached captions (`caption_of`), table/figure notes (`note_for`),
  and inline-referenced footnotes are omitted from the **Page**'s main
  **Reading Order** to prevent duplicate mid-prose rendering; deleting
  their target `figure` or `table` removes the link and returns them to
  **Reading Order**.
