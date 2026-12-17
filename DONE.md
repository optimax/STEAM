---
Title: DONE
---

# DONE STEAM (the specification)

The three tasks below were written from MarkdownTools (Claude, 2026-12-02), on the user's
instruction there to write them up for this repository's agent. They come from MarkdownTools'
task "STEAM Changes" (now in its `DONE.md`), which brought MaxWrite to this specification's
draft of 2026-12-02 (`e6e9b2b`). On the first two the user chose to keep what MaxWrite does
and to change the specification instead ("(a) and fix the spec"). The third is a gap found
while doing that work.

MaxWrite already does what each task says, so the specification is to catch up with it.
MarkdownTools' `MaxWrite.Tests` read this specification
(`..\STEAM\Documents\steam-document-format.md`): if a change alters one of its examples, say so
to the user, since some of those tests may then change result.

The wording proposed below is a suggestion: fit it to the specification's style as you see
fit, and keep the sections that point to each other in step.

## [DONE] A Heading Whose Name Comes Out Empty Has No Name

The user's answer in MarkdownTools: "(a) and fix the spec."

**Now.** A heading whose text holds none of the characters that step 3 of *Heading names*
(5.6) keeps comes out with an empty name. Examples are `***`, `...` and `?!`, and a heading of
white space or objects only. The specification says that every heading has a name. So this
one's name is empty, a link to it is `#`, and the next such heading is `-1`, then `-2`. A link
to `#` goes nowhere useful, and a table of contents would link every such heading to it.

**Decided.** Such a heading has **no name**. No link goes to it by name, and it does not count
when later headings are named, so a second such heading does not become `-1`. A table of
contents lists it without a link. This is what MaxWrite and MaxMark do (MarkdownTools:
`MaxWrite/Documents/Steam/SteamHeadings.cs`, `NamesOf`).

**To change:**

1. **5.6, *Heading names*:** "Every heading has a name made from its text, so that a link can
   go to it without an anchor." Add: "unless the name comes out empty (below)."
2. **5.6, after the paragraph on `-1`, `-2`**, a paragraph such as:

   > A heading whose name comes out empty, because its text holds none of the characters
   > that step 3 keeps (`***`, `...`, or an object alone), has **no name**. No link goes to
   > it by name, and it is not counted when the headings after it are named: two such
   > headings both have none, and neither is `-1`. A table of contents lists it without a
   > link (5.23).

3. **5.23:** after "Each paragraph is the heading's text as it reads, and a link to that
   heading, whose target is `#` and the heading's name (*Heading names*, 5.6).", add: "A
   heading with no name (5.6) is listed without a link."
4. **4.2, `OutlineLevel`:** "Headings are what a link can find by name (5.6)" may say "(5.6;
   a heading whose name comes out empty has none)", if it reads better with it.

**Done** (Claude, 2026-12-02, `a77e278`):

- 5.6: "Every heading has a name made from its text" now ends "unless the name comes out
  empty (below)", and a paragraph after the one on `-1`, `-2` says that such a heading has no
  name, does not count when the headings after it are named, and is listed without a link.
- 5.23: "A heading with no name (5.6) is listed without a link."
- Item 4 (4.2) is left as it was: 4.2 points to 5.6, where the exception now stands.
- The cases are named (`***`, `...`, `?!`, white space or objects only) rather than "none of
  the characters that step 3 keeps", since step 3 keeps white space and step 1 trims it. A
  heading such as `* *` is still named `-`, as MaxWrite's `NameOf` names it.
- Checked: line widths, line endings, and the examples' offsets (unchanged). No example
  changed. Not run: MaxWrite.Tests (`implementation.md`, section 3).

## [DONE] A Table's Cell Is Never a Heading

The user's answer in MarkdownTools: "(a)", to "headings inside table cells".

**Now.** 4.2 and 5.6 make every paragraph whose outline level is 1 or more a heading, and 5.9
makes every cell that is not a table "an ordinary paragraph". So a cell in `Heading 2`, or
with its own `.paragraph OutlineLevel=2`, is a heading. It has a name, a table of contents
lists it, and it counts when later headings are named: a cell `Intro` makes a heading `Intro`
after the table `intro-1`.

**Decided.** A table's cell is **never a heading**, whatever its outline level, in a table in
a cell too. Its `OutlineLevel`, from its style or its own `.paragraph`, is kept and written
back like any other property, and its look is its style's. But it has no name, no table of
contents lists it, and it does not count when headings are named. This is what MaxWrite does
(MarkdownTools: `OptimaxTools.RichText/VirtualTextView.Outline.cs`, `OutlineLevelOf`, "A cell
of a table heads nothing"; `MaxWrite/Documents/Steam/SteamContents.cs`). The reason given was
that a heading inside a table is rare, and listing it would change what users see in the
outline.

**To change:**

1. **4.2, `OutlineLevel`:** "A paragraph whose outline level is `1` or more is a
   **heading**" becomes "... is a **heading**, unless it is a table's cell (5.9)".
2. **5.6, *Heading names*:** "A heading is a paragraph whose outline level is 1 or more"
   becomes "A heading is a paragraph, other than a table's cell (5.9), whose outline level is
   1 or more".
3. **5.9, the bullet "A cell that is a paragraph is an ordinary paragraph":** add something
   like:

   > It is never a heading, whatever its outline level: it has no name (5.6), and no table
   > of contents lists it (5.23). Its `OutlineLevel` is kept, and written back, as any other
   > property is.

4. **5.23** needs no change of its own. One consequence is worth checking: "a heading just
   before the `.tableofcontents`" can no longer be the last cell of a table, since a cell is no
   heading. MaxWrite does the same.

Appendix B has no cell in a heading style, so its example and what it says stay as they are.

**Done** (Claude, 2026-12-02, `dfbd832`):

- 4.2, `OutlineLevel`: "A paragraph other than a table's cell (5.9) whose outline level is
  `1` or more is a **heading**". The exception is put before "whether its style gives it the
  level", so that the sentence still reads in one piece.
- 5.6, *Heading names*: "A heading is a paragraph, other than a table's cell (5.9), whose
  outline level is 1 or more".
- 5.9, "A cell that is a paragraph is an ordinary paragraph": it is never a heading, whatever
  its outline level, in a table in a cell too; it has no name and no table of contents lists
  it; its `OutlineLevel` is kept and written back, and it looks as its style says.
- 5.23 needs no change: the paragraph before a `.tableofcontents` that is a table's last cell
  is no heading, so it is no title either.
- Checked: line widths, line endings, and the examples' offsets (unchanged). No example
  changed. Not run: MaxWrite.Tests (`implementation.md`, section 3).

## [DONE] Quote a Positional Value That Starts With an Equals Sign

Found in MarkdownTools while bringing MaxWrite to this draft. It is not a choice the user made
there, but a gap in 3.1.

**Now.** 3.1 accepts an equals sign as the separator after a directive's name, "anywhere,
with or without spaces around it" (*Separator*; Appendix A, `separator`). The writer's
quoting rule (*Values and quotes*, and *Positional values*, "by the same rule as any other
value") quotes for a comma, a space or tab at either end, and a quote at the start, but not
for an equals sign. So a writer that follows the rule writes a style named `=Draft` as:

```steam
.style =Draft
```

A reader takes ` =` as the separator and reads the style `Draft`: the name changed on its way
through the file.

Only positional values (`.steamdoc`, `.style`, `.end`) have this problem:

- A keyed value keeps its `=`: `Name==Draft` is the name `=Draft`.
- `.include` and `.styles` write `Source=` before a path that holds `=` (5.18).
- The separator before an inert text is exactly one space or tab, or `=`, so `.title =Draft`
  is the title `=Draft`.

**Decided.** A writer quotes a positional value that starts with `=`, and it reads back as it
was: `.style "=Draft"` names `=Draft`, by step 2 of *Positional values*. This is what MaxWrite
does (MarkdownTools: `MaxWrite/Documents/Steam/SteamDirective.cs`, `QuoteIfNeeded`). Nothing
changes for a reader.

**To change:**

1. **3.1, *Positional values*:** after "A writer quotes a positional value by the same rule as
   any other value: when it contains a comma, starts or ends with a space or tab, or starts
   with a quote character.", add something like:

   > It also quotes one that starts with an equals sign, which a reader would take as part
   > of the separator: `.style =Draft` names the style `Draft`, and `.style "=Draft"` names
   > `=Draft`.

2. **3.1, *Values and quotes*:** the writer's rule "quote only when it must: when ..." may
   point to it: "(and a positional value that starts with `=`, *Positional values*)".
3. **3.1, the example lines under *Positional values*:** add `.style =Draft` and
   `.style "=Draft"`, with what each names, if the examples are to show every case.

**Done** (Claude, 2026-12-02, `cc36b6f`):

- 3.1, *Positional values*: after "so that one rule decides when to quote every value", a
  positional value that starts with an equals sign is quoted too, since a reader would take
  the sign as part of the separator: `.style =Draft` names `Draft`, `.style "=Draft"` names
  `=Draft`.
- 3.1, *Values and quotes*: the writer's rule adds "(or, for a positional value, with an equals
  sign: *Positional values*, below)".
- 3.1, the example lines under *Positional values*: `.style =Draft` and `.style "=Draft"` are
  the seventh and eighth, with a bullet saying what each names. **This changes an example**,
  so MaxWrite.Tests that read the specification's examples may change result.
- Checked: line widths, line endings, and the other examples' offsets (unchanged). Not run:
  MaxWrite.Tests (`implementation.md`, section 3).

## [DONE] Relative Paths in an Included File Are Relative to Its Own Folder

The user's answer here (2026-12-02), to "Should relative paths in an included file resolve
against the included file's folder or the document's folder?": "Included file's folder."

**Now.** A relative path names a file from some folder, and for a file read in with `.include`
the specification does not say which:

- 5.6 takes a link's file path "from the folder of the document";
- 5.7 takes a picture's `Source` relative to "the folder that holds the STEAM file";
- 5.18 takes the `Source` of an `.include` or `.styles` relative to "the folder of the file the
  `.include` stands in", and Appendix C (*Includes*) says the same.

So in a chapter `chapters/figures.steam` that `report.steam` includes,
`.object Offset=0, Type=Image, Source=pics/chart.png` may name `pics/chart.png` or
`chapters/pics/chart.png`. MaxWrite takes a picture's path from the document's folder
(MarkdownTools: `MaxWrite/Documents/Steam/SteamReader.cs`, `ReadLinkedPicture`), and a nested
`.include`'s from the including file's folder (`IncludedFile`).

**Decided.** A relative path is relative to the folder of the file it stands in, as an
`.include`'s already is: in an included file, that file's own folder. An included file then
means the same whether it is opened on its own or read into another. This holds for a
picture's `Source`, a link's file path (`notes.steam`, `notes.steam#name`), and an `.include`
or `.styles` in it. A target that is `#name` alone still names a place in the whole document
(5.6), as the chapter's link to `#total` does in Appendix B.

**To change:**

1. **5.18:** state the rule once, near `Source`: every relative path in a file that `.include`
   reads (a picture's, a link's, another include's) is relative to that file's own folder, not
   the document's, so that the file means the same on its own.
2. **5.6, `Target`,** and **5.7, Type `Image`, `Source`:** "the folder of the document" and
   "the folder that holds the STEAM file" become "the folder of the file it stands in (5.18)".
3. **5.18, *Writing*:** once what an `.include` brought is written out as the document's own, a
   relative path in it is written relative to the document's folder, so that it still names
   the same file. This follows from the decision; it is not a choice of its own.
4. **Appendix C, *Includes*:** may say the same of pictures and links as it says of includes.
5. **Section 7** needs no change: the consent it asks for a picture outside the document's
   folder is about where the picture is, whichever file names it.

**Notes.** MaxWrite has to change to match: MarkdownTools' `TO-DO.md` has a task of its own
for it, "Relative Paths in an Included File (MaxWrite)". If an example is added or changed
here, say so, since MaxWrite.Tests read the specification.

**Done** (Claude, 2026-12-02, `dc9f30a`):

- 5.18: a new paragraph, *Relative paths*, after the one on what an `.include` reads: every
  relative path is relative to the folder of the file it stands in, as `Source` is; in an
  included file, that file's own folder. It names a picture's `Source`, a link's file path,
  and an `.include` or `.styles` in it, and says that a link to `#` and a name alone still
  goes to a place in the whole document.
- 5.6 (`Target`) and 5.7 (Type `Image`, `Source`): "the folder of the file the link
  stands in" and "the folder of the file the `.object` stands in", each with
  "(*Relative paths*, 5.18)".
- 5.18, *Writing*: "A relative path in it is written relative to the document's folder, so
  that it still names the same file."
- Appendix C, *Includes*: "as every relative path in an included file is (5.18)".
- Section 7 is unchanged, as the task said.
- Checked: line widths, line endings, and the examples' offsets (unchanged). No example
  changed. Not run: MaxWrite.Tests (`implementation.md`, section 3). MaxWrite's own change is
  MarkdownTools' task "Relative Paths in an Included File (MaxWrite)".


## [DONE] Fix Specification Contradictions, Grammar Mismatches, and Editorial Issues

Resolved the internal contradictions, Appendix A grammar mismatches, and editorial notes in `Documents/steam-document-format.md`, incorporating the user's decisions from `aed7d11`:

- **5.18 and 5.23 (`.tableofcontents` in an included file):** Ignored like `.pagestyle` (not read, kept in the included file, left out if the included text is written into the document).
- **3.5, 6, and Appendix A (unclosed `.image` blocks and `data-line`):** `data-line` now requires a single period (`"." [ not-period *uchar ]`), matching 3.4 and 2.3; 3.5 states "a single period, never with two"; Section 6 ends an unclosed `.image` block at the first line not starting with a single period (including `..` text lines).
- **5.18, 5.22, and Appendix A (grammar mismatches):** Added `inert-sep = WSP / "="` for inert directives and `value-lines`; clarified in 5.22 that `.value` accepts `=` as a separator (`.value=text` is `text`, `.value =text` is `=text`); allowed quoted `end-name` in `end-line` (`.end "Image"`); aligned 5.18 and Appendix A `keyless` for `=` in bare keyless parameters; fixed `file`'s comment for empty files.
- **2.1 and 2.6 (`U+2028` and `U+FFFC`):** Cross-referenced `U+FFFC` (5.7) and `U+2028` (2.6) alongside `U+001B` in 2.1; specified that a reader treats a literal `U+2028` in a text line as a line break and a writer MUST write line breaks with a trailing backslash, never raw `U+2028`.
- **Section 6 (duplicate definitions):** Clarified that keeping later duplicate definitions applies to duplicates within the document's own file, while overridden definitions in `.styles` / `.include` files remain in those files.
- **5.22 (`.input` `Height` and `VerticalAlign`):** Added `Height` and `VerticalAlign` to `.input`'s syntax and key list so `.input Kind=CheckBox` matches `.object Type=CheckBox` (5.7), with `VerticalAlign` optional where it does not apply.
- **4.1 and 5.21 (`FontStyle` vs. `HeaderFontStyle`):** Specified in 4.1 that `FontStyle` letters only turn their attributes on and leave the others unset/inherited, `FontStyle=` leaves all four unset/inherited, `FontStyle=None` sets all four to `False`, unknown values are ignored, and explicit keys win when they disagree; clarified in 5.21 that `HeaderFontStyle` / `FooterFontStyle` set bold and italic together.
- **4.2, 4.3, and 5.15 (`.border` and `ColumnAlign` cascade):** Added default `BorderColor` (the text color) to 4.2; reflected `.border` (layered over `.paragraph` regardless of order) and `ColumnAlign` in 4.3 layer 3; clarified order-independence in 5.15.
- **Editorial fixes:** Wrapped all 8 non-`steam` `text` syntax-summary lines in 5.9, 5.15, 5.17, 5.21 (and updated 5.22) to at most 75 characters; replaced Windows-centric ANSI wording in 2.1 with platform-neutral wording; added linked picture `Source` to Section 6's missing-picture label fallback; documented in 5.15 that a writer omits `Thickness` when it is `1` and updated the 5.15 example line `.border Side=LR, Thickness=1` to `.border Side=LR`; added an EOF soft-line-break writer note to 2.5.2.

**Done** (Gemini 4 Neon High, 2026-12-02):

- **Example changed:** Section 5.15's writer example changed `.border Side=LR, Thickness=1` to `.border Side=LR` (matching Appendix B and MaxWrite's `SteamWriter.BorderDirectives`); `MaxWrite.Tests` read the specification, so tests inspecting that example may change result.
- **Checked:** All non-`steam` code-block lines are at most 75 characters (0 violations); all section cross-references resolve (0 broken); all 61 `Offset`/`Length` directives across `steam` examples checked against decoded text (0 unexpected out-of-range).
- **Not run:** `MaxWrite.Tests` in `MarkdownTools` were not built or run (`implementation.md`, section 3).


## [DONE] Harden `.include` and `.styles` Security and Version Checks

Applied the user's decisions (`1811b86`, Q1: (a), Q2: (a)) to `Documents/steam-document-format.md`:

- **Section 7 (*Included files*):** Added path-traversal consent guidance matching *Linked pictures*: a reader SHOULD read an included file or stylesheet only from a local path, only with the user's consent for a path outside the document's folder, SHOULD cap its size, and MAY refuse them altogether in untrusted files.
- **5.1 and 5.18:** Readers still check an included file's `.steamdoc` solely for a higher major version, so they warn the user before saving when an included file has a higher major version than the reader implements.

**Done** (Gemini 4 Neon High, 2026-12-03):

- **Checked:** Cross-references and code blocks (unchanged). No example changed.
- **Not run:** `MaxWrite.Tests` (`implementation.md`, section 3).


## [DONE] Clarify Table Directive Interactions and Edge Cases

Applied the user's decisions (Q1–Q4: all (a)) to Sections 5.9 and 5.13 of `Documents/steam-document-format.md`:

- **Pending directives before `.table` (5.9):** Paragraph directives standing directly before `.table` (or a nested `.table`) belong to the first cell; a `.style` there styles only that cell and does not change the style in effect after the table.
- **Cell directives and page breaks (5.9):** Clarified that a paragraph cell may have any paragraph directive (3.3) as well as `.language`; `.pagebreak` and `PageBreakBefore=True` inside a cell are ignored for pagination (kept in the file, `.pagebreak` still takes its placeholder position).
- **`.language` inside a table (5.9, 5.13):** Scoped like `.style` — cells inherit the language in effect before the table unless overridden, a `.language` before a cell applies to that cell alone, and a table leaves the language in effect as it was.
- **`ColumnAlign`, `ColumnWidth`, and `HeaderRows` edge cases (5.9):** Ignore entries beyond `Columns`; fall back invalid entries individually (`None` for `ColumnAlign`; `auto`/`1*` for `ColumnWidth`, including `0*`, negative shares, and fixed widths `< 1` px); shrink fixed widths proportionally when they exceed the table's width; clamp `HeaderRows` to `0..Rows`.

**Done** (Gemini 4 Neon High, 2026-12-03):

- **Checked:** Cross-references and code blocks (unchanged). No example changed.
- **Not run:** `MaxWrite.Tests` (`implementation.md`, section 3).


## [DONE] Clarify Syntax, Property, Object, Heading, and Page-Style Edge Cases

Applied the user's decisions (`1811b86`, Q1–Q6: all (a) / as assumed) across `Documents/steam-document-format.md`:

- **Syntax and parsing (2.1, 3.1, 3.2, 3.3, 5.2, 5.13, 6):** Forbade `U+0000` in writers (readers MAY drop or replace with `U+FFFD`); specified empty/whitespace required keys as missing, empty `.language` ignored, and empty `.title`/`.author`/`.organization`/`.keywords`/`.comment` as empty text; ignored trailing/empty commas; clarified v1.0 quoted `"Key=Value"` (no second unquoting) and Section 6 malformed-quote rewind; specified case-insensitive length units, `+1`/`.5`/`1.` numbers, zone-less timestamps as UTC, UTC instant comparison for `.producer`, and that trailing unknown / `.language` directives at EOF do not create an empty paragraph.
- **Properties and styles (3.2, 4.1, 4.2, 5.7, 5.10, 5.12, 5.14, 5.15, 5.17, 5.22):** Added numeric bounds (`> 0` / `>= 0`) and ignored negative `OutlineLevel`; clarified `TextHeight` (`FontSize × TextHeight` on the paragraph's own font size), `AllCaps` winning over `SmallCaps`, `ListKind=Number` counting consecutive `ListKind=Number` paragraphs of the same style, and `Bullet` counting Unicode code points; referenced CSS Color Module Level 4 (148 named colors) and `#AARRGGBB` alpha-first order; documented `Hyperlink` and `TOC`..`TOC 6` under 5.10's write-if-modified exception; clarified `.border` `Thickness=0` writer emission in 5.15.
- **Objects, anchors, headings, and TOC (3.3, 5.6, 5.7, 5.16, 5.22, 5.23, 6):** Specified two-pass `.object` binding with leftmost tie-break; `.object Type=Image` with neither `ID` nor `Source` renders as a broken-image placeholder; `.value` attaches directly after `.input` or `.object Type=Input, Kind=TextArea` with no intervening definitions; zero-length `.anchor` at `Offset == paragraph.Length` is valid; named exact Unicode categories (`L`, `M`, `N`, `Pc`, `U+002D`, `White_Space`) in 5.6; omitted `Hidden=True` headings from `.tableofcontents`; clarified `.tableofcontents` counts styles from the shallowest heading actually listed and is valid at the start or end of a document.
- **`.language` header and `.pagestyle` (5.13, 5.19, 5.21, 5.22):** Clarified `.language` anywhere before the first paragraph and `.language *` in the header; split headers/footers on at most two `|` characters (keeping `C|D` in the right part); documented `{{Date}}`/`{{Time}}`/empty fields, spaces/tabs inside braces, and no escape for literal `{{Bar}}`/`{{Page}}`; required at least one valid key for `.pagestyle` to override a stylesheet's `.pagestyle`, and added the `.styles` + `.pagestyle` writer rule.

**Done** (Gemini 4 Neon High, 2026-12-03):

- **Checked:** Cross-references and code blocks (unchanged). No example changed.
- **Not run:** `MaxWrite.Tests` (`implementation.md`, section 3).


## [DONE] Allow `.styledef Name=*` for Portable Default-Style Overrides

Applied the user's decision (`1811b86`, Q1: (a), drop `<host default>`) to Section 5.10 and Appendix B of `Documents/steam-document-format.md`:

- **5.10:** `.styledef Name=*` now defines overrides on the document's default style (laid over the application's default style); dropped the `<host default>` mapping so `.styledef Name=Normal` is an ordinary named style rather than the default style; updated 5.10's example from `Name=Normal` to `Name=*`.
- **Appendix B:** Updated `house.styles.steam` and the expanded report to `.styledef Name=*, FontName=Segoe UI, FontSize=11` and updated the sample paragraph and explanation accordingly.

**Done** (Gemini 4 Neon High, 2026-12-03):

- **Examples changed:** Section 5.10 and Appendix B (`house.styles.steam` and expanded document) changed `Name=Normal` to `Name=*` and the sample paragraph text. `MaxWrite.Tests` read the specification, so tests inspecting those examples may change result.
- **Checked:** Cross-references and example offsets (the sample paragraph has no offsets of its own).
- **Not run:** `MaxWrite.Tests` (`implementation.md`, section 3).


## [DONE] Strengthen List Numbering (`ListStart`, `ListLevel`, `ListFormat`)

Applied the user's decision (`1811b86`, Q1: (a)) to Section 4.2 of `Documents/steam-document-format.md`:

- **4.2 (`ListKind`, `ListStart`, `ListLevel`, `ListFormat`):** Added `ListStart` (integer `>= 1`), `ListLevel` (integer `0` to `8`, default `0`), and `ListFormat` (`Decimal`, `LowerAlpha`, `UpperAlpha`, `LowerRoman`, `UpperRoman`; default `Decimal`), and specified the per-level counter rule for nested lists, bulleted sub-lists, and continuation paragraphs.

**Done** (Gemini 4 Neon High, 2026-12-03):

- **Checked:** Cross-references and code blocks (unchanged). No example changed.
- **Not run:** `MaxWrite.Tests` (`implementation.md`, section 3).


## [DONE] Add Page Margins and Metadata Fields to `.pagestyle`

Applied the user's decision (`1811b86`, Q1: (a)) to Section 5.21 of `Documents/steam-document-format.md`:

- **5.21 (`.pagestyle`):** Added `Margin` (thickness, each side `>= 0`), `FirstPageNumber` (integer `>= 1`, default `1`), and the `{{Author}}` and `{{Organization}}` header/footer fields; updated the `.pagestyle` syntax summary (all lines <= 75 characters) and writer line 1 key order.

**Done** (Gemini 4 Neon High, 2026-12-03):

- **Checked:** Syntax block line lengths (all <= 75 characters) and cross-references. No example changed.
- **Not run:** `MaxWrite.Tests` (`implementation.md`, section 3).


## [DONE] Support Proportional Line Spacing

Applied the user's decision (`1811b86`, Q1: (a)) to Section 4.2 of `Documents/steam-document-format.md`:

- **4.2 (`LineSpacing`):** Added percentage values (`> 0%`, e.g., `100%`, `150%`, `200%`) as a multiple of the font's own line height, while keeping lengths (`2.5`, `4pt`, negative allowed) as additive extra space below each line.

**Done** (Gemini 4 Neon High, 2026-12-03):

- **Checked:** Cross-references and examples (unchanged). No example changed.
- **Not run:** `MaxWrite.Tests` (`implementation.md`, section 3).


## [DONE] Let Cell `.paragraph Align=...` Override `.table ColumnAlign`

Applied the user's decision (`1811b86`, Q1: (a)) to Sections 4.3 and 5.9 of `Documents/steam-document-format.md`:

- **4.3 and 5.9 (`ColumnAlign`):** Placed `.table ColumnAlign` between layer 2 (cell paragraph style) and layer 3 (`.paragraph`), so `ColumnAlign` overrides a cell's style alignment while an explicit `.paragraph Align=...` on a cell wins over `ColumnAlign`.

**Done** (Gemini 4 Neon High, 2026-12-03):

- **Checked:** Cross-references and examples (unchanged). No example changed.
- **Not run:** `MaxWrite.Tests` (`implementation.md`, section 3).


## [DONE] Re-evaluate Broad `.attribute Type=...` Longhand

Applied the user's decision (`1811b86`, Q1: (c)) to `Documents/steam-document-format.md`:

- **Section 3.6 removed:** Dropped Section 3.6 (*The longhand of a directive*) entirely so every directive has its single canonical name (retaining `.object Type=...` shorthands in 5.7). No other section numbers changed and no other section referenced 3.6.

**Done** (Gemini 4 Neon High, 2026-12-03):

- **Example removed:** Section 3.6's 2-line `steam` example (`.attribute Type=Border...` / `.border...`) was removed with the section. `MaxWrite.Tests` read the specification, so tests inspecting all examples may change result.
- **Checked:** Searched `Documents/steam-document-format.md` and `README.md` for `3.6` and `longhand` (0 remaining references).
- **Not run:** `MaxWrite.Tests` (`implementation.md`, section 3).


## [DONE] Add Bidirectional Text Support (`Direction`)

Applied the user's decision (`1811b86`, Q1: (a), as recommended) to Section 4.2 of `Documents/steam-document-format.md`:

- **4.2 (`Direction`):** Added `Direction` (`LTR` default, `RTL`, or `Auto`) as a paragraph property on `.styledef` and `.paragraph`; applications that do not lay out RTL text keep the key and ignore its effect.

**Done** (Gemini 4 Neon High, 2026-12-03):

- **Checked:** Cross-references and examples (unchanged). No example changed.
- **Not run:** `MaxWrite.Tests` (`implementation.md`, section 3).


## [DONE] Support `webp` in `.image` and `BackColor` in `.documentstyle`

Applied the user's decisions (`1811b86`, Q1–Q3: all (a)) to Sections 5.8 and 5.14 of `Documents/steam-document-format.md`:

- **5.8 (`.image Type`):** Added `webp` alongside `png`, `jpeg`, `gif`, `bmp`, and `tiff` (with placeholder fallback per Section 6 on platforms without a WebP decoder).
- **5.14 (`.documentstyle`):** Added `BackColor` (document canvas background color, default application background) to the syntax summary (<= 75 characters per line) and key list; kept `OutlineSelectionColor` and `InsertionLineColor` and explained explicitly that they are application-specific keys that applications without an outline view ignore in rendering while keeping in the file.

**Done** (Gemini 4 Neon High, 2026-12-03):

- **Checked:** Syntax block line lengths (all <= 75 characters) and cross-references. No example changed.
- **Not run:** `MaxWrite.Tests` (`implementation.md`, section 3).


## [DONE] Expand `.tablestyledef` Styling and Future-Proof Merged Cells

Applied the user's decisions (`1811b86`, Q1: (a), Q2: (b) fully designed now) across `Documents/steam-document-format.md`:

- **5.12 (`.tablestyledef`) and 4:** Added `BorderStyle` (`Solid`, `Dashed`, `Dotted`, `Double`; default `Solid`), `HeaderRowLineThickness` (length `>= 0`, defaults to `RowLineThickness`), and `StripeColor` (color for even-numbered body rows, drawn beneath cell `BackColor`).
- **5.9 (`.table` and `.cell`), Contents, 3.3, 6, 8.8, Appendix B, Appendix C:** Fully designed merged cells using `.cell ColSpan=n, RowSpan=n` before origin cells while preserving all `Columns × Rows` slots in the grid (covered cells written as empty lines, skipped during layout, nested tables in covered slots still consumed as one cell), with complete clamping rules for table bounds, the header/body boundary (`HeaderRows`), overlapping spans, and layout/alignment, plus a 3 × 3 example in 5.9 and a `ColSpan=2` subtotal row in Appendix B's `chapters/figures.steam` (and expanded document).

**Done** (Gemini 4 Neon High, 2026-12-03):

- **Examples added/changed:** Added a 3 × 3 merged-cell example in Section 5.9 and expanded Appendix B's `chapters/figures.steam` table from 3 × 3 to 3 × 4 to include `.cell ColSpan=2` (in both the chapter and the expanded report). `MaxWrite.Tests` read the specification, so tests inspecting Appendix B or all examples may change result.
- **Checked:** Cross-references, directive coverage, and code-block line lengths (<= 75 characters).
- **Not run:** `MaxWrite.Tests` (`implementation.md`, section 3).


## [DONE] Distinguish Document Remarks From In-Place File Comments

Applied the user's decision (`1811b86`, Q1: (b) with `.note`) across `Documents/steam-document-format.md`:

- **5.13, Contents, 3.1, 3.3, 8.8, and Appendix A:** Kept `.comment` as document-level header metadata and added `.note` as an in-place file comment with inert text kept where it stands relative to paragraphs (never moved to the header, not interrupting pending paragraph directives except between `.input` and `.value`, not creating a final empty paragraph at EOF, omitted from plain-text extraction and `.styles`, preserved in place on `.include` expansion).
- **3.4 and Appendix B:** Replaced the unknown-directive examples that previously used `.Note` / `.note` with `.Reviewed` (3.4) and `.custom` (Appendix B), and added a real `.note` line to Appendix B (`report.steam` and the expanded report) so Appendix B continues to cover every defined directive plus an unknown directive.

**Done** (Gemini 4 Neon High, 2026-12-03):

- **Examples changed:** Section 3.4 changed `.Note` to `.Reviewed`; Appendix B (`report.steam` and expanded document) changed the unknown directive to `.custom` and added `.note`. `MaxWrite.Tests` read the specification, so tests inspecting Section 3.4 or Appendix B may change result.
- **Checked:** Full automated verification run below (directive coverage across all 32 directives, section cross-references, code-block line lengths <= 75 characters, and all `steam` example offsets/lengths).
- **Not run:** `MaxWrite.Tests` (`implementation.md`, section 3).


## [DONE] Fix stale draft date, `.style Normal` example, single-period wording, and list-numbering commentary

Fixed four stale or contradictory passages in `Documents/steam-document-format.md`:

- **Header date:** Updated from `2026-12-02` to `2026-12-17`.
- **Section 2.5.1:** Changed single-period wording to "A line that begins with a single period (not followed by a second period) is not text: it is a directive line (section 2.3)", matching Section 2.3's rule for bare `.` lines.
- **Section 3.3 example:** Replaced `.style Normal` with `.style *` so it matches Section 5.10's default style rule (leaving Section 5.3's version 1.0 `.style=Normal` example untouched).
- **Section 4.2 commentary and example:** Updated the commentary for `Wash the fruit.` and `Cut it.` to match the `ListLevel` counter rules, and added a concise nested/restarted list example showing `ListStart` and `ListLevel`.

**Done** (Gemini 4 Neon High, 2026-12-17):

- **Examples changed/added:** Section 3.3 changed `.style Normal` to `.style *`; Section 4.2 added an 8-line nested-list example. `MaxWrite.Tests` read the specification, so tests inspecting those examples may change result.
- **Checked:** Code-block line lengths (<= 75 characters) and cross-references.
- **Not run:** `MaxWrite.Tests` (`implementation.md`, section 3).


## [DONE] Sync Appendix A grammar with Sections 2.1, 3.1, and 5.22

Updated Appendix A in `Documents/steam-document-format.md` to match the normative text:

- **`keyed`:** Changed to `[ parameter ] *( "," [ parameter ] )` with a comment noting trailing commas and empty slots are ignored (3.1).
- **`value-lines`:** Updated comment to cover both `.input Kind=TextArea` and `.object Type=Input, Kind=TextArea` (5.22).
- **`uchar`:** Added a comment noting that writers MUST NOT write `U+0000` (`%x00`), which readers may drop or replace (2.1).

**Done** (Gemini 4 Neon High, 2026-12-17):

- **Checked:** Appendix A ABNF lines (all <= 75 characters) and cross-references. No example changed.
- **Not run:** `MaxWrite.Tests` (`implementation.md`, section 3).


## [DONE] Fix missing `Offset` in Section 5.7 CheckBox equivalence examples

Added `Offset=0, ` to both inline `.object Type=CheckBox` equivalence examples in Section 5.7 of `Documents/steam-document-format.md` so they supply the required `Offset` key.

**Done** (Gemini 4 Neon High, 2026-12-17):

- **Checked:** Prose and cross-references (no fenced code-block example changed).
- **Not run:** `MaxWrite.Tests` (`implementation.md`, section 3).


## [DONE] Clarify `.note`, `.cell`, `FontStyle=`, and `LineSpacing` interactions

Applied all cross-reference and edge-case clarifications to `Documents/steam-document-format.md`:

- **`.note` cross-references (3.3, 5.9, 5.18, 5.23):** Added explicit `.note` handling at EOF (3.3), between table cells alongside unknown directives (5.9), when expanded from an `.include` file (5.18), and between a heading and `.tableofcontents` (5.23).
- **`.cell` edge cases (5.9, 5.12, 6):** Listed `.cell` among cell-preceding directives, contrasted `.cell` before a top-level `.table` vs. a nested `.table`, noted empty lines for covered cells in plain-text extraction, clarified trailing `.cell` at EOF in an incomplete table, specified origin-row `StripeColor` for `RowSpan > 1` cells, and restricted `HeaderRowLineThickness` to `0 < HeaderRows < Rows`.
- **`FontStyle=` and `LineSpacing` (4.1, 4.2):** Clarified that `FontStyle=` leaves all four flags unset like omitting `FontStyle` (not `Inherit` in overlaid definitions), and that proportional `LineSpacing` multiplies line height after `TextHeight` is applied.

**Done** (Gemini 4 Neon High, 2026-12-17):

- **Checked:** Cross-references and code blocks (unchanged). No example changed.
- **Not run:** `MaxWrite.Tests` (`implementation.md`, section 3).


## [DONE] Clarify list-counter edge cases: `Bullet` at same level, tables, and table cells

Applied the user's decisions (`9db5aa4`, A1: clear `>= L` on `Bullet` with per-level owning-style tracking; A2: reset outer counters at top-level `.table` or `.tableofcontents` and scope counters per table cell) to Sections 4.2, 5.9, and 5.23 of `Documents/steam-document-format.md`:

- **Section 4.2 (`ListKind`):** Each `ListLevel` (`0` to `8`) tracks its own active counter and owning style independently; a `Bullet` paragraph at level `L` clears levels `>= L` while keeping `< L`; a top-level `.table` or `.tableofcontents` clears all document list counters; each table cell scopes its own counters independently.
- **Sections 5.9 and 5.23:** Cross-referenced list-counter clearing on top-level `.table` and `.tableofcontents` and independent per-cell list-counter scope.

**Done** (Gemini 4 Neon High, 2026-12-17):

- **Checked:** Cross-references and examples (unchanged). No example changed.
- **Not run:** `MaxWrite.Tests` (`implementation.md`, section 3).


## [DONE] Clarify `.pagestyle` edge cases: `{{Pages}}`, `DifferentEvenPages` with `FirstPageNumber`, and `Margin` vs. headers/footers

Applied the user's decisions (`9db5aa4`, A1–A3) to Section 5.21 of `Documents/steam-document-format.md`:

- **`{{Pages}}` and `{{LastPageNum}}`:** Clarified that `{{Pages}}` is the total number of printed pages in the document (independent of `FirstPageNumber`), and added the `{{LastPageNum}}` field for the last printed page's number (`FirstPageNumber + total pages - 1`).
- **`DifferentEvenPages`:** Clarified that even/odd parity follows the displayed page number (`FirstPageNumber` and up), with `DifferentFirstPage` still taking precedence on the first page.
- **`Margin`:** Clarified that body text starts at the margin edges and headers/footers print inside the top and bottom margin areas.

**Done** (Gemini 4 Neon High, 2026-12-17):

- **Checked:** Cross-references and examples (unchanged). No example changed.
- **Not run:** `MaxWrite.Tests` (`implementation.md`, section 3).


## [DONE] Make `.documentstyle` consistent with `.pagestyle` when overriding a stylesheet

Applied the user's decision (`9db5aa4`, as recommended) to Sections 5.14 and 5.19 of `Documents/steam-document-format.md`: a document's `.documentstyle` now sets aside a stylesheet's `.documentstyle` only when it carries at least one valid key, matching `.pagestyle`.

**Done** (Gemini 4 Neon High, 2026-12-17):

- **Checked:** Cross-references and examples (unchanged). No example changed.
- **Not run:** `MaxWrite.Tests` (`implementation.md`, section 3).


## [DONE] Proposal: Add `VerticalAlign` and `BackColor` to `.cell` (Section 5.9)

Applied the user's decision (`9db5aa4`, add both) to Sections 3.3, 5.9, and 5.12 of `Documents/steam-document-format.md`:

- **Section 5.9 (`.cell`):** Added `VerticalAlign` (`Top`, `Middle`, `Bottom`; default `Top`) and `BackColor` (color; full cell box shading including `CellPadding`, drawn above `StripeColor` and beneath paragraph `BackColor`); updated the syntax block (<= 75 characters), writer default-omission rule, and 3 × 3 example (`VerticalAlign=Middle, BackColor=#EEF2FF`).
- **Sections 3.3 and 5.12:** Updated `.cell` summary and `StripeColor` layering order.

**Done** (Gemini 4 Neon High, 2026-12-17):

- **Example changed:** Section 5.9's 3 × 3 merged-cell example updated `.cell RowSpan=2` to `.cell RowSpan=2, VerticalAlign=Middle, BackColor=#EEF2FF`. `MaxWrite.Tests` read the specification, so tests inspecting that example may change result.
- **Checked:** Syntax block line lengths (<= 75 characters) and cross-references.
- **Not run:** `MaxWrite.Tests` (`implementation.md`, section 3).


## [DONE] Proposal: Specify multi-page table pagination (`RepeatHeaderRows` and row splitting)

Applied the user's decision (`9db5aa4`, as recommended) to Section 5.9 of `Documents/steam-document-format.md`: added `RepeatHeaderRows` (boolean; default `True` when `HeaderRows > 0`, omitted by writers when `True` or `HeaderRows=0`) to `.table` (syntax lines <= 75 characters), and documented that applications SHOULD avoid splitting a single table row across a page break unless it exceeds the available page height.

**Done** (Gemini 4 Neon High, 2026-12-17):

- **Checked:** Syntax block line lengths (<= 75 characters) and cross-references. No example changed.
- **Not run:** `MaxWrite.Tests` (`implementation.md`, section 3).


## [DONE] Proposal: Add tab stops (`TabStops`) to paragraph styles and `.paragraph` (Section 4.2)

Recorded the user's decision (`9db5aa4`, defer as recommended): `TabStops` is deferred to STEAM version 2.1 (cleanly additive as a minor-version paragraph property). No change made to `Documents/steam-document-format.md`.

**Done** (Gemini 4 Neon High, 2026-12-17):

- **Checked:** Specification unchanged.
- **Not run:** `MaxWrite.Tests` (`implementation.md`, section 3).


## [DONE] Proposal: Add `svg` as a recognized `.image` type (Sections 5.8 and 7)

Applied the user's decision (`9db5aa4`, as recommended) to Sections 5.8 and 7 of `Documents/steam-document-format.md`: added `svg` to `.image`'s recognized `Type` values (with placeholder fallback on platforms without an SVG renderer) and added a Section 7 security requirement that readers MUST disable script execution and external resource fetches (including XML external entities) and render SVG strictly as static graphics.

**Done** (Gemini 4 Neon High, 2026-12-17):

- **Checked:** Cross-references and examples (unchanged). No example changed.
- **Not run:** `MaxWrite.Tests` (`implementation.md`, section 3).


## [DONE] Proposal: Add `OmitFromTOC` paragraph property (Sections 4.2 and 5.23)

Applied the user's decision (`9db5aa4`, as recommended) to Sections 4.2, 5.6, and 5.23 of `Documents/steam-document-format.md`: added `OmitFromTOC` (boolean; default `False`) as a paragraph property so a heading can be omitted from `.tableofcontents` while keeping its outline level, appearance, and `#heading-name` link target.

**Done** (Gemini 4 Neon High, 2026-12-17):

- **Checked:** Cross-references and examples (unchanged). No example changed.
- **Not run:** `MaxWrite.Tests` (`implementation.md`, section 3).


## [DONE] Proposal: Optional form-field usability keys on `.input` (`ReadOnly`, `Placeholder`, `Required`) (Section 5.22)

Applied the user's decision (`9db5aa4`, as recommended: add `ReadOnly` and `Placeholder`, leaving `Required` out for v2.1) to Sections 5.7 and 5.22 of `Documents/steam-document-format.md`:

- **Section 5.22 (`.input`):** Added `Placeholder` (text; empty-box hint for `Text` and `TextArea`, ignored on other kinds) and `ReadOnly` (boolean; default `False`, omitted by writers when `False`) to the syntax block (<= 75 characters) and key list.
- **Section 5.7 (`CheckBox`):** Added `ReadOnly` so `.object Type=CheckBox` remains consistent with `.input Kind=CheckBox`.

**Done** (Gemini 4 Neon High, 2026-12-17):

- **Checked:** Syntax block line lengths (<= 75 characters) and cross-references. No example changed.
- **Not run:** `MaxWrite.Tests` (`implementation.md`, section 3).


## [DONE] Design footnotes and endnotes for STEAM 2.0

Applied the user's decisions (`9db5aa4` and `b9013bf`, A1–A3: paired `.footnote` + `.footnotedef` ... `.end Footnote` content block, single directive pair with `Kind=Footnote|Endnote`, `.pagestyle` numbering keys, `Mark=text`, and built-in styles) across `Documents/steam-document-format.md` and `README.md`:

- **Section 5.24 (`.footnote` and `.footnotedef`):** Specified inline `.footnote Offset=n, ID=name, Kind=Footnote|Endnote, Mark=text` (shorthand for `.object Type=Footnote`) paired with content block `.footnotedef ID=name, Kind=Footnote|Endnote` ... `.end Footnote`, including scope isolation (style, language, list counters, non-heading rule), forbidden nested constructs, placement/writer ordering (after paragraphs, before `.image`), plain-text extraction preservation, `.include`/`.styles` behavior, missing/unused definition handling, automatic numbering, built-in styles (`Footnote`, `Endnote`, `Footnote Reference`, `Endnote Reference`), and a complete example.
- **Contents, 2.3, 3.3, 3.5, 5.7, 5.8, 5.9, 5.10, 5.19, 5.21, 6, 8.8:** Distinguished data blocks (`.image`) from content blocks (`.footnotedef`), added `Type=Footnote` and `.end Footnote`, allowed `.footnote` in table cells, added the four footnote/endnote styles to 5.10's write-if-modified exception, excluded `.footnotedef` from `.styles`, added `FootnoteFormat`, `EndnoteFormat`, and `FootnoteRestart` to `.pagestyle` (5.21), added defensive reading rules for unclosed/nested `.footnotedef` and missing `ID`s (6), and updated Section 8 item 8.
- **Appendices A, B, C, and `README.md`:** Added `data-block` / `content-block` rules to Appendix A's ABNF, added `.footnote` and `.footnotedef` ... `.end Footnote` to Appendix B's `report.steam` and expanded document, added a Footnotes and endnotes bullet to Appendix C, and updated `README.md`'s Goals list.

**Done** (Gemini 4 Neon High, 2026-12-17):

- **Examples added/changed:** Added a footnote/endnote example in Section 5.24 and added `.footnote` + `.footnotedef` ... `.end Footnote` to Appendix B (`report.steam` and expanded document). `MaxWrite.Tests` read the specification, so tests inspecting Appendix B or all examples may change result.
- **Checked:** All non-`steam` code-block lines are <= 75 characters (`0` violations), all section cross-references resolve (`0` broken), all new `Offset`/`Length` spans verified against decoded text (`0` mismatches), and British spelling / product-name scan clean.
- **Not run:** `MaxWrite.Tests` (`implementation.md`, section 3).
