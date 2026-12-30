# The literature study

**Status (30 December 2026): first pass done.** The findings come first; the leads they started from are
kept below, each marked read or not. "Read" means the abstract and the passages used here, in the paper's
own text, not every page. "Abstract only" and "not read" are marked as such, and neither may be cited for
more than that.

## Short answers

1. **Has anyone judged an architecture this way?** Not found. The parts exist: call graphs from each
   controller method to the entities it reads and writes [1, 2], and paired scores for mixing and
   scattering [4]. They were used to *choose where to cut* one program into services, not to compare how two
   architectures divide the same problem.
2. **How have others decided what belongs together?** Three ways: data used by the same functions [1];
   what changed together in the history [3]; and a division made by the application's own developers [4].
   No one was found using many separate solutions of the same problem.
3. **Nearest measure, and can it be used as it is?** The cohesion of [1], and the pair in [4]. Not as they
   are: [1] rewards small pieces, both work at the level of entities, classes or methods rather than fields,
   and neither says what the *problem* needs.
4. **Does it predict later cost beyond size?** Mixed, and the weakest point of the idea. Class cohesion by
   shared fields (LCOM) did not, once size was allowed for [6, 7]. Cohesion inside a function did add to
   size and the usual measures [9, abstract only]. Scattering added something in three projects, but size
   explained most in two of them [8].
5. **What has been said against such measures?** That size explains them [6, 7], though this is disputed
   [10]; that few were ever tested [5]; and that constructors and get/set methods distort them [5].
6. **Architectural styles, or agent-written code?** Agent-written code has been checked for low cohesion
   [11] and for keeping to a style [12]. Layers and slices have been compared for an agent's token cost, with
   no difference shown [13]. No comparison of how well styles group the problem's data was found.

**What would be new here,** as far as this search shows:

1. Comparing two architectures by how each divides the same problem's data.
2. Doing it at the level of fields.
3. Taking what belongs together from many separate solutions of the same problem.
   *(No longer used since Q10 was decided, 30 December 2026: no judge is needed. Whether comparing a decomposition with
   chance is new has not been searched for.)*

What would **not** be new: going from each controller to the data it uses, telling reads from writes,
clustering by shared use, or scoring mixing and scattering side by side. The paper has to credit these.

*Limits of this search:* one day, web search, mostly free copies. "Not found" is not "does not exist". The
three novelty claims need a proper database search (ACM, IEEE, Scopus) before they go in a paper.

## What was read

**[1] S. Santos and A. Rito Silva,** "Microservices Identification in Monolith Systems: Functionality Redesign
Complexity and Evaluation of Similarity Measures", *Journal of Web Engineering* 21(5), 2022, 1543-1582.
[doi:10.13052/jwe1540-9589.2158](https://doi.org/10.13052/jwe1540-9589.2158). Read.
- *Did:* for 121 Spring Boot applications using Spring Data JPA, took each controller method as a
  "functionality", followed its calls in the source, and listed the entities it reads and writes. Entities are
  close when the same functionalities use them.
- *Cohesion of a group:* the average share of the group's entities used by each functionality that touches it.
- *Found:* no way of measuring closeness was best. Coupling went with the cost of splitting; cohesion could
  not be shown to. Cohesion **rose with the number of groups** (coefficient 0.0243, though the model explains
  little: R² 0.123).
- *Means here:* the nearest work. By its formula a group of one entity always scores a perfect 1, so it is
  the small-pieces trap of Q9 in print. It supports Q7 (reads apart from writes). It only took
  applications using Spring Data repositories, because other database access was too hard to follow (Q5, Q13).

**[2] B. Andrade, S. Santos and A. Rito Silva,** "From Monolith to Microservices: Static and Dynamic Analysis
Comparison", 2022. [arXiv:2204.11844](https://arxiv.org/abs/2204.11844). Abstract and method read.
- *Found:* on two systems, neither reading the code nor recording it running gave better divisions, and
  recording took more effort.
- *Means here:* supports Q13 B, with recording used as the check.

**[3] J. Lourenço and A. Rito Silva,** "Monolith Development History for Microservices Identification: a
Comparative Analysis", 2022. [arXiv:2212.11656](https://arxiv.org/abs/2212.11656). Introduction and results read.
- *Found:* on 28 codebases, data access did better than change history on complexity and coupling, and worse
  on cohesion. The best divisions mostly combined both.
- *Means here:* use and change are different judges and do not simply agree. Keeping change apart, for Q12,
  is a real test and not a repeat of Q10.

**[4] Y. Wang, S. Bornais and J. Rubin,** "Microservice Decomposition Techniques: An Independent Tool
Comparison", ASE 2024. [doi:10.1145/3691620.3695504](https://doi.org/10.1145/3691620.3695504). Method and
parts of the results read.
- *Did:* compared eight tools on four applications, **one of them Spring PetClinic**, against a division made
  by developers.
- *Two measures as a pair:* Business Context Purity (does a piece serve few use cases?) and Domain
  Independence (is a use case handled by few pieces?). Both use entropy.
- *PetClinic's own answer:* its team's microservices version has three business services: customers with
  pets, vets, and visits. Owners and pets were merged as "highly overlapping".
- *Means here:* the pair is Q9 B, **mixed** and **scattered**, already published for use cases. And petclinic
  has an outside judge for Q10 that neither we nor the agents made, though a coarse one (whole entities).

**[5] L. Briand, J. Daly and J. Wüst,** "A Unified Framework for Cohesion Measurement in Object-Oriented Systems",
*Empirical Software Engineering* 3, 1998, 65-117.
[doi:10.1023/A:1009783721306](https://doi.org/10.1023/A:1009783721306). Parts read.
- *Found:* few cohesion measures were tested against anything outside the code. Constructors touch nearly
  every field and so raise cohesion falsely; get/set methods hide the use of fields.
- *Means here:* the "touches everything" trap of Q8 is long known, and leaving such code out by rule is the
  accepted remedy (Bieman and Kang leave out constructors).

**[6] K. El Emam, S. Benlarbi and N. Goel,** "The Confounding Effect of Class Size on the Validity of
Object-Oriented Metrics", NRC report ERB-1062, 1999
([copy](https://www.ehealthinformation.ca/web/default/files/wp-files/1062.pdf)); later in *IEEE TSE* 27(7), 2001.
The report was read. **[7]** The same authors with S. Rai, "A Validation of Object-oriented Metrics", ERB-1063, 1999
([copy](https://www.ehealthinformation.ca/web/default/files/wp-files/10631.pdf)). Parts read.
- *Found:* on a C++ telecommunications system, no measure studied in [6], LCOM included, went with faults once
  size was allowed for. In [7], four of 24 did, and the two useful ones measured coupling.
- *Means here:* Q12's "better than size alone" is the bar to clear, and the nearest older measure failed it.

**[8] M. Eaddy and others,** "Do Crosscutting Concerns Cause Defects?", *IEEE TSE* 34(4), 2008, 497-515.
[doi:10.1109/TSE.2008.36](https://doi.org/10.1109/TSE.2008.36). Results on size read.
- *Found:* in three Java projects the more a concern was scattered, the more defects it had. Size alone
  explained 73% of the variation in one, and most in another; in the third, size was not needed. The authors
  do not claim cause is proved.
- *Means here:* the best support for counting **scattered** as a fault (Q9), and a model for testing size (Q12).

**[9] Y. Yang and others,** "Are Slice-Based Cohesion Metrics Actually Useful in Effort-Aware Post-Release
Fault-Proneness Prediction?", *IEEE TSE* 41(4), 2015, 331-357.
[doi:10.1109/TSE.2014.2370048](https://doi.org/10.1109/TSE.2014.2370048). **Abstract only.**
- *Found:* cohesion inside a function, by the data its outputs depend on, was no better than the usual
  measures alone, but improved prediction when added to them.
- *Means here:* the most hopeful result for Q12. Read in full before relying on it.

**[10] A. Tahir and others,** "Revisiting the Size Effect in Software Fault Prediction Models", ESEM 2018.
[doi:10.1145/3239235.3239243](https://doi.org/10.1145/3239235.3239243). Abstract read.
- *Found:* on seventeen systems, no strong evidence that size explains away the link between such measures
  and faults. The answer differed by system.
- *Means here:* the size objection is disputed, but a reviewer will still raise it.

**[11] Y. C. Zhu, N. Tsantalis and P. Rigby,** "AI-Generated Smells", 2026.
[arXiv:2605.02741](https://arxiv.org/abs/2605.02741). Parts read.
- *Found:* agents (MetaGPT) split code into files without the related behaviour ending up together, which they
  call a "modular mirage". The amount of code went almost exactly with architectural smells (ρ = 0.94).
  More detailed requirements made no difference. They ask for new measures of cohesion.
- *Means here:* supports the need for the study (Q1 C), warns about size again, and bears on Q17: more
  detail did not help there.

**[12] T. Slater,** "Quantitative Analysis of Technical Debt and Pattern Violation in Large Language Model
Architectures", 2025. [arXiv:2512.04273](https://arxiv.org/abs/2512.04273). Abstract read. A small pilot: three models
asked for a hexagonal design; one never broke its rules, another did 80% of the time. It checks obedience to
a style, not whether the style groups data well.

**[13] clickbytes/llm-architectures,** a preregistered experiment, version 0.1.0, 2026.
[Repository](https://github.com/clickbytes/llm-architectures). Its README read; not peer reviewed. The same C#
service in layers and in slices: no difference shown in the tokens an agent used. The nearest found in
*design* (one problem, two architectures, an agent), but it measures cost, not grouping.

**[14] D. Parnas,** "On the Criteria To Be Used in Decomposing Systems into Modules", *CACM* 15(12), 1972, 1053-1058.
Conclusion read. Says it is "almost always incorrect" to divide a system by the steps of its
flowchart, and to divide instead by decisions likely to change. *Means here:* **a serious objection to
answer.** OfficeFloor's pieces are steps in a flow, so a reader will quote this against it. It also backs
change as the test (Q12).

**[15] J. Bieman and L. Ott,** "Measuring Functional Cohesion", *IEEE TSE* 20(8), 1994, 644-657. Introduction read.
Measures how far the outputs of one procedure rest on the same data. The nearest older idea to finding
separate jobs inside one tree (`IDEA.md`, 12), but within a single procedure.

**[16] A. Antoniadis and others,** "Static Analysis of Java Enterprise Applications", PLDI 2020 (JackEE).
[doi:10.1145/3385412.3386026](https://doi.org/10.1145/3385412.3386026). **[17] M. Chen and others,** "Jasmine: A Static
Analysis Framework for Spring Core Technologies", ASE 2022.
[doi:10.1145/3551349.3556910](https://doi.org/10.1145/3551349.3556910). Abstracts read.
- *Found:* ordinary call-graph tools miss much of an application built on a framework; both add the
  framework's links and find far more.
- *Means here:* supports Q13 B and shows why Q14 is needed. Existing tools to try before writing one.

**[18] N. Ajienka and A. Capiluppi,** on logical and structural coupling, *Journal of Systems and Software*, 2017
([copy](https://bura.brunel.ac.uk/bitstream/2438/20225/1/FullText.pdf)). Abstract read. In 79 projects, classes
linked in code usually also changed together, but not all that changed together were linked. *Means here:*
change carries information the code does not show, so it can serve as a separate test.

**[19] M. Eaddy, A. Aho and G. C. Murphy,** "Identifying, Assigning, and Quantifying Crosscutting Concerns", ACoM 2007.
[doi:10.1109/ACOM.2007.4](https://doi.org/10.1109/ACOM.2007.4)
([copy](http://www.cs.columbia.edu/~eaddy/publications/Identifying,%20Assigning,%20and%20Quantifying%20Crosscutting%20Concerns.pdf)).
Section on measures and results read.
- *Did:* restates Wong's two measures. **Dedication:** how much of a component's lines belong to a concern.
  **Concentration:** how much of a concern's lines are in one component. Turns each into a score from 0 to 1:
  degree of focus and degree of scattering. Tried on one C# program of 13,534 lines.
- *Means here:* with an endpoint as the concern, dedication **is** the percentage of a file its tree uses
  (`IDEA.md`, 21). That percentage is not new and must be credited to Wong. What was not seen there: splitting the
  unused part by whether it shares data, setting common entities apart as a base, and comparing architectures.

### On decomposition following cohesion, or another force (searched for Q10, 30 December 2026)

**[20] F. Beck and S. Diehl,** "On the Congruence of Modularity and Code Coupling", ESEC/FSE 2011, 354-364.
[doi:10.1145/2025113.2025162](https://doi.org/10.1145/2025113.2025162)
([copy](https://www.st.uni-trier.de/diehl/pubs/esecfse11.pdf)). Method, main results and conclusion read.
- *Did:* asked which principles the packages of 16 open-source projects really follow. Took several kinds of tie between
  classes (dependencies, inheritance, using similar things, changing together, owner, copied code, similar words), and
  measured how far each agrees with the packages, against a baseline of no relation at all.
- *Found:* no single principle dominates. Sharing a parent class within the project agreed best. Dependencies, changing
  together and exact copies agreed well; similar words less; who owns the code barely more than the baseline.
- *Means here:* **the nearest work to Q10's question, and a design to follow:** several candidate forces, one yardstick, one
  baseline. It studied packages, not handler trees, and not the data used.

**[21] M. Paixão,** PhD thesis, University College London, 2018, "Software Restructuring: Understanding Longitudinal Architectural Changes and
Refactoring" ([copy](https://discovery.ucl.ac.uk/10060511/1/thesis_final_matheus_paixao.pdf)). Section on the comparison with
chance read. A search result says it is also in *IEEE Transactions on Evolutionary Computation*, 2018; not checked.
- *Did:* compared developers' packages with a million random ones for each of 233 releases of 10 systems.
- *Found:* not one of the 233 million was as cohesive as the developers' own. The author calls this only a "weak sanity
  check", and says it does not show that developers care about cohesion: they may follow something else that goes with it.
  Then tried a harder test, moving one class at a time: the developers beat at least 96.7% of those near neighbours on
  cohesion.
- *Means here:* **plain chance is too easy to beat.** All three styles would probably pass, and the test would tell them
  apart poorly. The near-neighbour test is the stronger one.

**[22] F. Brito e Abreu and M. Goulão,** "Coupling and Cohesion as Modularization Drivers: Are We Being Over-Persuaded?", CSMR 2001.
[doi:10.1109/CSMR.2001.914968](https://doi.org/10.1109/CSMR.2001.914968). **Abstract only.** From a large mixed sample:
coupling and cohesion "do not seem to be the dominant driving forces". *Means here:* the question, force language included,
was asked in 2001. [21] points the other way, so it is not settled.

**[23] I. Candela and others,** "Using Cohesion and Coupling for Software Remodularization: Is It Enough?", *ACM TOSEM* 25(3), 2016.
[doi:10.1145/2928268](https://doi.org/10.1145/2928268). **Abstract only; it does not give the answer.** Packages of 100 open-source
systems, and a survey of 29 developers on what drives their decisions.

**[24] S. Sarkar, G. Maskeri Rama and A. Kak,** "API-Based and Information-Theoretic Metrics for Measuring the Quality of Software
Modularization", *IEEE TSE* 33(1), 2007, 14-32. [doi:10.1109/TSE.2007.256942](https://doi.org/10.1109/TSE.2007.256942). **Abstract
only.** Checked its measures by comparing developers' modules with the same functions dealt to modules at random.

**[25] P. Tarr and others,** "N Degrees of Separation: Multi-Dimensional Separation of Concerns", ICSE 1999, 107-119
([copy](https://www.cs.ubc.ca/~gregor/teaching/papers/p107-tarr.pdf)). Introduction only. Names the "tyranny of the dominant
decomposition". *Means here:* a name for what it is to divide by one force at the cost of the rest.

**[26] N. Gotelli,** "Null Model Analysis of Species Co-Occurrence Patterns", *Ecology* 81(9), 2000, 2606-2621
([copy](https://www.uvm.edu/~ngotelli/manuscriptpdfs/Ecology81p2606.pdf)). **[27] W. Ulrich and N. Gotelli,** "Pattern Detection in Null
Model Analysis", *Oikos* 122, 2013, 2-18.
[doi:10.1111/j.1600-0706.2012.20325.x](https://doi.org/10.1111/j.1600-0706.2012.20325.x). Abstracts and parts read.
- *Did:* ecologists have the same problem: which species live on which islands, and is the pattern more than chance? Their
  table of species by island is our table of entities by tree.
- *Found:* how the shuffle is done decides the answer. Keeping fixed how common each species is gave no false
  alarms. One table can look both separated and grouped, so they advise several measures, and looking at pairs.
- *Means here:* fifty years of argument to borrow from. Keep how common each entity use is, and report by pairs as well as
  by one figure.

**[28] L. Šubelj and M. Bajec,** "Community Structure of Complex Software Systems", 2011.
[arXiv:1105.4276](https://arxiv.org/abs/1105.4276). Parts read. In networks of class dependencies from Java and some libraries, the
natural groups were much more separate than the packages, which did not match them. Measured against random graphs.

**What this does to the claims of being new:** asking whether decomposition follows cohesion or another force is **not new**, nor is
comparing with chance; both have been done for packages. Not found: doing it for the trees under handlers, with the
**data** they use, across architectures solving the same problems, or on agents' code.

## Still to read

1. [9] in full, and Bieman and Kang on class cohesion.
2. Stevens, Myers and Constantine, seen only as quoted in [5].
3. Prechelt's Plat_Forms (teams building one system on different platforms): the nearest older *design*. The
   download failed.
4. Pantiuchina, Lanza and Bavota, ICSME 2018, on whether cohesion measures match what developers call an
   improvement. The download failed.
5. Navathe and others on grouping database columns by the transactions that use them. **The likeliest prior
   work at the level of fields,** so it matters to novelty claim 2. The download failed.
6. Jackson, Bunch, MoJo and Evans: not looked at beyond search results.
7. W. E. Wong, S. S. Gokhale and J. R. Horgan, "Quantifying the Closeness between Program Components and Features",
   *Journal of Systems and Software* 54(2), 2000, 87-98.
   [doi:10.1016/S0164-1212(00)00029-7](https://doi.org/10.1016/S0164-1212(00)00029-7). **Not read: no free copy was
   found.** Known only through [19].

## What it must answer

1. Has anyone judged an architecture by whether its call trees group the problem's data cohesively?
2. How have others decided which data belongs together, without reading it from the code being judged?
3. Which existing measure is nearest, and could it be used as it is?
4. Has cohesion measured by data been shown to predict later cost (changes, faults), beyond size?
5. What has been said against such measures?
6. Has anyone compared architectural styles, or agent-written code, this way?

## The leads it started from

Written from memory before the search. What became of each is in the last column.

| Area | Lead | Why it may matter | Now |
|---|---|---|---|
| Splitting monoliths into microservices | Rito Silva and colleagues: grouping the domain entities each controller accesses | **Looks nearest.** Starts from controllers and the entities they reach | Read: [1] to [4] |
| Slice-based cohesion | Weiser (slicing); Bieman and Ott | Cohesion from the data each output of a piece of code depends on | [15] read in part; [9] abstract only; Weiser not read |
| Class cohesion | LCOM (Chidamber and Kemerer), TCC (Bieman and Kang), and their critics | The usual measures, by shared fields; weak on classes with one method | [5], [6], [7]; Bieman and Kang only through [5] |
| Cohesion as an idea | Stevens, Myers and Constantine, structured design | Where the word comes from: kinds of cohesion | Not read |
| Dividing by what changes | Parnas, on decomposing systems into modules | A rival answer to "what belongs together": what changes together | [14] |
| Structure follows data | Jackson, structured programming | The program's shape taken from the data's | Not read |
| Scattered and tangled concerns | Eaddy and colleagues; aspect-oriented programming | The two faults: one concern spread out, several mixed | [8] |
| Changing together | Work on co-change and logical coupling in histories | A yardstick independent of the code's structure | [3], [18] |
| Clustering software | Bunch (Mancoridis, Mitchell); comparing two groupings (MoJo) | Scoring how well one grouping matches another | Not read; MoJo's successor is used in [4] |
| Domain boundaries | Evans, aggregates in domain-driven design | Data that must stay consistent together | Not read |
| Call graphs for Spring | Static analysis of framework and injected code | How to build Spring's trees reliably | [16], [17] |

## Neighbouring studies on this machine

Their READMEs were skimmed on 30 December 2026. All concern size, complexity or the data passed between
methods; none asks whether the data in a piece belongs together for the problem. The nearest is
`sinew-identification-study` (closed), on data that rides on the calls. Their papers were not read.
`injected-coupling-measurement-study`, `sinew-identification-study`, `long-method-slim-study`,
`complexity-concentration-study`, `concentration-divergence-study`.

## How to record it

For each source read: the full reference and link, what it measured, on what, what it found, and what it
means for a question in `QUESTIONS.md`. Say when only the abstract could be read.
End with a short answer to each of the six questions above and a statement of what would be new here. If
nothing would be, say so before any code is written.
