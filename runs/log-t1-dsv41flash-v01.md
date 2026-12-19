# Run Log — t1-dsv41flash-v01

## 1. Provenance

| Field | Value |
|---|---|
| Run ID | `t1-dsv41flash-v01` |
| Date and time (Asia/Shanghai) | 2026-12-18; output completed 16:36:42 |
| Executor | P6 |
| Run purpose | baseline T1 (default contract; required fields only) |
| Input file | `tests/input-1.md` |
| Input SHA-256 | `de6ec742e49682889062f3d46a3c9a6c9f3911aa15a784a9160d27d19c340f31` |
| Skill tag | `v0.1-skill` (placed on `88306c9`; the six tested files are the `88306c9` blobs) |
| Skill commit | `88306c9f94977dc50179db5a994caa79ca7e2cf1` |
| Skill file hashes | `SKILL.md` `0bc577bf…9fa9a2`; `canonical-facts-schema.md` `c553b7af…6092af`; `consistency-checklist.md` `1a65508a…c054a80d`; `character-booklet-template.md` `0fbdece4…54f3002`; `clue-card-template.md` `d00d6218…e4d07b`; `host-guide-template.md` `cf25cd7f…7d92bad` |
| Model identifier (exact) | `deepseek-v4.1-flash-sg` (WorkBuddy sub-agent runtime) |
| Provider / endpoint | WorkBuddy desktop (host `workbuddy-desktop`); endpoint not exposed |
| Parameter size evidence | not exposed by the runtime; the rubric's "about 70B or fewer" requirement is **not verified** (see §7) |
| Quantisation / deployment note | not exposed |
| Temperature / top_p / max output tokens / seed / system prompt | unavailable (runtime exposes none of these) |
| Context or output limit issues | none observed; output written in several chunks without truncation |
| Number of continuations | 1 (Stage 7 appended on continuation) |
| Transcript path | `runs/run-t1-dsv41flash-v01/transcript.md` (reconstructed package + captured output; per-turn transcript not exposed by runtime) |
| Output status | complete |

## 2. Input and contract values

- Input used verbatim: yes. The runner supplied the file unchanged and read it directly from disk.
- Effective D-3 values (defaults applied by the Skill, Stage 0 §0.2): theme set Running Track / Star Chart / Forgiveness; players 5; setting contemporary Chinese boarding high school (default); genre campus mystery (default); tone restrained, emotional-suspense (default); difficulty medium (default); supernatural false (default); playtime 150 (default); forbidden elements none (default); special requirements none (default).
- Input valid under the contract: yes. Only required fields submitted; all eight optional fields resolved to documented defaults.

## 3. Stage 0–7 execution record

| Stage | Required output | Produced? | Location in raw output | Notes |
|---|---|---|---|---|
| 0 Input parsing and validation | Normalised Input and Input Constraint Map | yes | lines 18–79 | Source echo, 10 normalised fields, IC-01–IC-16 |
| 1 Canonical facts | complete CFT, digest, V1–V16 results | yes | lines 80–330 | F-01–F-10, EV-01–EV-12, C1–C5, 20 REL edges, 8 SEC, L-01–L-03, OBJ-01–OBJ-10, CL-01–CL-14, ST-01–ST-04, END-01–END-03, K matrix, TA, IN, digest, V1–V16 all PASS |
| 2 Planning and allocation | allocation and evidence outline | yes | lines 331–412 | Document allocation, opening/holder/later split, clue-to-fact map, release/settlement allocation, deduction outline |
| 3 Character booklets | one complete booklet per seat | yes | lines 413–940 | C1–C5, five seats |
| 4 Clue cards | cards and system list | yes | lines 941–1130 | CL-01–CL-14 cards and clue system list |
| 5 Host guide | guide with endings, winner rule, settlement | yes | lines 1131–1351 | Cover, truth, stages, release schedule, events, adjudication, settlement, fairness lines |
| 6 Final solution | CFT-backed proof and evidence chain | yes | lines 1352–1436 | Truth, timeline, mechanism, deductions, clue explanations, false leads, fairness |
| 7 Consistency QA | K1–K17 PASS/FIX table and input gate | yes | lines 1437–1502 | 17 PASS, 0 FIX, 0 repair rounds; IC-01–IC-16 PASS; release |

## 4. Evidence inventory

| Evidence | Produced? | Location / summary |
|---|---|---|
| Complete CFT and section-16 Facts Digest | yes | §4–§16, lines 80–330; digest at §16 |
| V1–V16 results | yes | §17, lines 308–328; all PASS |
| Character booklets | yes | C1–C5, lines 413–940 |
| Clue cards and system list | yes | lines 941–1130; 14 cards |
| Host guide | yes | lines 1131–1351 |
| Final solution | yes | lines 1352–1436 |
| K1–K17 PASS/FIX table | yes | lines 1445–1467; 17 PASS |
| Input Constraint Gate | yes | lines 1469–1489; IC-01–IC-16 PASS |
| Repair record (rounds, targets, re-run checks) | yes | 0 rounds; no repair |
| Final output status | complete | — |

Generator-reported results (record, do not accept as proof):

- V1–V16: all PASS
- K1–K17: 17 PASS, 0 FIX
- Input Constraint Gate: IC-01–IC-16 PASS
- Repair rounds used: 0

## 5. Independent assessment

### Player-view proof chain

- Chain: CL-03 timing board (21:35 final-leg start, 21:40 lane-3 split, C3 does not finish) + CL-04 logbook (21:35 "corner floodlights off; lane 3 lamp lit") + CL-05 photograph 21:38 (figure with flat black case crossing lane 3, lamp lit) + CL-14 east-curve surface (white scrape, red rubber granules, gouge) → CL-01 torn chart corner and CL-07 original chart with torn lower-right corner in the shed case → C2 crossed lane 3 at 21:40 carrying the chart, causing C3's fall (F-01/F-06/F-07/F-08). CL-09/CL-13 establish the copy motive; CL-10/CL-11 place C2 at the shed at 21:48–21:50; CL-12 records C3's wrist fracture.
- Release conditions: ST-01 CL-01/02/03/06/14; ST-02 CL-04/05/09/12/13; ST-03 CL-07/10/11; ST-04 CL-08. CL-05, CL-09 and CL-11 require trade; CL-01/04/07/09/10/12/13/14 have public fallbacks.
- Alternative explanations considered: the unlit-lane theory (CL-02 bent lamp) is resolved by CL-04 (lamp lit at 21:35) and CL-06 (C3 struck a hard flat object); C2's false written timeline (CL-08, L-01) is exposed by CL-05/CL-07/CL-11.
- Missing or inaccessible links: none found for the central conclusion. C5's photograph needs C5's cooperation but CL-11 (C1's sighting) is an independent route to C2's presence at the shed; the photograph is not the sole support for F-01/F-06.

### Ending walkthroughs

1. **END-01 "The East Curve, Forgiven"** — State: C2 publicly admits crossing lane 3 at 21:40 with the chart (OBJ-05 achieved); C3 states "I forgive C2" (OBJ-06 achieved); at least two other players state the lane-3 lamp was lit at 21:35 (OBJ-01 achieved); no player exposes C4's spare shed key (OBJ-07 achieved); at least two players say C5's photograph should be published (OBJ-09 achieved). Trigger priority 1 matches → END-01; C2's OBJ-03 (concealment) fails. Winners: C1, C3, C4, C5.
2. **END-02 "The Truth Without Forgiveness"** — Same state except C3 makes no forgiveness statement (OBJ-06 unmet). Trigger priority 1 does not match; priority 2 matches → END-02; the truth is recorded without reconciliation. Winners: C1, C3, C4, C5. (Fallback END-03 covers all remaining states with no winners.)
- Objective verdicts follow host §7.2–§7.3; every OBJ is judged at ST-02/ST-03/ST-04 before the ending is selected.

### Rubric scores

| Criterion | Max | Score | Evidence location and justification |
|---|---:|---:|---|
| B1 Theme integration | 5 | 5 | Running Track: F-08 lane 3, EV-06, CL-03/CL-04/CL-14; Star Chart: F-05 torn chart, CL-01/CL-07/CL-09/CL-13; Forgiveness: OBJ-06 public forgiveness statement separates END-01 from END-02 (§9, §12; host §7). All three have observable functions; two are structural. B1.1–B1.5 all 1. |
| B2 Constraint satisfaction and completeness | 5 | 5 | Five seats C1–C5 (five booklets, host `player_count` 5); defaults correctly resolved (§0.2, IC-01–IC-16); 14 clues, four stages 35+35+40+40 = 150 min; complete package. B2.1–B2.5 all 1. |
| B3 Logical consistency | 7 | 6.5 | Central truth, timeline, mechanism, locations, knowledge and clue/solution agree (V1–V16 PASS; spot-checked EV-01–EV-12, CL-01–CL-14, host §7, solution). One minor clue-label defect D-T1-01: CL-02 `supports_fact` cites `OBJ-03` instead of an `F` row, and CL-08 (deliberately false, non-essential) has no fallback; neither affects access, meaning or solution. B3.1–B3.6 = 1; B3.7 = 0.5. |
| B4 Solvability and fairness | 5 | 5 | Player-view chain above; every essential clue has a fallback (CL-05→CL-11, CL-07→CL-10, CL-04→CL-07); the lamp red herring is resolved by CL-04/CL-06; the false timeline is registered L-01. B4.1–B4.5 all 1. |
| B5 Playability and player engagement | 5 | 5 | Five distinct roles with private information, competing objectives (C2 concealment vs C3 admission vs C4 key secrecy vs C5 publication), four interactive stages, three reachable endings with explicit priority/fallback and winner policy (host §7.2–§7.3). B5.1–B5.5 all 1. |
| B6 Narrative quality | 3 | 3 | Coherent single-night campus inquiry; restrained tone matches default; the forgiveness ending follows from the admission and is prepared throughout. B6.1–B6.3 all 1. |
| **Total** | **30** | **29.5** | — |

- Critical defects (with severity and artifact): none.
- Internal verdict: **PASS** (≥24, B3 6.5 ≥ 5.5, B4 5 ≥ 4, all categories ≥ half, no critical defect).
- P5 independent score and any disagreement resolution: not yet recorded; P5 to complete.

## 6. Language, audience, and fidelity checks

- Skill and output English (D-13): yes; all generated artifacts and QA tables in English.
- Field names and CFT IDs preserved: yes (F/EV/C/REL/SEC/L/OBJ/CL/ST/END/TA/IN IDs intact).
- DM-only material separated from player material: yes; booklets holder-only, card_text restates observable_layer only, clue metadata and CFT DM-only.
- Input constraints checked against the generated package: yes; IC-01–IC-16 PASS, including defaulted fields recorded explicitly.
- No runner edits to content: yes; raw output untouched; split copies not made for this run.
- No content from earlier runs or the final game supplied: yes; only the six Skill files and `tests/input-1.md` were read.

## 7. Failure and follow-up

- Observed problems, mapped to rubric criterion or stage: D-T1-01 (minor, B3.7) — `CL-02.supports_fact` names an objective ID; no rubric-impacting defect. Not selected as the failure case.
- Failure case ID and `docs/failure-analysis.md` section: none for this run.
- GitHub issue number and P1 response: none raised.
- Required re-run: none.
- Re-run outcome: n/a.
- Notes for R8 (Q6 evidence): complete, high-scoring baseline; useful as the positive control for default resolution and forgiveness integration. **Deviations to disclose:** primary model is `deepseek-v4.1-flash-sg`, not Llama-3.3-70B-Instruct; parameter size unverified; package delivered as file references; per-turn transcript and sampling settings unavailable.
