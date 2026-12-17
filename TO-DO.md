---
Title: TO-DO
---

# TO-DO STEAM (the specification)

> **IMPORTANT**: Follow the instructions found in
> [`TO-DO-INSTRUCTIONS.md`](TO-DO-INSTRUCTIONS.md).
>
---

## Fix stale draft date, `.style Normal` example, single-period wording, and list-numbering commentary

Fix four stale or contradictory passages in `Documents/steam-document-format.md` left behind by earlier draft edits:

- **Header date (line 3):** Update `2026-12-02` to the current revision date whenever the draft specification changes (the 2026-12-03 edits left it at `2026-12-02`).
- **Single-period wording in Section 2.5.1 (line 159):** Currently reads "A text line that begins with a single period followed by something else is not text: it is a directive line (section 2.3)." This slightly contradicts Section 2.3 (line 114), which states that a line consisting of a single period `.` with nothing after it is also a directive line. Change to "A line that begins with a single period (not followed by a second period) is not text: it is a directive line (section 2.3)."
- **Stale `.style Normal` example in Section 3.3 (line 483):** The example writes `.style Normal` before `An ordinary paragraph.`, which contradicts Section 5.10 (where `Normal` is an ordinary named style and `*` is the default style). Change `.style Normal` to `.style *`. (Leave `.style=Normal` in Section 5.3 line 856 alone, since that example explicitly illustrates the version 1.0 original form.)
- **Stale list-numbering commentary in Section 4.2 (lines 675–677):** Currently reads "`Wash the fruit.` is numbered `1.` and `Cut it.` `2.`: each is numbered in the run of `List Number` paragraphs that it ends, so a paragraph of another style between them would start the count again." That contradicts the `ListLevel` rules directly above it (line 647), where a nested `Bullet` list at level `L+1` or a `ListKind=None` continuation paragraph (`ListLevel > 0`) of another style does not reset level `L`'s counter. Update the commentary to match line 647, and optionally add a short example illustrating `ListLevel`, `ListStart`, and `ListFormat`.

## Sync Appendix A grammar with Sections 2.1, 3.1, and 5.22

Update Appendix A in `Documents/steam-document-format.md` so the ABNF matches the normative text:

- **Trailing commas and empty parameter slots (line 2439):** Section 3.1 (line 401) explicitly allows trailing commas and empty comma-separated slots in keyed parameters (such as `.attribute Offset=0, Length=5,` or `,,`), but Appendix A still has `keyed = parameter *( "," parameter )` where `parameter` cannot be empty. Change `keyed` to `[ parameter ] *( "," [ parameter ] )` with a comment referencing Section 3.1.
- **`U+0000` in character classes (lines 2465–2477):** Section 2.1 (line 97) forbids `U+0000` in writers (and lets readers drop it or replace it with `U+FFFD`), while `uchar` and the rules derived from it (`not-period`, `bare-char`, `keyless-char`, `dq-char`, `sq-char`) start at `%x00-09` with no mention of `U+0000`. Note in the `uchar` comment (or exclude `%x00` for canonical output with a reader note) that writers MUST NOT write `U+0000` (2.1).
- **`.value` lines after `.object Type=Input, Kind=TextArea` (line 2463):** Section 5.22 (line 2174) states that `.value` lines may follow either `.input` of kind `TextArea` or `.object Type=Input, Kind=TextArea`. Update the `value-lines` comment in Appendix A to mention both.

## Fix missing `Offset` in Section 5.7 CheckBox equivalence examples

In `Documents/steam-document-format.md`, Section 5.7 (line 1062) marks `Offset` as `(integer, required)` on `.object`, and Sections 3.1 (line 403) and 6 specify that a directive missing a required key is ignored and kept as unknown. Yet Section 5.7 (lines 1137–1138) writes `.object Type=CheckBox, Name=Agree, Checked=True` and `.object Type=CheckBox, Name=Agree` without `Offset`, treating them as equivalent to `.input Kind=CheckBox` (whose `Offset` defaults to `0`). Add `Offset=0, ` to both `.object` examples in lines 1137–1138 so they are valid `.object` directives.

## Clarify `.note`, `.cell`, `FontStyle=`, and `LineSpacing` interactions

Fill small cross-reference and edge-case gaps introduced by the 2026-12-03 additions in `Documents/steam-document-format.md`:

- **`.note` cross-references (Sections 3.3, 5.9, 5.18, 5.23):**
  - Section 5.18 (*What describes the included file*, line 1827): Explicitly note that `.note` lines in an `.include` file stay in place if the included text is expanded into the document, matching Section 5.13 (line 1523).
  - Section 5.9 (line 1256): Clarify that `.note` (and unknown directives) may stand between cells of a table without counting as cells or interrupting pending cell directives.
  - Section 5.23 (line 2230): Clarify that non-paragraph lines (definitions, `.note`, unknown directives) between a heading and `.tableofcontents` do not prevent that heading from being "the paragraph before it" (the table's own title).
  - Section 3.3 (line 507): Explicitly list `.note` alongside trailing definitions, document directives, and unknown directives as not creating a final empty paragraph at the end of a file (matching Section 5.13).
- **`.cell` edge cases (Sections 5.9, 5.12, 6):**
  - Section 5.9 (line 1254): Include `.cell` in the list of directives that may precede a cell, and clarify directives before a top-level `.table` vs. a nested `.table`: `.cell` before a top-level `.table` is outside any table and kept as unknown (line 1292), whereas `.cell` before a nested `.table` applies to the *outer* table's cell holding that nested table (line 1287) — in contrast to paragraph directives before a nested `.table`, which apply to the first cell *inside* the nested table.
  - Section 5.9 (line 1258): Note that plain-text extraction (2.7) emits an empty line for every covered cell (since writers write covered cells as empty lines).
  - Sections 5.9 and 6 (line 2288): Clarify that a `.cell` standing at the very end of a file inside an incomplete table applies to that implicit empty cell if uncovered, or is ignored and kept as unknown if covered.
  - Section 5.12 (`StripeColor`, line 1490): Clarify that a merged body cell with `RowSpan > 1` takes the striping of its origin row rather than striping only part of the merged cell.
  - Section 5.12 (`HeaderRowLineThickness`, line 1488): Clarify that it applies only when a table has both header rows and body rows (`0 < HeaderRows < Rows`).
- **`FontStyle=` vs. `Inherit` wording (Section 4.1, line 578):** Section 4.1 currently says an empty `FontStyle=` leaves all four flags "unset (inherited)". In a `.styledef` or `.charstyledef` laid over an application style (5.10, 5.11), "inherited" could be confused with `Inherit` (3.2). Clarify that `FontStyle=` leaves all four unset — the same as omitting `FontStyle` — so in an overlaid style definition the application's values stay unless `Bold=Inherit`, `Italic=Inherit`, `Underline=Inherit`, or `Strikethrough=Inherit` are written explicitly.
- **Proportional `LineSpacing` with `TextHeight` (Section 4.2, lines 633–634):** Clarify that a percentage `LineSpacing` (such as `150%`) multiplies the line height after `TextHeight` is applied to the paragraph's `FontSize` (that is, based on `FontSize × TextHeight`), rather than before.

## Clarify list-counter edge cases: `Bullet` at same level, tables, and table cells

Two edge cases in the list-counter rules of Section 4.2 (line 647) and Section 5.9 need a decision:

First, suppose a document has a level-0 numbered item (`1.`), followed by a level-0 bullet item, followed by another level-0 numbered item:

```steam
.style List Number
First item
.style List Bullet
A bullet at the same level
.style List Number
Should this be 1. or 2.?
```

Right now Section 4.2 says a `Bullet` paragraph at level `L` clears counters at levels `> L` (unlike a `None` paragraph at level `L`, which clears `>= L`), which would leave level `0`'s counter alive so the third paragraph becomes `2.`. Also, when a nested `Bullet` list at level `1` appears between two `List Number` items at level `0`, the wording "when the same style continues at level `L`" should state whether each level `L` remembers its own owning style independently of deeper nested items.

Second, Section 4.2 and Section 5.9 do not say what happens when a `.table` or `.tableofcontents` stands between two numbered items, or when numbered list paragraphs appear inside table cells.

**1. Should a `Bullet` paragraph at level `L` clear list counters at levels `>= L` (keeping only shallower levels `< L`), and should each level `L` track its own owning style independently so nested items at deeper levels do not reset level `L`?**

Choices:
- Clear `>= L` on `Bullet` and track the owning style per level `L`: a level-0 bullet restarts a subsequent level-0 numbered list at `1.`, while a nested level-1 bullet inside a level-0 numbered item lets the level-0 list continue at `2.`.
- Keep `> L` on `Bullet`: a level-0 bullet leaves the level-0 numbered counter active.

Recommendation: Clear `>= L` on `Bullet` and track the owning style per level `L`, because `> L` looks like a typo next to `None` clearing `>= L`, and sibling bullets at the same level should end a numbered run. Until answered, assume clearing `>= L` and per-level style tracking.

A1: Clear, as recommended.

**2. How should `.table`, `.tableofcontents`, and table cells affect numbered list counters?**

Choices:
- Reset all document list counters at a top-level `.table` or `.tableofcontents`, and scope list counters independently inside each table cell (matching how Section 5.9 scopes `.style` and `.language`); an author who wants numbering to resume after a table uses `ListStart`.
- Leave outer list counters untouched across a top-level `.table` (still scoping each cell's own counters to that cell), so a table can sit between two items of a numbered list without needing `ListStart`.

Recommendation: Reset outer counters at a top-level `.table` or `.tableofcontents` and scope counters per table cell, because `.table` has no `ListLevel` to distinguish a table inside a list item from a table that ends a list, and `ListStart` already handles explicit continuation. Until answered, assume resetting at top-level `.table`/`.tableofcontents` and scoping per cell.

A2: Reset outer counters at a top-level, as recommended.

## Clarify `.pagestyle` edge cases: `{{Pages}}`, `DifferentEvenPages` with `FirstPageNumber`, and `Margin` vs. headers/footers

Three details of the new `FirstPageNumber` and `Margin` keys in Section 5.21 (`.pagestyle`, lines 2070, 2081–2086) are currently unspecified. Suppose a 5-page chapter sets `FirstPageNumber=10`, so its pages are numbered `10, 11, 12, 13, 14`, and sets `Margin=1in` with a `Header` and `Footer`.

**1. When `FirstPageNumber` is greater than `1`, what should `{{Pages}}` expand to?**

Choices:
- Total number of printed pages in the document (`5` for a 5-page chapter): matches Word (`NUMPAGES`) and LibreOffice, so `{{Pages}}` always means "how many pages this document has."
- The last page's number (`FirstPageNumber + pageCount - 1`, so `14` for pages 10–14): makes `Page {{Page}} of {{Pages}}` read `Page 10 of 14` instead of `Page 10 of 5`.

Recommendation: Total number of printed pages (`5`), because the spec already describes `{{Pages}}` as "how many there are" and matches Word and LibreOffice; documents that start numbering mid-book normally print `{{Page}}` alone rather than `of {{Pages}}`. Until answered, assume total printed page count.

A1: Total number of printed pages (`5`). Add another field, `LastPageNum`, that displays the last page's number (`FirstPageNumber + pageCount - 1`).

**2. When `DifferentEvenPages=True` and `FirstPageNumber` is even (for example `FirstPageNumber=2`), is the first printed page treated as even or odd?**

Choices:
- By displayed page number (`FirstPageNumber + index`): page 2 uses `EvenHeader`/`EvenFooter` (unless `DifferentFirstPage=True` overrides the first page), matching duplex book printing where even numbers are always left-hand (verso) pages.
- By physical 1-based page position: the first printed page is always odd regardless of `FirstPageNumber`.

Recommendation: By displayed page number, because the primary purpose of setting `FirstPageNumber=2` with `DifferentEvenPages=True` is to start a chapter on an even (left-hand) page with its even-page running header. Until answered, assume parity follows the displayed page number.

A2: As recommended.

**3. Where do headers and footers print relative to the page `Margin`?**

Choices:
- Inside the top and bottom `Margin` area: the body text starts at the `Margin` edges (matching Word, LibreOffice, and CSS `@page`), and headers/footers sit within the top and bottom margin bands.
- Outside the `Margin` area: headers and footers sit inside the `Margin` box and push the body text inward further.

Recommendation: Inside the top and bottom `Margin` area, because that matches every major word processor and ensures `Margin=1in` keeps body text 1 inch from the paper edges whether or not headers are enabled. Until answered, assume headers and footers sit inside the top and bottom margins.

A3: As recommended.

## Make `.documentstyle` consistent with `.pagestyle` when overriding a stylesheet

Section 5.19 (line 1977) now states that a document's `.pagestyle` sets aside a stylesheet's `.pagestyle` only when it carries **at least one valid key** (so a corrupt line like `.pagestyle Orientation=Diagonal` does not wipe out the stylesheet's page style). For `.documentstyle`, however, Section 5.19 still says any `.documentstyle` in the document's file sets aside every stylesheet's `.documentstyle`, even if it has zero valid keys (such as bare `.documentstyle` or `.documentstyle Width=bad`).

What is being decided: whether a `.documentstyle` with no valid keys should override a stylesheet's `.documentstyle`.

**Should a document's `.documentstyle` require at least one valid key to override a stylesheet's `.documentstyle` (matching `.pagestyle`), or should a bare `.documentstyle` with no keys intentionally clear a stylesheet's `.documentstyle`?**

Choices:
- Require at least one valid key (symmetric with `.pagestyle`): a corrupt or empty `.documentstyle` does not accidentally erase a stylesheet's layout or colors.
- Keep bare `.documentstyle` (zero keys) as an explicit way to clear a stylesheet's `.documentstyle` back to application defaults, while ignoring a `.documentstyle` whose only keys are invalid (such as `.documentstyle Width=bad`).

Recommendation: Require at least one valid key so `.documentstyle` and `.pagestyle` follow the exact same override rule; if a document wants to override a stylesheet's fixed width it can already write `.documentstyle Width=Auto`. Until answered, assume requiring at least one valid key.

A: As recommended.

## Proposal: Add `VerticalAlign` and `BackColor` to `.cell` (Section 5.9)

Now that `.cell` exists for merged cells (`ColSpan`, `RowSpan`), tall merged cells immediately expose two formatting gaps:

1. A cell spanning multiple rows (like `North` in the Section 5.9 example) often needs vertical centering (`Middle`) or bottom alignment (`Bottom`), but STEAM has no cell vertical alignment property.
2. A cell's paragraph `BackColor` shades only the paragraph box inside `CellPadding` and does not fill the full height of a `RowSpan > 1` cell (or the padding band around text). A `BackColor` key on `.cell` fills the entire cell box up to its grid lines, drawn above `StripeColor` and beneath the cell paragraph's `BackColor`.

What is being decided: whether to extend `.cell` in STEAM 2.0 with optional `VerticalAlign` and `BackColor` keys.

```steam
.cell RowSpan=2, VerticalAlign=Middle, BackColor=#EEF2FF
North
```

**Should `.cell` add optional `VerticalAlign` (`Top`, `Middle`, `Bottom`; default `Top`) and `BackColor` (color; optional) keys in version 2.0?**

Choices:
- Add both `VerticalAlign` and `BackColor` to `.cell`: gives merged and ordinary table cells proper vertical alignment and full-cell shading with minimal syntax, and older/simpler readers already ignore unknown keys.
- Add only `VerticalAlign` to `.cell` (leave cell shading to paragraph `BackColor`).
- Defer both to version 2.1 and keep `.cell` strictly for `ColSpan`/`RowSpan`.

Recommendation: Add both `VerticalAlign` and `BackColor` to `.cell`, because `.cell` is already a new v2.0 directive and both keys are essential for real-world tables with `RowSpan > 1`. Until answered, leave `.cell` with `ColSpan` and `RowSpan` only.

A: Add both.

## Proposal: Specify multi-page table pagination (`RepeatHeaderRows` and row splitting)

Section 5.9 (line 1295) already cites "repeating headers when printing" as the reason `RowSpan` cannot cross from header rows into body rows, yet neither `.table` (5.9) nor `.tablestyledef` (5.12) specifies whether header rows repeat across page breaks when printed, or whether individual table rows may split across a page break.

What is being decided: whether STEAM 2.0 should define table pagination controls for repeating header rows and keeping rows from splitting across pages.

**Should version 2.0 specify repeating header rows and row-splitting behavior on `.table` / `.tablestyledef`?**

Choices:
- Add `RepeatHeaderRows` (boolean; default `True` when `HeaderRows > 0`) on `.table` (or `.tablestyledef`) and state that rows SHOULD NOT split across a page break unless a single row is taller than a page (or add `KeepRowsTogether`, boolean, default `True`).
- State repeating headers and avoiding mid-row splits purely as default printing guidance in Section 5.9, without adding new directive keys.
- Leave table pagination unspecified in version 2.0.

Recommendation: Add `RepeatHeaderRows` (boolean, default `True`) on `.table` and document that applications SHOULD avoid splitting a row across a page break unless it exceeds the page height — this directly completes the printing model already referenced in Section 5.9 with just one optional key. Until answered, make no change.

A: Add, as recommended.

## Proposal: Add tab stops (`TabStops`) to paragraph styles and `.paragraph` (Section 4.2)

Section 2.5.3 preserves literal tab characters in text lines, and STEAM aims to hold everything a word processor keeps, but there is currently no `TabStops` property on `.styledef` or `.paragraph`. Without tab stops, common word-processor layouts that rely on tabs (resumes, invoices, right-aligned numbers, dot leaders in tables of contents) cannot round-trip.

What is being decided: whether to add a `TabStops` property in STEAM 2.0 or defer it to a later version.

Example syntax if added:

```steam
.styledef Name=TOC, TabStops=6in:Right:Dot
.paragraph TabStops=72:Left 216:Center 432:Right
```

**Should version 2.0 add a `TabStops` property (position, optional alignment `Left`/`Center`/`Right`/`Decimal`, optional leader `None`/`Dot`/`Dash`/`Underline`) to paragraph properties (Section 4.2)?**

Choices:
- Add `TabStops` to Section 4.2 in version 2.0 (applications that do not support custom tab stops keep the key and use their default tab interval).
- Defer `TabStops` to version 2.1 (safe to add later as a minor-version key).
- Omit `TabStops` from STEAM to keep the format simpler.

Recommendation: Defer `TabStops` to version 2.1 unless an editor needs it for v2.0 right now, because it is cleanly additive as a minor-version property while keeping v2.0 implementation scope focused. Until answered, omit `TabStops`.

A: Defer as recommended.

## Proposal: Add `svg` as a recognized `.image` type (Sections 5.8 and 7)

Section 5.8 (line 1173) recognizes six raster formats (`png`, `jpeg`, `gif`, `bmp`, `tiff`, `webp`) and no vector format. Technical documents, diagrams, and crisp icons increasingly rely on SVG (either base64-encoded inside `.image Type=svg` or linked via `Source=diagram.svg`).

What is being decided: whether to include `svg` in Section 5.8's `.image` types alongside a Section 7 security requirement (readers MUST disable scripts and external resource loads when rendering SVG).

**Should `svg` be added to the recognized `Type` list of `.image` in Section 5.8 (with non-interactive/static rendering required in Section 7, and placeholder fallback on platforms without SVG support)?**

Choices:
- Add `svg` to `.image` `Type` with a static-only security rule in Section 7 (matching `webp`'s optional-decoder fallback to a labeled placeholder).
- Defer `svg` to version 2.1 (a reader today can already preserve `.image Type=svg` and show a placeholder).

Recommendation: Add `svg` now with the explicit Section 7 security requirement, because documenting static-only rendering upfront prevents insecure implementations once SVG images appear in STEAM files. Until answered, keep the current six raster types.

A: Add svg, as recommended.

## Proposal: Add `OmitFromTOC` paragraph property (Sections 4.2 and 5.23)

Currently, if a document has a styled heading (such as a cover title, preface, or appendix label) that should stay a heading for styling, outline navigation, and `#heading-name` links, the only way to exclude it from `.tableofcontents` is `.paragraph OutlineLevel=0` (which removes it from the outline and strips its heading name) or placing it immediately before `.tableofcontents`.

What is being decided: whether to add an optional `OmitFromTOC` boolean property on `.styledef` and `.paragraph`.

**Should version 2.0 add `OmitFromTOC` (boolean; default `False`) to Section 4.2 so a heading can stay in the outline and keep its `#heading-name` link target while being omitted from `.tableofcontents`?**

Choices:
- Add `OmitFromTOC` (boolean, default `False`) to Section 4.2 and reference it in Section 5.23.
- Leave it out of version 2.0 (keep `.tableofcontents` filtering based solely on `From`/`To`, `Hidden`, and the heading directly before `.tableofcontents`).

Recommendation: Add `OmitFromTOC` if editor apps plan to support excluding specific headings from TOCs (it is a single optional boolean property); otherwise defer to version 2.1. Until answered, leave it out.

A: Add, as recommended.

## Proposal: Optional form-field usability keys on `.input` (`ReadOnly`, `Placeholder`, `Required`) (Section 5.22)

Section 5.22 defines `.input` (`Text`, `TextArea`, `CheckBox`, `Choice`) with `Name`, `Value`, `Width`, `Height`, `VerticalAlign`, `Lines`, `Choices`, and `ToolTip`, but has no way to mark a filled form field as locked (`ReadOnly`), show empty-box hint text (`Placeholder`), or mark a field as mandatory (`Required`).

What is being decided: whether to add these optional keys to `.input` in version 2.0 or defer them to version 2.1.

**Should `.input` (Section 5.22) add optional `ReadOnly` (boolean; default `False`), `Placeholder` (text; for `Text` and `TextArea`), and `Required` (boolean; default `False`) keys in version 2.0?**

Choices:
- Add all three (`ReadOnly`, `Placeholder`, `Required`) as optional keys on `.input` in version 2.0.
- Add only `ReadOnly` (useful when saving a finalized form) and defer `Placeholder`/`Required`.
- Defer all three to version 2.1 (they are cleanly additive minor-version keys).

Recommendation: Add `ReadOnly` and `Placeholder` in version 2.0 (or defer all three to v2.1 if form features are already frozen for v2.0), since both are small, universal form-field properties that require no structural changes. Until answered, leave `.input` unchanged.

A: Add, as recommended.

## Proposal: Footnotes and endnotes — design for version 2.0 or defer to version 2.1+?

STEAM 2.0 now covers styles, tables with merged cells, lists, headers/footers, page breaks, forms, anchors, TOCs, includes, and RTL text. Footnotes/endnotes are the main remaining standard word-processor feature absent from the specification. Adding them cleanly (for example an inline `.object Type=Footnote` / `.footnote` shorthand paired with footnote body paragraphs or a block) is a non-trivial structural addition.

What is being decided: whether footnotes/endnotes belong in STEAM 2.0 or should be explicitly deferred to a future version.

**Should footnotes/endnotes be designed for STEAM 2.0, or deferred to version 2.1+?**

Choices:
- Defer footnotes/endnotes to version 2.1+ so version 2.0 can stabilize and ship sooner.
- Design a lightweight footnote/endnote directive for version 2.0 now.

Recommendation: Defer footnotes/endnotes to version 2.1+ so STEAM 2.0 stays lean and can finalize without adding a major new structural construct. Until answered, leave footnotes out of version 2.0.

A: Add now. STEAM 2.0 aims to be complete.

# END-OF-TO-DO
