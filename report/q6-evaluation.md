---
status: final
owner: R8
sources: runs/README.md, docs/failure-analysis.md, docs/rubric.md
---

## q6

### Evaluation and Failure Analysis

#### Evaluation setup

The Skill was exercised in five recorded runs on 2026-12-18: three baseline tests (T1–T3) on the v0.1 Skill, an after-fix re-run, and the final game generation on the v1.0 Skill. All runs used `deepseek-v4.1-flash-sg`; the planned Llama-3.3-70B-Instruct primary run and the second-model portability run were not executed because no external model endpoint was available. The parameter size of the model actually used is unverified against the "approximately 70B or fewer" condition, and no cross-model portability claim is made. Scores use the group rubric (`docs/rubric.md`), which converts the brief's B1–B6 criteria into a 30-point scale. Evaluation was a document-based walkthrough; no human playtest was conducted.

#### Test matrix and variation

| Run | Input variation | Result |
|---|---|---|
| T1 | Required fields only; all defaults (5 players, campus, medium, 150 min) | 29.5/30, PASS |
| T2 | Non-campus community sports centre; 4 players; easy; 90 min | 29.5/30, PASS |
| T3 | Storm-isolated island retreat; 6 players; hard; bounded supernatural; 120 min | 27.0/30, FAIL (F1) |
| Fix re-run | Same input as T3, on revised Skill v1.0 | 29.0/30, PASS |
| Final | `final/input.md` (boarding school, 5 players, public-statement ending) | 28.5/30, PASS with residual |

Across the supported contract fields, the three baselines vary player count, setting, genre, tone, difficulty, playtime and supernatural mode; every optional field is exercised at least once, and one input leaves the campus setting. The three baseline games differ in setting, culprit, mechanism, clue count (14/12/16) and ending design, so generalisation is not name substitution.

#### Failure case F1 and revision

T3 failed B3 (logical consistency): the same clue object was placed on the chart desk in the timeline but in the locked chart cabinet in the clue cards. Root cause: the schema allowed clue-object locations to be stated independently of the event rows, and the generator's own QA check K5 did not cover object locations, so the contradiction passed the Skill's internal pass. The fix (P2, commit `0c31f71`, v1.0) locked clue-object locations to EV rows in schema §10 and extended K5 to object locations. Re-running the same input confirmed improvement under the brief's own test: 27.0 to 29.0, with B3 rising from 5.0 to 6.5 and the original contradiction absent. This is one design → test → analyse → revise → re-test cycle; it evidences the observed change, not statistical robustness.

#### Residual findings and limitations

Three findings are disclosed rather than edited away. First, D-FINAL-01: in the final game the Forgiveness theme is registered in the CFT theme anchors but is not realised in any booklet, card, host rule, objective or ending (all three endings turn on the chart and names). The output was retained unedited, as the brief requires the submitted game to be the genuine generation; a future iteration would enforce theme-to-play-layer mapping at Stage 1. Second, the Skill's own K1–K17 PASS table missed F1 in T3 and over-claimed theme coverage in the final game, so generator QA is treated as self-report, not independent evidence. Third, procedural deviations: the final run was executed by P6 alone rather than P6 with P1, the revision was committed under file ownership without a GitHub issue, and all B1–B6 scores are the runner's, not an independent rater's. Complete evidence (unedited raw outputs, transcripts, per-run logs) is retained in `runs/`.
