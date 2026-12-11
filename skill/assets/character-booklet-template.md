---
asset: character-booklet-template
owner: P3
version: 0.3
aligned_with: skill/references/canonical-facts-schema.md (§6, §7, §8, §9, §13, §20)
---

## Purpose

Generate one character booklet per player. With `players` = 4/5/6, copy this template N times; `character_id` runs `C1…CN`, one-to-one with `player_seat`.

A booklet serves exactly one player: it must tell that player who they are, what they want, what they may say, and what they must never say — but it must **not** tell them the truth.

## Three prohibitions before filling

1. **Never write the text of `F-01` (`central_truth`) into a booklet.** Only `F-id` references and the character's *partial understanding* (which may be wrong or incomplete) are allowed. Writing the truth destroys the game's information asymmetry and fails check K8.
2. **Every `known` entry needs a source.** The source must be one of `K:EV-nn`, `K:CL-nn`, `K:C#@ST-nn`, `K:L-nn`, `K:public`. A knowledge claim without a source fails K7.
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
| C{{x}} | {{what others believe}} | {{what is actually the case}} | {{yes / no}} | {{the concrete point of friction}} |

Rules:

- Cover every other character, none omitted. The CFT `REL` table is fully directed (n×(n−1) rows); this booklet takes n−1 of them, and the reverse edge **must exist in the other character's booklet** (K6).
- `knows_true_nature` is `yes` or `no` only. `no` means this character's understanding stays at `public_relation`; any later change of understanding must be scheduled in a `CL-nn` or `EV-nn`, never improvised.
- `tension` names something concrete: an object, a debt, a promise, a fear. "Complicated relationship" is not acceptable.

## 4. Private information `private_information[]` — **required, ≥2 rows**

| `fact_id` | `content` | `others_know` | `disclosure_value` |
|---|---|---|---|
| F-{{nn}} | {{what I know but have not made public}} | {{who else knows}} | {{favourable / harmful / neutral}} |

Three fields, three distinct jobs — keep the boundary clear or rows will be duplicated:

- `known[]` answers "what do I know" — for consistency checking ("how could they know this").
- `private_information[]` answers "should I say it" — for play ("when do I play this card").
- `secrets[]` answers "what am I hiding" — exposure has a real cost.

The same `F-id` may appear in both `known` and `private_information`; that is intentional, not duplication.

`disclosure_value` uses the English enumeration only.

## 5. Secrets `secrets[]` — **required, ≥1 and ≤3 rows**

| `secret_id` | `content` | `secret_type` | `kept_from` | `exposure_consequence` | `revealed_at` | `protects` |
|---|---|---|---|---|---|---|
| SEC-{{nn}} | {{what is hidden}} | {{actively_hidden / unaware / revealed_later}} | {{C ids / public}} | {{what I lose if exposed}} | {{ST-nn / never}} | {{F-nn or L-nn}} |

- `actively_hidden`: I know I am hiding it and actively cover it up.
- `unaware`: I do not yet realise this is a secret — reserved for a later twist.
- `revealed_later`: I plan to disclose it at a stage; `revealed_at` must name an existing `ST-nn`.
- `protects` must reference a fact or a lie. A secret that protects nothing is noise; delete it (V6).
- A secret is not a lie: concealment is `SEC`, a false statement is `L`. Never merge them.

## 6. Objectives `objectives[]` — **required, one `primary` + 0–2 `secondary`**

| `objective_id` | `text` | `priority` | `success_criteria` | `judged_at` | `conflicts_with` |
|---|---|---|---|---|---|
| OBJ-{{nn}} | {{what I want}} | {{primary / secondary}} | {{who observes what, when}} | {{ST-nn / END-nn}} | {{OBJ-nn}} |

`success_criteria` must pass three questions; all three must be answerable:

1. Can it be answered yes/no?
2. Who observes it, at which stage?
3. Does it require reading the player's mind? (If yes, rewrite.)

Bad: "hopes to be understood by everyone" — unjudgeable.

Good: "at the end of the accusation phase, at least two other players publicly state they believe my account" — judgeable.

`judged_at` is required: without a judging point the objective hangs at settlement (K16).

Objectives are independent of the truth: a character can win without solving the case.

## 7. Knowledge boundary — **required, all three lists, cell grammar copied from the matrix**

### 7.1 `known[]` — what I confirm I know

| `fact_id` | `how_learned` | `certainty` |
|---|---|---|
| F-{{nn}} or L-{{nn}} | {{K:EV-nn / K:CL-nn / K:C#@ST-nn / K:L-nn / K:public}} | {{confirmed / suspects}} |

`how_learned` must be exactly one of these five, never free text:

- `K:EV-nn`: directly saw or heard that event
- `K:CL-nn`: holds or has seen that clue
- `K:C#@ST-nn`: told by that character at that stage (recorded)
- `K:L-nn`: knows the claim of that lie (may believe it or merely have heard it)
- `K:public`: public knowledge from the start

These are parallel states, not a progression: a character can be `K:L-01` (believes a lie) while being `U` on the truth. That combination is the point of the deception register.

### 7.2 `unknown[]` — what I confirm I do not know

| `fact_id` | `why_unknown` |
|---|---|
| F-{{nn}} | {{U:absent / U:concealed / U:no_access / U:not_told}} |

- `U:absent`: not present when it happened
- `U:concealed`: actively hidden from me
- `U:no_access`: no route to the evidence exists
- `U:not_told`: others chose not to tell me

### 7.3 `knowable_by_inference[]` — what I could infer but have not confirmed

| `fact_id` | `inference_chain` | `needs_evidence` |
|---|---|---|
| F-{{nn}} | {{from known A and B, C follows}} | {{I:CL-nn}} |

This list is the solvability insurance: players can approach the truth by reasoning without direct evidence. If no inference chain can be written, the conclusion is currently unsolvable.

## 8. Must conceal `must_conceal[]` — **required, ≥1 row**

| `fact_id` | `from_whom` | `if_exposed` |
|---|---|---|
| F-{{nn}} | {{from whom}} | {{what I lose if it comes out}} |

If this character is the responsible party (`F-02` points to them), `F-01` must appear in this table and must never appear in `public_identity`, `opening_line`, or `background` (K8 checks exactly this).

## 9. Reasons to interact `reasons_to_interact[]` — **required, n−1 rows**

| `target_id` | `reason` | `urgency` |
|---|---|---|
| C{{x}} | {{why I must approach them}} | {{opening / midgame / forced}} |

- `opening`: must talk at the start or play stalls
- `midgame`: becomes necessary mid-game
- `forced`: only talks when cornered

One row per other character; a missing row risks a sidelined player (B5, "is any player largely irrelevant").

`reason` must be concrete ("I know they hold X"), never "we have a history".

## 10. Alibi `alibi` — **conditionally required**

Trigger: this character has disputed movement within 60 minutes around `F-07` (incident time). Otherwise omit the whole section; no empty table.

- `claimed_time`: {{the time I claim}}
- `claimed_location`: {{the place I claim}}
- `claimed_with`: {{who I claim to be with}}
- `is_true`: {{true / false}}
- `if_false_reason`: {{SEC-nn or L-nn}}

When `is_true = false`, `if_false_reason` must point to one of two registers:

- `SEC-nn`: the false alibi is itself a concealed secret, already registered in the secret table;
- `L-nn`: the false alibi is an independently fabricated lie with its own row in the lie register.

If neither can be named, this is an accidental contradiction, not a designed lie, and K10 rules FIX.

## 11. Opening line `opening_line` — **optional, ≤30 words**

One sentence to help the player open in round one. Must not leak anything in `must_conceal` (K8).

---

## Pre-delivery self-check (answer yes/no; any "no" must be fixed; check IDs in parentheses)

1. Does this booklet contain any fact absent from the CFT? (K1)
2. Is every `how_learned` one of the five K notations? (K7)
3. Does the text of `F-01` appear anywhere in this booklet? (K8)
4. Does every `relationships` row have its reverse edge in the other booklet? (K6)
5. Does every objective have `judged_at` and a judgeable `success_criteria`? (K16)
6. Does every `protects` reference an existing `F-id` or `L-id`? (V6)
7. When `alibi.is_true = false`, does `if_false_reason` name a `SEC` or an `L`? (K10)
8. Is there at least one `reasons_to_interact` row for every other character? (B5)
9. As the player holding this booklet, do I know whom to approach next?
