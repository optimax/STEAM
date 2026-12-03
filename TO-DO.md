---
Title: TO-DO
---

# TO-DO STEAM (the specification)

> **IMPORTANT**: Follow the instructions found in
> [`TO-DO-INSTRUCTIONS.md`](TO-DO-INSTRUCTIONS.md).
>
---

## Allow `.styledef Name=*` for Portable Default-Style Overrides

Section 5.10 introduces `*` so files can refer to the document's default style without naming the host application's style (`Normal` in one application, `Paragraph` in another), yet forbids `.styledef Name=*` ("not a definition, and is kept") and requires redefining the default style using the host's own name (e.g., `.styledef Name=Normal`). If Application A (`Normal`) writes a document that customizes the default font and Application B (`Paragraph`) opens it, Application B treats `Normal` as an ordinary unused style while every default-style paragraph and `.style *` gets Application B's unmodified `Paragraph` style.

Evaluate and ask the user whether to allow `.styledef Name=*` to define overrides on the document's default style (while readers still accept `.styledef Name=<host default>` for compatibility, and canonical writers write `.styledef Name=*` whenever the default style is customized).

**Q1: If a document changes the default font to Georgia 12pt, today it writes `.styledef Name=Normal, FontName=Georgia, FontSize=12` — which an application whose default style is called `Paragraph` will not apply to default-style paragraphs. Should `.styledef Name=*` be allowed to define overrides on the document's default style? (a) Yes: readers apply `.styledef Name=*` to the host's default style (and still accept `.styledef Name=<host default>` for compatibility); writers write `.styledef Name=*` whenever the default style is customized. (b) No: keep forbidding `.styledef Name=*` and require naming the host's default style (`Normal`). Recommended: (a), because it completes the `*` portability design already used in `.style`, `BasedOn`, `Next`, and `.table`. Assumed until answered: (b) (keep current spec until approved).**

A1: (a), drop `<host default>` - nobody uses it.

## Strengthen List Numbering (`ListStart`, `ListLevel`, `ListFormat`)

Currently, `ListKind=Number` (4.2) only numbers consecutive paragraphs of the same style starting at `1.`. That cannot represent ordered lists starting at a number other than 1 (`5. Fifth item`, which Markdown supports), nested lists where a sub-list does not reset the outer list's counter, or multi-paragraph list items where an explanation or code block appears between items 1 and 2.

Evaluate and ask the user whether to add optional paragraph properties in 4.2 (with no new directives): `ListStart` (integer `>= 1`, sets the item number for that paragraph and continues sequentially), `ListLevel` (integer `0` to `8`, default `0`, so deeper levels or continuation paragraphs do not reset outer counters), and optionally `ListFormat` (`Decimal`, `LowerAlpha`, `UpperAlpha`, `LowerRoman`, `UpperRoman`; default `Decimal`).

**Q1: Should STEAM 2.0 add richer list properties to Section 4.2 so ordered lists can start at any number (e.g. `5.`), nest without resetting outer counters, or use `a.`/`i.` numbering? (a) Add `ListStart` (integer `>= 1`) and `ListLevel` (integer `0..8`, default `0`) now, and also `ListFormat` (`Decimal`, `LowerAlpha`, `UpperAlpha`, `LowerRoman`, `UpperRoman`; default `Decimal`). (b) Add only `ListStart` and `ListLevel` (keep numbering decimal `1.`, `2.`). (c) Add only `ListStart` (for Markdown's `5. Fifth item` round-tripping) and defer nesting/formats. (d) Keep list numbering as-is for v2.0 and defer all three to v2.1. Recommended: (b) or (a), because Markdown (MaxMark/MarkPad) already needs `ListStart` and nested lists (`ListLevel`), and both are simple optional paragraph keys that older readers ignore cleanly. Assumed until answered: (d) until approved.**

A: (a)

## Add Page Margins and Metadata Fields to `.pagestyle`

`.pagestyle` (5.21) defines paper size, orientation, headers, footers, and header/footer fonts, yet cannot specify page margins—the most commonly customized print setting alongside paper and orientation—nor a starting page number, nor `{{Author}}` and `{{Organization}}` fields despite 5.13 defining `.author` and `.organization` alongside `.title`.

Evaluate and ask the user whether to add `Margins` (thickness, e.g., `Margins=1in` or `Margins=1in 0.75in 1in 0.75in`), `FirstPageNumber` (integer, default `1`), and `{{Author}}` / `{{Organization}}` header/footer fields to `.pagestyle` (5.21).

**Q1: Which of these additions should go into `.pagestyle` (5.21) for version 2.0? (a) All three: `Margin` (thickness — singular `Margin` to match `.paragraph` and `.tablestyledef`, or `Margins`?), `FirstPageNumber` (integer, default `1`), and `{{Author}}` / `{{Organization}}` fields. (b) Only `Margin` and `{{Author}}` / `{{Organization}}` (skip `FirstPageNumber`). (c) None for v2.0; defer to v2.1. Recommended: (a) using `Margin` (matching 4.2 and 5.12's key naming convention), because page margins and author/organization headers are standard print settings with almost zero complexity. Assumed until answered: (c) until approved.**

A1: (a)

## Support Proportional Line Spacing

`LineSpacing` (4.2) is currently additive-only (`length`, e.g., `+2.5px`), whereas word processors commonly use proportional line spacing (`1.15`, `1.5`, `2.0`).

Evaluate and ask the user whether to allow percentage values on `LineSpacing` (e.g., `LineSpacing=150%`, mirroring `.table Width=50%`) or clarify/replace `TextHeight` in 4.2 so documents can express standard proportional line spacing without breaking existing pixel/point values.

**Q1: Today `LineSpacing=2.5` adds 2.5 px below each line, so there is no way to ask for standard 1.5x or double line spacing. Should Section 4.2 add proportional line spacing? (a) Allow a percentage on `LineSpacing` (for example `LineSpacing=150%` for 1.5x line height, keeping bare numbers and units like `2.5` or `4pt` as additive lengths, matching `.table Width=50%`). (b) Add a separate `LineHeight` multiplier property (e.g. `LineHeight=1.5`) alongside `LineSpacing`. (c) Keep `LineSpacing` additive-only for v2.0. Recommended: (a), because it reuses the existing key and `.table`'s `length|percentage` pattern with zero extra keys. Assumed until answered: (c) until approved.**

A: (a)

## Let Cell `.paragraph Align=...` Override `.table ColumnAlign`

In Section 5.9, a non-`None` `ColumnAlign` "replaces the `Align` of the paragraphs in it", overriding even an explicit `.paragraph Align=...` on a single cell. That makes it impossible to center a single header cell or left-align one footnote cell in a right-aligned numeric column.

Evaluate and ask the user whether to place `ColumnAlign` between layer 2 (cell style) and layer 3 (`.paragraph`) in Sections 4.3 and 5.9 so `ColumnAlign` acts as the column default while allowing per-cell overrides.

**Q1: In a table with `ColumnAlign=Left Right Right`, if one cell has `.paragraph Align=Center` (for example a centered header or note), which should win? (a) The cell's explicit `.paragraph Align=Center` wins (`ColumnAlign` sits between layer 2 cell style and layer 3 `.paragraph` in 4.3). (b) Keep the current rule where `ColumnAlign` overrides even a cell's `.paragraph Align`. Recommended: (a), because column alignment is a default for the column while `.paragraph` is explicit per-cell direct formatting (note: MaxWrite's `OptimaxTools.RichText` would need a small tweak to check direct override vs. style alignment). Assumed until answered: (b) until approved.**

A1: (a)

## Re-evaluate Broad `.attribute Type=...` Longhand

Section 3.6 requires every reader to accept 16 directives—including `.table`, `.styledef`, `.include`, `.styles`, `.pagestyle`, and `.tableofcontents`—as `.attribute Type=<Name>`. All 16 are new in v2.0 (none existed in v1.0, Section 8.8) and writers never emit the longhand, yet supporting them adds parser complexity and edge cases (such as `.attribute Type=Input, Kind=TextArea` followed by `.value` lines).

Evaluate and ask the user whether Section 3.6 should keep all 16 longhand forms, limit them to legacy or paragraph-level directives, or drop non-inline longhand forms before version 2.0 is finalized.

**Q1: Writers never emit `.attribute Type=Table`, `.attribute Type=StyleDef`, or `.attribute Type=Include`, and version 1.0 had none of those 16 directives. What should Section 3.6 require of readers in version 2.0? (a) Keep all 16 longhand forms as written (MaxWrite already implements them). (b) Limit `.attribute Type=...` to paragraph-level directives (or remove it for structural/file-level directives like `.table`, `.include`, `.styles`, `.tableofcontents`, `.styledef`, `.charstyledef`, `.tablestyledef`, `.documentstyle`, `.pagestyle`). (c) Drop Section 3.6 entirely so every directive has one canonical form (except `.object Type=...` shorthands in 5.7). Recommended: (b) or (c) for a cleaner v2.0 specification if no existing files rely on `.attribute Type=...`; (a) if existing files or tests already depend on it. Assumed until answered: (a) until approved.**

A1: (c)

## Add Bidirectional Text Support (`Direction`)

STEAM supports full Unicode and BCP 47 language tags (4.1, 5.6, 5.13), yet provides no paragraph or document text-direction property, leaving right-to-left scripts (Arabic, Hebrew, Persian) unrepresentable.

Evaluate and ask the user whether to add a `Direction` (`LTR`, `RTL`, or `Auto`; default `LTR` or `Auto`) property on paragraph styles and `.paragraph` (4.2).

**Q1: Should Section 4.2 add a paragraph text-direction property `Direction` (`LTR`, `RTL`, or `Auto`) so right-to-left documents and paragraphs can be represented in STEAM 2.0? (a) Yes, add `Direction` (`LTR`, `RTL`, `Auto`; default `Auto` or `LTR`) on `.styledef` and `.paragraph` (applications that do not yet lay out RTL keep the key and ignore its effect, per 4.2). (b) Defer to v2.1. Recommended: (a) with default `LTR` (matching current behavior), since adding it to 4.2 is trivial and future-proofs STEAM for RTL languages without requiring immediate RTL rendering. Assumed until answered: (b) until approved.**

A1: (a), as recommended.

## Support `webp` in `.image` and `BackColor` in `.documentstyle`

Two modern format gaps: (1) `.image Type` (5.8) lists `png`, `jpeg`, `gif`, `bmp`, and `tiff` but omits `webp`, which is standard and meaningfully shrinks base64-embedded pictures; (2) `.documentstyle` (5.14) defines five editor-chrome colors (`SelectionColor`, `SelectionTextColor`, `OutlineSelectionColor`, `InsertionLineColor`, `CaretColor`) yet has no document canvas background color (`BackColor` or `PageColor`) for themed stylesheets (e.g., sepia or dark themes), while `OutlineSelectionColor` and `InsertionLineColor` are tied to one editor's outline-tree UI.

Evaluate and ask the user whether to add `webp` to `.image Type` (5.8), add `BackColor` / `PageColor` to `.documentstyle` (5.14), and keep or move out the editor-specific outline chrome keys.

**Q1: Should `.image Type` (5.8) add `webp` alongside `png`, `jpeg`, `gif`, `bmp`, and `tiff`? (a) Yes, add `webp` (readers on platforms without a WebP decoder still fall back to a labeled placeholder per Section 6). (b) No, keep the current five formats. Recommended: (a), because WebP is standard in 2026 and keeps base64 blocks much smaller. Assumed until answered: (b) until approved.**

A1: (a)

**Q2: Should `.documentstyle` (5.14) gain a document canvas background color (`BackColor`, matching 4.1/4.2, or `PageColor`) so stylesheets can theme the whole page background (for example dark or sepia themes)? (a) Yes, add `BackColor` (default: the application's background). (b) Yes, add `PageColor`. (c) No, leave `.documentstyle` as-is. Recommended: (a) (`BackColor`), consistent with `BackColor` elsewhere in STEAM. Assumed until answered: (c) until approved.**

A2: (a)

**Q3: Should `OutlineSelectionColor` and `InsertionLineColor` remain in `.documentstyle` (5.14)? (a) Keep them as optional keys (already implemented in MaxWrite). (b) Remove them from the core specification (MaxWrite can still keep them as application-specific keys since readers preserve unknown keys). Recommended: (a) to avoid breaking MaxWrite's existing stylesheets, while noting they apply only to applications with an outline view. Assumed until answered: (a).**

A3: (a), and explain that this is an application-specific directive, and example of one that  applications that don't care about are supposed to ignore, but keep.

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
