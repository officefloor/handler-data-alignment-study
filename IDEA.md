# The idea so far

Captured on 30 December 2026 from a discussion in placement-choice-study. These are thoughts, not
findings. Points marked *(author)* are the author's; those marked *(Claude)* were added in the
discussion and have not been agreed unless `QUESTIONS.md` says so.

## 1. Architectures as trees

1. *(author)* A call-and-return architecture makes a tree of method calls, starting at the endpoint's
   hook: the one handler method the framework calls.
2. *(author)* The trees are not isolated. They cross where logic is re-used. Some of what is shared is
   shallow (entity objects, utility functions), but re-using a method can bring in the full tree
   beneath it.
3. *(author)* With one handler method per endpoint, one tree holds all the logic to service the
   request, with little option for splitting it up.
4. *(author)* OfficeFloor's function injection gives many hook methods, so the tree can be broken into
   smaller, possibly more cohesive trees. Re-using a function does not bring in all its dependencies:
   new flows can be configured, because of the indirection.
5. *(author)* This may not be easy for an AI to navigate, as it is mostly trained on call-and-return.
6. *(Claude)* Call-and-return can always split a tree into more methods and classes. What it cannot do
   is cut it: the caller still names what it calls, waits for it, and takes everything beneath it.
7. *(Claude)* A re-used OfficeFloor function still needs its inputs (`@Val`) published by an earlier
   step, so some of the dependency moves into the data.

## 2. Cohesion of the trees

8. *(author)* Build the tree for each handler and see all the data it uses. Then look for overlaps in
   data and fields (possibly through the entities) to see whether the decomposition is cohesive.
9. *(author)* Nothing on the shape of the tree. The question is only whether the tree works on a
   cohesive decomposition of the problem's data. If the data does not go together for the problem, it
   should be separated.
10. *(Claude)* Overlapping data is not a fault by itself: two endpoints about owners should both use
    owner data. The fault is where the code and the data disagree:

    | | Share code | Do not share code |
    |---|---|---|
    | **Share data** | Cohesive re-use | Possible duplicate rule, worst when both write the field |
    | **Do not share data** | Unrelated trees stapled together | Properly separate |

11. *(Claude)* An example of the bottom left: in the petclinic Spring application, `ClinicServiceImpl`
    holds six repositories, and most of its methods pass straight through to one of them. Trees for
    pets, vets and visits all run through one class while those methods have little data in common.
12. *(Claude)* The same table can be made inside one tree. Methods that fall into groups sharing almost
    no fields suggest one handler doing several separate jobs.
13. *(Claude)* It may show problems before they are large: groups drifting apart inside a tree, or more
    trees writing the same field from separate code. This has to be shown, not assumed.

## 3. Building the trees

14. *(author)* OfficeFloor gives its tree reliably through the YAML.
15. *(author)* For Spring, build the application and follow the wiring from its running state. *(Replaced on 30 December
    2026: nothing is run; `QUESTIONS.md`, Q13.)*
16. *(Claude)* The running state says which objects are wired together, not which methods call which.
    By wiring alone, every endpoint that uses `ClinicServiceImpl` would seem to reach all six
    repositories. So: the framework's links from the YAML (OfficeFloor) and the running application
    (Spring), and the links inside the code from the compiled bytecode, with one tool for both forms.
17. *(Claude)* Known traps:
    - mappers and responses read nearly every field, so everything seems to overlap
    - common fields such as `id` link everything
    - entities link to each other (`Owner`, `Pet`, `Visit`): count the fields the code touches, not all
      that is loaded
    - OfficeFloor's hand-offs between steps (`Out<T>` to `@Val`, return value to `@Parameter`) must be
      followed, or its trees look more separate than they are
    - Spring Data repositories have no written implementation; fields named only in query text need
      reading separately
    - both forms must run the same persistence profile (JDBC, JPA or Spring Data)
    - sharing a class and sharing a method are different levels, and stapling shows only at the class
    - each checkpoint must build, and Spring's must start

## 4. The two problems that decide whether this works

18. *(Claude)* **Small pieces look cohesive for free.** A function touching one field is perfectly
    cohesive. A measure that only rewards togetherness inside a piece favours the form with smaller
    pieces automatically. Splitting related data apart has to count as a fault too.
19. *(Claude)* **Something other than the code must say what belongs together,** or the argument is
    circular. The agent runs may give this: many chains solve the same problems separately, in both
    forms. Data that most solutions use together probably belongs to the problem; a grouping seen in
    only one form probably comes from the architecture.

## 5. What the tree drags along, and tiers of entities

Added on 30 December 2026.

20. *(author)* A tree passes through files and classes without using all of each. The rest is unrelated methods
    and fields. This is where gravity and births from placement-choice-study come in, in a different way.
21. *(author)* Take every file in the tree and find what percentage of it the call chain uses. Constructors
    possibly left out, unless they are part of the tree.
22. *(author)* Some entities, such as the user, are used consistently. They form a **base set**. Above it is the
    tier of entities specific to the handler's problem, and that is where cohesion starts isolating data.
23. *(author)* Many endpoints may use only one or two entities, so the more complex endpoints, needing several,
    are where to compare.
24. *(Claude)* Unused is not the same as unrelated. A class that finds and saves owners is half unused by each of
    the two endpoints, yet belongs together. So the unused part splits in two: code on the **same** data as the
    tree (kin), and code on **other** data (strangers). Only strangers are clearly a fault.
25. *(Claude)* The percentage used rewards small files by itself: one method to a file is always 100% used. It
    needs its partner, how many files the tree must visit (`QUESTIONS.md`, Q9).
26. *(Claude)* The base set and the complex endpoints must be picked from the problem, or by one rule over all
    styles together. Picked from each style's own code, a style that mixes would be excused, its extra entities
    being called base or complexity.
27. *(Claude)* The link to placement: placement-choice-study asks where new code goes; this asks what each
    endpoint then has to live with. Whether strangers in a file now draw more code later is a question
    joining the two.
28. *(author, answering 24)* Spring's architecture groups the methods on an entity by service. That is cohesive on the
    **data** but not on the **function** done to it. OfficeFloor puts them in different methods, classes and files.
29. *(author, answering 25)* If OfficeFloor's files are small, that is a win; but if many entities still show up across
    many trees, it has won nothing on cohesion. What should be seen is **isolation**: entities kept to the handler
    trees that solve the part of the problem using them.
30. *(author, answering 26)* The data of relevance are the entities the repositories return from the database, and what
    is persisted once the function completes. Being loaded is not enough: an entity counts only if the code uses it.
31. *(Claude)* So a tree's extra code comes in two kinds, reported apart: **same data, other function** (28), and **other
    data**. Whether the first is a fault is disputed: many designs put everything done to one entity together on
    purpose. Shown apart, the reader can judge.
32. *(Claude)* How many trees use an entity is partly set by the problem: every owner endpoint needs owners. So
    isolation has to count entities **beyond** what the problem needs (`QUESTIONS.md`, Q11 B).
33. *(Claude)* For 30, look for what reads from and writes to the database, not for classes called "repository".
    In the final code of eight petclinic chains (four of each style), all database access found was in repository
    files, 36 in every chain. That layer came with the starting application, so petclinic cannot show a style shaping it.
    In the UI runs it may not hold: placement-choice-study's `PLAN.md` §11, row 32, says four OfficeFloor chains
    ended with no repository class. (A scratch look, not a result.)

## 6. Handlers are what the architecture provides

Added on 30 December 2026.

34. *(author)* The handlers are given by the architecture: one for an endpoint without injection, one and its filters and
    the like in Spring, several in OfficeFloor. So the question is architectural: what does each architecture provide
    for creating cohesive trees of logic?
35. *(Claude)* That gives two things to report apart: how many handlers an architecture **offers** where the logic
    could be separated, and how well the agent **used** them (Q1 C). A Spring filter runs for many endpoints and suits
    logic they share, such as access checks; an OfficeFloor function can be placed at any step of one endpoint.

## 7. Does decomposition follow the data, or another force?

Added on 30 December 2026.

36. *(author)* We do not overly need to know which entities belong together. We look for decomposition that looks cohesive:
    does it go well with the data, or is there another force we need to reckon with in decomposition? This sets aside 19.
37. *(Claude)* The danger in 19 remains in a smaller form: "looks cohesive" needs a comparison. Chance can be that, in place
    of a judge (`QUESTIONS.md`, Q10).
38. *(Claude)* Parnas (`QUESTIONS.md`, Q21) becomes a finding to look for rather than an objection: trees that follow the steps
    of the work rather than its data would be such a force.
