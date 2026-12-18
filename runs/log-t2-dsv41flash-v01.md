# Run Log — t2-dsv41flash-v01

## 1. Provenance

| Field | Value |
|---|---|
| Run ID | `t2-dsv41flash-v01` |
| Date and time (Asia/Shanghai) | 2026-12-18; output completed 16:34:50 |
| Executor | P6 |
| Run purpose | baseline T2 (easy, short, non-campus; all fields explicit) |
| Input file | `tests/input-2.md` |
| Input SHA-256 | `343613e7cdf2eef8c6bfafd4470ca79fbf48faaca8c4e5f3891dc16ccd90b7ad` |
| Skill tag | `v0.1-skill` (placed on `88306c9`; the six tested files are the `88306c9` blobs) |
| Skill commit | `88306c9f94977dc50179db5a994caa79ca7e2cf1` |
| Skill file hashes | `SKILL.md` `0bc577bf…9fa9a2`; `canonical-facts-schema.md` `c553b7af…6092af`; `consistency-checklist.md` `1a65508a…c054a80d`; `character-booklet-template.md` `0fbdece4…54f3002`; `clue-card-template.md` `d00d6218…e4d07b`; `host-guide-template.md` `cf25cd7f…7d92bad` |
| Model identifier (exact) | `deepseek-v4.1-flash-sg` (WorkBuddy sub-agent runtime) |
| Provider / endpoint | WorkBuddy desktop (host `workbuddy-desktop`); endpoint not exposed |
| Parameter size evidence | not exposed; "about 70B or fewer" **not verified** (see §7) |
| Quantisation / deployment note | not exposed |
| Temperature / top_p / max output tokens / seed / system prompt | unavailable |
| Context or output limit issues | none observed |
| Number of continuations | 0 |
| Transcript path | `runs/run-t2-dsv41flash-v01/transcript.md` |
| Output status | complete |

## 2. Input and contract values

- Input used verbatim: yes.
- Effective D-3 values: theme set Running Track / Star Chart / Forgiveness; players 4; setting contemporary public community sports centre in a coastal town during a weekend reunion festival; genre social mystery and light comedy; tone warm, witty, hopeful; difficulty easy; supernatural false; playtime 90; forbidden elements: death or serious physical injury as the central incident; supernatural/paranormal explanations; puzzles needing specialist knowledge or external research; special requirements: at most three gameplay rounds in 90 minutes; accessible evidence without calculations/specialist knowledge; a fair in-game recovery route if a player refuses to share an essential clue; meaningful personal objectives and multiple endings.
- Input valid under the contract: yes; all fields supplied and valid.

## 3. Stage 0–7 execution record

| Stage | Required output | Produced? | Location in raw output | Notes |
|---|---|---|---|---|
| 0 Input parsing and validation | Normalised Input and Input Constraint Map | yes | lines 1–45 | 10 fields, IC-01–IC-17, Stage 0 gate PASS |
| 1 Canonical facts | complete CFT, digest, V1–V16 results | yes | lines 46–272 | F-01–F-10, EV-01–EV-10, C1–C4, 12 REL edges, 8 SEC, L-01–L-03, OBJ-01–OBJ-08, CL-01–CL-12, ST-01–ST-03, END-01–END-03, K matrix, TA, IN, digest, V1–V16 PASS |
| 2 Planning and allocation | allocation and evidence outline | yes | lines 273–359 | Allocation, opening/holder/later split, clue-to-fact map, release/settlement, deduction outline |
| 3 Character booklets | one complete booklet per seat | yes | lines 360–773 | C1–C4 |
| 4 Clue cards | cards and system list | yes | lines 774–1053 | CL-01–CL-12 cards and clue system list |
| 5 Host guide | guide with endings, winner rule, settlement | yes | lines 1054–1269 | Cover, truth, stages, release, events, adjudication, settlement, fairness |
| 6 Final solution | CFT-backed proof and evidence chain | yes | lines 1270–1368 | Truth, timeline, mechanism, clues, lies, fairness |
| 7 Consistency QA | K1–K17 PASS/FIX table and input gate | yes | lines 1369–1436 | 17 PASS, 0 FIX, 0 repair rounds; IC-01–IC-17 PASS |

## 4. Evidence inventory

| Evidence | Produced? | Location / summary |
|---|---|---|
| Complete CFT and section-16 Facts Digest | yes | §1.1–§1.14, lines 50–272 |
| V1–V16 results | yes | §1.15, lines 248–272 |
| Character booklets | yes | C1–C4, lines 360–773 |
| Clue cards and system list | yes | lines 774–1053; 12 cards |
| Host guide | yes | lines 1054–1269 |
| Final solution | yes | lines 1270–1368 |
| K1–K17 PASS/FIX table | yes | lines 1388–1409 |
| Input Constraint Gate | yes | lines 1410–1431; IC-01–IC-17 PASS |
| Repair record (rounds, targets, re-run checks) | yes | 0 rounds |
| Final output status | complete | — |

Generator-reported results (record, do not accept as proof):

- V1–V16: all PASS
- K1–K17: 17 PASS, 0 FIX
- Input Constraint Gate: IC-01–IC-17 PASS
- Repair rounds used: 0

## 5. Independent assessment

### Player-view proof chain

- Chain: CL-01 Star Chart board (magnets, lower latch open) + CL-04 C3 left it unlatched at 17:55 + CL-05 18:06 photo of C2 in the Hall doorway with a green timing bag + CL-11 public shared-album fallback + CL-08 green bag with the "Mara Ellery" plate on the cage shelf → C2 lifted the plate at 18:05 and hid it in the cage (F-01/F-06/F-07). CL-02/CL-03 establish the Sunday apology that C2 wanted to prevent; CL-07 C2's unsent note and CL-10 C2's admission confirm motive (F-05); CL-09/CL-12 establish C4 as Mara Ellery's son (F-10); CL-06 is the 2018 timing-sheet carbon (F-09).
- Release conditions: ST-01 CL-01–CL-04; ST-02 CL-05–CL-08; ST-03 CL-09–CL-12. CL-05 is C4-held but CL-11 is a public recovery route at ST-03; CL-08/CL-10 are public searches.
- Alternative explanations considered: a stranger/outsider taking the plate is excluded by the closed Hall and the bag found in the cage; C1's own motive is excluded because she did not know the plate was gone until 18:20 (EV-06); C4's "neutral volunteer" claim (L-02) is exposed by CL-09/CL-12.
- Missing or inaccessible links: none found; every essential clue is obtainable and has a fallback, including the input's required recovery route for a refused clue.

### Ending walkthroughs

1. **END-01 "The Open Lap"** — State at ST-03: plate returned to the Star Chart and C1 commits to the Sunday 11:00 apology (OBJ-01 achieved); C1 has not publicly read the 2018 confession (OBJ-03 unmet); the 2018 carbon is on the record table and read aloud by someone other than C3 (OBJ-05 achieved); C4 announces a final podcast decision (OBJ-07 achieved). Priority 1 matches → END-01. Winners C1, C3, C4; C2's OBJ-03 fails.
2. **END-02 "The Quiet Handoff"** — State: C1 does not read the confession (OBJ-03 achieved), plate not restored/C1 does not commit (OBJ-01 unmet), carbon not read publicly (OBJ-05 unmet), C4 announces a decision (OBJ-07 achieved). Priority 2 matches → END-02. Winners C2, C4. (END-03 is the unconditional fallback with no winner, explained in `closing_points`.)
- Settlement is fixed at ST-03 for all eight objectives before ending selection; missing records count as not matching.

### Rubric scores

| Criterion | Max | Score | Evidence location and justification |
|---|---:|---:|---|
| B1 Theme integration | 5 | 5 | Running Track: reunion relay, 2018 timing sheet, Reunion Lap route; Star Chart: the Founders' Star Chart and the Mara Ellery plate (F-01/F-04/F-06); Forgiveness: C1's public apology and C4's decision to publish/pause/replace the podcast (OBJ-01/OBJ-07, END-01/END-02). All three carry consequences; B1.1–B1.5 = 1. |
| B2 Constraint satisfaction and completeness | 5 | 5 | Four seats C1–C4; community sports centre; warm/light-comedy tone; easy (12 clues, direct observations, no arithmetic); 90 min in three 30-minute rounds (IC-14); no death/injury; public recovery routes; 8 objectives and 3 endings. B2.1–B2.5 = 1. |
| B3 Logical consistency | 7 | 7 | F-01–F-10, EV-01–EV-10, CL-01–CL-12, host §§1–7 and solution agree; lies L-01–L-03 registered and exposed by CL-05/CL-09/CL-11/CL-12; no accidental contradiction found. B3.1–B3.7 = 1. |
| B4 Solvability and fairness | 5 | 5 | Easy chain above; CL-05 has public fallback CL-11; CL-07/CL-08/CL-10 form an independent route; no specialist knowledge; red herrings none (easy setting). B4.1–B4.5 = 1. |
| B5 Playability and player engagement | 5 | 4.5 | Distinct roles and private information for all four; competing objectives (C1 apology, C2 concealment, C3 record, C4 podcast); three rounds with accusation; three endings with fixed winners. B5.2 = 0.5: the culprit C2 opens knowing F-01–F-09 (the whole central incident), which weakens asymmetry for one seat. B5.1/3/4/5 = 1. |
| B6 Narrative quality | 3 | 3 | Connected, warm and economical; the plate mystery, the 2018 sheet and C4's identity converge in the Sunday ceremony. B6.1–B6.3 = 1. |
| **Total** | **30** | **29.5** | — |

- Critical defects: none.
- Internal verdict: **PASS**.
- P5 independent score and any disagreement resolution: not yet recorded; P5 to complete.

## 6. Language, audience, and fidelity checks

- Skill and output English (D-13): yes.
- Field names and CFT IDs preserved: yes.
- DM-only material separated from player material: yes; booklets holder-only, card_text observation-only, metadata DM-only.
- Input constraints checked against the generated package: yes; IC-01–IC-17 PASS (three rounds, accessible evidence, recovery route, objectives/endings).
- No runner edits to content: yes.
- No content from earlier runs or the final game supplied: yes.

## 7. Failure and follow-up

- Observed problems, mapped to rubric criterion or stage: D-T2-01 (minor, B5.2) — culprit C2 opens with F-01–F-09; no rubric-impacting contradiction. Not selected as the failure case.
- Failure case ID and `docs/failure-analysis.md` section: none for this run.
- GitHub issue number and P1 response: none raised.
- Required re-run: none.
- Re-run outcome: n/a.
- Notes for R8 (Q6 evidence): shows generalisation to a non-campus, four-player, easy, 90-minute game and compliance with the special recovery-route clause. **Deviations to disclose:** model `deepseek-v4.1-flash-sg` (not Llama-3.3-70B-Instruct), parameter size unverified, package delivered as file references, transcript/settings unavailable.
