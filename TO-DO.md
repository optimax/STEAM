---
Title: TO-DO
---

# TO-DO STEAM (the specification)

> **IMPORTANT**: Follow the instructions found in
> [`TO-DO-INSTRUCTIONS.md`](TO-DO-INSTRUCTIONS.md).
>
---

## Fix Specification Contradictions, Grammar Mismatches, and Editorial Issues

Resolve the internal contradictions, Appendix A grammar mismatches, and editorial notes recorded in `Documents/gravity-review-2026-12-02.md`, sections 1.2–1.6, 1.8–1.10, and 3:

- `.tableofcontents` in an included file: resolve 5.18 vs. 5.23 (ignored like `.pagestyle` vs. kept as unknown directive).
- Unclosed `.image` blocks and `data-line` vs. `..` text lines (2.3, 3.4, 6, Appendix A).
- Appendix A grammar mismatches (`separator` for inert text and `.value`, `.value` accepting `=`, quoted `.end "Image"`, `key`/`keyless` with `=`, `file` empty-file comment).
- Literal `U+2028` (and cross-reference to `U+FFFC`) in text lines (2.1, 2.6).
- Duplicate definitions in Section 6 vs. `.styles` / `.include` (6, 5.18, 5.19, Appendix B).
- CheckBox key alignment (`Height`, `VerticalAlign`) between `.object Type=CheckBox` (5.7) and `.input Kind=CheckBox` (5.22).
- `FontStyle` vs. `HeaderFontStyle` / `FooterFontStyle` semantics (4.1, 5.21).
- `.border` and `ColumnAlign` placement in the property cascade (4.3, 5.9, 5.15), plus default `BorderColor` in 4.2.
- Editorial notes (Section 3 of `Documents/gravity-review-2026-12-02.md`): wrap the 8 `text` syntax-summary lines exceeding 75 characters, platform-neutral fallback encoding wording in 2.1, `Source` fallback for missing linked-picture labels in 6, `.border` `Thickness=1` writer rule in 5.15, and EOF soft-line-break writer note in 2.5.2.

Ask the user where an item requires a behavior decision rather than a mechanical consistency fix (`AGENTS.md`, section 3).

## Harden `.include` and `.styles` Security and Version Checks

Address `Documents/gravity-review-2026-12-02.md`, sections 1.7 and 2.5 (item 2):

- Add path-traversal consent guidance to Section 7 (*Included files*) matching or exceeding *Linked pictures* (paths outside the document's folder).
- Decide and document whether an included file's `.steamdoc` is still checked for a higher major version warning (5.1, 5.18).

## Clarify Table Directive Interactions and Edge Cases

Address `Documents/gravity-review-2026-12-02.md`, section 2.2 (5.9):

- Pending paragraph directives (`.style`, `.paragraph`, `.attribute`, `.anchor`, `.border`) placed directly before `.table` or a nested `.table`.
- Complete list of paragraph directives allowed on a cell, and behavior of `.pagebreak` / `PageBreakBefore=True` inside a cell.
- `.language` scoping inside a table (matching or contrasting with `.style`).
- Invalid or excess entries in `ColumnAlign` and `ColumnWidth`, `0*`/negative widths, fixed widths exceeding table `Width`, and out-of-range `HeaderRows`.

## Clarify Syntax, Property, Object, Heading, and Page-Style Edge Cases

Address `Documents/gravity-review-2026-12-02.md`, sections 2.1, 2.3, 2.4, and 2.5 (items 1 and 3):

- Syntax and parsing (2.1): empty required values and empty inert directives, trailing/empty commas, nested quoting in original v1.0 quoted parameters, malformed quotes containing commas, `Length` unit casing and `Number` syntax, `U+0000` handling, UTC instant comparison and zone-less timestamps, and trailing unknown / `.language` directives at EOF.
- Properties and styles (2.3): numeric bounds (`FontSize`, `TextHeight`, thicknesses, `Width`/`Height`, `Lines`, negative `OutlineLevel`), `TextHeight` semantics, `ListKind=Number` with direct `.paragraph` formatting and `Bullet` code-point count, `SmallCaps` + `AllCaps` precedence, CSS Color Module Level 4 named colors, implicitly used `Hyperlink`/`TOC` styles when saving, and `.border` `Thickness=0` writer rule.
- Objects, anchors, headings, and TOC (2.4): two-pass `.object` recovery order and tie-breaking, `Image` with neither `ID` nor `Source`, `.value` after `.object Type=Input` / `.attribute Type=Input` and intervening definitions, `.anchor` at `Offset == paragraph.Length`, exact Unicode categories for heading names and `Hidden=True` headings, and `.tableofcontents` level numbering (`From` vs. shallowest listed) and top/bottom placement.
- `.language` header rules and `.pagestyle` edge cases (2.5): `.language` placement before the first paragraph and `.language *` in the header; 4+ `|` parts in headers/footers, `{{Date}}`/`{{Time}}`/empty field formatting, escaping literal `{{Bar}}`/`{{Page}}`, and the `.styles` + `.pagestyle` writer trap and zero-valid-key `.pagestyle` lines.

## Allow `.styledef Name=*` for Portable Default-Style Overrides

Evaluate and decide `Documents/gravity-review-2026-12-02.md`, sections 1.1 and 4.1: allow `.styledef Name=*` so customized default styles remain portable between applications that name their default style differently (`Normal` vs. `Paragraph`). Ask the user before changing Section 5.10.

## Strengthen List Numbering (`ListStart`, `ListLevel`, `ListFormat`)

Evaluate and decide `Documents/gravity-review-2026-12-02.md`, section 4.2: add optional paragraph properties (`ListStart`, `ListLevel`, and/or `ListFormat`) in 4.2 so ordered lists support custom starting numbers, nested lists, and multi-paragraph list items without resetting outer counters. Ask the user before changing the format.

## Add Page Margins and Metadata Fields to `.pagestyle`

Evaluate and decide `Documents/gravity-review-2026-12-02.md`, section 4.3: add `Margins` (thickness), `FirstPageNumber`, and `{{Author}}` / `{{Organization}}` header/footer fields to `.pagestyle` (5.21). Ask the user before changing the format.

## Support Proportional Line Spacing

Evaluate and decide `Documents/gravity-review-2026-12-02.md`, section 4.4: allow percentage values on `LineSpacing` (e.g., `LineSpacing=150%`) or clarify/replace `TextHeight` in 4.2 for proportional line spacing. Ask the user before changing the format.

## Let Cell `.paragraph Align=...` Override `.table ColumnAlign`

Evaluate and decide `Documents/gravity-review-2026-12-02.md`, section 4.5: place `.table ColumnAlign` between layer 2 (cell style) and layer 3 (`.paragraph`) in 4.3 and 5.9 so individual cells can override their column's alignment. Ask the user before changing behavior.

## Re-evaluate Broad `.attribute Type=...` Longhand

Evaluate and decide `Documents/gravity-review-2026-12-02.md`, section 4.6: decide whether Section 3.6 should keep all 16 `.attribute Type=...` longhand directives or narrow/drop non-inline longhand forms before version 2.0 is finalized. Ask the user before changing the format.

## Add Bidirectional Text Support (`Direction`)

Evaluate and decide `Documents/gravity-review-2026-12-02.md`, section 4.7: add a `Direction` (`LTR`/`RTL`/`Auto`) property on paragraph styles and `.paragraph` (4.2) for right-to-left scripts. Ask the user before changing the format.

## Support `webp` in `.image` and `BackColor` in `.documentstyle`

Evaluate and decide `Documents/gravity-review-2026-12-02.md`, section 4.8: add `webp` to `.image Type` (5.8), consider adding a document canvas background color (`BackColor` / `PageColor`) to `.documentstyle` (5.14), and decide whether editor-specific outline colors (`OutlineSelectionColor`, `InsertionLineColor`) belong in the core spec. Ask the user before changing the format.

## Expand `.tablestyledef` Styling and Future-Proof Merged Cells

Evaluate and decide `Documents/gravity-review-2026-12-02.md`, section 4.9: consider adding `BorderStyle`, `HeaderBorderThickness` / `HeaderRowLineThickness`, and `StripeColor` to `.tablestyledef` (5.12), and reserving a forward-compatible direction for future merged cells in 5.9. Ask the user before changing the format.

## Distinguish Document Remarks From In-Place File Comments

Evaluate and decide `Documents/gravity-review-2026-12-02.md`, section 4.10: clarify `.comment` (5.13) as strictly document metadata or introduce a lightweight in-place comment convention for hand-edited `.steam` files and stylesheets. Ask the user before changing the format.

# END-OF-TO-DO
