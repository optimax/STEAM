# Review of the STEAM 2.0 Draft Specification

Review of `Documents/steam-document-format.md` (draft dated 2026-12-02), covering internal inconsistencies, underspecified edge cases, security gaps, minor editorial issues, and opportunities to improve the STEAM format while version 2.0 is still a draft.

Overall, the specification is unusually clear, tight, and cohesive. Automated checks confirmed that every section cross-reference is valid, all 30 directives are covered in section 5 and Appendix B, every `Offset` and `Length` across all examples matches its decoded paragraph text, and both embedded base64 PNGs decode to valid images. The findings below focus on genuine gaps, contradictions, and high-value format improvements.

---

## 1. Contradictions and Inconsistencies

### 1.1 Default Style Portability (`*` vs. `.styledef Name=...`)

- **Where:** Section 5.10 (*The default style* and *`*` is the default style*).
- **Problem:** Section 5.10 states that different applications may give the default style different names (`Normal` in one, `Paragraph` in another) and introduces `*` "so that a file can name it without naming the application's style." However, it then forbids `.styledef Name=*` ("not a definition, and is kept") and says a file redefines the default style using a `.styledef` with **the host's name for it** (e.g., `.styledef Name=Normal`).
- **Consequence:** If Application A (`Normal`) writes a document that customizes the default font, and Application B (`Paragraph`) opens it, Application B treats `Normal` as an ordinary unused style, while every default-style paragraph and `.style *` gets Application B's unmodified `Paragraph` style. The `*` abstraction breaks down as soon as a document alters its default style.

### 1.2 `.tableofcontents` in an Included File: Ignored or Kept as Unknown?

- **Where:** Section 5.18 (*What describes the included file* and *Writing*) vs. Section 5.23.
- **Problem:** Section 5.18 says items that describe an included file (`.title`, `.pagestyle`, etc.) are not read—the included file keeps them, and when the included content is edited and expanded inline, "What describes the included file is left out." Immediately above that, 5.18 says a `.tableofcontents` in an included file is "not read either, but kept (5.23)", and 5.23 says it is "kept as an unknown directive is (3.4)."
- **Consequence:** If a reader keeps an included file's `.tableofcontents` as an unknown directive attached to the parent document, then editing and saving the expanded include writes `.tableofcontents` into the parent document, where it becomes active on the next open. It should either be ignored like `.pagestyle` (staying only in the unedited included file) or its exact fate on expansion should be stated.

### 1.3 Unclosed `.image` Blocks and `data-line` vs. `..` Text Lines

- **Where:** Section 2.3, Section 3.4, Section 6 (`.image` block with no `.end Image`), and Appendix A (`data-line`).
- **Problem:**
  1. Appendix A defines `data-line = "." *uchar`, which matches lines starting with `..` (two periods). That contradicts the comment on `line` (`inside a block, a directive line is a data line`, where `directive-line` forbids `..`) and Section 3.4 ("MUST begin every one of them with a single period ... and never with two").
  2. Section 6 says an `.image` block with no `.end Image` ends "at the first line that does not start with a period." A paragraph beginning with a period is written `..text`, which starts with a period and would be swallowed into the broken image block instead of ending it.
- **Fix:** Define `data-line = "." [ not-period *uchar ]` in Appendix A, and change Section 6 to "at the first line that does not start with a single period" (i.e., any `text-line`).

### 1.4 Grammar Mismatches in Appendix A

- **Where:** Appendix A (`separator`, `end-line`, `parameter`, `keyless`, `file`).
- **Problems:**
  1. **`separator` for inert directives:** `directive` and `value-lines` both use `separator = *WSP "=" *WSP / 1*WSP`. Although a comment notes that inert text takes one `WSP` or `"="`, reusing `separator` contradicts the prose in 3.1 and 5.13. A parser following the grammar on `.value = total` or `.title  Indented` would eat the `=` or extra leading spaces instead of preserving them as text. A separate `inert-sep = WSP / "="` rule would remove the mismatch.
  2. **`.value` and `=`:** Section 5.22 says `.value` is inert "as in 5.13", yet omits mentioning `=` as an accepted separator (unlike 5.13). Clarify whether `.value=text` is accepted, and confirm that `.value =text` has value `=text` (one space separator).
  3. **`end-line`:** Appendix A writes `end-line = "." "end" separator "image" *WSP`, which forbids quoted `.end "Image"` even though Section 3.1 lists `.end` as taking a positional value (where quotes are valid).
  4. **`key` vs. `keyless` with `=`:** Section 5.18 says `.include a=b.steam` splits at the first `=` and reads `a` as an unknown key. In Appendix A, `key` requires `ALPHA *( ALPHA / DIGIT / "_" )` and `keyless-char` forbids `=`, so `.include path/a=b.steam` or `.include 1=2.steam` matches neither `key = value` nor `keyless`.
  5. **`file` comment:** The comment on `file` says `the last line, if empty, is no line (2.4)`. For an empty file (0 bytes), that comment conflicts with 2.4's rule that an empty file is one empty paragraph.

### 1.5 Literal `U+2028` (Line Separator) in Text Lines

- **Where:** Section 2.1, Section 2.2, Section 2.6, and Appendix A (`uchar`).
- **Problem:** Section 2.1 says text may contain any Unicode character except the line-ending characters (CR and LF, 2.2), and Appendix A's `uchar` permits `U+2028`. Yet Section 2.6 uses `U+2028` as the decoded representation of a `\` soft line break. A raw `U+2028` inside a text line is therefore indistinguishable from a soft line break once decoded, and will silently turn into `\<EOL>` when written back.
- **Fix:** State in 2.1/2.6 whether a raw `U+2028` in a text line is treated as a line break (and MUST NOT be written raw by writers, just like `U+001B`), and cross-reference `U+FFFC` (5.7) in 2.1 alongside `U+001B`.

### 1.6 Duplicate Definitions: Section 6 vs. `.styles` / `.include`

- **Where:** Section 6 (*A duplicate definition*), Section 5.18, Section 5.19, and Appendix B.
- **Problem:** Section 6 states unconditionally: "A duplicate definition: the first is used, the later ones are kept." In Appendix B, `report.steam` defines `Emphasis` before `.styles house.styles.steam` and `.include house.styles.steam`, both of which also define `Emphasis`, yet the expanded document does not keep those losing definitions.
- **Fix:** Clarify in Section 6 that keeping later duplicate definitions applies to duplicates within the document's own file, not to definitions overridden from `.styles` or `.include`.

### 1.7 Security Asymmetry Between Linked Pictures and Included Files

- **Where:** Section 7 (*Linked pictures* vs. *Included files*).
- **Problem:** Section 7 states that a reader SHOULD load a **linked picture** "only from a local path, and **only with the user's consent for a path outside the document's folder**." For **included files** (`.include`, `.styles`), Section 7 mentions local paths, size caps, cycles, and expansion bombs, and says a reader "MAY refuse them altogether in a file it does not trust," but omits the path-traversal consent rule.
- **Risk:** Because readers MUST NOT require `.steam` extensions (section 2) or `.steamdoc` headers (5.1), an untrusted file containing `.include ../../secrets.txt` or `.include C:/Users/.../file` will read arbitrary local text files directly into the document as paragraphs. If the user edits and saves or exports the file, that local content is exfiltrated. Section 7 should recommend user consent (or refusal by default) for `.include` and `.styles` paths outside the document's folder at least as strongly as for linked pictures.

### 1.8 CheckBox Key Mismatch Between `.object` and `.input`

- **Where:** Section 5.7 (*Type `CheckBox`*) vs. Section 5.22 (`.input`).
- **Problem:** Both sections declare that `.object Type=CheckBox` and `.input Kind=CheckBox` are "the same object." However, `.object Type=CheckBox` supports `Height` and `VerticalAlign` (default `Middle`), while `.input` lists neither `Height` nor `VerticalAlign` in its syntax or key list. Clarify whether `.input` accepts `Height` and `VerticalAlign` (for `CheckBox` or all input kinds).

### 1.9 `FontStyle` vs. `HeaderFontStyle` / `FooterFontStyle` Semantics

- **Where:** Section 4.1 (`FontStyle`) vs. Section 5.21 (`HeaderFontStyle`, `FooterFontStyle`).
- **Problem:**
  - In 5.21, `HeaderFontStyle=` (empty) explicitly means "neither bold nor italic," `B` replaces the style (clearing italic), and unknown letters invalidate the whole key.
  - In 4.1, the examples imply that `FontStyle=B` only sets `Bold=True` and leaves `Italic`, `Underline`, and `Strikethrough` unset/inherited—yet 4.1 never states this explicitly, nor does it say what empty `FontStyle=` or unknown letters (`FontStyle=BX`) do.

### 1.10 `.border` and `ColumnAlign` Missing From the Property Cascade

- **Where:** Section 4.3 (*How properties combine*), Section 5.9 (`ColumnAlign`), and Section 5.15 (`.border`).
- **Problem:**
  1. Section 5.15 says each `.border` is laid over "the paragraph's style, its `.paragraph` and the `.border` directives before it." That places `.border` in a layer above `.paragraph` regardless of file order (so `.border` followed by `.paragraph BorderThickness=...` still lets `.border` win), which is not reflected in 4.3. Clarify whether `.border` always overrides `.paragraph` or combines with `.paragraph` in file order.
  2. Section 5.9 says a non-`None` `ColumnAlign` "replaces the `Align` of the paragraphs in it," which is also absent from 4.3 and literally overrides even an explicit `.paragraph Align=...` on a single cell. (See Section 4.5 below for a suggested improvement.)
  3. Section 5.15 states that when nothing sets a border color, it defaults to the text color; Section 4.2 (`BorderColor`) omits this default.

---

## 2. Underspecified Behavior and Edge Cases

### 2.1 Syntax, Quoting, and Empty Values

1. **Empty required values:** Section 3.2 defines `Text` and `Name`, and Section 6 covers missing required keys, but neither specifies whether an empty value (`Name=`, `ID=`, `Target=`, `Source=`, `.style` with no argument, or `.style ""`) counts as missing or valid. Similarly, what does an empty `.title`, `.author`, `.language`, or `.comment` mean?
2. **Trailing or empty commas in keyed parameters:** Appendix A (`keyed = parameter *( "," parameter )`) does not permit empty slots (`.attribute Offset=0, Length=5,` or `,,`). Section 3.1 / Section 6 should state whether empty comma-separated slots are ignored or make the directive malformed.
3. **Original quoted parameter form (3.1):** When a v1.0-style quoted parameter such as `"Alt=""quoted"""` is unquoted and split at its first `=`, the spec does not say whether the right-hand side is taken literally as the value or parsed through `value` quoting a second time.
4. **Malformed quotes with commas in keyed parameters (Section 6):** Section 6 says a quote with non-space text after its closing quote is "not a quote: the value is taken as it stands, quote characters and all, as far as a bare value goes (to the next comma)." On `Alt="foo, bar" baz, ToolTip=hi`, two readers could reasonably disagree on whether "to the next comma" stops at the comma after `foo` (rewinding to bare-value scanning) or the comma after `baz`.
5. **`Number` and `Length` lexical details (3.2):** State whether length units (`px`, `pt`, `in`, `cm`, `mm`) are case-insensitive, and whether `+1`, `.5`, or `1.` are valid `Number`s.
6. **NUL (`U+0000`) and C0 control characters (2.1, Appendix A):** `uchar` allows `%x00-09`, including `U+0000`. Native C/C++/Win32 readers often treat NUL specially; consider forbidding `U+0000` in writers (and defining defensive handling in readers).
7. **Timestamp comparison and zone-less timestamps (3.2, 5.2):** State explicitly that `.producer` sorting compares timestamps as UTC instants (not strings) when numeric offsets differ, and confirm that a timestamp with no timezone suffix (`2026-09-18T22:34:09`) is unreadable.
8. **Trailing non-paragraph directives at EOF (3.3, 3.4):** Section 3.3 says trailing *paragraph* directives at EOF apply to a final empty paragraph. Confirm that trailing unknown directives (3.4) and trailing mid-document `.language` directives do **not** create a final empty paragraph.

### 2.2 Tables (`.table`, 5.9)

1. **Pending paragraph directives before `.table`:** What happens to `.style`, `.paragraph`, `.attribute`, `.anchor`, or `.border` standing immediately before a `.table` (or before a nested `.table`)?
   - Under 3.3 ("the first paragraph that starts after them"), they would attach to Cell 1 (or even descend into Cell 1 of a nested table).
   - Under 5.9 ("A table leaves the style in effect as it was"), it is unclear whether `.style Heading 1` right before `.table` changes the style in effect for the paragraph *after* the table, styles Cell 1, or is ignored.
2. **Incomplete directive list for cells:** Section 5.9 lists `.style`, `.paragraph`, `.attribute`, `.object`, and `.link` as directives a cell may have, omitting `.border`, `.anchor`, `.horizontalrule`, `.pagebreak`, `.input`, and `.language`. Clarify that any paragraph directive (3.3) is allowed, and specify what `.pagebreak` / `PageBreakBefore=True` does inside a table cell (ignored, breaks before the row, or breaks inside the cell).
3. **`.language` inside a table:** Section 5.3 and 5.9 specify carefully that `.style` inside a table does not affect the style in effect outside it, but `.language` has no table scoping rule. If `.language fr-FR` appears before a cell, does it apply only to that cell, to the rest of the table, or past the table as well?
4. **Invalid or excess entries in `ColumnAlign` and `ColumnWidth`:** Unspecified what happens when a list has more entries than `Columns`, contains one invalid item (does only that item fall back to `None`/`auto`, or is the whole key ignored?), has `0*` or a negative share or negative length, or when fixed column widths sum to more than the table's `Width` (5.9 says the table is never wider, but not how columns shrink).
5. **Out-of-range `HeaderRows`:** If `HeaderRows` is negative or greater than `Rows`, is it clamped to `0..Rows` or treated as missing (default `1`)?

### 2.3 Properties and Styles (Sections 4, 5.10, 5.11, 5.15)

1. **Missing bounds on numeric properties:** Unlike `HeaderFontSize` (`4` to `72` pt) and `Columns`/`Rows` (`>= 1`), the spec sets no bounds on `FontSize`, `TextHeight`, `Margin`, `Padding`, `BorderThickness`, `CellPadding`, `ColumnLineThickness`, `RowLineThickness`, image/checkbox/input `Width` and `Height`, `.horizontalrule` `Thickness`, `.documentstyle` `Width`, `.input` `Lines`, or negative `OutlineLevel` (`> 6` is clamped to `6`, while `< 0` is unmentioned).
2. **`TextHeight` semantics (4.2):** "A multiplier on the size the text is drawn at. `1` is the size the style says." It is unclear whether this scales font size uniformly, scales glyph height vertically, or scales line height, and whether it also multiplies direct `.attribute FontSize` runs inside the paragraph.
3. **`ListKind=Number` with direct `.paragraph` formatting (4.2):** "Its number in the run of paragraphs of the same style that it ends." If `.paragraph ListKind=Number` is applied directly to paragraphs in the default style (`*`), an adjacent non-list paragraph in `*` has the same style; the rule should say "run of consecutive `ListKind=Number` paragraphs of the same style." Also clarify whether `Bullet`'s "one to four characters" counts Unicode code points (2.6).
4. **`SmallCaps` and `AllCaps` together (4.1):** Precedence when both are `True` (e.g., one from a style and one from `.attribute`) is unspecified.
5. **CSS named colors version (3.2):** Reference CSS Color Module Level 4 (148 named colors, including `RebeccaPurple` and both `Gray`/`Grey` variants) so readers agree on the exact set. Also note explicitly that `#AARRGGBB` puts alpha first (unlike CSS's `#RRGGBBAA`), which is a frequent trap for web-oriented readers.
6. **Implicitly used styles when saving (5.10):** Section 5.10 says a writer SHOULD write every style referenced via `.style`, `.table`, `CharStyle`, `TableStyle`, `BasedOn`, and `Next`, but omits `Hyperlink` (implicitly used by `.link`) and `TOC`..`TOC 6` (implicitly used by `.tableofcontents`).
7. **`.border` writer rule for `Thickness=0` (5.15):** If a style draws a 4-sided border and a paragraph removes only the top side, the writer must emit `.border Side=T, Thickness=0`; if the style has no border, emitting `Thickness=0` is redundant. Clarifying when `0`-thickness sides are written removes ambiguity.

### 2.4 Objects, Anchors, Links, Headings, and TOC

1. **`.object` placeholder recovery order (5.7, Section 6):** Section 6 does not state whether exact-match `.object` bindings run before fallback recovery (a two-pass algorithm prevents an earlier off-by-one `.object` from stealing a later `.object`'s exact U+FFFC placeholder), nor how equidistant ties for "nearest U+FFFC or ESC" are broken.
2. **`.object Type=Image` with neither `ID` nor `Source` (5.7):** Clarify whether it is ignored and kept (missing required key) or rendered as a broken-image placeholder.
3. **`.value` with longhand or `.object` forms, and intervening definitions (3.3, 3.6, 5.22):** Clarify whether `.value` lines attach directly after `.object Type=Input, Kind=TextArea` and `.attribute Type=Input, Kind=TextArea`, and note in 3.3 that definitions cannot stand between an `.input` and its `.value` lines.
4. **`.anchor` at `Offset == paragraph.Length` (5.16, Section 6):** Section 6 ignores ranges starting past the end of a paragraph, but for a zero-length `.anchor`, `Offset == paragraph.Length` is a valid caret position at the end of the paragraph.
5. **Heading name Unicode categories and hidden headings (5.6, 5.23):**
   - Naming the exact Unicode General Categories (`L`, `M`, `N`, `Pc`, `U+002D`, and `White_Space`) in step 3/4 avoids discrepancies across platforms (e.g., whether `U+00A0` NBSP is converted to `-`).
   - Clarify whether a heading with `Hidden=True` still gets a heading name and appears in a `.tableofcontents`.
6. **`.tableofcontents` style numbering and placement (5.23):**
   - "counted from the shallowest heading it lists" is ambiguous when `From=2` and the document has only level-3 and level-4 headings: does level 3 get `TOC` (relative to the shallowest heading actually listed) or `TOC 2` (relative to `From`)?
   - "between paragraphs" could be read as disallowing `.tableofcontents` at the very start or very end of a document; clarify that top and bottom of the document are valid.

### 2.5 `.language`, `.include`, `.styles`, and `.pagestyle`

1. **`.language` header edge cases (5.13):**
   - Clarify whether "before the first paragraph, in the file's header" means *anywhere* before the first paragraph (even after `.styledef` or `.style`).
   - Clarify what `.language *` means if written in the header (before the first paragraph).
2. **Higher major version in an included file (5.1, 5.18):** Because 5.18 ignores an included file's `.steamdoc`, opening a `v2.0` file that includes a `v3.0` file suppresses the higher-major-version warning (5.1). Consider checking an included file's `.steamdoc` solely for that warning.
3. **`.pagestyle` edge cases (5.21):**
   - Splitting on `|` when a header/footer contains three or more `|` characters (4+ parts) is undefined.
   - Formatting of `{{Date}}` and `{{Time}}`, behavior of `{{Title}}`/`{{FileName}}`/`{{FilePath}}` when empty or unsaved, and what counts as "room inside the braces" are unspecified.
   - There is no escape for literal `{{Bar}}` (in headers/footers or `.input` `Choices`) or literal `{{Page}}` (in headers/footers).
   - **Writer trap with `.styles` + `.pagestyle` (5.19, 5.21):** Because *any* `.pagestyle` line in a document sets aside the stylesheet's entire `.pagestyle`, a writer that modifies one page-style property on a document linked to a stylesheet must write out *all* page-style keys that differ from the application's defaults (including ones inherited from the stylesheet), or those stylesheet keys will vanish on reload. Also clarify whether a `.pagestyle` line with zero valid keys still overrides the stylesheet.

---

## 3. Minor Editorial and Convention Notes

1. **Wrapped `text` code blocks exceeding 75 characters (`AGENTS.md`, Rule 4):** Eight syntax summary lines in `text` blocks run 85–100 characters even though they are already wrapped: lines 1378–1379 (`.table`), 1863 (`.border`), 1967 (`.horizontalrule`), and 2314–2317 (`.pagestyle`). All Appendix A grammar lines are within 75 characters.
2. **Windows-centric fallback wording (2.1):** "the system's ANSI code page" is Windows terminology; on Linux and macOS the system locale is UTF-8. Referring to "a legacy single-byte code page (such as the system's ANSI code page on Windows, or Windows-1252)" is more platform-neutral.
3. **Missing-image placeholder label for linked pictures (Section 6):** Line 2621 says a missing or undecodable picture is labeled with "`Alt`, or the `Name`." Linked pictures (`Source`) have no `.image` `Name`; adding "or `Source`" covers them.
4. **Writer omission rule for `.border` `Thickness=1` (5.15):** Appendix B (line 2898) writes `.border Side=T, Color=#D9DCE1, Style=Dashed` without `Thickness=1`, matching the default, though 5.15 does not state whether a writer omits `Thickness` when it is `1` (unlike 5.16, 5.17, 5.20, and 5.22, which explicitly state when `Offset=0` or `Length=0` is omitted).
5. **Paragraph ending with a soft line break at EOF (2.5.2, 2.4, Section 6):** Because a trailing line ending at EOF does not add an empty paragraph, a writer whose last paragraph ends with a line break must write a blank line after the `\` line (i.e., two line endings at EOF) to avoid triggering Section 6 recovery on read. A one-sentence note in 2.5.2 would save writers from an easy off-by-one bug.

---

## 4. Suggested Improvements to the STEAM Format (v2.0 Draft)

Because version 2.0 is still a draft, this is the best time to address structural limitations without breaking finalized contracts. Each suggestion below preserves STEAM's core shape (one paragraph per line, directives on lines of their own, easy plain-text extraction, and forward compatibility).

### 4.1 Allow `.styledef Name=*` for Portable Default-Style Overrides

Allowing `.styledef Name=*` to define overrides on the document's default style (regardless of whether the host calls it `Normal`, `Paragraph`, or `Body`) eliminates the cross-application portability failure described in 1.1. A reader can still accept `.styledef Name=<host default>` for compatibility, while canonical writers write `.styledef Name=*` whenever the default style is customized.

### 4.2 Strengthen List Numbering (`ListStart`, `ListLevel`, and `ListFormat`)

Currently, `ListKind=Number` only numbers consecutive paragraphs of the same style starting at `1.`. This cannot represent three everyday structures (all native to Markdown as well as word processors):

- ordered lists starting at a number other than 1 (`5. Fifth item`);
- nested lists where a sub-list does not reset the outer list's counter;
- multi-paragraph list items (e.g., an explanation or code block between items 1 and 2).

Adding optional paragraph properties in 4.2 solves this with no new directives:

- **`ListStart`** (integer, `>= 1`): sets the item number for this paragraph, continuing sequentially from there (`1`, `2`, ...).
- **`ListLevel`** (integer, `0` to `8`, default `0`): nesting depth; a deeper level (or a non-list continuation paragraph) does not reset an outer level's counter until a shallower level or an explicit break appears.
- **`ListFormat`** (optional enumeration: `Decimal`, `LowerAlpha`, `UpperAlpha`, `LowerRoman`, `UpperRoman`; default `Decimal`): standard multi-level outline numbering.

### 4.3 Add Page Margins (and Extra Fields) to `.pagestyle`

`.pagestyle` defines paper size, orientation, headers, footers, and header/footer fonts, yet cannot specify **page margins**—the most commonly customized print setting alongside paper and orientation. Adding:

- **`Margins`** (thickness, e.g., `Margins=1in` or `Margins=1in 0.75in 1in 0.75in`),
- **`FirstPageNumber`** (integer, default `1`),
- **`{{Author}}`** and **`{{Organization}}`** header/footer fields (matching 5.13's metadata)

makes `.pagestyle` complete for real-world printing and PDF export.

### 4.4 Support Proportional Line Spacing

`LineSpacing` (4.2) is currently additive-only (`length`, e.g., `+2.5px`). Most word processors use proportional line spacing (`1.15`, `1.5`, `2.0`). Allowing a percentage value on `LineSpacing` (e.g., `LineSpacing=150%`, mirroring `.table Width=50%`)—or clarifying/replacing `TextHeight` if a multiplier was intended—lets documents express standard line spacing cleanly without breaking existing pixel/point values.

### 4.5 Let Cell `.paragraph Align=...` Override `.table ColumnAlign`

In 5.9, `ColumnAlign` overrides the alignment of every paragraph in that column, making it impossible to center a single header cell or left-align one footnote cell in a right-aligned numeric column. Placing `ColumnAlign` between layer 2 (cell style) and layer 3 (`.paragraph`) in Section 4.3 preserves `ColumnAlign` as the column default while allowing per-cell overrides.

### 4.6 Re-evaluate Broad `.attribute Type=...` Longhand (Section 3.6)

Section 3.6 requires every reader to accept 16 directives—including `.table`, `.styledef`, `.include`, `.styles`, `.pagestyle`, and `.tableofcontents`—as `.attribute Type=<Name>`. Because Section 8.8 notes that all 16 of those directives are new in v2.0 (none existed in v1.0) and writers never emit the longhand, supporting `.attribute Type=...` for non-inline directives adds parser complexity and subtle edge cases (such as `.attribute Type=Input, Kind=TextArea` with `.value` lines) for minimal benefit. Limiting Section 3.6 to legacy or paragraph-level directives—or dropping it before 2.0 freezes if no existing files rely on it—would simplify every reader.

### 4.7 Add Bidirectional Text Support (`Direction`)

STEAM supports full Unicode and BCP 47 language tags (4.1, 5.6, 5.13), yet provides no paragraph or document text-direction property (`Direction=LTR|RTL`). Adding `Direction` on paragraph styles and `.paragraph` (with `Auto` or `LTR` default) is lightweight and avoids leaving right-to-left languages (Arabic, Hebrew, Persian) unrepresentable.

### 4.8 Support `webp` in `.image` and `BackColor` in `.documentstyle`

- **`.image Type` (5.8):** Adding `webp` alongside `png`, `jpeg`, `gif`, `bmp`, and `tiff` reflects modern image formats and meaningfully shrinks base64-embedded pictures.
- **`.documentstyle` (5.14):** Adding a document canvas background color (`BackColor` or `PageColor`) lets themed stylesheets (e.g., sepia or dark themes) define the page background rather than only selection/caret chrome. At the same time, consider whether editor-specific UI colors (`OutlineSelectionColor`, `InsertionLineColor`) belong in the neutral core spec or as application-specific extension keys.

### 4.9 Clarify Table Style Styling and Future Merged Cells

- **`.tablestyledef` (5.12):** Adding `BorderStyle` (`Solid`, `Dashed`, `Dotted`, `Double`), `HeaderBorderThickness` (or `HeaderRowLineThickness`), and `StripeColor` (alternating row shading) covers the vast majority of real-world document tables without complicating `.table`.
- **Merged cells (future-proofing 5.9):** While 5.9 explicitly defers merged cells, reserving a clear model (or noting that any future `ColSpan`/`RowSpan` would live on cell directives while preserving `Columns × Rows` cell count or using a marker) helps avoid a breaking v3.0 change later.

### 4.10 Distinguish Document Remarks From In-Place File Comments

`.comment` (5.13) is document metadata that writers gather into the file header, so there is currently no standard way to leave an in-place comment in a hand-edited `.steam` file or stylesheet (e.g., `# ...` or a dedicated directive that stays in place rather than migrating to the header). Either documenting that `.comment` is strictly document metadata (not a source comment) or introducing a lightweight in-place remark convention avoids surprises for people editing STEAM files by hand.

---

## 5. Checks Performed

- **Full manual read:** Read `Documents/steam-document-format.md` completely (lines 1–3241), along with `README.md`, `implementation.md`, `AGENTS.md`, `TO-DO.md`, and `DONE.md`.
- **Automated offset and length verification:** Parsed all `steam` code blocks in `Documents/steam-document-format.md` using Unicode code-point indexing and verified every `Offset` and `Length` against its decoded paragraph text. **Result:** 0 mismatches.
- **Automated directive coverage and cross-reference check:** Verified all 30 directives defined in Section 5 against Section 3.3, Section 3.6, and Appendix B, and verified all numbered section references against actual headings. **Result:** All 30 directives covered; 0 broken section references.
- **Automated base64 PNG check:** Decoded both embedded PNG examples (`swatch`, 8×8, 130 bytes; `dot`, 1×1, 69 bytes) and verified PNG signatures and IHDR dimensions. **Result:** Both valid.
- **Automated code-block line-width check:** Checked all non-`steam` code blocks against `AGENTS.md`, Rule 4 (at most 75 characters). **Result:** 8 `text` code-block lines exceed 75 characters (listed in Section 3.1); all Appendix A grammar lines are within 75 characters.
- **Not checked:** `MaxWrite.Tests` in `MarkdownTools` were not built or run, per `implementation.md`, section 3.
