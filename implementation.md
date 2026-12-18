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
| `TO-DO.md`, `DONE.md` | The tasks, open and done, processed as `AGENTS.md`, section 19, says |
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
  wrapped, so a directive in an example may be longer than the 75 characters a line of a code block may have (`AGENTS.md`,
  Rule 4).
- **A reader keeps what it does not understand,** and a file means the same with any line
  endings. A change must not weaken either.
- **What the format allows** is not removed or narrowed merely to make a rule easier to state.

------

# 5. Things Not to Change Without Asking

Besides those in `AGENTS.md`, section 13, and those in section 7, "Things Not to Change in the Documents Without Asking":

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

------

# 7. Rules for Changing the Documents

Until 2026-12-02 this repository had an `AGENTS.md` of its own, written for a repository of documents. `AGENTS.md` is now the master that every project shares, and it is written for code; this repository will hold code eventually (the user, 2026-12-02). What the old file said about documents, and the master does not say, is kept here, its wording unchanged but for its headings and its references.

## General Principles

### Keep Documents Plain

Say a thing in the fewest words that say it exactly. Do not add structure, terms or
indirection merely for completeness or symmetry.

Introduce a new term, section or example when it solves a real problem, such as:

- a rule that is stated in several places and drifts apart,
- a case a reader would otherwise get wrong,
- a term that is used before it is defined.

### State Each Thing Once

Each rule is stated in one place, and other places refer to it. Before adding a rule, look
for an existing statement of it, and refer to that instead of stating it again.

Use the terms the documents already use for the same thing. Do not introduce a second name for
something that already has one.

### Separate What Is Required From What Explains It

Keep what a document requires apart from its examples, notes and rationale, so that a reader
can tell which is which. An example shows what the text says; it never adds a rule of its own.

## Version-Sensitive References

Do not quote or rely on another standard, specification or library from memory. Check the
version the documents refer to, and its actual text, before relying on it.

Do not confuse things that share a name or a purpose across standards and versions.

## What Readers Rely On

A published or shared document is a contract: people and programs already act on what it
says. A change that alters what someone who follows the document must do is a change of
behavior, not of wording, and is the user's to decide ("Things Not to Change in the Documents Without Asking", below).

When such a change is made, say plainly what changes for those who follow the document.

## Modification Rules

These rules are mandatory when changing documents.

### Identify the Place

For every change, explicitly identify:

- the exact file,
- the section, by its number and title where it has them,
- the passage being changed.

### Provide Complete Passages

When a passage is changed in chat, provide the **complete replacement passage**: the whole
paragraph, list or example.

Do not provide fragments such as:

> Insert these three words after...

unless explicitly requested.

### American Spelling

Write American spelling in every document, note and commit message: color, gray, labeled,
recognize, summarize, neighboring. Where a document has British spelling, correct it as you
change the passage that holds it.

## Verification

After changing a document, check it whenever the environment permits: its cross-references,
its examples, and whatever reads it (section 2 says what does).

Report separately:

- what was checked, and how,
- what was found wrong,
- what could not be checked.

Do not claim that a check was made unless it was actually made.

## Consistency

A small change in one place can contradict another place far away. Before changing a rule,
search every document for each place that states it, assumes it, or shows it in an example,
and keep them all in step.

Do not stop after changing only the sentence that was asked about.

## Things Not to Change in the Documents Without Asking

Do not make the following changes merely because another arrangement seems preferable:

- what a document requires of those who follow it ("What Readers Rely On", above),
- a document's version, status or name,
- where a document is published, and its license,
- file names and paths that others refer to,
- the numbering of sections that others cite,
- broad reorganization of a document.

Section 5 names the current choices.

Ask before making changes with significant impact on those who rely on the documents.

------

# 8. After Each Task

There is nothing to build or publish here. After changing a document, check it as "Verification" (section 7) says. MarkdownTools' `MaxWrite.Tests` (the folder beside this one) read the specification: where a task changes one of its examples, say so in the task's notes, since some of those tests may then change result. Say in the task's notes which checks could not be run.

------

# 9. Working the TO-DO

- The parts of a task too large to land in one piece are defined in a document of its own in `Documents` (`AGENTS.md`, section 19, "Large Tasks").
- A guess never changes what the specification has already settled, or settles a decision about the format that is the user's: ask about those (`AGENTS.md`, section 19, "Proceed Autonomously").
