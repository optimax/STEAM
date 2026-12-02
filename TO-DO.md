---
Title: TO-DO
---

# TO-DO STEAM (the specification)

> **IMPORTANT**: Follow the instructions found in
> [`TO-DO-INSTRUCTIONS.md`](TO-DO-INSTRUCTIONS.md).
>
---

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

## A Heading Whose Name Comes Out Empty Has No Name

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

## A Table's Cell Is Never a Heading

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

## Quote a Positional Value That Starts With an Equals Sign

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

## Relative Paths in an Included File Are Relative to Its Own Folder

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

# END-OF-TO-DO
