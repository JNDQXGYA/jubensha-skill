---
status: draft
owner: P1
---

## q4

### Generation Workflow

The workflow has eight stages. Each passes an explicit artefact to the next. The host receives the game only when consistency and input checks both pass.

```
0 Input parsing and validation
  | invalid --> request correction
  | dependency missing or stale --> pause
  v
1 Canonical facts construction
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
7 Mandatory consistency QA (K1-K17 and input constraints)
  | either fails --> repair by class --> recheck at 7
  | FIX after two rounds --> simplify once, regenerate, recheck both fully
  | unresolved --> report evidence and stop
  | both pass --> deliver game
```

### Validate and freeze

Stage 0 accepts input in any language, validates fields, applies defaults for omissions and resolves errors with the user. It passes Normalised Input and an Input Constraint Map to Stage 1 once the five Markdown interfaces are available and compatible. Stage 1 uses the full Schema to fill the CFT, including the timeline, clue releases and opening knowledge matrix. It designs observable ending triggers, their priority and fallback, the evidence needed for objectives and how the host identifies successful players.

Stage 1 checks that the facts support the required template content and records a verdict for each gate V1–V16. A failure sends the workflow back to the affected rows for one correction and revalidation. If the retry fails, the workflow reports the failed conditions. On success, it freezes the CFT and Facts Digest together.

### Allocate and draft

Stage 2 maps facts to documents and audiences, identifies the evidence the solution will need and records draft dependencies for repairs. Stages 2–7 receive the verbatim digest. During drafting, the model reads the relevant registry rows and the active template where applicable.

Stage 3 fills the booklet template once per player from that player's opening knowledge, secrets and objectives. Stage 4 fills the clue template and separates observation text from DM metadata. Stage 5 fills the host template, including the briefing, release schedule and settlement rules. Stage 6 writes the solution from obtainable evidence. A defective plan or draft gets one local correction per stage. Across Stages 2–6, a fact defect can send the flow back to Stage 1 once. After revalidation, Stage 2 is repeated and dependent drafts are regenerated.

The host records actual clue receipts and objective evidence during play. QA checks the recording instructions in advance.

### Review and deliver

Stage 7 reads the complete CFT, digest, Checklist and all drafts. Checklist section 6 requires four batches covering K1–K17, each check with its own PASS or FIX and supporting evidence. The Input Constraint Map records evidence from the game for each requirement and default. Both reviews share two repair rounds.

Class A repairs document errors and repeats failed and related checks. Class B corrects canonical facts, revalidates gates, refreshes the digest, regenerates dependent drafts and repeats all checks. Class C preserves verified lies and checks their exposure paths. Class D supplies missing facts, updates dependencies and repeats affected checks. Each round combines recheck scopes and verifies the map again. Persistent failures trigger one constrained simplification, regeneration and full review.

An unresolved failure produces the QA evidence and stops the run. When all checks pass, the host receives the validated English guide, booklets, clue cards and solution. The CFT, digest and QA evidence stay with the host's run records. Players receive their own materials and clues as they are released.
