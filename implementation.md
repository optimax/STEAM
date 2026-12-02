# STEAM — Implementation

What applies to the STEAM repository as a whole: its product, its documents, their
conventions, the user's decisions, and known traps. The general rules for agents are in
`AGENTS.md`; the state of the work is in `HANDOFF.md`, when there is one.

------

# 1. Product

STEAM (Simple Text Embedding Advanced Markup) is a plain-text format for rich text: one
paragraph per line, with formatting directives on lines of their own. This repository holds
its specification, version 2.0, still a draft.

The specification moved here from MarkdownTools on 2026-12-01 with its history, so `git log`
shows how it came to be.

**Implementations** live elsewhere:

- **MaxWrite** and **MaxMark**, in the MarkdownTools repository (the folder beside this one);
- **MarkPad**, released in December 2026.

Their own agents work in their repositories: do not change their files from here. What those
programs need from the specification comes here as tasks in `TO-DO.md`.

------

# 2. Documents

| File | What |
|---|---|
| `Documents/steam-document-format.md` | The specification |
| `README.md` | What STEAM is, a first example, its goals, the specification's parts, its versions and its implementations |
| `TO-DO.md`, `DONE.md` | The tasks, open and done, processed as `TO-DO-INSTRUCTIONS.md` says |
| `AGENTS.md` | The general rules for agents |
| `implementation.md` | This file |
| `HANDOFF.md` | The state of the work, when there is unfinished work |

------

# 3. Environment

- Windows 11.
- The documents are Markdown. There is nothing to build, and this repository has no tests of
  its own.
- **What reads the specification:** MarkdownTools' `MaxWrite.Tests` read
  `..\STEAM\Documents\steam-document-format.md` (this repository's specification, by that
  path), its examples and Appendix B included. A change to an example can change their result:
  say so in the task's notes. Do not build or run them from here unless the user asks, since
  another agent works in MarkdownTools.

------

# 4. The Specification's Conventions

These hold for every change to `Documents/steam-document-format.md`:

- **It is neutral:** it names no program, product or project (commit `df9e6c5`). The README
  may name them.
- **The words of RFC 2119** (MUST, SHOULD, MAY) say what is required, as the README says.
- **The version stays 2.0 until the specification is final**, as its status paragraph says.
- **References between sections are by number**, such as (5.6) or (*Heading names*, 5.6). A
  change keeps everything that refers to it in step:
  - the Contents list;
  - the sections that point to it;
  - Appendix A's grammar;
  - Appendix B's example and what is said about it;
  - Appendix C's notes;
  - section 8's list of differences from version 1.0;
  - the README's lists.
- **Examples are `steam` code blocks.** A directive is one line, and a STEAM line cannot be
  wrapped, so a directive in an example may be longer than 80 characters (`AGENTS.md`, Rule
  3).
- **A reader keeps what it does not understand,** and a file means the same with any line
  endings. A change must not weaken either.
- **What the format allows** is not removed or narrowed merely to make a rule easier to state.

------

# 5. Things Not to Change Without Asking

Besides those in `AGENTS.md`, section 10:

- the file name extension (`.steam`) and the first line (`.steamdoc v2.0`);
- the version number, and the specification's status (draft or final);
- the format's basic shape: one paragraph per line, directives on lines of their own, each
  belonging to the next paragraph;
- what a reader does with a file of version 1.0 (section 8);
- removing or renaming a directive or a key.

------

# 6. Known Traps

- **Line endings change under you.** Git on this machine converts line endings
  (`core.autocrlf=true`, in Git's own system configuration). A file Git has checked out has
  CR LF, whatever it was written with, while one written since may still have LF: `TO-DO.md`
  went from LF to CR LF when a commit and a branch switch touched it. A script that edits a
  file keeps the line endings it finds there, and searches the text with them in mind.
