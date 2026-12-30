# handler-data-alignment-study

Does the way code is decomposed follow its data, or is another force at work?

A handler is a method the framework calls, and each handler sets off a tree of method calls that uses a group of data. This
study asks whether that decomposition into trees goes well with the data: whether the trees separate the data more cleanly
than chance would. Where they do not, it asks what they follow instead. The shape of the tree is not judged, and
nobody decides beforehand which data belongs together.

**Status (30 December 2026): first pass of the literature done, and most of the questions decided. Nothing is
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
