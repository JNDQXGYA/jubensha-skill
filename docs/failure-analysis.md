# Failure Analysis — Five-Part Record (P6)

**Owner:** P6.
**Sources:** `runs/log-*.md`, raw outputs under `runs/run-*/raw-output.md`, the independent rubric scores, and commit `0c31f71`.
**Status:** filled from observed runs of 2026-12-18. No result below is planned or invented; where a planned run was not executed it is marked not executed.
**Handoff:** this file is P6's source material for Q6. R8 assembles `report/q6-evaluation.md` from it and does not add results.

## 1. Test run overview

| Run | Input | Effective variation | Skill tag and commit | Model | Continuations | Verdict | B1–B6 | Failure / issue |
|---|---|---|---|---|---|---|---|---|
| `t1-dsv41flash-v01` | `tests/input-1.md` | Required fields only; defaults: 5 players, Chinese boarding high school, campus mystery, medium, 150 min, no exclusions | `v0.1-skill` @ `88306c9` | `deepseek-v4.1-flash-sg` | 1 | PASS | 5 / 5 / 6.5 / 5 / 5 / 3 = **29.5** | Minor: CL-02 `supports_fact` cites an objective ID (D-T1-01) |
| `t2-dsv41flash-v01` | `tests/input-2.md` | 4 players, community sports centre, easy, 90 min, light comedy, 3-round and recovery-route clauses | `v0.1-skill` @ `88306c9` | `deepseek-v4.1-flash-sg` | 0 | PASS | 5 / 5 / 7 / 5 / 4.5 / 3 = **29.5** | Minor: culprit opens knowing the central incident (D-T2-01) |
| `t3-dsv41flash-v01` | `tests/input-3.md` | 6 players, storm-isolated island retreat, hard, 120 min, bounded supernatural, two routes, 12 objectives | `v0.1-skill` @ `88306c9` | `deepseek-v4.1-flash-sg` | 1 | **FIX** | 4.5 / 5 / **5.0** / 5 / 4.5 / 3 = **27.0** | **F1**: clue-object location contradiction (B3 below threshold) |
| `fix-f1-dsv41flash-v10` | `tests/input-3.md` | Same input as T3, after the Skill change | `v1.0-skill` @ `0c31f71` | `deepseek-v4.1-flash-sg` | 0 | PASS | 5 / 5 / 6.5 / 5 / 4.5 / 3 = **29.0** | F1 not reproduced; minor D-FIX-01 |
| `final-dsv41flash-v10` | `final/input.md` | Final game: 5 players, southern-China boarding high school, 1998 cinder track/observatory, 150 min, public-statement ending | `v1.0-skill` @ `0c31f71` | `deepseek-v4.1-flash-sg` | 0 | PASS | 4 / 4.5 / 7 / 5 / 5 / 3 = **28.5** | Residual **D-FINAL-01**: Forgiveness theme unrealised |

Portability run (D-6, `Qwen2.5-32B-Instruct`) and the planned `Llama-3.3-70B-Instruct` primary model were **not executed**: the execution environment exposed no external model endpoint or API key, and the only available runtime was `deepseek-v4.1-flash-sg`. All five runs therefore share one model; the before/after pair holds the model constant but does not establish cross-model portability. See §5.

## 2. Failure cases

### F1 — `t3-dsv41flash-v01`: clue objects placed on the chart desk in the timeline but in the locked chart cabinet in the clue cards

#### 1. Input and provenance

- Run ID, Skill tag and commit, model and settings: `t3-dsv41flash-v01`; `v0.1-skill` @ `88306c9f94977dc50179db5a994caa79ca7e2cf1`; `deepseek-v4.1-flash-sg`; temperature/top_p/max tokens/seed unavailable and unchanged between the pair.
- Exact input file and SHA-256: `tests/input-3.md`, `dd0e6c324d1ff7dba441aa5fe78d8e385982d0cb1aec6c0357dee1e39f03a2ad`.
- Effective D-3 values: 6 players; remote island astronomy retreat with outdoor running circuit, storm-isolated, limited supernatural permitted; speculative mystery and interpersonal drama; unsettling, serious, tense tone; hard; supernatural true; 120 minutes; forbidden: time travel/retrospective alteration, amnesia, supernatural revelation announcing the answer, external astronomical data, graphic violence; special: exactly one bounded supernatural rule demonstrated before use, two independent non-DM routes, six adjudicable objectives, at least two reachable endings, explicit conflicting-trigger rules, fixed truth, 120-minute fit.
- Why this case is representative or difficult: T3 is the stress case with the most objects and movements (16 clues, a 1987 backstory and a 14 Nov night). The contradiction is exactly the kind that a self-checking Skill should catch: the same two objects are placed in two different rooms by different tables, and the clue access trigger depends on the wrong one.

#### 2. What went wrong (observed evidence)

- Artifact, section, and quotation or line reference (all in `runs/run-t3-dsv41flash-v01/raw-output.md`):
  - `EV-05` (line 83): "14 November, 20:50 | Meridian Room | Marrow (NPC) | Marrow places the original plate and June Alder's letter on the chart desk."
  - `CL-08` trigger (line 192): "Open the chart cabinet with C1's key; or C6 produces the review copy." Host §4 (line 1488): "Letter in the chart cabinet or C6's review file".
  - `CL-09` trigger (line 193): "Open the locked chart cabinet with the archive key; or C4 produces the plate he was shown." `CL-09` observable layer (line 214): "A second brass plate in the chart cabinet has a different notch and a stamped calibration date…" Host §4 (line 1489): "Original plate in the cabinet".
  - `END-03` (line 238): "The original plate remains in its cabinet; June's letter remains on the desk."
  - Solution timeline (line 1602) repeats: "14 Nov, 20:50 | Marrow places the original plate and June's letter on the chart desk. | EV-05; CL-08, CL-09."
  - No `EV` row moves the plate or the letter from the desk to the cabinet after 20:50; `EV-05` is the last recorded move. The desk and the cabinet are distinct places in the same room (the desk is where Marrow planned to show them at 22:00 per CL-01/CL-15).
- Observed defect and rubric criterion / score impact: B3.3 (locations and feasible actions) = 0 and B3.7 (cross-document clue and solution integrity) = 0; B3 = 5.0/7, below the 5.5 threshold → FIX despite total 27.0. The access route in the clue cards contradicts the timeline: if the objects are on the desk, opening the cabinet does not find them; if they are in the cabinet, the 20:50 placement and END-03's closing line are false.
- Critical defect according to `docs/evaluation-plan.md` §5: **no.** The central truth F-01–F-12 is unaffected and both clues have fallbacks (CL-08 → CL-15 review copy / C6; CL-09 → C4 produces the plate), so no essential evidence is unobtainable and the solution is not invalidated. It is a major consistency defect that fails the B3 gate.
- Other defects found in the same output: D-T3-01 (minor) — several secondary objectives are thin (B5.3 0.5); Stage 7's K5 row checked character locations only and passed, and K9 checked trigger-vs-host agreement without checking host-vs-EV object location, so the generator reported 17/17 PASS on a package containing the contradiction.

#### 3. Likely cause (hypothesis, kept separate from observation)

- Responsible Skill stage or resource: Stage 1 CFT generation (clue table `CL.trigger_condition`/`observable_layer` written without re-reading `EV` object moves) and Stage 7 QA (K5/K9 scopes).
- Missing or ambiguous instruction, field, template rule, or gate: `skill/references/canonical-facts-schema.md` §10 defined `available_at_stage`, `trigger_condition` and `accessible_to` as the opportunity to obtain a clue, but had no rule requiring the location named in a clue to match the object's recorded location in `EV`/`GF`. `skill/references/consistency-checklist.md` K5 checked "`EV` participants and locations" for characters only; K9 checked `CL.available_at_stage`/`trigger_condition` against host §4, both of which carried the same wrong "cabinet" text, so the cross-check could not detect the conflict with EV-05.
- Alternative explanations (model capacity, context, input ambiguity): the input never mentions a plate, a letter, a desk or a cabinet, so input ambiguity is excluded. Context length is a possible contributor (the run needed one continuation and the output is 26,690 words), but the error is a specific unchecked relation, not a truncation or a garbled passage. Model capacity cannot be separated from the missing rule with one model; the re-run tests the rule change, not the model.

#### 4. Change made in the Skill

| File | Change (specific instruction or field) | Owner | Issue / version |
|---|---|---|---|
| `skill/references/canonical-facts-schema.md` §10 (after line 204) | Added: "Location lock: every `trigger_condition` and `observable_layer` that names where a clue object or record is found must match the object's current location in the `EV` or `GF` rows. If an object is moved, record the move as its own `EV` row and make every affected clue cite the post-move location; otherwise the object has exactly one location." | P2 (schema); committed by P6 | `p6-issue-01`, commit `0c31f71`, tag `v1.0-skill` |
| `skill/references/consistency-checklist.md` K5 | Scope extended to "clue-object locations in `EV`/`GF` against `CL.trigger_condition` and `CL.observable_layer`", with the pass condition "each clue object sits in one recorded location. Every clue trigger or observation that names a place matches the object's latest …" | P2 (checklist); committed by P6 | `p6-issue-01`, commit `0c31f71`, tag `v1.0-skill` |

- The change alters reusable instructions; it does not hard-code an answer or repair one generated game by hand. No other Skill file changed between `v0.1-skill` and `v1.0-skill` (`git diff --stat v0.1-skill v1.0-skill` = 2 files, +2/−1 lines).
- Process note: the change was made by P6 as a two-line revision and committed under P2's file ownership because the team's owner was not available in the session; it is recorded as `p6-issue-01` in the commit message. No GitHub issue was opened (see §5).

#### 5. After-fix re-run on the same input

Same input, same primary model, and held-constant settings; Skill `v1.0-skill`.

| Comparison | Before | After |
|---|---|---|
| Run ID, Skill tag, commit | `t3-dsv41flash-v01`, `v0.1-skill` @ `88306c9` | `fix-f1-dsv41flash-v10`, `v1.0-skill` @ `0c31f71` |
| Input / model / settings | `tests/input-3.md` / `deepseek-v4.1-flash-sg` / unavailable, unchanged | same input, same model, no setting changed |
| Original defect reproduced? | yes (EV-05 desk vs CL-08/CL-09/host §4 cabinet) | **no** — EV-06 (line 96) records Nadia hiding the rolled chart in the chapel bell-rope locker; EV-13 (line 103) records its recovery there; CL-07 trigger (line 210) is "search the chapel bell-rope locker"; K5 (line 1909) states "the chart move EV-06 is recorded and CL-07 cites the post-move location" |
| B1–B6 scores and total | 4.5 / 5 / 5.0 / 5 / 4.5 / 3 = 27.0 | 5 / 5 / 6.5 / 5 / 4.5 / 3 = 29.0 |
| New or regressed defects | — | minor D-FIX-01: CL-06 `herring_compatibility` says the corner caught on the stair rail "as Nadia descended" (line 230), but EV-06's location is "Star Chart Room and chapel" and does not record the descent (B3.3 0.5) |

Verdict: **improved** — the original defect is absent and B3 rises from 5.0 to 6.5; the only new finding is minor and affects neither access, truth nor endings. A higher total alone would not count; the check is that the original contradiction is gone.

## 3. Iteration timeline

| Round | Run(s) | Defect or issue | Skill change and owner | Re-run result |
|---|---|---|---|---|
| 1 | `t1-dsv41flash-v01`, `t2-dsv41flash-v01`, `t3-dsv41flash-v01` | T1/T2 PASS with minor notes; T3 fails B3 (F1: plate/letter desk vs cabinet) | — | — |
| 2 | `fix-f1-dsv41flash-v10` | F1 | `canonical-facts-schema.md` §10 location lock + `consistency-checklist.md` K5 object-location scope; owner P2; `p6-issue-01`; commit `0c31f71`; tag `v1.0-skill` | F1 not reproduced; 29.0 PASS; minor D-FIX-01 |
| 3 | `final-dsv41flash-v10` | Residual D-FINAL-01: Forgiveness theme unrealised; generator K17/IC-10a over-claim | none (final retained unedited under D-12) | 28.5 PASS with residual defect |

## 4. Final run (D-12)

- Run ID, Skill tag and commit, model, executor: `final-dsv41flash-v10`; `v1.0-skill` @ `0c31f71`; `deepseek-v4.1-flash-sg`; P6.
- Input `final/input.md` and SHA-256: `f90b66f59bb0ba96b9bb7cdc32ab482a218aca3994ce54773ffbdc5d0e61d3d6`.
- P6 and P1 present: **no** — P6 alone; P1 was not in the execution context. The input and Skill were fixed and hashed before the run and no P1 edit occurred; this is recorded as a procedural deviation.
- Acceptance by R8: pending (R8 to verify against `docs/compliance-checklist.md` "Submission 3" and the manifest in `final/generated-game/README.md`).
- Raw output location: `runs/run-final-dsv41flash-v10/raw-output.md`; content-preserving split in `final/generated-game/00`–`07` (concatenation of `00`–`06` equals the raw output byte-for-byte).
- Output status and rubric score: complete; B1 4 / B2 4.5 / B3 7 / B4 5 / B5 5 / B6 3 = **28.5**, PASS with residual **D-FINAL-01**: the theme *Forgiveness* appears only in the CFT theme-anchor row and in the generator's Stage 7 PASS claims; no booklet, card, host rule, objective or ending uses it (all three endings turn on P_CHART/P_NAMES). The generator's K17 and IC-10a PASS rows are therefore not accepted as evidence.

## 5. Handoff summary for Q6

- Inputs used and their meaningful variation: T1 required fields only with all defaults (5 players, campus, medium, 150 min); T2 non-campus community sports centre, 4 players, easy, 90 min, three rounds, recovery route; T3 storm-isolated island retreat, 6 players, hard, 120 min, bounded supernatural, two routes, 12 objectives; final input: southern-China boarding high school, 5 players, 150 min, public-statement ending. The three baseline outputs differ in setting, culprit, mechanism, clue count (14/12/16) and ending design, so generalisation is not name substitution.
- Failures retained and analysed: F1 (T3 object-location contradiction) in full five-part form above; minor defects D-T1-01, D-T2-01, D-FIX-01 and residual D-FINAL-01 recorded in the logs. All outputs retained; none edited.
- Iteration evidence and the before/after result: one design→test→analyse→revise→re-test cycle; F1 absent after a two-line reusable-instruction change; 27.0 (B3 5.0) → 29.0 (B3 6.5). This is a single pair, evidence of the observed change only, not statistical robustness.
- Claims that the evidence does not support (do not overstate):
  1. **Model.** The runs used `deepseek-v4.1-flash-sg`, not `Llama-3.3-70B-Instruct`; the parameter size is not exposed and the "about 70B or fewer" condition is unverified. No `Qwen2.5-32B-Instruct` portability run was executed. Do not describe these as Llama-3.3-70B results or claim cross-model portability.
  2. **Execution form.** The prompt package was delivered as seven file references in a fresh sub-agent context, not as pasted text; per-turn transcripts and sampling settings were not exposed, so `transcript.md` files reconstruct the package and record only the captured final response. The model and settings were held constant across the pair in the only sense available (nothing was changed).
  3. **P1 presence.** The final run had P6 only, not P6 with P1 present.
  4. **Process.** `p6-issue-01` was committed directly under P2's file ownership; no GitHub issue was opened.
  5. **Evaluation.** P5's independent score has not been recorded; all B1–B6 scores here are P6's. No human playtest was conducted; playability is a document-based walkthrough.
  6. **Generator QA.** The Skill's own K1–K17 PASS table missed F1 in T3 and over-claimed Forgiveness in the final game; Q6 should present generator QA as self-report, not independent evidence.
