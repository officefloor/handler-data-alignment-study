# The questions to decide

To be taken **one at a time, in order, after the literature study** (`LITERATURE.md`), which may change,
answer or add to them. Each has enough background to decide without other reading. "Leaning" is Claude's
suggestion, not a decision.

**Decided so far: none.**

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

*Leaning:* A as the question, B as the tool needed to answer it, C as something reported beside it.
*Depends on it:* everything after.

**Answer:**

### Q2. What do we expect to find, and what would prove us wrong?

If any result could be explained as a win, the study shows nothing. So we write down first what would
count against the idea.

- **A.** Predict that OfficeFloor groups data better.
- **B.** Predict nothing, and report what is found.
- **C.** Predict that OfficeFloor mixes unrelated data less, but splits related data more.

*Leaning:* C. It says what each form is likely to be bad at, so both can lose.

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

**Answer:**

### Q7. Is reading data the same as changing it?

Ten people reading a noticeboard is harmless. Ten people rewriting it needs agreement.

- **A.** Treat them the same.
- **B.** Keep them apart, and treat shared changing as the stronger tie.
- **C.** Count only changing.

*Leaning:* B.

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

**Answer:**

## Part D. Good or bad grouping

### Q9. How do we stop small pieces winning automatically?

Put every item you own in its own box and no box is ever mixed. But you will open twelve boxes to make
breakfast. If we only punish mixed boxes, whoever uses the most boxes wins, and that would be OfficeFloor.

- **A.** Punish only mixing.
- **B.** Punish mixing and splitting, and show the two separately.
- **C.** Combine both into one score.

*Leaning:* B. One score hides which fault each form has. **The study is not fair without this.**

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

**Answer:**

### Q17. How do we handle the two forms getting different instructions?

If one cook gets a detailed recipe and the other is told "cook as usual", the meals differ because of the
recipe as well as the kitchen. In petclinic, OfficeFloor's guide is long and says "one small function class
per step"; Spring's is a few lines asking for ordinary conventions.

- **A.** Accept it and say so.
- **B.** New runs with guides equally detailed.
- **C.** New runs with and without the guides.

*Leaning:* A for the exploration. B or C if new runs are chosen in Q16. C also tests whether agents find
OfficeFloor hard because they were trained on call-and-return.

**Answer:**

### Q18. Is it only Spring and OfficeFloor?

Two examples can show a difference, but not that every architecture of each kind behaves the same.

- **A.** These two only.
- **B.** Add a third style.
- **C.** Add open-source projects. *Weakness:* old versions often will not build or start.

*Leaning:* A first, with the claim kept to these two.

**Answer:**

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
