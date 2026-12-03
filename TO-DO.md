---
Title: TO-DO
---

# TO-DO STEAM (the specification)

> **IMPORTANT**: Follow the instructions found in
> [`TO-DO-INSTRUCTIONS.md`](TO-DO-INSTRUCTIONS.md).
>
---

## Expand `.tablestyledef` Styling and Future-Proof Merged Cells

`.tablestyledef` (5.12) currently supports only solid grid lines with uniform row thickness and no alternating row shading, and 5.9 defers merged cells without noting how a future version could add them without breaking v2.0 readers.

Evaluate and ask the user whether to add `BorderStyle` (`Solid`, `Dashed`, `Dotted`, `Double`), `HeaderBorderThickness` (or `HeaderRowLineThickness`), and `StripeColor` (alternating row shading) to `.tablestyledef` (5.12), and whether to reserve a forward-compatible direction for future merged cells in 5.9 (e.g., cell-level `ColSpan`/`RowSpan` while keeping `Columns × Rows` cell count or a skip marker).

**Q1: Should `.tablestyledef` (5.12) add `BorderStyle` (`Solid`, `Dashed`, `Dotted`, `Double`), `HeaderRowLineThickness` (thickness of the line below header rows), and `StripeColor` (alternating body-row shading) in version 2.0? (a) Yes, add all three (optional keys; applications that do not support one keep it and ignore its effect). (b) Add only a subset (please name which). (c) Defer to v2.1. Recommended: (a) if you want richer built-in table styles in v2.0, or (c) to keep v2.0 minimal until MaxWrite implements them. Assumed until answered: (c) until approved.**

A1: (a)

**Q2: For merged cells in `.table` (5.9), should version 2.0: (a) stay as-is ("Merged cells do not exist in this version") with no reservation yet, or (b) add a brief forward-compatibility note (or design) for how a future minor version would represent merged cells without breaking the `Columns × Rows` cell count? Recommended: (a) unless you want to design merged cells now, because leaving it unconstrained avoids committing prematurely. Assumed until answered: (a).**

A2: (b), and fully design it now, so that MaxWrite can implement it right away.

## Distinguish Document Remarks From In-Place File Comments

`.comment` (5.13) is document metadata that writers gather into the file header, so there is currently no standard way to leave an in-place comment in a hand-edited `.steam` file or stylesheet that stays where it was written.

Evaluate and ask the user whether to document explicitly that `.comment` is strictly document metadata (not an in-place source comment) and/or introduce a lightweight in-place remark convention for hand-edited `.steam` files and stylesheets.

**Q1: `.comment` (5.13) is document metadata that a writer moves into the file header (so a comment placed above a `.styledef` or paragraph will migrate to the top of the file on save). How should STEAM 2.0 handle comments? (a) Keep `.comment` as header metadata and simply note in 5.13 that it is a document remark rather than an in-place comment (no new directive). (b) Keep `.comment` as header metadata and add a lightweight in-place comment directive (such as `.rem` or `.note`) whose text is inert and that writers keep in place relative to paragraphs. (c) Change `.comment` so writers keep each `.comment` where it stood instead of gathering them into the header. Recommended: (a) for simplicity (or (b) with `.rem` if hand-edited stylesheets and files need persistent in-place comments). Assumed until answered: (a) until approved.**

A1: (b) with `.note`.

# END-OF-TO-DO
