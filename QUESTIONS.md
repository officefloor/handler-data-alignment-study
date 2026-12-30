# The questions to decide

To be taken **one at a time, in order.** What the literature study (`LITERATURE.md`) says about each is
added under it, with the source's number there in brackets. Each has enough background to decide without other reading. "Leaning" is Claude's
suggestion, not a decision.

**Decided so far:**

1. **Q1** (30 December 2026): three styles compared: no injection, Spring's injection, OfficeFloor's function
   injection.
2. **Q16** (30 December 2026): explore on petclinic; confirm on Runs A, B and C.
3. **Q18** (30 December 2026): three styles, as follows from Q1 and Q16.

## Words used

- **Endpoint:** one thing you can ask the application to do, such as "add a visit for this pet".
- **Handler:** the first piece of code run for an endpoint.
- **Tree:** everything that code calls, and everything those calls call, drawn as branches.
- **Field:** one piece of data, such as an owner's telephone number.
- **Entity:** a group of fields for one real thing, such as an owner, a pet or a visit.
- **Cohesive:** belonging together. A cutlery drawer is cohesive; a junk drawer is not.
- **Form:** the way the application is built. Here, Spring or OfficeFloor.
- **Chain:** one AI agent solving the same list of problems from start to finish. There are many chains.

## Part A. What we are asking

### Q1. What is the one question of the paper?

Picture two people packing the same house. We could ask who packed *better*, or whether the *boxes they
were given* made good packing easier. Those are different studies.

- **A.** Architectures: does OfficeFloor let data be separated better than Spring?
- **B.** The measure: can we tell good grouping from bad in any code?
- **C.** The agent: when the architecture lets it separate data, does it?
- **D.** (added 30 December 2026) Three styles: does the way code is connected (no injection, Spring's injection,
  OfficeFloor's function injection) change how well it divides the problem's data?

*Leaning:* A as the question, B as the tool needed to answer it, C as something reported beside it.
*Depends on it:* everything after.

*From the literature:* The parts of B exist already (`LITERATURE.md` [1], [4]), so a paper that is only B would have less that is new. No one was found doing A.

**Answer:** D, three styles (the author, 30 December 2026). The author gave no reason of their own; the case put to
them was that Run C separates injection itself from how each framework uses it, and makes OfficeFloor one of
three rather than the one promoted. B as the tool and C reported beside it were suggested with it, and not
objected to.

### Q2. What do we expect to find, and what would prove us wrong?

If any result could be explained as a win, the study shows nothing. So we write down first what would
count against the idea.

- **A.** Predict that OfficeFloor groups data better.
- **B.** Predict nothing, and report what is found.
- **C.** Predict that OfficeFloor mixes unrelated data less, but splits related data more.

*Leaning:* C. It says what each form is likely to be bad at, so both can lose.

*From the literature:* Parnas [14] argued that dividing a program by its steps is nearly always wrong. OfficeFloor divides by steps, so C has a respected argument behind it.

**Answer:**

## Part B. The tree and its pieces

### Q3. Which piece of the tree do we judge?

Adding a visit needs the same data however the program is built. So if we judge whole endpoint trees, the
two forms should look nearly the same. The difference is in how each cuts the tree into pieces.

- **A.** The whole tree of an endpoint.
- **B.** The piece under each hook: in Spring the whole handler, in OfficeFloor each function.
- **C.** Each class.
- **D.** Each method.

*Leaning:* B as the main one, as it is what the architectures do differently, with C beside it, where
unrelated trees get stapled together. *Watch:* B gives OfficeFloor smaller pieces, which is why Q9
matters.

*From the literature:* The nearest work [1] judges groups of entities across whole controllers. Judging the piece under each hook was not found.

**Answer:**

### Q4. How do we treat code that several trees share?

A shared method is like a kitchen used by several flats. Does it belong to each flat, or to none?

- **A.** Count it in every tree that uses it.
- **B.** Treat it as a piece of its own.
- **C.** Both: in each tree for the tree's data, and by itself to ask whether its users need the same data.

*Leaning:* C.

**Answer:**

### Q5. Where does a tree stop?

Followed forever, a tree runs into the database and the libraries, which nobody on the project wrote.

- **A.** At the edge of the project's own code.
- **B.** At the repositories (the code that loads and saves data).
- **C.** At the database, reading the queries too.

*Leaning:* A, with fields named in the project's own query text added if that proves practical.

*From the literature:* [1] followed only applications using Spring Data repositories, because other database access was too hard to trace.

**Answer:**

## Part C. The data

### Q6. What counts as data?

To say two pieces use the same data, we must say how closely we look: "both use the owner", or "both use
the owner's telephone number"?

- **A.** Whole entities.
- **B.** Single fields.
- **C.** Fields, with entities reported beside them.

*Leaning:* C. Fields show a split inside an entity that entities would hide.
*Also to settle:* whether request and response objects, and values handed between steps, count as data or
are traced back to the entity field they carry.

*From the literature:* [1] counts whole entities. Grouping database columns by use is older work, still to be read, and may be the nearest at the level of fields.

**Answer:**

### Q7. Is reading data the same as changing it?

Ten people reading a noticeboard is harmless. Ten people rewriting it needs agreement.

- **A.** Treat them the same.
- **B.** Keep them apart, and treat shared changing as the stronger tie.
- **C.** Count only changing.

*Leaning:* B.

*From the literature:* [1] also keeps reads and writes apart.

**Answer:**

### Q8. What about code and data that touch everything?

Code that turns an owner into a reply reads nearly every field. Every item has an `id`. Counted plainly,
these make everything look related to everything.

- **A.** Count them like the rest.
- **B.** Leave them out by a fixed rule.
- **C.** Give less weight to a field the more places use it.
- **D.** Report with and without them.

*Leaning:* C for common fields, and copying code set apart by a rule on what the code does, never on its
name. Report D to show how much it matters.

*From the literature:* Long known: constructors touch nearly every field and make classes look cohesive. Leaving them out by rule is the accepted remedy [5].

**Answer:**

## Part D. Good or bad grouping

### Q9. How do we stop small pieces winning automatically?

Put every item you own in its own box and no box is ever mixed. But you will open twelve boxes to make
breakfast. If we only punish mixed boxes, whoever uses the most boxes wins, and that would be OfficeFloor.

- **A.** Punish only mixing.
- **B.** Punish mixing and splitting, and show the two separately.
- **C.** Combine both into one score.

*Leaning:* B. One score hides which fault each form has. **The study is not fair without this.**

*From the literature:* The trap is real: in [1] a group of one always scores perfectly, and cohesion rose with the number of groups. B already exists for use cases as a pair of scores [4], which could be adapted. Scattering has gone with more defects [8].

**Answer:**

### Q10. Who says what belongs together?

**The hardest question.** If we ask the program itself, every program agrees with its own arrangement. We
need a judge from outside.

- **A.** The crowd: many chains solve the same problems separately. Data most of them use together
  probably belongs together. *Weakness:* the chains may share the same AI habits.
- **B.** The problem text: read each problem and list the data it needs. *Weakness:* someone, or an AI,
  has to judge.
- **C.** Change: data that later problems change together belongs together. *Weakness:* it can only be
  known afterwards.
- **D.** Rules: fields that must agree, such as a start date before an end date. *Weakness:* few and hard
  to find.
- **E.** An expert.

*Leaning:* A with both forms counting equally, checked against B. If the two disagree often, stop and
think again. C is kept for Q12, so that the judge and the test stay separate.

*From the literature:* A new option for petclinic: **F.** the division its own team made when they split it into services: customers with pets, vets, visits [4]. *Weakness:* coarse, and petclinic only. No one was found using A, which would be new and so needs the check against B or F all the more.

**Answer:**

### Q11. If data does not belong together, must it be separated?

Some jobs really do need unrelated data: a booking page may show the vet, the pet and the weather. The
mixing is then in the problem, not the code.

- **A.** All mixing is a fault.
- **B.** Only mixing beyond what the problem needs is a fault.
- **C.** Mixing is fine in the piece that brings others together, and a fault in the rest.

*Leaning:* B. C is tempting, but needs a rule for which piece is allowed to mix.

**Answer:**

### Q12. How do we show it matters?

A tidy cupboard is only better if it saves you something later. Otherwise we have measured taste.

- **A.** No need: good grouping is good in itself.
- **B.** Show that bad grouping now predicts later cost.
- **C.** Show that a person agrees with the measure.

*Leaning:* B, with C as an early check on a few trees. *Also to settle:* the cost (old code rewritten,
other pieces dragged into a change, mistakes), and that it must predict **better than size alone**, as
large things cost more anyway.

*From the literature:* The hardest test. The usual class cohesion measure failed it once size was allowed for [6, 7]; cohesion inside functions passed when added to other measures [9, abstract only]. Use and change are known to disagree at times [3], so change is a real test.

**Answer:**

## Part E. Measuring it

### Q13. How do we build the trees?

OfficeFloor's plan is written down in its YAML. Spring works its plan out when it starts, so we may have to
start it and ask. Neither says what happens *inside* each piece.

- **A.** Read the source code.
- **B.** Read the compiled code with one tool for both, and add the framework's links: the YAML for
  OfficeFloor, the running application for Spring.
- **C.** Send real requests and record what runs.

*Leaning:* B, with C used to check it. C alone sees only the paths that were tried.

*From the literature:* Supported: ordinary tools miss much of a framework's wiring [16, 17], and recording took more effort without a better result [2]. Existing tools may do part of the work.

**Answer:**

### Q14. How do we know the trees are right?

A wrong map gives confident wrong answers, and a map that is worse for one form makes the comparison
unfair.

- **A.** Check some by hand.
- **B.** Compare with recorded requests.
- **C.** Both, with the errors counted for each form.

*Leaning:* C. *Also to settle:* how many errors are too many.

**Answer:**

### Q15. When do we measure?

A chain has many checkpoints, like save points in a game. Each one measured must be built and, for Spring,
started, which takes time.

- **A.** Only the end.
- **B.** Every few checkpoints.
- **C.** All of them.

*Leaning:* A for the prototype, then B. Q12 needs at least an early and a late reading. *Also to settle:*
what happens when a checkpoint will not build or start (leaning: reported as missing, never dropped
silently).

**Answer:**

## Part F. The evidence

### Q16. Which data do we explore, and which do we keep for the real test?

If you see the exam before you write your answers, passing proves nothing. So some data is for learning
and some stays unseen.

- **Petclinic chains:** free to explore, already well looked at.
- **The UI runs:** **locked** for placement-choice-study until it is registered. Opening them here first
  would spoil them there.
- **New runs:** cleanest, but they cost time and money.

Options for the real test: **A.** the UI runs, after placement-choice-study has read them; **B.** new runs;
**C.** no real test: say plainly that the paper is exploratory.

*Leaning:* explore on petclinic and decide after the prototype. For A, what was already seen of those runs
has to be stated.

*About Runs A, B and C* of `ui-long-degradation-test`: these are the UI runs of option A.
A and B cross Spring and OfficeFloor with two front ends, ten chains for each of the four pairings, to checkpoint 250; C is a backend without injection. They
stay locked until placement-choice-study sets its tag `plan-v1`, not set on this date. What using them asks:

1. This study's measure and predictions are fixed before the runs are opened.
2. What was already seen is stated: placement-choice-study's `PLAN.md` §11, row 32, records it, including how some
   OfficeFloor chains split or kept one large data store. That bears directly on this study, and was
   read here on 30 December 2026, before Q1 was decided.
3. The petclinic team's own division (Q10 F) does not cover this application, so another judge is needed.
4. Petclinic has only Spring and OfficeFloor chains, so the third style would be met for the first time in the real
   test. The tool needs trying on code without injection before then. How is still to be settled.

**Answer:** petclinic for exploration, Runs A, B and C for confirmation (the author, 30 December 2026; no
reason given). The runs stay locked until placement-choice-study's tag `plan-v1` is set *and* this study's own plan
is fixed.

### Q17. How do we handle the two forms getting different instructions?

If one cook gets a detailed recipe and the other is told "cook as usual", the meals differ because of the
recipe as well as the kitchen. In petclinic, OfficeFloor's guide is long and says "one small function class
per step"; Spring's is a few lines asking for ordinary conventions.

- **A.** Accept it and say so.
- **B.** New runs with guides equally detailed.
- **C.** New runs with and without the guides.

*Leaning:* A for the exploration. B or C if new runs are chosen in Q16. C also tests whether agents find
OfficeFloor hard because they were trained on call-and-return.

*From the literature:* In one study more detailed requirements did not improve agents' structure [11]. That was a different agent, so it is a hint only.

**Answer:**

### Q18. Is it only Spring and OfficeFloor?

Two examples can show a difference, but not that every architecture of each kind behaves the same.

- **A.** These two only.
- **B.** Add a third style.
- **C.** Add open-source projects. *Weakness:* old versions often will not build or start.

*Leaning:* A first, with the claim kept to these two.

*From the literature:* One preregistered study compared layers and slices with an agent, by cost only [13]. A third style has a precedent to follow.

*Bears on this:* Run C (see Q16) would be a third style, a backend without injection, already made. That would be B
without the cost of new runs.

**Answer:** B, the third style being Run C's backend without injection (follows from the author's answers to Q1 and
Q16, 30 December 2026).

## Part G. The project

### Q19. How does it relate to placement-choice-study?

- **A.** Finish and register that study first; here, only the literature, the questions and the prototype.
- **B.** Run both together.
- **C.** Put this one first.

*Leaning:* A. That study is close to being frozen, and both need the same machine.

**Answer:**

### Q20. What are the paper's words, and where does it go?

"Cohesion" already has many meanings in the field, and "tree" may suggest that the shape is being judged. To
settle: the name for the measure, the names for its two faults (working names: **mixed** and
**scattered**), and the venue, its deadline and its length.

*Leaning:* leave until the prototype shows what the measure sees.

**Answer:**

## Added later

New questions go here, numbered from Q21, so that the numbers above keep their meaning.

### Q21. How do we answer Parnas?

A recipe can be cut into steps (chop, fry, serve) or by what may change (the sauce, the cooker). Parnas argued
in 1972 that programs should be cut the second way [14]. OfficeFloor's pieces are steps. A reader who knows
the paper will ask whether the study's idea of a good division is the wrong one.

- **A.** Say so openly, and let the test of later cost (Q12) decide.
- **B.** Measure both: whether each piece holds data used together, and whether it holds what changes together.
- **C.** Leave it to the paper's discussion.

*Leaning:* A. It turns the objection into something the study can lose.

**Answer:**
