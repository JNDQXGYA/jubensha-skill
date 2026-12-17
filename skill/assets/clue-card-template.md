---
asset: clue-card-template
owner: P3
version: 0.4
aligned_with: "skill/references/canonical-facts-schema.md v0.2 rules (LHL-P2 revision); §8, §10, §13, §20"
---

## Purpose

Turn the clue system into two artefacts:

1. **Single-card template** (section 1): one card per clue, printable and handed directly to players;
2. **System register** (section 2): the summary table of all clues, for the DM and the consistency pass.

## Three prohibitions before filling

1. **`observable_layer` contains only what the senses register.** "A torn star-chart fragment lies on the desk, creased at one edge" passes; "this shows someone tried to hide the coordinates" fails. The second is interpretation — the players' job.
2. **Every clue with `essential = yes` must register a `fallback_clue_id`.** If players miss an essential clue, the game becomes unsolvable (K12). The fallback is not redundancy; it is a fuse.
3. **Every red herring must state `herring_compatibility`.** A red herring incompatible with the true timeline is not misdirection; it is a contradiction (K11).

## Fill order

**Identity → observable layer → release → function → truthfulness → verification → card text.**

Decide what the clue proves before deciding what it looks like. The reverse order produces beautiful objects that support no conclusion anywhere in the game.

---

## 1. Single-card template (one per clue, id `CL-{{nn}}`)

### 1.1 Identity — **required**

- `clue_id`: CL-{{nn}}
- `clue_name`: {{≤6 words}}
- `carrier_type`: {{object / testimony / scene / record}}

`carrier_type` determines how players obtain it: `object` by searching, `testimony` by talking, `scene` by observing, `record` by reading. At least one of each kind must exist, or play collapses into pure searching (V10).

### 1.2 Observable layer `observable_layer` — **required, ≤40 words**

{{What the player directly sees, hears, reads, or touches. No causation, no judgment, no emotion words.}}

### 1.3 Release — **required**

- `available_at_stage`: ST-{{nn}}
- `trigger_condition`: {{search point / event / NPC / handed over}}
- `accessible_to`: {{public / C{{x}},C{{y}} / requires trade}}

These three fields define only the **opportunity** to obtain the clue. `accessible_to` names who is eligible; it does not mean they already know it. A character gains `K:CL-nn` only when the clue is actually received or seen after `available_at_stage` opens and `trigger_condition` fires; the DM records actual receipt in the play record. A clue released later must not appear as an opening `known[]` row unless it is a guaranteed opening handout (K9).

### 1.4 Function — **required**

- `supports_fact`: {{F-{{nn}} or OBJ-{{nn}}}}
- `essential`: {{yes / no}}

`essential = yes` when the clue supports any of `F-01`, `F-02`, `F-04`, `F-05`, `F-06`, `F-07`, `F-08`.

An essential clue also needs a `fallback_clue_id` and at least two independent access paths (different `carrier_type` or different `accessible_to` routes).

A clue may support several conclusions, but never none. A clue with no `supports_fact` is decoration — delete it (V10).

`essential`, `fallback_clue_id`, `cross_check_with`, `if_false` and all release metadata are **DM-only**. The player-facing card carries `card_text` (1.8) and nothing from sections 1.4–1.7.

### 1.5 Truthfulness and reliability — **required**

- `reliability`: {{reliable / incomplete / misleading / deliberately_false}}
- `if_false`: {{for a false clue: the named fabricator, the reason, and the cited `L-nn`}}

| value | meaning | can players detect it |
|---|---|---|
| `reliable` | true and complete | no detection needed |
| `incomplete` | true but missing a key part | gap found by cross-comparison |
| `misleading` | true but points to a wrong conclusion | overturned by a complementary clue |
| `deliberately_false` | knowingly fabricated | must have a discoverable flaw |

`deliberately_false` requires all conditions at once, none optional:

1. A named fabricator (a `character_id`);
2. An `L-nn` row whose `claim` equals this card's content, cited explicitly in `if_false`;
3. At least one clue in `cross_check_with` that can expose it, obtainable before adjudication.

Missing any one makes it an unexposable lie — the players' right to reason is gone (K10).

### 1.6 Red herring — **conditionally required**

- `is_red_herring`: {{yes / no}}
- `herring_compatibility`: {{how it stays compatible with the true timeline}}

Required when `is_red_herring = yes`. State both why it seems to point the wrong way and why it never contradicts the truth.

Passing example: the record places a character somewhere at a time that clashes with the intuition "the culprit was at the scene"; the CFT confirms the character did visit briefly and left — they were only a witness.

Failing example: "this clue is misleading." No compatibility stated means a buried contradiction.

### 1.7 Verification — **conditionally required**

- `cross_check_with`: {{which CL-{{nn}} must be combined to interpret this one}}
- `fallback_clue_id`: {{which CL-{{nn}} substitutes if players miss this one}}

Rules:

- `reliability` of `incomplete` or `misleading` makes `cross_check_with` required.
- `deliberately_false` requires `cross_check_with` as the exposure path (1.5).
- `essential = yes` makes `fallback_clue_id` required; the fallback's `observable_layer` must be more direct than this card's, via a different access path.

### 1.8 Card text `card_text` — **required**

{{The text read aloud or printed on the card, ≤30 words. A restatement of 1.2 only; nothing from 1.4–1.7 and no CFT ids or DM flags.}}

This is the most common failure: the model slips "this clue proves X" into the card and players read the answer directly (K8). `card_text` is a restatement of `observable_layer`, never an explanation of it, and never carries `essential`, `fallback_clue_id`, `L-nn` or `cross_check_with` markers.

---

## 2. System register (all clues, **required**)

Field names match CFT §10.1–§10.2 and §20.3. Long text fields (`observable_layer`, `herring_compatibility`, `trigger_condition`) stay on the per-card form; this register is the sideways scan.

| `clue_id` | `clue_name` | `carrier_type` | `available_at_stage` | `accessible_to` | `supports_fact` | `reliability` | `if_false` | `is_red_herring` | `cross_check_with` | `essential` | `fallback_clue_id` |
|---|---|---|---|---|---|---|---|---|---|---|---|
| CL-01 | … | … | ST-01 | … | F-{{nn}} | reliable | — | no | — | yes | CL-{{nn}} |
| CL-02 | … | … | ST-02 | … | … | incomplete | — | no | CL-{{nn}} | no | — |
| … | … | … | … | … | … | … | … | … | … | … | … |

Total clue count follows CFT §3 ceilings: 4 players 10–12, 5 players 12–14, 6 players 14–16. Beyond that the model drifts mid-generation; cut clues, never checks.

### 2.1 System-level checks (scan the register sideways)

All four must pass:

1. **Coverage**: does every essential fact `F-01…F-08` have at least one `reliable` or `incomplete` clue with a real access path? (K12)
2. **Redundancy**: does every `essential = yes` clue have a `fallback_clue_id` and two independent access paths (different `carrier_type` or different `accessible_to`)? (K12)
3. **Distribution**: does every stage open at least one clue, and does each clue open in exactly one stage (`available_at_stage` ↔ `ST.opens_clues`)? (V12, K9)
4. **Discrimination**: are `deliberately_false` plus `misleading` clues no more than one third of all clues, and is at least one clue fully `reliable`? Above that ratio players conclude nothing can be trusted and fairness collapses (K11).

---

## Pre-delivery self-check (answer yes/no; any "no" must be fixed; check IDs in parentheses)

1. Is every `card_text` a restatement of its `observable_layer`, with no conclusion, CFT id or DM flag slipped in? (K8)
2. Can every clue name the `F-id` or `OBJ-id` it supports? (V10)
3. Does every `essential = yes` clue have a `fallback_clue_id` and two independent access paths? (K12)
4. Does every `deliberately_false` clue name a fabricator, cite its `L-nn` row in `if_false`, and give an exposing `cross_check_with` clue obtainable before adjudication? (K10)
5. Does every red herring state its `herring_compatibility` with the true timeline? (K11)
6. Is there at least one clue of each of the four `carrier_type` values? (V10)
7. Does `accessible_to` describe eligibility only, with actual `K:CL` knowledge recorded on receipt after the stage and trigger, not pre-filled for locked stages? (K9)
8. Is at least one clue only assemblable through player exchange? (B5)
9. Do all four system-level checks in 2.1 pass, with register field names matching CFT §10/§20?
