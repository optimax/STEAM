# Agent Instructions

## Purpose

This file holds the general rules for agents working in this repository: how to start and end
a session, how to change its documents, how to verify and deliver changes, and when to ask.
Nothing in it is specific to this repository.

What is specific lives beside the documents:

- `implementation.md` at the root describes the repository as a whole: its product, its
  documents, their conventions, the user's decisions, and known traps.
- `HANDOFF.md` at the root, when present, records the current state of the work and its next
  steps.

Every agent working on this repository should read this file completely before modifying
anything.

The current files are authoritative if notes about them and the files disagree.

------

# 1. Starting an Agent Session

Before making changes:

1. Read this `AGENTS.md` completely.
2. Read the root `implementation.md`.
3. Read the root `HANDOFF.md`, if present.
4. Read the current files involved in the request.
5. Read the related parts of the same documents where useful: other sections that state,
   assume or show the same thing.
6. Look at `git log` for how the parts involved came to be, when it helps.
7. Treat the current files as authoritative.
8. Do not redo work that a `HANDOFF.md` identifies as completed.

If a note conflicts with what the current files say, identify the conflict rather than
silently guessing which is correct.

------

# 2. General Principles

## 2.1 Keep Documents Plain

Say a thing in the fewest words that say it exactly. Do not add structure, terms or
indirection merely for completeness or symmetry.

Introduce a new term, section or example when it solves a real problem, such as:

- a rule that is stated in several places and drifts apart,
- a case a reader would otherwise get wrong,
- a term that is used before it is defined.

## 2.2 State Each Thing Once

Each rule is stated in one place, and other places refer to it. Before adding a rule, look
for an existing statement of it, and refer to that instead of stating it again.

Use the terms the documents already use for the same thing. Do not introduce a second name for
something that already has one.

## 2.3 Separate What Is Required From What Explains It

Keep what a document requires apart from its examples, notes and rationale, so that a reader
can tell which is which. An example shows what the text says; it never adds a rule of its own.

------

# 3. Version-Sensitive References

Do not quote or rely on another standard, specification or library from memory. Check the
version the documents refer to, and its actual text, before relying on it.

Do not confuse things that share a name or a purpose across standards and versions.

------

# 4. What Readers Rely On

A published or shared document is a contract: people and programs already act on what it
says. A change that alters what someone who follows the document must do is a change of
behavior, not of wording, and is the user's to decide (section 10).

When such a change is made, say plainly what changes for those who follow the document.

------

# 5. Modification Rules

These rules are mandatory when changing documents.

## Rule 1 — Identify the Place

For every change, explicitly identify:

- the exact file,
- the section, by its number and title where it has them,
- the passage being changed.

## Rule 2 — Provide Complete Passages

When a passage is changed in chat, provide the **complete replacement passage**: the whole
paragraph, list or example.

Do not provide fragments such as:

> Insert these three words after...

unless explicitly requested.

## Rule 3 — Keep Lines Short

Markdown (`.md`) files that you generate: keep every line under 96 characters long, wrapping
prose at word boundaries. Where wrapping would break the content (a table row, a URL), leave
that line as it is.

Code blocks inside Markdown files must be kept down to less than 80 characters per line,
unless their content cannot be wrapped without changing what it means.

When re-generating .md files, re-wrap them in their entirety to the then-current standard,
since they may have been changed or they reflect legacy standards.

## Rule 4 — American Spelling

Write American spelling in every document, note and commit message: color, gray, labeled,
recognize, summarize, neighboring. Where a document has British spelling, correct it as you
change the passage that holds it.

## Rule 5 — One Considered Change

Before presenting a change, reason it through and provide one considered version.

Do not present an initial wording and immediately revise it in the same step.

## Rule 6 — Inspect Current Files

Never assume that the files still match an earlier conversation, ZIP file, or previous agent's
memory.

Read the current files before modifying them. The user may change them even while you are
working, so always monitor the files you are changing.

## Rule 7 — Minimal Changes

Change only what the requested work needs.

Avoid unrelated rewording, reformatting, renumbering or reorganizing.

Do not turn a focused change into a broad rewrite. Feel free to suggest improvements, but
first complete the task at hand, then present them and wait for approval before making them.

## Rule 8 — Do Not Clobber Changes by Others

Other agents or the user may be making changes concurrently to you. Never blindly overwrite
files that have changed since you last read them. Attempt to reconcile the differences and
come up with a consistent merge if possible. Otherwise alert the user, describing the problem,
proposing solution or solutions, and let them decide what to do.

------

# 6. Deliverable Rules

When changes are delivered as a ZIP:

1. Include only files changed for the requested work unless the whole repository was
   explicitly requested. Files to be deleted are present in the archive with `_DELETE`
   appended to their name (before the extension, so that the extension does not change).
2. Preserve the complete directory hierarchy.
3. Include the repository's root directory itself in the archive.

For example, for a repository named `Repository`:

```text
Repository.202609171130.zip
└── Repository/
    └── Documents/
        └── specification.md
```

Do **not** produce:

```text
Repository.202609171130.zip
└── specification.md
```

The root directory is deliberately included so that the archive can be extracted over the
working tree safely.

Generated archives exclude repository artifacts unless explicitly needed: `.git` and
`.claude`.

------

# 7. Verification

After changing a document, check it whenever the environment permits: its cross-references,
its examples, and whatever reads it (`implementation.md` says what does).

Report separately:

- what was checked, and how,
- what was found wrong,
- what could not be checked.

Do not claim that a check was made unless it was actually made.

------

# 8. Consistency

A small change in one place can contradict another place far away. Before changing a rule,
search every document for each place that states it, assumes it, or shows it in an example,
and keep them all in step.

Do not stop after changing only the sentence that was asked about.

------

# 9. Lessons Learned and Known Traps

Record durable lessons in the root `implementation.md`: a trap of the documents, of their
conventions, or of the tools that read them.

### File Locks

Windows Explorer preview handlers, editors, or other processes may temporarily lock files.

Consider file locking before working around what appears to be a filesystem failure.

------

# 10. Things Not to Change Without Asking

Do not make the following changes merely because another arrangement seems preferable:

- what a document requires of those who follow it (section 4),
- a document's version, status or name,
- where a document is published, and its license,
- file names and paths that others refer to,
- the numbering of sections that others cite,
- broad reorganization of a document.

The root `implementation.md` names the current choices.

Ask before making changes with significant impact on those who rely on the documents.

------

# 11. Ending an Agent Session

Before handing work to another agent, update the root `HANDOFF.md` (create it when work is left
unfinished).

The handoff should record:

- current objective,
- work completed,
- exact files and sections changed,
- important decisions,
- checks made, and their results,
- unresolved problems,
- recommended next step.

Do not turn a `HANDOFF.md` into a chronological diary.

Remove obsolete information as work progresses so that the document describes the **current
state of the work**, not the complete history of the repository.

Update `implementation.md` when the work changes a convention, requirement, decision, or
trap it records, or adds one that the next agent needs to know. An `implementation.md`
describes how things are and why, not their history.

Always tell the user about any change you make to an `AGENTS.md`.

## Referring to Work

Refer to a numbered or named grouping of work, such as slices, phases, steps, batches, or
chains of branches, only where a permanent document defines it, and name that document and its
section. A permanent document is one kept in the repository for its own sake, such as a design
document or an `implementation.md`. A task's text in a to-do or done list is not one, since it
moves or goes away. If a grouping is useful, write it into a permanent document first.

Otherwise, refer to work by what can be found later:

- a commit by its hash;
- a branch by its name, only while the branch exists;
- a task by its title;
- a document by its path and section;
- queued work by what it waits for.

This applies to everything left for others to read: to-do and done lists, `HANDOFF.md` and
`implementation.md` files, commit messages, and messages to the user and to other agents.

------

# 12. Suspending an Agent Session

When running autonomously on a series of tasks and the current session reaches 95% of either
the weekly or the hourly limit, preserve enough information to continue after the pause, then
pause it safely, so that the limits are not breached, unless the user explicitly directs
otherwise. Wait for the user to resume the session after the limits have been lifted.

------

# 13. Committing Changes to git

When working on an assigned task, work in a git branch specific to that task, with a name
starting with `claude/`. Commit changes to git when you are done with a task.

When you commit your changes, collect all the files you worked on and commit them to the
**local repository only**. **You are allowed to push ==only== if the user explicitly instructs
you to.**

When committing your changes to local, commit them with `AndreW <andrew@optimax.com>` as the
committer and `Claude Opus 5.5 Extra <claude-opus-5-5-extra@anthropic.com>` as the author (or
your own model's name and ID in the same form, if you are not Claude Opus 5.5 Extra). Give both
to the commit itself rather than changing the git configuration:
`git -c user.name="AndreW" -c user.email="andrew@optimax.com" commit --author="Claude Opus 5.5 Extra <claude-opus-5-5-extra@anthropic.com>"`.
A commit of only the user's changes (such as `TO-DO.md` and `DONE.md`) has the user as its
author too: leave out `--author`. A change the user dictated is the user's too, though you
typed it, such as a rule the user worded: commit it with the user as its author. When unsure
whose a change is, ask before committing. Do not put a `Co-Authored-By:` line, or any other
attribution, in the commit message, even if your tool adds one by default. A commit message
names no machine in full: write a machine's name without its digits (`PC1234` is `PC`).

------

# 14. Data Access

You must never access network or removable drives without explicit authorization. Only access
local hard drives.

------

# 15. Authority

When instructions conflict, use the following priority:

1. The user's explicit instruction in the current task.
2. The root `implementation.md`.
3. This `AGENTS.md`.
4. `HANDOFF.md`, for current-state information.
5. Existing conventions inferred from the documents.

The current files remain authoritative regarding what they actually say.

When uncertain about a decision that could materially affect what the documents require, ask
before making the change.
