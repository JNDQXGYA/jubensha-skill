# Run Log — final-dsv41flash-v10

## 1. Provenance

| Field | Value |
|---|---|
| Run ID | `final-dsv41flash-v10` |
| Date and time (Asia/Shanghai) | 2026-12-18; output completed 16:48:47 |
| Executor | P6 (P1 not present in the execution context; see §7) |
| Run purpose | final generation (D-12) from `final/input.md` |
| Input file | `final/input.md` |
| Input SHA-256 | `f90b66f59bb0ba96b9bb7cdc32ab482a218aca3994ce54773ffbdc5d0e61d3d6` |
| Skill tag | `v1.0-skill` |
| Skill commit | `0c31f71d6b5d4f2703c50879a5f26710c1769c78` |
| Skill file hashes | `SKILL.md` `0bc577bf…9fa9a2`; `canonical-facts-schema.md` `df3505eb…851462`; `consistency-checklist.md` `19b500cd…00e2`; `character-booklet-template.md` `0fbdece4…54f3002`; `clue-card-template.md` `d00d6218…e4d07b`; `host-guide-template.md` `cf25cd7f…7d92bad` |
| Model identifier (exact) | `deepseek-v4.1-flash-sg` (WorkBuddy sub-agent runtime) |
| Provider / endpoint | WorkBuddy desktop; endpoint not exposed |
| Parameter size evidence | not exposed; "about 70B or fewer" **not verified** (see §7) |
| Quantisation / deployment note | not exposed |
| Temperature / top_p / max output tokens / seed / system prompt | unavailable |
| Context or output limit issues | none observed |
| Number of continuations | 0 |
| Transcript path | `runs/run-final-dsv41flash-v10/transcript.md` |
| Output status | complete; packaged into `final/generated-game/` without content change |

## 2. Input and contract values

- Input used verbatim: yes.
- Effective D-3 values: theme set Running Track / Star Chart / Forgiveness; players 5; provincial key boarding high school in southern China, seven days before the annual sports meet, 1998 cinder track and rooftop observatory to close; genre campus mystery with an emotional core and fair-play reconstruction; tone restrained and elegiac; difficulty medium; supernatural false; playtime 150; forbidden elements: graphic violence/injury detail; supernatural/paranormal/sci-fi explanations; suicide/self-harm/terminal illness; staff-student romance; coincidence as resolution; special requirements: each theme structural and at least two load-bearing; end on what players choose to make public; every player has an independently adjudicable personal objective.
- Input valid under the contract: yes.

## 3. Stage 0–7 execution record

| Stage | Required output | Produced? | Location in raw output | Notes |
|---|---|---|---|---|
| 0 Input parsing and validation | Normalised Input and Input Constraint Map | yes | lines 3–47 | 10 fields, IC-01–IC-11 (with IC-09a–e, IC-10a–c = 17 rows), Stage 0 gate PASS |
| 1 Canonical facts | complete CFT, digest, V1–V16 results | yes | lines 48–306 | F-01–F-10, EV-01–EV-12, C1–C5, 20 REL edges, 9 SEC, L-01–L-03, OBJ-01–OBJ-10, CL-01–CL-14, ST-01–ST-04, END-01–END-03, K matrix, TA, IN, digest, V1–V16 PASS |
| 2 Planning and allocation | allocation and evidence outline | yes | lines 307–368 | Allocation, evidence outline |
| 3 Character booklets | one complete booklet per seat | yes | lines 369–814 | C1–C5 |
| 4 Clue cards | cards and system list | yes | lines 815–1110 | CL-01–CL-14 cards and clue system register |
| 5 Host guide | guide with endings, winner rule, settlement | yes | lines 1111–1323 | Cover, background, stages, release, events, adjudication, settlement, fairness |
| 6 Final solution | CFT-backed proof and evidence chain | yes | lines 1324–1430 | Truth, timeline, deductions, deception, public-statement choice, fair-play audit |
| 7 Consistency QA | K1–K17 PASS/FIX table and input gate | yes | lines 1431–1481 | 17 PASS, 0 FIX, 0 repair rounds; IC-01–IC-11 (17 rows) PASS |

## 4. Evidence inventory

| Evidence | Produced? | Location / summary |
|---|---|---|
| Complete CFT and section-16 Facts Digest | yes | lines 48–306 |
| V1–V16 results | yes | lines 276–306 |
| Character booklets | yes | C1–C5, lines 369–814 |
| Clue cards and system list | yes | lines 815–1110; 14 cards |
| Host guide | yes | lines 1111–1323 |
| Final solution | yes | lines 1324–1430 |
| K1–K17 PASS/FIX table | yes | lines 1433–1455 |
| Input Constraint Gate | yes | lines 1457–1479; 17/17 PASS |
| Repair record (rounds, targets, re-run checks) | yes | 0 rounds |
| Final output status | complete | — |

Generator-reported results (record, do not accept as proof):

- V1–V16: all PASS
- K1–K17: 17 PASS, 0 FIX
- Input Constraint Gate: 17/17 PASS
- Repair rounds used: 0

## 5. Independent assessment

### Player-view proof chain

- Chain: CL-01 torn chart corner under the frame backing + CL-02 empty frame with fresh screwdriver marks + CL-03 logbook ("Cloud cover 10/10. Dome not opened. No observation.") + CL-04 almanac page (Saturn in Sagittarius, while the chart plots Saturn in Leo) → the 1987 founding chart was drawn from an atlas, not observed (F-09). CL-05 mailing tube in the long-jump pit + CL-06 rolled chart with the same torn corner + CL-07 C5's dawn account + CL-08/CL-09 (21:35 light out, raincoated figure on the stair landing, 21:38 C3's bicycle with a long tube) + CL-10 brass frame key with cinder grit + CL-11 cinder-cuffed shoes + CL-12 C3's unsent letter ("I dated the chart 12 March 1987 though the sky was overcast... I copied Saturn from the atlas") + CL-13 C1's Monday account → C3 removed the chart at 21:35, rolled it into the tube, hid it in the pit at 21:42, to stop the false date being verified (F-01–F-08). CL-14 (C2's stopwatch slip) is a compatible red herring: C2 was on the track but never entered the observatory.
- Release conditions: ST-01 CL-01–CL-04; ST-02 CL-05–CL-08; ST-03 CL-09–CL-12; ST-04 CL-13–CL-14. Every essential clue has a fallback and a second access path (CL-01↔CL-06, CL-02↔CL-01, CL-03↔CL-12, CL-04↔CL-12, CL-05↔CL-07, CL-06↔CL-01, CL-07↔CL-05, CL-08↔CL-09, CL-09↔CL-08, CL-10↔CL-11, CL-11↔CL-10, CL-12↔CL-13, CL-13↔CL-12, CL-14↔CL-09).
- Alternative explanations considered: C2 as the raincoated figure is excluded by the stopwatch slip and CL-08/CL-09 (the figure was at the stair door while C2 was at the 200m mark); a supernatural explanation is excluded by F-06 and the physical traces (tube, cinder, rake, key, shoes); the "sent to the district archive" claim (L-03) is exposed by CL-05/CL-06/CL-09.
- Missing or inaccessible links: none for the central conclusion. **Residual theme defect:** the third theme, Forgiveness, is not realised in any player-facing or DM-facing decision, clue or ending (see below).

### Ending walkthroughs

1. **END-01 "The Full Ledger"** (priority 1) — State at ST-04: public statement (majority of five slips) contains item A (the 1987 chart finding) and item B (C3's name) → P_CHART = yes, P_NAMES = yes. Winners C1, C2 (OBJ-01, OBJ-03); C4's OBJ-07 fails (name included); C3's OBJ-05 fails; OBJ-02/04/06/08/10 settled per host §7.3.
2. **END-02 "The Quiet Correction"** (priority 2) — State: item A in the statement, item B not in it → P_CHART = yes, P_NAMES = no. Winners C1, C4 (OBJ-01, OBJ-07). (END-03 "The Last Notice" is the unconditional fallback when P_CHART = no; winners C3, C5. All three endings share F-01–F-10; settlement is fixed at ST-04 before ending selection.)
- Host §7.2 defines the majority rule for the public statement, the decision order (select ending → settle every objective → announce winners), and the fixed winner policy; absent records count as not marked/unmet.

### Rubric scores

| Criterion | Max | Score | Evidence location and justification |
|---|---:|---:|---|
| B1 Theme integration | 5 | 4.0 | Running Track: F-07/F-08, EV-04/EV-07/EV-08, CL-05/CL-06/CL-07/CL-14, ST-02; Star Chart: F-05/F-09, CL-01/CL-03/CL-04/CL-06/CL-12, solution §4–§9. Both are structural and load-bearing. **Forgiveness:** only the CFT TA row (line 242) and K17/IC-10a claims (lines 1453, 1474); the word "forgiveness" appears nowhere in the five booklets, 14 clue cards, host guide or solution (grep of the raw output: only theme/QA rows). The three endings turn on publication of the finding and C3's name (P_CHART, P_NAMES), not on forgiveness; ST-04's statement items are A (finding), B (name), C (petition). B1.2 = 0.5 (no consequence for event, decision, conflict, clue or experience), B1.5 = 0.5 (isolated token); B1.1/3/4 = 1 (two structural themes present). |
| B2 Constraint satisfaction and completeness | 5 | 4.5 | Five seats C1–C5; southern-China boarding high school, 1998 cinder track and observatory; campus mystery/elegiac tone; medium; no supernatural; 150 min = 30+40+40+40; five exclusions absent; public-statement ending; 10 objectives with independent criteria; complete package. B2.4 = 0.5: the special clause "each of the three theme items must carry a structural role" is met for two of three; Forgiveness is not structural. B2.1/2/3/5 = 1. |
| B3 Logical consistency | 7 | 7 | F-01–F-10, EV-01–EV-12, C1–C5, 20 REL edges, 9 SEC, L-01–L-03, OBJ-01–OBJ-10, CL-01–CL-14, host §§1–7 and solution agree; lies exposed by the registered clues; red herring CL-14 compatible; no accidental contradiction found. B3.1–B3.7 = 1. |
| B4 Solvability and fairness | 5 | 5 | Chain above is fully player-obtainable; every essential clue has a fallback; two cross-checked routes (paper/date chain and witness/physical chain); CL-14 red herring resolved by CL-08/CL-09; medium difficulty with 14 clues and 3 registered lies. B4.1–B4.5 = 1. |
| B5 Playability and player engagement | 5 | 5 | Five distinct roles (club president, track captain, faculty advisor, newspaper editor, groundskeeper) with secrets, competing objectives (publish vs suppress, name vs protect, petition vs works), four stages, majority public-statement mechanic and three consequentially distinct endings. B5.1–B5.5 = 1. |
| B6 Narrative quality | 3 | 3 | The last week of a doomed track and observatory, a false founding chart and a quiet act of concealment form one restrained, elegiac scenario; the public-statement ending follows from the theme of a record that hurts people. B6.1–B6.3 = 1. |
| **Total** | **30** | **28.5** | — |

- Critical defects: none (two of three themes are structural, so the critical-defect condition "fewer than two structural themes" is not met).
- Residual defect D-FINAL-01 (moderate, B1.2/B1.5/B2.4): Forgiveness is asserted in the CFT theme anchors and in the generator's Stage 7 PASS rows but is not realised in play. The generator's K17 and IC-10a PASS claims are not supported by the text; they were not accepted as evidence.
- Internal verdict: **PASS** (28.5 ≥ 24, B3 7 ≥ 5.5, B4 5 ≥ 4, every category ≥ half, no critical defect), with the residual theme defect recorded for R8 and the report.
- P5 independent score and any disagreement resolution: not yet recorded; P5 to complete.

## 6. Language, audience, and fidelity checks

- Skill and output English (D-13): yes.
- Field names and CFT IDs preserved: yes.
- DM-only material separated from player material: yes; booklets one per seat, card_text observation-only, CFT/host/solution/QA DM-only.
- Input constraints checked against the generated package: yes; 17/17 IC rows PASS by the generator, independently confirmed except the Forgiveness clause (D-FINAL-01).
- No runner edits to content: yes; `final/generated-game/00`–`06` concatenate byte-for-byte to `raw-output.md`; `07` is a labelled extract; see `final/generated-game/README.md`.
- No content from earlier runs or the final game supplied: yes; only the six v1.0 Skill files and `final/input.md`.

## 7. Failure and follow-up

- Observed problems, mapped to rubric criterion or stage: D-FINAL-01 — Forgiveness theme unrealised (B1.2, B1.5, B2.4); generator QA over-claimed K17/IC-10a. Not repaired (final output retained unedited under D-12).
- Failure case ID and `docs/failure-analysis.md` section: §4 residual finding (not the F1 failure case).
- GitHub issue number and P1 response: none raised for D-FINAL-01; recorded here for R8/P1 awareness.
- Required re-run: none under D-12; a future Skill revision could add a theme-realisation gate.
- Re-run outcome: n/a.
- Notes for R8 (Q6 evidence): this is the submitted game. **Deviations to disclose:** P1 was not physically present in the execution context (the run was executed by P6 alone as a sub-agent; the input and Skill were fixed and hashed beforehand, and no P1 edit occurred); primary model `deepseek-v4.1-flash-sg` (not Llama-3.3-70B-Instruct); parameter size unverified; package delivered as file references; transcript/settings unavailable. Report D-FINAL-01 honestly rather than repeating the generator's K17 PASS.
