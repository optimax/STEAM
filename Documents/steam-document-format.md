# STEAM: Simple Text Embedding Advanced Markup

**Format specification, version 2.0 — DRAFT** · 2026-12-17. Canonical file
extension: `.steam`.

**Status: draft.** This specification is still being changed, and a later
draft may change what it says, in ways that are not compatible with this
one. Programs and files that follow it may have to change with it. The
version stays 2.0 until the specification is final.

STEAM is a plain-text format for rich text. A STEAM file is the text of a
document, one paragraph per line, with formatting directives on lines of
their own. This document specifies the format completely.

**Contents**

1. Introduction
2. Files, lines and text
3. Directives
4. Properties
5. Directive reference: `.steamdoc`, `.producer`, `.style`, `.paragraph`, `.attribute`, `.link`, `.object`, `.image` and `.end`, `.table` and `.cell`, `.styledef`, `.charstyledef`, `.tablestyledef`, `.title`, `.author`, `.organization`, `.keywords`, `.language`, `.comment` and `.note`, `.documentstyle`, `.border`, `.anchor`, `.horizontalrule`, `.include`, `.styles`, `.pagebreak`, `.pagestyle`, `.input` and `.value`, `.tableofcontents`, `.footnote` and `.footnotedef`
6. Reading defensively
7. Security considerations
8. Compatibility with version 1.0, the original description
- Appendix A. Grammar summary
- Appendix B. A complete example
- Appendix C. Notes for editor applications (informative)

---

## 1. Introduction

### 1.1 What STEAM is

STEAM stands for Simple Text Embedding Advanced Markup. A STEAM file is an
ordinary text file. Each line of it is either a line of the document's
text, which is one paragraph, or a *directive*: a line that starts with a
period and says something about the text: how it is formatted, what a word
links to, where a picture goes.

STEAM originated in 2011 as the file format of a rich-text editing
component and the editor built on it. That original design, which was
only ever described informally, is **version 1.0** of STEAM; this
document calls it *the original description*. This document is **version
2.0**, the first complete specification. It replaces the original
description and extends the format so that a file can express everything
a word processor keeps: character formatting, paragraph and character
styles, hyperlinks, tables and embedded pictures. Section 8 lists every
place where it differs from version 1.0.

### 1.2 Goals

- **Human-readable and editable** in any text editor.
- **Easy to get the plain text out.** Skip the lines that start with a
  single period, undo two small escapes (section 2.5), and the text is what
  is left.
- **Rich.** It can hold everything a word processor keeps: fonts, colors,
  styles, links, tables, pictures.
- **Self-contained.** Pictures and style definitions can be inside the
  file, so that one file is the whole document. A picture, a stylesheet or
  a part of the text can also come from another file, where that is wanted
  (5.7, 5.18, 5.19).
- **Forward-compatible.** A reader keeps the directives it does not
  understand, so a file written by a newer program survives being opened
  and saved by an older one.
- **Neutral about line endings.** A file means the same on Windows, Linux
  and macOS.

### 1.3 Conventions

The words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are used as in
RFC 2119. A *reader* is a program that reads STEAM files and a *writer* one
that writes them; most programs are both. The *application* is the program
that reads or writes a file, as distinct from the file itself. Examples are
shown in `steam` code blocks. In the examples an object sits in a line of
text where a period is, the character a writer puts there (5.7). The
syntax of each directive is summarized in a `text` block, with the type of
each value (3.2), its words where it has a few (`Left|Center|Right`), or
what it holds (a `path`, a `tag`) in place of the value; a long one is
wrapped there, but a directive is always written on one line (3.1).

---

## 2. Files, lines and text

The **canonical file name extension** of a STEAM file is **`.steam`**, in
lower case. A writer SHOULD give the files it creates that extension, and
offer it in its Save dialogs. A reader MUST NOT insist on it: a file is a
STEAM file because of what is in it, not because of what it is called. The
first line of a canonical file, `.steamdoc` (5.1), also identifies the
format to a program that has to guess.

### 2.1 Encoding

A STEAM file is a sequence of Unicode characters encoded as **UTF-8**. A writer SHOULD NOT write a byte order mark; a reader MUST accept one. Files written under version 1.0 are in a legacy single-byte code page (such as the system's ANSI code page on Windows, or Windows-1252) rather than UTF-8; a reader MAY fall back to such a code page for a file that is not valid UTF-8.

Text MAY contain any Unicode character except the line-ending characters (2.2) and NUL (U+0000); a writer MUST NOT write U+0000 in text lines or directives, and a reader MAY drop it or replace it with U+FFFD. Three characters have special meanings in text lines: ESC (U+001B), which the original description used to mark objects (5.7) — a reader accepts it there, and a writer MUST NOT write it; U+FFFC (OBJECT REPLACEMENT CHARACTER), which also marks an object (5.7); and U+2028 (LINE SEPARATOR), which stands for a line break inside a paragraph (2.6) — a reader treats a literal U+2028 in a text line as a line break, and a writer MUST write a line break with a trailing backslash (2.5.2), never as a literal U+2028.

### 2.2 Line endings

A line ending is CR LF, LF or CR. **All three are the same.** A file may
even mix them. A line ending never means anything beyond "this line ends":
in particular a bare LF is not a soft line break.

A writer uses one line ending throughout: the file's own when it edits an
existing file, and the platform's when it creates a new one. The last line
of a file may or may not have a line ending.

### 2.3 Kinds of line

Every line is one of three kinds:

- A **directive line** begins with a period that is not followed by another
  period. A line that is just one period is a directive line.
- A **data line** is a line inside a data block, between the directive that opens the block and its `.end` line (section 3.5). In this version only `.image` opens a data block.
- A **text line** is every other line, empty lines and lines that begin
  with two periods included.

### 2.4 Paragraphs

A **paragraph** is one text line, or several consecutive ones when every
line but the last ends with a continuation mark (section 2.5.2). A
directive line can therefore never fall in the middle of a paragraph.

- An empty text line is an empty paragraph. Blank lines are never ignored.
- A file that ends with a line ending has no extra empty paragraph after
  it.
- A document has at least one paragraph: an empty file is one empty
  paragraph.

```steam
.steamdoc v2.0
First paragraph.

Third paragraph, after an empty one.
```

This document has three paragraphs, and the second is empty. The
`.steamdoc` line is a directive, not a paragraph.

### 2.5 Escapes in text lines

Text lines have exactly two escapes.

#### 2.5.1 A line that begins with a period

A text line whose first character is a period is written with **one extra
period in front**. When reading, if a text line begins with two periods,
the first is removed. Only the start of a line is affected.

```steam
..5 of these were sold.
...and then a pause.
```

These are two paragraphs: `.5 of these were sold.` and `..and then a pause.`. A line that begins with a single period (not followed by a second period) is not text: it is a directive line (section 2.3).

#### 2.5.2 A line break inside a paragraph

A **backslash at the very end of a text line** means "the paragraph goes
on, with a line break here". The backslash is not part of the text; the
next line continues the same paragraph.

```steam
Dear customer,\
thank you for your order.
This is the next paragraph.
```

The first paragraph is `Dear customer,` + line break +
`thank you for your order.`. This is the visual line break that Shift+Enter
makes in a word processor, and the one Markdown writes as a backslash
before a line ending.

To end a paragraph with a real backslash the writer doubles it. The rule is
applied to the **run of backslashes at the end of the line**: if the run
has an odd number of backslashes, the last one is the continuation mark and
the others are pairs; every pair is one literal backslash. Backslashes
anywhere else in a line are ordinary text.

```steam
The folder is C:\Reports\\
Also C:\Reports\\\
and the paragraph goes on.
```

The first paragraph is `The folder is C:\Reports\` (a run of two is one
literal backslash). The second is `Also C:\Reports\`, a line break,
`and the paragraph goes on.` (a run of three is one literal backslash and a
continuation mark).

A line that continues a paragraph is a text line like any other: a period at its start is doubled (2.5.1), and a line that begins with a single period is not a continuation but a directive (section 6 says how a reader recovers). A paragraph that ends with a line break is written with an empty line after the one with the backslash. That empty line is the paragraph's last line, and adds nothing to its text. Because a trailing line ending at the end of a file adds no empty paragraph (2.4), a writer whose last paragraph ends with a line break writes that empty line as well (two line endings at the end of the file, when lines end with one) rather than leaving the backslash on the file's final line (section 6).

```steam
Signed,\

The next paragraph.
```

These are two paragraphs: `Signed,` followed by a line break, and
`The next paragraph.`. The empty line belongs to the first paragraph; it is
not an empty paragraph of its own.

#### 2.5.3 Nothing else is escaped

Quotes, equals signs, angle brackets, tabs and every other character stand
for themselves in a text line. Leading and trailing spaces are part of the
text.

### 2.6 Decoded text and positions

The **decoded text** of a paragraph is what its text lines say after the escapes are undone: the leading period of each line that began with two is removed, each trailing run of backslashes is resolved (2.5.2), and the lines are joined with U+2028 (LINE SEPARATOR), which stands for the line break (a literal U+2028 in a text line is likewise a line break, 2.1).

A **position** is one Unicode code point of the decoded text. A character
outside the Basic Multilingual Plane counts as one position, not two. A
line break (U+2028) is one position, and so is an object, whose place is
held by one character (5.7). Positions are numbered from 0, and every `Offset` in this
specification is a position in the decoded text of the paragraph it applies
to. A range is an `Offset` and a `Length` (a number of positions).

```steam
.attribute Offset=6, Length=3, FontStyle=B
I ♥ 😀 you
```

The heart is one position and so is the emoji, so `you` starts at position
6 and the range covers `you`.

A writer SHOULD NOT start or end a range inside a sequence that belongs
together (a letter and its combining accent).

### 2.7 Getting the plain text

To get the plain text of a document: skip every directive line and every
data line; in each remaining text line remove the leading period of a `..`,
resolve the trailing backslashes, and join continued lines with a line
break; write one paragraph per line. The characters that hold objects'
places (5.7) may be dropped or kept, as suits.

---

## 3. Directives

A **directive** is a line that describes the text, a definition, or a
structure, rather than being text. Section 5 defines every directive; this
section defines how any directive is written and what its position means.

### 3.1 Syntax

A directive line has the form

```text
.Name parameters
```

- **Name.** A letter followed by letters and digits, directly after the
  period. Names are not case-sensitive: a reader accepts a name in any
  case, mixed in any way (`.StyleDef`, `.STYLEDEF` and `.styledef` are one
  directive). **The canonical form of every name is lower case**:
  a writer writes `.steamdoc`, `.styledef`, `.attribute`. The
  keys and the values are written as they are (`Name=`, `FontSize=`), and a
  line a writer keeps as it was read (an unknown directive, 3.4) keeps its
  case.
- **Separator.** One or more spaces or tabs between the name and the
  parameters. The original form, an equals sign (`.style=Heading 1`), is
  also accepted anywhere, with or without spaces around it. Writers use a
  single space. Before an inert text (below) the separator is exactly one
  space or tab, or an equals sign: any more spaces are part of the text
  (5.13).
- **Parameters.** A directive takes one *positional value*, an *inert
  text*, or a list of *keyed parameters*:
  - `.steamdoc`, `.style` and `.end` take one positional value: the rest of
    the line, commas and all (*Positional values*, below).
  - `.title`, `.author`, `.organization`, `.keywords`, `.language`, `.comment`, `.note` and `.value` take an inert text, the rest of the line as it stands (5.13, 5.22).
  - Every other directive takes keyed parameters, `Key=Value`, separated by
    commas. `.include` and `.styles` have one key, `Source`, which may be
    left out (5.18).
- **Keys.** A letter followed by letters, digits and underscores. Keys are
  not case-sensitive.

```steam
.style Heading 1
.attribute Offset=40, Length=11, FontStyle=B
.link Offset=8, Length=12, Target=https://example.com, Title=Example site
```

Spaces and tabs around a key, an equals sign, a comma or a value are
ignored, unless they are inside quotes. A directive is always a single
line.

#### Values and quotes

A value is **bare** or **quoted**.

- A **bare value** is everything up to the next comma or the end of the
  line, with the spaces at both ends removed. It may contain spaces, equals
  signs and quote characters, but it does not start with a quote character.
- A **quoted value** starts with `"` or `'` and ends at the next quote of
  the **same kind** that is not doubled. Two of the same quote in a row
  inside the value mean one quote. The *other* kind of quote needs no
  doubling. A quoted value may contain commas and leading or trailing
  spaces. Only spaces may follow the closing quote before the next comma or
  the end of the line.
- A quote character is special only at the start of a value.
  `Alt=Bob's logo` is a bare value with an apostrophe in it.
- A value has no other escapes: a backslash is an ordinary character and a
  value cannot contain a line ending.

A writer SHOULD write bare values, and quote only when it must: when the
value contains a comma, or starts or ends with a space or tab, or starts
with a quote character (or, for a positional value, with an equals sign:
*Positional values*, below). To quote, it uses `"`, unless the value contains
`"` and not `'`, in which case it uses `'`; a value that contains both
kinds doubles the quote it wraps in.

```steam
.object Offset=3, Type=Image, ID=logo, Alt=Bob's "best" logo
.object Offset=3, Type=Image, ID=logo, Alt='A "big" logo, in color'
.object Offset=3, Type=Image, ID=logo, Alt="It's a ""big"" logo, in color"
.link Offset=0, Length=5, Target="https://example.com/a,b", Title=Say hello
```

The first value is bare although it holds both kinds of quote, because a
quote is special only at the start of a value. The other three contain a
comma and so are quoted: the second wraps a value that holds double quotes
in single quotes, the third holds both kinds and so doubles the double
quote it wraps in, and the fourth is a URL with a comma in it.

#### Positional values

The value of `.steamdoc`, `.style` and `.end` is the rest of the line after
the separator. A reader reads it in two steps:

1. It removes the spaces and tabs at both ends.
2. If what is left begins with `"` or `'`, and the closing quote of the same
   kind (the first one that is not doubled) is its last character, it is a
   quoted value: the value is what stands between the quotes, with each
   doubled quote made one. Otherwise what is left is the value as it
   stands: commas, equals signs and quote characters are all part of it.

A comma never ends a positional value, so it needs no quotes to hold one.
A quote with no closing quote, or with anything after its closing quote, is
not a quote: it is part of the value, as in section 6.

A writer quotes a positional value by the same rule as any other value: when
it contains a comma, starts or ends with a space or tab, or starts with a
quote character. A reader does not need the quotes for a comma. A writer
writes them anyway, so that one rule decides when to quote every value. A
positional value that starts with an equals sign is quoted too: unquoted, a
reader would take the sign as part of the separator (above), so that
`.style =Draft` names the style `Draft`, and `.style "=Draft"` names
`=Draft`.

Each of these lines, read on its own:

```steam
.style Body, indented
.style "Body, indented"
.style Bob's style
.style 'Say "hi"'
.style "Say ""hi"""
.style " Indented "
.style =Draft
.style "=Draft"
.style "Draft" copy
.style "Unfinished
```

- The first two both name the style `Body, indented`. The second is how a
  writer writes it.
- The third is a bare value with an apostrophe in it: a quote character is
  special only at the start of a value.
- The fourth and fifth both name the style `Say "hi"`.
- The sixth keeps a space at each end of `Indented`, because quotes hold
  them.
- The seventh names the style `Draft`: its equals sign is part of the
  separator. The eighth names `=Draft`, and is how a writer writes it.
- The last two are not quoted values. One has text after its closing quote
  and the other has no closing quote, so each is taken as it stands, quote
  characters and all: `"Draft" copy` and `"Unfinished`.

#### The original quoted form

The original description wrote each parameter as one quoted string that holds the whole pair. A reader MUST accept it: a quoted string in the place of a parameter, with no key of its own, is read as `Key=Value`, split at its first equals sign, with spaces and tabs trimmed from both sides and the value taken as it stands without unquoting it a second time. (One with no equals sign in it is a value with no key, which only `.include` and `.styles` can use, 5.18.) A writer MUST NOT write it.

```steam
.attribute="Offset=40","Length=11","FontStyle=B"
.attribute Offset=40, Length=11, FontStyle=B
```

These two lines mean the same.

#### More rules

- If a key is given twice in one directive, the last one wins.
- Trailing commas and empty comma-separated slots in keyed parameters (such as `.attribute Offset=0, Length=5,` or `,,`) are ignored.
- A reader ignores a key it does not know (and SHOULD keep it, so that saving the file does not lose it).
- An unknown directive is kept (section 3.4). A known directive that is missing a required key (including one whose value is empty or white space only, such as `Name=`, `ID=`, `Target=`, `Source=`, or an empty `.style`), or has a value that does not fit its type, is dealt with as section 6 describes.
- A value with no key is the `Source` of `.include` and `.styles` (5.18). In any other directive a reader ignores it, and SHOULD keep it, as it does a key it does not know.

### 3.2 Types of value

- **Text**: any value.
- **Name**: text, compared case-insensitively (the same letters in any case
  are the same name). Used for the names of styles, pictures and anchors.
- **Integer**: whole decimal digits, optionally signed: `0`, `12`, `-3`.
- **Number**: an optionally signed integer, or one with a decimal point: `1.5`, `+1`, `-0.75`, `.5`, `1.`. The point is always `.`, whatever the reader's locale, and there are no thousands separators.
- **Boolean**: `True` or `False`, in any case.
- **Timestamp**: an ISO 8601 date and time, `2026-09-18T22:34:09Z`. A writer writes it in UTC, with a trailing `Z` and whole seconds; in that form it holds no comma or space, so it is never quoted. A reader also accepts a numeric offset (`2026-09-18T22:34:09+02:00`), fractional seconds, a space in place of the `T`, and a timestamp with no timezone offset (treated as UTC). Timestamps are compared as instants in UTC (5.2).
- **Length**: a number, optionally followed directly by a unit, without regard to case: `px` (a device-independent pixel, 1/96 inch), `pt` (1/72 inch), `in`, `cm` or `mm`. Without a unit the length is in `px`, except for the sizes of fonts, `FontSize`, `HeaderFontSize` and `FooterFontSize`, which are in `pt`.
- **Thickness**: one length (all four sides) or four lengths (left, top, right, bottom), separated by spaces: `4`, `0 4 0 4`.
- **Color**: one of the following, without regard to case:
  - `#RRGGBB` or `#AARRGGBB`, hexadecimal; the alpha is **first** (unlike CSS's `#RRGGBBAA`) and `FF` is opaque. Writers use this form.
  - `$00BBGGRR`, the Delphi/Pascal form used by files of version 1.0: a dollar sign and hexadecimal digits, of which the last six are blue, green and red; any digits before them are ignored.
  - Any of the 148 named colors of CSS Color Module Level 4 (`Red`, `Navy`, `Yellow`, `Fuchsia`, `Aqua`, `RebeccaPurple`, and both `Gray` and `Grey` spellings), or `Transparent`.
  - `WindowText` and `Window`, from the original files: the application's default text color and default background.
- **List**: values separated by spaces (`Left Right Right`).
- **Enumeration**: one of a fixed set of words, in any case.

A value that does not fit its type is ignored as if the key were missing.

```steam
.paragraph Margin=0.5in 6pt 0 6pt, FirstLineIndent=-18, LineSpacing=2.5
.attribute Offset=0, Length=3, FontSize=14, FontColor=$000000FF
.attribute Offset=5, Length=4, FontColor=#800000FF, Italic=true
.attribute Offset=14, Length=4, BackColor=Yellow, FontSize=big
Red, blue and gold.
```

The left margin is half an inch (48 px), the top and bottom margins 6 points
(8 px) and the right one 0; the first line hangs 18 px to the left of the
others, and 2.5 px of extra space falls below every line. `Red` is 14
points, with no unit because `FontSize` is in points, and red, because the
Delphi form puts blue first and red last. `#800000FF` is a blue at half
opacity, because the alpha comes first, and `true` is a boolean in any case.
`FontSize=big` does not fit its type, so `gold` keeps the size of its
paragraph, and has only its yellow shading.

**`Inherit`.** In a style definition (`.styledef`, 5.10, and `.charstyledef`,
5.11), any key of a text or paragraph property (4.1, 4.2) may have the value
`Inherit`, in any case, whatever its type: the style does not set that
property. That is what leaving the key out says, except for a style the
application has too, whose definition in a file is laid over the
application's (5.10): there, a key left out is the application's, and
`Inherit` says the style takes the property from the style it is based on
instead. `FontStyle` has no `Inherit`: `Bold=Inherit`, `Italic=Inherit` and
so on say it of each. Elsewhere `Inherit` does not fit, and is ignored.

### 3.3 What a directive applies to

Directives come in six kinds.

- **Document directives**, `.steamdoc`, `.producer`, `.title`, `.author`, `.organization`, `.keywords`, `.language` and `.comment`, describe **the file itself**: the version of STEAM it is written in, the programs that wrote it, and what the document says about itself. They do not attach to a paragraph. `.steamdoc` must be the first line of the file (5.1); a writer writes the others after it, and a reader accepts them anywhere between paragraphs (5.2, 5.13). `.language` is one of them only in the file's header, where it is the document's language. After a paragraph it sets the language of the paragraphs after it, until the next `.language`, as `.style` sets their style (5.13). **`.note`** is an in-place file comment (5.13): unlike `.comment`, it is kept where it stands relative to paragraphs rather than moved to the header, and does not attach to a paragraph.
- **Paragraph directives**, `.style`, `.paragraph`, `.attribute`, `.link`, `.object`, `.horizontalrule`, `.pagebreak`, `.input`, `.footnote`, `.border` and `.anchor`, describe **the next paragraph**: the first paragraph that starts after them. Any number of them, in any order, may precede a paragraph. The order matters only where two of them say the same thing: ranges that overlap, and a repeated `.style`, `.paragraph` or `.border` (below, 5.15). A `.style` goes on, too: the paragraphs after its own that have none have its style, until the next `.style` (5.3), whatever the style's `Next` says. The `.value` lines directly after an `.input` of kind `TextArea` are part of it, not directives of their own (5.22).
- **`.table`** describes **the next several cells**: Columns × Rows of them, each the next paragraph or, in its place, a table of its own (5.9). **`.cell`** describes the next cell of a table (merged spans, vertical alignment, and cell background shading, 5.9).
- **Definitions**, `.image`, `.footnotedef`, `.styledef`, `.charstyledef`, `.tablestyledef`, `.documentstyle` and `.pagestyle`, describe **the document**. They do not attach to a paragraph, they may appear anywhere between paragraphs (even after the place that uses them, and even between a paragraph directive and its paragraph, except between an `.input` of kind `TextArea` and its `.value` lines, 5.22; `.footnotedef` may not stand inside a table, 5.24), and they do not change which paragraph the pending directives belong to.
- **Includes**, `.include` and `.styles`, stand for **the entries of
  another file**, which are read in their place (5.18): all but those that
  describe that file for `.include`, and only its definitions for `.styles`
  (5.19).
- **`.tableofcontents`** stands for **paragraphs made of the document's
  headings**, between the paragraphs it stands between (5.23).

```steam
.style Heading 1
.styledef Name=Heading 1, FontSize=20, FontStyle=B
Quarterly report
.style *
An ordinary paragraph.
```

The first `.style` belongs to `Quarterly report`, whatever stands between
them, and the second to the paragraph after it.

**Overlapping ranges.** `.attribute` ranges may overlap, and so may `.link`
ranges. Where two set the same property at the same position, the one that
comes **later in the file** wins, property by property.

```steam
.attribute Offset=0, Length=15, FontColor=Red
.attribute Offset=10, Length=9, FontColor=Blue, FontStyle=B
The quick brown fox jumps.
```

`The quick ` (positions 0 to 9) is red, and `brown fox` (10 to 18) is blue
and bold. On `brown` both ranges set the color, and the later one wins.

**`.style` more than once** before a paragraph: the last wins.
**`.paragraph` more than once**: they combine, and the later wins where
they set the same property.

**Directives with no paragraph.** Paragraph directives at the very end of a file, with no paragraph after them, apply to a final empty paragraph. Trailing definitions, document directives (including a mid-document `.language`), `.note` lines (5.13), and unknown directives (3.4) at the end of a file do not create a final empty paragraph. At the end of a file that `.include` reads, pending paragraph directives describe the next paragraph after the `.include`, as though they stood in its place (5.18).

### 3.4 Unknown directives

A directive is **known** if this specification defines it. A reader MUST
NOT reject a file because it holds directives it does not know, and MUST
keep them, **and their position in the file relative to the paragraphs and
to each other**, so that saving the file does not lose them. How it keeps
them is up to the implementation; it need not understand them but MUST preserve
their exact text. If the paragraph an unknown directive precedes is
deleted, the directive SHOULD stay where it was, in front of the paragraph
that now follows.

```steam
.Reviewed By Ann on 2026-09-01
.style Heading 1
Introduction
```

A future directive that carries lines of data MUST begin every one of them
with a single period, as `.image` does (3.5), and never with two. Then an
older reader sees those lines as (unknown) directive lines and keeps them,
rather than mistaking them for paragraphs.

### 3.5 Blocks

A **block** is a directive that is followed by body lines and then `.end`. In this version there are two kinds of block: `.image` (a **data block**, 5.8) and `.footnotedef` (a **content block**, 5.24).

- The block starts at its opening directive line and ends at `.end` naming the block (`.end Image` for `.image`, `.end Footnote` for `.footnotedef`, compared without regard to case).
- Inside a **data block** (`.image`), every line between the opening directive and `.end` is a **data line**. A data line starts with a single period, never with two (3.4), followed by the data. A reader MUST NOT read a data line as a directive.
- Inside a **content block** (`.footnotedef`), the lines between the opening directive and `.end Footnote` are ordinary STEAM directives and text lines (5.24), so note bodies can hold rich formatting and multiple paragraphs and plain-text extraction (2.7) keeps their text.
- A `.end` that closes nothing is an unknown directive.

---

## 4. Properties

Formatting is described with named **properties**. The same names are used
by every directive that formats something, so that a style is a named
bundle of the properties that direct formatting uses.

**How keys are named.** The keys of every directive follow a few rules, so
that one can be guessed from another:

- **Aligning is `Align`**: a paragraph's `Align`, the place of a table and
  of the text in a wider space (`.table` and `.documentstyle` `Align`),
  `HeaderAlign` and `FooterAlign`, and an object's `VerticalAlign`.
- **`Width` and `Height` are the size of a box** (a picture, a check box, a field, a table, the text), and **a line has a `Thickness`**: a rule's `Thickness`, a border's `BorderThickness`, and the lines of a table's grid, `ColumnLineThickness`, `RowLineThickness` and `HeaderRowLineThickness`.
- **`ColumnAlign` and `ColumnWidth` are lists** that give each column of a
  table, from the left, the `Align` or the `Width` they are named after
  (5.9). (A table style's `ColumnLineThickness` is not a list: it is the
  thickness of every line between two columns.)
- **The keys of `.border` are the paragraph's `Border` properties** without
  the word `Border`: `Thickness`, `Color` and `Style` (5.15).
- **A key that applies a style** ends in `Style` after the kind of style it
  names: `CharStyle`, `TableStyle`, `CellStyle`, `HeaderCellStyle`. (A
  style's `BasedOn` and `Next` name other styles, but apply none.
  `FontStyle`, `BorderStyle` and a border's `Style` say how text or a line
  looks; they name no style.)
- **Every size is a length** (3.2), with the unit it is in when it has
  none: points for the size of a font, pixels for the rest.

### 4.1 Text properties

These describe how characters look. They are the keys of `.attribute` and
`.charstyledef`, and are also accepted by `.styledef` and `.paragraph`,
where they describe the paragraph's text.

- `FontName` (text): the font family, such as `Arial Black`.
- `FontSize` (length, greater than `0`; the default unit is points).
- `FontStyle`: letters, in any order and any case: `B` bold, `I` italic, `U` underline, `S` strikethrough; or the word `None` (in any case). Letters only switch their properties **on** and leave the other properties unset (the same as omitting them): `FontStyle=BU` sets bold and underline to `True` and leaves italic and strikethrough unset. An empty value (`FontStyle=`) leaves all four unset — the same as omitting `FontStyle` altogether (so in a style definition laid over an application's style, 5.10 and 5.11, the application's values stay unless `Bold=Inherit`, `Italic=Inherit`, `Underline=Inherit` or `Strikethrough=Inherit` are written explicitly, 3.2); `FontStyle=None` sets all four to `False`. Any other value (such as one with unknown letters) does not fit its type and is ignored (3.2). (In `.pagestyle`, `HeaderFontStyle` and `FooterFontStyle` work differently: 5.21.)
- `Bold`, `Italic`, `Underline`, `Strikethrough` (booleans): the same four things, written out, so that each can be set to `True` or `False` (or `Inherit` in a style definition, 3.2) independently. If `FontStyle` and one of these keys disagree (for example `FontStyle=None, Bold=True`, or `FontStyle=B, Bold=False`), the explicit key wins.
- `FontColor` (color): the text color.
- `BackColor` (color): the shading behind the text of a range. In
  `.styledef` and `.paragraph` it means something else: the band behind the
  **whole paragraph**, edge to edge.
- `UnderlineColor` (color): the color of the underline; by default the
  text color.
- `SmallCaps`, `AllCaps` (booleans): letters drawn as small or ordinary capitals. The text itself is not changed. If both are `True`, `AllCaps` wins.
- `Hidden` (boolean): the text takes no space. In `.styledef` and
  `.paragraph` it hides the whole paragraph.
- `Script` (`Normal`, `Subscript` or `Superscript`): the text drawn
  smaller, and lowered below the baseline or raised above it (H₂O, x²).
  `Normal` switches off a script a style gives. It is a property of text
  within a paragraph: only `.attribute` and `.charstyledef` have it, and a
  reader ignores it in `.styledef` and `.paragraph`.
- `Language` (text): the language the text is in, as a
  language tag (BCP 47: `en-US`, `fr-FR`, `sr-Latn-RS`), for checking its
  spelling. Text is in the language of its range (`.attribute`, or its
  character style), else in its paragraph's (`.paragraph`, or its style),
  else in the language in effect (`.language`, 5.13): the document's,
  unless a `.language` between paragraphs, or an included file (5.18), has
  changed it. `Inherit` outside a style definition is no language, and is
  ignored.
- `FontCharset` (integer): from the original files, where it tells the code
  page of a run of text. Text is Unicode now, so a reader ignores it and a
  writer does not write it.
- `CharStyle` (name): the character style to apply. Only `.attribute` has
  it.

```steam
.attribute Offset=10, Length=1, Script=Subscript
.attribute Offset=29, Length=1, Script=Superscript
.attribute Offset=36, Length=7, Language=fr-FR, Italic=True
.attribute Offset=47, Length=6, Underline=True, UnderlineColor=Red
Water is H2O, the area is 3 m2, and déjà vu is French.
```

The `2` of `H2O` is lowered and the `2` of `m2` raised, both drawn smaller.
`déjà vu` is italic and in French, so a spelling checker checks it as
French. `French` has a red underline, under text of the paragraph's own
color.

### 4.2 Paragraph properties

These describe the paragraph as a box. They are the keys of `.styledef` and
`.paragraph`. A paragraph is a box, as in CSS: outermost is the margin,
then the border, then the padding, then the text.

- `Align` (enumeration): `Left`, `Center`, `Right` or `Justify`.
- `Direction` (enumeration): `LTR` (left-to-right, the default), `RTL` (right-to-left, for scripts such as Arabic, Hebrew and Persian), or `Auto` (determined from the first strong directional character of the paragraph, as in the Unicode Bidirectional Algorithm). An application that does not lay out right-to-left text keeps the key and ignores its effect.
- `Margin` (thickness, each side `0` or greater): the empty space outside the border. The left and right margins are what a word processor calls the indents; the top and bottom margins are the space before and after.
- `Padding` (thickness, each side `0` or greater): the space between the border and the text.
- `BorderThickness` (thickness, each side `0` or greater), `BorderColor` (color) and `BorderStyle` (enumeration: `Solid`, `Dashed`, `Dotted` or `Double`): the border. Its thickness may differ from side to side, but it has one color and one style all around. It takes its space whatever its color or style. Where nothing sets a color, it is the color of the text (5.15); where nothing sets a style, it is `Solid`, and an application that cannot draw a style draws it solid.
- `FirstLineIndent` (length): how far the first line starts to the right of the others; negative makes a hanging indent.
- `LineSpacing` (length, or a positive number followed directly by `%`): as a length, extra space below every line in addition to the font's own line height (negative pulls lines closer together); as a percentage (greater than `0%`), a multiple of the font's own line height after `TextHeight` (below) is applied to the paragraph's `FontSize` (`100%` is single spacing, `150%` is 1.5×, `200%` is double spacing; `0%` or negative percentages are ignored).
- `TextHeight` (number, greater than `0`): a uniform multiplier on the paragraph's own `FontSize` (`FontSize × TextHeight`); `1` is the size the style says. It does not multiply an explicit `FontSize` set by `.attribute` on a range inside the paragraph.
- `CollapseMargins` (boolean): when the next paragraph has the same style,
  there is no space between the two: neither the bottom margin of the one
  nor the top margin of the other. It wins over `ReduceMargins`.
- `ReduceMargins` (boolean): when the next paragraph has the same style,
  the space between the two is the larger of the two margins rather than
  their sum.
- `CollapsePadding` (boolean): when the paragraph before or after has the
  same style, the padding on that side is left out, so that a run of
  paragraphs in the style (lines of code, say) is one padded box: padded
  above its first paragraph and below its last, and not between two of
  them. Borders and margins are not affected.
- `OutlineLevel` (integer, `0` to `6`): `0` for body text, and `1` to `6` for the six levels of heading, `1` the top. A paragraph other than a table's cell (5.9) whose outline level is `1` or more is a **heading**, whether its style gives it the level or its own `.paragraph` does (4.3): a `.paragraph OutlineLevel=0` makes a paragraph in a heading's style body text. Headings are what a link can find by name (5.6) and what a table of contents lists (5.23). A level above `6` is read as `6`, so that a deeper heading from another format stays a heading; a writer writes no level above `6`. A negative level is ignored (as though the key were left out).
- `OmitFromTOC` (boolean; default `False`): when `True` on a heading, omits it from every `.tableofcontents` (5.23) while keeping its outline level, its appearance, and its heading name for `#heading-name` links (5.6).
- `ListKind` (enumeration): `None`, `Bullet` or `Number`. A paragraph of `Bullet` is marked with its `Bullet`, left of its first line; one of `Number` with its number formatted per `ListFormat` and a period (`1.`, `2.` ..., `a.`, `i.` ...). The marker is not text of the paragraph, and takes no room of its own: the style's left margin leaves room for it. A reader tracks an active counter and owning style for each `ListLevel` (`0` to `8`) independently: a `Number` paragraph at level `L` sets level `L`'s counter to `ListStart` if given, otherwise increments level `L`'s active counter when that level's owning style is the same as the paragraph's style or starts at `1`, records the paragraph's style as level `L`'s owning style, and clears all deeper levels (`> L`). A `Bullet` paragraph at level `L` clears levels `>= L` while keeping shallower counters (`< L`). A `None` paragraph with `ListLevel` greater than `0` is a continuation paragraph inside an item (keeping counters `< ListLevel` and clearing `>= ListLevel`); a `None` paragraph at level `0` clears all list counters. A top-level `.table` (5.9) or `.tableofcontents` (5.23) clears all document list counters (an author who wants numbering to continue after it uses `ListStart`), and each table cell scopes its own list counters independently (5.9).
- `ListStart` (integer, `1` or greater): sets the item number of this `Number` paragraph (for example `ListStart=5` numbers it `5.`, and the next item at the same level becomes `6.`). Values less than `1` are ignored.
- `ListLevel` (integer, `0` to `8`; default `0`): the nesting depth of a list item (or continuation paragraph), `0` being the outermost level. Values outside `0` to `8` are ignored.
- `ListFormat` (enumeration: `Decimal`, `LowerAlpha`, `UpperAlpha`, `LowerRoman` or `UpperRoman`; default `Decimal`): how a `Number` paragraph's counter is formatted (`1.`, `a.`, `A.`, `i.`, `I.`). Alphabetic formats continue past 26 as `aa`, `ab`, and so on; Roman numerals above 3999 fall back to decimal.
- `Bullet` (text): what a `Bullet` paragraph is marked with, one to four Unicode code points (2.6; a longer value, or an empty one, is ignored); by default a black disc of a middle size, `●` (U+25CF).
- `KeepWithNext`, `PageBreakBefore`, `KeepLinesTogether` (booleans):
  pagination.
- `Hidden`, and `BackColor` with the meaning given in 4.1.

An application that does not support a property keeps it in the file and
ignores its effect.

```steam
.styledef Name=List Bullet, Margin=24 4 0 4, CollapseMargins=True, ListKind=Bullet
.styledef Name=List Number, BasedOn=List Bullet, ListKind=Number
.styledef Name=Code, FontName=Consolas, BackColor=#F3F4F6, Padding=8 6 8 6, CollapsePadding=True
.style List Bullet
Apples
Pears
.style List Number
Wash the fruit.
Cut it.
.style Code
for fruit in basket:
    cut(fruit)
```

`Apples` and `Pears` are marked `●`, in the 24 pixels of their left margin. `Wash the fruit.` is numbered `1.` and `Cut it.` `2.` at level `0`; a `ListKind=None` paragraph at level `0` (such as `Code` below) clears the list counters, whereas a nested sub-list (`ListLevel` greater than `0`) or a continuation paragraph (`ListKind=None` with `ListLevel` greater than `0`) keeps the outer counter active. The items of each list stand close together, with 4 pixels above and below the list as a whole (`CollapseMargins`). The two lines of code are two paragraphs in one shaded box, padded only around the pair (`CollapsePadding`); the second keeps its leading spaces (2.5.3).

```steam
.style List Number
.paragraph ListStart=3
Wash the fruit.
.style List Bullet
.paragraph ListLevel=1
Use cold water.
.style List Number
Cut it.
```

Here `Wash the fruit.` is numbered `3.` (`ListStart=3`), `Use cold water.` is a nested bullet at level `1` (which leaves level `0`'s counter active), and `Cut it.` continues level `0` as `4.`.

### 4.3 How properties combine

What a stretch of text finally looks like is decided in layers, from the
least to the most specific; a later layer overrides an earlier one property
by property:

1. the application's defaults;
2. the paragraph's style and the styles it is based on, oldest first (5.10); for a table cell, a column's `ColumnAlign` other than `None` overrides the style's `Align` (5.9);
3. the paragraph's `.paragraph` directives (including an explicit `Align`, which overrides a table's `ColumnAlign`), with any `.border` directives laid over the paragraph's border (5.15);
4. for a stretch of text that is a link, the character style named
   `Hyperlink` (5.6);
5. the range's character style, `CharStyle`, and the styles it is based on;
6. the range's own direct properties, `.attribute` by `.attribute` in file
   order.

A property that no layer sets is the application's default. A style leaves
out a key to inherit it (or, where it is laid over the application's style
of its name, writes `Inherit`, 5.10); nothing is written just to spell a
default.

```steam
.styledef Name=Note, FontColor=Gray, FontStyle=I
.charstyledef Name=Hyperlink, FontColor=Blue, FontStyle=U
.charstyledef Name=Key, FontStyle=B, Italic=False
.style Note
.paragraph FontColor=Black
.link Offset=4, Length=5, Target=#setup
.attribute Offset=4, Length=5, CharStyle=Key
.attribute Offset=4, Length=1, FontColor=Red
See Setup first.
```

- `See ` and ` first.` are italic (layer 2, the style `Note`) and black
  (layer 3, the `.paragraph`, over the style's gray).
- `etup` is blue and underlined (layer 4, the link's `Hyperlink`, over the
  black), and bold and upright (layer 5, the character style `Key`, over
  the style's italic).
- `S` is all that `etup` is, but red (layer 6, the range's own color, over
  the link's blue).

---

## 5. Directive reference

### 5.1 `.steamdoc`

Declares the version of STEAM that the file is written in. It is the first
line of the file's **header**: the lines that describe the file, which a
writer writes before anything else, `.steamdoc` first, then the lines of
5.13, then the `.producer` entries (5.2).

```text
.steamdoc version
```

- **version** (positional): `v`, then the major and the minor number of the
  version of this specification, separated by a period: `v2.0`. A reader
  also accepts the `v` in either case, or left out.

There can be **only one** `.steamdoc` in a file, and it **must be the first
line of the file** (after the byte order mark, if there is one): no blank
line, comment or other directive comes before it. A canonical STEAM file
starts with it, and a writer always writes it. If it is missing, the reader
simply accepts the file.

```steam
.steamdoc v2.0
.producer Name=Acme Writer, Version=1.0, Time=2026-09-18T22:34:09Z
.style Heading 1
A canonical file starts like this.
```

**Versions.** The major number changes when the format changes in a way
that an older reader cannot cope with; the minor number changes when the
format only gains directives and keys, which an older reader keeps as
unknown (3.4). Version 1.0 is the original design, which had no
`.steamdoc`; this specification is version 2.0.

- A writer writes the version of this specification that it implements:
  `.steamdoc v2.0`.
- A reader accepts every file. A file with no `.steamdoc`, or with a lower major number, is read by the rules of this specification, which read the files of version 1.0 (section 8). A file with the same major number and a higher minor number is read as it is: what the reader does not know, it keeps. A file with a **higher major number** — or one that includes a file with a higher major number (5.18) — is read as well as it can be, and the reader SHOULD warn the user, before saving it, that parts of it may be lost or misread.
- A writer that saves a file which declares the same major number and a
  higher minor number, and that keeps directives it does not understand,
  keeps the higher version in `.steamdoc`.

### 5.2 `.producer`

Records which program wrote the file, and when. A file may carry several:
each program that has written it leaves one.

```text
.producer Name=text, Version=text, Time=timestamp
```

- **Name** (text, required): the program's name, with its maker:
  `Acme Writer`. It identifies the producer: entries with the same
  name (compared without regard to case) are the same producer.
- **Version** (text, required): the program's version, such as `1.0`. It
  is kept apart from the name so that a new version of a program updates
  its own entry instead of adding another.
- **Time** (timestamp, required): when the producer last wrote the file, in
  UTC (3.2).

Further keys are allowed, and are kept.

**Who updates what.** When a program writes a file with changes of its own,
it:

1. removes its own `.producer` entries (every one that has its Name);
2. writes a new entry for itself, with its current Version and the current
   time, as the **first** `.producer`;
3. writes the entries of the other producers after it, unchanged, in **descending order of Time** (compared as instants in UTC, 3.2): the latest first. Entries with the same Time keep their order. An entry with no readable Time comes last, and keeps its place among such entries.

So the first `.producer` of a file always belongs to the program that wrote
it last, and the entries after it run backwards through the file's history.
A program never changes another producer's entry, and keeps the keys of it
that it does not know. A program that saves a file without having changed
it SHOULD leave the file exactly as it was, and so leaves the producers
alone.

The entries follow `.steamdoc`, and the document's `.title`, `.author`,
`.organization`, `.keywords`, `.language` and `.comment` lines if it has any
(5.13). A reader accepts them anywhere between paragraphs (like a
definition, they belong to the document, not to a paragraph), and a writer
that updates them gathers them there.

```steam
.steamdoc v2.0
.producer Name=Acme Writer, Version=1.0, Time=2026-09-18T22:34:09Z
.producer Name=Example Converter, Version=0.9, Time=2026-09-01T08:00:00Z
```

When Example Converter next writes the file, it puts itself first, and the
other entry follows:

```steam
.steamdoc v2.0
.producer Name=Example Converter, Version=0.9, Time=2026-09-20T10:00:00Z
.producer Name=Acme Writer, Version=1.0, Time=2026-09-18T22:34:09Z
```

### 5.3 `.style`

Sets the paragraph style of the next paragraph, and of the paragraphs
after it, until the next `.style`: **the style stays in effect**. A style's
`Next` (5.10) does not change this. `Next` tells an editor which style to
give the paragraph that Enter makes; it says nothing about the paragraphs
already in a file.

```text
.style name
```

- **name** (positional; a paragraph style name). The style, defined by
  `.styledef` (5.10) or by the application. Names are compared without
  regard to case. `*` is the document's default style, whatever the
  application calls it (5.10).

A paragraph with no `.style` has the style in effect: the style of the last
paragraph before it, outside a table, or the document's default style
(5.10) before the first. A reader keeps the style in effect as it goes, and
a writer writes `.style` only where the style changes: not again for a
paragraph whose style is the one in effect, and `.style *` where a
paragraph goes back to the default style (5.10). If the name is not defined
by the file or the application, the paragraph looks like the default style
and a reader SHOULD keep the name. A table's cells have styles of their own
and do not change the style in effect (5.9). What an `.include` brings is
read in its place (5.18), so the style in effect goes into it and comes out
of it as it would through the same lines.

```steam
.style Heading 1
Quarterly report
.style=Normal
This is the original form, and so is the next.
.style="Heading 2"
Second level
```

A style name needs no quotes for a comma in it: `.style Body, indented`
names the style `Body, indented`. A writer quotes it all the same,
`.style "Body, indented"`, by the rule for every value (3.1).

```steam
.styledef Name=Heading 1, Next=*, FontSize=20, OutlineLevel=1
.styledef Name=Code, FontName=Consolas
.style Heading 1
Introduction
.style *
This paragraph has the default style.
So has this one: the style in effect goes on.
.style Code
x = 1
y = 2
.style *
Back to the default style.
```

`Introduction` is the only paragraph in `Heading 1`. The `.style *` after
it is needed: `Next=*` makes an editor start a paragraph in the default
style when Enter is pressed at the end of the heading, but in the file the
heading's style would go on to the paragraphs after it. The two paragraphs
after `.style *` have the default style, the second because the style in
effect goes on, and both lines of code are in `Code`. This is how a writer
writes these paragraphs: a `.style` only where the style changes.

```steam
.styledef Name=Style1, Next=Style2
.style Style1
This paragraph is in Style1.
This one is in Style1 too: no .style stands between them.
```

`Style1` names `Style2` as its `Next`, and the second paragraph is still in
`Style1`. Had the user pressed Enter at the end of the first paragraph in
an editor, the new paragraph would have been in `Style2`, and a writer
would have written `.style Style2` before it.

### 5.4 `.paragraph`

Direct formatting for the next paragraph: what a style would say, for this
paragraph only. It overrides the paragraph's style (4.3), which is what the
original description meant by "other formatting directives override the
style defaults".

```text
.paragraph key=value, key=value, ...
```

Keys: any paragraph property (4.2) and any text property (4.1) except
`CharStyle` and `Script`. All are optional; the ones left out come from the
style.

```steam
.paragraph Align=Center, Margin=24 0 0 0, BackColor=#FFF8E1
This paragraph is centered, has a 24-pixel left margin, and a pale band behind it.
```

### 5.5 `.attribute`

Direct character formatting for a range of the next paragraph.

```text
.attribute Offset=n, Length=n, key=value, ...
```

- **Offset** (integer, required): the position of the first character of
  the range (2.6).
- **Length** (integer, required): the number of positions. `0` has no
  effect.
- Any text property (4.1). `CharStyle` names a character style (5.11) for
  the range; the other keys are direct formatting on top of it.

A range that reaches past the end of the paragraph is cut off there. A
paragraph can have any number of `.attribute` directives; where they
overlap see 3.3. A range may include objects and line breaks, which count
as positions like any other.

```steam
.attribute Offset=0, Length=4, Bold=False
.attribute Offset=9, Length=7, FontStyle=B, FontColor=Navy
.attribute Offset=17, Length=8, CharStyle=Emphasis
Read the company handbook before you start.
```

`Read` is not bold even in a bold style, `company` is bold and navy, and
`handbook` is in the character style `Emphasis`.

### 5.6 `.link`

Makes a range of the next paragraph a hyperlink.

```text
.link Offset=n, Length=n, Target=text, Title=text
```

- **Offset**, **Length** (integers, required): the range, as in 5.5.
- **Target** (text, required): what the link points at: a URL, a file
  path, an identifier. The format does not interpret it, and the
  application decides what activating the link means, with these
  exceptions. A target that starts with `#` names a place in the same
  document: the anchor of that name (5.16) if the document has one, or else
  the heading of that name (*Heading names*, below). A file path that is
  not absolute is taken from the folder of the file the link stands in
  (*Relative paths*, 5.18), and `file.steam#name` is the place `name` of
  that file, found the same way.
- **Title** (text, optional): a description, such as a tooltip.

A link is independent of formatting: bold or colored text inside it,
however many `.attribute` ranges that takes, is still one link. It never
crosses a paragraph break, but it may span a line break inside a paragraph.
Two links whose ranges touch and whose Target and Title are equal are one
link. Where `.link` ranges overlap, the later one wins (3.3).

How a link looks is not in the link. Linked text is drawn in the character
style named `Hyperlink` (4.3, layer 4), which the file can define (5.11) or
the application supplies.

```steam
.link Offset=8, Length=12, Target=https://example.com, Title=Example
See the example site.
```

A picture can be a link, because an object is one position like any
character (5.7). (The text line is the object's placeholder, a period,
doubled because the line begins with one: 2.5.1.)

```steam
.object Offset=0, Type=Image, ID=logo
.link Offset=0, Length=1, Target=https://example.com, Title=Example
..
```

**Heading names.** A heading is a paragraph, other than a table's cell
(5.9), whose outline level is 1 or more, from its style or its own
`.paragraph` (`OutlineLevel`, 4.2). Every heading has a name made from its
text, so that a link can go to it without an anchor, unless the name comes
out empty (below). A reader makes the name from the heading's decoded text
(2.6), in four steps:

1. It leaves out the characters that hold objects' places (5.7), and removes the white space (Unicode `White_Space`) at both ends.
2. It turns every letter into lower case, by the default lower-case mapping of the Unicode Standard.
3. It leaves out every character that is not a letter (General Category `L`), a combining mark (`M`), a digit or other number (`N`), a connecting punctuation mark (`Pc`, such as `_`), a hyphen (`-`, U+002D), or white space (`White_Space`). Letters of every script are kept: `Déjà vu` gives `déjà-vu`.
4. It turns each white-space character that is left (a space, a tab, a line break) into a hyphen, one for one.

A reader names the headings in the document's order. A heading whose name an earlier heading already has gets `-1` added to it, or `-2`, `-3` and so on: the first number that gives a name no earlier heading has. Names are compared without regard to case, as anchors' are, and where an anchor and a heading have the same name, a link goes to the anchor. A heading whose `Hidden` property is `True` or whose `OmitFromTOC` property is `True` (4.2) still has its heading name, but is omitted from tables of contents (5.23).

A heading whose name comes out empty, such as `***`, `...` or `?!`, or a
heading of white space or objects only, has **no name**. No link goes to it
by name, and it does not count when the headings after it are named: two
such headings both have none, and neither is `-1`. A table of contents
lists it without a link (5.23).

```steam
.link Offset=8, Length=3, Target=#qa-whats-new
.link Offset=21, Length=11, Target=#getting-started-1
See the Q&A, and the setup steps.
.style Heading 1
Getting Started
.style Heading 2
Q&A: what's new?
.style Heading 3
Getting started
```

The first heading is named `getting-started`. The second is named
`qa-whats-new`, because its ampersand, colon, apostrophe and question mark
are left out. The third would be `getting-started` too, which the first
already has, so it is named `getting-started-1`, and the second link goes to
it. A link to `#Getting-Started` goes to the first heading, because case
does not matter.

A heading's name changes when its text does, and a link to the old name
then goes nowhere. A link that has to survive edits to its heading goes to
an anchor instead (5.16).

### 5.7 `.object`

Places an object in the next paragraph.

```text
.object Offset=n, Type=name, ID=text, key=value, ...
```

An **object** is something in the middle of a line of text that is not
text: a picture, a mail-merge field. It occupies **exactly one position**
in the paragraph's decoded text, and the character at that position is its
**placeholder**. **A writer writes a period (`.`)** there: a character
anyone can type, so that an object can be placed, or put back, in a file
written by hand in a plain text editor. **A reader takes the character at
an `.object`'s Offset** as that object's placeholder, in the order section
6 gives; the character itself means nothing. Besides, **U+FFFC** (OBJECT REPLACEMENT
CHARACTER) and **ESC (U+001B)**, which the original files use, are
placeholders wherever they are, with a directive or without one. A writer
writes U+FFFC for an object it has no directive for (an object of unknown
type that it read), and never writes ESC. Because an object is a position
like any character, every range directive (a link, a style, a color)
covers it with no extra syntax, and it counts in every `Offset`.

- **Offset** (integer, required): the position of the placeholder.
- **Type** (name, required): the kind of object. `Image`, `CheckBox`, `HorizontalRule`, `PageBreak`, `Input` and `Footnote` are defined here (below). Any other type is defined by the application; a reader that does not know a type keeps the directive and its keys, and shows the object as a labeled placeholder.
- **ID** (text): for an image, the picture to show (5.8); for another type,
  whatever the application says.

Each `.object` names its own position. A U+FFFC or ESC that no directive
names is an object of unknown type. A directive whose Offset holds neither
a period nor U+FFFC nor ESC, or names a position another `.object` of the
paragraph has already named, is dealt with as section 6 says.

#### Type `Image`

A picture in the line, like a very large character.

- **ID** (name): a picture defined with `.image` (5.8), which may be placed any number of times. **Source** (text): the path of a picture file, for a *linked* picture. Give exactly one of them; if both are given, ID wins. If neither is given, or if the ID is undefined or the file is missing or not a picture, it is not an error: it is shown as a broken-image placeholder, labeled with `Alt` (6). A relative Source is relative to the folder of the file the `.object` stands in (*Relative paths*, 5.18), and `/` is the separator writers use (readers accept `\` too).
- **Width**, **Height** (lengths, greater than `0`): the size the picture is laid out at. By default it is the picture's own size, which a reader takes from the picture's header without decoding the picture. If only one is given, the other follows the picture's proportions.
- **Sizing** (enumeration): what happens when the line is narrower than the
  picture. `ScaleToFit` (the default) scales it down, keeping its
  proportions, and never scales it up. `Fixed` keeps the size whatever the
  line. `FillWidth` makes it as wide as the line, at the given height (a
  rule, a banner).
- **VerticalAlign** (enumeration): where the picture sits on its line
  relative to the text. `Baseline` (the default) puts its bottom edge on
  the baseline; `Middle` puts its middle at the middle of the lowercase
  letters; `Top` puts its top at the top of the text.
- **Alt** (text): the label shown when the picture is unavailable.
- **ToolTip** (text): shown when the pointer rests on the picture.

```steam
.object Offset=9, Type=Image, ID=logo, Width=160, Height=100, VerticalAlign=Middle, Alt=Company logo
Our logo:. is here.
.object Offset=9, Type=Image, Source=pics/logo.png, Alt=Company logo
Our logo:. again, from a file.
.object Offset=5, Type=TTextVariableRef, ID=MiddleInitial
Dear . Smith,
```

The third paragraph shows an object of the original description's kind,
whose type the application defines.

#### Type `CheckBox`

A check box in the line: a control that is either checked or not, such as
the one a task list item begins with.

- **Checked** (boolean, or `Unknown`; default `Unknown`): whether the box is
  checked. `Unknown` is neither checked nor unchecked: a box not answered
  yet, such as a form's box that no one has filled in (5.22). A key left
  out, or a value that is none of these, is `Unknown`. A writer always
  writes it, so that the state is plain to read.
- **Name** (text): what a form's box is called (5.22); a box without one is
  not a form's (a task list's, say).
- **Width**, **Height** (lengths, greater than `0`): the size the box is laid out at. By default it is the application's own check box.
- **VerticalAlign** (enumeration): as for an image, but `Middle` is the
  default, which sits the box in the middle of the lowercase letters.
- **ReadOnly** (boolean; default `False`): whether the check box is locked against user toggling (5.22). A writer leaves it out when `False`.
- **ToolTip** (text): shown when the pointer rests on the box.

The state belongs to the document: an application that lets the reader
click a box treats that as an edit of the document, and writes the new
state the next time it writes the file.

```steam
.object Offset=0, Type=CheckBox, Checked=True
.. Write the specification
.object Offset=0, Type=CheckBox, Checked=False
.. Read it again
```

A form's check box is the same object written as `.input Kind=CheckBox` (5.22). Its `Value` is the box's `Checked`, with the same default, `Unknown`. `.input Kind=CheckBox, Name=Agree, Value=True` and `.object Offset=0, Type=CheckBox, Name=Agree, Checked=True` are one box, checked; `.input Kind=CheckBox, Name=Agree` and `.object Offset=0, Type=CheckBox, Name=Agree` are one box, not answered yet. Either form may be written, and a writer writes a box in the form it was read in.

#### Type `HorizontalRule`

A line across the whole width of the line. `.horizontalrule` (5.17) is its shorthand,
which a writer writes, and says what its keys are.

#### Type `PageBreak`

A page break: what follows it starts a new page, where the document is laid out on pages.
`.pagebreak` (5.20) is its shorthand, which a writer writes.

#### Type `Input`

A form field: a box to type in, or a list to choose from, or a check box.
`.input` (5.22) is its shorthand, which a writer writes, and says what its
keys are.

#### Type `Footnote`

A footnote or endnote reference mark in the line. `.footnote` (5.24) is its shorthand, which a writer writes, and says what its keys are.

### 5.8 `.image` and `.end`

Defines a picture, with its data inside the file, so that the file is
self-contained. It is a block (3.5).

```text
.image ID=name, Type=name, Name=text
.<base64 data>
.<base64 data>
.end Image
```

- **ID** (name, required): what `.object` calls the picture. It is unique
  among the pictures of a file; if it appears twice, the first definition
  is used.
- **Type** (name): the format of the data: `png`, `jpeg`, `gif`, `bmp`, `tiff`, `webp` or `svg`. A reader SHOULD also accept `jpg` and `tif`, and SHOULD recognize the format from the data itself when Type is missing or wrong. A reader on a platform that cannot decode a format shows the picture as a labeled placeholder (6). For `svg`, readers MUST render in static, non-interactive mode with scripts and external resource loading disabled (section 7).
- **Name** (text): the picture's original file name. Informational.

The **data** is the picture file's bytes in base64 (the standard alphabet
of RFC 4648, `=` padding), on the lines between `.image` and `.end Image`.
**Every data line begins with a period**, followed by a piece of the base64
text. Because of the period, the rule for getting the plain text (2.7)
stays "skip the lines that start with a single period", and a data line can
never be taken for a paragraph. A writer breaks the data into lines of 76
characters (after the period); a reader accepts any line length and ignores
white space in the data. A picture with no data lines is empty and is shown
as a placeholder.

A definition may appear **anywhere** in the file, before or after the
paragraphs that use it, so that a writer can put all the bulky pictures at
the end and leave the text readable at the top. A reader resolves
references only after it has read the whole file.

The next example is a real 8 × 8 PNG:

```steam
.image ID=swatch, Type=png, Name=swatch.png
.iVBORw0KGgoAAAANSUhEUgAAAAgAAAAICAYAAADED76LAAAAAXNSR0IArs4c6QAAAARnQU1BAACx
.jwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAAXSURBVChTYzSY8OA/Ax7AhC6ADoaHAgC1cgKv
.1W0k7wAAAABJRU5ErkJggg==
.end Image
```

**`.end`** takes one positional value: the name of the block it closes. `.end Image` closes `.image`, and `.end Footnote` closes `.footnotedef` (5.24).

### 5.9 `.table` and `.cell`

Says that what follows is a table: its cells, each a paragraph or another table, and optional per-cell settings (merged spans, vertical alignment, and cell background shading) declared with `.cell`.

```text
.table Columns=n, Rows=n, HeaderRows=n, RepeatHeaderRows=True|False,
       TableStyle=name, HeaderCellStyle=name, CellStyle=name,
       ColumnAlign=list, ColumnWidth=list, Width=length|percentage,
       Align=Left|Center|Right
.cell ColSpan=n, RowSpan=n, VerticalAlign=Top|Middle|Bottom,
      BackColor=color
```

A table is a fixed grid in which **every cell is one paragraph, or one
table**. The next Columns × Rows cells after the directive are its cells,
in row order: the first row left to right, then the second, and so on. Each
cell is the next paragraph, or, where a `.table` stands in its place, that
whole table (*A table in a cell*, below).

- **Columns** (integer, at least 1, required) and **Rows** (integer, at
  least 1, required): the size of the grid.
- **HeaderRows** (integer, `0` to Rows; default `1`): how many rows, from the top, are header rows. A value less than `0` is clamped to `0`, and one greater than `Rows` to `Rows`.
- **RepeatHeaderRows** (boolean; default `True`): when a table spans more than one printed page and `HeaderRows` is greater than `0`, whether its header rows repeat at the top of each subsequent page. A writer leaves `RepeatHeaderRows` out when it is `True` (or when `HeaderRows` is `0`). When printing or paginating a table, an application SHOULD avoid splitting a single row across a page break unless that row is taller than the available page height.
- **TableStyle** (name): the table style (5.12). By default, the application's.
- **HeaderCellStyle**, **CellStyle** (names): the paragraph style of a cell in a header row, and in a body row, when the cell has no `.style` of its own. By default, the default style (5.10), which `*` names.
- **ColumnAlign** (list of `None`, `Left`, `Center`, `Right`, `Justify`): one per column, from the left. Entries beyond `Columns` are ignored, and an invalid entry is treated as `None`. A column aligned `None` (and a missing one) has no alignment of its own: the paragraphs in it keep their own `Align`. Any other alignment overrides the `Align` of the cells' paragraph styles, while an explicit `.paragraph Align=...` on a single cell wins over `ColumnAlign` (4.3).
- **ColumnWidth** (list of lengths, shares, or `auto`): one per column. Entries beyond `Columns` are ignored. A fixed width is a length of at least `1` px; a smaller or negative length, `0*`, a negative share, or any other invalid entry is treated as `auto`. A share is a positive number and `*` (`2*`, `1.5*`): the columns that are not fixed share the width the fixed ones leave in proportion to their shares; `auto` (and a missing entry) is one share, `1*`. So `2* 1* 1*` makes the first column as wide as the other two together. If the fixed column widths add up to more than the table's width, they shrink proportionally to fit.
- **Width** (a length, or a number followed directly by `%`): how wide the
  table is at most. A length is the most it takes (`Width=400`). A
  percentage, more than `0` and at most `100`, is the part it takes of the
  width it would otherwise have (`Width=50%`): the text's width less the
  table style's left and right margins (5.12). Either way the table is
  never wider than that width. Without it (the default), the table is as
  wide as that width, unless every column has a fixed width and they add
  up to less.
- **Align** (`Left`, `Center` or `Right`; default `Left`): where the
  table stands in that width when it is narrower, because of its Width or
  because its columns have fixed widths that add up to less. `Center` shares
  what is left over between its two sides.

```steam
.table Columns=3, Rows=3, HeaderRows=1, TableStyle=Plain, HeaderCellStyle=Table Header, CellStyle=*, ColumnAlign=Left Right Right, ColumnWidth=auto 80 80
Item
Qty
Price
Apples
3
1.20
Pears
2
0.95
```

- A cell that is a paragraph is an ordinary paragraph: it may have any paragraph directive (3.3) before it (`.style`, `.paragraph`, `.attribute`, `.link`, `.object`, `.border`, `.anchor`, `.horizontalrule`, `.pagebreak`, `.input`, `.footnote`) as well as `.language` and `.cell`. Paragraph directives standing directly before `.table` (or before a nested `.table`) belong to the first cell of that table (the next paragraph, 3.3); a `.style` there styles only that cell and does not change the style in effect after the table. By contrast, `.cell` before a top-level `.table` is outside any table and is ignored and kept as unknown (below), whereas `.cell` before a nested `.table` applies to the *outer* table's cell holding that nested table. A `.pagebreak` or `.paragraph PageBreakBefore=True` inside a table cell is ignored for pagination, though kept in the file (and `.pagebreak` still occupies its placeholder position in the cell). A cell is never a heading, whatever its outline level, in a table in a cell too: it has no name (5.6), and no table of contents lists it (5.23). Its `OutlineLevel` is kept, and written back, as any other property is, and it looks as its style says. An empty line is an empty cell. A line break inside a cell is written as it is in any paragraph (2.5.2). A cell holds one paragraph or one table, never more.
- **A table leaves the style and the language in effect (5.3, 5.13) as they were, and scopes list counters.** A cell with no `.style` has HeaderCellStyle or CellStyle, never the style in effect; a cell's `.style` is the cell's alone; and the paragraph after the table has the style it would have had without the table. Likewise, cells inherit the language in effect before the table unless overridden, a `.language` before a cell applies to that cell alone, and the paragraph after the table has the language in effect before the table. A top-level `.table` clears all outer numbered list counters (4.2), and each table cell has its own independent list-counter scope so a numbered list in one cell does not continue into another.
- Definitions, `.note` lines (5.13), and unknown directives (3.4) may stand between cells, as anywhere between paragraphs, without counting as cells or interrupting pending cell directives. A `.tableofcontents` may not (5.23).
- Raw text extraction (2.7) gives the cells that are paragraphs, one per line, those of a table in a cell included (emitting an empty line for every covered cell written as an empty line).
- Merged cells are written with `.cell` (*Merged cells*, below), while keeping all Columns × Rows cells in the grid so every reader counts the same number of cells.

```steam
.style Body
Before the table.
.table Columns=2, Rows=3, ColumnWidth=2* 1*, Width=50%, Align=Center
Task
Owner
.link Offset=0, Length=5, Target=plan.steam
Draft the plan
.attribute Offset=0, Length=3, FontStyle=B
Ann\
and Bob
.style Table Note
Review it

After the table.
```

The table takes half the width of the text, in the middle, and its first
column is twice as wide as its second. Its first row is its header
(`HeaderRows` is `1` by default). `Draft` is a link to another file in the
document's folder, `Ann` is bold, and the cell `Ann and Bob` has a line
break in it. `Review it` is in `Table Note`, the other cells in the
default style, and the last cell, an empty line, is empty. `After the
table.` is in `Body`, the style in effect before the table.

**Merged cells and cell formatting (`.cell`).** A cell may declare merged spans, vertical alignment, or cell background shading by placing `.cell` before the cell (or before the top-left **origin** cell of a merged region, whether that cell is a paragraph or a nested `.table`).

- **ColSpan** (integer, `1` or greater; default `1`): how many columns the cell spans, starting at its own column.
- **RowSpan** (integer, `1` or greater; default `1`): how many rows the cell spans, starting at its own row.
- **VerticalAlign** (`Top`, `Middle` or `Bottom`; default `Top`): where the cell's content (its paragraph or nested table) sits vertically inside the cell box.
- **BackColor** (color): background shading that fills the entire cell box up to its grid lines (including `CellPadding`), drawn above the table style's `StripeColor` (5.12) and beneath any paragraph `BackColor` of the cell. Left out or `Transparent`, no cell background of its own.

Values less than `1` or not integers for `ColSpan`/`RowSpan`, or values that do not fit `VerticalAlign` or `BackColor`, are ignored (3.2). A writer leaves out any key at its default (`ColSpan=1`, `RowSpan=1`, `VerticalAlign=Top`, or unset `BackColor`), and writes no `.cell` when all keys are at their defaults. If `.cell` appears more than once before one cell, they combine and the later wins for each key. Outside a table, or before a covered cell (below), `.cell` is ignored and kept as an unknown directive (3.4). At the very end of a file inside an incomplete table (6), a trailing `.cell` applies to the implicit empty cell at that slot if uncovered, or is ignored and kept as unknown if covered.

- **Fixed grid preserved.** Every cell covered (spanned over) by an origin cell still occupies its slot in the Columns × Rows sequence, so that every reader — including one that does not support merged cells — counts the exact same number of cells and finds the end of the table reliably. A writer writes each covered cell as an empty line with no directives. A reader skips covered cells during layout (ignoring any text or directives on a covered cell in a hand-edited file; a nested `.table` standing in a covered slot is still consumed as one cell so cell counting stays synchronized).
- **Bounds, header boundary, and overlaps.** A span is clamped to the table's grid: `col + ColSpan <= Columns` and `row + RowSpan <= Rows`. A span starting in a header row (`row < HeaderRows`) cannot cross into a body row: its `RowSpan` is clamped to `HeaderRows - row`, so header rows stay cleanly separated for repeating headers when printing. If a span would overlap a cell already covered by an earlier span, `ColSpan` is reduced first to stop before the first covered cell in that row, and then `RowSpan` is reduced to the consecutive rows where all columns `col` through `col + ColSpan - 1` are uncovered.
- **Layout and alignment.** A merged cell spans the combined widths of its columns (plus interior column grid lines, which are not drawn inside the span) and the combined heights of its rows (plus interior row grid lines, which are not drawn inside the span). `ColumnAlign` uses the origin cell's column, overridden by an explicit `.paragraph Align=...` on the cell (4.3).

```steam
.table Columns=3, Rows=3, HeaderRows=1, ColumnAlign=Left Right Right
Region
.cell ColSpan=2
.paragraph Align=Center
Sales

.cell RowSpan=2, VerticalAlign=Middle, BackColor=#EEF2FF
North
10
12

15
11
```

This 3 × 3 table still has 9 cells in row order. In row 0, `Sales` spans columns 1 and 2 (centered by its `.paragraph`), and cell (0, 2) is an empty covered line. In column 0, `North` spans rows 1 and 2 (vertically centered with a pale blue cell background), and cell (2, 0) is an empty covered line.

**A table in a cell.** A `.table` that stands where a cell is due starts a
table that is that cell, and its own cells come next. When they have all
been read, the table around it goes on with its next cell. Tables nest to
any depth this way. A table in a cell:

- is laid out in the cell's width, less the cell's padding, as a table is
  in the text's width: its `Width`, its `Align` and its table style's
  margins are taken within the cell;
- has its own header rows, styles and column alignments. The
  `HeaderCellStyle`, `CellStyle` and `ColumnAlign` of the table around
  it apply to that table's paragraphs only, not to the table in the cell or
  to its cells;
- leaves the style and language in effect as they were, as any table does.

```steam
.table Columns=2, Rows=2, ColumnWidth=1* 2*
Region
Sales by quarter
North
.table Columns=4, Rows=2, TableStyle=Plain, ColumnAlign=Right Right Right Right
Q1
Q2
Q3
Q4
10
12
15
11
After the table.
```

The outer table has four cells, and the last of them is a table with four
columns and two rows, whose eight cells come next. The outer table ends
after them, and `After the table.` is a paragraph of the document again.

A reader MAY limit how deep tables nest, but not to fewer than 8 levels. An
application that cannot hold a table in a cell, or one nested deeper than
it goes, shows the cell as the text of that table: the text of its cells,
with a tab between two cells of a row and a line break between two rows. It
SHOULD keep the table as it was read, as it keeps an unknown directive
(3.4): while the cell is not edited, a writer writes the table's lines back
unchanged. Once the cell has been edited, the cell is a paragraph like any
other, and the table is gone.

### 5.10 `.styledef`

Defines a paragraph style.

```text
.styledef Name=name, BasedOn=name, Next=name, key=value, ...
```

- **Name** (name, required): what `.style` calls it. Unique among paragraph
  styles; if it appears twice, the first is used.
- **BasedOn** (name): the style this one inherits from. A style that does
  not say is based on the default style. A parent that is not defined, or
  that would make a cycle, is ignored: the style is then based on the
  default style. In a cycle (a style based, directly or not, on itself)
  every style of the cycle is so based, whichever was read first. The
  default style itself is based on nothing but the application's defaults,
  whatever it says.
- **Next** (name): the style of the paragraph that Enter makes at the end
  of a paragraph in this style, in an editor (a heading typically
  continues as the default style, `*`). It is for editing only: it does
  not change the style of any paragraph in a file, where a style stays in
  effect until the next `.style` (5.3). Left out, it is inherited from the
  parent style, like any other key; the default style's is the same style.
  Where a style's `Next` names the style itself, Enter makes another
  paragraph in that style, and so it does for each style based on it that
  does not say otherwise: in that style itself, not in its parent.
- Any paragraph property (4.2) and any text property (4.1) except
  `CharStyle` and `Script`: the paragraph's look. A key that is left out
  is inherited from the parent style, but in the definition of a style the
  application has too, which is laid over the application's (below).

**The default style.** A document has one default style: the style of a paragraph that has no `.style`, and the style that every other style is based on unless it says otherwise. The host application defines how it looks and what it calls it in its user interface (`Normal` in one application, `Paragraph` in another). It always exists, and a file need not define it: a file that does not gets the application's. A file defines overrides on the default style with `.styledef Name=*` (below) only to change it, and then the file's definition is used for that document, laid over the application's default style like any other style's (below). A `.styledef` with another name (such as `Name=Normal`) defines an ordinary named style, not the default style.

```steam
.styledef Name=*, FontName=Segoe UI, FontSize=11
.styledef Name=Heading 1, Next=*, FontSize=20, FontStyle=B, OutlineLevel=1
.styledef Name=Quote, Margin=24 4 24 4, BorderThickness=3 0 0 0, BorderColor=#B0B7C3, FontStyle=I
.styledef Name=Note, BasedOn=Quote, FontSize=10
```

(Here `*` is written because this document changes the default style, and `Heading 1` and `Quote` are based on it without saying so. `Note` says what it is based on. Enter at the end of a `Heading 1` paragraph makes one in the default style, `*`.)

**`*` is the default style.** Wherever a paragraph style is named — in `.styledef` (above), `.style` (5.3), `BasedOn`, `Next`, and a table's `HeaderCellStyle` and `CellStyle` (5.9) — the name `*` stands for the document's default style, whatever the application calls it, so that a file never depends on the application's name for it. A writer writes `*` for the default style in `.styledef` (when customized), `.style`, `Next`, `HeaderCellStyle` and `CellStyle`. No other paragraph style can be called `*`.

**Styles live in the file.** A file carries the definitions of the styles it uses. A writer SHOULD write the definition of every style the document refers to (in `.style`, `.table`, `CharStyle` and `TableStyle`, and through `BasedOn` and `Next`), even one identical to the application's. **The default style is an exception**: a writer writes its definition only if the document changes it from the application's (a paragraph in it needs no `.style`, and a style based on it needs no `BasedOn`). **The implicitly used styles `Hyperlink` (5.6), `TOC` through `TOC 6` (5.23), `Footnote`, `Endnote`, `Footnote Reference` and `Endnote Reference` (5.24) follow the same exception**: a writer writes them only if the document changes them from the application's stylesheet (or explicitly names them in `.style` or `CharStyle`). **So is a style that a `.styles` or `.include` line gives**: a writer that writes the line again writes the style only if the document changes it, before the line (5.18, 5.19). A writer MAY write every style the document uses all the same, when its user asks it to: a style that a `.styles` or `.include` line gives is then written before that line, so that it is the one used. It SHOULD also write the styles the user made or changed that nothing refers to: they are part of the document, and a writer that drops them loses work. A style the file does not define comes from the application's stylesheet, so a file that defines no styles still opens. The three kinds of style (paragraph, character, table) have separate name spaces.

**A file's definition is laid over the application's.** When the file and
the application both define a style, the file's is used for that document,
laid over the application's: a property key the file leaves out has the
application's value, and one whose value is `Inherit` (3.2) is not set, and
comes from the style it is based on. `BasedOn` and `Next` are the file's
alone: what the file does not say of them is as for a style the application
does not have. So a file that defines `Heading 1` only to change its size
keeps the application's boldness and outline level, but not its `Next`. A
writer writes `Inherit` for each property that the document's style does
not set and the application's does, and writes `BasedOn` and `Next` where
they are not what a style the application does not have would get, so that
the style reads back as it was.

```steam
.styledef Name=Heading 1, Next=*, FontSize=20, Bold=Inherit
```

(`Heading 1` here has the application's outline level, a size of 20
points, and the boldness of the style it is based on, and Enter after it
makes a paragraph in the default style. Without `Next=*`, Enter would make
another `Heading 1`, as it does after a style based on the default style,
whatever the application's `Heading 1` says.)

**The application's stylesheet.** What the application's styles are is for
the application to say: the styles it starts every document from, and what
a file gets for a style it does not define. An application MAY let its user
change them with a **stylesheet file**, an ordinary file of this format that
defines styles (by convention its name ends in `.styles.steam`). Any
paragraphs it has, which show its styles when it is opened on its own, are
not read with it (5.19). The application lays the definitions of that file
over its built-in styles before it reads any document, so a document's own
definitions still come last. What a writer leaves out of a file (the default
style unless the document changes it, and a style that nothing refers to
unless the document changes it) it decides against the application's
stylesheet so laid, not against the built-in styles alone.

### 5.11 `.charstyledef`

Defines a character style.

```text
.charstyledef Name=name, BasedOn=name, key=value, ...
```

- **Name** (name, required) and **BasedOn** (name): as in 5.10, in the name
  space of character styles, but with no default: there is no default
  character style. A character style that names no parent, or one that is
  not defined or would make a cycle, has none, and sets only what it says.
- Any text property (4.1) except `CharStyle`.

Unlike a paragraph style, a character style does not describe everything:
it sets some properties of the text it is applied to and leaves the rest to
the paragraph. **A key that is left out means "no opinion"**, and `False`
is an opinion: `Bold=False` removes the bold that the paragraph's style
gives. The definition of a character style the application has too is laid
over the application's, as in 5.10: there, a key left out is the
application's, and `Inherit` (3.2) is "no opinion".

The character style named `Hyperlink` is the look of every link (5.6).

```steam
.charstyledef Name=Hyperlink, FontColor=#0563C1, FontStyle=U
.charstyledef Name=Emphasis, FontStyle=I
.charstyledef Name=Not bold, Bold=False
```

### 5.12 `.tablestyledef`

Defines a table style, the look of a table's grid and frame. It does not
say how the cells' text looks (that is the paragraph style of the cells: a
header's bold and shading are just a paragraph style, `HeaderCellStyle`).
Table styles have no parent.

```text
.tablestyledef Name=name, key=value, ...
```

- **Name** (name, required): what a table's `TableStyle` calls it.
- **Margin** (thickness, each side `0` or greater): the space outside the table. The left and right narrow it; the top and bottom separate it from the paragraphs around it.
- **BorderThickness** (thickness, each side `0` or greater): the frame around the table.
- **BorderStyle** (enumeration: `Solid`, `Dashed`, `Dotted` or `Double`; default `Solid`): the line style of the frame and grid lines. An application that cannot draw a style draws it solid.
- **ColumnLineThickness**, **RowLineThickness** (lengths, `0` or greater): the thickness of the lines between columns and between rows.
- **HeaderRowLineThickness** (length, `0` or greater): the thickness of the horizontal line separating the last header row from the first body row (applies only when a table has both header rows and body rows, `0 < HeaderRows < Rows`); left out, uses `RowLineThickness`.
- **BorderColor** (color): the color of the whole grid.
- **StripeColor** (color): alternating background shading behind even-numbered body rows (the 2nd, 4th, 6th body row, drawn beneath any `.cell BackColor` (5.9) and paragraph `BackColor` of a cell in that row; a merged body cell with `RowSpan` greater than `1` takes the striping of its origin row). Left out or `Transparent`, no striping.
- **CellPadding** (thickness, each side `0` or greater): the space between a cell's edge and its text.

A key that is left out takes the application's value: that of the
application's table style of the same name, which the definition is laid
over (5.10), or else the application's default.

```steam
.tablestyledef Name=Plain, Margin=0 4 0 4, BorderThickness=1, ColumnLineThickness=1, RowLineThickness=1, BorderColor=#D9DCE1, CellPadding=3 1 3 1
```

### 5.13 `.title`, `.author`, `.organization`, `.keywords`, `.language`, `.comment` and `.note`

What the document says about itself: its title, who wrote it and for whom, words to find it by, the language it is written in, remarks about the document, and in-place notes inside the file.

```text
.title text
.author text
.organization text
.keywords text
.language tag
.comment text
.note text
```

The **text** is everything after the name and the one space or tab that separates it (an equals sign, as in 3.1, is accepted too), up to the end of the line: any characters at all but a line ending, commas and quotes included. It is **inert**: a reader never splits, unquotes, parses or acts on it. An application may only show it (in a document's properties, say), and keeps it as it is. A writer writes it after the name and a space, as it stands; a line ending in it cannot be written, and becomes a space. An empty `.title`, `.author`, `.organization`, `.keywords`, `.comment` or `.note` carries empty text; an empty or white-space-only `.language` is ignored (6).

- **`.title`**: the title of the document.
- **`.author`**: who wrote it (one text, however many people it names).
- **`.organization`**: whom it was written for, or by.
- **`.keywords`**: words to find it by, as the author wrote them (a reader does not split them either).
- **`.language`**: a language, as a language tag (BCP 47: `en-US`, `en-GB`, `fr-FR`). Unlike the others, an application acts on it: it may check spelling in it, for example. It is read and written as the others are, as the text after the name. *Languages*, below, says where it applies.
- **`.comment`**: a document-level remark (document metadata, not an in-place source comment). Writers gather all `.comment` lines into the file header in their original order.
- **`.note`**: an **in-place file comment** for authors and editors (for example, annotating a style definition or a paragraph). A document may have any number of `.note` lines anywhere between paragraphs (except between an `.input` of kind `TextArea` and its `.value` lines, 5.22). Unlike `.comment`, a reader MUST keep every `.note` **where it stands** relative to paragraphs and other directives, and a writer MUST NOT move it to the header. It does not attach to a paragraph, does not interrupt pending paragraph directives, does not create a final empty paragraph at the end of a file (3.3), and is omitted from plain-text extraction (2.7). A `.note` in a `.styles` file is not read (5.19); a `.note` in an `.include` file stays in place if the included text is expanded into the document (5.18).

A document has **one** of each of the first four: a reader takes the first as the document's, and keeps any other as an unknown directive (3.4), where it stands. It may have **any number** of `.comment` (whose order is kept in the header) and **any number** of `.note` (each kept where it stands).

All but `.language` and `.note` belong to the document, not to a place in the text. A writer puts them, and the document's `.language`, after `.steamdoc` and before the `.producer` entries (5.2), in the order above; a reader accepts all but `.language` anywhere between paragraphs.

**Languages.** A `.language` sets the language of the paragraphs after it,
until the next `.language`: **the language stays in effect**, as a style
does (5.3).

- The first `.language` anywhere before the first paragraph (even if a definition or paragraph directive stands before it) is **the document's language**, and the language in effect from the start. A second one before the first paragraph is kept as an unknown directive. `.language *` before the first paragraph, or a document with no header `.language`, leaves the document in the language the reader's application chooses (the system's, say).
- A `.language` after a paragraph changes the language in effect for the paragraphs after it. `.language *` goes back to the document's language, whatever it is, as `.style *` goes back to the default style. Inside a table, a `.language` before a cell applies to that cell alone, and a table leaves the language in effect as it was (5.9).
- A paragraph or a range of text in a language other than the one in
  effect says so itself (`Language`, 4.1), and wins over it.

A writer writes a `.language` after a paragraph only where the language
changes: one before a run of paragraphs in another language, and one after
it that goes back, rather than a `Language` on each of them.

```steam
.steamdoc v2.0
.title Quarterly report, second draft
.author Jane Doe
.organization Acme, sales
.keywords sales Q3 forecast
.language en-GB
.comment Figures from the September export; "final" numbers due Friday.
.comment Style names follow the house template.
.producer Name=Acme Writer, Version=1.0, Time=2026-09-22T18:00:00Z
```

```steam
.steamdoc v2.0
.language en-US
The report is in American English.
.language fr-FR
Le résumé est en français.
Ce paragraphe aussi.
.language *
Back to the document's language.
```

The document's language is `en-US`. The two paragraphs after
`.language fr-FR` are in French, and the last is in `en-US` again: two
lines mark the whole French passage, however long it is.

### 5.14 `.documentstyle`

How wide the document's text is laid out, where it sits in a window wider than that, its background color, and the colors an editor draws over the text (such as the selection and the caret).

```text
.documentstyle Width=length|Auto, Align=Center|Left|Right, BackColor=color,
    SelectionColor=color, SelectionTextColor=color,
    OutlineSelectionColor=color, InsertionLineColor=color, CaretColor=color
```

- **Width** (length, greater than `0`, or `Auto`; default `Auto`): the greatest width of the text. A window narrower than that wins: the text is never scrolled sideways for it. `Auto` lets the text be as wide as the window. It is the width of the text itself: the margins of paragraphs are inside it, and whatever an application draws beside the text (line numbers, say) is outside it. An application may keep it within limits of its own.
- **Align** (`Center`, `Left` or `Right`; default `Center`): where the text sits when the window is wider than it: in the middle, or against one side.
- **BackColor** (a color, as `FontColor`, 4.1): the background color of the document canvas (the page behind and around the paragraphs). Left out, the application's own background.
- **SelectionColor** (a color): what selected text is shown on, under the text. Left out, the application's own.
- **SelectionTextColor** (a color): what selected text is drawn in, its underlines and strikethroughs too; pictures in it are shown as they are. Left out, the text keeps its own colors.
- **OutlineSelectionColor** (a color): what an outline view of the document shows its selected heading on. Left out, the application's own, as for `SelectionColor`.
- **InsertionLineColor** (a color): the color of the line that shows where a heading dragged in an outline view of the document would go. Left out, the application's own.
- **CaretColor** (a color): the color of the caret. Left out, the color of the text it stands in, so that it shows on any page.

`OutlineSelectionColor` and `InsertionLineColor` are **application-specific keys** — an example of keys in a directive that only applications with an outline view act on, while applications that do not have that feature ignore their effect and SHOULD keep them when saving the file (3.1, 4.2).

A `.documentstyle` sets two kinds of thing, and treats a key it leaves out
differently for each. A key whose value cannot be used counts as left out.

- **The layout**, `Width` and `Align`, is one setting, because where
  the text stands depends on how wide it is. A `.documentstyle` that gives
  either key gives the whole layout. The other key, if left out, takes its
  default (`Auto` or `Center`), never the application's, so that the
  document is laid out the same in every application. A `.documentstyle`
  that gives neither key has no layout of its own, and nor does a document
  without one. An application shows such a document at its own layout, or
  at the one its user chose.
- **The colors** are each a setting of their own. A color left out is what
  its key says above: the application's own, or the text's.

A writer writes both `Width` and `Align` when the document has a layout
of its own, and neither when it has not.

A document has **one** `.documentstyle`. In the document's own file, a reader takes the first, and keeps any other as an unknown directive (3.4), where it stands. A stylesheet file may carry one too, for the documents that take their styles from it: a document uses the stylesheet's only if its own file has no `.documentstyle` carrying at least one valid key, wherever the two stand (5.19). So a document whose own `.documentstyle` gives only valid color keys has no layout of its own, whatever its stylesheet says, whereas a `.documentstyle` with no valid keys does not set aside the stylesheet's. One in a file read with `.include` describes that file, and is not read (5.18). It is a definition (3.3): it may stand anywhere between paragraphs, and a writer puts it first among the definitions, after the header.

```steam
.steamdoc v2.0
.producer Name=Acme Writer, Version=1.0, Time=2026-09-22T18:00:00Z
.documentstyle Width=800, Align=Center
Text held to 800 pixels, in the middle of a wider window.
```

A document whose only `.documentstyle` is `.documentstyle CaretColor=#C00000`
sets the color of its caret and nothing else. It has no layout of its own,
and is shown at the application's.

### 5.15 `.border`

A border around the next paragraph, or on some of its sides.

```text
.border Side=letters, Thickness=length, Color=color,
        Style=Solid|Dashed|Dotted|Double
```

- **Side** (letters, in any order and any case): `L` left, `T` top, `R`
  right, `B` bottom. Left out, or with none of them, all four.
- **Thickness** (length, `0` or greater): how thick the border is on those sides. Left out, 1. `0` takes the border off those sides.
- **Color** (color): the color of the whole border (a paragraph's border
  has one color; the last `.border` that gives one wins). Left out, the
  color the border already has from the layers below (its style, its
  `.paragraph`, an earlier `.border`), or, if none gives one, the color of
  the text.
- **Style** (enumeration): `Solid`, `Dashed`, `Dotted` or `Double`: the
  style of the whole border, as for `Color` (a paragraph's border has one
  style; the last `.border` that gives one wins). Left out, the style the
  border already has from the layers below, or, if none gives one,
  `Solid`. An application that cannot draw a style draws it solid.

`.border` with no keys puts a border of the default kind around the paragraph. Several may precede a paragraph, and each is laid over the border as the paragraph's style, its `.paragraph` (whatever order `.paragraph` and `.border` stand in before the paragraph) and the `.border` directives before it leave it, on its own sides only:

```steam
.border Side=TB, Thickness=5
.border Side=LR, Thickness=1
A paragraph with a heavy rule above and below it, and a light one on either side.
```

It is the same as the paragraph properties `BorderThickness`, `BorderColor` and `BorderStyle` of `.paragraph` (4.2), side by side. A writer writes a paragraph's own border as `.border`, the more specific: one for each thickness its sides have, in the order left, top, right, bottom, naming the sides unless all four have that thickness, and leaving `Thickness` out when it is `1`, with the paragraph's own color and style, where it has them, on the first. A writer emits `Thickness=0` for sides whose border is `0` when overriding a style's border (and may omit `0`-thickness sides when the style has no border on them). A `.border` always sets the thickness of its sides, so the color or the style of a paragraph whose own border has no thickness of its own (one that only changes what its style draws) is written in `.paragraph` instead. So a writer writes the paragraph above, and one with `.paragraph BorderThickness=2, BorderColor=Navy, BorderStyle=Dashed`, as:

```steam
.border Side=LR
.border Side=TB, Thickness=5
A paragraph with a heavy rule above and below it, and a light one on either side.
.border Thickness=2, Color=Navy, Style=Dashed
A paragraph with a dashed navy frame.
```

A style gives a border with the same properties:

```steam
.styledef Name=Warning, Padding=8 0 0 0, BorderThickness=3 0 0 0, BorderColor=#C00000, BorderStyle=Dashed
.style Warning
Check the figures before you send them.
.paragraph BorderStyle=Solid
Check them again.
```

Both paragraphs have a red bar 3 pixels wide at their left, 8 pixels from
their text: the first dashed, as its style says, and the second solid. The
second paragraph's own formatting changes only the style of the bar, so a
writer writes it in `.paragraph`. A `.border` there would set the thickness
of the sides as well.

### 5.16 `.anchor`

A place in the next paragraph that a link can go to, or a stretch of its
text.

```text
.anchor ID=name, Offset=n, Length=n
```

- **ID** (name, required): the anchor's name. A link whose Target is
  `#name` goes to it. Names are compared without regard to case; where two
  anchors of a document have one name, the first is the one gone to.
- **Offset** (integer): where in the paragraph, as in 5.5. Left out, `0`, the start of the paragraph. For a zero-length anchor (`Length=0`), `Offset` equal to the paragraph's length is a valid position at the very end of the paragraph (6).
- **Length** (integer): how many characters of the paragraph, from
  Offset, the anchor names. An application that goes to the anchor
  selects them, so that the reader sees what the link was about; what is
  past the end of the paragraph is not selected. Left out, `0`: the
  anchor is a place, and the caret goes there. A writer leaves it out
  when it is `0`.

An `.anchor` belongs to the paragraph after it, as the other paragraph
directives do, and goes where the paragraph goes: a writer writes it in
front of that paragraph, wherever edits have moved it.

```steam
.link Offset=8, Length=11, Target=#results
Skip to the results.
.anchor ID=results, Offset=4, Length=7
The results, at last.
```

Following the link selects "results" in the last paragraph.

### 5.17 `.horizontalrule`

A horizontal rule: a line across the page.

```text
.horizontalrule Thickness=length, Color=color,
                VerticalAlign=Baseline|Middle|Top, Offset=n
```

`.horizontalrule` is the shorthand of `.object Type=HorizontalRule` (5.7): an object in
the next paragraph that is as wide as the line. A writer writes `.horizontalrule`, and
leaves `Offset` out when it is `0`. (It was `.HR` in drafts of this version, named
like no other directive; `.HR` is now an unknown directive, 3.4.)

- **Thickness** (length, greater than `0`): how thick the line is; `2` if the key is left out.
- **Color** (color): the color of the line; a mid gray, `#999999`, if
  the key is left out.
- **VerticalAlign** (enumeration): as for an image, but `Middle` is the
  default, which sits the line in the middle of the lowercase letters.
- **Offset** (integer): the position of the placeholder, as in 5.7; `0` if
  the key is left out.

A rule is usually a line of its own: a paragraph whose only character is
the rule's placeholder, a period, which a text line writes as `..` (2.5.1).
So that a rule written by hand needs only an empty line after it, **a
`.horizontalrule` at Offset 0 whose paragraph is empty** makes that paragraph the rule,
as though its placeholder were there; so does one with no paragraph after
it at the end of the file. A writer writes the placeholder.

```steam
The first part.
.horizontalrule
..
The second part.
.horizontalrule Thickness=4, Color=#C00000

The third part.
```

### 5.18 `.include`

Reads another STEAM file in its place.

```text
.include Source=path
```

- **Source** (text, required): the file, by its path. A relative path is
  relative to the folder of the file the `.include` stands in, and `/` is
  the separator writers use (readers accept `\` too). The key may be left
  out (*A path with no key*, below).

The entries of the file are read **as though they stood in place of the
`.include`**, except those that describe that file rather than its text
(*What describes the included file*, below). What it brings is the
document's like anything else: its paragraphs are the document's
paragraphs where the `.include` stands, its definitions define the
document's styles (the first definition of a name being the one used,
5.10), and its paragraph directives describe the next paragraph, as they
would: the style in effect (5.3) goes on into its paragraphs and out of
them. A file may include others in turn, within the limits below. An
`.include` that cannot be read (the file is missing; or it is not on this
computer, and the reader does not read such files, as section 7 says it
should not; or the path is relative in a document that has no folder) is
kept, as an unknown directive is (3.4). A file with no text lines brings no
paragraphs: a document has at least one paragraph (2.4), but a file it
reads in need not. (A stylesheet that `.styles` reads brings none in any
case, 5.19.)

**Relative paths.** Every relative path is relative to the folder of the
file it stands in, as `Source` is: in an included file, that file's own
folder, not the document's. So it is for a picture's `Source` (5.7), a
link's file path (5.6), and the `Source` of an `.include` or `.styles` in
it. An included file then means the same whether it is opened on its own
or read into another. A link whose target is `#` and a name alone still
goes to a place in the whole document (5.6).

**Cycles and limits.** A file may include others, and they others in
turn. A reader stops what would never end, and what would grow too large:

- **Cycles.** A reader keeps track of the chain of files it is reading at
  each point: the document, the file it includes there, the file that one
  includes, and so on. An `.include` that names a file already in that
  chain is a cycle, direct or not: a file that includes itself, or two that
  include each other. The reader stops there as soon as it sees the cycle:
  it does not bring that file in again, keeps the `.include` as it keeps
  one that cannot be read, and goes on with the file it was reading. Files are
  compared as files, not by the paths that name them: `a.steam` and
  `notes/../a.steam` are one file.
- **Repeats are not cycles.** A file may be included more than once, as
  long as it is never inside itself: a common part, such as a legal notice,
  may stand in many places. Each `.include` brings the file's entries into
  its own place, where they are read as though they stood there (with the
  style in effect there, say). How the reader gets them is its own affair:
  it may read the file once, and use the same entries in every place.
- **Total.** What a document brings in can still grow too large with no
  cycle in it: a file that includes another twice, which includes another
  twice, and so on 16 deep, brings in 65,536 copies of the last. A reader
  counts the files it brings in, once for each `.include` or `.styles` that
  brings one, whether it reads the file then or uses what it read before,
  and MAY stop at a total it chooses, not less than 1024. It SHOULD also
  cap the total size of what it brings in, counting a file as often as it
  is brought in.

An `.include` that a cycle or a limit stops brings nothing in, and is kept
as one that cannot be read is. A reader SHOULD tell the user that part of the
document was not read, and why.

**What describes the included file.** An included file brings its text and the definitions its text needs, never facts about the whole document. Its `.steamdoc` and `.producer` (5.1, 5.2), its `.title`, `.author`, `.organization`, `.keywords` and `.comment` (5.13), and its `.documentstyle` and `.pagestyle` (5.14, 5.21) describe that file: its version, the programs that wrote it, what it says about itself, and how it is laid out and printed on its own. A reader does not read them (except that it still checks an included file's `.steamdoc` for a higher major version, so it can warn the user before saving, 5.1), and the file keeps them, since a writer never writes it. A file that includes a chapter with a title of its own does not take that title. By contrast, `.note` lines (5.13) are in-place comments rather than document metadata and stay in place if the included text is expanded into the document. A `.tableofcontents` in an included file is not read either (5.23): it belongs to that file when the file is opened on its own, and the file keeps it as it keeps the rest of its header and page style.

Its `.language` lines are the one exception, and are read as any
`.language` is (5.13), with two differences, so that what the file says of
its own language stays inside it:

- The language in effect goes into the file, and the `.language` in the
  file's header sets the language of its paragraphs from the first of
  them. In the file, `.language *` goes back to that header's language (or,
  with none, to the language in effect where the `.include` stands).
- The language in effect does not come out of the file, as the style in
  effect does. After the last paragraph the file brings, it is again what
  it was where the `.include` stands.

A file with no `.language` brings its paragraphs in the language in effect
where the `.include` stands.

**Writing.** What an `.include` brought is the document's to edit. While
it is **as it was read** (its paragraphs one after another, each as a
writer would write it), a writer writes the `.include` again, not what it
brought, and writes a definition it gave only if the document changed it
(or, when its user asks, every style it gave, 5.10): before the `.include`,
so that it is the one used. Its paragraphs are as
they were read only after the style in effect they were read after, since
that is the style they are read with again. Once any of it has been
edited, a writer writes it out as the document's own, and the `.include`
is gone; the file it named is never written. A relative path in it is
written relative to the document's folder, so that it still names the same
file. Written out, its paragraphs keep the languages they were read in,
written as any run of paragraphs in another language is (5.13): a
`.language` before them, and one after them that goes back to the language
in effect around the `.include`. What describes the included file is left
out. What an `.include` brought that shares a paragraph with the file
around it (a `.style` of the file for its first paragraph, a table that
begins in one and goes on in the other) cannot be told apart from the file,
and is written out too.

**A path with no key.** `Source` is the only key of `.include`, so it may be
left out: `.include chapters/one.steam` is
`.include Source=chapters/one.steam`. A reader splits the parameters as it
splits any keyed parameters (3.1), and then:

- A value with no key is the Source, as though `Source=` stood before it.
  That is a bare value with no `=` in it, or a quoted one with no `=` in it
  (3.1). If the Source is given more than once, with its key or without, the
  last one is used (3.1).
- A path that holds an equals sign cannot go without its key, quoted or not: the part before the first `=` would be read as a key (or, if it is not a valid key, makes the parameter malformed). `.include a=b.steam` and `.include "a=b.steam"` both have an unknown key `a`, with the value `b.steam`, and no Source. Each is kept, and nothing is read (6).
- A path is quoted as any value is (3.1): when it holds a comma, or starts
  or ends with a space or tab, or starts with a quote character. Left
  bare, `.include Reports, 2026.steam` is two values with no key, and the
  file read is the last one, `2026.steam`.

A writer writes the path with no key, unless the path holds an equals sign.
Then it writes `Source=` before it. Either way it quotes the path only when
3.1 says to.

```steam
.include chapters/one.steam
.include Common parts/legal notice.steam
.include "Reports, 2026.steam"
.include Source=a=b.steam
.include Source="Totals = sums, by region.steam"
```

- The first two need neither a key nor quotes, because spaces inside a
  value are part of it. `.include "Common parts/legal notice.steam"` reads
  the same.
- The third is quoted because its path holds a comma.
- The last two name their key because their paths hold an equals sign. The
  last is quoted too, because its path also holds a comma.

`.styles` is read as `.include` is, and its path is written the same way.

A file `report.steam`

```steam
.steamdoc v2.0
.style Heading 1
Report
.include parts/summary.steam
The end.
```

and the file `parts/summary.steam`

```steam
.steamdoc v2.0
.title Summary of the quarter
.language en-GB
.producer Name=Acme Writer, Version=1.0, Time=2026-09-18T22:34:09Z
.styledef Name=Summary, Margin=12 0 12 0, FontStyle=I
.style Summary
In short: sales rose.
Costs stayed flat.
```

are read as this one document:

```steam
.steamdoc v2.0
.style Heading 1
Report
.styledef Name=Summary, Margin=12 0 12 0, FontStyle=I
.style Summary
.language en-GB
In short: sales rose.
Costs stayed flat.
.language *
The end.
```

The included file's `.steamdoc`, `.title` and `.producer` describe that
file, and are not read: `report.steam` has no title, though the file it
includes has one. Its `.language` is the language of the two paragraphs it
brings, however many there are, and does not come out of it: the
`.language *` above says so, and `Report` and `The end.` are in the
document's language. `The end.` is in `Summary` too, because the style
in effect comes out of the included file as it would out of the same lines;
the including file says `.style *` before it to go back to the default
style. Saved without changes to those paragraphs, `report.steam` is written
with its `.include` line again.

### 5.19 `.styles`

Reads a stylesheet file in its place.

```text
.styles Source=path
```

A stylesheet file is a STEAM file of definitions (5.10). `.styles` reads it
as `.include` reads a file (5.18): its path is written the same way, and
the same cycles and limits apply. But `.styles` reads **only the
stylesheet's definitions** (3.3): its paragraph, character and table styles,
its pictures, and its `.documentstyle` and `.pagestyle`. Its styles are the
document's styles. A writer writes the `.styles` line again, and a style
the document changes (or, when its user asks, every style it gives, 5.10)
is written before it, so that it is the one used (5.18). A `.styles` in a
stylesheet reads another stylesheet in turn, so that one can build on
another.

Nothing else in a stylesheet is read: not its paragraphs, nor the directives that describe them (so a `.style` in it does not change the style in effect), nor a `.footnotedef` (5.24), nor an `.include` or a `.tableofcontents` in it, nor what describes the file (its `.steamdoc`, `.producer` and the lines of 5.13, `.language` among them). A reader neither shows them nor keeps them with
the document, and the stylesheet keeps them, since a writer never writes
it. A stylesheet may so hold paragraphs that show its styles when it is
opened on its own, and they never appear in a document that uses it.

A stylesheet's `.documentstyle` and `.pagestyle` (5.14, 5.21) are read, since how a document is laid out and printed is part of its look, unlike an included file's. They count only when the document's own file (the one that was opened, not one it reads in) has none: a `.documentstyle` carrying at least one valid key in that file sets aside every stylesheet's `.documentstyle`, and any `.pagestyle` line in that file carrying at least one valid key sets aside every stylesheet's `.pagestyle`, wherever they stand (5.14, 5.21). Where the file has none and more than one stylesheet has them, those of the first stylesheet read are used, all of its `.pagestyle` lines together (5.21).

```steam
.steamdoc v2.0
.styledef Name=Heading 1, Next=*, FontSize=20, FontStyle=B, OutlineLevel=1
.styledef Name=Note, FontStyle=I, BackColor=#FFF8E1
.style Heading 1
Heading 1
.style Note
A note looks like this.
```

A document whose `.styles` names this file gets the styles `Heading 1` and
`Note`, and neither of the two paragraphs. Nor does it get their `.style`
lines: the style in effect after the `.styles` line is what it was before.
Opened on its own, the stylesheet shows each style on a paragraph of its
own.

```steam
.styles house.styles.steam
.pagestyle Header={{Title}}
.style Heading 1
Quarterly report
```

If `house.styles.steam` has a `.pagestyle`, this document's own is used
all the same, though it stands after the `.styles` line. If the stylesheet
has a `.documentstyle`, that one is used, because the document has none of
its own.

### 5.20 `.pagebreak`

A page break: where a new page starts, when the document is printed or put in a form that
has pages (a word processor's document, a PDF).

```text
.pagebreak Offset=n
```

`.pagebreak` is the shorthand of `.object Type=PageBreak` (5.7): an object in the next
paragraph, which a reader that shows no pages may show as a line across the page with
"Page Break" in it. A writer writes `.pagebreak`, and leaves `Offset` out when it is `0`.

- **Offset** (integer): the position of the placeholder, as in 5.7; `0` if the key is
  left out.

A page break is usually a line of its own, as a rule is (5.17): a paragraph whose only
character is its placeholder, and **a `.pagebreak` at Offset 0 whose paragraph is empty**
makes that paragraph the page break, as does one with no paragraph after it at the end of
the file. The paragraph after a page break of its own starts the new page; a page break in
a line of text breaks the page there. A writer writes the placeholder.

```steam
The end of the first chapter.
.pagebreak
..
.style Heading 1
The second chapter
```

A page break is one break in one place. A style that starts a page before
each of its paragraphs, every chapter's heading say, says so with the
paragraph property `PageBreakBefore=True` (4.2) instead, and needs no
`.pagebreak`.

### 5.21 `.pagestyle`

What the document's printed pages have above and below the text: a line each, the header
and the footer, where the document is laid out on pages (printed, or put in a form that has
pages); and the paper they are printed on.

```text
.pagestyle Paper=text, Orientation=Portrait|Landscape, Margin=thickness,
           FirstPageNumber=n, DifferentFirstPage=True|False,
           DifferentEvenPages=True|False, FootnoteFormat=format,
           EndnoteFormat=format, FootnoteRestart=Document|Page
.pagestyle Header=text, FirstHeader=text, EvenHeader=text,
           HeaderAlign=Left|Center|Right, HeaderFontName=text,
           HeaderFontSize=length, HeaderFontStyle=B|I|BI,
           HeaderFontColor=color
.pagestyle Footer=text, FirstFooter=text, EvenFooter=text,
           FooterAlign=Left|Center|Right, FooterFontName=text,
           FooterFontSize=length, FooterFontStyle=B|I|BI,
           FooterFontColor=color
```

These are three `.pagestyle` lines (each wrapped here, as 1.3 allows): the page, the headers
and the footers, as a writer writes them (below). A reader takes any of the keys in any
`.pagestyle` line, and the lines combine into one page style.

- **Header** (text): the line above the text of each page. Empty: none.
- **Footer** (text): the line below it. Empty: none.
- **DifferentFirstPage** (boolean): whether the first page has lines of its own,
  **FirstHeader** and **FirstFooter** (text; empty: none), in the place of the others.
- **DifferentEvenPages** (boolean): whether the even pages have lines of their own, **EvenHeader** and **EvenFooter** (text; empty: none); `Header` and `Footer` are then the odd pages'. Parity follows the page's displayed number (`FirstPageNumber` and up), so with `FirstPageNumber=2` the first printed page is even. The first page's own (`DifferentFirstPage`), where it has them, come first.
- **HeaderAlign**, **FooterAlign** (`Left`, `Center` or `Right`): where a header, and a
  footer, of one part goes (the first page's and the even pages' too). A line of several parts
  puts them where they say.
- **HeaderFontName** (text), **HeaderFontSize** (length, in points if it has no unit; 4 to 72 points), **HeaderFontStyle** (the letters `B` and `I` of `FontStyle`, 4.1, setting the header's bold and italic together: `B` alone clears italic, and empty is neither) and **HeaderFontColor** (a color, as `FontColor`'s): the font the headers are printed in (the first page's and the even pages' too). **FooterFontName**, **FooterFontSize**, **FooterFontStyle** and **FooterFontColor** are the footers', each its own. A font that is not installed prints in the system's fallback font. A size outside 4 to 72 points, a style with other letters, or a value that is not a color is ignored (6), and the application's is used.
- **Paper** (text): the paper the pages are printed on, by the name a printer gives it
  (`Letter`, `A4`), in any case. Empty: the printer's own. A printer with no paper of that
  name prints on its own.
- **Orientation** (`Portrait` or `Landscape`): whether the paper is upright or on its side. Empty: the printer's own. A value of no such name is ignored (6).
- **Margin** (thickness, each side `0` or greater): the page margins (left, top, right, bottom, 3.2), such as `Margin=1in` or `Margin=1in 0.75in 1in 0.75in`. The body text starts at the margin edges, and headers and footers print inside the top and bottom margin areas. Left out, the application's own page margins.
- **FirstPageNumber** (integer, `1` or greater; default `1`): the page number shown for `{{Page}}` on the first printed page, incrementing by `1` on each page after it. A value less than `1` is ignored.
- **FootnoteFormat**, **EndnoteFormat** (enumeration: `Decimal`, `LowerAlpha`, `UpperAlpha`, `LowerRoman` or `UpperRoman`; defaults `Decimal` for footnotes and `LowerRoman` for endnotes): how automatic footnote and endnote numbers are formatted (5.24), using the same rules as `ListFormat` (4.2).
- **FootnoteRestart** (`Document` or `Page`; default `Document`): whether automatic footnote numbers run continuously through the document (`Document`) or restart at `1` on each printed page (`Page`). In non-paged views, numbers run through the document.

A line has up to three **parts**, split at `|`: one part goes where `HeaderAlign` or `FooterAlign` says, two go at the left and at the right, and three at the left, in the middle and at the right. If a line contains three or more `|` characters, it is split at the first two only, so everything from the second `|` onward stays in the right part (`A|B|C|D` puts `C|D` at the right). A `|` that is part of the text is written as the field `{{Bar}}` (below).

A header/footer line may have **fields**, names between double braces, in any case and with optional spaces or tabs inside the braces, which are filled in on each page: `{{Page}}` the page's number (starting at `FirstPageNumber`), `{{Pages}}` the total number of printed pages in the document (independent of `FirstPageNumber`), `{{LastPageNum}}` the number of the last printed page (`FirstPageNumber + total pages - 1`), `{{Date}}` and `{{Time}}` when it is printed (formatted by the application, such as in the user's locale), `{{FileName}}` and `{{FilePath}}` the name and the full path of the document's file (empty if the document has no file yet), `{{Title}}` its title, `{{Author}}` its author and `{{Organization}}` its organization (5.13; each empty if it has none), and `{{Bar}}` a `|` that does not split the line. A line is split into its parts first, and its fields are filled in after, so nothing a field is filled in with (a title with a `|` in it, say) splits the line either. A field of no such name is printed as it is written; there is no escape for a literal recognized field name such as `{{Bar}}` or `{{Page}}`.

```steam
.pagestyle Header=Sales {{Bar}} Q3|{{Date}}
.pagestyle Footer=page {{Page}} of {{Pages}}
```

The header has two parts: `Sales | Q3` at the left, and the date at the right.

A `.pagestyle` is laid over the application's page style, as a style's definition is (5.10).
A key left out is the application's, and so is one whose value cannot be used. An empty
`Header`, `Footer`, `FirstHeader`, `FirstFooter`, `EvenHeader` or `EvenFooter` says there is
none. A document without a `.pagestyle` has the application's page style. The format has no
page style of its own: the application decides what its page style is. A plain one prints no
header, and the footer `Page {{Page}} of {{Pages}}` in the middle, in a small sans-serif font
(9 points, a dark gray such as `#555555`).

A page style can have many keys, so it may be written in several lines: **the `.pagestyle`
lines of a file combine** into the document's one page style, key by key, in the order they
stand. Where two give the same key, the later wins, as with `.paragraph` (3.3). They are
definitions (3.3), and a writer puts them after the `.documentstyle`. It writes only the keys
whose values are not the application's, in up to three lines, in this order, leaving out a
line that would have no key:

1. **The page:** `Paper`, `Orientation`, `Margin`, `FirstPageNumber`, `DifferentFirstPage`, `DifferentEvenPages`, `FootnoteFormat`, `EndnoteFormat` and `FootnoteRestart`.
2. **The headers:** `Header`, `FirstHeader`, `EvenHeader`, `HeaderAlign` and the four
   `HeaderFont` keys.
3. **The footers:** `Footer`, `FirstFooter`, `EvenFooter`, `FooterAlign` and the four
   `FooterFont` keys.

A stylesheet file may carry `.pagestyle` lines too, for the documents that take their styles from it. A document uses the stylesheet's only if its own file has no `.pagestyle` line carrying a valid key, wherever they stand (5.19). Consequently, when a writer modifies one page-style property on a document linked to a stylesheet via `.styles`, writing any `.pagestyle` line sets aside the stylesheet's entire page style, so the writer MUST write out every page-style key that differs from the application's defaults (including keys inherited from the stylesheet). `.pagestyle` lines in a file read with `.include` describe that file, and are not read (5.18).

```steam
.pagestyle Paper=A4, Orientation=Landscape, DifferentFirstPage=True
.pagestyle Header={{Title}}|{{Date}}, FirstHeader=
.pagestyle Footer=page {{Page}} of {{Pages}}, FirstFooter=Draft, FooterAlign=Right, FooterFontStyle=I
```

These three lines are one page style, written as a writer writes it. The pages are A4, on
their side. Every page but the first has the document's title at the left of its header and
the date at the right, and `page 3 of 7` (say) at the right of its footer, in italics. The
first page has no header, because its value is empty, and `Draft` at the right of its footer.
The rest (the fonts' names, sizes and colors, and whether the headers are bold or italic) is
the application's.

### 5.22 `.input` and `.value`

A form field in the line: a box to type in, a list to choose from, or a
check box, which whoever reads the document fills in. What was filled in
belongs to the document, and is written the next time the file is.

```text
.input Offset=n, Kind=Text|TextArea|CheckBox|Choice, Name=text,
       Value=text, Width=length, Height=length,
       VerticalAlign=Baseline|Middle|Top, Lines=n, Choices=text,
       Placeholder=text, ReadOnly=True|False, ToolTip=text
.value text
```

`.input` is the shorthand of `.object Type=Input` (5.7): an object in the
next paragraph, at `Offset` (`0` if the key is left out), whose placeholder
is a period like any object's. A writer writes `.input`, and leaves `Offset`
out when it is `0`.

- **Kind** (name; default `Text`): `Text`, a text box for a line of text;
  `TextArea`, a box for several lines; `CheckBox`, a check box; `Choice`, a
  drop-down list. A field whose `Kind` is left out is a text box. A reader
  keeps a field of another kind, with its keys, as an object of a type it
  does not know. A writer always writes `Kind`, so that the kind is plain
  to read.
- **Name** (text): what the field is called, which tells it from the
  others when the filled-in form is read.
- **Value** (text): what was filled in: the text typed, or the choice made,
  as it reads (empty for none). For a check box it is `True`, `False` or
  `Unknown` (not answered yet), as a check box's `Checked` is (5.7). Left
  out, or none of these, it is `Unknown`. A writer always writes it for a
  check box. A text area's value of more than one line is written as
  `.value` lines instead (below).
- **Width** (length, greater than `0`): how wide the box or list is; the application's own width if the key is left out.
- **Height** (length, greater than `0`): how tall the field is, where a fixed height applies (such as a `CheckBox`, 5.7, or a single-line field; a `TextArea` uses `Lines`); the application's own height if the key is left out.
- **VerticalAlign** (`Baseline`, `Middle` or `Top`): where the field sits on its line relative to the surrounding text, as for an image or check box (5.7); `Middle` is the default for `CheckBox`, and an application may ignore it for kinds where it does not apply.
- **Lines** (integer, greater than `0`): how many lines a text area shows; `3` if the key is left out. Its value may have more.
- **Choices** (text): a list's choices, separated by `|`. A `|` that is part of a choice is written as the field `{{Bar}}`, in any case and with optional spaces or tabs inside the braces, as in a header (5.21). It is the only field a choice has: any other text between double braces is part of the choice, and there is no escape for a literal `{{Bar}}`. A writer writes `{{Bar}}` for every `|` in a choice. The choice made, in `Value`, is written as it reads, with `|` itself.
- **Placeholder** (text): hint text shown inside a `Text` or `TextArea` field when its value is empty. Left out, no placeholder. Ignored on other kinds.
- **ReadOnly** (boolean; default `False`): when `True`, the field's value is displayed but cannot be edited by the reader (for example, in a finalized form). A writer leaves it out when `False`.
- **ToolTip** (text): shown when the pointer rests on the field.

A check box field is the same object as a check box (5.7). Its Value is the
other's Checked, with the same default, `Unknown`.

**`.value`.** A directive is one line, and a value cannot hold a line ending (3.1), so a text area's value of several lines is written as `.value` lines, one for each of its lines, directly after the `.input` (or `.object Type=Input, Kind=TextArea`, 5.7), with no other directive or definition between them. The text of a `.value` is inert, as in 5.13: everything after the name and the one space or tab that separates it (an equals sign, as in 3.1, is accepted too), up to the end of the line, with commas, quotes and leading spaces included. Because the separator before inert text is a single space or tab, or an equals sign, `.value=text` has the text `text`, and `.value =text` has the text `=text`. A `.value` with no text is an empty line. The `.value` lines directly after an `.input` of kind `TextArea` are its value, joined with line breaks. They are part of the `.input`, as data lines are part of a block (3.5), and go wherever it goes. A `.value` anywhere else is an unknown directive (3.4).

A writer writes a value that has line breaks as `.value` lines, and leaves
out the `Value` key; it writes any other value as the `Value` key. If an
`.input` has both, the `Value` key wins, and the `.value` lines are kept as
unknown directives (3.4). A program that changes the value without knowing
`.value` writes the `Value` key and keeps the old lines, and this way its
change is not undone.

A file that cannot hold form fields gets what was filled in: the text, or
a box drawn checked or not. A web page gets the fields themselves.

```steam
.input Offset=6, Kind=Text, Name=FirstName, Value=Jane, Width=200
Name: .
.input Kind=TextArea, Name=Address, Lines=3
.value 1 Main St
.value Springfield, IL 62701
..
.input Kind=CheckBox, Name=Agree, Value=Unknown
.. I agree
.input Offset=6, Kind=Choice, Name=Size, Choices=S|M|L, Value=M
Size: .
.input Offset=11, Kind=Choice, Name=Separator, Choices="Comma (,)|Bar ({{Bar}})|Tab", Value=Bar (|)
Separator: .
```

The first and the last two fields stand in a line of text, after its
label. The other two begin their lines, so their placeholder is written
`..` (2.5.1): the text area is a paragraph of its own, and the check box
has its label after it. The address is two lines, `1 Main St` and
`Springfield, IL 62701`. The comma in the second needs no quotes, because
the text of a `.value` is taken as it stands. The check box has not been
answered yet, as it would be with no `Value` at all; a writer writes
`Value=Unknown` all the same, so that the state is plain to read. The last
list's choices are `Comma (,)`, `Bar (|)` and `Tab`. Its `Choices` is
quoted because of the comma, and the bar in the second choice is written
`{{Bar}}`. The choice made is written as it reads, `Bar (|)`.

### 5.23 `.tableofcontents`

A table of contents: the document's headings, listed where the line
stands.

```text
.tableofcontents From=n, To=n
```

- **From** (integer, 1 to 6): the shallowest level of heading listed
  (`OutlineLevel`, 4.2); `1` if the key is left out. `From=2` leaves out
  the first level, such as a document's title.
- **To** (integer, 1 to 6, not less than From): the deepest level listed;
  `6`, the deepest there is, if the key is left out.

A value outside those is as though the key were left out.

It stands on a line of its own where a paragraph can stand (including at the very start or very end of the document), not among a paragraph's pending directives (3.3) nor inside a table. A reader shows **a paragraph for each visible heading of the document** there (5.6; headings whose `Hidden` or `OmitFromTOC` property is `True`, 4.2, are omitted), of the levels it lists, in the document's order. Each paragraph is the heading's text as it reads, and **a link to that heading**, whose target is `#` and the heading's name (*Heading names*, 5.6). It goes to the heading even where an anchor has the same name, which a link written in the file would go to instead. A heading with no name (5.6) is listed without a link. Each is in the style of its level counted from the shallowest heading actually listed (not from `From`): `TOC` for the shallowest listed level, `TOC 2` to `TOC 6` for the deeper ones (an application's own styles of those names, based on `TOC`, unless the file defines them). **A heading just before the `.tableofcontents`** (the paragraph before it, if it is a heading; non-paragraph lines such as definitions, `.note`, or unknown directives between them do not break this) is the table's own title, and is not listed. A table with no heading to list has one paragraph that says so, in `TOC`.

The paragraphs are made of the headings, not read: they are **not edited by hand**, and they follow the headings as the document changes. They are not headings themselves, whatever their style, and have no names. **A writer writes the `.tableofcontents` line, never its paragraphs**, and the style in effect (5.3) goes on past it as though it were not there; a `.tableofcontents` clears active numbered list counters (4.2). One in a file that `.include` reads is not read (5.18): it belongs to that file when opened on its own, like its `.pagestyle`, and is left out if the included text is written into the document.

```steam
.style Heading 1
Annual report
.tableofcontents From=2
.style Heading 2
Results
.style Heading 3
Sales
.style Heading 2
Outlook
.style Heading 3
Sales
.style *
.paragraph OutlineLevel=2, FontStyle=B
Appendix
.style Heading 2
.paragraph OutlineLevel=0
Notes for the printer
```

The table lists `Results`, `Outlook` and `Appendix` in `TOC`, and each
`Sales` in `TOC 2`. Its links go to `#results`, `#sales`, `#outlook`,
`#sales-1` and `#appendix`: the second `Sales` would have the first one's
name, and so gets `-1`. `Appendix` is a heading of the second level because
its own `.paragraph` makes it one, though its style is the default style.
`Notes for the printer` is not a heading, because its `.paragraph` takes
away the level its style gives: it is not listed, and has no name.
`Annual report`, the title, is not listed, but it still has a name,
`annual-report`, and a link can go to it.

### 5.24 `.footnote` and `.footnotedef`

A footnote or endnote: an inline reference mark in a paragraph (`.footnote`), paired with a content block (`.footnotedef` ... `.end Footnote`) holding the note's body paragraphs.

```text
.footnote Offset=n, ID=name, Kind=Footnote|Endnote, Mark=text
.footnotedef ID=name, Kind=Footnote|Endnote
<paragraphs and directives>
.end Footnote
```

**`.footnote`** is the shorthand of `.object Type=Footnote` (5.7): an object in the next paragraph at `Offset` (`0` if the key is left out), whose placeholder is a period like any object's (5.7). A writer writes `.footnote`, and leaves `Offset` out when it is `0`.

- **Offset** (integer): the position of the placeholder, as in 5.7; `0` if left out.
- **ID** (name, required): identifies the `.footnotedef` that holds the note's body (compared without regard to case).
- **Kind** (`Footnote` or `Endnote`; default `Footnote`): `Footnote` places the note at the bottom of the page (or in a footnote area in non-paged views); `Endnote` places it at the end of the document. A writer leaves `Kind` out when it is `Footnote`, and writes `Kind=Endnote` for an endnote.
- **Mark** (text, optional): an explicit reference symbol (such as `*` or `†`) shown in place of the automatic number. A reference with `Mark` does not advance the automatic counter.

**`.footnotedef`** opens a content block (3.5) that defines the body of a footnote or endnote, closed by `.end Footnote` (case-insensitive).

- **ID** (name, required): matches the `.footnote` that refers to it. Unique among `.footnotedef` blocks in the document (case-insensitive); if an `ID` appears twice, the first definition is used and the later one is kept as unknown (6).
- **Kind** (`Footnote` or `Endnote`; optional): if given on `.footnotedef` and omitted on `.footnote`, supplies the note's kind; if both give `Kind` and disagree, `.footnote`'s `Kind` wins. A writer writes `Kind=Endnote` on both `.footnote` and `.footnotedef` for endnotes, and omits `Kind` on both for footnotes.

**Body, scope, and restrictions.** The lines between `.footnotedef` and `.end Footnote` are ordinary STEAM paragraphs and directives (`.style`, `.paragraph`, `.attribute`, `.link`, `.object`, `.border`, `.anchor`, `.horizontalrule`, `.table`, `.language`, `.note`, and so on). A `.footnotedef` holds at least one paragraph (an empty `.footnotedef` ... `.end Footnote` contains one empty paragraph).

- **Scope isolation.** Like a table (5.9), a `.footnotedef` block leaves the document's style in effect (5.3), language in effect (5.13), and numbered list counters (4.2) untouched. Inside the block, paragraphs with no `.style` use the `Footnote` style (for footnotes) or `Endnote` style (for endnotes), inherit the language in effect before the block unless overridden by a `.language` inside it, and have their own independent list-counter scope. Paragraphs inside a `.footnotedef` are never headings (regardless of `OutlineLevel`): they have no `#heading-name` (5.6) and are omitted from `.tableofcontents` (5.23).
- **What may not stand inside `.footnotedef`.** Notes do not nest: a `.footnotedef` or `.footnote` inside a `.footnotedef` is ignored and kept as unknown (6). A `.tableofcontents` inside a `.footnotedef` is likewise ignored and kept; `.pagebreak` and `PageBreakBefore=True` are ignored for pagination (kept in the file, as in table cells). Document header directives (`.steamdoc`, `.producer`, `.title`, `.author`, `.organization`, `.keywords`, `.comment`) and definitions (`.styledef`, `.image`, and so on) belong outside `.footnotedef`.
- **Placement and writing.** A `.footnotedef` is a definition (3.3) and may stand anywhere between paragraphs in the file, except inside a `.table` or between an `.input` of kind `TextArea` and its `.value` lines (5.22). A writer writes all `.footnotedef` blocks after the document's paragraphs and before `.image` blocks, in the order the notes are referenced in the document. Because the lines inside `.footnotedef` are ordinary text lines, plain-text extraction (2.7) naturally keeps note text at the end of the output.
- **Includes and stylesheets.** A `.footnotedef` in an `.include` file is read with that file (5.18); a `.footnotedef` in a `.styles` file is not read (5.19).
- **Missing or unused definitions.** A `.footnote` whose `ID` has no `.footnotedef` still displays its reference mark (with an empty or placeholder note body). A `.footnotedef` that no `.footnote` refers to is not displayed, and a reader SHOULD keep it so saving does not lose work.

**Numbering and built-in styles.** Footnotes and endnotes keep separate automatic counters, numbered in document order (the order their `.footnote` references appear, including inside table cells in row order). Formatting follows `.pagestyle`'s `FootnoteFormat` (default `Decimal`: `1, 2, 3`), `EndnoteFormat` (default `LowerRoman`: `i, ii, iii`), and `FootnoteRestart` (`Document` default, or `Page` on paged output, 5.21). Reference marks in the text and before each note body are drawn in the character style `Footnote Reference` or `Endnote Reference` (typically superscript); note paragraphs without a `.style` use the paragraph style `Footnote` or `Endnote`. All four styles follow the implicitly-used style rule of 5.10 (written only if customized).

```steam
.footnote Offset=18, ID=fn1
Sales rose sharply. this quarter.
.footnote Offset=29, ID=en1, Kind=Endnote
See the appendix for methods..

.footnotedef ID=fn1
.link Offset=4, Length=15, Target=https://example.com
See the full report for details.
.end Footnote
.footnotedef ID=en1, Kind=Endnote
Survey conducted in September 2026.
.end Footnote
```

The first paragraph carries footnote `1` right after `sharply`, whose body holds a link on `the full report`. The second carries endnote `i` right after the sentence's period (the first `.` at offset 28 is the sentence period, and the second `.` at offset 29 is the object placeholder).

---

## 6. Reading defensively

A reader SHOULD open every file it can make sense of. A file with a defect
is not rejected: the reader makes the best of the defect, and does not lose
what it cannot use. In particular:

- **A directive it cannot interpret** (malformed, or missing a required
  key) is ignored and kept, as an unknown directive is (3.4). A key with a
  value that does not fit its type is ignored, and the rest of the
  directive still applies.
- **A `.steamdoc` that is not the first line of the file, or a second
  one,** is not valid: it is ignored and kept, as an unknown directive is,
  and the first line's `.steamdoc`, if there is one, remains the file's
  version. **A missing `.steamdoc`** is not a defect (5.1).
- **A `.producer` with no Name** is ignored and kept. One whose Time is
  missing or is not a timestamp counts as the oldest. One with no Version
  is used as any other is, and is kept as it is; a program that writes an
  entry always gives it a Version.
- **A range** that reaches past the end of its paragraph is cut off there; one that starts past the end is ignored (except a zero-length `.anchor` at `Offset` equal to the paragraph's length, which marks the very end of the paragraph, 5.16).
- **A negative `Offset` or `Length`** is an integer, but no position, and no number of positions, is negative. It is ignored as a value that does not fit its type is: as though the key were left out (3.2), so a directive that needs it is ignored and kept, and one that has a default for it (an anchor's `Offset`, say) takes the default.
- **`.object` placeholder binding** runs in two passes so an off-by-one directive does not steal a later directive's exact placeholder. First, each `.object` whose `Offset` holds a period, U+FFFC or ESC that no earlier `.object` has already claimed is bound to that position. Second, each remaining `.object` (whose `Offset` holds none of those, or names an already claimed position) is bound to the *nearest free U+FFFC or ESC in the paragraph* (breaking equidistant ties in favor of the earlier, leftmost position); if there is none, it is bound to *whatever unclaimed character is at its Offset*, if the paragraph has one there (a file mended by hand); otherwise the directive is ignored and kept. (This is how the off-by-one object of the original description, section 8, stays on its U+FFFC.) A rule or a page break at Offset 0 whose paragraph is empty is not such a directive: that paragraph is the rule or the break (5.17, 5.20).
- **A U+FFFC or ESC that no `.object` names** is an object of unknown type.
- **A `.table` with fewer cells after it than it needs** has its missing cells empty. Where the file ends inside a table in a cell, the tables around it end there too, each with its missing cells empty.
- **A `.cell` outside a table, or on a covered cell**, is ignored and kept as an unknown directive (3.4); overlapping or out-of-bounds spans are clamped as 5.9 says. A trailing `.cell` at the end of a file inside an incomplete table applies to that implicit empty cell if uncovered, or is ignored and kept as unknown if covered.
- **A table nested deeper than a reader goes** is shown and kept as 5.9
  says.
- **A `.tableofcontents` inside a table, or among a paragraph's
  directives,** is kept as an unknown directive is (3.4), and lists
  nothing.
- **An `.image` block with no `.end Image`** ends at the end of the file or at the first line that does not start with a single period (that is, any text line, including one that begins with `..`, 2.3), whichever comes first, so that it does not swallow the paragraphs after it.
- **A `.footnotedef` block with no `.end Footnote`** ends at the end of the file, or directly before the next `.footnotedef` or `.image` directive, whichever comes first. A `.footnotedef` inside a `.table` or inside another `.footnotedef`, or a `.footnote` inside a `.footnotedef`, is ignored and kept as an unknown directive (3.4). A `.footnote` whose `ID` has no `.footnotedef` still displays its reference mark (5.24).
- **A picture that cannot be decoded**, or that is missing, is shown as a labeled placeholder (`Alt`, the `.image`'s `Name`, or a linked picture's `Source`).
- **A continuation mark with no text line after it** ends the paragraph
  with its line break kept, as though the empty line that should follow it
  (2.5.2) were there. This holds at the end of the file, and before a
  directive line, which is then read as a directive. Either way the reader
  loses nothing the file says, and a writer writes the paragraph back with
  the empty line after the backslash.
- **A quote with no closing quote, or with more than spaces after its closing quote** (before the next comma, or the end of the line), is not a quote: scanning rewinds to the opening quote and takes the value as it stands, quote characters and all, as far as a bare value goes (to the next comma — even if that comma stood inside the abandoned quotes), or, for a positional value, to the end of the line (3.1).
- **A duplicate definition**: the first is used; later duplicates in the document's own file are kept, as unknown directives are (3.4), while overridden definitions in files read by `.styles` or `.include` remain in those files and are not copied into the document (5.18, 5.19). `.pagestyle` lines are not duplicates of each other: they combine (5.21). **A style that is based on itself**, directly or not, is based on the default style instead, and so is every other style of the cycle (5.10); a character style has no parent instead (5.11).
- **A name that nothing defines** (a style, a table style, a picture) is
  dealt with as the directive that uses it says.

```steam
.attribute Offset=0, Length=99, FontStyle=B
Short.
.attribute Offset=50, Length=2, FontStyle=I
Also short.
.image ID=dot, Type=png
.iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAIAAACQd1PeAAAADElEQVR42mMwmPAAAAKUAaHhKTGeAAAAAElFTkSuQmCC
A line that ends with a continuation mark\
.style Heading 1
Title
```

- `Short.` is bold: the range is cut off at the end of its paragraph.
- The range before `Also short.` starts past its end, and is ignored.
- The picture has no `.end Image`. It ends at the first line that does not start with a single period, so that line is still a paragraph.
- That paragraph's continuation mark is followed by a directive line, so
  the paragraph ends there, with its line break kept, and `Title` is a
  heading. A writer writes the paragraph back with an empty line after the
  backslash.

---

## 7. Security considerations

A STEAM file may come from anywhere, so a reader SHOULD treat it as
untrusted.

- **Pictures** are decoded by the platform's image decoders, with all their history of defects. A reader SHOULD decode with a current decoder, cap the size it accepts, and decode a picture only when it is about to be drawn, never for its size alone (a picture's size is in its header). For **SVG** pictures (`Type=svg` or linked `.svg` files, 5.7 and 5.8), a reader MUST disable script execution and external resource fetches (such as remote stylesheets, images, or XML external entities) and render the SVG strictly as static graphics.
- **Linked pictures** (`Source`) name a file, and the file may be on a
  network share, or a device, or a path outside the document's folder.
  Opening it can leak a credential (a Windows share authenticates as the
  user) or reveal a file. A reader SHOULD load a linked picture only from a
  local path, and only with the user's consent for a path outside the
  document's folder.
- **Included files** (`.include`, `.styles`) name a file as a linked picture does, with the same risks — and greater ones, because a reader accepts any plain-text file regardless of extension or `.steamdoc` header, so an untrusted `.include` can pull an arbitrary local file into the document's paragraphs. A reader SHOULD read an included file or stylesheet only from a local path, only with the user's consent for a path outside the document's folder, SHOULD cap its size, and MAY refuse them altogether in a file it does not trust (it keeps them, 3.4). A file that includes itself, directly or not, would be read without end; a reader tracks the chain of files it is reading and stops at a cycle as soon as it sees one (5.18). A file can also include another many times, and each of those another many times: such a tree has no cycle, and can still grow to millions of copies, so a reader also counts what it brings in, read again or not (5.18).
- **Link targets** are opaque text. A reader MUST NOT act on a target
  without the user's action, and the application, not the file, decides
  what a target means. In particular it MUST NOT run programs or commands
  named by a target without confirmation.
- **Resource use.** Nothing in the format bounds a file: a paragraph can be
  enormous, a table can announce millions of cells, a picture's data can
  run to gigabytes. A reader SHOULD set limits and fail the file, or the
  element, gracefully.

---

## 8. Compatibility with version 1.0, the original description

Everything that the original description's examples show is valid in this
specification and reads as it did, with these differences. (One paragraph
of the second example has an object directive that is off by one position:
`Offset=387` where the placeholder is at 386. Section 6 says how a reader
recovers.)

1. **Line endings.** The original made a bare LF, in a line that ends with
   CR LF, a soft line break. Now CR LF, LF and CR are all the same, and a
   line break inside a paragraph is a backslash at the end of the line
   (2.5.2). A file of version 1.0 that has a bare LF in
   a line will read as more paragraphs than it should; a program that wants
   to read such files converts them first. (Every line of a file that uses
   only LF is a paragraph, as it is in a file that uses CR LF.)
2. **A text line that begins with a period** is now written with two
   (2.5.1). Before, it could not be written at all.
3. **Quoting.** Quotes are now optional and either kind is accepted; the
   original way of quoting each `Key=Value` pair as one string is still
   read (3.1). The separator between a directive's name and its parameters
   may be a space.
4. **The object placeholder** is now the character at an `.object`'s
   Offset, and a writer writes a period; U+FFFC and ESC are still read,
   wherever they are (5.7, and section 6 for an Offset that holds none of
   the three). The original description does not say
   that an object takes a position, but its own sample does.
5. **The scope clause.** The original said that a directive applies to the
   next paragraph "or, if applicable, to the entire document from the point
   of directive onwards". Only `.style`, and `.language` after a paragraph,
   have that scope now, each until the next of its kind (5.3, 5.13);
   definitions are document-wide wherever they stand, and `.table` counts
   its cells (3.3).
6. **Encoding and offsets.** Files are UTF-8, not the ANSI code page, and
   `FontCharset` is ignored. An offset is a position in the decoded text,
   counted in code points (2.6).
7. **`FontSize`** is in points, as the original's examples were, and other
   lengths are in device-independent pixels unless they carry a unit (3.2).
8. **New directives and keys**: every directive but `.style`, `.attribute` and `.object` is new: `.steamdoc`, `.producer`, `.paragraph`, `.link`, `.image`, `.end`, `.table`, `.cell`, `.styledef`, `.charstyledef`, `.tablestyledef`, `.title`, `.author`, `.organization`, `.keywords`, `.language`, `.comment`, `.note`, `.documentstyle`, `.border`, `.anchor`, `.horizontalrule`, `.include`, `.styles`, `.pagebreak`, `.pagestyle`, `.input`, `.value`, `.tableofcontents`, `.footnote` and `.footnotedef`. So are the `Bold`, `Italic`, `Underline`, `Strikethrough`, `UnderlineColor`, `SmallCaps`, `AllCaps`, `Hidden`, `Script`, `Language` and `CharStyle` keys of `.attribute`, and the object types `Image`, `CheckBox`, `HorizontalRule`, `PageBreak`, `Input` and `Footnote`.
9. **A version 1.0 file has no `.steamdoc` and no `.producer`.** A reader
   accepts it (5.1); a program that changes it and writes it back adds
   both.

---

## Appendix A. Grammar summary

This summarizes sections 2 and 3 in the notation of RFC 5234 (ABNF), with
its core rules `ALPHA`, `DIGIT`, `WSP`, `CR`, `LF` and `DQUOTE`. A
character is a Unicode code point, written `%x` and its number. Where the
grammar and the text differ, the text is right.

```text
file            = [ BOM ] *( line EOL ) [ line ]
                  ; a trailing EOL adds no empty line; an empty file
                  ; is one (2.4)
BOM             = %xFEFF
                  ; accepted, not written (2.1)
EOL             = CR LF / LF / CR
                  ; CR LF is one line ending, not two

line            = directive-line / text-line
                  ; inside a data block, a directive line is a data line
directive-line  = "." [ not-period *uchar ]
                  ; a period not followed by another (2.3)
text-line       = [ not-period *uchar / ".." *uchar ]
                  ; the escapes are in 2.5

directive       = "." name [ inert-sep inert
                           / separator [ positional / keyed ] ]
                  ; the directive's name says which (3.1); a
                  ; directive line that is not one is kept (3.4, 6)
name            = ALPHA *( ALPHA / DIGIT )
                  ; any case, written lower case
inert-sep       = WSP / "="
                  ; before an inert text: one WSP, or "=" (5.13)
separator       = *WSP "=" *WSP / 1*WSP
                  ; before positional or keyed parameters (3.1)
inert           = *uchar
                  ; the directives of 5.13 (.note included), and .value
positional      = quoted *WSP / *uchar
                  ; .steamdoc, .style and .end only: trimmed, and
                  ; quoted only if its closing quote ends the line (3.1)
keyed           = [ parameter ] *( "," [ parameter ] )
                  ; trailing commas and empty slots are ignored (3.1)
parameter       = *WSP ( key *WSP "=" *WSP value / quoted / keyless ) *WSP
                  ; a quoted string with no key is Key=Value (3.1);
                  ; with no "=", like keyless, it is the Source of 5.18
key             = ALPHA *( ALPHA / DIGIT / "_" )
value           = quoted / bare
bare            = *bare-char
                  ; trimmed; not starting with a quote
keyless         = 1*keyless-char
                  ; trimmed; not starting with a quote, holding no "="
                  ; (a bare token with "=" that is not key=value is
                  ; malformed, 5.18)
quoted          = DQUOTE *( dq-char / 2DQUOTE ) DQUOTE
                / "'" *( sq-char / "''" ) "'"

block           = data-block / content-block
                  ; a run of lines (3.5)
data-block      = image-line EOL *( data-line EOL ) end-image
image-line      = "." "image" separator keyed
data-line       = "." [ not-period *uchar ]
                  ; any single-period line but an end-image (3.4, 3.5)
end-image       = "." "end" separator end-image-name *WSP
end-image-name  = "image" / DQUOTE "image" DQUOTE / "'" "image" "'"
                  ; positional value naming the block, any case (3.1)
content-block   = footnote-line EOL *( line EOL ) end-footnote
                  ; lines inside are ordinary STEAM lines (3.5, 5.24)
footnote-line   = "." "footnotedef" separator keyed
end-footnote    = "." "end" separator end-fn-name *WSP
end-fn-name     = "footnote" / DQUOTE "footnote" DQUOTE
                / "'" "footnote" "'"
                  ; positional value naming the block, any case (3.1)
value-lines     = 1*( EOL "." "value" [ inert-sep inert ] )
                  ; directly after .input Kind=TextArea or
                  ; .object Type=Input, Kind=TextArea (5.22)

uchar           = %x00-09 / %x0B-0C / %x0E-D7FF / %xE000-10FFFF
                  ; any character but LF and CR; writers MUST NOT write
                  ; U+0000 (%x00), which readers may drop or replace (2.1)
not-period      = %x00-09 / %x0B-0C / %x0E-2D / %x2F-D7FF / %xE000-10FFFF
                  ; not "."
bare-char       = %x00-09 / %x0B-0C / %x0E-2B / %x2D-D7FF / %xE000-10FFFF
                  ; not ","
keyless-char    = %x00-09 / %x0B-0C / %x0E-2B / %x2D-3C / %x3E-D7FF
                / %xE000-10FFFF
                  ; not "," or "="
dq-char         = %x00-09 / %x0B-0C / %x0E-21 / %x23-D7FF / %xE000-10FFFF
                  ; not DQUOTE
sq-char         = %x00-09 / %x0B-0C / %x0E-26 / %x28-D7FF / %xE000-10FFFF
                  ; not "'"
```

To read a text line: if it begins with two periods, remove the first. Then
count the backslashes at its end: an odd count means the last is a
continuation mark, and each pair of the others is one backslash; an even
count means each pair is one backslash and there is no continuation.

---

## Appendix B. A complete example

A document in three files, which between them use every directive: the
report, the stylesheet it takes its styles from (and also includes, to
show them), and a chapter it includes.
Each file is shown as a writer writes it: its header first, then its
definitions, and its pictures at the end. `report.steam` and
`house.styles.steam` stand in one folder, and the chapter in the folder
`chapters` inside it.

`report.steam`, the document:

```steam
.steamdoc v2.0
.title Quarterly report
.author Jane Doe
.organization Acme, sales
.keywords sales Q3 forecast
.language en-US
.comment Figures from the September export.
.producer Name=Acme Writer, Version=1.0, Time=2026-09-18T22:34:09Z
.documentstyle Width=800, Align=Center
.charstyledef Name=Emphasis, FontStyle=I, FontColor=#7A2E8E
.styles house.styles.steam
.style Heading 1
Quarterly report
.tableofcontents From=2
.style Heading 2
Summary
.style *
.link Offset=9, Length=7, Target=https://example.com, Title=Example
.attribute Offset=17, Length=8, CharStyle=Emphasis
.attribute Offset=26, Length=6, FontStyle=B, FontColor=Red
Read the company handbook before you start.
.attribute Offset=0, Length=15, FontStyle=B
Sales rose 12%.\
Costs stayed flat.
..and a paragraph that begins with a period.
.object Offset=9, Type=Image, ID=swatch, Width=16, Height=16, VerticalAlign=Middle, Alt=Blue swatch
A swatch . in a line of text.
.object Offset=0, Type=Image, Source=pics/banner.png, Sizing=FillWidth, Height=60, Alt=Banner
.link Offset=0, Length=1, Target=https://example.com, Title=Example home page
..
.paragraph Align=Center, Margin=24 0 0 0
A centered paragraph, indented on the left.
.horizontalrule Thickness=1, Color=#D9DCE1
..
.pagebreak
..
.include chapters/figures.steam
.input Offset=13, Kind=Text, Name=Reviewer, Width=200
Reviewed by: .
.input Kind=TextArea, Name=Notes, Lines=2
.value Checked against the September export.
.value No changes needed.
..
.style Heading 2
House styles
.style *
.footnote Offset=25, ID=fn1
The styles of this report., as its stylesheet shows them:
.include house.styles.steam
.style *
.note Review figures with finance before sending.
.custom A directive this specification does not define, kept in place.
.border Side=T, Color=#D9DCE1, Style=Dashed
The last paragraph.
.footnotedef ID=fn1
Styles may be overridden in the report itself.
.end Footnote
.image ID=swatch, Type=png, Name=swatch.png
.iVBORw0KGgoAAAANSUhEUgAAAAgAAAAICAYAAADED76LAAAAAXNSR0IArs4c6QAAAARnQU1BAACx
.jwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAAXSURBVChTYzSY8OA/Ax7AhC6ADoaHAgC1cgKv
.1W0k7wAAAABJRU5ErkJggg==
.end Image
```

`house.styles.steam`, the stylesheet: its definitions, and after them
paragraphs that show its styles to whoever opens it on its own (5.19):

```steam
.steamdoc v2.0
.producer Name=Acme Writer, Version=1.0, Time=2026-09-01T09:00:00Z
.pagestyle Paper=Letter
.pagestyle Header={{Title}}|{{Date}}
.pagestyle Footer=page {{Page}} of {{Pages}}
.styledef Name=*, FontName=Segoe UI, FontSize=11
.styledef Name=Heading 1, Next=*, FontSize=20, FontStyle=B, OutlineLevel=1
.styledef Name=Heading 2, BasedOn=Heading 1, FontSize=15, OutlineLevel=2
.styledef Name=List Bullet, Margin=24 0 0 0, ListKind=Bullet
.styledef Name=Table Header, FontStyle=B, BackColor=#F0F2F5
.charstyledef Name=Hyperlink, FontColor=#0563C1, FontStyle=U
.charstyledef Name=Emphasis, FontStyle=I
.tablestyledef Name=Plain, Margin=0 4 0 4, BorderThickness=1, ColumnLineThickness=1, RowLineThickness=1, BorderColor=#D9DCE1, CellPadding=3 1 3 1
.style Heading 1
Heading 1
.style Heading 2
Heading 2
.style *
The default style: Segoe UI at 11 points.
.attribute Offset=8, Length=8, CharStyle=Emphasis
.link Offset=24, Length=9, Target=https://example.com
Text in Emphasis, and a hyperlink.
.style List Bullet
An item of a bulleted list.
.table Columns=2, Rows=2, TableStyle=Plain, HeaderCellStyle=Table Header
Table Header
in the Plain table style
A cell
Another cell
```

`chapters/figures.steam`, the chapter:

```steam
.steamdoc v2.0
.title Figures for the third quarter
.language en-GB
.producer Name=Acme Writer, Version=1.0, Time=2026-09-17T16:20:00Z
.style Heading 2
Figures
.style List Bullet
.link Offset=22, Length=9, Target=#total
Apples and pears: see the total.
Plums: none this quarter.
.style *
.object Offset=0, Type=CheckBox, Checked=True
.. Counted twice
.table Columns=3, Rows=4, TableStyle=Plain, HeaderCellStyle=Table Header, ColumnAlign=Left Right Right, ColumnWidth=auto 80 80
Item
Qty
Price
Apples
3
1.20
Pears
2
0.95
.cell ColSpan=2
Subtotal

5.50
.anchor ID=total, Length=5
Total: 5 pieces, for 5.50.
```

A reader that opens `report.steam` reads it as follows.

- It reads `house.styles.steam` where the `.styles` line stands,
  `chapters/figures.steam` where the first `.include` stands, and
  `house.styles.steam` again where the second stands (5.18, 5.19). The
  `.steamdoc` and `.producer` lines of those files describe them, and are
  not read. Nor is the chapter's `.title`: the report's title is still
  `Quarterly report`, in the pages' headers too.
- Through `.styles` it reads only the stylesheet's definitions (5.19). Its
  paragraphs, from `Heading 1` to `Another cell`, and the `.style`,
  `.attribute`, `.link` and `.table` lines in front of them, do not come in
  there, and its last `.style List Bullet` does not change the style in
  effect after the `.styles` line.
- Through `.include`, near the end, it reads the same file as an included
  file (5.18), and that brings what `.styles` left out. The difference
  between the two lines is the whole of what they bring:
  - **The paragraphs come in.** The samples, from `Heading 1` to
    `Another cell`, are paragraphs of the report after `The styles of this
    report…`, with their own formatting, link and table.
  - **The `.style` lines count.** The samples have the styles their lines
    give them, and the last, `.style List Bullet`, comes out of the
    included file as the style in effect does. So the report writes
    `.style *` after the `.include`, or `The last paragraph.` would be a
    list item.
  - **The definitions change nothing.** The report has read them already,
    through `.styles`, and the first definition of a name is the one used
    (5.10). So the sample `Emphasis` is purple in the report, as the
    report's own definition says, though it is plain italic in the
    stylesheet on its own.
  - **The page style is not read again.** A file read with `.include`
    describes its own pages, not the report's (5.18). The report's pages
    still have the stylesheet's page style, which came in through `.styles`.
  - **The headings are the report's.** The samples `Heading 1` and
    `Heading 2` are headings of the report like any others, named
    `heading-1` and `heading-2`, and the table of contents lists the second
    (below).
  - **It is not a cycle.** The same file read twice, in two places, is a
    repeat, and each `.include` and `.styles` counts toward the reader's
    limit (5.18).

  The stylesheet has no `.language`, so the samples are in the language in
  effect where the `.include` stands, the report's `en-US`.
- The chapter's `.language` is read, as the language of the paragraphs it
  brings (5.18). `Figures`, its list, its table and its total are in
  British English, `en-GB`, and a spelling checker checks them so; the
  report's own paragraphs are in the report's language, `en-US`.
- The report's own `Emphasis` comes before the `.styles` line, and the first definition of a name is the one used (5.10), so `handbook` is purple as well as italic. Every other style comes from the stylesheet, `*` being the document's default style (5.10). So does the page style: each page is printed with the report's title and the date above it, and its number below.
- The table of contents lists the headings of the second level:
  `Summary`, `Figures`, `House styles` and the sample `Heading 2`, with
  links to `#summary`, `#figures`, `#house-styles` and `#heading-2` (5.6).
  `Quarterly report`, its title, and the sample `Heading 1` are of the
  first level, and are left out (`From=2`). `Figures` and `Heading 2` come
  from included files, and are headings of the document like any other.
- The page break puts the chapter on a new page. The link in the chapter's
  list goes to the anchor on `Total`, in the same chapter. The chapter's
  `.style *` ends the list, and the style in effect comes out of the
  chapter into the report (5.18), so `Reviewed by: .` has the default style
  without a `.style` of its own. The `.style *` after `Summary` is what
  gives the paragraphs after that heading the default style: `Heading 1`'s
  `Next=*`, which `Heading 2` inherits, only tells an editor what Enter
  makes after a heading (5.3).
- The `.note` line is an in-place file comment, kept where it stands (5.13), and the `.custom` line is a directive this specification does not define, also kept where it stands (3.4).
- The `.footnote` reference places footnote `1` after `The styles of this report`, paired with the `.footnotedef` block before `.image` (5.24).
- The picture `pics/banner.png` is linked, not held in the report: it is a
  fourth file, not shown here.

Read so, the report is this one document:

```steam
.steamdoc v2.0
.title Quarterly report
.author Jane Doe
.organization Acme, sales
.keywords sales Q3 forecast
.language en-US
.comment Figures from the September export.
.producer Name=Acme Writer, Version=1.0, Time=2026-09-18T22:34:09Z
.documentstyle Width=800, Align=Center
.charstyledef Name=Emphasis, FontStyle=I, FontColor=#7A2E8E
.pagestyle Paper=Letter
.pagestyle Header={{Title}}|{{Date}}
.pagestyle Footer=page {{Page}} of {{Pages}}
.styledef Name=*, FontName=Segoe UI, FontSize=11
.styledef Name=Heading 1, Next=*, FontSize=20, FontStyle=B, OutlineLevel=1
.styledef Name=Heading 2, BasedOn=Heading 1, FontSize=15, OutlineLevel=2
.styledef Name=List Bullet, Margin=24 0 0 0, ListKind=Bullet
.styledef Name=Table Header, FontStyle=B, BackColor=#F0F2F5
.charstyledef Name=Hyperlink, FontColor=#0563C1, FontStyle=U
.tablestyledef Name=Plain, Margin=0 4 0 4, BorderThickness=1, ColumnLineThickness=1, RowLineThickness=1, BorderColor=#D9DCE1, CellPadding=3 1 3 1
.style Heading 1
Quarterly report
.tableofcontents From=2
.style Heading 2
Summary
.style *
.link Offset=9, Length=7, Target=https://example.com, Title=Example
.attribute Offset=17, Length=8, CharStyle=Emphasis
.attribute Offset=26, Length=6, FontStyle=B, FontColor=Red
Read the company handbook before you start.
.attribute Offset=0, Length=15, FontStyle=B
Sales rose 12%.\
Costs stayed flat.
..and a paragraph that begins with a period.
.object Offset=9, Type=Image, ID=swatch, Width=16, Height=16, VerticalAlign=Middle, Alt=Blue swatch
A swatch . in a line of text.
.object Offset=0, Type=Image, Source=pics/banner.png, Sizing=FillWidth, Height=60, Alt=Banner
.link Offset=0, Length=1, Target=https://example.com, Title=Example home page
..
.paragraph Align=Center, Margin=24 0 0 0
A centered paragraph, indented on the left.
.horizontalrule Thickness=1, Color=#D9DCE1
..
.pagebreak
..
.language en-GB
.style Heading 2
Figures
.style List Bullet
.link Offset=22, Length=9, Target=#total
Apples and pears: see the total.
Plums: none this quarter.
.style *
.object Offset=0, Type=CheckBox, Checked=True
.. Counted twice
.table Columns=3, Rows=4, TableStyle=Plain, HeaderCellStyle=Table Header, ColumnAlign=Left Right Right, ColumnWidth=auto 80 80
Item
Qty
Price
Apples
3
1.20
Pears
2
0.95
.cell ColSpan=2
Subtotal

5.50
.anchor ID=total, Length=5
Total: 5 pieces, for 5.50.
.language *
.input Offset=13, Kind=Text, Name=Reviewer, Width=200
Reviewed by: .
.input Kind=TextArea, Name=Notes, Lines=2
.value Checked against the September export.
.value No changes needed.
..
.style Heading 2
House styles
.style *
.footnote Offset=25, ID=fn1
The styles of this report., as its stylesheet shows them:
.style Heading 1
Heading 1
.style Heading 2
Heading 2
.style *
The default style: Segoe UI at 11 points.
.attribute Offset=8, Length=8, CharStyle=Emphasis
.link Offset=24, Length=9, Target=https://example.com
Text in Emphasis, and a hyperlink.
.style List Bullet
An item of a bulleted list.
.table Columns=2, Rows=2, TableStyle=Plain, HeaderCellStyle=Table Header
Table Header
in the Plain table style
A cell
Another cell
.style *
.note Review figures with finance before sending.
.custom A directive this specification does not define, kept in place.
.border Side=T, Color=#D9DCE1, Style=Dashed
The last paragraph.
.footnotedef ID=fn1
Styles may be overridden in the report itself.
.end Footnote
.image ID=swatch, Type=png, Name=swatch.png
.iVBORw0KGgoAAAANSUhEUgAAAAgAAAAICAYAAADED76LAAAAAXNSR0IArs4c6QAAAARnQU1BAACx
.jwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAAXSURBVChTYzSY8OA/Ax7AhC6ADoaHAgC1cgKv
.1W0k7wAAAABJRU5ErkJggg==
.end Image
```

Each line that read another file has become what it brought, and the rest
is the report as it stands:

- **`.styles house.styles.steam`** has become the stylesheet's
  definitions: its page style, which is the report's because the report has
  none of its own, and its styles but `Emphasis`, which the report defines
  first. Its sample paragraphs, and the lines in front of them, are not
  there.
- **`.include chapters/figures.steam`** has become the chapter, between a
  `.language en-GB` and a `.language *`, which keep its language to its
  own paragraphs. Its header is not there, and so neither is its title.
- **`.include house.styles.steam`** has become the stylesheet's sample
  paragraphs, from `Heading 1` to `Another cell`, with the lines in front of
  them. Its header and its page style are not there, and nor are its
  definitions: the report has read them already, and the first definition
  of a name is the one used.

This is what a reader reads, not what a writer writes. A writer that saves
the report without changing what the stylesheet and the chapter brought
writes the `.styles` line and both `.include` lines again, and never writes
those two files.

---

## Appendix C. Notes for editor applications (informative)

How an editor's document model can map onto STEAM. None of this is
required; it is what has been found to work.

- **Text.** A paragraph is a list of runs, and its decoded text (2.6) is
  the text of its runs one after another. A line break can be held as
  U+2028 and an object as a run whose text is U+FFFC, so that positions in
  the file are positions in the runs. A model that counts in UTF-16 code
  units converts each `Offset` and `Length`: a character outside the Basic
  Multilingual Plane is one position but two code units.
- **Character formatting.** The direct formatting of a range
  (`.attribute`) can be kept as an automatic character style: a style with
  no name that holds exactly what the directive says. Named character
  styles are `.charstyledef`.
- **Links.** A link is a target and a title on a range of runs;
  neighboring runs with an equal link are one link, as in 5.6.
- **Paragraphs.** A paragraph has a style; its direct formatting
  (`.paragraph`) can be kept as an automatic paragraph style based on the
  named one. Named paragraph styles are `.styledef`: a name, the style it
  is based on, the next style, and the properties it sets.
- **Languages.** A paragraph can hold its language with it. A writer
  compares each paragraph's language with the one before and writes a
  `.language` only where it changes (5.13), as it writes `.style` only
  where the style changes.
- **Objects.** A picture, a check box, a horizontal rule, a page break, a form field, and a footnote or endnote reference can all be objects in the text, one position each (5.7). A check box keeps whether it is checked with the document, not in whatever control draws it; a click on it is a change to the document, and one step to undo. A horizontal rule and a page break fill the width of the text, and are written as `.horizontalrule` and `.pagebreak`.
- **Footnotes and endnotes.** An inline footnote or endnote reference (`.footnote`) pairs by `ID` with a `.footnotedef` ... `.end Footnote` content block whose paragraphs use the same paragraph model as the main document (5.24).
- **Tables.** A table (its columns, rows, header rows, styles, column alignments and widths) and one paragraph or table per cell, each knowing its cell and optional span (`.cell`), are `.table`, `.cell` and the cells after them (5.9). Table styles are `.tablestyledef`.
- **Units.** A model that measures in device-independent pixels (1/96
  inch) converts the sizes of fonts, which are in points, by 96 / 72.
- **Includes.** `.include` and `.styles` are read from local files only,
  relative to the folder of the file that names them, as every relative
  path in an included file is (5.18). A stack of the files
  being read finds a cycle the moment it closes, and limits on their size
  and on how many are brought in all (for example 64 MB and 1024 files)
  stop the rest (5.18, section 7). A file included in several places can
  be read once, and its entries used again for each. What each one
  brought is remembered with the document (its paragraphs as a writer
  would write them, the definitions it gave, the entries it kept), so that
  a writer can tell whether it is still as it was read (5.18).
- **View settings.** What only changes how a document is shown, such as
  gutters or a zoom, is a setting of the application, not content of the
  document, and is not written in the file.
- **The layout.** The `Width` and `Align` of `.documentstyle` (5.14) are
  the width of the text and where it sits. A document with neither is
  shown at the application's own layout.
- **The header.** A writer writes `.steamdoc v2.0` and its own
  `.producer` entry (5.2): its name, its version and the time in UTC.
  Because a file that has not been edited stays byte for byte as it was,
  the entry is updated only when the document has changed.
- **The application's stylesheet.** An application can keep its styles in
  a stylesheet file (5.10), such as `default.styles.steam` in its settings
  folder. It reads the file when it starts and lays it over its built-in
  styles; the result is what a new document starts with, what a file's
  definitions are laid over, and what a writer compares a document with.
  If the file is missing the application can write it, with every
  built-in style (the default style among them, so that there is a place
  to change it); a file that cannot be read leaves the built-in styles in
  use, with a message. A style the file defines that the application does
  not have becomes one of the application's, like a built-in one.
