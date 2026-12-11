---
asset: host-guide-template
owner: P3
version: 0.3
aligned_with: skill/references/canonical-facts-schema.md (§4, §5, §11, §12, §13, §14, §15, §20)
---

## Purpose

Generate the DM-only host guide. The DM is not a player character: they hold the full truth, pace the stages, release clues, adjudicate branches, and determine the ending.

The guide answers six questions for the DM: what is the truth, what is said when, what to do when players go off-script, how the game ends, who wins, and what must never be done.

## Three prohibitions before filling

1. **The truth sections are copied, never rewritten.** Section 1 reproduces the CFT verbatim — not "in your own words". A paraphrase creates a second source of truth; once the two wordings drift apart, every later document cites a different one (K1).
2. **The DM may adjust pacing, never facts.** DM authority covers "what is released when" and "which branch is taken"; it never covers changing times, motives, or the responsible party.
3. **Every trigger condition must be observable.** "If players seem suspicious" fails; "if at least two players publicly name C2 as a suspect" passes.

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
| `theme_items` | {{the three items}} | TA (theme anchors) | all three present, ≥2 structural |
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
- Every `forbidden_elements` entry gets its own absence check; a blanket "none used" is not evidence.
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
| F-07 | `incident_time` | {{verbatim, absolute time}} |
| F-08 | `incident_location` | {{verbatim}} |

If the CFT has supporting facts `F-09…`, continue below with the same IDs.

### 1.3 Knowledge matrix — **required**

Rows are facts and registered lies; columns are characters. Cell grammar copied from CFT §13.

| `fact_id` | C1 | C2 | C3 | C4 | C5 | C6 |
|---|---|---|---|---|---|---|
| F-01 | {{K:… / U:… / I:…}} | … | … | … | … | … |
| F-02 | … | … | … | … | … | … |
| L-01 | {{K:L-01}} | … | … | … | … | … |

Cells may only take these values:

- `K:EV-nn` directly observed the event; `K:CL-nn` holds or has seen the clue; `K:C#@ST-nn` told by that character at that stage; `K:L-nn` knows the lie; `K:public` public knowledge
- `U:absent` not present; `U:concealed` actively hidden; `U:no_access` no route exists; `U:not_told` others chose not to tell
- `I:CL-nn` inferable once that clue is obtained

This table is compiled from section 7 of every booklet. If a character is marked as knowing something, but no `EV.observable_by` includes them for it, that is a knowledge breach: fix it, never patch it live (K7).

`F-01` may be `K` only for the responsible party or a direct witness, and their booklet must carry it as `must_conceal`, never as public text.

### 1.4 Theme anchors `theme_anchor[]` — **required**

| `theme_item` | `structural_role` | `carried_by_field` | `is_structural` | `use_notes` |
|---|---|---|---|---|
| {{item one}} | {{timeline / clue system / motive / relationships / secrets / solution}} | {{a real CFT field, e.g. F-07, CL.supports_fact}} | {{yes / no}} | {{where it appears, who invokes it}} |
| {{item two}} | … | … | … | … |
| {{item three}} | … | … | … | … |

Rules:

- `carried_by_field` must name a field that exists in the CFT. "Reflected in the story" is not a field.
- At least two rows are `yes`. With only one, the themes are decorative and the design must change (V15).
- The third row, even when `no`, states its concrete use in `use_notes`.

This table is the evidence for "at least two structural roles" — a checkable fact, not a claim in the report. Any inconsistent theme usage can be located to a specific field (K17).

### 1.5 Deception register (quoted) — **required**

The DM must know which statements are designed lies, or they will accidentally confirm one live.

| `lie_id` | `speaker` | `claim` | `truth_ref` | `intent` | `first_told` | `exposed_by` | `believed_by` |
|---|---|---|---|---|---|---|---|
| L-{{nn}} | C{{x}} | {{the false statement, ≤20 words}} | {{F-nn}} | {{protect_self / protect_other / avoid_blame / malice / panic}} | {{ST-nn}} | {{CL-nn}} | {{C ids}} |

Copied verbatim from CFT §8. At least one clue in `exposed_by` must be obtainable by players; an unexposable lie is unfair (K10).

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

- 3–5 stages; durations sum to no more than `playtime_minutes` (V9). Fewer than 3 releases everything at once and leaves no reasoning process; more than 5 will not fit 150 minutes.
- Every stage opens at least one clue; every clue opens in exactly one stage (V12).
- `opens_events` may contain only events with `scope = in_game`.
- `end_condition` is observable: "every player has said they have no further questions" beats "when discussion feels complete".

## 4. Clue release schedule — **required**

| `clue_id` | released at | trigger | delivery form | accessible to |
|---|---|---|---|---|
| CL-{{nn}} | ST-{{nn}} | {{search point / event / NPC / handed over}} | {{where placed / who says it}} | {{public / C{{x}} / requires trade}} |

Rules:

- One-to-one with `opens_clues` in section 3; any mismatch is a contradiction (V12, K9).
- At least one clue can only be assembled through player-to-player exchange, or there is no interaction pressure.
- Every clue with `essential = yes` has at least two independent access paths, so one failed search cannot make the game unsolvable (K12).

## 5. Events `events[]` — **required**

| `event_id` | `scope` | `event_time` | `event_location` | `participants` | `observable_action` | `observable_by` | `establishes` | `branch_effect` |
|---|---|---|---|---|---|---|---|---|
| EV-{{nn}} | {{backstory / in_game}} | {{absolute time}} | {{location}} | {{C ids}} | {{what a camera would record, ≤25 words}} | {{C ids / public / none}} | {{F-nn}} | {{state that may change / —}} |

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
| Asks about an NPC or environment detail | Answer only within clues already released this stage |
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

| `ending_id` | `name` | `priority` | `trigger_conditions` | `resolved_objectives` | `winner_ids` | `closing_points` |
|---|---|---|---|---|---|---|
| END-{{nn}} | {{ending name}} | {{from 1}} | {{recorded state only}} | {{OBJ-nn}} | {{C ids or empty}} | {{3–5 bullet points}} |

Rules:

- 2–4 endings, all sharing `F-01…F-08`. Endings diverge in consequences, never in the truth (V14).
- `trigger_conditions` use only recorded state: revealed clues, public accusations, alliances, achieved objectives, disclosed secrets. No new variables.
- `priority` gives a total order; when several endings match, the lowest number wins, and the guide says so explicitly.
- `winner_ids` may be empty; then `closing_points` must explain why there is no winner.
- Every `OBJ` is resolved in at least one ending; every ending resolves at least one objective (K16).

### 7.2 Decision order `winner_rule` — **required**

Three fixed steps, no skipping:

1. Determine the ending: match `trigger_conditions`, select the unique `ending_id`; on multiple matches take the lowest `priority`.
2. Check objectives: test each `OBJ-nn`'s `success_criteria` and fill table 7.3.
3. Declare winners: per `winner_ids`, stating for each character who succeeded, who failed, and at what cost.

### 7.3 Objective settlement `settlement[]` — **required**

| character | `objective_id` | criterion | `judged_at` | achieved (yes/no) | supported by |
|---|---|---|---|---|---|
| C1 | OBJ-{{nn}} | {{success_criteria verbatim}} | {{ST-nn / END-nn}} | {{verdict}} | {{CL-nn / concrete action}} |
| … | … | … | … | … | … |

This table is the evidence that every player has a stake in the outcome. Without it, "multiple endings" is just three closing paragraphs and personal objectives can never be settled (B5, K16).

## 8. DM fairness lines — **required**

- Never introduce a clue absent from the CFT.
- Never release clues early or late because a player is doing well; pacing follows section 4 only.
- Never reason for the players; answer only "yes / no / cannot determine".
- Never confirm an `L-nn` claim proactively; never expose it proactively either — exposure happens through its `exposed_by` clues.
- Never change a criterion after adjudication.
- If players find an internal contradiction: sections 1.1 and 1.2 (CFT verbatim) prevail; record it live, repair the affected documents afterwards via the change protocol, never patch rules mid-game.

---

## Pre-delivery self-check (answer yes/no; any "no" must be fixed; check IDs in parentheses)

1. Are sections 1.1 and 1.2 verbatim copies of the CFT, with no rewriting? (K1)
2. Does every clue in section 4 appear in exactly one `opens_clues` in section 3? (V12, K9)
3. Does the knowledge matrix in 1.3 equal the union of section 7 across all booklets? (K7, K14)
4. Can every `trigger_conditions` be judged from state recorded earlier in this guide? (K16)
5. Can every `success_criteria` be judged as achieved or not? (K16)
6. Is at least one clue only assemblable through player exchange? (B5)
7. Does every character have a row in the 7.3 settlement table? (K16)
8. Does this guide contain private information that belongs only in one player's booklet? (K14)
9. Do the ten `input_echo` rows match the user input exactly? (V16)
