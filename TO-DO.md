---
Title: TO-DO
---

# TO-DO STEAM (the specification)

> **IMPORTANT**: Follow the instructions found in
> [`TO-DO-INSTRUCTIONS.md`](TO-DO-INSTRUCTIONS.md).
>
---

## [QUESTION] Design footnotes and endnotes for STEAM 2.0

Decided (2026-12-17, `9db5aa4`): Add footnotes and endnotes to STEAM 2.0 now so the format is complete.

Before writing the new directives into `Documents/steam-document-format.md` (including Sections 3.3, 3.5, 5.7, a new Section 5.24, Sections 6 and 8, and Appendices A–C), three wire-format design choices need your approval:

First, where should a footnote or endnote's body text live in the file? In STEAM, an inline reference fits naturally as an object placeholder (`.` at `Offset`) with a shorthand directive (like `.horizontalrule`, `.pagebreak`, and `.input`), while a note's body often contains formatted text (italics, hyperlinks) or multiple paragraphs:

```steam
.footnote Offset=18, ID=fn1
Sales rose sharply. this quarter.

.footnotedef ID=fn1
.link Offset=4, Length=15, Target=https://example.com
See the full report for details.
.end Footnote
```

Because `.footnotedef` ... `.end Footnote` holds ordinary STEAM paragraphs (unlike `.image`'s period-prefixed base64 data lines), plain-text extraction (2.7) naturally keeps the note text at the end of the file (like endnotes), and an older reader that does not know `.footnotedef` preserves the paragraphs at the end of the document instead of dropping them. (Nested `.footnotedef` and `.tableofcontents` inside a note body would be disallowed; an unclosed `.footnotedef` would end at the next `.footnotedef`, `.image`, or EOF.)

The alternative is inline plain-text `.value` lines right after `.footnote` (like `.input Kind=TextArea`), which needs no `ID` or `.end` but cannot hold bold, italics, links, or paragraph styles, and is omitted from plain-text extraction.

**1. How should a footnote or endnote's body be stored in the file?**

Choices:
- Paired inline reference (`.footnote Offset=n, ID=name`, shorthand for `.object Type=Footnote`) + body block (`.footnotedef ID=name` ... `.end Footnote`, placed anywhere between paragraphs; writers place them near the end of the file before `.image`): supports full rich STEAM formatting and multiple paragraphs, and degrades cleanly in plain-text extraction.
- Inline `.footnote Offset=n` followed directly by inert `.value` lines: simpler, but plain text only (no bold/italic/links) and omitted from plain-text extraction.

Recommendation: Paired inline reference + `.footnotedef` ... `.end Footnote` body block, because rich formatting (italics for citations, hyperlinks) is essential for real-world footnotes and endnotes. Until answered, do not write the spec text yet.

A1: Paired, as recommended.

**2. Should footnotes and endnotes share one directive pair with a `Kind` key, or have separate directive names?**

Choices:
- Single directive pair (`.footnote` / `.footnotedef`) with optional `Kind=Footnote|Endnote` (default `Footnote`; writers omit `Kind` for footnotes and write `Kind=Endnote` for endnotes), matching how `.input` uses `Kind=...`. Footnotes and endnotes keep separate numbering sequences.
- Separate directive pairs (`.footnote`/`.footnotedef` and `.endnote`/`.endnotedef`).

Recommendation: Single directive pair with `Kind=Footnote|Endnote`, because footnotes and endnotes have identical structure and differ only in placement (bottom of page vs. end of document) and numbering sequence — keeping the directive vocabulary smaller. Until answered, do not write the spec text yet.

A2: Single directive pair, as recommended.

**3. What numbering controls and built-in styles should footnotes and endnotes have?**

Choices:
- Automatic numbering in document order (separate sequences for footnotes and endnotes), optional `Mark=text` override on `.footnote` (for symbols like `*` or `†`, which does not advance the automatic counter), built-in styles `Footnote Reference` / `Endnote Reference` (character styles) and `Footnote` / `Endnote` (paragraph styles, written only when customized from the application's stylesheet like `Hyperlink` and `TOC` in 5.10), plus optional keys on `.pagestyle` (`FootnoteFormat` and `EndnoteFormat` using `Decimal|LowerAlpha|UpperAlpha|LowerRoman|UpperRoman`, defaults `Decimal` and `LowerRoman`, and `FootnoteRestart=Document|Page`, default `Document`).
- Automatic numbering (`1, 2, 3` for footnotes, `i, ii, iii` for endnotes), `Mark=text`, and the four built-in styles only, without adding numbering-format or per-page restart keys to `.pagestyle`.

Recommendation: Include the `.pagestyle` numbering keys (`FootnoteFormat`, `EndnoteFormat`, `FootnoteRestart`), `Mark=text`, and the four built-in styles so documents can express per-page footnote restarting and custom numbering formats cleanly. Until answered, do not write the spec text yet.

A3: Include the `.pagestyle` numbering keys etc. as recommened.

NOTE: In general, when formulating questions, give the options distinct labels, for example, lowercase characters (a), (b), (c), … in parenteheses, so that the anmswer could just be the option label.


# END-OF-TO-DO
