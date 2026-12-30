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
15. *(author)* For Spring, build the application and follow the wiring from its running state.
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
