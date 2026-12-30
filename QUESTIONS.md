# The questions to decide

To be taken **one at a time, in order.** What the literature study (`LITERATURE.md`) says about each is
added under it, with the source's number there in brackets. Each has enough background to decide without other reading. "Leaning" is Claude's
suggestion, not a decision.

**Decided so far:**

1. **Q1** (30 December 2026): three styles compared: no injection, Spring's injection, OfficeFloor's function
   injection.
2. **Q2** (30 December 2026): a trade-off predicted. OfficeFloor groups entities best with least unrelated code, but
   can lose by spread; no injection has focused endpoints but the most unrelated code; Spring lies between on
   unrelated code.
3. **Q3** (30 December 2026): judge the call-and-return tree under each initial method: one for a Spring or
   no-injection endpoint, one for each function in OfficeFloor.
4. **Q4** (30 December 2026): shared code counts in every tree that calls it, and re-use between trees is measured.
   Predicted: the higher the re-use, the more data in those trees, less so in OfficeFloor; Spring re-uses most within
   its trees, no injection least.
5. **Q5** (30 December 2026): a tree ends where the project's own code ends.
6. **Q6** (30 December 2026): data is counted by field, with entities beside.
7. **Q7** (30 December 2026): uses of data are divided into create, read, update and delete: reads are a tree's inputs,
   the rest its outputs. Loading is not use. Cascaded deletes are marked indirect and reported apart.
8. **Q8** (30 December 2026): common uses (an entity with the action on it) are set apart as a base set. A fixed rule and an
   outlier rule are explored against each other.
9. **Q9** (30 December 2026): mixing and spread are reported separately, spread counted by entity and action.
10. **Q10** (30 December 2026): no outside judge. Does the decomposition go well with the data, or is another force at work?
    Three comparisons: rival forces (the main one), near misses, and chance as the floor.
11. **Q11** (30 December 2026): mixing is part of the solution, a fault only when not well isolated. Predicted: reads spread,
    creates, updates and deletes do not.
    Measured inside each chain; styles compared by their chains' results.
12. **Q12** (30 December 2026): the study shows decomposition; whether poor isolation goes with more old code disturbed later is
    a second, exploratory result, and may be left to a later study.
13. **Q13** (30 December 2026): trees are built by reading source and compiled code, nothing run. Their starting methods come from
    each framework's architecture.
14. **Q16** (30 December 2026): explore on petclinic only; confirm on all of Runs A, B and C.
15. **Q18** (30 December 2026): three styles, as follows from Q1 and Q16.
16. **Q23** (30 December 2026): an entity is a database table and a field a column, in every style.
17. **Q14** (30 December 2026): the tool is checked on examples with known answers and on hand-traced trees, errors counted
    for each style; at least 95% of uses found and 95% of reported uses true, no style more than 3 points behind.
18. **Q15** (30 December 2026): checkpoint 1 then every 10th to 60 on petclinic; checkpoint 1 then every 25th to 250 on Runs
    A, B and C.
19. **Q17** (30 December 2026): the difference in instructions is accepted and stated: each style has reasonable prompts in
    keeping with its architecture.
20. **Q19** (30 December 2026): both studies explore, are tagged as ready, and only then open the run data; anything after
    that is exploratory.
21. **Q20** (30 December 2026): the measure is handler-data alignment, its faults mixing and spread; the venue waits for the
    prototype.

## Words used

- **Endpoint:** one thing you can ask the application to do, such as "add a visit for this pet".
- **Handler:** any method the framework calls. Spring and no injection have one for an endpoint; OfficeFloor has several.
- **Tree:** a handler method and everything it may call, and everything those calls may call, drawn as branches. One
  handler, one tree (the author, Q3).
- **Field:** one piece of data, such as an owner's telephone number: a column in the database (Q23).
- **Entity:** a group of fields for one real thing, such as an owner, a pet or a visit: a table in the database (Q23).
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

*What the author expects (30 December 2026), before anything is measured. Not yet the final answer:*

| | Entities grouped by the endpoint's problem | Unrelated code in the files it passes through |
|---|---|---|
| **OfficeFloor** | Best | Least |
| **Spring** | Less, with more spill-over | More |
| **No injection** | Good: endpoints may be focused, not pulling everything in through dependencies | Much the most, from the concentration it requires |

The differences should show mostly at endpoints needing several entities. *Claude's points:* (1) OfficeFloor is
expected to win both columns, so a third is needed where it can lose: how many files an endpoint is spread over.
(2) The no-injection row was written after Run C's backend was seen to be the most concentrated (Q16), and the
paper must say so.

*How OfficeFloor can lose, in the author's words (30 December 2026):* "if it shows a lot of entities across many trees it wins
nothing on cohesion. We should see isolation of entities to the handler trees solving the part of the problem
with those entities." (`IDEA.md`, 28 to 32.)

**Answer:** a trade-off is predicted, so that each style can lose (the author, 30 December 2026):

1. **Entities grouped by the endpoint's problem:** OfficeFloor best, Spring less. No injection good, its endpoints being
   focused.
2. **Unrelated code in the files passed through:** OfficeFloor least, Spring more, no injection much the most.
3. **Spread:** OfficeFloor can lose "by too much spread".
4. The differences show mostly at endpoints needing several entities.

*Not settled by the author:* the order of Spring and no injection on spread (Claude proposed OfficeFloor most, Spring
between, no injection least), and how much spread is too much, which belongs to Q9.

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

**Answer:** B, the tree under each initial method (the author, 30 December 2026). A tree is a call-and-return
structure starting with the first method called, followed to everything potentially called. So a Spring or
no-injection endpoint is one tree, and an OfficeFloor endpoint is one tree for each function.

1. *Reason, in the author's terms:* this is where OfficeFloor "can come unstuck by having too many entities over
   smaller trees and not showing clear differentiation of trees solving cohesive problems".
2. *What it says of other questions:* data arriving as parameters counts, not only fields, as entities are likely passed
   in while the injected objects are the repositories (Q6). "Potentially called" means reading the code, not only
   recording runs (Q13).
3. *Claude's points, not decided:* smaller trees hold fewer entities by themselves, so few entities in a tree is no
   win alone. The trees of one endpoint must also differ in their entities. Spread (Q2) is counted for each
   endpoint, over all its trees. Whether an entity passed in counts by all its fields or only those touched is Q6.

### Q4. How do we treat code that several trees share?

A shared method is like a kitchen used by several flats. Does it belong to each flat, or to none?

- **A.** Count it in every tree that uses it.
- **B.** Treat it as a piece of its own.
- **C.** Both: in each tree for the tree's data, and by itself to ask whether its users need the same data.

*Leaning:* C.

**Answer:** a different angle: re-use (the author, 30 December 2026). Sharing is logic written once and used again, so
the re-use of methods between trees is captured, and shared code counts in every tree that calls it.

1. *What it shows:* whether the code is decomposed into suitable methods.
2. *What it cannot show:* whether several methods do similar things, without interpreting what each is for.
3. *Asked with it:* does this clustering pull in more data than in the other architectures?
4. *Predicted:* yes: the higher the re-use, the higher the data expected in those trees.

*Claude's points, not decided:* (a) Larger trees hold more shared methods and more data simply by being larger, so the
prediction needs testing at equal tree size. (b) The telling part is data that comes in **only** through shared
methods and that the endpoint does not need. (c) OfficeFloor re-uses in two ways, a method called from several trees and
a function configured into several flows; the second is in the YAML, and missing it would under-count
OfficeFloor. (d) Two trees writing the same field through no shared method is a hint of duplicated logic, not proof.

*Which style re-uses most (the author, 30 December 2026):*

1. **Spring** most within its trees: all of an endpoint is under one handler method, with little opportunity to break out.
2. **OfficeFloor** re-uses in the endpoint's YAML, so each re-used function lives in its own tree, likely called directly by
   OfficeFloor. The link between re-use and data is therefore expected to be weaker there.
3. **No injection** least: nothing is injected for re-use, and there is likely a lot of duplication.

*Claude's points, not decided:* re-use is counted in two columns, inside trees (method calls) and between trees (the
YAML), so that neither style's kind is missed. Duplication cannot be read from re-use; copied text can be found by a
clone detector, but the same logic written differently cannot.

*Said again by the author, 30 December 2026, to keep the tree in view:* OfficeFloor has the best ability to separate
call-and-return code into cohesive trees. Spring injects within its tree to bring in re-use. No injection does not, so
unless it calls many static methods it likely duplicates logic.

*Claude's points, not decided:* (a) No injection can also re-use by creating an object (`new`) and calling it, so that is
counted with static calls. (b) By the definition, a Spring filter, interceptor or advice is also a method the
framework calls, so it is a handler with its own tree. Spring then sometimes has more than one for an endpoint.
placement-choice-study's `PLAN.md` §11, row 26, found such classes in petclinic's Spring chains.

*The author agreed on (b), 30 December 2026:* Spring's filters and the like are separate trees, allowing for cohesiveness in
each. Handlers are provided by the architecture, so this is about what an architecture provides for creating cohesive
trees of logic (`IDEA.md`, 34). Objects a handler creates are not separate trees: constructors
and methods alike are calls within its tree, and count only towards re-use between trees (the author, same day).

### Q5. Where does a tree stop?

Followed forever, a tree runs into the database and the libraries, which nobody on the project wrote.

- **A.** At the edge of the project's own code.
- **B.** At the repositories (the code that loads and saves data).
- **C.** At the database, reading the queries too.

*Leaning:* A, with fields named in the project's own query text added if that proves practical.

*From the literature:* [1] followed only applications using Spring Data repositories, because other database access was too hard to trace.

**Answer:** A, where the project's own code ends (the author, 30 December 2026). *Reason:* it is a clean way to focus on the
code, and the trees, managed by the AI or developer. This includes the repositories' own code and queries written in the
project, as put to the author with the question.

*Claude's point, not decided:* petclinic has three versions of each repository (JDBC, JPA, Spring Data) and one runs
at a time; follow only that one, the same for every style.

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

**Answer:** C, fields with entities beside them (the author, 30 December 2026). *Reasons:*

1. It gives a clear answer on small CRUD-like operations that update single fields, with no save button for the whole
   entity.
2. It lets us draw whether the use of the entities splits cleanly across trees.

The data that matters is what the repositories return and what is persisted (`IDEA.md`, 30), so values in request and
response objects are traced back to the entity fields they carry, as put to the author with the question. *Claude's
point, not decided:* report entities as the main picture, and count the fields a tree touches, not all the fields of an
entity it is handed.

### Q7. Is reading data the same as changing it?

Ten people reading a noticeboard is harmless. Ten people rewriting it needs agreement.

- **A.** Treat them the same.
- **B.** Keep them apart, and treat shared changing as the stronger tie.
- **C.** Count only changing.

*Leaning:* B.

*From the literature:* [1] also keeps reads and writes apart.

**Answer:** B taken further: divide along create, read, update and delete (CRUD) (the author, 30 December 2026).

1. *Reason:* a cohesive tree is really a function in itself. It draws in its inputs (reads) and has its outputs (writes).
2. Creating and deleting entities are included, and each is kept separate.
3. *A problem to handle:* a delete can cascade across the entities, so several are involved without being called
   directly.
4. *Loading is not use* (the author, same day): what is loaded is about efficiency, typically left joins in the database. An
   entity counts towards a tree only if the code uses it.

*How each use counts* (proposed by Claude, agreed by the author, 30 December 2026):

1. **Read:** counts when the tree's code uses the entity or a field of it, never because it was loaded.
2. **Create and update:** count where the tree's code makes the entity or sets its fields, even if saving another entity
   is what stores it. So a cascaded save needs no mark of its own.
3. **Delete:** the entity the code deletes counts as direct. Those removed by cascade are real outputs that no code in the
   tree names, so they are marked **indirect** and reported apart. They do not affect whether the tree is judged
   cohesive.

*Seen in petclinic* (final code of one chain of each style, a scratch look): both run Spring Data JPA, where `Owner` cascades
to its pets and `Pet` to its visits, so deleting an owner removes three kinds of entity while the code names one. The unused
JDBC version writes the same deletes out by hand. So the cascade settings have to be read, and all styles compared on the
same kind of database access. *(Not possible for Run C; Q23 replaces it.)*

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

**Answer:** a base set, found by two rules explored side by side (the author, 30 December 2026).

1. What is base is an **entity with the action on it**, not the entity alone. Mostly it will be reading, but not only:
   an audit entry could be created in every tree. The author does not expect that in petclinic; it could be so in Runs
   A, B and C.
2. A base entity is used significantly more across the trees than the others.
3. Large parent entities at the top of the data (user, owner) may fall into this too, especially as a user is making the
   request.
4. Explore a **fixed rule** and an **outlier rule**, and see how they fare against each other.

5. Count over **trees**, by the study's definition of a tree. A user read in every tree is simply a read in each. If the
   first function creates an audit entry and every later tree updates it, *update* is the base use, and *create* is not, as
   it happens in fewer trees.
6. Exploring both rules may also show that they need adjusting, or that another way of finding base entities is needed.

7. Record the endpoint against each tree too, as a check beside the count by trees. The author's caution: a Spring filter may
   not be tied to an endpoint without counting it for all of them or interpreting its code.

*Claude's points, not decided:* (a) OfficeFloor's YAML names the endpoint of every tree, and Spring's and no injection's main
handlers are each mapped to one. Only filters and the like are in doubt: use the addresses they are registered for, and
where that is everything, mark the tree **shared by all** and never guess from its code. (b) *Withdrawn:* that base must
hold in all three styles. Chains design their own endpoints (Q11), so it is found in each chain by the same rule. (c) Report with and without the base set. (d) An outlier
rule expects few outliers, so many base entities would hide from it. Petclinic has only eight entity classes, so it
is a weak place to try one. (e) Choose between the rules by whether they pick sensible entities and hold steady across
chains, never by which style they favour, and before the confirmation data are opened. (f)
`complexity-concentration-study` has outlier rules already written, to look at first.

### Q9. How do we stop small pieces winning automatically?

Put every item you own in its own box and no box is ever mixed. But you will open twelve boxes to make
breakfast. If we only punish mixed boxes, whoever uses the most boxes wins, and that would be OfficeFloor.

- **A.** Punish only mixing.
- **B.** Punish mixing and splitting, and show the two separately.
- **C.** Combine both into one score.

*Leaning:* B. One score hides which fault each form has. **The study is not fair without this.**

*From the literature:* The trap is real: in [1] a group of one always scores perfectly, and cohesion rose with the number of groups. B already exists for use cases as a pair of scores [4], which could be adapted. Scattering has gone with more defects [8].

**Answer:** B, both reported separately (the author, 30 December 2026).

1. **Mixed:** one tree handles several unrelated entities.
2. **Spread:** the work on one entity is divided over several trees of the same endpoint, counted by **entity and action**. Three
   trees that all update the visit are spread; one that reads it, one that creates it and one that updates it are not.

*Since Q10:* no one says which entities are unrelated, so mixing is how many entities a tree handles, read against
chance. *Still open:* how much spread is too much.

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

**Answer:** no judge of what belongs together (the author, 30 December 2026). We do not overly need to know which
entities are cohesive with each other. We look for decomposition that **looks cohesive**: does the decomposition go well with
the data, or are we discovering another force to be reckoned with in decomposition?

**The comparison is with chance** (proposed by Claude, agreed by the author, 30 December 2026).

1. "Looks cohesive" needs something to be compared with, or any pattern could be called cohesive.
   Deal the same data out to the same trees at random, keeping how many each tree uses and how common each use is, and see
   how much more separate the real trees are. This needs no judge, and small trees gain nothing by being small.
2. If the trees do not follow the data, see what they do follow. Candidates: the kind of step (check, load, save), the
   convention of the style, re-use, and size (the gravity of placement-choice-study).
3. The study can then say a decomposition follows its data, not that it is the *right* one for the problem. The three styles
   solving the same problems is what keeps the comparison fair.
4. `README.md` and `CLAUDE.md`, rule 4, were reworded to match.
5. The crowd of chains as judge, listed as new in `LITERATURE.md`, is no longer used.

*From the search asked for by the author (30 December 2026; `LITERATURE.md` [20] to [28]):* plain chance is too easy. In [21] none of 233
million random arrangements matched the developers' own, so all three styles would probably pass.

**Three comparisons are used, rival forces the main one** (proposed by Claude, agreed by the author, 30 December 2026):

1. **Chance, as the floor.** Shuffle which tree uses what, keeping how many uses each tree has and how common each is [26]. Report how far
   above chance each style is, not only whether it is.
2. **Near misses.** Move or swap one use between two trees of the same endpoint. How many such small changes would separate the
   data better? [21] This tests whether the handlers on offer were well used. An endpoint with one tree has nothing to swap.
3. **Rival forces.** Measure how well the trees agree with each candidate force (data, step, convention, re-use, size) on one
   yardstick, as [20] did for packages.

*A limit:* with few trees or few entities there are few ways to shuffle, so the first is done over the whole application and
not for each endpoint.

### Q11. If data does not belong together, must it be separated?

Some jobs really do need unrelated data: a booking page may show the vet, the pet and the weather. The
mixing is then in the problem, not the code.

- **A.** All mixing is a fault.
- **B.** Only mixing beyond what the problem needs is a fault.
- **C.** Mixing is fine in the piece that brings others together, and a fault in the rest.

*Leaning:* B. C is tempting, but needs a rule for which piece is allowed to mix.

**Answer:** none of these; mixing is part of the solution (the author, 30 December 2026).

1. The problem requires a function as its solution. That function takes its inputs and creates its outputs, and that mix
   is right for the problem.
2. It is a fault only when it is **not well isolated**.
3. *Predicted:* reads are spread well across the trees. Creates, updates and deletes show little spread. Even the reads
   should be isolated to the appropriate decomposition of the solution.
4. *A fact about the data:* in Runs A, B and C each chain designs its own endpoints, so the same endpoint cannot be found
   across chains or styles.

**Every measure is taken inside one chain, and the styles are compared by their chains' results** (proposed by Claude, agreed by
the author, 30 December 2026). What is held still is the list of requests, not the endpoints.

*What follows (Claude):* (a) Entities are probably each chain's own
design too, so the base set (Q8) is found in each chain by the same rule, not once for all styles. (b) For each entity and
action, count how many of the chain's trees do it. Styles have different numbers of trees, so the shuffle of Q10 is what
makes those counts comparable.

### Q12. How do we show it matters?

A tidy cupboard is only better if it saves you something later. Otherwise we have measured taste.

- **A.** No need: good grouping is good in itself.
- **B.** Show that bad grouping now predicts later cost.
- **C.** Show that a person agrees with the measure.

*Leaning:* B, with C as an early check on a few trees. *Also to settle:* the cost (old code rewritten,
other pieces dragged into a change, mistakes), and that it must predict **better than size alone**, as
large things cost more anyway.

*From the literature:* The hardest test. The usual class cohesion measure failed it once size was allowed for [6, 7]; cohesion inside functions passed when added to other measures [9, abstract only]. Use and change are known to disagree at times [3], so change is a real test.

**Answer:** B, as a second result and only as a guess (the author, 30 December 2026). Inside a chain, does poor isolation of an
entity go with more old code disturbed later?

1. It may be left to a later study of consequence.
2. *Reason:* this study at least gives a way of **seeing** decomposition; **why**, and what it costs, can be discovered later.

*What follows (Claude):* it is exploratory. No claim of the paper rests on it, and it is reported whichever way it falls,
against size alone. Old code disturbed is defined as in placement-choice-study (`PLAN.md`, H16): existing lines a request
removes or rewrites.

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

**Answer:** A and B; no recording of requests (the author, 30 December 2026). The code is read, source and compiled, and nothing
has to be run.

1. *Where trees start* comes from the **architecture of each framework**: which methods it calls. That is separate from the
   call-and-return tree followed from each such method.
2. **OfficeFloor:** through the YAML.
3. **Spring:** through its annotations and its conventions for configuring endpoint handling.
4. **No injection:** whatever means it has to hook an endpoint to a method.
5. Each is also checked for filters and any other trees the framework calls.

This replaces `IDEA.md`, 15 and 16, as to following Spring's wiring from its running state.

*What follows (Claude):* (a) For each framework a written list is made of every way it can call the application's methods, from
its documentation, before any chain is read. A way missed is a whole kind of tree missed, so the lists need the same care for
each. (b) In Spring, which class stands behind an injected interface is worked out from annotations and the active profile;
where it cannot be, it is reported. (c) Each version measured must compile, but not start.

### Q14. How do we know the trees are right?

A wrong map gives confident wrong answers, and a map that is worse for one form makes the comparison
unfair.

- **A.** Check some by hand.
- **B.** Compare with recorded requests.
- **C.** Both, with the errors counted for each form.

*Leaning:* C. *Also to settle:* how many errors are too many.

*Where this stands (30 December 2026): put to the author, not answered.* Recording requests was ruled out in Q13, so B is gone. What
was proposed:

1. **Examples with known answers.** Small applications written in each style, where every tree and every table it uses is known: a filter, a
   cascaded delete, a function used by two endpoints, a query in SQL. They also supply the no-injection code petclinic lacks.
2. **Hand checks.** Trees picked at random, the same number for each style, each traced **before** the tool's answer is seen.
3. **Errors counted for each style.** Suggested targets: at least 95% of the entity uses right in every style, and no style more than 3
   points behind another. If missed, the tool is fixed before going on.
4. *A gap:* with Run C locked, no injection rests on the known examples until the runs are opened; then a sample is checked by hand
   before any result is looked at.

**Answer:** the proposal above, with one addition (the author, 30 December 2026). *Reason:* the tool needs testing to verify it, as there
is no equivalent of Run C (no injection) to explore on.

1. Known examples, hand checks and errors counted for each style, as proposed.
2. **Addition** (proposed by Claude): uses **missed** and uses **invented** are counted apart, and each must be at least 95% right, so
   that a tool claiming every tree uses everything cannot pass. That is, at least 95% of the true uses are found, and at least
   95% of the uses reported are true. No style more than 3 points behind another on either.

*Still to set:* how many trees are checked by hand for each style.

### Q15. When do we measure?

A chain has many checkpoints, like save points in a game. Each one measured must be built and, for Spring,
started, which takes time.

- **A.** Only the end.
- **B.** Every few checkpoints.
- **C.** All of them.

*Leaning:* A for the prototype, then B. Q12 needs at least an early and a late reading. *Also to settle:*
what happens when a checkpoint will not build or start (leaning: reported as missing, never dropped
silently).

**Answer:** set checkpoints (the author, 30 December 2026).

1. **Petclinic:** checkpoint 1, then every 10th: 1, 10, 20, 30, 40, 50, 60.
2. **Runs A, B and C:** checkpoint 1, then every 25th: 1, 25, 50, 75, 100, 125, 150, 175, 200, 225, 250.

*Put with the question and not objected to:* a checkpoint that will not compile is reported as missing, never dropped
silently. Nothing needs to start (Q13).

*Reason, in the author's terms:*

1. The measure is a snapshot: at any point it shows how well placement is going, so it can be run on the end state alone to
   see the results.
2. A trend is also wanted, but compiling every checkpoint is extremely time consuming. The set checkpoints are an
   approximation, to see if anything is there: a trade of accuracy against time.
3. If something is there, further checkpoints may be run for more accuracy. Clear early markers of the different end states
   may already show enough.

*Claude's point, not decided:* before the confirmation data are opened, the plan should say what would lead to running
further checkpoints, so the choice is not seen as made to suit a result.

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

*Is part of Runs A, B and C already set aside for exploring?* (looked for on 30 December 2026 at the author's request, in the
plans, notes, configuration and history of placement-choice-study, placement-gravity-study and the UI harness; no run was opened.)
**None was found.** placement-choice-study's `runs.yaml` locks chains 1 to 10 of all four Spring and OfficeFloor stacks. The
nearest thing is placement-gravity-study's pilot: one Spring and one OfficeFloor chain, kept out of its analysis, but of
**petclinic** (chain 9 of `blind-202608100006`).

**No chain of Runs A, B and C is used for exploring** (the author, 30 December 2026). Taking one from each stack was considered and
turned down: it creates more problems than it is worth. Exploring can follow the confirmation, possibly setting up
another data set to try things on.

*What this leaves, not decided:* the tool still needs trying on code without injection before the confirmation (point 4
above). A small example written for its tests, with the right answers known beforehand, would do for finding faults.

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

**Answer:** A, accept it and say so (the author, 30 December 2026).

*Reason, in the author's terms:*

1. New runs would take weeks. They may be done, but there is enough data now to get some results.
2. The prompts differ only to allow for the AI having seen much Spring code and very little OfficeFloor code.
3. Tweaking prompts is covered by many other studies. This one looks at how architecture constrains things, with
   "reasonable" prompts that keep to the architecture's style.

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

**Answer:** side by side, each fixed before the runs are opened (the author, 30 December 2026).

1. The runs are done and their data is fixed.
2. Each study does its own exploration and is then tagged as ready.
3. Nothing changes after that, and both can open the run data and execute their scripts.
4. Anything further from that point is exploratory.

*Read with Q16 (Claude):* this study still opens the runs only once placement-choice-study's tag `plan-v1` is set and this study's
own plan is tagged.

### Q20. What are the paper's words, and where does it go?

"Cohesion" already has many meanings in the field, and "tree" may suggest that the shape is being judged. To
settle: the name for the measure, the names for its two faults (working names: **mixed** and
**scattered**), and the venue, its deadline and its length.

*Leaning:* leave until the prototype shows what the measure sees.

**Answer:** the measure is **handler-data alignment**, a measure of handler decomposition; its two faults are **mixing**
and **spread** ("scattered" is dropped). Venue, deadline and length wait for the prototype (the author, 30 December 2026).

*Reason, in the author's terms:* the handler is the solution, and the problem requires working on particular data. So: does
the handler (the plugin point that extends the framework implementing the architecture) align with the data of the problem
it is solving?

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

*Where this stands (30 December 2026): discussed, **not decided**; to come back to.*

*In the author's terms:*

1. Parnas says steps are not a good decomposition, but an OfficeFloor step does not stop repository layers and the like being
   used in it. The step is merely the business process step.
2. If the information model changes, so does the application on top of it. This is why a database outlives its application.
3. Saying there must be only one place to change something might restrict the solution so that it does not match the problem.
   But responsibility should not be unduly spread if it is going to change frequently.
4. OfficeFloor is successful in dividing by business steps, with administration and governance providing the horizontal
   concerns.

*Claude's draft, not agreed:* handlers are business steps and may call layers that hide technical detail; spread is measured and
reported, not automatically a fault. The study measures how well handlers align with the problem's data and does not claim this
shows the best decomposition for future change. Change is explored only through the runs.

*Claude's points, not decided:* (a) Counting the handlers edited for requests that change the data model, in all styles, would test
the objection more directly; to be more than exploratory it must be in the plan before the confirmation runs are opened. (b)
Point 4 is a claim the study has not measured. Where administration or governance has methods the framework calls, check whether
they are trees under Q4 and Q13.

### Q22. How is each rival force told apart?

(Added 30 December 2026, from Q10.) To say trees follow the steps of the work rather than its data, each force needs a rule for
when two trees, or two uses of data, are alike by that force. The candidates: data, step (check, load, save), the
convention of the style, re-use, and size. Two forces can go together, so the rules must be able to separate them. To be taken
before the prototype, with options drawn from how [20] measured its own.

*Proposal (Claude, 31 December 2026), put to the author, not answered.* Take two uses of data in one chain (such as "read owner",
"update visit") and ask whether they sit in the same tree. Each force says when they should:

| Force | The two uses should share a tree when they |
|---|---|
| **Data** | touch the same table |
| **Step** | do the same action (create, read, update, delete) |
| **Endpoint** | serve the same endpoint. Added here: with one handler for an endpoint, the architecture itself forces this |
| **Re-use** | come in through the same shared method |

Size is not a rule for pairs: the shuffle keeps each tree's number of uses, so size cannot make a pattern by itself. Convention shows
as the same split of steps at endpoint after endpoint, and is reported as a description.

How to separate forces that go together:

- **A.** Score each force alone, as [20] did. Simple, but overlapping forces share the credit.
- **B.** Look only where two forces **disagree**: same table but different action, against same action but different table.
- **C.** Weigh all the forces at once in one statistical model. Handles every overlap, but is hard to picture and to check.

*Leaning:* B as the main reading, inside endpoints with more than one tree, with A beside it.

**Answer:**

### Q23. What is an entity where there may be no entity classes?

(Added 30 December 2026, from Q13.) The UI harness's `docs/PLAN.md` §2.3 says Run C is **Javalin with plain JDBC**: no
container, no annotations, each handler a function of the request. `docs/SUT_CONTRACT.md` says the Spring and OfficeFloor stacks
use Flyway and H2, without saying how they reach the database. All start from an empty database and design their own tables. (Only
these documents were read, no run.)

So Run C may have no entity classes, only SQL. This also breaks the condition under Q7 that all styles be compared on the same
kind of database access.

- **A.** An entity is a class, where there is one.
- **B.** An entity is a **database table** and a field is a **column**, in every style. The migrations list them all; entity classes and
  SQL are both traced to them.
- **C.** Leave Run C out of the measures by data.

*Leaning:* B. *Also to settle:* (1) in JDBC the project's own code copies columns into objects, which is loading done by hand: by
"loading is not use" (Q7) such copying should not count, by a rule on what the code does. (2) Deletes written out by hand count as direct in
JDBC and as indirect where they cascade, so spread of deletes is reported with and without the indirect ones.

**Answer:** B, an entity is a database table and a field is a column, in every style (the author, 30 December 2026). The two details
above were put with it and not objected to.
