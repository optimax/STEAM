---
Title: TO-DO
---

# TO-DO STEAM (the specification)

> **IMPORTANT**: Follow the instructions found in
> [`TO-DO-INSTRUCTIONS.md`](TO-DO-INSTRUCTIONS.md).
>
---

## Harden `.include` and `.styles` Security and Version Checks

Address two security and version-handling gaps for included files in `Documents/steam-document-format.md`:

- **Path-traversal consent for `.include` and `.styles` (Section 7):** Section 7 recommends loading a linked picture "only from a local path, and only with the user's consent for a path outside the document's folder", but omits that path-traversal consent rule under *Included files*. Because readers MUST NOT require `.steam` extensions (section 2) or `.steamdoc` headers (5.1), an untrusted file containing `.include ../../secrets.txt` or an absolute local path will read arbitrary local text files directly into the document as paragraphs, which could then be exfiltrated on save or export. Add user-consent (or default refusal) guidance for `.include` and `.styles` paths outside the document's folder at least as strongly as for linked pictures.
- **Higher major version in an included file (5.1, 5.18):** Because 5.18 ignores an included file's `.steamdoc`, opening a `v2.0` file that includes a `v3.0` file suppresses the higher-major-version warning before saving (5.1). Decide and document whether a reader should still check an included file's `.steamdoc` solely for that warning.

**Q1: If an untrusted document includes a file outside its own folder (such as `.include ../../notes.txt` or `.styles C:/shared/house.styles.steam`), what should Section 7 recommend? (a) Require the user's consent before reading any `.include` or `.styles` outside the document's folder, matching linked pictures (still allowing a reader to refuse them altogether in untrusted files). (b) Require consent only for `.include`, and allow `.styles` outside the document's folder without asking (since shared stylesheets often live in a parent or central folder, and `.styles` reads no paragraphs). Recommended: (a) for both, because `.styles` can still probe local files or embed unexpected images/styles, and a user can easily approve a shared stylesheet folder. Assumed until answered: (a).**

A1: (a)

**Q2: If a `v2.0` document includes a file whose first line is `.steamdoc v3.0` (a higher major version), should the reader still warn the user before saving (5.1), even though 5.18 otherwise ignores the included file's `.steamdoc`? (a) Yes: check an included file's `.steamdoc` solely to trigger the higher-major-version warning if its content could be misread or written back on edit. (b) No: keep ignoring an included file's `.steamdoc` completely, since the included file itself is never written back unless the user edits its text. Recommended: (a), because editing an included v3.0 chapter and saving would silently expand misread v3.0 content into the v2.0 document. Assumed until answered: (a).**

A2: (a)

## Clarify Table Directive Interactions and Edge Cases

Resolve underspecified table rules in Section 5.9 (and related sections) of `Documents/steam-document-format.md`. Ask the user where behavior is a design choice (`AGENTS.md`, section 3).

- **Pending paragraph directives before `.table`:** Specify what happens to `.style`, `.paragraph`, `.attribute`, `.anchor`, or `.border` placed directly before a `.table` (or before a nested `.table`): under 3.3 ("the first paragraph that starts after them") they would attach to Cell 1 (or descend into a nested table's Cell 1), while under 5.9 ("A table leaves the style in effect as it was") it is unclear whether `.style Heading 1` right before `.table` changes the style in effect for the paragraph after the table, styles Cell 1, or is ignored.
- **Complete list of cell directives and page breaks inside cells:** Section 5.9 lists only `.style`, `.paragraph`, `.attribute`, `.object`, and `.link` as directives a cell may have, omitting `.border`, `.anchor`, `.horizontalrule`, `.pagebreak`, `.input`, and `.language`. Clarify that any paragraph directive (3.3) is allowed on a cell, and specify what `.pagebreak` and `PageBreakBefore=True` do inside a table cell (ignored, break before the row, or break inside the cell).
- **`.language` inside a table:** Unlike `.style`, `.language` has no table scoping rule. Specify whether `.language fr-FR` before a cell applies only to that cell, to the rest of the table, or past the table as well.
- **Invalid or excess entries in `ColumnAlign` and `ColumnWidth`:** Specify what happens when a list has more entries than `Columns`, when one entry is invalid (does only that entry fall back to `None`/`auto`, or is the whole key ignored?), when `ColumnWidth` has `0*`, a negative share, or a negative length, and how columns shrink when fixed column widths sum to more than the table's `Width` (5.9 says the table is never wider, but not how it fits).
- **Out-of-range `HeaderRows`:** Specify whether a negative `HeaderRows` or one greater than `Rows` is clamped to `0..Rows` or treated as missing (default `1`).

**Q1: If paragraph directives stand directly before `.table` (for example `.style Heading 1` or `.anchor ID=t1` on the line before `.table Columns=2, Rows=2`), what should happen to them? (a) They attach to the first cell (Cell 1) — and `.style` there styles Cell 1 only without changing the style in effect after the table (matching 3.3's "first paragraph after them" and what MaxWrite's `SteamReader` currently does). (b) Paragraph directives before `.table` are kept as misplaced/unknown directives (3.4) rather than leaking into Cell 1, except `.style` which updates the style in effect for after the table. Recommended: (a), because it keeps the rule simple ("pending directives always belong to the next paragraph") and matches MaxWrite today. Assumed until answered: (a).**

A1: (a)

**Q2: What should `.pagebreak` or `.paragraph PageBreakBefore=True` inside a table cell do when printing? (a) Ignored for pagination (kept in the file, and `.pagebreak` still takes its placeholder position in the cell, since a page break inside one cell of a multi-column row is ill-defined). (b) Breaks the page before the table row that holds the cell. Recommended: (a), because every renderer handles it consistently without row-splitting surprises. Assumed until answered: (a).**

A2: (a)

**Q3: If `.language fr-FR` appears inside a table (before a cell), how far does it reach? (a) Like `.style`, a table scopes it: a `.language` before a cell applies to that cell only (or does not leak out after the table), and cells inherit the language in effect before the table unless overridden. (b) Unlike `.style`, `.language` is a running stream setting that stays in effect for later cells and paragraphs after the table until the next `.language` (matching what MaxWrite's `SteamReader` currently does). Recommended: (a) (scoped so it does not leak past the table, or per-cell like `.style`), for consistency with `.style`, or (b) if you prefer keeping MaxWrite unchanged. Assumed until answered: (b) to match MaxWrite until you choose.**

A3: (a)

**Q4: For `ColumnAlign`, `ColumnWidth`, and `HeaderRows` edge cases: (a) Match MaxWrite's defensive rules: ignore extra list entries beyond `Columns`; treat each invalid list item individually as `None` (for `ColumnAlign`) or `auto` / `1*` (for `ColumnWidth`, including `0*`, negative shares, and fixed widths `< 1` px); clamp `HeaderRows` to `0..Rows`; and when fixed column widths sum to more than the table's `Width`, shrink them proportionally to fit. (b) Reject the whole key as invalid (3.2) when any entry in `ColumnAlign`/`ColumnWidth` is invalid or `HeaderRows` is out of range. Recommended: (a), because partial recovery loses less formatting on hand-edited files and already matches MaxWrite (`SteamReader.TableInProgress`). Assumed until answered: (a).**

A: (a)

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

**Q1: Several edge cases in this task already have clear implementations in MaxWrite (`SteamDirective`, `SteamValues`, `SteamProperties`, `SteamReader`, `SteamContents`, `OptimaxTools.RichText`). Should the specification codify MaxWrite's behavior on all of the following? (1) Empty/whitespace required keys (`Name=`, `ID=`, `Target=`, `Source=`, `.style` empty) count as missing (ignored and kept); empty `.language` is ignored; empty `.title`/`.author`/`.organization`/`.keywords`/`.comment` is empty text. (2) Trailing or empty commas in keyed parameters are ignored; v1.0 quoted `"Key=Value"` is split at first `=` and trimmed without a second unquote; malformed quotes rewind to bare-value scanning to the next comma. (3) Length units are case-insensitive; `+1`, `.5`, `1.` are valid `Number`s; timestamps compare as UTC instants and zone-less timestamps are treated as UTC (or reject zone-less? — see Q2). (4) `TextHeight` multiplies the paragraph's own `FontSize` uniformly (`FontSize × TextHeight`, not overriding explicit `.attribute FontSize`); `AllCaps` wins over `SmallCaps`; negative `OutlineLevel` is ignored; `ListKind=Number` counts consecutive `ListKind=Number` paragraphs of the same style; `Bullet` length is in Unicode code points. (5) `.object` recovery is two-pass (exact matches first, then nearest free U+FFFC/ESC with leftmost tie-break); `.tableofcontents` counts styles from the shallowest heading actually listed and is valid at the start or end of a document; trailing unknown/`.language` directives at EOF do not create an empty paragraph. Choices: (a) Yes, codify all of these as described (except any specific item you note otherwise). (b) Review specific items separately — please list which ones you want different. Recommended: (a), since it aligns the spec with MaxWrite cleanly and avoids churn. Assumed until answered: (a).**

A1: (a)

**Q2: For timestamps with no timezone suffix (such as `2026-09-18T22:34:09`), should a reader: (a) accept them as UTC (what MaxWrite's `SteamValues.TryParseTimestamp` currently does), or (b) treat them as unreadable (requiring `Z` or `±HH:MM`)? Recommended: (a) for defensive reading, while writers always write UTC with `Z`. Assumed until answered: (a).**

A2: (a)

**Q3: What should a reader do with `U+0000` (NUL) in a text line or directive, and with a `Hidden=True` heading? (a) Writers MUST NOT write `U+0000`, and readers MAY drop or replace it; a `Hidden=True` heading still has a name and appears in `.tableofcontents` (or is omitted from `.tableofcontents` — specify which). (b) Keep `U+0000` allowed as any other Unicode character; omit `Hidden=True` headings from `.tableofcontents`. Recommended: forbid `U+0000` in writers (readers drop or replace with U+FFFD for C/native safety) and omit `Hidden=True` paragraphs from `.tableofcontents` (while keeping their heading name, or omitting both). Which combination do you prefer? Assumed until answered: forbid `U+0000` in writers, omit `Hidden=True` headings from `.tableofcontents`.**

A3: As assumed.

**Q4: For `.pagestyle` headers/footers with three or more `|` characters (for example `A|B|C|D`), and for a `.pagestyle` line with zero valid keys when `.styles` is used: (a) Split into at most three parts (everything from the second `|` onward stays in the right part, `C|D`), and a `.pagestyle` line overrides a stylesheet's `.pagestyle` only if it carries at least one valid key (or always, even if empty, matching 5.19's "however few keys it gives"). (b) Drop any parts past the third (`D` ignored), and any `.pagestyle` line overrides the stylesheet. Recommended: (a) keeping `C|D` in the right part so no text is silently lost, and requiring at least one valid key to override a stylesheet's `.pagestyle` (so a damaged `.pagestyle` line does not wipe out the stylesheet). Assumed until answered: (a).**

A: (a)

**Q5: Should `.object Type=Image` with neither `ID` nor `Source` be: (a) shown as a broken-image placeholder (labeled with `Alt`), or (b) ignored and kept as a directive missing a required key (6)? Recommended: (a) (what MaxWrite's `SteamReader.MakeObject` does when neither resolves), so the placeholder character in the text stays an image placeholder rather than turning into a literal period. Assumed until answered: (a).**

A5: (a)

**Q6: Should a writer also write implicitly referenced styles (`Hyperlink` when the document has `.link`, and `TOC`..`TOC 6` when it has `.tableofcontents`) in 5.10, or only when the document modifies them from the application's stylesheet (like the default style)? (a) Only when modified from the application's stylesheet (leaving standard `Hyperlink`/`TOC` definitions out unless customized). (b) Always write them whenever the document has links or a TOC, like any other referenced style. Recommended: (a), to keep simple files with links clean while still preserving custom link/TOC styling. Assumed until answered: (a).**

A6: (a)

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
