---
Title: TO-DO
---

# TO-DO STEAM (the specification)

> **IMPORTANT**: Follow the instructions found in
> [`TO-DO-INSTRUCTIONS.md`](TO-DO-INSTRUCTIONS.md).
>
---

## Distinguish Document Remarks From In-Place File Comments

`.comment` (5.13) is document metadata that writers gather into the file header, so there is currently no standard way to leave an in-place comment in a hand-edited `.steam` file or stylesheet that stays where it was written.

Evaluate and ask the user whether to document explicitly that `.comment` is strictly document metadata (not an in-place source comment) and/or introduce a lightweight in-place remark convention for hand-edited `.steam` files and stylesheets.

**Q1: `.comment` (5.13) is document metadata that a writer moves into the file header (so a comment placed above a `.styledef` or paragraph will migrate to the top of the file on save). How should STEAM 2.0 handle comments? (a) Keep `.comment` as header metadata and simply note in 5.13 that it is a document remark rather than an in-place comment (no new directive). (b) Keep `.comment` as header metadata and add a lightweight in-place comment directive (such as `.rem` or `.note`) whose text is inert and that writers keep in place relative to paragraphs. (c) Change `.comment` so writers keep each `.comment` where it stood instead of gathering them into the header. Recommended: (a) for simplicity (or (b) with `.rem` if hand-edited stylesheets and files need persistent in-place comments). Assumed until answered: (a) until approved.**

A1: (b) with `.note`.

# END-OF-TO-DO
