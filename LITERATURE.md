# The literature study (to do first)

**Status: not started.** The leads below are from memory and have **not been checked**: names, dates and
claims may be wrong. Nothing here may be cited until its source has been found and read.

## What it must answer

1. Has anyone judged an architecture by whether its call trees group the problem's data cohesively?
2. How have others decided which data belongs together, without reading it from the code being judged?
3. Which existing measure is nearest, and could it be used as it is?
4. Has cohesion measured by data been shown to predict later cost (changes, faults), beyond size?
5. What has been said against such measures?
6. Has anyone compared architectural styles, or agent-written code, this way?

## Leads to check

| Area | Lead | Why it may matter |
|---|---|---|
| Splitting monoliths into microservices | Rito Silva and colleagues: grouping the domain entities each controller accesses | **Looks nearest.** Starts from controllers and the entities they reach |
| Slice-based cohesion | Weiser (slicing); Bieman and Ott | Cohesion from the data each output of a piece of code depends on |
| Class cohesion | LCOM (Chidamber and Kemerer), TCC (Bieman and Kang), and their critics | The usual measures, by shared fields; weak on classes with one method |
| Cohesion as an idea | Stevens, Myers and Constantine, structured design | Where the word comes from: kinds of cohesion |
| Dividing by what changes | Parnas, on decomposing systems into modules | A rival answer to "what belongs together": what changes together |
| Structure follows data | Jackson, structured programming | The program's shape taken from the data's |
| Scattered and tangled concerns | Eaddy and colleagues; aspect-oriented programming | The two faults: one concern spread out, several mixed |
| Changing together | Work on co-change and logical coupling in histories | A yardstick independent of the code's structure |
| Clustering software | Bunch (Mancoridis, Mitchell); comparing two groupings (MoJo) | Scoring how well one grouping matches another |
| Domain boundaries | Evans, aggregates in domain-driven design | Data that must stay consistent together |
| Call graphs for Spring | Static analysis of framework and injected code | How to build Spring's trees reliably |

## Neighbouring studies on this machine

Not read for this yet. Check whether any already covers part of it, by name the likeliest first:
`injected-coupling-measurement-study`, `sinew-identification-study`, `long-method-slim-study`,
`complexity-concentration-study`, `concentration-divergence-study`.

## How to record it

For each source read: the full reference and link, what it measured, on what, what it found, and what it
means for a question in `QUESTIONS.md`. Say when only the abstract could be read.
End with a short answer to each of the six questions above and a statement of what would be new here. If
nothing would be, say so before any code is written.
