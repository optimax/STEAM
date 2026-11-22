# STEAM: Simple Text Embedding Advanced Markup

**Format specification, version 2.0** · 2026-09-19 · canonical file
extension `.steam`

STEAM is a plain-text format for rich text. A STEAM file is the text of a
document, one paragraph per line, with formatting directives on lines of
their own. This document specifies the format completely.

**Contents**

1. Introduction
2. Files, lines and text
3. Directives
4. Properties
5. Directive reference: `.steamdoc`, `.producer`, `.style`, `.paragraph`,
   `.attribute`, `.link`, `.object`, `.image` and `.end`, `.table`,
   `.styledef`, `.charstyledef`, `.tablestyledef`, `.title`, `.author`,
   `.organization`, `.keywords`, `.language` and `.comment`, `.documentstyle`,
   `.border`, `.anchor`, `.horizontalrule`, `.include`, `.styles`, `.pagebreak`,
   `.pagestyle`, `.input`, `.tableofcontents`
6. Reading defensively
7. Security considerations
8. Compatibility with version 1.0, the original description
- Appendix A. Grammar summary
- Appendix B. A complete example
- Appendix C. Notes for MaxWrite (informative)

---

## 1. Introduction

### 1.1 What STEAM is

STEAM stands for Simple Text Embedding Advanced Markup. A STEAM file is an
ordinary text file. Each line of it is either a line of the document's
text, which is one paragraph, or a *directive*: a line that starts with a
period and says something about the text: how it is formatted, what a word
links to, where a picture goes.

STEAM originated in Optimax's TMaxFormattedMemo component for Delphi from 2011, whose
RichPad editor saved its files in this format. That original design, which
was only ever described informally, is **version 1.0** of STEAM; this
document calls it *the original description*. This document is **version
2.0**, the first complete specification. It replaces the original
description (which remains in the repository history) and extends the
format so that a file can express every feature of the MaxWrite word
processor: character formatting, paragraph and character styles,
hyperlinks, tables and embedded pictures. Section 8 lists every place where
it differs from version 1.0.

### 1.2 Goals

- **Human-readable and editable** in any text editor.
- **Easy to get the plain text out.** Skip the lines that start with a
  period, undo two small escapes (section 2.5), and the text is what is
  left.
- **Rich.** It can hold everything a word processor keeps: fonts, colours,
  styles, links, tables, pictures.
- **Self-contained.** Pictures and style definitions are inside the file.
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
text where a period is, the character a writer puts there (5.7).

---

## 2. Files, lines and text

The **canonical file name extension** of a STEAM file is **`.steam`**, in
lower case. A writer SHOULD give the files it creates that extension, and
offer it in its Save dialogs. A reader MUST NOT insist on it: a file is a
STEAM file because of what is in it, not because of what it is called. The
first line of a canonical file, `.steamdoc` (5.1), also identifies the
format to a program that has to guess.

### 2.1 Encoding

A STEAM file is a sequence of Unicode characters encoded as **UTF-8**. A
writer SHOULD NOT write a byte order mark; a reader MUST accept one. Files
written by the original component are in the system's ANSI code page rather
than UTF-8; a reader MAY fall back to that code page for a file that is not
valid UTF-8.

Text MAY contain any Unicode character except the line-ending characters.
The one control character with a meaning is ESC (U+001B), which the
original description used to mark objects (section 5.7); a reader accepts
it there.

### 2.2 Line endings

A line ending is CR LF, LF or CR. **All three are the same.** A file may
even mix them. A line ending never means anything beyond "this line ends":
in particular a bare LF is not a soft line break (it was one in the
original description).

A writer uses one line ending throughout: the file's own when it edits an
existing file, and the platform's when it creates a new one. The last line
of a file may or may not have a line ending.

### 2.3 Kinds of line

Every line is one of three kinds:

- A **directive line** begins with a period that is not followed by another
  period. A line that is just one period is a directive line.
- A **data line** is a line inside a block, between the directive that
  opens the block and its `.end` line (section 3.5). In this version only
  `.image` opens a block.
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

These are two paragraphs: `.5 of these were sold.` and
`..and then a pause.`. A text line that begins with a single period
followed by something else is not text: it is a directive line (section
2.3).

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

A line that continues a paragraph is a text line like any other: a period
at its start is doubled (2.5.1), and a line that begins with a single
period is not a continuation but a directive (see section 6 for how a
reader recovers).

#### 2.5.3 Nothing else is escaped

Quotes, equals signs, angle brackets, tabs and every other character stand
for themselves in a text line. Leading and trailing spaces are part of the
text.

### 2.6 Decoded text and positions

The **decoded text** of a paragraph is what its text lines say after the
escapes are undone: the leading period of each line that began with two is
removed, each trailing run of backslashes is resolved (2.5.2), and the
lines are joined with U+2028 (LINE SEPARATOR), which stands for the line
break.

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
  directive). **The canonical form of every name is lower case**
  (2026-10-03): a writer writes `.steamdoc`, `.styledef`, `.attribute`. The
  keys and the values are written as they are (`Name=`, `FontSize=`), and a
  line a writer keeps as it was read (an unknown directive, 3.4) keeps its
  case.
- **Separator.** One or more spaces or tabs between the name and the
  parameters. The original form, an equals sign (`.style=Heading 1`), is
  also accepted anywhere, with or without spaces around it. Writers use a
  single space.
- **Parameters.** Every directive takes either one *positional value* or a
  list of *keyed parameters*:
  - `.steamdoc`, `.style` and `.end` take one positional value. The whole
    rest of the line, trimmed, is the value.
  - Every other directive takes keyed parameters, `Key=Value`, separated by
    commas.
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
with a quote character. To quote, it uses `"`, unless the value contains
`"` and not `'`, in which case it uses `'`; a value that contains both
kinds doubles the quote it wraps in.

```steam
.object Offset=3, Type=Image, ID=logo, Alt=Bob's "best" logo
.object Offset=3, Type=Image, ID=logo, Alt='A "big" logo, in colour'
.object Offset=3, Type=Image, ID=logo, Alt="It's a ""big"" logo, in colour"
.link Offset=0, Length=5, Target="https://example.com/a,b", Title=Say hello
```

The first value is bare although it holds both kinds of quote, because a
quote is special only at the start of a value. The other three contain a
comma and so are quoted: the second wraps a value that holds double quotes
in single quotes, the third holds both kinds and so doubles the double
quote it wraps in, and the fourth is a URL with a comma in it.

#### The original quoted form

The original description wrote each parameter as one quoted string that
holds the whole pair. A reader MUST accept it: a quoted string in the place
of a parameter, with no key of its own, is read as `Key=Value`, split at
its first equals sign. A writer MUST NOT write it.

```steam
.attribute="Offset=40","Length=11","FontStyle=B"
.attribute Offset=40, Length=11, FontStyle=B
```

These two lines mean the same.

#### More rules

- If a key is given twice in one directive, the last one wins.
- A reader ignores a key it does not know (and SHOULD keep it, so that
  saving the file does not lose it).
- An unknown directive is kept (section 3.4). A known directive that is
  missing a required key, or has a value that does not fit its type, is
dealt with as section 6 describes.

### 3.2 Types of value

- **Text**: any value.
- **Name**: text, compared case-insensitively (the same letters in any case
  are the same name). Used for styles and picture IDs.
- **Integer**: whole decimal digits, optionally signed: `0`, `12`, `-3`.
- **Number**: an integer, or one with a decimal point: `1.5`, `0.75`. The
  point is always `.`, whatever the reader's locale, and there are no
  thousands separators.
- **Boolean**: `True` or `False`, in any case.
- **Timestamp**: an ISO 8601 date and time, `2026-09-18T22:34:09Z`. A
  writer writes it in UTC, with a trailing `Z` and whole seconds; in that
  form it holds no comma or space, so it is never quoted. A reader also
  accepts a numeric offset (`2026-09-18T22:34:09+02:00`), fractional
  seconds, and a space in place of the `T`.
- **Length**: a number, optionally followed directly by a unit: `px` (a
  device-independent pixel, 1/96 inch), `pt` (1/72 inch), `in`, `cm` or
  `mm`. Without a unit the length is in `px`, except for `FontSize`, which
  is in `pt`, as in the original files.
- **Thickness**: one length (all four sides) or four lengths (left, top,
  right, bottom), separated by spaces: `4`, `0 4 0 4`.
- **Color**: one of the following, without regard to case:
  - `#RRGGBB` or `#AARRGGBB`, hexadecimal; the alpha is first and `FF` is
    opaque. Writers use this form.
  - `$00BBGGRR`, the Delphi form used by the original files: a dollar sign
    and hexadecimal digits, of which the last six are blue, green and red;
    any digits before them are ignored.
  - A colour name of HTML and CSS (`Red`, `Navy`, `Yellow`, `Fuchsia`,
    `Aqua`, ...), or `Transparent`.
  - `WindowText` and `Window`, from the original files: the application's
    default text colour and default background.
- **List**: values separated by spaces (`Left Right Right`).
- **Enumeration**: one of a fixed set of words, in any case.

A value that does not fit its type is ignored as if the key were missing.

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

Directives come in five kinds.

- **Document directives**, `.steamdoc` and `.producer`, describe **the file
  itself**: the version of STEAM it is written in and the programs that
  wrote it. They do not attach to a paragraph. `.steamdoc` must be the
  first line of the file; `.producer` entries follow it (5.1, 5.2).
- **Paragraph directives**, `.style`, `.paragraph`, `.attribute`, `.link`,
  `.object`, `.horizontalrule`, `.pagebreak`, `.input`, `.border` and `.anchor`,
  describe **the next paragraph**: the first paragraph that starts after them. Any number of
  them, in any order, may precede a paragraph. The order matters only
  where ranges overlap (below). A `.style` goes on, too: the paragraphs
  after its own that have none have its style, until the next `.style`
  (5.3).
- **`.table`** describes **the next several paragraphs**: Columns × Rows of
  them, the table's cells.
- **Definitions**, `.image`, `.styledef`, `.charstyledef`,
  `.tablestyledef`, `.documentstyle` and `.pagestyle`, describe **the document**. They
  do not attach to a paragraph, they may appear anywhere between paragraphs
  (even after the place that uses them, and even between a paragraph
  directive and its paragraph), and they do not change which paragraph the
  pending directives belong to.
- **Includes**, `.include` and `.styles`, stand for **the entries of
  another file**, which are read in their place (5.18, 5.19).
- **`.tableofcontents`** stands for **paragraphs made of the document's
  headings**, between the paragraphs it stands between (5.23).

```steam
.style Heading 1
.styledef Name=Heading 1, FontSize=20, FontStyle=B
Quarterly report
.style Normal
An ordinary paragraph.
```

The first `.style` belongs to `Quarterly report`, whatever stands between
them, and the second to the paragraph after it.

**Overlapping ranges.** `.attribute` ranges may overlap, and so may `.link`
ranges. Where two set the same property at the same position, the one that
comes **later in the file** wins, property by property.

```steam
.attribute Offset=0, Length=10, FontColor=Red
.attribute Offset=5, Length=10, FontColor=Blue, FontStyle=B
The quick brown fox jumps.
```

Positions 0 to 4 are red; positions 5 to 14 are blue and bold.

**`.style` more than once** before a paragraph: the last wins.
**`.paragraph` more than once**: they combine, and the later wins where
they set the same property.

**Directives with no paragraph.** Paragraph directives at the very end of a
file, with no paragraph after them, apply to a final empty paragraph.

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
.Note Reviewed by Ann on 2026-09-01
.style Heading 1
Introduction
```

A future directive that carries lines of data MUST begin every one of them
with a period, as `.image` does (3.5). Then an older reader sees those
lines as (unknown) directive lines and keeps them, rather than mistaking
them for paragraphs.

### 3.5 Blocks

A **block** is a directive that is followed by data lines and then `.end`.
In this version there is one, `.image` (5.8).

- The block starts at its directive line and ends at the line `.end Image`
  (the kind named after `.end` is the block's own name).
- Every line between them is a **data line**. A data line starts with a
  period, followed by the data. A reader MUST NOT read a data line as a
  directive.
- A `.end` that closes nothing is an unknown directive.

### 3.6 The longhand of a directive

A directive that takes keys can also be written as an `.attribute` whose
`Type` key names it, with the same other keys:

```text
.attribute Type=Border, Side=B, Width=2
```

is `.border Side=B, Width=2`. This holds for `.paragraph`, `.link`,
`.object`, `.table`, `.styledef`, `.charstyledef`, `.tablestyledef`,
`.documentstyle`, `.pagestyle`, `.border`, `.anchor`, `.horizontalrule`, `.pagebreak` and
`.input` (which are themselves shorthands of an `.object`, 5.17, 5.20 and 5.22), `.include`
and `.styles`. The
shorthand
is more specific, and a writer writes it. An `.attribute` whose `Type`
names anything else is an `.attribute` like any other (and, with no
`Offset` and `Length`, one that cannot be used: it is kept, 3.4).

---

## 4. Properties

Formatting is described with named **properties**. The same names are used
by every directive that formats something, so that a style is a named
bundle of the properties that direct formatting uses.

### 4.1 Text properties

These describe how characters look. They are the keys of `.attribute` and
`.charstyledef`, and are also accepted by `.styledef` and `.paragraph`,
where they describe the paragraph's text.

- `FontName` (text): the font family, such as `Arial Black`.
- `FontSize` (length; the default unit is points).
- `FontStyle`: letters, in any order and any case: `B` bold, `I` italic,
  `U` underline, `S` strikethrough. `FontStyle=BU` is bold and underlined.
- `Bold`, `Italic`, `Underline`, `Strikethrough` (booleans): the same four
  things, written out. Where a style must switch something **off** (a "not
  bold" span inside a heading) only these can say `False`. If a letter and
  a key disagree, the key wins.
- `FontColor` (color): the text colour.
- `BackColor` (color): the shading behind the text of a range. In
  `.styledef` and `.paragraph` it means something else: the band behind the
  **whole paragraph**, edge to edge.
- `UnderlineColor` (color): the colour of the underline; by default the
  text colour.
- `SmallCaps`, `AllCaps` (booleans): letters drawn as small or ordinary
  capitals. The text itself is not changed.
- `Hidden` (boolean): the text takes no space. In `.styledef` and
  `.paragraph` it hides the whole paragraph.
- `Script` (`Normal`, `Subscript` or `Superscript`): the text drawn
  smaller, and lowered below the baseline or raised above it (H₂O, x²).
  `Normal` switches off a script a style gives. It is a property of text
  within a paragraph: only `.attribute` and `.charstyledef` have it, and a
  reader ignores it in `.styledef` and `.paragraph`.
- `Language` (text, 2026-10-02): the language the text is in, as a
  language tag (BCP 47: `en-US`, `fr-FR`, `sr-Latn-RS`), for checking its
  spelling. Text is in the language of its range (`.attribute`, or its
  character style), else in its paragraph's (`.paragraph`, or its style),
  else in the document's (`.language`, 5.13). `Inherit` outside a style
  definition is no language, and is ignored.
- `FontCharset` (integer): from the original files, where it tells the code
  page of a run of text. Text is Unicode now, so a reader ignores it and a
  writer does not write it.
- `CharStyle` (name): the character style to apply. Only `.attribute` has
  it.

### 4.2 Paragraph properties

These describe the paragraph as a box. They are the keys of `.styledef` and
`.paragraph`. A paragraph is a box, as in CSS: outermost is the margin,
then the border, then the padding, then the text.

- `Align` (enumeration): `Left`, `Center`, `Right` or `Justify`.
- `Margin` (thickness): the empty space outside the border. The left and
  right margins are what a word processor calls the indents; the top and
  bottom margins are the space before and after.
- `Padding` (thickness): the space between the border and the text.
- `BorderThickness` (thickness) and `BorderColor` (color): the border. It
  takes its space whatever its colour.
- `FirstLineIndent` (length): how far the first line starts to the right of
  the others; negative makes a hanging indent.
- `LineSpacing` (length): extra space below every line, in addition to the
  font's own line height. Negative pulls the lines closer together.
- `TextHeight` (number): a multiplier on the size the text is drawn at. `1`
  is the size the style says.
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
- `OutlineLevel` (integer): `0` for body text, `1` and up for headings.
- `ListKind` (enumeration): `None`, `Bullet` or `Number`. A paragraph of
  `Bullet` is marked with its `Bullet`, left of its first line; one of
  `Number` with its number in the run of paragraphs of the same style
  that it ends, and a period (`1.`, `2.` ...). The marker is not text of
  the paragraph, and takes no room of its own: the style's left margin
  leaves room for it.
- `Bullet` (text): what a `Bullet` paragraph is marked with, one to four
  characters (a longer value, or an empty one, is ignored); by default a
  black disc of a middle size, `●` (U+25CF).
- `KeepWithNext`, `PageBreakBefore`, `KeepLinesTogether` (booleans):
  pagination.
- `Hidden`, and `BackColor` with the meaning given in 4.1.

An application that does not support a property keeps it in the file and
ignores its effect.

### 4.3 How properties combine

What a stretch of text finally looks like is decided in layers, from the
least to the most specific; a later layer overrides an earlier one property
by property:

1. the application's defaults;
2. the paragraph's style and the styles it is based on, oldest first
   (5.10);
3. the paragraph's `.paragraph` directives;
4. for a stretch of text that is a link, the character style named
   `Hyperlink` (5.6);
5. the range's character style, `CharStyle`, and the styles it is based on;
6. the range's own direct properties, `.attribute` by `.attribute` in file
   order.

A property that no layer sets is the application's default. A style leaves
out a key to inherit it; nothing is written just to spell a default.

---

## 5. Directive reference

### 5.1 `.steamdoc`

Declares the version of STEAM that the file is written in. It is the header
of the file.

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
.producer Name=Optimax MaxWrite, Version=1.0, Time=2026-09-18T22:34:09Z
.style Heading 1
A canonical file starts like this.
```

**Versions.** The major number changes when the format changes in a way
that an older reader cannot cope with; the minor number changes when the
format only gains directives and keys, which an older reader keeps as
unknown (3.4). Version 1.0 is the original design for Delphi, which had no
`.steamdoc`; this specification is version 2.0.

- A writer writes the version of this specification that it implements:
  `.steamdoc v2.0`.
- A reader accepts every file. A file with no `.steamdoc`, or with a lower
  major number, is read by the rules of this specification, which read the
  files of version 1.0 (section 8). A file with the same major number and a
  higher minor number is read as it is: what the reader does not know, it
  keeps. A file with a **higher major number** is read as well as it can
  be, and the reader SHOULD warn the user, before saving it, that parts of
  it may be lost or misread.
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
  `Optimax MaxWrite`. It identifies the producer: entries with the same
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
3. writes the entries of the other producers after it, unchanged, in
   **descending order of Time**: the latest first. Entries with the same
   Time keep their order. An entry with no readable Time comes last, and
   keeps its place among such entries.

So the first `.producer` of a file always belongs to the program that wrote
it last, and the entries after it run backwards through the file's history.
A program never changes another producer's entry, and keeps the keys of it
that it does not know. A program that saves a file without having changed
it SHOULD leave the file exactly as it was, and so leaves the producers
alone.

The entries follow `.steamdoc`, and the document's `.title`, `.author`,
`.organization`, `.keywords`, `.language` and `.comment` lines if it has any
(5.13). A
reader accepts them anywhere between paragraphs (like a definition, they
belong to the document, not to a paragraph), and a writer that updates them
gathers them there.

```steam
.steamdoc v2.0
.producer Name=Optimax MaxWrite, Version=1.0, Time=2026-09-18T22:34:09Z
.producer Name=Example Converter, Version=0.9, Time=2026-09-01T08:00:00Z
```

When Example Converter next writes the file, it puts itself first, and the
other entry follows:

```steam
.steamdoc v2.0
.producer Name=Example Converter, Version=0.9, Time=2026-09-20T10:00:00Z
.producer Name=Optimax MaxWrite, Version=1.0, Time=2026-09-18T22:34:09Z
```

### 5.3 `.style`

Sets the paragraph style of the next paragraph, and of the paragraphs
after it, until the next `.style`: **the style stays in effect**. A style
that names a next style (`Next`, 5.10) gives way to it after one
paragraph, as Enter would: a heading is followed by `Normal` paragraphs.

```text
.style name
```

- **name** (positional; a paragraph style name). The style, defined by
  `.styledef` (5.10) or by the application. Names are compared without
  regard to case. `*` is the document's default style, whatever the
  application calls it (5.10).

A paragraph with no `.style` has the style in effect: what the last
paragraph before it, outside a table, leaves, which is its style's `Next`
when the style names one and its style when it does not; or the
document's default style (5.10) before the first. A reader keeps the style
in effect as it goes, and a
writer writes `.style` only where the style changes: not again for a
paragraph whose style is the one in effect, and `.style *` where a paragraph
goes back to the default style (5.10). If the name is not defined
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

A style name that contains a comma has to be quoted:
`.style "Body, indented"`.

### 5.4 `.paragraph`

Direct formatting for the next paragraph: what a style would say, for this
paragraph only. It overrides the paragraph's style (4.3), which is what the
original description meant by "other formatting directives override the
style defaults".

```text
.paragraph key=value, key=value, ...
```

Keys: any paragraph property (4.2) and any text property (4.1) except
`CharStyle`. All are optional; the ones left out come from the style.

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
Read the Optimax handbook before you start.
```

`Read` is not bold even in a bold style, `Optimax` is bold and navy, and
`handbook` is in the character style `Emphasis`.

### 5.6 `.link`

Makes a range of the next paragraph a hyperlink.

```text
.link Offset=n, Length=n, Target=text, Title=text
```

- **Offset**, **Length** (integers, required): the range, as in 5.5.
- **Target** (text, required): what the link points at: a URL, a file
  path, an identifier. The format does not interpret it, and the
  application decides what activating the link means; but a target that
  starts with `#` names an anchor of the same document (5.16), a file path
  that is not absolute is taken from the folder of the document, and
  `file.steam#name` is the anchor `name` of that file. (MaxWrite opens a
  file it reads in its window, and any other with the program Windows has
  for it. It takes a `#name` that no anchor of the document has to the
  heading whose text gives that name as GitHub names headings: lower case,
  spaces as hyphens, most punctuation left out, so `#getting-started` is
  the heading "Getting Started".)
- **Title** (text, optional): a description, such as a tooltip.

A link is independent of formatting: bold or coloured text inside it,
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
.link Offset=0, Length=1, Target=https://www.optimax.com, Title=Optimax
..
```

### 5.7 `.object`

Places an object in the next paragraph.

```text
.object Offset=n, Type=name, ID=name, key=value, ...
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
like any character, every range directive (a link, a style, a colour)
covers it with no extra syntax, and it counts in every `Offset`.

- **Offset** (integer, required): the position of the placeholder.
- **Type** (name, required): the kind of object. `Image`, `CheckBox`,
  `HorizontalRule` and `PageBreak` are defined here (below). Any other type is defined by
  the application; a reader that does not know a type keeps the directive
  and its keys, and shows the object as a labelled placeholder.
- **ID** (text): for an image, the picture to show (5.8); for another type,
  whatever the application says.

Each `.object` names its own position. A U+FFFC or ESC that no directive
names is an object of unknown type. A directive whose Offset holds neither
a period nor U+FFFC nor ESC, or names a position another `.object` of the
paragraph has already named, is dealt with as section 6 says.

#### Type `Image`

A picture in the line, like a very large character.

- **ID** (name): a picture defined with `.image` (5.8), which may be placed
  any number of times. **Source** (text): the path of a picture file, for a
  *linked* picture. Give exactly one of them; if both are given, ID wins. A
  relative Source is relative to the folder that holds the STEAM file, and
  `/` is the separator writers use (readers accept `\` too). A file that is
  missing or is not a picture is not an error: it is shown as a
  placeholder, labelled with `Alt`.
- **Width**, **Height** (lengths): the size the picture is laid out at. By
  default it is the picture's own size, which a reader takes from the
  picture's header without decoding the picture. If only one is given, the
  other follows the picture's proportions.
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

- **Checked** (boolean, or `Unknown`): whether the box is checked; `False`
  if the key is left out. `Unknown` is neither: a form's box not answered
  yet (5.22). A writer always writes it, so that the state is plain to read.
- **Name** (text): what a form's box is called (5.22); a box without one is
  not a form's (a task list's, say).
- **Width**, **Height** (lengths): the size the box is laid out at. By
  default it is the application's own check box.
- **VerticalAlign** (enumeration): as for an image, but `Middle` is the
  default, which sits the box in the middle of the lowercase letters.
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

A form's check box is the same object written as `.input Kind=CheckBox`
(5.22): `.input Kind=CheckBox, Name=Agree, Value=True` and
`.object Type=CheckBox, Name=Agree, Checked=True` are one box, and either may
be written. A writer writes a box in the form it was read in.

#### Type `HorizontalRule`

A line across the whole width of the line. `.horizontalrule` (5.17) is its shorthand,
which a writer writes, and says what its keys are.

#### Type `PageBreak`

A page break: what follows it starts a new page, where the document is laid out on pages.
`.pagebreak` (5.20) is its shorthand, which a writer writes.

### 5.8 `.image` and `.end`

Defines a picture, with its data inside the file, so that the file is
self-contained. It is a block (3.5).

```text
.image ID=name, Type=name, Name=text
.base64 data
.base64 data
.end Image
```

- **ID** (name, required): what `.object` calls the picture. It is unique
  among the pictures of a file; if it appears twice, the first definition
  is used.
- **Type** (name): the format of the data: `png`, `jpeg`, `gif`, `bmp` or
  `tiff`. A reader SHOULD also accept `jpg` and `tif`, and SHOULD recognise
  the format from the data itself when Type is missing or wrong.
- **Name** (text): the picture's original file name. Informational.

The **data** is the picture file's bytes in base64 (the standard alphabet
of RFC 4648, `=` padding), on the lines between `.image` and `.end Image`.
**Every data line begins with a period**, followed by a piece of the base64
text. Because of the period, the rule for getting the plain text (2.7)
stays "skip the lines that start with a period", and a data line can never
be taken for a paragraph. A writer breaks the data into lines of 76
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

**`.end`** takes one positional value: the name of the block it closes.
`.end Image` closes `.image`.

### 5.9 `.table`

Says that the next paragraphs are the cells of a table.

```text
.table Columns=n, Rows=n, HeaderRows=n, Style=name, HeaderCellStyle=name, CellStyle=name,
       ColumnAlignments=list, ColumnWidths=list, Width=width, Alignment=word
```

(The parameters are written on one line.)

A table is a fixed grid in which **every cell is one paragraph**. The next
Columns × Rows paragraphs after the directive are its cells, in row order:
the first row left to right, then the second, and so on.

- **Columns** (integer, at least 1, required) and **Rows** (integer, at
  least 1, required): the size of the grid.
- **HeaderRows** (integer, `0` to Rows; default `1`): how many rows, from
  the top, are header rows.
- **Style** (name): the table style (5.12). By default, the application's.
- **HeaderCellStyle**, **CellStyle** (names): the paragraph style of a cell
  in a header row, and in a body row, when the cell has no `.style` of its
  own. By default, the default style (5.10), which `*` names.
- **ColumnAlignments** (list of `None`, `Left`, `Center`, `Right`,
  `Justify`): one per column, from the left. A column aligned `None` (and a
  missing one) has no alignment of its own: the paragraphs in it keep their
  own `Align`. Any other alignment replaces the `Align` of the paragraphs in
  it.
- **ColumnWidths** (list of lengths, shares, or `auto`): one per column. A
  fixed width is a length. A share is a number and `*` (`2*`, `1.5*`): the
  columns that are not fixed share the width the fixed ones leave in
  proportion to their shares; `auto` (and a missing entry) is one share,
  `1*`. So `2* 1* 1*` makes the first column as wide as the other two
  together.
- **Width** (a length, or a number followed directly by `%`): how wide the
  table is at most. A length is the most it takes (`Width=400`). A
  percentage, more than `0` and at most `100`, is the part it takes of the
  width it would otherwise have (`Width=50%`): the text's width less the
  table style's left and right margins (5.12). Either way the table is
  never wider than that width. Without it (the default), the table is as
  wide as that width.
- **Alignment** (`Left`, `Center` or `Right`; default `Left`): where the
  table stands in that width when it is narrower, because of its Width or
  because its columns have fixed widths that add up to less. `Center` shares
  what is left over between its two sides.

```steam
.table Columns=3, Rows=3, HeaderRows=1, Style=Plain, HeaderCellStyle=Table Header, CellStyle=*, ColumnAlignments=Left Right Right, ColumnWidths=auto 80 80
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

- A cell is an ordinary paragraph: it may have its own `.style`,
  `.paragraph`, `.attribute`, `.object` and `.link` directives before it.
  An empty line is an empty cell. A line break inside a cell is written as
  it is in any paragraph (2.5.2); a cell can never hold more than one
  paragraph.
- **A table leaves the style in effect (5.3) as it was.** A cell with no
  `.style` has HeaderCellStyle or CellStyle, never the style in effect; a
  cell's `.style` is the cell's alone; and the paragraph after the table
  has the style it would have had without the table.
- Definitions may stand between cells, as anywhere between paragraphs. A
  `.table` must not stand inside another table's cells.
- Raw text extraction (2.7) gives the cells, one per line.
- Merged cells and nested tables do not exist in this version.

### 5.10 `.styledef`

Defines a paragraph style.

```text
.styledef Name=text, BasedOn=name, Next=name, key=value, ...
```

- **Name** (name, required): what `.style` calls it. Unique among paragraph
  styles; if it appears twice, the first is used.
- **BasedOn** (name): the style this one inherits from. A style that does
  not say is based on the default style. A parent that is not defined, or
  that would make a cycle, is ignored (the style is then based on the
  default style). The default style itself is based on nothing but the
  application's defaults, whatever it says.
- **Next** (name): the style of the paragraph that Enter makes at the end
  of a paragraph in this style (a heading typically continues as the
  default style, `*`), and the style in effect after a paragraph in this
  style (5.3). Left out, it is inherited from the parent style, like any
  other key; the default style's is the same style. A style whose `Next`
  names the style itself is followed by the same style, and so is each
  style based on it that does not say otherwise: by itself, not by its
  parent.
- Any paragraph property (4.2) and any text property (4.1) except
  `CharStyle`: the paragraph's look. A key that is left out is inherited
  from the parent style, but in the definition of a style the application
  has too, which is laid over the application's (below).

**The default style.** A document has one default style: the style of a
paragraph that has no `.style`, and the style that every other style is based
on unless it says otherwise. The host application defines it, both what it is
called and how it looks (`Normal` in MaxWrite, `Paragraph` in MaxMark). It
always exists, and a file need not define it: a file that does not gets the
application's. A file defines it (a `.styledef` with the host's name for it)
only to change it, and then the file's is used for that document, laid over
the application's like any other style's (below).

```steam
.styledef Name=Normal, FontName=Segoe UI, FontSize=11
.styledef Name=Heading 1, Next=*, FontSize=20, FontStyle=B, OutlineLevel=1
.styledef Name=Quote, Margin=24 4 24 4, BorderThickness=3 0 0 0, BorderColor=#B0B7C3, FontStyle=I
.styledef Name=Note, BasedOn=Quote, FontSize=10
```

(Here `Normal` is written because this document changes it, and `Heading 1` and
`Quote` are based on it without saying so. `Note` says what it is based on.
`Heading 1` is followed by the default style, `*`, which here is `Normal`.)

**`*` is the default style.** Wherever a paragraph style is named -- in
`.style` (5.3), `BasedOn`, `Next`, and a table's `HeaderCellStyle` and
`CellStyle` (5.9) -- the name `*` stands for the document's default style,
whatever the application calls it, so that a file can name it without
naming the application's style. A writer writes `*` for it in `.style`,
`Next`, `HeaderCellStyle` and `CellStyle`. No paragraph style can be called `*`: a
`.styledef Name=*` is not a definition, and is kept (3.4).

**Styles live in the file.** A file carries the definitions of the styles
it uses. A writer SHOULD write the definition of every style the document
refers to (in `.style`, `.table`, `CharStyle` and `Style`, and through
`BasedOn` and `Next`), even one identical to the application's. **The default
style is the exception**: a writer writes its definition only if the document
changes it from the application's (a paragraph in it needs no `.style`, and a
style based on it needs no `BasedOn`). It SHOULD
also write the styles the user made or changed that nothing refers to: they
are part of the document, and a writer that drops them loses work. A style
the file does not define comes from the application's stylesheet, so a file
that defines no styles still opens. Names are compared without regard to
case. The three kinds of style (paragraph, character, table) have separate
name spaces.

**A file's definition is laid over the application's.** When the file and
the application both define a style, the file's is used for that document,
laid over the application's: a property key the file leaves out has the
application's value, and one whose value is `Inherit` (3.2) is not set, and
comes from the style it is based on. `BasedOn` and `Next` are the file's
alone: what the file does not say of them is as for a style the application
does not have. So a file that defines `Heading 1` only to change its size
keeps the application's boldness and outline level. A writer writes
`Inherit` for each property that the document's style does not set and the
application's does, so that the style reads back as it was.

```steam
.styledef Name=Heading 1, FontSize=20, Bold=Inherit
```

(`Heading 1` here has the application's outline level and next style, a
size of 20 points, and the boldness of the style it is based on.)

**The application's stylesheet.** What the application's styles are is for
the application to say: the styles it starts every document from, and what
a file gets for a style it does not define. An application MAY let its user
change them with a **stylesheet file**, an ordinary file of this format that
defines styles and has no paragraphs (by convention its name ends in
`.styles.steam`). The application lays the definitions of that file over its
built-in styles before it reads any document, so a document's own
definitions still come last. What a writer leaves out of a file (the default
style unless the document changes it, and a style that nothing refers to
unless the document changes it) it decides against the application's
stylesheet so laid, not against the built-in styles alone.

### 5.11 `.charstyledef`

Defines a character style.

```text
.charstyledef Name=text, BasedOn=name, key=value, ...
```

- **Name** (name, required) and **BasedOn** (name): as in 5.10, in the name
  space of character styles.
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
.tablestyledef Name=text, key=value, ...
```

- **Name** (text, required): what a table's `Style` calls it.
- **Margin** (thickness): the space outside the table. The left and right
  narrow it; the top and bottom separate it from the paragraphs around it.
- **OuterBorder** (thickness): the frame around the table.
- **InnerVerticalLines**, **InnerHorizontalLines** (lengths): the thickness
  of the lines between columns and between rows.
- **BorderColor** (color): the colour of the whole grid.
- **CellPadding** (thickness): the space between a cell's edge and its
  text.

A key that is left out takes the application's value: that of the
application's table style of the same name, which the definition is laid
over (5.10), or else the application's default.

```steam
.tablestyledef Name=Plain, Margin=0 4 0 4, OuterBorder=1, InnerVerticalLines=1, InnerHorizontalLines=1, BorderColor=#D9DCE1, CellPadding=3 1 3 1
```

### 5.13 `.title`, `.author`, `.organization`, `.keywords`, `.language` and `.comment`

What the document says about itself: its title, who wrote it and for
whom, words to find it by, the language it is written in, and remarks
about it.

```text
.title text
.author text
.organization text
.keywords text
.language tag
.comment text
```

The **text** is everything after the name and the one space or tab that
separates it (an equals sign, as in 3.1, is accepted too), up to the end
of the line: any characters at all but a line ending, commas and quotes
included. It is **inert**: a reader never splits, unquotes, parses or acts
on it. An application may only show it (in a document's properties, say),
and keeps it as it is. A writer writes it after the name and a space, as it
stands; a line ending in it cannot be written, and becomes a space.

- **`.title`**: the title of the document.
- **`.author`**: who wrote it (one text, however many people it names).
- **`.organization`**: whom it was written for, or by.
- **`.keywords`**: words to find it by, as the author wrote them (a reader
  does not split them either).
- **`.language`** (2026-10-02): the language the document is written in,
  as a language tag (BCP 47: `en-US`, `en-GB`, `fr-FR`). Unlike the
  others, an application acts on it: MaxWrite checks the document's
  spelling in it. A document without one is in the language the reader's
  application chooses (MaxWrite: Windows' own); a paragraph or a range of
  text in another says so (`Language`, 4.1). It is read and written as the
  others are, as the text after the name.
- **`.comment`**: a remark about the document.

A document has **one** of each of the first five: a reader takes the first
as the document's, and keeps any other as an unknown directive (3.4), where
it stands. It may have **any number** of `.comment`, and their order is
kept.

All of them belong to the document, not to a paragraph. A writer puts them
after `.steamdoc` and before the `.producer` entries (5.2), in the order
above; a reader accepts them anywhere between paragraphs.

```steam
.steamdoc v2.0
.title Quarterly report, second draft
.author Jane Doe
.organization Optimax, sales
.keywords sales Q3 forecast
.language en-GB
.comment Figures from the September export; "final" numbers due Friday.
.comment Style names follow the house template.
.producer Name=Optimax MaxWrite, Version=1.0, Time=2026-09-22T18:00:00Z
```

### 5.14 `.documentstyle`

How wide the document's text is laid out, and where it sits in a window
wider than that.

```text
.documentstyle Width=length, Alignment=Center|Left|Right,
    SelectionColor=color, SelectionTextColor=color,
    OutlineSelectionColor=color, InsertionLineColor=color, CaretColor=color
```

- **Width** (length, or `Auto`): the greatest width of the text. A window
  narrower than that wins: the text is never scrolled sideways for it.
  `Auto` lets the text be as wide as the window. It is the width of the
  text itself: the margins of paragraphs are inside it, and whatever an
  application draws beside the text (line numbers, say) is outside it. An
  application may keep it within limits of its own (MaxWrite: 100 to
  10,000 pixels).
- **Alignment** (`Center`, `Left` or `Right`): where the text sits when
  the window is wider than it: in the middle, or against one side.
- **SelectionColor** (a color, as `FontColor`, 4.1): what selected text is
  shown on, under the text. Left out, the application's own (MaxWrite: the
  color its menus highlight an item in). Since 2026-10-07.
- **SelectionTextColor** (a color): what selected text is drawn in, its
  underlines and strikethroughs too; pictures in it are shown as they are.
  Left out, the text keeps its own colors. Since 2026-10-31.
- **OutlineSelectionColor** (a color): what an outline of the document
  shows its selected heading on. Left out, the application's own, as for
  `SelectionColor`.
- **InsertionLineColor** (a color): the color of the line that shows
  where a heading dragged in an outline of the document would go. Left
  out, the application's own (MaxWrite: navy). Since 2026-11-01.
- **CaretColor** (a color): the colour of the caret. Left out, the colour
  of the text it stands in, so that it shows on any page. Since 2026-10-07.

A `.documentstyle` says the whole layout: a key left out, or a value that
cannot be used, is the default above (`Auto`, `Center`, the application's
colors), not the application's. A document without one has no layout of its own, and an
application shows it as it shows any such document: at its own default, or
at the one its user chose.

A document has **one**: a reader takes the first, and keeps any other as
an unknown directive (3.4), where it stands. It is a definition (3.3): it
may stand anywhere between paragraphs, and a writer puts it first among the
definitions, after the header. A stylesheet file may carry one too: the
layout of the documents that take their styles from it.

```steam
.steamdoc v2.0
.producer Name=Optimax MaxWrite, Version=1.0, Time=2026-09-22T18:00:00Z
.documentstyle Width=800, Alignment=Center
Text held to 800 pixels, in the middle of a wider window.
```

### 5.15 `.border`

A border around the next paragraph, or on some of its sides.

```text
.border Side=sides, Width=length, Color=color, Style=style
```

- **Side** (letters, in any order and any case): `L` left, `T` top, `R`
  right, `B` bottom. Left out, or with none of them, all four.
- **Width** (length): how wide the border is on those sides. Left out, 1.
  `0` takes the border off those sides.
- **Color** (color): the colour of the whole border (a paragraph's border
  has one colour; the last `.border` that gives one wins). Left out, the
  colour the paragraph's style gives the border, or, if that is none, the
  colour of the text.
- **Style**: `solid`, `dashed`, `dotted` or `double`. An application that
  cannot draw a style draws it solid (MaxWrite draws every border solid).

`.border` with no keys puts a border of the default kind around the
paragraph. Several may precede a paragraph, and each is laid over the
border as the paragraph's style, its `.paragraph` and the `.border`
directives before it leave it, on its own sides only:

```steam
.border Side=TB, Width=5
.border Side=LR, Width=1
A paragraph with a heavy rule above and below it, and a light one on either side.
```

It is the same as the paragraph property `BorderThickness` (with
`BorderColor`) of `.paragraph`, side by side; a writer writes a paragraph's
own border as `.border`, the more specific: one for each width its sides
have, in the order left, top, right, bottom, naming the sides unless all
four have that width, the colour on the first.

### 5.16 `.anchor`

A place in the next paragraph that a link can go to, or a stretch of its
text.

```text
.anchor ID=name, Offset=n, Length=n
```

- **ID** (text, required): the anchor's name. A link whose Target is
  `#name` goes to it. Names are compared without regard to case; where two
  anchors of a document have one name, the first is the one gone to.
- **Offset** (integer): where in the paragraph, as in 5.5. Left out, `0`,
  the start of the paragraph.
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
.link Offset=8, Length=8, Target=#results
Skip to the results.
.anchor ID=results, Offset=4, Length=7
The results, at last.
```

Following the link selects "results" in the last paragraph.

### 5.17 `.horizontalrule`

A horizontal rule: a line across the page.

```text
.horizontalrule Thickness=length, Color=colour, Offset=n
```

`.horizontalrule` is the shorthand of `.object Type=HorizontalRule` (5.7): an object in
the next paragraph that is as wide as the line. A writer writes `.horizontalrule`, and
leaves `Offset` out when it is `0`. (It was `.HR` in drafts of this version, named
like no other directive; `.HR` is now an unknown directive, 3.4.)

- **Thickness** (length): how thick the line is; `2` if the key is left
  out.
- **Color** (colour): the colour of the line; a mid grey, `#999999`, if
  the key is left out.
- **VerticalAlign** (enumeration): as for an image, but `Middle` is the
  default, which sits the line in the middle of the lowercase letters.
- **Offset** (integer): the position of the placeholder, as in 5.7; `0` if
  the key is left out.

A rule is usually a line of its own: a paragraph whose only character is
the rule's placeholder, a period, which a text line writes as `..` (2.5.1).
So that a rule written by hand needs only an empty line after it, **an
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

- **Source** (text, required): the file, by its path. The key may be left
  out: `.include chapters/one.steam`. A relative path is relative to the
  folder of the file the `.include` stands in, and `/` is the separator
  writers use (readers accept `\` too).

The entries of the file are read **as though they stood in place of the
`.include`**, except its own `.steamdoc` and `.producer` lines, which
describe that file. What it brings is the document's like anything else:
its paragraphs are the document's paragraphs where the `.include` stands,
its definitions define the document's styles (the first definition of a
name being the one used, 5.10), and its paragraph directives describe the
next paragraph, as they would: the style in effect (5.3) goes on into its
paragraphs and out of them. A file may include others in turn. **A file
that is being included already is not read again** (one that includes
itself, or two that include each other), and a reader may stop at a depth
it chooses, not less than 16. An `.include` that cannot be read (the file
is missing or is not a file of this computer, section 7, or the path is
relative in a document that has no folder) is kept, as an unknown
directive is (3.4).

**Writing.** What an `.include` brought is the document's to edit. While
it is **as it was read** (its paragraphs one after another, each as a
writer would write it), a writer writes the `.include` again, not what it
brought, and writes a definition it gave only if the document changed it:
before the `.include`, so that it is the one used. Its paragraphs are as
they were read only after the style in effect they were read after, since
that is the style they are read with again. Once any of it has been
edited, a writer writes it out as the document's own, and the `.include`
is gone; the file it named is never written. What an `.include` brought
that shares a paragraph with the file around it (a `.style` of the file
for its first paragraph, a table that begins in one and goes on in the
other) cannot be told apart from the file, and is written out too.

```steam
.include chapters/one.steam
.include "Common parts/legal notice.steam"
```

### 5.19 `.styles`

Reads a stylesheet file in its place.

```text
.styles Source=path
```

A stylesheet file is a STEAM file of definitions (5.10). `.styles` is read
exactly as `.include` is, and says what the file is for. Its definitions
are the document's styles, and one the document changes is written before
the `.styles` line (5.18).

```steam
.styles house.styles.steam
.style Heading 1
Quarterly report
```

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

### 5.21 `.pagestyle`

What the document's printed pages have above and below the text: a line each, the header
and the footer, where the document is laid out on pages (printed, or put in a form that has
pages); and the paper they are printed on.

```text
.pagestyle Header=text, Footer=text, DifferentFirstPage=True|False, FirstHeader=text,
           FirstFooter=text, DifferentEvenPages=True|False, EvenHeader=text, EvenFooter=text,
           HeaderAlign=Left|Center|Right, FooterAlign=Left|Center|Right,
           HeaderFontName=text, HeaderFontSize=number,
           HeaderFontStyle=B|I|BI, HeaderFontColor=color,
           FooterFontName=text, FooterFontSize=number,
           FooterFontStyle=B|I|BI, FooterFontColor=color,
           Paper=text, Orientation=Portrait|Landscape
```

- **Header** (text): the line above the text of each page. Empty: none.
- **Footer** (text): the line below it. Empty: none.
- **DifferentFirstPage** (boolean): whether the first page has lines of its own,
  **FirstHeader** and **FirstFooter** (text; empty: none), in the place of the others.
- **DifferentEvenPages** (boolean): whether the even pages have lines of their own,
  **EvenHeader** and **EvenFooter** (text; empty: none); `Header` and `Footer` are then the
  odd pages'. The first page's own, where it has them, come first.
- **HeaderAlign**, **FooterAlign** (`Left`, `Center` or `Right`; default `Center`): where a
  header, and a footer, of one part goes (the first page's and the even pages' too). A line
  of several parts puts them where they say.
- **HeaderFontName** (text; default `Segoe UI`), **HeaderFontSize** (a number of points, 4
  to 72; default 9), **HeaderFontStyle** (the letters `B` and `I` of `FontStyle`, 4.1;
  empty: neither, the default) and **HeaderFontColor** (a color, as `FontColor`'s; default
  `#555555`, a dark grey): the font the headers are printed in (the first page's and the
  even pages' too). **FooterFontName**, **FooterFontSize**, **FooterFontStyle** and
  **FooterFontColor** are the footers', each its own. A name of no font installed prints in
  the system's fallback font; a size that is no positive number, a style of other letters,
  or a color that is none, is ignored (6).
- **Paper** (text): the paper the pages are printed on, by the name a printer gives it
  (`Letter`, `A4`), in any case. Empty: the printer's own. A printer with no paper of that
  name prints on its own.
- **Orientation** (`Portrait` or `Landscape`): whether the paper is upright or on its side.
  Empty: the printer's own. A value of no such name is ignored (6).

A line has up to three **parts**, split at `|`: one part is in the middle of the line, two are
at its left and its right, three at the left, in the middle and at the right.

A line may have **fields**, names between double braces, in any case and with room inside
the braces, which are filled in on each page: `{{Page}}` the page's number, `{{Pages}}` how
many there are, `{{Date}}` and `{{Time}}` when it is printed, `{{FileName}}` and
`{{FilePath}}` the name and the full path of the document's file, `{{Title}}` its title
(5.13). A field of no such name is printed as it is written.

A `.pagestyle` is laid over the application's, as a style's definition is (5.10): a key left
out is the application's (in MaxWrite, the default stylesheet's, else no header and the
footer `Page {{Page}} of {{Pages}}`), and one whose value is empty says there is none. A
document without one has the application's. A document has **one**: a reader takes the
first, and keeps any other as an unknown directive (3.4). It is a definition (3.3), and a
writer puts it after the `.documentstyle`, with the keys that are not the application's. A
stylesheet file may carry one too: the pages of the documents that take their styles from it.

```steam
.pagestyle Header="{{Title}}|{{Date}}", Footer="{{FileName}}|page {{Page}} of {{Pages}}"
.pagestyle DifferentFirstPage=True, FirstHeader="", FirstFooter="{{Date}}"
```

(The second is kept as an unknown directive: a document has one `.pagestyle`, which says all
it has to say.)

### 5.22 `.input`

A form field in the line: a box to type in, a list to choose from, or a
check box, which whoever reads the document fills in. What was filled in
belongs to the document, and is written the next time the file is.

```text
.input Offset=n, Kind=Text|TextArea|CheckBox|Choice, Name=text, Value=text,
    Width=number, Lines=n, Choices=text, ToolTip=text
```

`.input` is the shorthand of `.object Type=Input` (5.7): an object in the
next paragraph, at `Offset` (`0` if the key is left out), whose placeholder
is a period like any object's. A writer writes `.input`, and leaves `Offset`
out when it is `0`.

- **Kind** (name): `Text`, a box for a line of text; `TextArea`, a box for
  several lines; `CheckBox`, a check box; `Choice`, a drop-down list. A
  reader keeps a field of another kind, with its keys, as an object of a
  type it does not know.
- **Name** (text): what the field is called, which tells it from the
  others when the filled-in form is read.
- **Value** (text): what was filled in: the text typed, or the choice made
  (empty for none); for a check box `True`, `False`, or `Unknown`, not
  answered yet (the default).
- **Width** (number): how wide the box or list is, in pixels; an
  application's own width if the key is left out (MaxWrite: 160, from 20
  to 2,000).
- **Lines** (integer): how many lines a text area shows; `3` if the key is
  left out.
- **Choices** (text): a list's choices, separated by `|`.
- **ToolTip** (text): shown when the pointer rests on the field.

A check box written as `.input Kind=CheckBox` is the same object as an
`.object Type=CheckBox` with the same Name, its Value being the other's
Checked (5.7): a reader accepts either, and a writer writes a box in the
form it was read in.

A file that cannot hold form fields gets what was filled in: the text, or
a box drawn checked or not. A web page gets the fields themselves.

```steam
.input Offset=6, Kind=Text, Name=FirstName, Value=Jane, Width=200
Name: .
.input Kind=TextArea, Name=Address, Value="1 Main St", Lines=3
..
.input Kind=CheckBox, Name=Agree, Value=Unknown
.. I agree
.input Offset=6, Kind=Choice, Name=Size, Choices="S|M|L", Value=M
Size: .
```

### 5.23 `.tableofcontents`

A table of contents: the document's headings, listed where the line
stands.

```text
.tableofcontents From=n, To=n
```

- **From** (integer, 1 to 6): the shallowest level of heading listed; `1`
  if the key is left out. `From=2` leaves out the first level, a document's
  title.
- **To** (integer, 1 to 6, not less than From): the deepest level listed;
  `6` if the key is left out.

A value outside those is as though the key were left out.

It stands on a line of its own between paragraphs, not among a paragraph's
directives (3.3) nor inside a table. A reader shows **a paragraph for each
heading of the document** there, of the levels it lists, in the document's
order: a paragraph whose style has an outline level (5.10), its text as it
reads, **a link to that heading** (5.6: `#` and the heading's slug, the name
a link to a heading finds it by, counted over every heading of the
document). Each is in the style of its level counted from the shallowest
heading it lists: `TOC` for the first, `TOC 2` to `TOC 6` for
the deeper ones (an application's own styles of those names, based on
`TOC`, unless the file defines them). **A heading just before the
`.tableofcontents`** (the paragraph before it, if its style has an outline
level) is the table's own title, and is not listed. One with no heading to
list has one paragraph that says so, in `TOC`.

The paragraphs are made of the headings, not read: they are **not edited by
hand**, and they follow the headings as the document changes. **A writer
writes the `.tableofcontents` line, never its paragraphs**, and the style in
effect (5.3) goes on past it as though it were not there. One in a file
that `.include` reads is kept as an unknown directive is (3.4).

```steam
.style Heading 1
Annual report
.tableofcontents From=2
.style Heading 2
Results
.style Heading 3
Sales
```

The table lists `Results` in `TOC` and `Sales` in `TOC 2`; `Annual report`,
the title, is left out.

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
- **A range** that reaches past the end of its paragraph is cut off there;
  one that starts past the end is ignored.
- **An `.object` whose Offset holds neither a period nor U+FFFC nor ESC,
  or names a position another `.object` has named**, is bound to the
  *nearest U+FFFC or ESC in the paragraph that no directive names*. If
  there is none, it is bound to *whatever character is at its Offset*, if
  the paragraph has one there that no other directive has (a file mended
  by hand); otherwise the directive is ignored and kept. (One paragraph of
  the original description is off by one in exactly this way, and so its
  object stays on its U+FFFC.)
- **A U+FFFC or ESC that no `.object` names** is an object of unknown type.
- **A `.table` with fewer paragraphs after it than it needs** has its
  missing cells empty.
- **An `.image` block with no `.end Image`** ends at the end of the file or
  at the first line that does not start with a period, whichever comes
  first, so that it does not swallow the paragraphs after it.
- **A picture that cannot be decoded**, or that is missing, is shown as a
  labelled placeholder (`Alt`, or the `Name`).
- **A continuation backslash at the end of the file** ends the paragraph
  with the line break kept. **A continuation followed by a directive line**
  ends the paragraph at the backslash, and the line is read as a directive.
- **A quote with no closing quote** is not a quote: the opening quote
  character is part of the value.
- **A duplicate definition**: the first is used, the later ones are kept.
  **A style that is based on itself**, directly or not, has no parent.
- **A name that nothing defines** (a style, a table style, a picture) is
  dealt with as the directive that uses it says.

---

## 7. Security considerations

A STEAM file may come from anywhere, so a reader SHOULD treat it as
untrusted.

- **Pictures** are decoded by the platform's image decoders, with all their
  history of defects. A reader SHOULD decode with a current decoder, cap
  the size it accepts, and decode a picture only when it is about to be
  drawn, never for its size alone (a picture's size is in its header).
- **Linked pictures** (`Source`) name a file, and the file may be on a
  network share, or a device, or a path outside the document's folder.
  Opening it can leak a credential (a Windows share authenticates as the
  user) or reveal a file. A reader SHOULD load a linked picture only from a
  local path, and only with the user's consent for a path outside the
  document's folder.
- **Included files** (`.include`, `.styles`) name a file as a linked
  picture does, with the same risks. A reader SHOULD read one only from a
  local path, SHOULD cap its size, and MAY refuse them altogether in a file
  it does not trust (it keeps them, 3.4).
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
   (2.5.2). A file written by the original component that has a bare LF in
   a line will read as more paragraphs than it should; a program that wants
   to read such files converts them first. (Every line of a file that uses
   only LF is a paragraph, as it is in a file that uses CR LF.)
2. **A text line that begins with a period** is now written with two
   (2.5.1). Before, it could not be written at all.
3. **Quoting.** Quotes are now optional and either kind is accepted; the
   original way of quoting each `Key=Value` pair as one string is still
   read (3.1). The separator between a directive's name and its parameters
   may be a space.
4. **The object placeholder** is now whatever character an `.Object`'s
   Offset names, and a writer writes a period; U+FFFC and ESC are still
   read, wherever they are (5.7). The original description does not say
   that an object takes a position, but its own sample does.
5. **The scope clause.** The original said that a directive applies to the
   next paragraph "or, if applicable, to the entire document from the point
   of directive onwards". Only `.Style` has that scope now, until the next
   `.Style`, or for one paragraph when the style names a next style (5.3);
   definitions are document-wide wherever they stand, and
   `.Table` counts paragraphs (3.3).
6. **Encoding and offsets.** Files are UTF-8, not the ANSI code page, and
   `FontCharset` is ignored. An offset is a position in the decoded text,
   counted in code points (2.6).
7. **`FontSize`** is in points, as the original's examples were, and other
   lengths are in device-independent pixels unless they carry a unit (3.2).
8. **New directives and keys**: `.SteamDoc`, `.Producer`, `.Paragraph`,
   `.Link`, `.Image`, `.End`, `.Table`, `.StyleDef`, `.CharStyleDef` and
   `.TableStyleDef`; the `Bold`, `Italic`, `Underline`, `Strikethrough`,
   `UnderlineColor`, `SmallCaps`, `AllCaps`, `Hidden` and `CharStyle` keys
   of `.Attribute`; and `Type=Image` for `.Object`.
9. **A version 1.0 file has no `.SteamDoc` and no `.Producer`.** A reader
   accepts it (5.1); a program that changes it and writes it back adds
   both.

---

## Appendix A. Grammar summary

This summarises sections 2 and 3. Where it and the text differ, the text is
right.

```text
file            = *( line EOL ) [ line ]
EOL             = CR LF / LF / CR

line            = directive-line / data-line / text-line
directive-line  = "." [ name [ separator [ parameters ] ] ]      ; and not ".."
text-line       = *CHAR                                            ; the escapes are in 2.5
data-line       = "." *CHAR                                        ; only inside a block

name            = ALPHA *( ALPHA / DIGIT )   ; any case, written lower case
separator       = *WSP "=" *WSP / 1*WSP
parameters      = inert / positional / keyed
inert           = *CHAR                                            ; the directives of 5.13 only: as it stands
positional      = value                                            ; .steamdoc, .style and .end only
keyed           = parameter *( *WSP "," *WSP parameter )
parameter       = key *WSP "=" *WSP value / quoted                 ; a bare quoted string is Key=Value
key             = ALPHA *( ALPHA / DIGIT / "_" )
value           = quoted / bare
bare            = *( any character but "," )                       ; trimmed; not starting with a quote
quoted          = DQUOTE *( any but DQUOTE / DQUOTE DQUOTE ) DQUOTE
                / "'" *( any but "'" / "''" ) "'"
```

To read a text line: if it begins with two periods, remove the first. Then
count the backslashes at its end: an odd count means the last is a
continuation mark, and each pair of the others is one backslash; an even
count means each pair is one backslash and there is no continuation.

---

## Appendix B. A complete example

A whole document that uses every directive: the header first, then the
definitions, and the picture at the end.

```steam
.steamdoc v2.0
.producer Name=Optimax MaxWrite, Version=1.0, Time=2026-09-18T22:34:09Z
.documentstyle Width=800, Alignment=Center
.styledef Name=Normal, FontName=Segoe UI, FontSize=11
.styledef Name=Heading 1, Next=*, FontSize=20, FontStyle=B, OutlineLevel=1
.styledef Name=Table Header, FontStyle=B, BackColor=#F0F2F5
.charstyledef Name=Hyperlink, FontColor=#0563C1, FontStyle=U
.charstyledef Name=Emphasis, FontStyle=I
.tablestyledef Name=Plain, Margin=0 4 0 4, OuterBorder=1, InnerVerticalLines=1, InnerHorizontalLines=1, BorderColor=#D9DCE1, CellPadding=3 1 3 1
.style Heading 1
Quarterly report
.style *
.link Offset=9, Length=7, Target=https://www.optimax.com, Title=Optimax
.attribute Offset=17, Length=8, CharStyle=Emphasis
.attribute Offset=26, Length=6, FontStyle=B, FontColor=Red
Read the Optimax handbook before you start.
.attribute Offset=0, Length=15, FontStyle=B
Sales rose 12%.\
Costs stayed flat.
..and a paragraph that begins with a period.
.object Offset=9, Type=Image, ID=swatch, Width=16, Height=16, VerticalAlign=Middle, Alt=Orange swatch
Our logo:. is here.
.object Offset=0, Type=Image, Source=pics/banner.png, Sizing=FillWidth, Height=60, Alt=Banner
.link Offset=0, Length=1, Target=https://www.optimax.com, Title=Optimax home page
..
.paragraph Align=Center, Margin=24 0 0 0
A centered paragraph, indented on the left.
.horizontalrule Thickness=1, Color=#D9DCE1
..
.table Columns=3, Rows=3, HeaderRows=1, Style=Plain, HeaderCellStyle=Table Header, CellStyle=*, ColumnAlignments=Left Right Right, ColumnWidths=auto 80 80
Item
Qty
Price
Apples
3
1.20
Pears
2
0.95
.anchor ID=total
The total is on the next line.
.note A directive this specification does not define, kept in place.
.border Side=T, Color=#D9DCE1
The last paragraph.
.image ID=swatch, Type=png, Name=swatch.png
.iVBORw0KGgoAAAANSUhEUgAAAAgAAAAICAYAAADED76LAAAAAXNSR0IArs4c6QAAAARnQU1BAACx
.jwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAAXSURBVChTYzSY8OA/Ax7AhC6ADoaHAgC1cgKv
.1W0k7wAAAABJRU5ErkJggg==
.end Image
```

---

## Appendix C. Notes for MaxWrite (informative)

MaxWrite's document model maps onto STEAM closely; this is what the
provider does.

- **Text.** A paragraph's decoded text is the concatenation of the text of
  its runs. A line break is `VirtualParagraph.SoftBreak` (U+2028) and an
  object is a run whose text is U+FFFC, so positions in the file are
  positions in the runs, once code points are converted to UTF-16 indexes.
- **Character formatting.** A run keeps `Bold`, `Italic` and `Hidden` and a
  character style id. The other direct properties are kept as automatic
  character styles, which are exactly the direct formatting of
  `.attribute`. Named character styles are `.charstyledef`.
- **Links.** A `Hyperlink` is `(Target, Title)`; neighbouring runs with an
  equal link are one link, as in 5.6.
- **Paragraphs.** A paragraph has a style id; direct paragraph formatting
  is kept as an automatic paragraph style based on the named one, which is
  `.paragraph`. Named paragraph styles are `.styledef` (`StyleDefinition`:
  name, parent, next style and optional properties).
- **Objects.** An image is an embedded-element run: its display size,
  `EmbeddedSizing`, `EmbeddedAlignment`, alternate text and tooltip are
  `Width` and `Height`, `Sizing`, `VerticalAlign`, `Alt` and `ToolTip`. A
  check box is an embedded-element run too, whose state is kept in the
  run's `Tag` (not in the control, which the editor makes again when the box
  scrolls back into view): it is `Type=CheckBox` with `Checked`. A click on
  the box is one undo step and a change to the document. A horizontal rule,
  what Insert > Horizontal Rule makes, is one too, `FillWidth`, whose
  directive the run's `Tag` keeps: it is written as `.horizontalrule`. A page break,
  what Insert > Page Break makes, is `FillWidth` as well, and written as `.pagebreak`.
- **Tables.** A `VirtualTable` (columns, rows, header rows, style ids,
  column alignments and widths) and one paragraph per cell, each carrying
  its cell address, are `.table` and the paragraphs after it. Table styles
  are `TableStyle`.
- **Units.** The model's sizes and lengths are device-independent pixels;
  `FontSize` is converted to and from points by 96 / 72.
- **Features.** A STEAM provider declares all five `DocumentFeatures`:
  character formatting, paragraph styles, hyperlinks, embedded objects and
  tables.
- **Includes.** `.include` and `.styles` are read from files of this
  computer, at most 64 MB each and 16 deep, relative to the folder of the
  file that names them. What each brought is remembered with the document:
  the lines the writer wrote for its paragraphs when it was read (by which
  it is found again, wherever edits have moved it), the definitions it
  gave, and its kept entries, which are written only when what it brought
  is written out.
- **Not stored.** The gutters (`DocumentStyle`) are a view setting, not
  document content, and are not in the file.
- **The layout.** `.documentstyle` (5.14) is the stylesheet's `Layout`, a
  width and a `DocumentPlacement`, which the editor is given as its
  document style's `MaxWidth` and `Placement`. A document with none is
  shown at the layout the settings keep; View > Document Width sets the
  document's own, and keeps it in the settings too.
- **Header.** MaxWrite writes `.steamdoc v2.0` and a `.producer` entry with
  `Name=Optimax MaxWrite`, its own version and the time in UTC. The name and
  the version are the application's, taken from the properties of its
  assembly and handed to the STEAM provider; a provider given none writes
  its own (`Optimax STEAM Provider` and the library's version). Because a
  file that has not been edited must stay byte for byte as it was, it
  updates its entry only when it has changed the document.
- **The default stylesheet.** MaxWrite keeps a stylesheet file (5.10),
  `default.styles.steam`, in its settings folder, beside `settings.json`.
  When the program starts it reads it and lays it over its built-in styles;
  those, so changed, are the application's stylesheet: what a new document
  and a document of any other kind of file starts with, what a STEAM file's
  definitions are laid over, and what a writer compares a document with.\
If the file is not there the program writes it, with the definition of
  every built-in style (the default style, `Normal`, among them, so that
  there is a place to change it); it never writes it again, and a file that
cannot be read leaves the built-in styles in use, unchanged, with a
  message. A style the file defines that the program does not have is one
  of the application's, like a built-in one: a document cannot delete it.
