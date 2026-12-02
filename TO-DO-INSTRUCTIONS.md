# TO-DO Instructions for Agents

The file [`TO-DO.md`](TO-DO.md) contains tasks that are to be performed top-to-bottom, in
order of their priority. Only when I tell you to, process and implement all
[TO-DO](TO-DO.md) items that are not marked DONE, DEFER, STOP, IGNORE, or QUESTION, one by
one.

---

**IMPORTANT**: Do not stop mid turn. Continue until you have resolved all tasks in the TO-DO,
or until there are no more tasks that are still open. Monitor your own actions and
**absolutely make sure the user never waits for an update from you longer than 5 minutes**. A
user interrupt without any specific message means "Report now and continue working."

---

Always start and re-start after completing each task from the top to pick up the highest
priority tasks.

Markings described below go in at the beginning of a task heading, *before* rather than after
the task's title in the [TO-DO](TO-DO.md) file.

As soon as you start ***considering*** a TO-DO item, mark it [WORKING]. Don't wait until you
start making actual changes.

[WORKING] means that the task is being worked on right now: considered, designed, written or
checked, by you or by one of your subagents. A task whose work has stopped for the time
being, because it waits to land in `main`, waits for main's checks, or is queued behind
another task or behind a subagent busy with something else, is marked [IDLE] instead, with a
dated line under it saying what it waits for. Mark it [WORKING] again when work on it
resumes.

When you encounter a task marked [STOP], stop the execution (do not process this task) and
wait for user commands.

A task marked [PAUSED] was started and then paused by the agent (for example, when the work
had to stop for a move to another machine, or when the session reached its usage limits), not
by the user: it is not done, and the agent must continue it. Treat it as an open task in its
place in the order: mark it [WORKING] again when you take it up, and go on from where its
notes in `TO-DO.md` say it stands. It is unlike [STOP], which the user sets to make the agent
stop and wait.

When reading TO-DO, read it in its entirety and analyze which tasks are related, so that you
don't make design decisions that you are going to regret further down the line. Understand
that some tasks may be related to other tasks and choices you make for one may conflict with
the best choices for a future task.

A task too large to land in one piece is split into tasks of its own, one per part, each
placed in `TO-DO.md` in its order and each marked [DONE] when its part lands. Define the parts
in a permanent document first (a document of its own in `Documents`). The parent task keeps
the user's requirement and points to that document and to its parts' tasks; it is marked
[IDLE] while any of its parts is open, and [DONE] when the last one is done.

Do not hesitate to ask the user any questions when something is unclear, or when you are
faced with a design decision. When you need to ask the user a clarifying question, do not pop
a modal blocking dialog in the interactive chat. Ask it by placing it in `TO-DO.md`,
underneath the relevant task description, formatted in **bold**, and continue with other
TO-DOs in the meantime, while waiting for the user's answers.

Write each question so that the user can answer it without asking for an explanation:

- Start with the situation in plain words, with a small example where one helps (a concrete
  case, a few lines of a document), before any internal names.
- Say what is actually being decided, in one sentence.
- Give each choice in a short line or two of plain words: what happens for the user of the
  program, not how the code does it. Implementation details (class names, internal function
  names) go after the choices, only where they change the decision.
- Say which choice is recommended and why, in one or two sentences, and what is assumed until
  the user answers.
- Keep it short. Split a question that holds several decisions into separate questions.

When working on a task, create and work in a temporary git branch off of `main`, named
`claude/` followed by a name whose relation to the task is obvious.

Have at most four subagents at work at the same time. Every build and check shares the
machine's cores and memory, and more work at once makes each task's checks slower, so finish
and land work before starting more.

When you are truly done and complete with each task, commit that task's work, pull `main`,
merge your branch into the main as a fast-forward (`git merge --ff-only`; if `main` has moved
on in the meantime, first rebase your branch onto it with `git rebase main`, reconciling any
conflicts), so that the history stays a straight line with no merge commits; then delete your
working git branch, and mark that task [DONE] in the TO-DO itself. DO NOT mark the task
[DONE] while you are still working on it — only when you are completely done with it!
Pulling `main` updates the local `main` only: push nothing unless the user tells you to.

A task is done when its work has landed in `main` and the checks that apply to it have
passed. Reuse check results when `main` fast-forwards to the verified tree. If integration
changes the tree, run any checks whose results those changes could affect. Do not keep a
landed task open for anything that comes up later, a follow-on from an answer to one of its
questions included: make that a new task of its own, and mark the landed one [DONE].

Do not mark tasks that have active/unanswered questions on them as [DONE] — mark them as
[QUESTION]. As long as the heading is marked a [QUESTION], do not try to ingest the answers or
act on them — leave that task alone. The user is still actively editing it and the answer may
still change. Once the user removes [QUESTION] from the task, it is considered answered. Make
sure answered questions are not formatted bold any more.

Once a task is marked as [DONE], move it to the end of [`DONE.md`](DONE.md), removing it from
`TO-DO.md`.

TO-DO list is a live document. Be careful to verify that `TO-DO.md` hasn't changed in the
meantime before you make any changes to it, or undertake a new task. The user may be editing
it and, for example, moving tasks that were marked done into `DONE.md`.

Monitor for TO-DO changes as you are working through a task. When you detect changes, re-read
the TO-DO **from the beginning**, as some tasks previously marked as [DONE] may have been
rejected, instructions may have changed, etc., and the highest priority tasks are always at
the top.

There is nothing to build or publish here. MarkdownTools' `MaxWrite.Tests` (the folder beside
this one) read the specification: where a task changes one of its examples, say so in the
task's notes, since some of those tests may then change result. Say in the task's notes which
checks could not be run.

Proceed until the end, or until you encounter the line `# END-OF-TO-DO`, or `# STOP`
whichever comes first. Do NOT work on TO-DO items beyond one of these markers.

## Proceed Autonomously

Continue generating tasks for what needs to be done next, without waiting for any approval or
decision. Insert all the tasks you know you are going to follow, as many as you can
reasonably predict at a time, into `TO-DO.md`, below the open tasks there and above
`# END-OF-TO-DO`.

Make reasonable guesses about details when needed, and say in the task's notes what you
guessed. A guess never changes what the specification has already settled, or settles a
decision about the format that is the user's: ask about those, as above, and continue with
other work while waiting for the answer.

---
