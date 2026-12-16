# Start-anchored Book Structure Divisions decoupled from heading levels

**Book Structure** is modeled as a tree of start-anchored **Divisions**
(`region`, `page`, or `virtual` anchor mode) rather than assigning
every **Region** to an explicit parent container, and each `heading`
**Region** keeps its own editable `heading_level` (`1..6`) independent
of **Book Structure**. Books flow sequentially across **Pages**, so
start-anchoring lets users split, merge, insert, or re-OCR **Regions**
inside a chapter without re-parenting them, while decoupling
`heading_level` lets minor in-chapter subheadings render as HTML
headings without cluttering the table of contents.

## Considered Options

- **Explicit per-Region Division ownership**: Forces every **Region**
  creation, split, merge, and full-**Page** re-OCR to maintain parent
  **Division** pointers and creates awkward gaps when content spans
  **Pages**.
- **1-to-1 coupling between heading Regions and Divisions**: Breaks on
  untitled front/back matter (covers, copyright pages, untitled
  prefaces) and forces every minor subheading (such as exercises or
  examples) into **Book Structure**.

## Consequences

- Deleting, excluding, or replacing an anchored **Region** puts the
  **Division** into a **detached** state flagged for re-anchoring
  instead of silently deleting the **Division** and its descendants.
- Anchored **Divisions** must stay monotonic in global **Reading
  Order**; out-of-order anchors are surfaced as validation errors
  rather than silently reordering prose.
