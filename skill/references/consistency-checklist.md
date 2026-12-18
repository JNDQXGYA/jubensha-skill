---
asset: consistency-checklist
owner: P2
version: 0.3
status: active
used-by: skill/SKILL.md (final stage)
---

## 0. What this file is

This is the mandatory final pass of the Skill. It runs **after** the host guide, every character booklet, every clue card and the final solution exist, and **before** the package is output.

Compare the documents with the filled Canonical Facts Table (CFT) defined in `references/canonical-facts-schema.md`. Each check needs evidence.

## 1. How to run the pass

Inputs, in this order:

1. the full filled CFT and its digest (`canonical-facts-schema.md` §16);
2. the host guide;
3. the character booklets (one at a time);
4. the clue cards and their system list;
5. the final solution.

Run the checks in four passes, and finish each pass before starting the next:

| pass | checks | question |
|---|---|---|
| A — facts | K1–K3 | is there one truth, one time, one mechanism? |
| B — world | K4–K6 | can the events, locations and relationships coexist? |
| C — information | K7–K11 | who knows what, who could know it, and what is deliberately false? |
| D — output | K12–K17 | is the game solvable, complete, cross-consistent, and correctly ended? |

Output one row per check:

| check | result | evidence | action |
|---|---|---|---|
| K1 | PASS | F-01; host §1.1 quote; solution quote | — |
| K7 | FIX | {{CFT clue release ID; booklet knowledge source and premature use}} | A: {{affected booklet; K7 and affected related IDs}} |

Rules for the table:

- Use `PASS` only when every applicable criterion in §2 is met. Use `FIX` for a failed criterion, missing input or insufficient evidence.
- For each result, cite the relevant CFT IDs or registry rows and the document sections or fields compared. Cite both sides of each cross-document comparison, including all relevant documents for K16–K17. Quotes are optional and limited to 20 words per document. When evidence is missing, name the expected source and what is absent.
- For `FIX`, record the repair class, target and re-run IDs. For `PASS`, leave `action` empty or use an em dash.

## 2. The checks

Use the following table for the verdict and §3 for all re-run scopes. A failed pass criterion or missing evidence is a FIX. In the last column, A always includes the named check and any affected related checks. B always re-runs K1–K17. D re-runs the checks that use the changed rows or documents, including the original failed check. C verifies a registered deception under K10 and preserves its claim.

| Check ID | Evidence to Compare | Pass Criterion | Fix Target and Re-run Scope |
|---|---|---|---|
| K1 | CFT `F-01…F-08`, supporting `F`, `L` and `OBJ` rows against host §§1.1–1.2, solution, booklet claims and card `supports_fact`. | Host copies the fact rows; all sources preserve one truth, including responsibility, method and motive. Factual assertions trace to CFT facts, and attributed false claims and beliefs follow K10 and K15. Card references resolve to valid facts or objectives. | A: align host, solution, booklet or card, then K1 and affected checks. B: reconcile contradictory CFT facts and run all. D: register a required missing fact and re-run affected checks. |
| K2 | `F-07`, `EV.event_time`, applicable `L` rows against booklet alibis, card timestamps, host §§1.2 and 5, and solution. | One absolute incident time anchors relative times. Times agree for the same event, with registered lies treated as claims. | A: fix the drifting booklet, card, host or solution, then K2 and affected checks. B: reconcile incident time or event times and run all. |
| K3 | `F-06`, `EV.observable_action` and clue observations against cards, booklet alibis, host events and solution reconstruction. | All traces and movements fit the mechanism and timeline. Each reconstruction step has support in observable events or evidence. | A: remove a stray trace or fix the reconstruction, card, booklet or host, then K3 and affected checks. B: repair an inconsistent mechanism and run all. D: register required missing evidence and re-run affected checks. |
| K4 | `EV` chronology, locations and participants, `ST.opens_events` and durations, and IN playtime against host §§2–5 and solution timeline. | Backstory has strict chronological order and feasible travel. In-game triggers order events coherently and stage durations fit playtime. | A: align host or solution, then K4 and affected checks. B: repair impossible CFT events, triggers or durations and run all. |
| K5 | `EV` participants and locations, clue-object locations in `EV`/`GF` against `CL.trigger_condition` and `CL.observable_layer`, `F-07…F-08`, `SEC` and `L` against booklet alibis, host starting positions and events. | Each character has one location at a time, and each clue object sits in one recorded location. Every clue trigger or observation that names a place matches the object's latest `EV` location, and any move is a recorded event. True alibis match the events; false alibis trace to registered claims. | A: fix booklet alibi, host position or clue location, then K5 and affected checks. B: repair impossible CFT locations and run all. |
| K6 | `C`, directed `REL`, `K`, `CL` and `EV` against booklet relationships and host knowledge or disclosures. | Both directions exist for each pair, with `n−1` entries per booklet. Relations, concrete tension and knowledge match the CFT within each player's boundaries. | A: restore omitted or drifting booklet or host entries, then K6 and affected checks. B: reconcile conflicting CFT relationships and run all. D: fill a missing required edge and re-run affected checks. |
| K7 | `K`, `EV`, `CL`, `ST` and `L` against booklets' three knowledge lists, host §1.3 and scheduled disclosures. | The opening snapshot and later transitions satisfy schema §13. Every K/U/I entry has its source, reason or inference chain. Host and booklet opening entries agree within player boundaries. | A: fix the booklet or host source, state or timing, then K7 and affected checks. B: correct an inconsistent CFT matrix or schedule and run all. D: supply a required missing source and re-run affected checks. |
| K8 | `F-01…F-08`, `K`, `SEC`, `REL` and `CL.observable_layer` against all distributed booklet and card text, opening lines and host read-aloud or release instructions. | Public text respects the opening and release boundaries. Each private copy reveals only authorized information for its holder and time; `F-01` appears in a booklet only as a permitted ID reference. Cards expose the observation layer only. | A: redact or rewrite the leaking booklet, card or host instruction, then K8 and affected checks. B: repair a wrongly public CFT entry and run all. |
| K9 | `CL.available_at_stage`, `trigger_condition`, `accessible_to`, `ST.opens_clues` and `K` against host release and stage tables, card list and booklet clue sources. | Each clue opens in exactly one stage; every stage opens at least one. IDs, release triggers and eligible recipients agree. Each claimed acquisition has a valid source, and occurs after opening and trigger. | A: fix host release, card or booklet, then K9 and affected checks. B: reconcile conflicting CFT release data and run all. D: fill missing release or ownership data and re-run affected checks. |
| K10 | `L`, `SEC`, `F`, `CL` and `ST` against conflicting claims in booklets, cards, host and solution. | Each false claim matches a registered speaker, claim and truth reference. Each registered lie has an obtainable exposure path before adjudication. The host and solution preserve attribution and can explain the truth. | C: verify K10 and preserve the claim. A: correct unregistered document drift or a missing document route, then K10 and affected checks. B: repair an invalid CFT path and run all. D: supply missing exposure facts and re-run affected checks. |
| K11 | Red-herring and reliability entries in `CL`, `F-01`, `EV`, and cross-checks against cards and their list, host releases and solution explanation. | Each red herring has a plausible false inference and an explanation compatible with the timeline. Cross-checks resolve the ambiguity; at most one third of clues are misleading or deliberately false combined, and at least one is reliable. | A: align the card, host or solution, then K11 and affected checks. B: repair incompatible CFT clues or balance and run all. D: fill missing required clue evidence and re-run affected checks. |
| K12 | `F-01…F-08`, supporting facts, `CL` access and fallback data and `ST` against cards, host release routes and solution deductions. | Every core fact has obtainable reliable or incomplete support. Every essential clue has a clearer fallback on an independent route, and two independent routes support the central truth. No essential conclusion relies on inaccessible evidence. | A: fix a missing or drifting route in a generated document, then K12 and affected checks. B: repair an unusable CFT design and run all. D: add missing clue evidence and re-run affected checks. |
| K13 | `F-01…F-08`, supporting facts, `EV`, `L` and `CL` against solution, player evidence and host releases. | The solution states the truth, party, motive, method, time, place and order, explains all major and essential clues, and derives every necessary conclusion from obtainable evidence and registered facts. | A: restore the missing or drifting solution section, then K13 and affected checks. B: repair inconsistent canonical proof and run all. D: supply missing facts and re-run affected checks. |
| K14 | `C`, `REL`, `SEC`, `K`, `OBJ`, `ST`, `EV` and `CL` against booklet entries and host §§1–5 and 7. | Shared names, IDs, relationships, times, claims, release rules and objective tests agree. Secrets relied on by the host have matching booklet references where the holder is authorized. DM-only contents stay out of player copies. | A: fix the drifting host or booklet, then K14 and affected checks. B: repair conflicting CFT data and run all. D: fill missing required facts and re-run affected checks. |
| K15 | `F`, `EV`, `L`, `SEC` and `K` against booklet event accounts and the solution reconstruction. | Booklet facts agree with the solution. Differences have an explicit CFT basis as deliberate deception, concealed information or a sourced false belief. | A: fix the drifting booklet or solution, then K15 and affected checks. B: reconcile contradictory CFT facts and run all. D: register missing required facts and re-run affected checks. |
| K16 | `END`, `OBJ`, `C`, `F-01…F-08`, `ST`, `CL` and recorded disclosures against host §7, booklet objectives and solution. | Every allowed terminal state selects one of two to four reachable endings and settles every objective and player from the record under schema §§9 and 12. Triggers preserve the truth; priorities, fallback, objective evidence and fixed winner IDs agree. | A: fix booklet objectives, host rule or settlement, or solution drift, then K16 and affected checks. B: repair inconsistent or unjudgeable CFT design and run all. D: fill a missing required fact or rule and re-run affected checks. |
| K17 | IN `theme_items` and `TA` against host, booklet, card and solution uses. | All three inputs have consistent, concrete roles. At least two roles are structural and cite real CFT fields. | A: align the drifting host, booklet, card or solution, then K17 and affected checks. B: repair unusable structural roles and run all. D: fill missing theme facts or mappings and re-run affected checks. |

### A2 coverage

| A2 dimension | Checks |
|---|---|
| Central truth | K1, K13, K16 |
| Incident timing | K2, K4, K5 |
| Method and mechanism | K3, K12, K13 |
| Character locations | K4, K5 |
| Relationships | K6, K14 |
| Knowledge | K7, K9 |
| Information boundaries | K7, K8, K14 |
| Clue ownership | K9, K12 |
| Deliberate lies | K10, K15 |
| Red herrings | K11, K13 |
| Solution self-containment | K12, K13 |
| Booklet–host guide consistency | K14 |
| Booklet–solution consistency | K15 |
| Theme consistency | K17 |
| Ending adjudicability | K16 |

The notes below describe how to collect the evidence for the table.

### K1 — One central truth

Start with the literal copies in host §§1.1–1.2. Trace claims in the solution, booklet `private_information` and card metadata to their supporting rows. Treat `must_conceal` references as private obligations. Follow K10 for the claims characters deliberately make.

### K2 — Incident time

Resolve relative expressions to one clock and day anchor. Check card `observable_layer` and `card_text` against the time of the event they describe. Keep the claimed time of each registered false alibi separate from the verified time.

### K3 — Method and mechanism

Walk the reconstruction in order. Connect each step to a visible trace or observable action and check that it is feasible in the setting.

### K4 — Event order and feasibility

Read backstory in clock order and in-game events in trigger order. Compare the travel window between consecutive locations and sum the host guide's stage durations.

### K5 — Character locations

Group events by participant and look for simultaneous location claims. For each applicable alibi, check `claimed_location` and `claimed_with` together, and follow K10 for false alibis.

### K6 — Relationships

Compare both directed edges without assuming symmetry. Read `knows_true_nature` against the opening matrix. Check that later revisions have a scheduled clue or event and that withheld relation details remain DM-only until disclosure.

### K7 — Knowledge and its sources

Check the opening column against `known[]`, `unknown[]` and `knowable_by_inference[]`. For later claims, verify that the generated schedule and document conditions require the source to occur first. For `K:L-nn`, cite the lie row and encounter. For `I`, trace both the needed evidence and the inference chain.

### K8 — Information boundaries and leaks

Review materials as the player receives them. Read `public_identity` and `opening_line` for `must_conceal` content. Inspect private and relational text for unreleased secrets, other roles' private information and paraphrases of the full truth. Check that only `card_text` goes to the recipient and carries no clue interpretation or DM metadata.

### K9 — Clue ownership and availability

Match release rows by `clue_id` and distinguish opening eligibility from acquisition. Route conditional and later receipts through the host release notes. A booklet's opening `known[]` needs an opening source and may not assert receipt for every eligible character.

### K10 — Deliberate lies versus errors

Trace a false alibi through `if_false_reason` and a false card through `if_false` and `cross_check_with`. For each registered claim, verify that the scheduled exposure clue is obtainable before adjudication and actually refutes it. A recorded false belief states what the character believes and requires evidence for that belief.

### K11 — Red herrings

Trace each `herring_compatibility` explanation and its cross-checks to events and releases. For the reliability limit, count distinct clue IDs in the complete system list.

### K12 — Solvability

For each essential clue, trace `fallback_clue_id` to a clearer observation available by a separate route if the first clue is missed. Check that an incomplete clue's needed cross-check can be obtained and that routes to essential conclusions work before adjudication.

### K13 — Final solution completeness

Read the solution on its own, then follow each deduction back to the clue and its release path. A host-only explanation may summarize the proof; every necessary premise needs an obtainable source.

### K14 — Booklets against the host guide

Read the shared rows alongside each other. Verify referenced secret and objective IDs by holder; inspect the booklet to confirm the truth table, ending table and unauthorized character information remain in DM material.

### K15 — Booklets against the final solution

Compare assertions about each shared event. Cite the deception record for a false assertion or cite the record of what the character believes. Use a secret row to explain concealment, with K10 governing any associated false claim.

### K16 — Endings and objectives

Group terminal states by trigger and objective outcomes. Check a reachable state for each ending, overlap when allowed, and the state with none of the specific triggers. Walk host §7 in order: select by `priority`, evaluate each `success_criteria` at `judged_at` using the record, then verify `winner_ids` against `winner_rule` and the recorded results throughout the state groups.

### K17 — Theme consistency

For each `TA` row, follow `carried_by_field` to its actual role in the game. Use the host input echo to confirm the mapping includes all three requested items.

## 3. Repair classes

Classify every `FIX` before touching anything.

| class | situation | action |
|---|---|---|
| **A — document defect** | the CFT is right; a generated document drifted | repair the affected sections from the CFT; re-run the failed checks and all affected related checks |
| **B — fact defect** | the CFT is inconsistent or unusable | correct the CFT, revalidate affected gates, refresh the digest and regenerate all dependent documents; re-run K1–K17 |
| **C — registered deception** | a false claim matches a registered `L`, including a linked false alibi or a `deliberately_false` clue | verify the claim and its exposure path under K10 and preserve the intentional statement; if the path fails, classify that defect as A, B or D and use its re-run scope |
| **D — missing fact** | a required fact or registry detail is absent from the CFT | append the missing fact with the next free ID where applicable or complete the missing registry entry; update dependent tables, refresh the digest if affected, revalidate affected gates, regenerate affected documents and re-run related checks |

Use §2's evidence columns to identify checks affected by each changed fact, field or document section. Re-run their union if multiple repairs occur. For example, a changed booklet clue source may affect K7, K8, K9 and K14. A valid Class C discrepancy can be cited as evidence for PASS once K10 verifies it.

## 4. Iteration rule

- After the initial pass, allow up to two repair rounds and apply each class's re-run scope. Carry forward unaffected PASS rows.
- If a FIX remains, simplify the design within the input constraints and schema gates, regenerate from the affected stage and run K1–K17 once more.
- Output the game only when all 17 rows are PASS. Keep the evidence table and any unresolved FIX rows in the QA output.

## 5. Output table

```
| check | result | evidence | action |
|---|---|---|---|
| K1 | PASS | F-01; host §1.1: "…"; solution: "…" | — |
| K2 | PASS | {{CFT incident and event IDs; matching host, booklet, card and solution locations}} | — |
| … | … | … | … |
```

Ship only when every row is `PASS` and the `action` column is empty.

## 6. Block to paste into SKILL.md

P1 has placed this block at Stage 7 of SKILL.md. Keep the file names exactly as written.

```
## Stage 7 — Consistency pass (mandatory, no output before it passes)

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
```

P1 integration points:

- In SKILL.md Stage 7, this block is run alongside an Input Constraint Gate. Both reviews share the same two repair rounds and the single final simplification; Class B always reruns all 17 checks (SKILL.md Stage 7).

- Confirm the final stage number and place the QA table before game output. Keep CFT, QA evidence and clue metadata in DM-facing material.
- Pass the full CFT and the generated documents into the final stage. Use the digest handoff in schema §19/§21B: the §16 digest at every generation stage, the full CFT at final QA.
- Preserve the P3 field names. Align the template instructions with §13: clue eligibility alone does not populate opening `known[]`, and observation is one of several valid knowledge sources. The host's full matrix stays DM-only; player copies carry only authorized entries and text.
- Carry §12's fallback, priority and fixed winner rules into host §7. Ensure the DM records the observations and checkpoint results used in `settlement[]`.

## 7. Context strategy

- Read the full CFT, then review one document or section at a time as needed. Use the digest for orientation and the full registry rows as evidence.
- Compare shared rows side by side, and read the relevant prose where it makes factual claims or could leak restricted information.
- Pre-play QA checks authored conditions and possible terminal states. It uses the DM's recording instructions for conditional transitions and adjudication. Actual receipts, choices and settlements are recorded during play.
- For a tight context budget, retain the CFT and document citations across batches. Finish each pass after collecting all required comparisons.

## 8. Anti-patterns (automatic FIX)

- "Check that everything is consistent." — not a check; K1–K17 are.
- Editing a sentence so a contradiction disappears, without touching the source of the error.
- Editing the CFT to match a generated sentence.
- "Correcting" an `L` row, a false alibi or a `deliberately_false` clue into the truth.
- Inventing a fact to close a gap instead of registering it (class D).
- Marking a check `PASS` without source citations and the required comparisons.
- Running the pass before all documents exist.
- Checking only the solution and not the booklets.
- Treating a missing document as `N/A`.

## 9. Seeded-defect validation (run once before v0.1)

Plant three defects in a scratch copy and confirm the pass catches each one:

| defect | planted in | expected catch |
|---|---|---|
| a booklet gives an unregistered alibi time that contradicts the CFT | booklet `alibi` | K2 (and K5 if the location also conflicts) |
| one character knows a fact with no `EV`/`CL` source | booklet `known[]` | K7 |
| an essential clue has no fallback and only one access path | clue system list | K12 (and K9 if the access path is missing) |

Record the observed catches and citations in the Q6 evidence when this validation is run.
