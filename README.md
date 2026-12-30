# tree-cohesion-study

Does the code divide a problem's data the way the problem does?

Handling a request sets off a tree of method calls, and each tree gathers a group of data. This study
asks whether that data belongs together for the problem and, where it does not, whether the
architecture let it be separated and whether the agent separated it. The shape of the tree is not
judged: only the data it holds together or splits apart.

**Status (30 December 2026): first pass of the literature done, and the first questions decided. Nothing is
built or measured.**

It compares three ways of connecting code: no injection, Spring's injection and OfficeFloor's function
injection. It is explored on petclinic and confirmed on runs kept unread until its plan is fixed.

| File | Holds |
|---|---|
| [`IDEA.md`](IDEA.md) | The thinking so far |
| [`LITERATURE.md`](LITERATURE.md) | The literature study: what was found, and what is still to read |
| [`QUESTIONS.md`](QUESTIONS.md) | The questions to decide, one at a time, with what the literature says about each |
| [`CLAUDE.md`](CLAUDE.md) | Working notes for Claude |

Order of work:

1. The literature study.
2. The questions, one at a time, each answer recorded in `QUESTIONS.md`.
3. A small prototype on one petclinic chain of each form, checked by hand.
4. A plan (`PLAN.md`), written from the answers and what the prototype shows.

It grew out of [placement-choice-study](../placement-choice-study), which asks a different question:
where new code goes, and what makes it pile up.
