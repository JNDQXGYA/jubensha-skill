# Group Report — Designing an LLM Skill for Generating a Jubensha-Style Role-Playing Game

## Q1. Design Philosophy


The Skill turns a structured request into a game that four to six people can play with a host. It aims to give each player a reason to act, enough evidence to investigate, and a personal outcome they can understand.  A host should be able to run the game from its materials, and a different valid input should lead to a different case.

### One source of facts

The Canonical Facts Table (CFT) is built before the narrative. It fixes what happened, who could have observed it and what evidence survives. These decisions affect several documents at once. A change to the incident time, for example, can invalidate an alibi, a clue timestamp and the solution's explanation. A shared table with stable identifiers gives the model a place to resolve those dependencies before drafting. 

The Skill controls the order of work. The schema defines the facts and validation gates, the checklist defines the final comparisons and repairs, and the templates define how information is presented to the host and players. A compatibility check catches missing rules or fields before generation starts. This division lets each document serve its audience while drawing from the same source, and leaves one place to update a shared rule when a review identifies a design defect.

### Fair investigation and meaningful choices

The knowledge matrix makes partial information deliberate. A booklet gives its holder an opening perspective, including confirmed knowledge, gaps and possibilities for inference. Later observations and disclosures can expand that perspective. This timing matters because merely offering a search opportunity can create a productive choice, while treating every available clue as already known removes that choice. The host retains the complete picture and distributes material as play permits.

Solvability is a design constraint from the first draft of the facts. An essential conclusion needs evidence the players can obtain and an alternative route if a key clue is missed. Unreliable testimony and misleading clues can create disagreement because there is evidence players can use to resolve it. The solution must explain that reasoning in terms of the evidence available during play.

The ending tree and personal objectives are fixed before any booklet is written. That order lets every player receive a playable objective with an observable test and lets the host record the decisions that can affect settlement. Branches can change the consequences of a discovery while preserving the evidence and history the players have been investigating. The host can select the ending, assess objectives and determine who succeeded from the play record.

### Portability and unseen inputs

Each drafting stage receives the verbatim Facts Digest, the relevant registry records and any template it needs. This limits how much context a general-purpose instruction model of approximately 70B parameters or fewer must reconcile at once. Final QA compares the drafts with the full CFT. A separate input check requires evidence for each constraint because even a consistent game can violate a user exclusion. 

The Skill accepts input in any language and uses English for the game and its QA evidence.  For an unseen input, the Skill builds a fresh CFT from the supplied setting and constraints. The three theme items stay fixed, while the case, people and routes to evidence are designed afresh.

## Q2. What Makes It Fun?


Suppose a player can clear a suspect by revealing a private conversation. The same disclosure could cost an ally their personal objective. Should the player speak now, ask the ally for an explanation or wait for independent evidence? The Skill creates opportunities for decisions like this by controlling who holds evidence, when it becomes available and what each player stands to lose.

### Asymmetric information gives players a reason to talk

Stage 1 designs an evidence route that requires an exchange between players. Stage 3 uses the opening knowledge matrix to separate `known[]`, `unknown[]` and `knowable_by_inference[]` in each booklet.  The booklet template requires a concrete `reasons_to_interact[]` entry for every other character. Even a player with a small piece of evidence has someone to approach and a reason to start the conversation.

### Conflicting objectives make disclosure a choice

Stage 1 sets each objective's `success_criteria` and `judged_at` checkpoint before the story is written. The `conflicts_with` field links competing objectives. Two players can agree about what happened yet disagree over whether to make it public. Stage 5 gives the host rules for judging each objective separately. A player who has solved the mystery may still need to negotiate with someone who wants a different ending.

### Staged revelations change the discussion

Stage 4 assigns each clue an `available_at_stage` and an `accessible_to` entry. Stage 5 tells the host when to release it and how to record who actually received it. A player can therefore hear an account, commit to a theory and later confront the witness with new evidence. Essential clues have a fallback route so a missed opportunity need not end the investigation.

### Red herrings invite competing explanations

Stage 4 gives players only the observation in `card_text`. The host keeps the reliability label and the explanation of how a red herring fits the true timeline (`herring_compatibility`). Stage 7 checks that explanation under K11. Two players can defend different readings of the same observation without the card announcing which reading is wrong.

### Accusation and defence put claims to the test

Stage 3 distinguishes hearing a claim from knowing it is true. A player can challenge a second-hand account by asking who actually witnessed the event. The speaker can defend what they saw while conceding what they inferred. For every deliberate lie, K10 requires an accessible way to expose it before the host settles the outcome.

### Revising a theory rewards attention

A recorded time might initially look like proof of arrival. A second record could reveal that the time marks departure. Stage 4 requires `cross_check_with` for incomplete or misleading clues. Stage 6 explains how obtainable evidence resolves the mistake. Players get the satisfaction of correcting their own theory by returning to a detail they already had.

## Q3. Game Concept and Theme Design

> **Selected Theme Set: 9 — Running Track / Star Chart / Forgiveness**

### Proposed title

**Lane Eight**. Lane eight is the outermost lane: given to the runner nobody expects to win.

### Setting

A provincial boarding high school, in the seven days before the sports meet. The 1998 cinder track is torn up the morning after the meet; the rooftop observatory, run for eleven years by a six-member astronomy club, closes in the same works.

### Genre

Campus mystery with an emotional core: a fair-play reconstruction puzzle about who may forgive whom.

### Central premise

One year ago, the night before the meet, the school's fastest sprinterwas found at the far end of the track with a shattered knee. The official record says she slipped on wet cinders, alone. She left before term ended and never returned.

This year, packing the observatory, the club's outgoing president finds a star chart drafted on a scale plan of the running track. In its margin sit observations dated to the night of the incident, recording something the official account says could not have been there. The five players were closest to that night and furthest from ever being asked.

### Tone

Restrained and elegiac: the last week of a school year, dusty and over-lit. No gore, no comic relief.

### Intended player experience

Act one, players think they are reconstructing an accident; act two, that they are adjudicating a decision; act three, that the decision was made by someone in the room — and that they would probably have made it too.

### The intended role of each theme item

**Running Track — timeline anchor and mechanism.** Its eight-lane grid is the coordinate system for chart, testimony and log; the cinder holds physical traces for exactly one year, because it is about to be destroyed; the demolition date is the hard clock.

**Star Chart — objective record and clue carrier.** Club procedure logs azimuth and altitude at fixed times: a clock nobody can lie about. Drawn on the track plan, its coordinates resolve to positions on the ground; open to anyone, it fixes the cast's **knowledge boundary**. Two entries are wrong through carelessness — **unreliable testimony**, not lies.

**Forgiveness — motive and branching logic.** The record was never challenged not from fear of punishment but because someone believed they had the standing to let it rest, and used it on another's behalf. Every **personal objective** sits on one axis: forgive, withhold, or grant unasked; the **ending tree** branches on which prevails.

### Theme-to-structure mapping

| Theme item | Structural role |
|---|---|
| **Running Track** | Timeline anchor and mechanism — plot, timeline, clue system, solution |
| **Star Chart** | Objective record and clue carrier — clue system, timeline, knowledge, solution |
| **Forgiveness** | Motive and branching logic — motive, relationships, objectives, endings |

All three are structural; two are required.

### What makes this game distinctive

Two theme items are fused into one clue object: a star chart drawn on a scale plan of the running track, kept by people taught that forgiveness means letting a matter rest. The track supplies the geometry, the chart the record, forgiveness the reason it was never read. The final question is not *who* but *who had the standing to decide*.

## Q4. Generation Workflow


The workflow has eight stages. Each passes an explicit artefact to the next. The host receives the game only when consistency and input checks both pass.

```
0 Validate input and dependencies
  | invalid --> correct or pause
  v
1 Build CFT
  | V1-V16 fail --> retry once, then stop on failure
  v
2 Allocate frozen facts
  v
3 Character booklets
  v
4 Clue cards
  v
5 Host guide
  v
6 Final solution
  | 2-6 errors --> local retry or 1->2
  | exhausted --> stop
  v
7 K1-K17 and input constraints
  | FIX --> repair and recheck (max twice)
  | still FIX --> simplify once, regenerate, recheck all
  | unresolved --> report evidence and stop
  + both pass --> deliver game
```

### Validate and freeze

Stage 0 accepts input in any language, validates fields, applies defaults for omissions and resolves errors with the user. It passes Normalised Input and an Input Constraint Map to Stage 1 once the five Markdown interfaces are available and compatible. Stage 1 uses the full Schema to fill the CFT, including the timeline, clue releases and opening knowledge matrix. It designs observable ending triggers, their priority and fallback, the evidence needed for objectives and how the host identifies successful players.

Stage 1 checks that the facts support the required template content and records a verdict for each gate V1–V16. A failure sends the workflow back to the affected rows for one correction and revalidation. If the retry fails, the workflow reports the failed conditions. On success, it freezes the CFT and Facts Digest together.

### Allocate and draft

Stage 2 maps facts to documents and audiences, identifies the evidence the solution will need and records draft dependencies for repairs. Stages 2–7 receive the verbatim digest. During drafting, the model reads the relevant registry rows and the active template where applicable.

Stage 3 fills the booklet template once per player from that player's opening knowledge, secrets and objectives. Stage 4 fills the clue template and separates observation text from DM metadata. Stage 5 fills the host template, including the briefing, release schedule and settlement rules. Stage 6 writes the solution from obtainable evidence. A defective plan or draft gets one local correction per stage. Across Stages 2–6, a fact defect can send the flow back to Stage 1 once. After revalidation, Stage 2 is repeated and dependent drafts are regenerated.



### Review and deliver

Stage 7 reads the complete CFT, digest, Checklist and all drafts. Checklist section 6 requires four batches covering K1–K17, each check with its own PASS or FIX and supporting evidence. The Input Constraint Map records evidence from the game for each requirement and default. Both reviews share two repair rounds.

Class A repairs document errors and repeats failed and related checks. Class B corrects canonical facts, revalidates gates, refreshes the digest, regenerates dependent drafts and repeats all checks. Class C preserves verified lies and checks their exposure paths. Class D supplies missing facts, updates dependencies and repeats affected checks.  Persistent failures trigger one constrained simplification, regeneration and full review.

An unresolved failure produces the QA evidence and stops the run. When all checks pass, the host receives the validated English guide, booklets, clue cards and solution. The CFT, digest and QA evidence stay with the host's run records. Players receive their own materials and clues as they are released.

## Q5. How Do You Maintain Consistency?

The Skill fixes the case facts before prose and checks every generated document against them. This gives the host guide, character booklets, clue cards and solution a shared account of what happened, while letting players encounter different parts of that account during play.

### Facts, timing and clues

The Canonical Facts Table (CFT) fixes the central truth, responsibility, motive, method, time and place. It also records events, relationships, clues, objectives and endings. Validation gates check them before drafting; stable identifiers keep documents aligned; generation injects an at-most-400-word digest plus relevant registry sections; final QA reads the full table.

The incident time anchors alibis, timestamps and the solution. Backstory events follow clock order, and events during play follow their triggers. Event locations are checked against the same timeline, so no character is in two places at once. Relationships form a directed edge list: each booklet carries the reverse entry, and both sides must agree on the relationship and on what each character knows of it. Each clue specifies when it opens, who can obtain it and what it supports. Essential clues have independent fallback routes. The solution traces each necessary conclusion to evidence players can obtain before settlement.

### Knowledge and deception

The knowledge matrix records what each character knows at the start, what they do not know and what they could infer. Known facts need a valid source, unknown facts need a reason, and inferences need an evidence chain. Later updates follow recorded observations, clue receipts or disclosures. Being eligible for a clue establishes an opportunity to obtain it. The host guide holds the complete matrix, while booklets expose only each player's permitted information, which enforces the information boundary.

The deception register links each intentional falsehood to its speaker, the fact it contradicts and an obtainable clue that exposes it.  Red herrings record the mistaken inference they invite and explain how the observations fit the real timeline. Card text presents the observations and leaves interpretation to the players.

### Ending and objective adjudication

Every ending preserves the same case facts. The host selects an ending from recorded play conditions, resolves overlaps by lowest priority, and has an unconditional fallback. The host then settles each objective from its evidence and deadline and announces the successful players from the ending's winner list, which must agree with the published success rules for every state that selects it.

### Evidence, repair and new inputs

The final checklist maps 17 checks to the 15 A2 dimensions. Each PASS or FIX cites the relevant CFT records and document sections. Missing evidence earns FIX. Booklets are also checked against each other: every relationship must appear in both booklets, and every secret one booklet relies on must be recorded in its holder's material.  All 17 rows must pass before output.

Repair scope follows the source of the problem. Class A repairs document drift and repeats failed and related checks. Class B corrects inconsistent facts, regenerates all dependent documents and repeats the full checklist. Class C verifies registered deception and its exposure path while preserving the intentional claim. Class D adds missing facts, updates dependent tables and documents, and repeats affected checks.

For each unseen input, the Skill fills a fresh CFT and instantiates the templates from it. A changed setting changes the facts and plausible access routes. The same checks still apply because they compare each new game with its own evidence and input constraints.

## Q6. Evaluation and Failure Analysis


#### Evaluation setup

The Skill was exercised in five recorded runs on 2026-12-18: three baseline tests (T1–T3) on the v0.1 Skill, an after-fix re-run, and the final game generation on the v1.0 Skill. All runs used `deepseek-v4.1-flash-sg`; the planned Llama-3.3-70B-Instruct primary run and the second-model portability run were not executed because no external model endpoint was available. The parameter size of the model actually used is unverified against the "approximately 70B or fewer" condition, and no cross-model portability claim is made. Scores use the group rubric (`docs/rubric.md`), which converts the brief's B1–B6 criteria into a 30-point scale. Evaluation was a document-based walkthrough; no human playtest was conducted.

#### Test matrix and variation

| Run | Input variation | Result |
|---|---|---|
| T1 | Required fields only; all defaults (5 players, campus, medium, 150 min) | 29.5/30, PASS |
| T2 | Non-campus community sports centre; 4 players; easy; 90 min | 29.5/30, PASS |
| T3 | Storm-isolated island retreat; 6 players; hard; bounded supernatural; 120 min | 27.0/30, FAIL (F1) |
| Fix re-run | Same input as T3, on revised Skill v1.0 | 29.0/30, PASS |
| Final | `final/input.md` (boarding school, 5 players, public-statement ending) | 28.5/30, PASS with residual |

Across the supported contract fields, the three baselines vary player count, setting, genre, tone, difficulty, playtime and supernatural mode; every optional field is exercised at least once, and one input leaves the campus setting. The three baseline games differ in setting, culprit, mechanism, clue count (14/12/16) and ending design, so generalisation is not name substitution.

#### Failure case F1 and revision

T3 failed B3 (logical consistency): the same clue object was placed on the chart desk in the timeline but in the locked chart cabinet in the clue cards. Root cause: the schema allowed clue-object locations to be stated independently of the event rows, and the generator's own QA check K5 did not cover object locations, so the contradiction passed the Skill's internal pass. The fix (P2, commit `0c31f71`, v1.0) locked clue-object locations to EV rows in schema §10 and extended K5 to object locations. Re-running the same input confirmed improvement under the brief's own test: 27.0 to 29.0, with B3 rising from 5.0 to 6.5 and the original contradiction absent. This is one design → test → analyse → revise → re-test cycle; it evidences the observed change, not statistical robustness.

#### Residual findings and limitations

Three findings are disclosed rather than edited away. First, D-FINAL-01: in the final game the Forgiveness theme is registered in the CFT theme anchors but is not realised in any booklet, card, host rule, objective or ending (all three endings turn on the chart and names). The output was retained unedited, as the brief requires the submitted game to be the genuine generation; a future iteration would enforce theme-to-play-layer mapping at Stage 1. Second, the Skill's own K1–K17 PASS table missed F1 in T3 and over-claimed theme coverage in the final game, so generator QA is treated as self-report, not independent evidence. Third, procedural deviations: the final run was executed by P6 alone rather than P6 with P1, the revision was committed under file ownership without a GitHub issue, and all B1–B6 scores are the runner's, not an independent rater's. Complete evidence (unedited raw outputs, transcripts, per-run logs) is retained in `runs/`.

## Q7. Skill Usage Guide


Use a fresh conversation with a general-purpose instruction model of approximately 70B parameters or fewer. Allow enough context for all six files, the input and generated materials. No external tools are needed. Exclude the host (DM) from the player count.

### Prepare the message

Begin one message with this instruction.

> Run the Skill below using only the input at the end. Follow its stages and output rules exactly.

Append each file in full, in the order below. Label each with its path, e.g. `=== skill/SKILL.md ===`.

```text
skill/SKILL.md
skill/references/canonical-facts-schema.md
skill/references/consistency-checklist.md
skill/assets/character-booklet-template.md
skill/assets/clue-card-template.md
skill/assets/host-guide-template.md
```

End with one input as shown below. 

### Input contract

| Field | Required | Accepted values | Default when missing |
|---|---|---|---|
| `theme_items` | yes | the three fixed items of Set 9 | constant |
| `players` | yes | 4 / 5 / 6 | none (must be provided) |
| `setting` | no | free text | a contemporary Chinese boarding high school |
| `genre` | no | free text | campus mystery |
| `tone` | no | free text | restrained, emotional-suspense |
| `difficulty` | no | `easy` / `medium` / `hard` | `medium` |
| `supernatural` | no | `true` / `false` | `false` |
| `playtime_minutes` | no | integer | 150 |
| `forbidden_elements` | no | list of free-text items | none |
| `special_requirements` | no | free text | none |

Always supply both required fields, including the fixed theme list. Omitted optional fields take the defaults above. Keep field names unchanged. Descriptions may use any language. Games and quality assurance (QA) records use English.

### Complete example input

```text
=== Input ===
theme_items:
- Running Track
- Star Chart
- Forgiveness
players: 5
setting: A boarding school preparing for its last athletics meet before the track closes.
genre: Campus mystery
tone: Quiet and reflective
difficulty: medium
supernatural: false
playtime_minutes: 150
forbidden_elements:
- Graphic violence
- A solution based on coincidence
special_requirements: Let players decide which findings to make public. Give each character a personal objective that the host can judge independently.
```

### Validation and limits

Stage 0 checks the files and input. Supply missing files or correct the reported fields before continuing. Unsupported inputs include other theme sets, player counts outside 4–6, unknown or duplicate fields, invalid values and incompatible requirements. Duration must be a feasible positive integer in minutes. `supernatural: true` permits supernatural elements without requiring them.

Run Stages 1–7 in order. If truncated, send this in the same conversation.

> Continue executing the Skill from the next unresolved stage or repair. Preserve the same CFT, digest, and all prior outputs. Do not restart.

### Check and distribute the output

Release requires PASS for K1–K17 and every input constraint. If final checks remain unresolved, inspect the QA table and constraint map. The game is withheld.

A successful run returns a Markdown host guide with the overview, release schedule, clue list, ending triggers, objective tests and winner rules, plus one booklet per player, clue cards and the solution. Keep the solution, Canonical Facts Table (CFT), digest, clue metadata and QA records with the DM. Share the public briefing, give each player only their own booklet and release card text to authorised recipients as scheduled.
