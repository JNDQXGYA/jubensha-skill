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
- **R5 — Specific over vague.** Absolute clock times (`21:05`, not "later"), named locations, observable actions. A row that cannot be checked is not a fact.
- **R6 — Every row is a checkable fact.** A row states something that is true in the game world, including facts about what a character believes ("C3 believes the meeting ended at 21:30"). Deliberate falsehoods are not facts; they are registered in §8 and never written as `F` rows.
- **R7 — False statements are registered.** Any assertion that contradicts a canonical fact must exist as an `L` row, a false alibi (`SEC`), or a `deliberately_false` clue. An unregistered contradiction is a defect, never a "twist".
- **R8 — Knowledge needs a source.** A character knows something only through `EV.observable_by`, `CL.accessible_to`, or a recorded in-game telling (`C#@ST-nn`). "It is obvious" is not a source.
- **R9 — Facts win.** Never edit the CFT to match a generated sentence. Fix the sentence, or, if the fact itself is wrong, treat it as a fact defect (§18) and regenerate every dependent document.
- **R10 — Re-inject, do not recall.** Paste the §16 digest verbatim at the start of every stage. Never ask the model to "remember the facts".

## 2. Fill order

Fill in this order. Do not start step *n+1* until step *n* passes its gate.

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
| 11 | §13 Knowledge matrix | `K` cells for every fact × character | V13 |
| 12 | §12 Endings | `END-01…` | V14 |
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
| F-07 | `incident_time` | {{absolute time + day anchor, e.g. "21:05 on the night before the meet"}} | design |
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
- Every edge must appear in both characters' booklets (the reverse direction may differ, but it must exist).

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

- Any deliberately false assertion in any document needs an `L` row, **unless** it is already covered by a false alibi (`alibi.is_true = false` + `SEC`) or a `deliberately_false` clue (which must cite the `L` row).
- `exposed_by` needs at least one obtainable clue; an unexposable lie is unfair and fails `K10`.
- `believed_by` characters carry `K:L-nn` in the knowledge matrix.
- Never "repair" an `L` row during a consistency pass: it is intentional. Repair only its exposure path if that path is missing.

## 9. Objectives (OBJ)

| objective_id | holder | text | priority | success_criteria | judged_at | conflicts_with |
|---|---|---|---|---|---|---|
| OBJ-01 | C1 | {{what the character wants}} | {{primary / secondary}} | {{observable, binary test: who observes what, when}} | {{ST-nn / END-nn}} | {{OBJ ids}} |

Rules:

- Each character has exactly one `primary` and zero to two `secondary` objectives.
- `success_criteria` must pass three questions: (1) can it be answered yes/no? (2) who observes it, at which stage? (3) does it require reading the player's mind? If (3) is yes, rewrite.
- Objectives are judged independently of the truth; a character can "win" without solving the case.
- `conflicts_with` references real IDs; conflicts may be one-way, and that asymmetry is itself a design choice.
- Every objective must be judged in `END` settlement; an unjudgeable objective fails `K16`.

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

- Two to four endings. Every ending shares `F-01…F-08`; endings change consequences, not the truth.
- `trigger_conditions` may use only recorded state: revealed clues, public accusations, alliances, achieved objectives, disclosed secrets. No new variables.
- `priority` gives a total order; if several endings match, the lowest number wins, and the host guide says so.
- `winner_ids` may be empty; then `closing_points` must explain why there is no winner.
- Every `OBJ` is resolved in at least one ending; every ending resolves at least one objective.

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
| `K:L-01` | knows the claim in L-01 (may believe or repeat it) |
| `K:public` | public knowledge, available to every player from the start |
| `U:absent` | not present when it happened |
| `U:concealed` | actively hidden from this character |
| `U:no_access` | no route to the evidence exists |
| `U:not_told` | others chose not to tell them |
| `I:CL-04` | can infer it if they obtain CL-04 |

Rules:

- Every `K` cell needs a source; every `U` cell needs a reason; every `I` cell needs an inference chain in the booklet and the clue named in `needs_evidence`.
- `F-01` may be `K` only for the responsible party or a direct witness; if it is, the booklet must carry it as `must_conceal`, never as public text.
- No character may be `K` on a fact whose evidence stage comes after the stage in which they use it.
- The matrix is canonical: booklets copy their column; the host guide compiles the whole table in §1.3.
- A character may be `K:L-nn` (believes a lie) while being `U` on the truth; that combination is the point of the deception register.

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
| `theme_items` | {{three items}} | TA | all three present and structural |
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
| V7 | every deliberate falsehood has an `L` row, and every `L` has an exposure path |
| V8 | every character has judgeable objectives |
| V9 | 3–5 stages, durations within playtime |
| V10 | every clue supports a fact or objective; `observable_layer` is interpretation-free |
| V11 | every essential clue has a fallback and two access paths |
| V12 | clue-to-stage mapping is one-to-one and complete |
| V13 | every knowledge cell is sourced, reasoned or has an inference chain |
| V14 | 2–4 endings, all sharing `F-01…F-08`, triggers use recorded state only |
| V15 | at least two theme anchors are structural and cite real fields |
| V16 | every input field and every forbidden element is mapped and checked |

Gate rule: all sixteen must pass before Stage 2. Record the pass date in the CFT header; a later change re-opens the affected gates only.

## 18. Change protocol

**Before prose exists:**

- Add a fact: append the next free ID, fill every dependent table, re-run the affected gates.
- Correct a fact: edit in place and log it; no regeneration needed.

**After prose exists:**

- Treat any change to `F-01…F-08` as a **fact defect**: update the CFT, regenerate every dependent document (booklets, host guide, cards, solution), then run the full checklist.
- Adding a fact is allowed only if no existing document contradicts it; append with a new ID and regenerate the documents that must cite it.
- Never rename, renumber or reuse an ID.
- Never edit a document to match a sentence; edit the sentence to match the table.

Change log (append-only):

| date | id | change | reason | documents regenerated |
|---|---|---|---|---|
|  |  |  |  |  |

## 19. Context and size budget

- A filled CFT should be 1,200–1,600 words. If it is longer, shorten `observable_layer`, `closing_points` and `use_notes`; never delete facts.
- The digest is ≤400 words and is the only block pasted into every stage.
- During generation, paste the digest plus the one section a stage needs; do not paste the whole CFT.
- During the consistency pass, read the full CFT plus one document at a time; compare across documents through the registries, not by re-reading the whole game.
- If the model's context is under 16k tokens, split the game by act and run the checklist per act, then run the cross-document checks on the tables only.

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
