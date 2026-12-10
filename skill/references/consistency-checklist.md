---
asset: consistency-checklist
owner: P2
version: 0.1
status: active
used-by: skill/SKILL.md (final stage)
---

## 0. What this file is

This is the mandatory final pass of the Skill. It runs **after** the host guide, every character booklet, every clue card and the final solution exist, and **before** the package is output.

It is not a request to "be consistent". Each check names what to compare, what counts as a pass, and what to do on failure. A check without evidence is a failure.

The pass is mechanical: it compares the documents against the Canonical Facts Table (CFT) defined in `references/canonical-facts-schema.md`, not against the model's memory of the story.

## 1. How to run the pass

Inputs, in this order:

1. the filled CFT and its digest (`canonical-facts-schema.md` §16);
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
| K7 | FIX | C3 `known` cites CL-09, but CL-09 is available at ST-04 and C3 uses it at ST-02 | A |

Rules for the table:

- `result` is `PASS` or `FIX`. `N/A` is not allowed; a check that cannot be evaluated because a document is missing is a `FIX`.
- `evidence` cites IDs (F/EV/CL/SEC/OBJ/ST/END/C) and quotes at most 20 words from the document.
- A `PASS` without at least one citation is invalid. Cross-document checks (K14–K17) need citations from both documents.
- `action` is a repair class from §3.

## 2. The checks

### K1 — One central truth

- **Compare:** `F-01` against the host guide §1.1, the final solution, every booklet's `private_information` and `must_conceal`, and every clue's `supports_fact`.
- **Pass if:** exactly one version of what happened exists; every factual claim about the case resolves to an `F` row; no document introduces a second culprit, a second method, or a second reason.
- **If FIX:** a document contradicts `F-01` → class A (regenerate that document from the CFT). Two incompatible truths in the CFT → class B.

### K2 — Incident time

- **Compare:** `F-07` against every `EV.event_time`, every `alibi.claimed_time`, every time printed in a clue's `observable_layer` or `card_text`, the host guide §1.2, and the solution.
- **Pass if:** the incident has one absolute time; every relative time resolves against it; no document states a different clock time for the same event; alibis are evaluated against the same clock.
- **If FIX:** a document drifted → class A. `F-07` itself is inconsistent with the events → class B.

### K3 — Method and mechanism

- **Compare:** `F-06` against clue `observable_layer`s (physical traces), `EV.observable_action`s, alibi feasibility, and the solution's reconstruction.
- **Pass if:** every trace in the game can be produced by `F-06`; no clue requires a mechanism that is not in `F-06`; the solution does not add a step that was never observable.
- **If FIX:** an unexplained trace → either register the missing fact (class D) and regenerate, or remove the trace (class A). Never leave a trace that "just happens".

### K4 — Event order and feasibility

- **Compare:** the `EV` registry as a whole; `ST.duration_minutes`; travel between `event_location`s; the host guide's stage table.
- **Pass if:** backstory events form a strict total order; every participant can physically be at each event location at that time; in-game events can be triggered in the order the stages allow; stage durations fit `playtime_minutes`.
- **If FIX:** order impossible → class B (the timeline is a fact defect); stage overflow → class A (redesign stages).

### K5 — Character locations

- **Compare:** each character's location per event (`EV.participants` + `event_location`), each alibi's `claimed_location` / `claimed_with`, and the host guide's starting positions.
- **Pass if:** each character has one location per event; no character is in two places at once; every alibi is compatible with the true location unless `is_true = false`; false alibis are registered.
- **If FIX:** contradictory location → class A (regenerate the booklet or the event). If the event itself is impossible → class B.

### K6 — Relationships

- **Compare:** the `REL` edge list against every booklet's `relationships[]`, and against the host guide's knowledge matrix.
- **Pass if:** every ordered pair exists in both directions; each booklet has exactly `n−1` entries; `public_relation` / `true_relation` do not contradict the CFT; `knows_true_nature` matches the knowledge matrix; every `tension` is concrete.
- **If FIX:** missing reverse edge → class A (regenerate the booklet). A relationship that contradicts the CFT → class B if it changes the plot, otherwise class A.

### K7 — Knowledge and its sources

- **Compare:** the CFT knowledge matrix against every booklet's `known[]`, `unknown[]`, `knowable_by_inference[]`, and against the host guide §1.3.
- **Pass if:** every `K` cell has a source (`EV`, `CL`, `C#@ST`, `L`, `public`); every `U` names a reason; every `I` has an inference chain and names the clue it needs; no booklet claims knowledge that the matrix marks `U`; no booklet omits knowledge the matrix marks `K`; the host guide's table equals the union of the booklets.
- **If FIX:** a booklet knows more than its column → class A, unless the matrix is wrong → class B. A knowledge claim with no source is never acceptable.

### K8 — Information boundaries and leaks

- **Compare:** every booklet (`public_identity`, `background`, `private_information`, `secrets`, `opening_line`) and every `card_text` against `F-01`, `F-02`, `F-05`, `F-06`, `F-07`.
- **Pass if:** no booklet contains `F-01` verbatim or states the full truth; no `card_text` contains its `supports_fact` conclusion; `must_conceal` facts do not appear in `opening_line` or `public_identity`; the responsible party's booklet treats its knowledge as a secret, not as narration.
- **If FIX:** a leak → class A (rewrite that section, keep the facts). A leak caused by the CFT marking a fact public that should not be public → class B.

### K9 — Clue ownership and availability

- **Compare:** `CL` registry against the host guide's release table, `ST.opens_clues`, and every booklet's `known[]` / `how_learned`.
- **Pass if:** every clue is opened in exactly one stage; every stage opens at least one clue; no clue is available before its stage; every `accessible_to` character has a matching `known` entry; every `known` entry that cites a clue cites an existing clue that appears in the release table.
- **If FIX:** a clue released in the wrong place → class A (fix the stage table or the booklet). A clue with no owner and no stage → class D or delete.

### K10 — Deliberate lies versus errors

- **Compare:** every statement in every document that contradicts an `F` row against the `L` register, the `SEC` register, false alibis, and `deliberately_false` clues.
- **Pass if:** every contradiction is registered as intentional (speaker, claim, truth, exposure path); every registered lie has at least one obtainable clue that can expose it; no unregistered contradiction exists; no registered lie was "corrected" during repair.
- **If FIX:** an unregistered false statement → class A (either register it as a lie, or correct it). A registered lie with no exposure path → class A or D; an unexposable lie is unfair.

### K11 — Red herrings

- **Compare:** every `CL` with `is_red_herring = yes` against `F-01`, the timeline, and its `cross_check_with` clues.
- **Pass if:** each red herring is consistent with the true events; each states why it misleads and why it remains compatible; `deliberately_false` + `misleading` clues are no more than one third of all clues; at least one clue is fully reliable.
- **If FIX:** an incompatible red herring → class A (redesign the clue); if the incompatibility comes from the facts, class B.

### K12 — Solvability

- **Compare:** the essential facts (`F-01`, `F-02`, `F-04`, `F-05`, `F-06`, `F-07`, `F-08`) against the clues that support them, their `accessible_to`, and their `fallback_clue_id`.
- **Pass if:** every essential fact has at least one `reliable` or `incomplete` clue accessible to at least one player; the central truth has at least two independent access paths; every essential clue has a fallback; no essential conclusion depends on a clue that is never released.
- **If FIX:** a gap → class D (add the missing clue) and regenerate the affected documents. A design with no fair path → class B (redesign the solution or the clue set).

### K13 — Final solution completeness

- **Compare:** the solution against `F-01…F-08`, the `EV` timeline, and every major clue.
- **Pass if:** the solution states the truth, the responsible party, the motive, the method, the time, the location, the event order, and what each major clue proves; it explains every clue marked `essential`; it introduces no fact that is not in the CFT; it does not rely on information available only inside the solution.
- **If FIX:** missing element → class A (regenerate the solution from the CFT). A solution that needs a new fact → class D.

### K14 — Booklets against the host guide

- **Compare:** each booklet's `relationships`, `secrets`, `objectives`, `known`/`unknown`/`knowable_by_inference` and `alibi` against the host guide's §1.3 matrix, §3 stages, §4 release table, §5 events and §7 settlement table.
- **Pass if:** names, IDs, times and relationships match; every clue a booklet claims is in the release table; every secret the host guide relies on exists in a booklet; no booklet contains DM-only material (the truth table, the ending table, other characters' secrets).
- **If FIX:** a mismatch → class A for the document that drifted; if the guide and booklet both follow a wrong CFT, class B.

### K15 — Booklets against the final solution

- **Compare:** each booklet's version of events against the solution's reconstruction.
- **Pass if:** every fact a booklet asserts is compatible with the solution; every discrepancy is either a registered lie (`L`), a registered secret (`SEC`), or a registered false belief; no booklet asserts something the solution proves false without being registered.
- **If FIX:** an unregistered discrepancy → class A (fix the booklet) or, if the solution is wrong, class B.

### K16 — Endings and objectives

- **Compare:** the `END` registry against the `OBJ` registry, the stages, the clue release table and the host guide §7.
- **Pass if:** there are two to four endings; every ending shares `F-01…F-08`; every `trigger_condition` uses only recorded state (clues, accusations, alliances, objectives, disclosed secrets); the priority order is total; every `OBJ` is judged in at least one ending; every character has at least one judgeable objective; `winner_ids` matches the settlement table.
- **If FIX:** an ending that changes the truth → class B. An unjudgeable objective → class A (rewrite the criterion) or class B (redesign the objective).

### K17 — Theme consistency

- **Compare:** the `TA` table against every document that uses a theme item (host guide, cards, booklets, solution).
- **Pass if:** each theme item is used the same way everywhere; at least two are structural and cite a real field; the third has a stated use; no document treats a theme item as decoration only.
- **If FIX:** an inconsistent use → class A (align the document to the `TA` row). If the theme is not actually structural, class B (redesign before output).

## 3. Repair classes

Classify every `FIX` before touching anything.

| class | situation | action |
|---|---|---|
| **A — document defect** | the CFT is right; a generated document drifted | regenerate the affected section from the CFT; keep the facts; re-run only the failed checks |
| **B — fact defect** | the CFT itself is inconsistent or unusable | stop; fix the CFT; regenerate **all** dependent documents; run the full checklist again |
| **C — registered deception** | the discrepancy is an `L`, a false alibi or a `deliberately_false` clue | not a defect; verify the exposure path exists; never rewrite it into the truth |
| **D — missing fact** | a document needs a fact the CFT does not contain | append a new fact with a new ID; fill the dependent tables; regenerate the documents that must cite it; re-run the affected checks |

Do not mix classes. In particular, never use class A to hide a class B problem, and never "fix" class C.

## 4. Iteration rule

- A full pass may repeat **at most twice**.
- After the second pass, if any `FIX` remains, reduce the design rather than patch the prose: merge or delete clues, cut one ending, cut secondary objectives, or simplify the relationship edges.
- Re-run from the affected stage, then run the full checklist once more.
- Never ship a package with an open `FIX`.

## 5. Output table

```
| check | result | evidence | action |
|---|---|---|---|
| K1 | PASS | F-01; host §1.1: "…"; solution: "…" | — |
| K2 | PASS | F-07 21:05; EV-04 21:05; C2 alibi 21:05 | — |
| … | … | … | … |
```

Ship only when every row is `PASS` and the `action` column is empty.

## 6. Block to paste into SKILL.md

P1: paste this block into the workflow as the final stage, after the solution is written and before the package is output. Keep the file names exactly as written.

```
## Stage C — Consistency pass (mandatory, no output before it passes)

1. Read references/canonical-facts-schema.md and the filled CFT.
2. Run checks K1–K17 of references/consistency-checklist.md in order.
3. Produce the result table: check | PASS/FIX | evidence | action.
   Every PASS cites at least one ID; every FIX names a repair class A–D.
4. Repair per class: A regenerate the affected document from the CFT;
   B fix the CFT and regenerate all dependents; C verify the exposure path and leave it;
   D append the missing fact and regenerate the documents that must cite it.
5. Re-run only the failed checks. Repeat at most twice.
6. If a check still fails, simplify the design (fewer clues, fewer endings,
   fewer secondary objectives) and rerun the affected stage.
7. Do not output the game while any row is FIX.
```

## 7. Context strategy

- Read the full CFT once, then one document at a time. Never paste the whole game into one prompt to "look for inconsistencies".
- Use the digest (`canonical-facts-schema.md` §16) for the facts; use the registries for cross-document comparisons.
- K14–K17 are table comparisons: put the two tables side by side and compare rows, not prose.
- If the context is tight, run pass A and B on the CFT alone, then C and D document by document.

## 8. Anti-patterns (automatic FIX)

- "Check that everything is consistent." — not a check; K1–K17 are.
- Editing a sentence so a contradiction disappears, without touching the source of the error.
- Editing the CFT to match a generated sentence.
- "Correcting" an `L` row, a false alibi or a `deliberately_false` clue into the truth.
- Inventing a fact to close a gap instead of registering it (class D).
- Marking a check `PASS` without an ID or a quote.
- Running the pass before all documents exist.
- Checking only the solution and not the booklets.
- Treating a missing document as `N/A`.

## 9. Seeded-defect validation (run once before v0.1)

Plant three defects in a scratch copy and confirm the pass catches each one:

| defect | planted in | expected catch |
|---|---|---|
| one booklet states 21:15 where the CFT says 21:05 | booklet `alibi` | K2 (and K5 if the location also conflicts) |
| one character knows a fact with no `EV`/`CL` source | booklet `known[]` | K7 |
| an essential clue has no fallback and only one access path | clue system list | K12 (and K9 if the access path is missing) |

If all three are caught with evidence, the pass is mechanical. Record the result in `report/q5-consistency.md` or the Q6 evidence.
