---
asset: character-booklet-template
owner: P3
version: 0.4
aligned_with: "skill/references/canonical-facts-schema.md v0.2 rules (LHL-P2 revision); §6, §7, §8, §9, §13, §20"
---

## Purpose

Generate one character booklet per player. With `players` = 4/5/6, copy this template N times; `character_id` runs `C1…CN`, one-to-one with `player_seat`.

A booklet serves exactly one player: it must tell that player who they are, what they want, what they may say, and what they must never say — but it must **not** tell them the truth.

## Three prohibitions before filling

1. **Never write the text of `F-01` (`central_truth`) into a booklet.** Only `F-id` references and the character's *partial understanding* (which may be wrong or incomplete) are allowed. Writing the truth destroys the game's information asymmetry and fails check K8.
2. **Every `known` entry needs a source.** The source must be one of `K:EV-nn`, `K:CL-nn`, `K:Cn@ST-nn`, `K:L-nn`, `K:public`, and it must satisfy the timing rules in section 7. A knowledge claim without a valid, timely source fails K7/K9.
3. **Never introduce facts outside the CFT.** If a new fact is needed, register it in the CFT first (next free `F-nn`), then return to this booklet. Do not invent times, places, or relationships on the spot.

## Fill order

Fill the structural sections **0 → 3 → 5 → 6 → 7 → 8 → 9** first, then polish the prose in **1, 2, 11**.

Reason: every structural section maps to a CFT column; filling them first exposes contradictions before prose exists. Writing prose first pushes the model to bend structural fields to fit existing sentences — that is where contradictions come from.

---

## 0. Identity — **required**

- `character_id`: C{{n}}
- `player_seat`: {{1–6}} (same order as `character_id`; never reorder)
- `public_title`: {{how other players address this character}}
- `one_line_role`: {{function in play, not plot summary}}

`public_title` is at most 6 words and must not hint at the truth (never "the culprit").

`one_line_role` states the character's function ("holds the only copy", "is protecting someone", "is suspected by everyone"), matching `one_line_role` in CFT §6.1.

## 1. Public identity `public_identity` — **required, ≤40 words**

- The layer every player may know at the start: identity, role, connection to the incident setting.
- Contains no secret and no private information (checked by K8).

## 2. Background `background` — **required, ≤80 words**

- Only experience directly relevant to the central incident.
- No life-story prose. Every sentence must map to an existing `EV-nn`.

## 3. Relationships `relationships[]` — **required, exactly n−1 rows**

| `target_id` | `public_relation` | `true_relation` | `knows_true_nature` | `tension` |
|---|---|---|---|---|
| C{{x}} | {{what others believe}} | {{what is actually the case, or withheld marker}} | {{yes / no}} | {{the concrete point of friction}} |

Rules:

- Cover every other character, none omitted. The CFT `REL` table is fully directed (n×(n−1) rows); this booklet takes n−1 outgoing edges, and each reverse direction lives in the other character's booklet (K6).
- `knows_true_nature` is `yes` or `no` only. `no` means this character's understanding stays at `public_relation` until a scheduled revelation.
- **Withholding rule for `no` rows:** retain the row and all its fields, but do **not** print the hidden `true_relation` as something this character knows, and do not print a `tension` phrase that reveals it. Render the withheld cell as `[withheld until {{CL-nn / EV-nn / ST-nn}}]`; the hidden values stay in the CFT and host guide until the scheduled clue, event or stage. The revelation must be scheduled in a `CL-nn`, `EV-nn` or `ST-nn`, never improvised (K6, K8).
- `tension` names something concrete the holder may already feel: an object, a debt, a promise, a fear. "Complicated relationship" is not acceptable.

## 4. Private information `private_information[]` — **required, ≥2 rows**

| `fact_id` | `content` | `others_know` | `disclosure_value` |
|---|---|---|---|
| F-{{nn}} | {{what I know but have not made public}} | {{who else knows, by character id or `public`}} | {{favourable / harmful / neutral}} |

Three fields, three distinct jobs — keep the boundary clear or rows will be duplicated:

- `known[]` answers "what do I know" — for consistency checking ("how could they know this").
- `private_information[]` answers "should I say it" — for play ("when do I play this card").
- `secrets[]` answers "what am I hiding" — exposure has a real cost.

The same `F-id` may appear in both `known` and `private_information`; that is intentional, not duplication.

Boundary rules:

- `content` is limited to what this holder is permitted to know at the opening per the knowledge matrix. If the holder is `U` on the fact, it cannot appear here — put it in `unknown[]` instead (K8).
- `others_know` must agree with the opening matrix: list characters with a supported `K` cell, and do not list characters who are `U` or who only hold the same registered lie `L-nn` without the truth.
- `disclosure_value` uses the English enumeration `favourable` / `harmful` / `neutral` only; any Chinese wording is display text, not the field value.

## 5. Secrets `secrets[]` — **required, ≥1 and ≤3 rows**

| `secret_id` | `content` | `secret_type` | `kept_from` | `exposure_consequence` | `revealed_at` | `protects` |
|---|---|---|---|---|---|---|
| SEC-{{nn}} | {{what is hidden}} | {{actively_hidden / unaware / revealed_later}} | {{C ids / public}} | {{what I lose if exposed}} | {{ST-nn / never}} | {{F-nn or L-nn}} |

- `actively_hidden`: I know I am hiding it and actively cover it up.
- `unaware`: I do not yet realise this is a secret — reserved for a later twist.
- `revealed_later`: I plan to disclose it at a stage; `revealed_at` must name an existing `ST-nn`.
- `protects` must reference a fact (`F-nn`) or a lie (`L-nn`). A secret that protects nothing is noise; delete it (V6).
- A secret is not a lie: concealment is `SEC`, a false statement is `L`. Never merge them.
- If this `SEC` backs a false alibi that is also registered as an `L-nn`, set `protects` to that `L-nn` so the two registers link (see section 10).

## 6. Objectives `objectives[]` — **required, one `primary` + 0–2 `secondary`**

| `objective_id` | `text` | `priority` | `success_criteria` | `judged_at` | `conflicts_with` |
|---|---|---|---|---|---|
| OBJ-{{nn}} | {{what I want}} | {{primary / secondary}} | {{binary test: who records what observation}} | {{ST-nn / END-nn}} | {{OBJ-nn}} |

`success_criteria` must be a binary test with an explicit evidence trail:

1. It can be answered yes/no from an observable record, not a mood or a mind-read.
2. It names **who records the evidence** and what observation qualifies by `judged_at` (a public accusation, a handed-over item, a recorded alliance, a clue made public).
3. It states the result when the required evidence is absent or the named checkpoint is skipped: **missing required observation means `unmet`**.

Bad: "hopes to be understood by everyone" — unjudgeable.

Good: "at the end of the accusation phase (`ST-03`), at least two other players' public accusations are recorded as supporting my account; the DM records the count; if fewer than two are on record, the objective is unmet."

`judged_at` rules:

- `ST-nn`: the DM records the yes/no result at that checkpoint and carries it into final settlement.
- `END-nn`: the test is evaluated only if that ending is selected; if a different ending occurs, the objective is recorded `unmet`.
- Every `judged_at` id must exist, and every objective must be able to receive a yes/no result under every allowed terminal state (V8, K16).

`conflicts_with` names real `OBJ-nn` rows; one-way conflicts are allowed and are themselves a design choice. Objectives are judged independently of the truth: a character can win without solving the case.

## 7. Knowledge boundary — **required, all three lists, cell grammar copied from the matrix**

This section is the **opening snapshot**: what the holder knows at the start of play. Do not pre-fill clues, events or tellings that only become available after a later stage opens — those are recorded during play against the host release schedule and become matrix transitions, not opening rows.

### 7.1 `known[]` — what I confirm I know

| `fact_id` | `how_learned` | `certainty` |
|---|---|---|
| F-{{nn}} or L-{{nn}} | {{K:EV-nn / K:CL-nn / K:Cn@ST-nn / K:L-nn / K:public}} | {{confirmed / suspects}} |

`how_learned` must be exactly one of these forms, never free text:

- `K:EV-nn`: this character could and did directly observe that event.
- `K:CL-nn`: this character actually received or saw that clue, after its stage opened and its trigger fired. `accessible_to` alone is only eligibility, not knowledge; a clue not yet released cannot ground an opening `K:CL`.
- `K:Cn@ST-nn`: character `Cn` (the speaker) knew the fact and told this character at stage `ST-nn` (a recorded telling).
- `K:L-nn`: this character encountered the claim in `L-nn` (made it, heard it or believed it). It does **not** establish the referenced `F` fact.
- `K:public`: genuinely shared opening knowledge, or a guaranteed opening handout issued before the character uses it.

`certainty = suspects` marks suspicion, not proof. If there is no confirmed source, place the entry in `knowable_by_inference[]` (7.3) rather than asserting it as known.

These are parallel states, not a progression: a character can be `K:L-01` (believes a lie) while being `U` on the truth. That combination is the point of the deception register.

### 7.2 `unknown[]` — what I confirm I do not know

| `fact_id` | `why_unknown` |
|---|---|
| F-{{nn}} | {{U:absent / U:concealed / U:no_access / U:not_told}} |

Give the reason that applies at the opening:

- `U:absent`: not present when it happened
- `U:concealed`: actively hidden from me
- `U:no_access`: no route to the evidence exists yet
- `U:not_told`: others chose not to tell me

### 7.3 `knowable_by_inference[]` — what I could infer but have not confirmed

| `fact_id` | `inference_chain` | `needs_evidence` |
|---|---|---|
| F-{{nn}} | {{from known A and B, C follows, using only evidence I can obtain}} | {{I:CL-nn}} |

`needs_evidence` names the clue (`I:CL-nn`) that must be obtained for the inference to lock. The chain may use only facts and evidence this character can actually reach; access or inference alone does not confirm the fact. If no chain and no required clue can be written, the conclusion is currently unsolvable.

## 8. Must conceal `must_conceal[]` — **required, ≥1 row**

| `fact_id` | `from_whom` | `if_exposed` |
|---|---|---|
| F-{{nn}} | {{from whom}} | {{concrete cost if it comes out}} |

If this character is the responsible party (`F-02` points to them), or a direct witness to `F-01`, the relevant id must appear here. The booklet gives only the holder's permitted partial knowledge; the full truth stays in DM material until the intended reveal. The concealed id must never appear in `public_identity`, `opening_line`, or `background` (K8).

`if_exposed` states the concrete consequence from CFT §7: a failed objective, an accusation that lands, a broken alliance, or a clue becoming readable.

## 9. Reasons to interact `reasons_to_interact[]` — **required, n−1 rows**

| `target_id` | `reason` | `urgency` |
|---|---|---|
| C{{x}} | {{why I must approach them}} | {{opening / midgame / forced}} |

- `opening`: must talk at the start or play stalls
- `midgame`: becomes necessary mid-game
- `forced`: only talks when cornered

One row per other character; a missing row risks a sidelined player (B5, "is any player largely irrelevant").

`reason` must be concrete ("I know they hold X"), never "we have a history", and must stay inside this holder's knowledge boundary: do not reference facts they are `U` on or another character's concealed secret as if they knew it.

## 10. Alibi `alibi` — **conditionally required**

Trigger: this character has disputed movement around `F-07` (incident time). Otherwise omit the whole section; no empty table.

- `claimed_time`: {{absolute time with day anchor, consistent with `F-07` / `EV-nn`}}
- `claimed_location`: {{the place I claim}}
- `claimed_with`: {{who I claim to be with}}
- `is_true`: {{true / false}}
- `if_false_reason`: {{SEC-nn or L-nn}}

When `is_true = false`, `if_false_reason` must point to one supported register:

- `SEC-nn`: the false alibi is itself a concealed secret, already registered in the secret table;
- `L-nn`: the false alibi is an independently fabricated claim with its own row in the lie register.

Cross-link rule: if the same false alibi has both a `SEC-nn` and an `L-nn`, the secret row's `protects` field must cite that `L-nn`. An `L-nn`-backed alibi must have an exposure clue the DM can release before adjudication (K10).

If neither register can be named, this is an accidental contradiction, not a designed lie, and the consistency pass rules FIX.

## 11. Opening line `opening_line` — **optional, ≤30 words**

One sentence to help the player open in round one. Must not leak anything in `must_conceal` (K8).

---

## Pre-delivery self-check (answer yes/no; any "no" must be fixed; check IDs in parentheses)

1. Does this booklet contain any fact absent from the CFT? (K1)
2. Is every `how_learned` a valid K notation with a source the character could and did use at the right time — actual receipt, not mere `accessible_to` eligibility? (K7, K9)
3. Does the text of `F-01` appear anywhere in this booklet beyond a permitted id reference? (K8)
4. Does every `relationships` row have its reverse edge in the other booklet, with exactly n−1 outgoing rows? (K6)
5. For every `knows_true_nature = no` relationship, is the hidden `true_relation`/revealing `tension` withheld behind a scheduled reveal rather than printed as known? (K6, K8)
6. Does every objective have an existing `judged_at`, a binary evidence-recording test, an explicit `unmet` result for absent evidence or a skipped checkpoint, and a yes/no outcome for every terminal state? (V8, K16)
7. Does every `protects` reference an existing `F-id` or `L-id`, and does a `SEC` backing a registered false alibi link to its `L-id`? (V6, K10)
8. When `alibi.is_true = false`, does `if_false_reason` name a supported `SEC` or `L`, with an exposure path before adjudication? (K10)
9. Is there at least one `reasons_to_interact` row for every other character, using only what this holder can know? (B5)
10. Is section 7 the opening snapshot only, with no clue or telling pre-filled before its release stage and trigger? (K7, K9)
11. Do `private_information[].content` and `others_know` stay within the holder's opening boundary and agree with the matrix? (K8, K14)
12. As the player holding this booklet, do I know whom to approach next?
