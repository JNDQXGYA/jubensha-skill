---
asset: canonical-facts-schema
owner: P2
version: 0.1
status: active
consumers:
  - skill/SKILL.md
  - skill/assets/character-booklet-template.md
  - skill/assets/host-guide-template.md
  - skill/assets/clue-card-template.md
  - skill/references/consistency-checklist.md
---

## 0. What this file is

The Canonical Facts Table (CFT) is the single source of truth for one generated game. The Skill fills it at Stage 1, **before** writing any character booklet, host guide, clue card, or final solution. Every later document cites CFT IDs instead of restating facts in new words.

The CFT is:

- a data table, not a story outline and not a prose draft;
- DM-only — it may be reproduced as an appendix to the DM material, but never placed inside a character booklet;
- authoritative — if a generated sentence disagrees with the CFT, the sentence is wrong, not the table.

A CFT row is one declarative sentence with an ID. If a fact needs two sentences, it is two rows.

References to `K1–K17` in this file are checks defined in `references/consistency-checklist.md`.

## 1. Rules (apply to every section)

- **R1 — One truth.** `F-01` is the only central truth. No later document may assert a second version of what happened.
- **R2 — Facts before prose.** No booklet, host guide, clue card or solution is written until gates `V1–V16` (§17) pass.
- **R3 — One fact per row.** Split compound statements; no "and" chains that can drift apart.
- **R4 — IDs are permanent.** Never rename, renumber or reuse an ID. New facts get the next free number.
- **R5 — Specific over vague.** Absolute clock times with day anchors, named locations and observable actions. A row that cannot be checked is not a fact.
- **R6 — Every row is a checkable fact.** A row states something that is true in the game world, including facts about what a character believes ("C3 believes the meeting ended at 21:30"). Deliberate falsehoods are not facts; they are registered in §8 and never written as `F` rows.
- **R7 — False statements are registered.** Any assertion that contradicts a canonical fact must exist as an `L` row, a false alibi (`SEC`), or a `deliberately_false` clue. An unregistered contradiction is a defect, never a "twist".
- **R8 — Knowledge needs a source.** Apply §13 to verify observation, clue receipt, a recorded telling, prior awareness of a lie or opening public knowledge. Eligibility for a clue alone cannot establish knowledge.
- **R9 — Facts win.** Never edit the CFT to match a generated sentence. Fix the sentence, or, if the fact itself is wrong, treat it as a fact defect (§18) and regenerate every dependent document.
- **R10 — Re-inject, do not recall.** Paste the §16 digest verbatim at the start of every stage. Never ask the model to "remember the facts".

## 2. Fill order

Fill in this order. Check what can be verified at each step. For forward references, reserve IDs and close the gate once the referenced rows are filled. Resolve every pending gate before prose.

| # | Section | Produces | Gate |
|---|---|---|---|
| 1 | §4 Global facts | `F-01…F-08` (+ optional `F-09…`) | V1, V2 |
| 2 | §5 Events | `EV-01…` | V3, V4 |
| 3 | §6 Characters | `C1…Cn` | V5 |
| 4 | §6 Relationships | `n × (n−1)` edges | V5 |
| 5 | §7 Secrets | `SEC-01…` | V6 |
| 6 | §8 Deception register | `L-01…` | V7 |
| 7 | §9 Objectives | `OBJ-01…` | V8 |
| 8 | §11 Stages (skeleton) | `ST-01…` with `opens_clues` empty | V9 |
| 9 | §10 Clues | `CL-01…` with `available_at_stage` | V10, V11 |
| 10 | §11 Stages (backfill) | `opens_clues` filled from §10 | V12 |
| 11 | §13 Knowledge matrix | one K/U/I cell per fact or lie × character | V13 |
| 12 | §12 Endings | `END-01…` and cross-checks against objectives | V8, V14 |
| 13 | §14 Theme anchors | one row per theme item | V15 |
| 14 | §15 Input echo | one row per input field | V16 |
| 15 | §16 Digest | ≤400-word block | — |
| 16 | §17 Gates | V1–V16 all pass | — |

## 3. Sizing defaults (70B-model budget)

Use these as ceilings. Exceeding a ceiling is the most common cause of mid-generation drift; cut characters or clues instead of cutting checks.

| players | facts | events | clues | stages | endings | secrets | objectives |
|---|---|---|---|---|---|---|---|
| 4 | 8–10 | 8–10 | 10–12 | 3 | 2–3 | 6–8 | 6–8 |
| 5 | 8–10 | 10–12 | 12–14 | 4 | 2–3 | 8–10 | 8–10 |
| 6 | 10–12 | 12–14 | 14–16 | 4–5 | 3–4 | 10–12 | 10–12 |

## 4. Global facts (GF)

| fact_id | field | value | source |
|---|---|---|---|
| F-01 | `central_truth` | {{one sentence: what happened, who did it, and why — ≤40 words}} | design |
| F-02 | `responsible_party` | {{character ID / group / institution / force}} | design |
| F-03 | `responsible_party_type` | {{person / group / institution / system / natural_force / accident}} | design |
| F-04 | `affected_target` | {{who or what was harmed, and how}} | design |
| F-05 | `motive` | {{the reason, stated as a fact, not an interpretation}} | design |
| F-06 | `method` | {{mechanism: what physically or socially produced the outcome}} | design |
| F-07 | `incident_time` | {{absolute time + day anchor}} | design |
| F-08 | `incident_location` | {{named location that exists in the setting}} | design |
| F-09 | {{supporting_fact_name}} | {{one sentence}} | design |

Rules:

- `F-01` must be entailed by `F-02…F-08`; if it is not, fix the table before step 2.
- `F-02` and `F-04` use character IDs or named groups, never "someone".
- `F-07` has one absolute value. Relative phrases ("an hour before the announcement") may appear only in addition to the absolute value.
- `F-06` must be physically or socially reproducible from materials that exist in the setting; otherwise the solution is unfair.
- Optional `F-09…F-16`: objects, records, prior events, institutional rules that the solution depends on. No prose background.

## 5. Events (EV)

| event_id | scope | event_time | event_location | participants | observable_action | observable_by | establishes | branch_effect |
|---|---|---|---|---|---|---|---|---|
| EV-01 | backstory | {{absolute time}} | {{location}} | {{C ids}} | {{what a camera would record — ≤25 words}} | {{C ids / public / none}} | {{F ids}} | — |
| EV-02 | in_game | {{trigger time}} | {{location}} | {{C ids}} | {{observable action}} | {{C ids / public}} | {{F ids}} | {{state that may change}} |

Rules:

- `scope`: `backstory` (before play) or `in_game` (released by the DM during play).
- `observable_action` passes the camera test: no motives, no inferences, no adjectives that judge.
- `observable_by`: who can see or hear it. `none` means the event cannot ground any character's knowledge.
- Every `EV` establishes at least one `F`; an event that establishes nothing is decoration.
- `branch_effect` exists only for `in_game`: which state may change (suspicion, alliance, item ownership, disclosure). It may **never** change `F-01…F-08`.
- Backstory events must be in strict chronological order. In-game events are ordered by trigger, not by clock time.
- Participant locations must stay compatible with §13 and with check K5.

## 6. Characters (C) and relationships (REL)

### 6.1 Character registry

| character_id | name | public_identity | one_line_role | role_tag | objective_ids | secret_ids |
|---|---|---|---|---|---|---|
| C1 | {{name}} | {{what other players can know at the start}} | {{function in play, not plot summary}} | {{suspect / witness / authority / outsider / …}} | {{OBJ ids}} | {{SEC ids}} |

Rules:

- `name` is unique and carries no spoiler.
- `public_identity` contains no secret and no private information.
- `one_line_role` states a function ("holds the only copy", "is protecting someone"), not a backstory.
- Every character appears in at least one `EV` and owns at least one `SEC` and one `OBJ`.

### 6.2 Relationship edges

| from | to | public_relation | true_relation | knows_true_nature | tension |
|---|---|---|---|---|---|
| C1 | C2 | {{what others believe}} | {{what is actually the case}} | {{yes / no}} | {{the concrete point of friction}} |

Rules:

- Exactly `n × (n−1)` rows: every ordered pair, both directions.
- Asymmetry in `true_relation` is allowed **only** as designed information asymmetry; note it in `tension`.
- `knows_true_nature = no` means this character's understanding stays at `public_relation` until a clue or revelation changes it; that change must be scheduled in `CL` or `EV`.
- `tension` names a concrete object, debt, promise, fear or obligation. "Complex relationship" is not acceptable.
- Each booklet uses its own outgoing edges, with the reverse directions in the other booklets. If `knows_true_nature = no`, retain the fields and withhold the hidden relation and any revealing tension in the player copy until the scheduled revelation.

## 7. Secrets (SEC)

| secret_id | holder | content | secret_type | kept_from | exposure_consequence | revealed_at | protects |
|---|---|---|---|---|---|---|---|
| SEC-01 | C1 | {{what is being hidden — one sentence}} | {{actively_hidden / unaware / revealed_later}} | {{C ids / public}} | {{what the holder loses if exposed}} | {{ST-nn / never}} | {{F-id or L-id}} |

Rules:

- At least one secret per character; at most three.
- `protects` must reference a fact or a lie; a secret that protects nothing is noise.
- `exposure_consequence` is concrete: an objective fails, an accusation lands, an alliance breaks, a clue becomes readable.
- `revealed_later` requires an existing `ST`; `never` is allowed but then the secret must not be needed for solvability.
- A secret is not automatically a lie. Concealment is `SEC`; a false statement is `L`.

## 8. Deception register (L)

| lie_id | speaker | claim | truth_ref | intent | first_told | exposed_by | believed_by |
|---|---|---|---|---|---|---|---|
| L-01 | C2 | {{the false statement, ≤20 words}} | {{F-id it contradicts}} | {{protect_self / protect_other / avoid_blame / malice / panic}} | {{ST-nn}} | {{CL ids that can disprove it}} | {{C ids who accept it}} |

Rules:

- Register each deliberate falsehood in an `L` row with its speaker, claim, truth reference and exposure path. False alibis retain either supported `if_false_reason` reference (`SEC` or `L`); for a `SEC` reference, use `protects` to link the corresponding `L`. A `deliberately_false` clue cites its `L` row in `if_false`.
- `exposed_by` needs at least one clue players can obtain in time to test the claim before adjudication. A registered lie with a missing or blocked exposure path fails K10.
- `believed_by` lists characters who believe the claim once they have encountered it. Apply §13 to decide when each can carry `K:L-nn`.
- Preserve the intentional claim. If its exposure path fails, use §18 to repair the defective document, inconsistent fact or missing fact.

## 9. Objectives (OBJ)

| objective_id | holder | text | priority | success_criteria | judged_at | conflicts_with |
|---|---|---|---|---|---|---|
| OBJ-01 | C1 | {{what the character wants}} | {{primary / secondary}} | {{observable, binary test: who observes what, when}} | {{ST-nn / END-nn}} | {{OBJ ids}} |

Rules:

- Each character has exactly one `primary` and zero to two `secondary` objectives.
- In `success_criteria`, specify a binary test, who records the evidence and what observation qualifies by `judged_at`. Define the result when required evidence is absent or the named checkpoint is skipped. A missing required observation means unmet.
- Objectives are judged independently of the truth; a character can "win" without solving the case.
- `conflicts_with` references real IDs; conflicts may be one-way, and that asymmetry is itself a design choice.
- For `judged_at = ST-nn`, record the result at that checkpoint for use in settlement. For `judged_at = END-nn`, evaluate the test when that ending is selected and record unmet if another ending occurs. Before prose, check that all `judged_at` IDs exist and every objective can receive a yes/no result for every allowed terminal state.

## 10. Clues (CL)

### 10.1 Identity and release

| clue_id | clue_name | carrier_type | available_at_stage | trigger_condition | accessible_to | supports_fact |
|---|---|---|---|---|---|---|
| CL-01 | {{≤15 words}} | {{object / testimony / scene / record}} | ST-01 | {{search point / event / NPC / handed over}} | {{public / C ids / requires trade}} | {{F ids or OBJ ids}} |

### 10.2 Quality and function

| clue_id | reliability | if_false | is_red_herring | herring_compatibility | cross_check_with | fallback_clue_id | essential | observable_layer |
|---|---|---|---|---|---|---|---|---|
| CL-01 | {{reliable / incomplete / misleading / deliberately_false}} | {{for false clues: who fabricated it, why, and via which L-id}} | {{yes / no}} | {{why it misleads and why it still fits the true timeline}} | {{CL ids needed to interpret it}} | {{CL id or —}} | {{yes / no}} | {{what the player sees — ≤40 words, no interpretation}} |

Rules:

- `carrier_type` coverage: at least one `object`, one `testimony`, one `scene`, one `record`.
- Every clue supports at least one fact or objective. A clue that supports nothing is decoration and must be deleted.
- `essential = yes` when the clue supports `F-01`, `F-02`, `F-04`, `F-05`, `F-06`, `F-07` or `F-08`. Every essential clue needs a `fallback_clue_id` and at least two independent access paths.
- `reliability = deliberately_false` requires a named fabricator, an `L` row, and at least one clue in `cross_check_with` that can expose it.
- `reliability = incomplete` or `misleading` requires `cross_check_with`.
- `available_at_stage`, `trigger_condition` and `accessible_to` define the opportunity to obtain a clue. The DM records actual receipt separately in the play record.
- `is_red_herring = yes` requires a concrete `herring_compatibility`; "it is misleading" is not an answer.
- `observable_layer` contains only what can be seen, heard, read or touched. No causation, no judgment, no emotion words.
- The clue card's `card_text` is generated later and must be a restatement of `observable_layer` **only**.

## 11. Stages (ST)

| stage_id | stage_goal | duration_minutes | opens_clues | opens_events | end_condition |
|---|---|---|---|---|---|
| ST-01 | {{what this stage must accomplish}} | {{integer}} | {{CL ids}} | {{EV ids}} | {{observable end signal}} |

Rules:

- Three to five stages; durations sum to no more than `playtime_minutes`.
- Each stage opens at least one clue; each clue is opened in exactly one stage.
- `end_condition` is observable ("every player has named a suspect at least once"), never a mood ("when discussion feels complete").
- Fill the skeleton (goals, durations, end conditions) before §10; leave `opens_clues` empty, then backfill from the clue table and verify the one-to-one mapping.
- `opens_events` may contain only `in_game` events.

## 12. Endings (END)

| ending_id | name | priority | trigger_conditions | resolved_objectives | winner_ids | closing_points |
|---|---|---|---|---|---|---|
| END-01 | {{ending name}} | 1 | {{state predicates using recorded facts, clues, objectives, relationships}} | {{OBJ ids resolved here}} | {{C ids or empty}} | {{3–5 bullet points}} |

Rules:

- Design two to four reachable endings that share `F-01…F-08`. Vary the consequences.
- Freeze the play record at the declared settlement point. Express `trigger_conditions` as tests of recorded actions, releases, accusations, alliances, disclosures or objective results already determined at an earlier checkpoint. For each test, specify how an absent record is handled. An objective judged at an ending may not select that ending.
- Assign distinct positive integer `priority` values starting at 1. Select the matching row with the lowest value. Give the lowest-precedence row an unconditional trigger so it covers all states that match no earlier row.
- After selecting the ending, complete host guide `settlement[]` for every `OBJ` using §9. Each ending's `resolved_objectives` lists at least one objective addressed by that ending, and every `OBJ` appears in at least one such list. Include the outcome and supporting play record for every objective in settlement.
- Before prose, fix the player-success policy and carry it into host guide `winner_rule`. Check that the selected ending's fixed `winner_ids` agrees with the policy for every terminal state that selects that row. If results differ, refine the trigger predicates or the design within the two-to-four-ending budget. Explain an empty list in `closing_points`.
- The DM first selects the ending, then settles objectives, then announces the players who succeeded using the verified `winner_ids`. Use the recorded evidence and published rules for all three decisions.

## 13. Knowledge matrix (K)

One row per fact (`F-01…`) and per registered lie (`L-01…`); one column per character. Delete unused columns for a four-player game.

| fact_id | C1 | C2 | C3 | C4 | C5 | C6 |
|---|---|---|---|---|---|---|
| F-01 | {{cell}} | {{cell}} | {{cell}} | {{cell}} | {{cell}} | {{cell}} |
| F-02 | {{cell}} | … | … | … | … | … |

Cell grammar:

| cell | meaning |
|---|---|
| `K:EV-03` | directly observed that event |
| `K:CL-02` | holds or has seen that clue |
| `K:C4@ST-02` | was told by C4 at stage ST-02 (recorded) |
| `K:L-01` | knows the claim in L-01 after encountering it (may believe or repeat it) |
| `K:public` | public knowledge, available to every player from the start |
| `U:absent` | not present when it happened |
| `U:concealed` | actively hidden from this character |
| `U:no_access` | no route to the evidence exists |
| `U:not_told` | others chose not to tell them |
| `I:CL-04` | can infer it if they obtain CL-04 |

Rules:

- Use the matrix as the opening snapshot. Record later transitions in the existing event, release and disclosure notes, and have the DM record what actually happens during play. Apply a planned update only after the character observes the event, receives the clue or hears the recorded disclosure. Keep the same cell grammar for updates.
- For `K:EV-nn`, verify the named character could and did observe an event that establishes the fact. For `K:CL-nn`, verify actual receipt or sight, after the stage opens and its trigger occurs, and that the clue establishes the fact. `accessible_to` alone establishes eligibility. For `K:C#@ST-nn`, verify the speaker knew the fact and the recipient was told at that stage. Opening knowledge uses an established pre-play source, a guaranteed opening handout issued before the character uses it, or `K:public` for information genuinely shared at the start.
- Every `U` gives the applicable reason at that moment. Every `I` names the required clue in `needs_evidence`; its `inference_chain` uses facts and evidence the character can obtain. Keep any unrevealed conclusion or evidence in DM material until its release. Access and inference alone cannot establish a confirmed fact.
- Use `K:L-nn` on the corresponding lie row only and only for characters who made or encountered the claim. Hearing or believing it does not establish the referenced `F` fact. A character may know the claim and still be `U` on the truth.
- Opening `F-01` may be `K` only for the responsible party or a direct witness with a supported source. The booklet carries its ID in `must_conceal` and gives only permitted partial knowledge. Full truth remains in DM material until the intended reveal.
- Booklets follow their own opening column. Keep unrevealed facts in `unknown[]` or `knowable_by_inference[]` as appropriate, with neutral IDs or player-safe prompts. The host guide keeps the complete opening matrix in §1.3 and uses existing release, event and disclosure notes for later changes. Withhold other characters' private information from player materials until authorized disclosure.

## 14. Theme anchors (TA)

| theme_item | structural_role | carried_by_field | is_structural | use_notes |
|---|---|---|---|---|
| {{theme item}} | {{timeline / clue system / motive / relationships / secrets / solution}} | {{a real field name from this CFT, e.g. F-07, CL.supports_fact}} | {{yes / no}} | {{where it appears and who invokes it}} |

Rules:

- `carried_by_field` must name a field that exists in this CFT. "Reflected in the story" is not a field.
- At least two rows are `yes`; the third row, even when `no`, states its concrete use.
- This table is the evidence for the brief's "at least two structural roles"; the host guide copies it.

## 15. Input echo and constraint map (IN)

| input_field | value | enforced_in | verified_by |
|---|---|---|---|
| `theme_items` | {{three items}} | TA | all three present; at least two structural |
| `players` | {{4 / 5 / 6}} | C registry | character count equals value |
| `setting` | {{text or default}} | F-08, EV locations | every location fits the setting |
| `genre` | {{text or default}} | F-01, tone of cards | no genre contradiction |
| `tone` | {{text or default}} | card_text, host narration | no comic/gore mismatch |
| `difficulty` | {{easy / medium / hard}} | clue count, cross-check depth | solvable at the stated level |
| `supernatural` | {{true / false}} | F-06 | method matches the flag |
| `playtime_minutes` | {{integer}} | ST durations | sum ≤ value |
| `forbidden_elements` | {{list}} | all documents | each item absent, one check per item |
| `special_requirements` | {{text}} | design element named per requirement | requirement-by-requirement check |

Rules:

- Echo the input exactly; never silently change a value.
- Each `forbidden_elements` entry gets its own "absent" check; "none used" without a check is not evidence.
- Each `special_requirements` clause maps to a named design element; an unmapped clause is a defect.
- The teaching team may change any supported field. Re-fill the CFT for every input; never reuse a previous game's table.

## 16. Facts digest (re-inject at every stage)

```
TRUTH: F-01 {{one sentence}}
PARTY: F-02 {{id}} ({{type}}); TARGET: F-04 {{...}}
MOTIVE: F-05 {{...}}
METHOD: F-06 {{...}}
TIME/PLACE: F-07 {{...}} / F-08 {{...}}
TIMELINE: EV-01 {{time}} {{event}}; EV-02 ...; EV-03 ...
KNOWLEDGE: C1 {{K/U/I summary}}; C2 ...; C3 ...
CLUES: CL-01 ({{stage}}, {{who}}, supports {{F}}) ... CL-0n ...
LIES: L-01 {{speaker}} claims {{...}}, exposed by {{CL}} ...
ENDINGS: END-01 if {{condition}}; END-02 if {{condition}}
```

Rules:

- At most 400 words.
- Contains only what later stages need: truth, party, motive, method, time, place, timeline, knowledge boundaries, clue ownership, lies, endings.
- Pasted verbatim. Never paraphrase it "for fluency".

## 17. Pre-prose validation gates

| gate | condition |
|---|---|
| V1 | exactly one `F-01`; no second truth anywhere in the table |
| V2 | `F-01` is entailed by `F-02…F-08` |
| V3 | backstory events form a strict total order |
| V4 | every participant can physically be at every event location in time |
| V5 | every character has ≥1 event, ≥1 secret, ≥1 primary objective; relationship edges complete |
| V6 | every secret names what it protects |
| V7 | every deliberate falsehood resolves to an `L` row with an obtainable exposure path |
| V8 | every objective has a recorded-evidence test, a valid checkpoint and a result in every allowed terminal state |
| V9 | 3–5 stages, durations within playtime |
| V10 | every clue supports a fact or objective; `observable_layer` is interpretation-free |
| V11 | every essential clue has a fallback and two access paths |
| V12 | each clue opens in exactly one stage and each stage opens at least one clue |
| V13 | opening K/U/I cells and later transitions meet §13 source, timing and audience rules |
| V14 | 2–4 reachable endings share `F-01…F-08`; observable triggers, unique priority and fallback select one ending; settlement and winners follow §9 and §12 |
| V15 | at least two theme anchors are structural and cite real fields |
| V16 | every input field and every forbidden element is mapped and checked |

Gate rule: all sixteen must pass before Stage 2. Record the pass date in the CFT header; a later change re-opens the affected gates only.

## 18. Change protocol

**Before prose exists:**

- Add a fact: append the next free ID, fill every dependent table, re-run the affected gates.
- Correct a fact: edit in place and log it; no regeneration needed.

**After prose exists:** Apply the class and re-run scope in `consistency-checklist.md` §3.

- **A:** Fix the affected documents from the CFT and re-run failed and affected related checks.
- **B:** Correct the inconsistent or unusable CFT, revalidate affected gates, refresh the digest and regenerate all dependent documents. Re-run K1–K17.
- **C:** Verify the registered deception and its exposure path. Preserve the intentional claim. Handle any exposure-path defect as A, B or D.
- **D:** Add the missing fact with the next free ID where applicable, or complete the missing registry entry. Update dependent tables, refresh the digest if affected, revalidate affected gates, regenerate affected documents and re-run related checks.
- Keep IDs stable and log CFT changes below.

Change log (append-only):

| date | id | change | reason | documents regenerated |
|---|---|---|---|---|
|  |  |  |  |  |

## 19. Context and size budget

- A filled CFT should be 1,200–1,600 words. If it is longer, shorten `observable_layer`, `closing_points` and `use_notes`; never delete facts.
- The digest is ≤400 words and is the only block pasted into every stage.
- During generation, paste the digest plus the one section a stage needs; do not paste the whole CFT.
- During the consistency pass, read the full CFT and review generated files in batches. Keep citations across batches so the final K1–K17 verdicts include every relevant source.

## 20. Field registry (the shared vocabulary)

This section is the authority for field names. The glossary governs prose terms; this registry governs data fields.

### 20.1 ID grammar

| entity | format | example | defined in |
|---|---|---|---|
| fact | `F-nn` | F-01 | §4 |
| event | `EV-nn` | EV-03 | §5 |
| character | `Cn` | C4 | §6 |
| secret | `SEC-nn` | SEC-02 | §7 |
| lie | `L-nn` | L-01 | §8 |
| objective | `OBJ-nn` | OBJ-05 | §9 |
| clue | `CL-nn` | CL-07 | §10 |
| stage | `ST-nn` | ST-03 | §11 |
| ending | `END-nn` | END-02 | §12 |

### 20.2 Enumerations

| field | allowed values |
|---|---|
| `responsible_party_type` | `person` / `group` / `institution` / `system` / `natural_force` / `accident` |
| `scope` | `backstory` / `in_game` |
| `secret_type` | `actively_hidden` / `unaware` / `revealed_later` |
| `priority` | `primary` / `secondary` |
| `carrier_type` | `object` / `testimony` / `scene` / `record` |
| `reliability` | `reliable` / `incomplete` / `misleading` / `deliberately_false` |
| `certainty` | `confirmed` / `suspects` |
| `intent` | `protect_self` / `protect_other` / `avoid_blame` / `malice` / `panic` |
| `disclosure_value` | `favourable` / `harmful` / `neutral` |
| `urgency` | `opening` / `midgame` / `forced` |
| `is_red_herring` | `yes` / `no` |
| `is_true` | `true` / `false` |
| `is_structural` | `yes` / `no` |

### 20.3 Fields by document

```
canonical facts : F-01..F-08 (central_truth, responsible_party, responsible_party_type,
                  affected_target, motive, method, incident_time, incident_location)
events          : event_id, scope, event_time, event_location, participants,
                  observable_action, observable_by, establishes, branch_effect
characters      : character_id, name, public_identity, one_line_role, role_tag,
                  objective_ids, secret_ids
relationships   : from, to, public_relation, true_relation, knows_true_nature, tension
secrets         : secret_id, holder, content, secret_type, kept_from,
                  exposure_consequence, revealed_at, protects
lies            : lie_id, speaker, claim, truth_ref, intent, first_told, exposed_by, believed_by
objectives      : objective_id, holder, text, priority, success_criteria,
                  judged_at, conflicts_with
clues           : clue_id, clue_name, carrier_type, available_at_stage, trigger_condition,
                  accessible_to, supports_fact, reliability, if_false, is_red_herring,
                  herring_compatibility, cross_check_with, fallback_clue_id, essential,
                  observable_layer
stages          : stage_id, stage_goal, duration_minutes, opens_clues, opens_events,
                  end_condition
endings         : ending_id, name, priority, trigger_conditions, resolved_objectives,
                  winner_ids, closing_points
knowledge       : fact_id, C1..Cn (cell grammar in §13)
theme anchors   : theme_item, structural_role, carried_by_field, is_structural, use_notes
input echo      : input_field, value, enforced_in, verified_by
booklet         : character_id, player_seat, public_title, one_line_role, public_identity,
                  background, relationships[], private_information[], secrets[], objectives[],
                  known[], unknown[], knowable_by_inference[], must_conceal[],
                  reasons_to_interact[], alibi, opening_line
host guide      : title, player_count, input_echo[], central_truth, responsible_party,
                  responsible_party_type, affected_target, motive, method, incident_time,
                  incident_location, knowledge matrix, theme_anchor[], starting_situation,
                  stages[], clue release[], events[], endings[], winner_rule, settlement[]
clue cards      : clue_id, clue_name, carrier_type, observable_layer, available_at_stage,
                  trigger_condition, accessible_to, supports_fact, reliability, if_false,
                  is_red_herring, herring_compatibility, cross_check_with, fallback_clue_id,
                  card_text
```

### 20.4 Template field → CFT section

| template field | lives in |
|---|---|
| `central_truth`, `responsible_party`, `responsible_party_type`, `affected_target`, `motive`, `method`, `incident_time`, `incident_location` | §4 (F-01…F-08) |
| `known[].how_learned`, `unknown[].why_unknown`, `knowable_by_inference[]` | §13 matrix + §5/§10 sources |
| `relationships[].target_id` | §6.2 |
| `private_information[].fact_id` | §4 (F ids) |
| `secrets[].secret_id` | §7 |
| `objectives[].objective_id` | §9 |
| `alibi.is_true` / `if_false_reason` | §7 (SEC) or §8 (L) |
| `stages[].opens_clues`, `clues[].available_at_stage` | §10 + §11 |
| `events[].event_id` | §5 |
| `endings[].ending_id` | §12 |
| `theme_anchor[].carried_by_field` | §14 |
| `input_echo[]` | §15 |

P3's template-local fields are retained as written. Use the following sources and boundaries when checking these fields.

| P3 template fields | Source or check |
|---|---|
| `target_id` in `relationships[]` and `reasons_to_interact[]`; `reason`, `urgency` | Use the existing character and directed relationship records. Keep interaction prompts inside the holder's knowledge boundary. |
| `content`, `others_know`, `disclosure_value` in `private_information[]` | Use the referenced fact and opening knowledge matrix. Limit the rendered content to the holder's permitted information. |
| `how_learned`, `certainty`, `why_unknown`, `inference_chain`, `needs_evidence` | Use §13's source and timing rules. Suspicion does not establish an F fact. |
| `from_whom`, `if_exposed` in `must_conceal[]` | Use the linked fact and concealment consequences in §7. |
| `claimed_time`, `claimed_location`, `claimed_with`, `is_true`, `if_false_reason` in `alibi` | Use §4 and §5 to verify the claim, and §§7–8 for a registered false alibi. |
| `player_seat`, `public_title`, `one_line_premise`; `playtime_minutes`, `difficulty`, `tone`, `setting`, `genre`, `supernatural` on the host cover | Use character order and public identity, opening public facts, and the input echo respectively. |
| `essential` and `card_text` | Use §10. Keep `essential` with the DM metadata and send only the observation text to players. |

## 21. Decisions pending R1 review

### A. D-10 labels for endings and objective adjudication

- **Current implementation** uses the §12 `END-nn` registry and §9 `OBJ-nn` registry. P3's host guide uses those IDs in `endings[]`, `settlement[]` and `winner_rule`; the booklet references the same objectives.
- **Latest specification** names F13 for endings with `EN1..ENk` and F14 for per-character objective adjudication (DECISIONS v2 D-7 and D-10; WORKPLAN §3).
- **Conflict** arises because the working `F-nn` namespace already holds facts, and a second per-ending ID would duplicate existing P3 references.
- **Recommendation** treats F13 and F14 as specification labels for §12 and §9 respectively, with settlement linking both registries. Keep `END-nn` and `OBJ-nn` as the sole operational IDs.
- **Impact** covers DECISIONS, WORKPLAN, P1's ending stage, P3's host guide and booklet, and the P2 references. R1 should ratify the mapping and update the normative wording before interface freeze.

### B. Canonical context at each generation stage

- **Current implementation** uses a verbatim digest of up to 400 words at each stage, plus the required full registry sections. Final QA reads the complete CFT.
- **Latest specification** in WORKPLAN §3 calls for a one-page full CFT re-pasted verbatim at every stage.
- **Conflict** arises because compressing the full registries to one page or injecting all rows at every stage changes the context budget and can omit or crowd out needed evidence on smaller models.
- **Recommendation** keeps the complete CFT authoritative, injects the verbatim digest and cited full registry sections for generation, and requires the full CFT for final QA. Refresh the digest after affected fact changes.
- **Impact** covers P1's prompt assembly and context budget, P2 §16 and §19, and P6's later portability evaluation. R1 should align WORKPLAN with the approved policy. P1 should confirm which sections each stage receives. This proposal leaves the current handoff in use pending that decision.
