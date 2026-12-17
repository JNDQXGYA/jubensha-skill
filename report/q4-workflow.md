---
status: draft
owner: P1
---

## q4

### Generation Workflow

The workflow has eight stages, from input validation through mandatory QA. Each stage hands off an explicit artefact. The fact table is frozen before any prose is drafted, and the game reaches the host only after the last consistency check passes.

```
0 Input parsing and validation
  | invalid --> request correction
  | dependency missing or stale --> pause
  v
1 Canonical facts construction (including endings and objectives)
  | V1-V16 fail --> revise affected rows and revalidate at 1
  | failure after retry --> report failed gates
  | all pass --> freeze facts and digest
  v
2 Generation planning and fact allocation
  |
  v
3 Character booklet generation
  |
  v
4 Clue card generation
  |
  v
5 Host guide generation
  |
  v
6 Final solution generation
  | stages 2-6: local defect --> retry the affected stage
  | stages 2-6: fact defect --> 1, then 2 and affected drafts
  | exhausted drafting retry --> report failure
  |
  v
7 Mandatory consistency QA (K1-K17)
  | FIX --> repair by class at affected stage --> required recheck at 7
  | FIX after two repair rounds --> simplify, regenerate and recheck all
  | unresolved FIX --> report evidence and stop
  | all pass --> output validated game
```

### Validate and freeze

Stage 0 accepts input in any language, validates fields, applies defaults for omissions and resolves errors with the user. It passes Normalised Input and an Input Constraint Map to Stage 1 once the five Markdown interfaces are available and compatible. Stage 1 uses the full Schema to fill the CFT, including the timeline, clue releases and opening knowledge matrix. It designs observable ending triggers, their priority and fallback, the evidence needed for objectives and how the host identifies successful players.

Stage 1 checks that the facts support the required template content and records a verdict for each gate V1–V16. A failure sends the workflow back to the affected rows for one correction and revalidation. If the retry fails, the workflow reports the failed conditions. On success, it freezes the CFT and Facts Digest together.

### Allocate and draft

Stage 2 maps facts to documents and audiences, identifies the evidence the solution will need and records draft dependencies for repairs. Stages 2–7 receive the verbatim digest. During drafting, the model reads the relevant registry rows and the active template where applicable.

Stage 3 fills the booklet template once per player from that player's opening knowledge, secrets and objectives. Stage 4 fills the clue template and separates observation text from DM metadata. Stage 5 fills the host template, including the briefing, release schedule and settlement rules. Stage 6 writes the solution from obtainable evidence. A defective plan or draft gets one local correction per stage. Across Stages 2–6, a fact defect can send the flow back to Stage 1 once. After revalidation, Stage 2 is repeated and dependent drafts are regenerated.

The schedule tells the host when to record clue receipt and what to record at an objective checkpoint. QA can check those instructions and possible outcomes against the CFT before the game is played.

### Review and deliver

Stage 7 reads the complete CFT, digest, Checklist and all drafts. It follows the Checklist's QA handoff, running K1–K17 across four batches and recording one PASS or FIX row per check with evidence in English. A correction to an existing canonical fact requires regeneration of its dependent documents and a full recheck. Other defects follow their specified scope, and registered deception is evaluated with its exposure path intact. After two repair rounds, any remaining failures trigger a bounded simplification and a final full review.

An unresolved failure produces the QA evidence and stops the run. When all checks pass, the host receives the validated English guide, booklets, clue cards and solution. The CFT, digest and QA evidence stay with the host's run records. Players receive their own materials and clues as they are released.
