---
Title: TO-DO
---

# TO-DO STEAM (the specification)

> **IMPORTANT**: Follow the instructions found in
> [`TO-DO-INSTRUCTIONS.md`](TO-DO-INSTRUCTIONS.md).
>
---

## Fix Specification Contradictions, Grammar Mismatches, and Editorial Issues

Resolve the following internal contradictions, Appendix A grammar mismatches, and editorial issues in `Documents/steam-document-format.md`. Ask the user where an item requires a behavior decision rather than a mechanical consistency fix (`AGENTS.md`, section 3).

- **`.tableofcontents` in an included file (5.18 vs. 5.23):** Section 5.18 says file-level directives (`.title`, `.pagestyle`, etc.) are not read—the included file keeps them, and when the included text is edited and expanded inline they are left out—yet says a `.tableofcontents` in an included file is "not read either, but kept (5.23)", while 5.23 says it is "kept as an unknown directive is (3.4)". Keeping it as an unknown directive on the parent document would write `.tableofcontents` into the parent when expanded and make it active on the next open. Resolve whether it is ignored like `.pagestyle` (staying only in the unedited included file) or specify its exact fate on expansion.

A: Ignored like `.pagestyle`.

- **Unclosed `.image` blocks and `data-line` vs. `..` text lines (2.3, 3.4, 6, Appendix A):** Appendix A defines `data-line = "." *uchar`, which matches lines starting with `..` (two periods) and contradicts `line`'s comment (`inside a block, a directive line is a data line`) and 3.4 ("MUST begin every one of them with a single period ... and never with two"). Section 6 ends an `.image` block with no `.end Image` "at the first line that does not start with a period", which would swallow a `..text` paragraph following it. Change Appendix A to `data-line = "." [ not-period *uchar ]` and Section 6 to "at the first line that does not start with a single period" (i.e., any `text-line`).
- **Appendix A grammar mismatches (`separator`, `end-line`, `key`/`keyless`, `file`, and 5.22 `.value`):** (1) `directive` and `value-lines` reuse `separator = *WSP "=" *WSP / 1*WSP` for inert directives, contradicting 3.1 and 5.13 (where inert text takes exactly one `WSP` or `"="`), so a grammar-based parser on `.value = total` or `.title  Indented` would eat the `=` or extra spaces; add a dedicated `inert-sep = WSP / "="` rule. (2) Section 5.22 says `.value` is inert "as in 5.13" but omits mentioning `=` as a separator; clarify whether `.value=text` is accepted and confirm `.value =text` has value `=text`. (3) `end-line = "." "end" separator "image" *WSP` forbids quoted `.end "Image"` even though 3.1 lists `.end` as taking a positional value. (4) Section 5.18 says `.include a=b.steam` splits at the first `=` into an unknown key `a`, whereas in Appendix A `key` requires `ALPHA *( ALPHA / DIGIT / "_" )` and `keyless-char` forbids `=`, leaving `.include path/a=b.steam` and `.include 1=2.steam` matching neither. (5) The `file` comment (`the last line, if empty, is no line (2.4)`) conflicts with 2.4 for a 0-byte empty file, which is one empty paragraph.
- **Literal `U+2028` (Line Separator) in text lines (2.1, 2.2, 2.6, Appendix A):** Section 2.1 and `uchar` allow `U+2028` inside a text line, yet 2.6 uses `U+2028` as the decoded representation of a `\` soft line break, making a raw `U+2028` indistinguishable from a soft line break once decoded and turning it into `\<EOL>` on write. State in 2.1/2.6 whether raw `U+2028` in a text line is treated as a line break and MUST NOT be written raw by writers (like `U+001B`), and cross-reference `U+FFFC` (5.7) in 2.1 alongside `U+001B`.
- **Duplicate definitions in Section 6 vs. `.styles` / `.include` (6, 5.18, 5.19, Appendix B):** Section 6 states unconditionally "A duplicate definition: the first is used, the later ones are kept", whereas Appendix B does not keep overridden definitions from `.styles` or `.include` (such as `Emphasis` in `house.styles.steam`). Clarify in Section 6 that keeping later duplicate definitions applies to duplicates within the document's own file, not to definitions overridden from `.styles` or `.include`.
- **CheckBox key mismatch between `.object` and `.input` (5.7 vs. 5.22):** Both sections declare `.object Type=CheckBox` and `.input Kind=CheckBox` to be "the same object", yet `.object Type=CheckBox` supports `Height` and `VerticalAlign` (default `Middle`) while `.input` lists neither. Clarify whether `.input` accepts `Height` and `VerticalAlign` (for `CheckBox` or all input kinds).

A: Yes it does accept both, when appropriate (I am not sure what a Dropdown's VerticalAlign would mean).

- **`FontStyle` vs. `HeaderFontStyle` / `FooterFontStyle` semantics (4.1 vs. 5.21):** Section 5.21 explicitly defines empty `HeaderFontStyle=` as "neither bold nor italic", makes `B` replace the style (clearing italic), and invalidates the key on unknown letters. Section 4.1 implies `FontStyle=B` only sets `Bold=True` and leaves `Italic`, `Underline`, and `Strikethrough` unset/inherited, but never states this explicitly, nor what empty `FontStyle=` or unknown letters (`FontStyle=BX`) do.

A: `FontStyle=` means all attributes are unset/inherited, `FontStyle=none` resets all attributes to false. `FontStyle=B` only sets `Bold=True` and leaves `Italic`, `Underline`, and `Strikethrough` unset/inherited. 

- **`.border` and `ColumnAlign` in the property cascade (4.3, 4.2, 5.9, 5.15):** Section 5.15 layers each `.border` over "the paragraph's style, its `.paragraph` and the `.border` directives before it", placing `.border` above `.paragraph` regardless of file order, which 4.3 omits; clarify whether `.border` always overrides `.paragraph` or combines with it in file order. Section 5.9 says a non-`None` `ColumnAlign` replaces paragraph `Align`, which is also absent from 4.3. Section 4.2 (`BorderColor`) omits the default border color (the text color) that 5.15 states.
- **Editorial and convention fixes:** (1) Wrap the 8 `text` syntax-summary lines exceeding 75 characters (`AGENTS.md`, Rule 4): lines 1378–1379 (`.table`), 1863 (`.border`), 1967 (`.horizontalrule`), and 2314–2317 (`.pagestyle`). (2) Replace Windows-centric "the system's ANSI code page" in 2.1 with platform-neutral wording (such as "a legacy single-byte code page, such as the system's ANSI code page on Windows, or Windows-1252"). (3) Add `Source` as a fallback placeholder label in Section 6 (line 2621) for missing or undecodable linked pictures that have no `Alt` or `.image` `Name`. (4) State in 5.15 whether a writer omits `Thickness` when it is `1` (matching Appendix B line 2898 and the omission rules in 5.16, 5.17, 5.20, and 5.22). (5) Add a note in 2.5.2 that because a trailing line ending at EOF adds no empty paragraph (2.4), a writer whose last paragraph ends with a soft line break must write a blank line after the `\` line (two line endings at EOF) to avoid triggering Section 6 recovery on read.

## Harden `.include` and `.styles` Security and Version Checks

Address two security and version-handling gaps for included files in `Documents/steam-document-format.md`:

- **Path-traversal consent for `.include` and `.styles` (Section 7):** Section 7 recommends loading a linked picture "only from a local path, and only with the user's consent for a path outside the document's folder", but omits that path-traversal consent rule under *Included files*. Because readers MUST NOT require `.steam` extensions (section 2) or `.steamdoc` headers (5.1), an untrusted file containing `.include ../../secrets.txt` or an absolute local path will read arbitrary local text files directly into the document as paragraphs, which could then be exfiltrated on save or export. Add user-consent (or default refusal) guidance for `.include` and `.styles` paths outside the document's folder at least as strongly as for linked pictures.
- **Higher major version in an included file (5.1, 5.18):** Because 5.18 ignores an included file's `.steamdoc`, opening a `v2.0` file that includes a `v3.0` file suppresses the higher-major-version warning before saving (5.1). Decide and document whether a reader should still check an included file's `.steamdoc` solely for that warning.

## Clarify Table Directive Interactions and Edge Cases

Resolve underspecified table rules in Section 5.9 (and related sections) of `Documents/steam-document-format.md`. Ask the user where behavior is a design choice (`AGENTS.md`, section 3).

- **Pending paragraph directives before `.table`:** Specify what happens to `.style`, `.paragraph`, `.attribute`, `.anchor`, or `.border` placed directly before a `.table` (or before a nested `.table`): under 3.3 ("the first paragraph that starts after them") they would attach to Cell 1 (or descend into a nested table's Cell 1), while under 5.9 ("A table leaves the style in effect as it was") it is unclear whether `.style Heading 1` right before `.table` changes the style in effect for the paragraph after the table, styles Cell 1, or is ignored.
- **Complete list of cell directives and page breaks inside cells:** Section 5.9 lists only `.style`, `.paragraph`, `.attribute`, `.object`, and `.link` as directives a cell may have, omitting `.border`, `.anchor`, `.horizontalrule`, `.pagebreak`, `.input`, and `.language`. Clarify that any paragraph directive (3.3) is allowed on a cell, and specify what `.pagebreak` and `PageBreakBefore=True` do inside a table cell (ignored, break before the row, or break inside the cell).
- **`.language` inside a table:** Unlike `.style`, `.language` has no table scoping rule. Specify whether `.language fr-FR` before a cell applies only to that cell, to the rest of the table, or past the table as well.
- **Invalid or excess entries in `ColumnAlign` and `ColumnWidth`:** Specify what happens when a list has more entries than `Columns`, when one entry is invalid (does only that entry fall back to `None`/`auto`, or is the whole key ignored?), when `ColumnWidth` has `0*`, a negative share, or a negative length, and how columns shrink when fixed column widths sum to more than the table's `Width` (5.9 says the table is never wider, but not how it fits).
- **Out-of-range `HeaderRows`:** Specify whether a negative `HeaderRows` or one greater than `Rows` is clamped to `0..Rows` or treated as missing (default `1`).

## Clarify Syntax, Property, Object, Heading, and Page-Style Edge Cases

Resolve the following edge cases in `Documents/steam-document-format.md`. Ask the user where behavior is a design choice (`AGENTS.md`, section 3).

- **Syntax and parsing (2.1, 3.1, 3.2, 3.3, 3.4, 5.2, 5.13, 6):**
  - Specify whether empty values on required keys (`Name=`, `ID=`, `Target=`, `Source=`, `.style` with no argument, `.style ""`) count as missing or valid, and what empty `.title`, `.author`, `.language`, or `.comment` lines mean.
  - State whether trailing or empty comma-separated slots in keyed parameters (`.attribute Offset=0, Length=5,` or `,,`) are ignored or make the directive malformed.
  - For the original v1.0 quoted parameter form (3.1), clarify whether the right-hand side after splitting at the first `=` (e.g., `"Alt=""quoted"""`) is taken literally or unquoted a second time.
  - In Section 6's malformed-quote recovery ("as far as a bare value goes (to the next comma)"), clarify on `Alt="foo, bar" baz, ToolTip=hi` whether scanning rewinds to the comma after `foo` or stops at the comma after `baz`.
  - State whether length units (`px`, `pt`, `in`, `cm`, `mm`) are case-insensitive and whether `+1`, `.5`, and `1.` are valid `Number`s (3.2).
  - Address `U+0000` (NUL) and C0 control characters permitted by `uchar` (2.1, Appendix A): consider forbidding `U+0000` in writers and specifying defensive handling in readers.
  - State explicitly that `.producer` timestamp sorting compares UTC instants (not strings) when numeric offsets differ, and confirm that zone-less timestamps (`2026-09-18T22:34:09`) count as unreadable (3.2, 5.2).
  - Confirm that trailing unknown directives (3.4) and trailing mid-document `.language` directives at EOF do not create a final empty paragraph (3.3).
- **Properties and styles (3.2, 4.1, 4.2, 5.10, 5.15):**
  - Define valid bounds (e.g., `> 0` or `>= 0`) for numeric properties that currently have none: `FontSize`, `TextHeight`, `Margin`, `Padding`, `BorderThickness`, `CellPadding`, `ColumnLineThickness`, `RowLineThickness`, image/checkbox/input `Width` and `Height`, `.horizontalrule` `Thickness`, `.documentstyle` `Width`, `.input` `Lines`, and negative `OutlineLevel` (`> 6` is clamped to `6`, while `< 0` is unmentioned).
  - Clarify `TextHeight` (4.2): whether it scales font size uniformly, scales glyph height vertically, or scales line height, and whether it multiplies direct `.attribute FontSize` runs inside the paragraph.
  - Clarify `ListKind=Number` (4.2) when `.paragraph ListKind=Number` is applied directly to paragraphs in the default style (`*`) next to non-list paragraphs of `*` ("run of consecutive `ListKind=Number` paragraphs of the same style"), and state that `Bullet`'s "one to four characters" counts Unicode code points (2.6).
  - Specify precedence when both `SmallCaps=True` and `AllCaps=True` apply to the same text (4.1).
  - Reference CSS Color Module Level 4 (148 named colors, including `RebeccaPurple` and `Gray`/`Grey` variants) in 3.2, and note explicitly that `#AARRGGBB` puts alpha first unlike CSS `#RRGGBBAA`.
  - Add implicitly used styles—`Hyperlink` (from `.link`) and `TOC`..`TOC 6` (from `.tableofcontents`)—to the list of referenced styles a writer SHOULD write in 5.10 (or state their rule explicitly).
  - Clarify in 5.15 when a writer emits `.border Side=..., Thickness=0` (needed when removing a side inherited from a style's border, redundant when the style has no border).
- **Objects, anchors, headings, and TOC (3.3, 3.6, 5.6, 5.7, 5.16, 5.22, 5.23, 6):**
  - Clarify in Section 6 whether `.object` placeholder binding runs exact matches before fallback recovery (a two-pass algorithm prevents an earlier off-by-one `.object` from stealing a later `.object`'s exact U+FFFC), and how equidistant ties for "nearest U+FFFC or ESC" are broken.
  - Clarify whether `.object Type=Image` with neither `ID` nor `Source` (5.7) is ignored and kept (missing required key) or rendered as a broken-image placeholder.
  - Clarify whether `.value` lines attach directly after `.object Type=Input, Kind=TextArea` and `.attribute Type=Input, Kind=TextArea` (3.6, 5.22), and note in 3.3 that definitions cannot stand between an `.input` and its `.value` lines.
  - Clarify that for a zero-length `.anchor`, `Offset == paragraph.Length` is a valid caret position at the end of the paragraph rather than "past the end" (5.16, 6).
  - Name the exact Unicode General Categories (`L`, `M`, `N`, `Pc`, `U+002D`, and `White_Space`) in 5.6 (*Heading names*, steps 3–4), and clarify whether a `Hidden=True` heading gets a heading name and appears in a `.tableofcontents`.
  - In 5.23 (`.tableofcontents`), clarify whether "counted from the shallowest heading it lists" means the shallowest heading actually present and listed (so level 3 gets `TOC` when `From=2` and there are no level-2 headings) or relative to `From`, and clarify that `.tableofcontents` is valid at the very start or very end of a document, not only strictly between two paragraphs.
- **`.language` header rules and `.pagestyle` edge cases (5.13, 5.19, 5.21):**
  - Clarify whether `.language` "before the first paragraph, in the file's header" means anywhere before the first paragraph (even after `.styledef` or `.style`), and what `.language *` means in the header.
  - In 5.21, specify what happens when a header/footer contains three or more `|` characters (4+ parts), how `{{Date}}` and `{{Time}}` are formatted, what `{{Title}}`/`{{FileName}}`/`{{FilePath}}` produce when empty or unsaved, what counts as "room inside the braces", and whether literal `{{Bar}}` or `{{Page}}` can be escaped (in headers/footers and `.input` `Choices`).
  - Clarify whether a `.pagestyle` line with zero valid keys still overrides a stylesheet's `.pagestyle` (5.19, 5.21), and warn writers that when editing one page-style property on a document linked to a stylesheet via `.styles`, writing any `.pagestyle` line sets aside the entire stylesheet page style, so all page-style keys differing from the application's defaults (including ones from the stylesheet) must be written out.

## Allow `.styledef Name=*` for Portable Default-Style Overrides

Section 5.10 introduces `*` so files can refer to the document's default style without naming the host application's style (`Normal` in one application, `Paragraph` in another), yet forbids `.styledef Name=*` ("not a definition, and is kept") and requires redefining the default style using the host's own name (e.g., `.styledef Name=Normal`). If Application A (`Normal`) writes a document that customizes the default font and Application B (`Paragraph`) opens it, Application B treats `Normal` as an ordinary unused style while every default-style paragraph and `.style *` gets Application B's unmodified `Paragraph` style.

Evaluate and ask the user whether to allow `.styledef Name=*` to define overrides on the document's default style (while readers still accept `.styledef Name=<host default>` for compatibility, and canonical writers write `.styledef Name=*` whenever the default style is customized).

## Strengthen List Numbering (`ListStart`, `ListLevel`, `ListFormat`)

Currently, `ListKind=Number` (4.2) only numbers consecutive paragraphs of the same style starting at `1.`. That cannot represent ordered lists starting at a number other than 1 (`5. Fifth item`, which Markdown supports), nested lists where a sub-list does not reset the outer list's counter, or multi-paragraph list items where an explanation or code block appears between items 1 and 2.

Evaluate and ask the user whether to add optional paragraph properties in 4.2 (with no new directives): `ListStart` (integer `>= 1`, sets the item number for that paragraph and continues sequentially), `ListLevel` (integer `0` to `8`, default `0`, so deeper levels or continuation paragraphs do not reset outer counters), and optionally `ListFormat` (`Decimal`, `LowerAlpha`, `UpperAlpha`, `LowerRoman`, `UpperRoman`; default `Decimal`).

## Add Page Margins and Metadata Fields to `.pagestyle`

`.pagestyle` (5.21) defines paper size, orientation, headers, footers, and header/footer fonts, yet cannot specify page margins—the most commonly customized print setting alongside paper and orientation—nor a starting page number, nor `{{Author}}` and `{{Organization}}` fields despite 5.13 defining `.author` and `.organization` alongside `.title`.

Evaluate and ask the user whether to add `Margins` (thickness, e.g., `Margins=1in` or `Margins=1in 0.75in 1in 0.75in`), `FirstPageNumber` (integer, default `1`), and `{{Author}}` / `{{Organization}}` header/footer fields to `.pagestyle` (5.21).

## Support Proportional Line Spacing

`LineSpacing` (4.2) is currently additive-only (`length`, e.g., `+2.5px`), whereas word processors commonly use proportional line spacing (`1.15`, `1.5`, `2.0`).

Evaluate and ask the user whether to allow percentage values on `LineSpacing` (e.g., `LineSpacing=150%`, mirroring `.table Width=50%`) or clarify/replace `TextHeight` in 4.2 so documents can express standard proportional line spacing without breaking existing pixel/point values.

## Let Cell `.paragraph Align=...` Override `.table ColumnAlign`

In Section 5.9, a non-`None` `ColumnAlign` "replaces the `Align` of the paragraphs in it", overriding even an explicit `.paragraph Align=...` on a single cell. That makes it impossible to center a single header cell or left-align one footnote cell in a right-aligned numeric column.

Evaluate and ask the user whether to place `ColumnAlign` between layer 2 (cell style) and layer 3 (`.paragraph`) in Sections 4.3 and 5.9 so `ColumnAlign` acts as the column default while allowing per-cell overrides.

## Re-evaluate Broad `.attribute Type=...` Longhand

Section 3.6 requires every reader to accept 16 directives—including `.table`, `.styledef`, `.include`, `.styles`, `.pagestyle`, and `.tableofcontents`—as `.attribute Type=<Name>`. All 16 are new in v2.0 (none existed in v1.0, Section 8.8) and writers never emit the longhand, yet supporting them adds parser complexity and edge cases (such as `.attribute Type=Input, Kind=TextArea` followed by `.value` lines).

Evaluate and ask the user whether Section 3.6 should keep all 16 longhand forms, limit them to legacy or paragraph-level directives, or drop non-inline longhand forms before version 2.0 is finalized.

## Add Bidirectional Text Support (`Direction`)

STEAM supports full Unicode and BCP 47 language tags (4.1, 5.6, 5.13), yet provides no paragraph or document text-direction property, leaving right-to-left scripts (Arabic, Hebrew, Persian) unrepresentable.

Evaluate and ask the user whether to add a `Direction` (`LTR`, `RTL`, or `Auto`; default `LTR` or `Auto`) property on paragraph styles and `.paragraph` (4.2).

## Support `webp` in `.image` and `BackColor` in `.documentstyle`

Two modern format gaps: (1) `.image Type` (5.8) lists `png`, `jpeg`, `gif`, `bmp`, and `tiff` but omits `webp`, which is standard and meaningfully shrinks base64-embedded pictures; (2) `.documentstyle` (5.14) defines five editor-chrome colors (`SelectionColor`, `SelectionTextColor`, `OutlineSelectionColor`, `InsertionLineColor`, `CaretColor`) yet has no document canvas background color (`BackColor` or `PageColor`) for themed stylesheets (e.g., sepia or dark themes), while `OutlineSelectionColor` and `InsertionLineColor` are tied to one editor's outline-tree UI.

Evaluate and ask the user whether to add `webp` to `.image Type` (5.8), add `BackColor` / `PageColor` to `.documentstyle` (5.14), and keep or move out the editor-specific outline chrome keys.

## Expand `.tablestyledef` Styling and Future-Proof Merged Cells

`.tablestyledef` (5.12) currently supports only solid grid lines with uniform row thickness and no alternating row shading, and 5.9 defers merged cells without noting how a future version could add them without breaking v2.0 readers.

Evaluate and ask the user whether to add `BorderStyle` (`Solid`, `Dashed`, `Dotted`, `Double`), `HeaderBorderThickness` (or `HeaderRowLineThickness`), and `StripeColor` (alternating row shading) to `.tablestyledef` (5.12), and whether to reserve a forward-compatible direction for future merged cells in 5.9 (e.g., cell-level `ColSpan`/`RowSpan` while keeping `Columns × Rows` cell count or a skip marker).

## Distinguish Document Remarks From In-Place File Comments

`.comment` (5.13) is document metadata that writers gather into the file header, so there is currently no standard way to leave an in-place comment in a hand-edited `.steam` file or stylesheet that stays where it was written.

Evaluate and ask the user whether to document explicitly that `.comment` is strictly document metadata (not an in-place source comment) and/or introduce a lightweight in-place remark convention for hand-edited `.steam` files and stylesheets.

# END-OF-TO-DO
