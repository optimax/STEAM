---
Title: TO-DO
---

# TO-DO STEAM (the specification)

> **IMPORTANT**: Follow the instructions found in
> [`TO-DO-INSTRUCTIONS.md`](TO-DO-INSTRUCTIONS.md).
>
---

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
