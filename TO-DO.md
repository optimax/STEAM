---
Title: TO-DO
---

# TO-DO STEAM (the specification)

> **IMPORTANT**: Follow the instructions found in
> [`TO-DO-INSTRUCTIONS.md`](TO-DO-INSTRUCTIONS.md).
>
---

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
