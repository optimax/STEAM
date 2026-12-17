# STEAM: Simple Text Embedding Advanced Markup

STEAM is a plain-text format for rich text. A STEAM file is the text of a document, one
paragraph per line, with formatting directives on lines of their own. Any text editor can
read and change it, and a word processor can keep everything it knows in it: fonts, colors,
styles, links, tables and pictures.

- **Specification:** [Documents/steam-document-format.md](Documents/steam-document-format.md),
  version 2.0, still a draft
- **File name extension:** `.steam`
- **First line of a file:** `.steamdoc v2.0`
- **Encoding:** UTF-8, with any line endings (CR LF, LF or CR)

## A first look

```steam
.steamdoc v2.0
.producer Name=Acme Writer, Version=1.0, Time=2026-09-18T22:34:09Z
.style Heading 1
Quarterly report
.style *
.link Offset=9, Length=7, Target=https://example.com, Title=Example
.attribute Offset=26, Length=6, FontStyle=B, FontColor=Red
Read the company handbook before you start.
.attribute Offset=0, Length=15, FontStyle=B
Sales rose 12%.\
Costs stayed flat.
..and a paragraph that begins with a period.
```

This is a heading and three paragraphs:

- A line that starts with a period is a **directive**. It says something about the text: here,
  which program wrote the file, what style a paragraph has, where a link is, which characters
  are bold. Every other line is **text**.
- A directive belongs to the **next paragraph**. `Offset` and `Length` count characters in
  it: the link is on "company", and "before" is bold and red.
- A **backslash at the end of a line** is a line break inside the paragraph, so "Sales rose
  12%." and "Costs stayed flat." are one paragraph of two lines.
- A text line that begins with a period is written with **two**, so the last paragraph is
  ".and a paragraph that begins with a period."

Appendix B of the specification is a complete example in three files, a report, its stylesheet
and a chapter it includes, which between them use every directive.

## Goals

- **Human-readable and editable** in any text editor.
- **Easy to get the plain text out:** skip the lines that start with a single period, undo
  the two escapes, and the text is what is left.
- **Rich:** fonts, colors, paragraph, character and table styles, links, anchors, tables, pictures, borders, page styles and breaks, form fields, a table of contents, footnotes and endnotes, and the document's title, author and language.
- **Self-contained:** pictures and style definitions can be inside the file, so that one file
  is the whole document; a picture, a stylesheet or a chapter can also come from another file.
- **Forward-compatible:** a reader keeps the directives it does not understand, so a file
  written by a newer program survives being opened and saved by an older one.
- **Neutral about line endings:** a file means the same on Windows, Linux and macOS.

## The specification

[Documents/steam-document-format.md](Documents/steam-document-format.md) specifies the format
completely, in the words of RFC 2119 (MUST, SHOULD, MAY):

1. Introduction
2. Files, lines and text: the encoding, line endings, paragraphs, the escapes, and how
   positions in a paragraph are counted
3. Directives: their syntax, the types of value, what each kind applies to, and what a reader
   does with one it does not know
4. Properties: of text and of paragraphs, and how they combine
5. Directive reference: every directive, from `.steamdoc` to `.tableofcontents`
6. Reading defensively: what a reader does with a damaged file
7. Security considerations: pictures, linked files, link targets and the resources a file
   can claim
8. Compatibility with version 1.0

The appendices summarize the grammar, give a complete example, and describe how an editor's
document model maps onto the format.

## Versions

A file declares its version on its first line, `.steamdoc v2.0`. The minor number changes
when the format only gains directives and keys, which an older reader keeps as it found
them; the major number changes when an older reader could not cope. A reader accepts every
file, and warns before saving one of a higher major version.

STEAM began in 2011 in Optimax's `TMaxFormattedMemo` component for Delphi (now defunct), whose RichPad editor
saved its files in it. That design, described only informally, is **version 1.0**. **Version
2.0** (2026) is the first complete specification: it reads the files of version 1.0, and
section 8 lists every place where it differs.

## Implementations

- **MaxWrite** (yet unreleased), Optimax's word processor, reads and writes every feature of the format, keeps
  what it does not understand, and writes an unedited file back byte for byte. STEAM is its default format.
- **MaxMark** (yet unreleased), Optimax's Markdown editor running on .NET, opens STEAM files as Markdown and saves Markdown
as STEAM.
- **MarkPad** (released in December 2026, see https://github.com/optimax/markpad-releases), a native Windows executable, functionally a clone of MaxMark, also opens STEAM files as Markdown and saves Markdown
as STEAM. 

## This repository

The specification was written alongside MaxWrite (unreleased as of December 2026), in the repository of the programs. It
moved here on 2026-12-01 with its history, so `git log` shows how it came to be.
