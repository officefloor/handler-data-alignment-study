# handler-data-alignment-study: working notes for Claude

## What this is

A study of whether the way code is decomposed follows its data, or another force. Read `README.md`, then
`IDEA.md`, `LITERATURE.md` and `QUESTIONS.md`.

**Where it stands (30 December 2026):** first pass of the literature done, and its findings added to the
questions. Q1 to Q20 and Q23 decided: three styles (no injection, Spring, OfficeFloor), explored on petclinic and
confirmed on Runs A, B and C. No code written, nothing measured.

**Next:** Q22, put to the author with a proposal under it. Q21 is discussed but not decided (notes under it); the author will come back to it.
Q22 (telling the rival forces apart) is needed before the prototype. A few sources are still to be read (`LITERATURE.md`).

## Rules

1. **Literature first** (the author asked for this order). Bring its findings into the questions before
   putting them to the author.
2. **One question at a time,** in the order of `QUESTIONS.md`, with enough context for a high schooler to
   decide: a concrete picture first, then the options. Wait for the answer. Write it, with its date and
   reason, under the question, and update "Decided so far".
3. **A leaning is not a decision.** Do not build on one as if the author had agreed to it.
4. **The shape of the tree is not judged** (the author): only whether the decomposition into trees
   goes well with the data or follows another force, by the three comparisons of Q10 (rival forces first,
   then near misses and chance). No judge says which data belongs
   together (`QUESTIONS.md`, Q10).
5. **Even-handed between the forms.** A measure must be able to go against OfficeFloor as easily as against
   Spring, and results are reported alike whichever way they fall.
6. **Never read the data locked by placement-choice-study** (its `CLAUDE.md`, rule 1): the ui runs
   (`~/placement-gravity-data/officehq-*`), `open-source-human-confirm`, `open-source-agent` and
   `open-source-human`. Do not even list their contents. Petclinic is free to explore.
   Runs A, B and C are this study's confirmation data (Q16): they open only once that study's tag `plan-v1` is set
   and this study's plan is fixed.
7. **Check sources.** Cite only what has been found and read, and only as far as `LITERATURE.md` says it was read.

Carried over from placement-choice-study, for the author to change:

8. Every reported result comes from a committed script, with its inputs recorded. Scratch work is a lead.
9. Commit, push or tag only when the author asks.
10. Explain plainly, and number lists so the author can answer by number.
11. Before heavy work, check that no step of another study is running: the machine has 14 GB.
12. Tracked files do not name the author.
