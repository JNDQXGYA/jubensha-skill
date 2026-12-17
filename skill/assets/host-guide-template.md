---
asset: host-guide-template
owner: P3
version: 0.4
aligned_with: "skill/references/canonical-facts-schema.md v0.2 rules (LHL-P2 revision); §4, §5, §7–§15, §20"
---

## Purpose

Generate the DM-only host guide. The DM is not a player character: they hold the full truth, pace the stages, release clues, adjudicate branches, select the ending, settle objectives, and announce winners.

The guide answers six questions for the DM: what is the truth, what is said when, what to do when players go off-script, how the game ends, who wins, and what must never be done.

## Three prohibitions before filling

1. **The truth sections are copied, never rewritten.** Section 1 reproduces the CFT verbatim — not "in your own words". A paraphrase creates a second source of truth; once the two wordings drift apart, every later document cites a different one (K1).
2. **The DM may adjust pacing, never facts.** DM authority covers "what is released when" and "which branch is taken"; it never covers changing times, motives, or the responsible party.
3. **Every trigger condition must be an observable test of the frozen record.** "If players seem suspicious" fails; "if at least two players are recorded publicly naming C2 as a suspect by the end of ST-03" passes.

## Fill order

**1 → 0 → 2 → 3 → 4 → 7 → 5 → 6 → 8**.

Truth and boundaries first, then pacing, then endings, and only then branches and contingencies. Reason: branches and contingencies serve the endings, and the endings serve objective settlement; reversing the order produces branches that cannot reach a judgeable ending.

---

## 0. Cover — **required**

- `title`: {{game title}}
- `player_count`: {{4 / 5 / 6}}, equal to the input field `players`; never rewritten
- `playtime_minutes`: {{total minutes, integer}}
- `difficulty`: {{easy / medium / hard}}
- `tone`: {{tone}}
- `setting`: {{setting}}
- `genre`: {{genre}}
- `supernatural`: {{true / false}}
- `one_line_premise`: {{one sentence, ≤25 words, must not leak the truth}}

### 0.1 Input echo `input_echo[]` — **required**

| `input_field` | `value` | `enforced_in` | `verified_by` |
|---|---|---|---|
| `theme_items` | {{the three items}} | TA (theme anchors) | all three present; at least two structural |
| `players` | {{4 / 5 / 6}} | C registry | character count equals value |
| `setting` | {{text}} | F-08, EV locations | every location fits the setting |
| `genre` | {{text}} | F-01, card tone | no genre contradiction |
| `tone` | {{text}} | `card_text`, DM narration | no comic/gore mismatch |
| `difficulty` | {{easy / medium / hard}} | clue count, cross-check depth | solvable at the stated level |
| `supernatural` | {{true / false}} | F-06 | method matches the flag |
| `playtime_minutes` | {{integer}} | ST durations | sum ≤ value |
| `forbidden_elements` | {{list}} | all documents | one "absent" check per item |
| `special_requirements` | {{text}} | named design element per clause | requirement-by-requirement check |

Rules:

- Echo the input exactly; never silently change a value. The cover uses `player_count`, but this table records the input field name `players`; both point to the same value.
- Each `forbidden_elements` entry gets its own absence check; a blanket "none used" is not evidence.
- Each `special_requirements` clause maps to a named design element; an unmapped clause is a defect.
- The user may change any supported field; refill for every input, never reuse a previous game's tables.

## 1. DM only: full background and hidden truth — **required**

### 1.1 The truth in one sentence

`F-01` (`central_truth`): {{copied verbatim from the CFT, never rewritten}}

### 1.2 Fact list

| `fact_id` | field | value |
|---|---|---|
| F-01 | `central_truth` | {{verbatim}} |
| F-02 | `responsible_party` | {{verbatim}} |
| F-03 | `responsible_party_type` | {{person / group / institution / system / natural_force / accident}} |
| F-04 | `affected_target` | {{verbatim}} |
| F-05 | `motive` | {{verbatim}} |
| F-06 | `method` | {{verbatim}} |
| F-07 | `incident_time` | {{verbatim absolute time with day anchor}} |
| F-08 | `incident_location` | {{verbatim}} |

If the CFT has supporting facts `F-09…`, continue below with the same IDs.

### 1.3 Knowledge matrix — **required**

This is the **opening snapshot** (CFT §13): one row per fact and per registered lie, one column per character. Delete unused columns for a four-player game.

| `fact_id` | C1 | C2 | C3 | C4 | C5 | C6 |
|---|---|---|---|---|---|---|
| F-01 | {{K:… / U:… / I:…}} | … | … | … | … | … |
| F-02 | … | … | … | … | … | … |
| L-01 | {{K:L-01}} | … | … | … | … | … |

Cell grammar:

- `K:EV-nn` — the character could and did observe that event.
- `K:CL-nn` — the character actually received or saw that clue after its stage opened and trigger fired. `accessible_to` is eligibility only.
- `K:Cn@ST-nn` — character `Cn` knew the fact and told this character at `ST-nn` (recorded telling).
- `K:L-nn` — the character encountered the claim in `L-nn` (made or heard it); it does not establish the referenced `F` fact.
- `K:public` — genuinely shared from the start, or a guaranteed opening handout.
- `U:absent` / `U:concealed` / `U:no_access` / `U:not_told` — the reason at the opening.
- `I:CL-nn` — inferable only if that clue is obtained; the booklet names the chain in `knowable_by_inference[]`.

Timing and transitions:

- Later changes are **not** written into this opening table. Record them through the existing event, clue-release and disclosure notes, and mark actual receipt in the play record; apply a planned update only after the character observes the event, receives the clue, or hears the recorded disclosure. Use the same cell grammar for updates.
- Every `K` cell needs a valid source, every `U` a reason, every `I` an inference chain and required clue. If a `K` cell names an event whose `observable_by` excludes the character, or a clue not yet released, it is a knowledge breach — fix it, never patch it live (K7, K9).
- Opening `F-01` may be `K` only for the responsible party or a direct witness with a supported source. Their booklet carries the id in `must_conceal` with permitted partial knowledge only; the full truth stays in this DM guide until the intended reveal (K8).
- The host compiles the complete opening matrix from the booklets' opening section 7; booklets follow only their own column and never see other characters' private entries (K14).

### 1.4 Theme anchors `theme_anchor[]` — **required**

| `theme_item` | `structural_role` | `carried_by_field` | `is_structural` | `use_notes` |
|---|---|---|---|---|
| {{item one}} | {{timeline / clue system / motive / relationships / secrets / solution}} | {{a real CFT field, e.g. F-07, CL.supports_fact}} | {{yes / no}} | {{where it appears, who invokes it}} |
| {{item two}} | … | … | … | … |
| {{item three}} | … | … | … | … |

Rules:

- `carried_by_field` must name a field that exists in the CFT. "Reflected in the story" is not a field.
- At least two rows are `is_structural = yes`; the third row, even when `no`, states its concrete use in `use_notes` (V15, K17).

This table is the evidence for "at least two structural roles" — a checkable fact, not a claim in the report. Any inconsistent theme usage can be located to a specific field.

### 1.5 Deception register (quoted) — **required**

The DM must know which statements are designed lies, or they will accidentally confirm one live.

| `lie_id` | `speaker` | `claim` | `truth_ref` | `intent` | `first_told` | `exposed_by` | `believed_by` |
|---|---|---|---|---|---|---|---|
| L-{{nn}} | C{{x}} | {{the false statement, ≤20 words}} | {{F-nn}} | {{protect_self / protect_other / avoid_blame / malice / panic}} | {{ST-nn}} | {{CL-nn}} | {{C ids}} |

Copied verbatim from CFT §8.

- At least one clue in `exposed_by` must be obtainable **in time to test the claim before adjudication**; a registered lie with a missing or blocked exposure path fails K10.
- `believed_by` lists characters who accept the claim once they have encountered it; apply §1.3 timing before assigning `K:L-nn`.
- A false alibi keeps its supported `alibi.if_false_reason` (`SEC-nn` or `L-nn`). When it points to a `SEC`, that secret's `protects` links the corresponding `L`; a `deliberately_false` clue cites its `L-nn` in `if_false` (K10).
- Preserve the intentional claim during a consistency pass; repair only a missing or blocked exposure path.

## 2. Starting situation `starting_situation` — **required**

- Place and time: {{where and when play begins}}
- Initial position of each character: {{list all}}
- Opening public information: {{the layer every player knows}}
- Materials handed out: {{booklets / public clue cards / setting notes / rules card}}
- Opening narration points: {{3–5 points, not prose}}

## 3. Stages `stages[]` — **required**

| `stage_id` | `stage_goal` | `duration_minutes` | `opens_clues` | `opens_events` | `end_condition` |
|---|---|---|---|---|---|
| ST-01 | {{what this stage must accomplish}} | {{integer}} | CL-{{nn}}… | EV-{{nn}}… | {{observable end signal}} |
| ST-02 | … | … | … | … | … |

Rules:

- 3–5 stages; durations sum to no more than `playtime_minutes` (V9). Fewer than 3 releases everything at once and leaves no reasoning process; more than 5 will not fit the playtime budget.
- Each stage opens at least one clue, and each clue opens in exactly one stage; `opens_clues` must agree with `available_at_stage` (V12, K9).
- `opens_events` may contain only events with `scope = in_game`.
- `end_condition` is observable: "every player has named a suspect at least once" beats "when discussion feels complete".

## 4. Clue release schedule — **required**

| `clue_id` | `available_at_stage` | `trigger_condition` | `delivery_form` | `accessible_to` |
|---|---|---|---|---|
| CL-{{nn}} | ST-{{nn}} | {{search point / event / NPC / handed over}} | {{where placed / who says it}} | {{public / C{{x}} / requires trade}} |

Rules:

- One-to-one with `opens_clues` in section 3; any mismatch is a contradiction (V12, K9).
- `available_at_stage`, `trigger_condition` and `accessible_to` define the opportunity; record actual receipt per character in the play record, since receipt is what creates `K:CL-nn`.
- At least one clue can only be assembled through player-to-player exchange, or there is no interaction pressure (B5).
- Every clue with `essential = yes` has a `fallback_clue_id` and at least two independent access paths, so one failed search cannot make the game unsolvable (K12).
- This schedule and all `essential`/fallback/cross-check flags are DM metadata; players receive only the card `card_text`.

## 5. Events `events[]` — **required**

| `event_id` | `scope` | `event_time` | `event_location` | `participants` | `observable_action` | `observable_by` | `establishes` | `branch_effect` |
|---|---|---|---|---|---|---|---|---|
| EV-{{nn}} | {{backstory / in_game}} | {{absolute time with day anchor}} | {{location}} | {{C ids}} | {{what a camera would record, ≤25 words}} | {{C ids / public / none}} | {{F-nn}} | {{state that may change / —}} |

Rules:

- `observable_action` passes the camera test: no motives, no inferences, no judging adjectives.
- `observable_by = none` means the event grounds no character's knowledge and can never source a `K:` cell.
- Every event establishes at least one `F`; an event that establishes nothing is decoration — delete it.
- `branch_effect` exists only for `in_game` events: which state the DM may change (suspicion, alliance, item ownership, disclosure). It may never change `F-01…F-08`.
- Backstory events are in strict chronological order; in-game events are ordered by trigger, not clock time (V3, K4).

## 6. Adjudicating player decisions — **required**

### 6.1 Action type → DM response

| Player action | DM response |
|---|---|
| Asks about an NPC or environment detail | Answer only within clues already released and received this stage |
| Proposes a hypothesis absent from the CFT | Neither confirm nor deny; return the question to the other players |
| Demands to search an unopened location | Allow the attempt; the result is "nothing found" or a `fallback_clue_id` |
| Characters form a private alliance | Allow it; record the alliance state for ending adjudication |
| Names the responsible party and is right | Do not intervene; demand the reasoning chain; withhold confirmation if links are missing |
| Repeats the claim of an `L-nn` | Never confirm it in passing; let credibility follow the progress of its `exposed_by` clues |

### 6.2 Three contingency plans — **required**

- Players guess the truth early: {{handling. Suggested: do not deny; shift the question to "can you prove it" and "do the others believe it"}}
- Everyone stalls: {{handling. Suggested: let one character "stumble upon" a `fallback_clue_id`}}
- One player stays silent: {{handling. Suggested: have someone approach them using their `reasons_to_interact`}}

## 7. Ending adjudication — **required**

### 7.1 Endings `endings[]`

Columns are verbatim from CFT §12 / §20.3. Use `END-nn` as the sole ending id and `OBJ-nn` as the sole objective id.

| `ending_id` | `name` | `priority` | `trigger_conditions` | `resolved_objectives` | `winner_ids` | `closing_points` |
|---|---|---|---|---|---|---|
| END-{{nn}} | {{ending name}} | {{distinct integer ≥ 1}} | {{tests of earlier recorded state; absent-record handling}} | {{OBJ-nn}} | {{C ids or empty}} | {{3–5 bullet points}} |
| END-{{nn}} | {{fallback ending}} | {{highest number}} | unconditional — matches every remaining state | {{OBJ-nn}} | {{C ids or empty}} | {{3–5 bullet points}} |

Rules:

- Design 2–4 **reachable** endings that share `F-01…F-08`; endings vary the consequences, never the truth (V14, K16).
- **Freeze the play record at the declared settlement point.** `trigger_conditions` are tests of recorded actions, released clues, public accusations, alliances, disclosures, or objective results already determined at an **earlier checkpoint**. For each test, state how an absent record is handled (typically "not achieved").
- **An objective with `judged_at = END-nn` may not be used to select an ending**: its result does not exist until an ending is chosen, so using it as a trigger is circular. Only `ST-nn` objective results already recorded may feed a trigger.
- `priority` values are distinct positive integers starting at 1; when several rows match, the lowest number wins. Give the lowest-precedence row (highest number) an **unconditional trigger** so some ending covers every state that matches no earlier row.
- Each ending's `resolved_objectives` lists at least one objective it addresses, and every `OBJ-nn` appears in at least one such list. The actual per-objective outcome and evidence are completed in table 7.3 after selection.
- `winner_ids` are fixed per ending and must agree with the player-success policy (7.2) for every terminal state that selects that row. An empty list is allowed only when `closing_points` explains why there is no winner.

### 7.2 Decision order and player-success policy `winner_rule` — **required**

Fix the player-success policy **before prose** (for example: which objective outcomes, accusations or survival states make a character a winner). The fixed `winner_ids` on every ending row must implement that policy for all terminal states selecting the row; if they diverge, refine the triggers or the design within the 2–4 ending budget.

At the table, the DM performs three decisions in this order, without skipping:

1. **Select the ending.** Freeze the record, evaluate `trigger_conditions`, and take the unique match using lowest `priority`; the unconditional fallback guarantees a match. Do not settle `END-nn` objectives before this choice.
2. **Settle every objective.** Fill table 7.3 from the record: copy `ST-nn` results recorded at their checkpoints; evaluate `END-nn` tests only for the selected ending and mark them `unmet` under any other ending; missing required evidence or a skipped checkpoint is `unmet`.
3. **Announce winners.** Use the selected ending's verified `winner_ids`, stating for each character whether they succeeded, failed, and at what cost.

### 7.3 Objective settlement `settlement[]` — **required**

One row per `OBJ-nn` (all `primary` and `secondary` objectives), not merely one row per character.

| `character` | `objective_id` | `criterion` | `judged_at` | `achieved` | `supported_by` |
|---|---|---|---|---|---|
| C1 | OBJ-{{nn}} | {{`success_criteria` verbatim}} | {{ST-nn / END-nn}} | {{yes / no — `unmet` when evidence is absent, the checkpoint was skipped, or another ending was selected}} | {{CL-nn / EV-nn / ST-nn record / public action, or "no qualifying record"}} |
| … | … | … | … | … | … |

Rules:

- `criterion` copies the CFT `success_criteria`; it is not rewritten at the table.
- For `ST-nn`, `supported_by` cites the checkpoint record already made. For `END-nn`, cite the selected-ending evaluation; under a non-selected ending record `unmet`.
- A `no` with no supporting record is still a complete settlement row: write the reason (`missing required observation`, `checkpoint skipped`, or `not evaluated under END-{{nn}}`).
- This table is the evidence that every player has a stake in the outcome. Without it, "multiple endings" is only closing prose and personal objectives can never be settled (B5, K16).

## 8. DM fairness lines — **required**

- Never introduce a clue, event or accusation absent from the CFT.
- Never release clues early or late because a player is doing well; pacing follows section 4 only, and record actual receipt.
- Never reason for the players; answer only "yes / no / cannot determine".
- Never confirm an `L-nn` claim proactively; never expose it proactively either — exposure happens through its `exposed_by` clues.
- Never change a criterion, invent missing evidence, or settle an `END-nn` objective before its ending is selected. Absent evidence means `unmet`, not a sympathetic ruling.
- If players find an internal contradiction: sections 1.1 and 1.2 (CFT verbatim) prevail; record it live, repair the affected documents afterwards via the CFT change protocol, never patch rules mid-game.

---

## Pre-delivery self-check (answer yes/no; any "no" must be fixed; check IDs in parentheses)

1. Are sections 1.1 and 1.2 verbatim copies of the CFT, including the day-anchored `F-07`? (K1, K2)
2. Does every clue in section 4 appear in exactly one `opens_clues` in section 3, with matching `available_at_stage`? (V12, K9)
3. Is the opening matrix in 1.3 equal to the union of the booklets' opening section 7 columns, with every K/U/I sourced, reasoned or inferred and correctly timed? (K7, K14)
4. Does each `trigger_conditions` test only state recorded at an earlier checkpoint, with absent-record handling, and never reference an `END-nn`-judged objective? (K16)
5. Are `priority` values distinct positive integers from 1, with an unconditional fallback row guaranteeing exactly one selected ending? (V14, K16)
6. Does every ending list at least one `resolved_objectives`, and does every `OBJ-nn` appear in at least one ending? (K16)
7. Does table 7.3 contain one row per objective, with copied criteria, `ST`/`END` handling, and a concrete support citation or explicit `unmet` reason? (V8, K16)
8. Are the fixed `winner_ids` consistent with the stated player-success policy for every terminal state selecting each ending, with any empty list explained in `closing_points`? (K16)
9. Can every `success_criteria` be judged yes/no from a named recorder and observation? (V8, K16)
10. Is at least one clue only assemblable through player exchange? (B5)
11. Does this guide contain private information that belongs only in one player's booklet, or player-facing DM metadata such as `essential`/`fallback_clue_id`? (K8, K14)
12. Do the ten `input_echo` rows match the user input exactly, including `players`? (V16)
