---
name: jubensha-skill-generator
description: Generate a playable 4–6 player Jubensha from structured input. Freeze canonical facts before drafting and release the game after evidence-based QA.
---

## Purpose and language

Generate a fresh, playable Jubensha from each input. Use the supplied input and bundled Markdown with a general-purpose instruction model of approximately 70B parameters or fewer.

Accept user input in any language. The Skill, references and output templates are in **English**. Write every generated game artifact and the QA evidence in English. This includes booklets, cards, the host guide, the solution, ending descriptions and objective rulings. Write narrative-bearing CFT values in English for verbatim reuse. Keep template field names, CFT IDs and controlled vocabulary unchanged. In the input echo, preserve the submitted values as source data under Schema §15.

## Required Markdown

Paths are relative to this file. Before Stage 1, use these markers to check the five bundled files or their supplied Markdown contents. Report the path and missing or incompatible interface if a check fails, then pause.

| Resource | Call point | Interface to verify |
|---|---|---|
| [Canonical Facts Schema](references/canonical-facts-schema.md) | Stage 1 and fact-dependent stages | Fill order §2, objective and ending rules §§9 and 12, opening and later knowledge §13, digest and V1–V16 §§16–17, shared fields and IDs §20. |
| [Consistency Checklist](references/consistency-checklist.md) | Stage 7 | Four passes and K1–K17 evidence criteria §§1–2, A–D re-runs and bounded repair §§3–4, result table §5 and QA handoff §6. |
| [Character booklet](assets/character-booklet-template.md) | Stage 3 | `character_id`, `secrets[]`, `objectives[]` and all three opening knowledge lists in §7. |
| [Clue card](assets/clue-card-template.md) | Stage 4 | Per-clue `clue_id`, release, reliability and `card_text` in §1, with the system list in §2. |
| [Host guide](assets/host-guide-template.md) | Stage 5 | Opening knowledge and releases, and `endings[]`, `winner_rule` and `settlement[]` in §7. |

Use the schema for facts, timing, audiences and shared fields, the templates for document structure, and the checklist for final verdicts and repairs. Check actual rules and field compatibility, including receipt-based knowledge, an ending fallback and the full Class B recheck. Never import story details from template examples.

## Input contract

| Field | Required | Accepted value | Default if omitted |
|---|---|---|---|
| `theme_items` | Yes | Set 9 exactly: Running Track, Star Chart, Forgiveness | Fixed set, supplied explicitly |
| `players` | Yes | Integer 4, 5 or 6 | — |
| `setting` | No | Free text | a contemporary Chinese boarding high school |
| `genre` | No | Free text | campus mystery |
| `tone` | No | Free text | restrained, emotional-suspense |
| `difficulty` | No | `easy`, `medium` or `hard` | `medium` |
| `supernatural` | No | Boolean `true` or `false` | `false` |
| `playtime_minutes` | No | Positive integer, in minutes | `150` |
| `forbidden_elements` | No | List of free-text exclusions | Empty list |
| `special_requirements` | No | Free text | None |

## Context and state

The full filled CFT is the sole authority. Under Schema §19/§21B, start **each Stage 2–7** by injecting the latest §16 Facts Digest verbatim (at most 400 words). Use it for orientation only. In Stages 2–6 read the full registry records cited by that stage and its active template where applicable. Work from those records and audience permissions, never from memory. Preserve source IDs and document dependencies. Keep the CFT frozen during ordinary drafting. Stage 7 reads the entire CFT and retains citations across batches.

For any CFT change follow Schema §18. Log corrections in place and use the next free ID for a new fact. Revalidate affected facts and gates, refresh the digest as required, update Stage 2 allocations and regenerate every dependent draft. Replace stale documents and evidence before rechecking against the updated CFT. Never mix versions.

## Stage 0 — Input parsing and validation

**Input and reference.** Read the user's structured input and the input contract above.

1. Extract the supported fields and preserve submitted values for the echo. Map clear translations to the contract. Report missing required fields, unknown fields, duplicates, ambiguity and invalid values. Request the fixed theme set if omitted.
2. Apply defaults to omitted optional fields. Check playtime feasibility. Treat `supernatural = true` as permission. Apply default genre conventions within the supplied setting.
3. Split exclusions and special requirements into individual constraints. If constraints cannot coexist, name the conflicting fields and ask for a correction.

**Output and gate.** Carry Normalised Input and an Input Constraint Map with each rule, its source or default, and intended evidence. Repeat Stage 0 on corrected input. Proceed to Stage 1 after both input and dependency checks succeed.

## Stage 1 — Canonical facts construction

Read references/canonical-facts-schema.md.

**Input and reference.** Use the full Schema, Normalised Input and Input Constraint Map. Fill the entire CFT, using `END-nn` and `OBJ-nn` for endings and objectives.

1. Follow §2 through GF, EV, C, REL, SEC, L, OBJ, ST skeleton, CL, ST backfill, K, END, TA and IN. Resolve forward references before validation. Allocate exactly one role per seat and map every input constraint in IN.
2. Under §§8, 10–11 and 13, trace each essential deduction to timely evidence and its required checks and alternatives. Verify that the registries can fill mandatory template content, including permitted private facts for each holder and an evidence route requiring player exchange. Adjust how evidence combines to suit the requested difficulty.
3. **Design and freeze settlement before prose.** Apply §§9 and 12 to OBJ and END. Test each reachable ending, overlaps resolved by `priority`, the fallback and missing observations. Confirm that the same case truth holds, every objective is judgeable at its `judged_at`, and the frozen winner policy agrees with `winner_ids` in each terminal state.
4. Build the §16 digest. Execute V1–V16 in §17 and record evidence or the missing row for each. If a gate or template prerequisite fails, make one correction from the earliest affected fill step, rebuild the digest and recheck. Stop with the failed conditions if the correction fails.

**Output and gate.** Freeze and retain the full CFT, digest, settlement rules and gate results when all gates and prerequisites pass. Hand them to Stage 2 before writing any game prose.

## Stage 2 — Generation planning and fact allocation

**Input and reference.** Use the digest and the frozen CFT, especially §§5–15 and §20.

Map each document to the row IDs it uses and its audience. For each booklet distinguish opening public, holder-only and later information. For clues, link each CL to its ST and supporting EV, L and F/OBJ records. Map the host's release, transition and settlement records. For the solution list the deductions, the clue IDs that support them and their acquisition routes. Keep these links to identify affected drafts during repairs.

**Output and gate.** Carry the allocation and evidence outline with the digest. Verify all required content has a source and audience. Apply the drafting failure rule to failures. Proceed to Stage 3 with a complete plan.

## Stage 3 — Character booklet generation

**Input and reference.** Use `assets/character-booklet-template.md`, the plan, digest and relevant C, REL, SEC, OBJ, K, EV, CL and L rows.

Fill one booklet per `character_id` in seat order. Project `known[]`, `unknown[]` and `knowable_by_inference[]` from the holder's opening column under Schema §13. Require valid, timely sources. Use `K:public` only for knowledge shared by all players at the opening. Source a private opening clue from its actual receipt. Clue eligibility alone gives no knowledge. Record later gains only after actual receipt, observation or disclosure. Use player-safe inference prompts. An encountered lie establishes knowledge of its claim on the L row. Keep other holders' secrets, future revelations and the full matrix with the DM.

**Output and gate.** Verify one complete, source-backed, audience-safe booklet per seat. Retain the separate drafts and source links for Stage 4 and QA. Apply the drafting failure rule if needed.

## Stage 4 — Clue card generation

**Input and reference.** Use `assets/clue-card-template.md`, the plan, digest and the CL, ST, EV, L and supporting F/OBJ rows.

Fill the card and system list from the CL and ST records. Match the scheduled acquisition route, eligibility and reliability to the CFT. Keep metadata in the DM materials and give each recipient only the `card_text` derived from `observable_layer`.

**Output and gate.** Carry the cards and DM list into Stage 5 after verifying coverage by CL ID, consistent release rules and viable required alternatives. Apply the drafting failure rule if needed.

## Stage 5 — Host guide generation

**Input and reference.** Use `assets/host-guide-template.md`, the digest, frozen truth and EV, C, REL, SEC, OBJ, L, CL, ST, END, K, TA and IN rows, plus the booklet and card allocations and their draft summaries.

Use the template's fill order. Copy the canonical truth, timeline and opening K snapshot from the CFT and reconcile shared entries with the drafts. Apply Stage 3's `K:public` rule. Mark the spoiler-safe briefing and use the release schedule even for contingencies. Specify how the DM records actual receipt and checkpoint evidence. Fill host §7 from the frozen END and OBJ rules so the DM selects an ending, settles each objective and announces who succeeded. Leave live outcomes for play.

**Output and gate.** Carry the guide and its release, event and settlement material to Stage 6 after checking cross-references, briefing visibility and all three settlement decisions. Apply the drafting failure rule if needed.

## Stage 6 — Final solution generation

**Input and reference.** Use the §4 GF, §5 EV, §8 L, §10 CL and §11 ST rows, the digest, the evidence outline, card text and the host release rules.

Reconstruct the timeline and truth from frozen facts. Trace each necessary premise to evidence players can obtain before adjudication, citing the relevant clue or other playable source. Explain major clues and how the evidence resolves deception and false leads.

**Output and gate.** Verify the DM-only solution has a complete CFT-backed proof with obtainable premises. Apply the drafting failure rule if needed. Send all complete drafts to Stage 7.

**Drafting failure rule for Stages 2–6.** Correct a plan or document defect once per stage from its sources and repeat its gate. For a fact gap or conflict, allow one return across these stages to the affected Stage 1 step, then revalidate, repeat Stage 2 and regenerate dependent drafts. Preserve the input and retry counts. If a retry is exhausted, report the failed condition and stop. Stage 7 repairs use the Checklist budget when returning to earlier stages.

## Stage 7 — Mandatory consistency QA

Run references/consistency-checklist.md.

Stage 7 implements the Checklist §6 QA handoff as a single QA stage. Apply the block below to the current package, including every booklet, every card and the full clue registry. Section references in the block refer to the Checklist. Apply the input gate below alongside steps 3–7 before any release.

1. Read the full filled Canonical Facts Table (CFT), its digest and
   the rules in references/canonical-facts-schema.md.
2. Read references/consistency-checklist.md and the host guide, booklets,
   clue cards and system list, and final solution.
3. Run K1–K17 in order using §§1–2 of the checklist. Mark missing evidence FIX.
4. Output one row per check: check | result (PASS or FIX) | evidence | action.
   For every row cite the CFT IDs or expected sources and the document fields
   compared. Cite both sides of cross-document checks. For FIX name the
   repair class, target and re-run IDs. Use an empty action or an em dash for PASS.
5. Apply §3. A: repair affected documents and re-run failed and related checks.
   B: correct the CFT, revalidate affected gates, refresh its digest, regenerate
   all dependent documents and re-run K1–K17.
   C: verify the registered deception and its K10 exposure path, preserving
   the claim. If the path fails, apply A, B or D to the path defect.
   D: add the missing fact or registry detail, update dependent tables,
   refresh the digest if affected, revalidate affected gates, regenerate
   affected documents and re-run related checks.
6. Update the table after each re-run and carry forward unaffected PASS rows.
   After up to two repair rounds, if any FIX remains, simplify the design
   within the input constraints and schema gates, regenerate from the affected stage and run K1–K17 again.
7. Output the final game only when all 17 rows are PASS. If any remains FIX,
   output the QA table with the unresolved evidence and actions.

**Evidence and order.** Complete K1–K3, K4–K6, K7–K11 and K12–K17 in sequence. Give each ID an independent verdict under §§1–2. Never skip or merge checks or accept an assertion of consistency as evidence. Use this DM-only §5 table before game output.

| check | result | evidence | action |
|---|---|---|---|

**Input gate.** On the initial review and after every repair round or simplification, verify every Stage 0 map entry, including defaults, against the current package. Record PASS or FIX and concrete document citations per constraint in the DM-only map, separate from the 17 rows. Missing evidence or a mismatch means FIX.

- Count distinct seats and matching booklets against `players`. Trace Running Track, Star Chart and Forgiveness from TA to concrete uses in the game. Verify at least two structural roles with CFT citations.
- Compare setting, genre and tone with the briefing, scenes and booklets. Check difficulty against deduction steps and available hints. Check supernatural permission against the mechanism and narrative. Sum scheduled minutes against `playtime_minutes`.
- Search the entire package for each forbidden element, including paraphrases, and record the sections reviewed and findings. Exclude the source input echo. Cite the actual fulfilment of each special requirement.

**Shared repair and output gate.** For each map FIX identify the affected fact or document, class, target and related K IDs. Apply steps 5–6 and Schema §18 to failures from either review. Combine all re-run scopes per round. Class B always requires all 17 checks. Both reviews share the same two repair rounds and one final simplification within input constraints and schema gates. Do not restart earlier retry budgets. After simplification regenerate and run both reviews in full once.

Release only if all 17 checks and every map entry PASS with evidence and language and audience rules hold. If regeneration or revalidation fails or any blocker remains after the final review, return the QA table and map with unresolved evidence and actions, then stop without the game.

## Output contract

Give the DM a Markdown host guide with overview, clue system list and settlement rules, separate booklets and observation-only cards, and the solution. Distribute the public briefing, each holder's booklet and cards only as authorised. Keep the CFT, digest, QA table, clue metadata and solution DM-only.

For the formal v1.0 run, P6 runs the Skill with P1 present. R8 verifies and archives the result. Use `final/input.md` and `final/generated-game/` for that run. Return the validated Markdown with clear document boundaries for file splitting. Use kebab-case filenames and keep the validated game content intact when packaging.
