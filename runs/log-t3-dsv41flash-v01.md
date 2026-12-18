# Run Log — t3-dsv41flash-v01

## 1. Provenance

| Field | Value |
|---|---|
| Run ID | `t3-dsv41flash-v01` |
| Date and time (Asia/Shanghai) | 2026-12-18; output completed 16:36:11 |
| Executor | P6 |
| Run purpose | baseline T3 (hard, six players, bounded supernatural, 120 minutes, non-campus) |
| Input file | `tests/input-3.md` |
| Input SHA-256 | `dd0e6c324d1ff7dba441aa5fe78d8e385982d0cb1aec6c0357dee1e39f03a2ad` |
| Skill tag | `v0.1-skill` (placed on `88306c9`; the six tested files are the `88306c9` blobs) |
| Skill commit | `88306c9f94977dc50179db5a994caa79ca7e2cf1` |
| Skill file hashes | `SKILL.md` `0bc577bf…9fa9a2`; `canonical-facts-schema.md` `c553b7af…6092af`; `consistency-checklist.md` `1a65508a…c054a80d`; `character-booklet-template.md` `0fbdece4…54f3002`; `clue-card-template.md` `d00d6218…e4d07b`; `host-guide-template.md` `cf25cd7f…7d92bad` |
| Model identifier (exact) | `deepseek-v4.1-flash-sg` (WorkBuddy sub-agent runtime) |
| Provider / endpoint | WorkBuddy desktop (host `workbuddy-desktop`); endpoint not exposed |
| Parameter size evidence | not exposed; "about 70B or fewer" **not verified** (see §7) |
| Quantisation / deployment note | not exposed |
| Temperature / top_p / max output tokens / seed / system prompt | unavailable |
| Context or output limit issues | none observed |
| Number of continuations | 1 (Stage 7 appended on continuation) |
| Transcript path | `runs/run-t3-dsv41flash-v01/transcript.md` |
| Output status | complete |

## 2. Input and contract values

- Input used verbatim: yes.
- Effective D-3 values: theme set Running Track / Star Chart / Forgiveness; players 6; setting remote island astronomy retreat with an outdoor running circuit, storm-isolated, limited supernatural permitted; genre speculative mystery and interpersonal drama; tone unsettling, emotionally serious, tense with empathy; difficulty hard; supernatural true; playtime 120; forbidden elements: time travel/retrospective alteration; amnesia as a convenient explanation; a supernatural revelation that directly announces the final answer; puzzles needing external astronomical data or specialist knowledge; graphic violence; special requirements: exactly one clearly stated supernatural rule with limits demonstrated before any deduction depends on it; two distinct obtainable evidence routes, neither DM-only; individually adjudicable objectives and meaningful contributions for all six; at least two reachable endings; explicit rules for simultaneous/conflicting ending triggers; central truth fixed across endings; fit rounds, final accusation and adjudication into 120 minutes.
- Input valid under the contract: yes.

## 3. Stage 0–7 execution record

| Stage | Required output | Produced? | Location in raw output | Notes |
|---|---|---|---|---|
| 0 Input parsing and validation | Normalised Input and Input Constraint Map | yes | lines 1–47 | IC-01–IC-23 |
| 1 Canonical facts | complete CFT, digest, V1–V16 results | yes | lines 48–319 | F-01–F-12, EV-01–EV-12, C1–C6, REL, 10 SEC, L-01–L-02, OBJ-01–OBJ-12, CL-01–CL-16, ST-01–ST-04, END-01–END-03, K matrix, TA, IN, digest, V1–V16 PASS |
| 2 Planning and allocation | allocation and evidence outline | yes | lines 320–391 | Allocation, opening/holder/later, clue-to-fact map, release/settlement, deduction outline, Stage 2 gate |
| 3 Character booklets | one complete booklet per seat | yes | lines 392–1034 | C1–C6 |
| 4 Clue cards | cards and system list | yes | lines 1035–1357 | CL-01–CL-16 cards and system list |
| 5 Host guide | guide with endings, winner rule, settlement | yes | lines 1358–1583 | Cover, truth, stages, release, events, adjudication, settlement, fairness |
| 6 Final solution | CFT-backed proof and evidence chain | yes | lines 1584–1676 | Truth, timeline, mechanism, routes, clues, lies, supernatural rule |
| 7 Consistency QA | K1–K17 PASS/FIX table and input gate | yes | lines 1677–1755 | 17 PASS, 0 FIX; one pre-QA alignment; IC-01–IC-23 PASS |

## 4. Evidence inventory

| Evidence | Produced? | Location / summary |
|---|---|---|
| Complete CFT and section-16 Facts Digest | yes | lines 48–319 |
| V1–V16 results | yes | lines 305–318; all PASS |
| Character booklets | yes | C1–C6, lines 392–1034 |
| Clue cards and system list | yes | lines 1035–1357; 16 cards |
| Host guide | yes | lines 1358–1583 |
| Final solution | yes | lines 1584–1676 |
| K1–K17 PASS/FIX table | yes | lines 1681–1702; 17 PASS |
| Input Constraint Gate | yes | lines 1709–1748; IC-01–IC-23 PASS |
| Repair record (rounds, targets, re-run checks) | yes | lines 1703–1707; 0 repair rounds, one pre-QA alignment of END-01 |
| Final output status | complete | — |

Generator-reported results (record, do not accept as proof):

- V1–V16: all PASS
- K1–K17: 17 PASS, 0 FIX
- Input Constraint Gate: IC-01–IC-23 PASS
- Repair rounds used: 0

## 5. Independent assessment

### Player-view proof chain

- Chain: CL-11 (C1's 21:42 echo account: Marrow names Voss and the recut plate; Voss says "Then the record stays closed") + CL-02 (Meridian Echo rule demonstrated at 22:18: sound only, room-bound, one replay per flash, corridor speech not replayed) + CL-10 (gate log: V-2 tag 21:36 and 21:51) + CL-13 (C4 sees a navy-jacketed figure cross the north gate into the service door at 21:36) + CL-14 (Voss's torn cuff, brass pin loop, track clay) + CL-03 (bent brass pin with navy wool under the platform) → Voss entered the Meridian Room at 21:36 and pulled the brake lever by hand, causing Marrow's fall (F-01–F-08). CL-07 (fresh file marks on the display plate) + CL-09 (second plate in the cabinet) + CL-08 (June's letter) establish the recut-plate motive; CL-05/CL-06/CL-12 reconstruct the mechanism; CL-04 is a compatible red herring (service door is the staff route).
- Release conditions: ST-01 CL-01–CL-05; ST-02 CL-06, CL-07, CL-08, CL-10, CL-11, CL-16; ST-03 CL-09, CL-12, CL-13, CL-14; ST-04 CL-15. EV-10 demonstrates the echo at ST-01 before CL-11 is used.
- Alternative explanations considered: an outsider via the service door (CL-04) is resolved by CL-10/CL-14 (staff route, Voss's cuff and gate log); C2's lodge alibi (L-01) is exposed by CL-10/CL-13/CL-14; the official "running accident" account (L-02) is exposed by CL-08/CL-09/CL-13/CL-15/CL-16.
- Missing or inaccessible links: **yes — see failure F1 below.** The location of the original plate and June's letter is contradictory (desk vs cabinet), so the stated access route for CL-08/CL-09 does not match the recorded timeline, although fallback routes exist.

### Ending walkthroughs

1. **END-01 "The Corrected Chart"** (priority 1) — State at ST-04: at least three public accusations name C2; both CL-09 and CL-08 have been publicly presented by ST-03; the ST-02 brake test occurred; C4's identity was heard by at least three players. Winners C1, C5, C6 (OBJ-01, OBJ-09, OBJ-11); C2's OBJ-03 fails. Truth F-01–F-12 unchanged.
2. **END-02 "The Mercy of the Storm"** (priority 2) — State: END-01 not matched; at least three players state June's death was not a running accident; C2 publicly admits concealment; C4 makes a public forgiveness or refusal statement naming C2. Winners C3, C4 (OBJ-05, OBJ-07). (END-03 is the unconditional fallback with winner C2; all endings share F-01–F-12.)
- Host §7 fixes the decision order (select ending → settle every objective → announce winners); triggers use recorded statements, not ending-judged objectives.

### Rubric scores

| Criterion | Max | Score | Evidence location and justification |
|---|---:|---:|---|
| B1 Theme integration | 5 | 4.5 | Running Track: F-12, EV-06, CL-10, CL-13, CL-04; Star Chart: F-10 recut plate, CL-07/CL-09/CL-15; Forgiveness: OBJ-08 (C4's public forgiveness/refusal) and END-02 trigger, C6's unforgiven teammate backstory (CL-16/relationship rows). Three themes have functions, two structural; B1.5 = 0.5 because the forgiveness link sits on a secondary objective and one ending branch rather than the central mechanism. |
| B2 Constraint satisfaction and completeness | 5 | 5 | Six seats C1–C6; island retreat; four stages ST-01–ST-04 = 25+30+30+35 = 120 min, with final accusation and settlement inside ST-04; one supernatural rule (F-11) with limits demonstrated at EV-10 before CL-11; two routes A/B; 12 objectives; 3 endings with priority/fallback; forbidden elements absent. B2.1–B2.5 = 1. |
| B3 Logical consistency | 7 | 5.0 | **F1:** EV-05 (line 83) puts the original plate and June's letter on the chart desk at 20:50 on 14 Nov, but CL-08 trigger (line 192) / host §4 (line 1488) put the letter in the chart cabinet, CL-09 trigger (line 193) / observable (line 214) / host §4 (line 1489) put the original plate in the locked cabinet, and END-03 (line 238) says "The original plate remains in its cabinet; June's letter remains on the desk." No EV row moves either object from the desk to the cabinet. The solution timeline (line 1602) repeats the desk placement. B3.3 = 0 (important object location contradicts the established access route); B3.7 = 0 (essential clues CL-08/CL-09 contradict the recorded location); B3.1/2/4/5/6 = 1. |
| B4 Solvability and fairness | 5 | 5 | Two independent routes (solution §6.4); every essential clue has a fallback (CL-08→CL-15, CL-09→CL-07); the echo rule's limits are demonstrated at ST-01; CL-04 red herring is compatible and resolved; CL-11 incomplete is cross-checked by CL-06/CL-10. The F1 contradiction is DM-facing (EV-05/END-03) and the player route (open the cabinet) still yields both clues, so access is not blocked. B4.1–B4.5 = 1. |
| B5 Playability and player engagement | 5 | 4.5 | Six distinct roles with private information, 12 objectives (primary + secondary each), four stages, three endings with fixed winner lists and explicit priority. B5.3 = 0.5: several secondary objectives (e.g. OBJ-08 forgiveness/refusal) are thin relative to the main accusation. B5.1/2/4/5 = 1. |
| B6 Narrative quality | 3 | 3 | Storm-bound island, archive, echo and the 1987 death form one connected, serious scenario; the echo's limits are established before use; the ending preserves the truth. B6.1–B6.3 = 1. |
| **Total** | **30** | **27.0** | — |

- Critical defects: **F1 (major, not critical)** — unresolved object-location contradiction between EV-05/solution timeline and CL-08/CL-09/host §4/END-03. It does not make the central solution unreachable (fallbacks exist, the truth F-01–F-12 is unaffected), so it is not one of the critical-defect categories in `docs/evaluation-plan.md` §5; it does, however, fail the B3 threshold.
- Internal verdict: **FIX** — B3 5.0 is below the 5.5 threshold, despite total 27.0 ≥ 24 and B4 5 ≥ 4.
- P5 independent score and any disagreement resolution: not yet recorded; P5 to complete.

## 6. Language, audience, and fidelity checks

- Skill and output English (D-13): yes.
- Field names and CFT IDs preserved: yes.
- DM-only material separated from player material: yes.
- Input constraints checked against the generated package: yes; IC-01–IC-23 PASS by the generator; independent review confirms all input constraints except the internal location consistency above.
- No runner edits to content: yes.
- No content from earlier runs or the final game supplied: yes.

## 7. Failure and follow-up

- Observed problems, mapped to rubric criterion or stage: F1 — clue-object location drift, B3.3/B3.7; hypothesis: schema §10 did not lock clue-object locations to EV/GF rows and K5 checked only character locations, so Stage 7 passed the contradiction.
- Failure case ID and `docs/failure-analysis.md` section: **F1**, §2.
- GitHub issue number and P1 response: recorded as `p6-issue-01` in commit `0c31f71` (owner P2 for schema/checklist); no GitHub issue was opened (see failure-analysis §5 for this limitation).
- Required re-run: same input (`tests/input-3.md`), same model and settings, Skill `v1.0-skill` — run `fix-f1-dsv41flash-v10`.
- Re-run outcome: F1 no longer reproduced; see `runs/log-fix-f1-dsv41flash-v10.md`.
- Notes for R8 (Q6 evidence): this is the selected failure case. **Deviations to disclose:** model `deepseek-v4.1-flash-sg` (not Llama-3.3-70B-Instruct), parameter size unverified, package delivered as file references, transcript/settings unavailable, one continuation.
