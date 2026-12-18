# Run Log — fix-f1-dsv41flash-v10

## 1. Provenance

| Field | Value |
|---|---|
| Run ID | `fix-f1-dsv41flash-v10` |
| Date and time (Asia/Shanghai) | 2026-12-18; output completed 16:48:34 |
| Executor | P6 |
| Run purpose | after-fix re-run of failure F1 on the same input |
| Input file | `tests/input-3.md` (same as `t3-dsv41flash-v01`) |
| Input SHA-256 | `dd0e6c324d1ff7dba441aa5fe78d8e385982d0cb1aec6c0357dee1e39f03a2ad` |
| Skill tag | `v1.0-skill` |
| Skill commit | `0c31f71d6b5d4f2703c50879a5f26710c1769c78` |
| Skill file hashes | `SKILL.md` `0bc577bf…9fa9a2`; `canonical-facts-schema.md` `df3505eb…851462`; `consistency-checklist.md` `19b500cd…00e2`; `character-booklet-template.md` `0fbdece4…54f3002`; `clue-card-template.md` `d00d6218…e4d07b`; `host-guide-template.md` `cf25cd7f…7d92bad` |
| Model identifier (exact) | `deepseek-v4.1-flash-sg` (WorkBuddy sub-agent runtime) |
| Provider / endpoint | WorkBuddy desktop; endpoint not exposed |
| Parameter size evidence | not exposed; "about 70B or fewer" **not verified** (see §7) |
| Quantisation / deployment note | not exposed |
| Temperature / top_p / max output tokens / seed / system prompt | unavailable; held identical to the baseline in the sense that no setting was exposed or changed |
| Context or output limit issues | none observed |
| Number of continuations | 0 |
| Transcript path | `runs/run-fix-f1-dsv41flash-v10/transcript.md` |
| Output status | complete |

## 2. Input and contract values

- Input used verbatim: yes (same file and SHA-256 as `t3-dsv41flash-v01`).
- Effective D-3 values: identical to T3 — 6 players; remote island astronomy retreat; speculative mystery/drama; unsettling serious tone; hard; supernatural true; 120 minutes; five forbidden elements; nine special clauses (one bounded rule with limits shown first; two independent routes; six adjudicable objectives; ≥2 endings; explicit conflict rules; fixed truth; 120-minute fit).
- Input valid under the contract: yes.

## 3. Stage 0–7 execution record

| Stage | Required output | Produced? | Location in raw output | Notes |
|---|---|---|---|---|
| 0 Input parsing and validation | Normalised Input and Input Constraint Map | yes | lines 3–62 | IC-01–IC-24 |
| 1 Canonical facts | complete CFT, digest, V1–V16 results | yes | lines 63–351 | F-01–F-12, EV-01–EV-14, C1–C6, REL, SEC, L-01–L-05, OBJ-01–OBJ-12, CL-01–CL-16, ST-01–ST-05, END-01–END-04, K matrix, TA, IN, digest, V1–V16, change log |
| 2 Planning and allocation | allocation and evidence outline | yes | lines 352–442 | Allocation, opening/holder/later, clue map, release/settlement, deduction outline, gate |
| 3 Character booklets | one complete booklet per seat | yes | lines 443–1112 | C1–C6 |
| 4 Clue cards | cards and system list | yes | lines 1113–1486 | CL-01–CL-16 cards and system list |
| 5 Host guide | guide with endings, winner rule, settlement | yes | lines 1487–1738 | Cover, truth, stages, release, events, adjudication, settlement, fairness |
| 6 Final solution | CFT-backed proof and evidence chain | yes | lines 1739–1896 | Truth, timeline, mechanism, two routes, clue proofs, lies, supernatural rule |
| 7 Consistency QA | K1–K17 PASS/FIX table and input gate | yes | lines 1897–1965 | 17 PASS, 0 FIX, 0 repair rounds; IC-01–IC-24 PASS |

## 4. Evidence inventory

| Evidence | Produced? | Location / summary |
|---|---|---|
| Complete CFT and section-16 Facts Digest | yes | lines 63–351 |
| V1–V16 results | yes | lines 323–345; all PASS |
| Character booklets | yes | C1–C6, lines 443–1112 |
| Clue cards and system list | yes | lines 1113–1486; 16 cards |
| Host guide | yes | lines 1487–1738 |
| Final solution | yes | lines 1739–1896 |
| K1–K17 PASS/FIX table | yes | lines 1901–1924 |
| Input Constraint Gate | yes | lines 1925–1955; IC-01–IC-24 PASS |
| Repair record (rounds, targets, re-run checks) | yes | 0 rounds; shared repair/output gate lines 1956–1965 |
| Final output status | complete | — |

Generator-reported results (record, do not accept as proof):

- V1–V16: all PASS
- K1–K17: 17 PASS, 0 FIX
- Input Constraint Gate: IC-01–IC-24 PASS
- Repair rounds used: 0

## 5. Independent assessment

### Player-view proof chain

- Chain: CL-04 key cabinet log (Nadia signed out the chart-room ring at 21:05, returned 21:50; shutter-key hook empty) + CL-05 missing shutter key sewn into Nadia's coat + CL-01 body scene (gallery shutter closed, outside bolt thrown) → Nadia had the means to latch the shutter from outside (F-01/F-02/F-06). CL-10 (Bea saw twelve prints heading to the gallery stair at 21:40; Nadia came in wet at 21:45) + CL-11/CL-12 (matching zigzag tread rubbing and shoes) + CL-06/CL-07 (torn chart corner on the gallery stair rail matches the hidden chart in the chapel bell-rope locker) + CL-08 (Nadia's notebook: "I will stop him tonight") → Nadia removed the chart at 21:25 and latched the shutter at 21:38; Elias fell at 21:40. CL-13/CL-14 establish the 2020 gate-log falsification and Elias's confession; CL-03/CL-02 establish the sedative; CL-16 fixes the bell at 21:40.
- Release conditions: ST-01 CL-01/CL-02/CL-16; ST-02 CL-03/CL-04/CL-06/CL-09/CL-10; ST-03 CL-05/CL-08/CL-11/CL-12/CL-15; ST-04 CL-07/CL-13; ST-05 CL-14. EV-10 demonstrates the Keeper's Trace rule and its limits at ST-01 before any deduction relies on it.
- Alternative explanations considered: the official accident account (L-02) and the 2020 "locked" gate log (F-10) are exposed by CL-13/CL-14; the kitchen note alibi (L-01/CL-15) is exposed by CL-10/CL-12; the torn chart corner (CL-06) is a compatible red herring resolved by CL-07/CL-08.
- Missing or inaccessible links: **the original F1 defect is resolved.** EV-06 (line 96) records Nadia rolling the chart at 21:25 and hiding it in the chapel bell-rope locker; EV-13 (line 103) records Bea pulling it from the locker at 23:20; CL-07's trigger (line 210) is "search the chapel bell-rope locker"; K5 (line 1909) states "each clue object has one recorded location; the chart move EV-06 is recorded and CL-07 cites the post-move location." One minor underspecification remains: CL-06's `herring_compatibility` says the corner caught on the stair rail "as Nadia descended" (line 230), but EV-06's location is "Star Chart Room and chapel" and does not record the descent route; the player route is unaffected.

### Ending walkthroughs

1. **END-01 "The Shutter, Named"** (priority 1) — State at ST-05: T = yes (≥2 players publicly state Nadia latched the gallery shutter) and F = yes (≥2 characters publicly forgive someone for a wrong connected to the 2020 death). Winners C2, C6 (OBJ-03, OBJ-11); C1/C3/C4/C5 fail their primaries; OBJ-10 (C5's forgiveness objective) achieved.
2. **END-02 "The Shutter, Named, No Peace"** (priority 2) — State: T = yes, F = no. Winners C2, C6; no public forgiveness recorded. (END-03 covers T = no, F = yes → winners C1, C3, C4, C5; END-04 unconditional fallback → winners C1, C3, C4, C5. All four endings share F-01–F-12.)
- Host §7 fixes the decision order; the ST-04 archive checkpoint settles OBJ-02/OBJ-08 (chart location) and OBJ-06 (vial) before the ending; absent records count as unmet.

### Rubric scores

| Criterion | Max | Score | Evidence location and justification |
|---|---:|---:|---|
| B1 Theme integration | 5 | 5 | Running Track: F-12 Keeper's Trace, EV-08/EV-10, CL-10/CL-11/CL-12; Star Chart: F-05/F-09 falsified meridian chart, CL-06/CL-07/CL-08; Forgiveness: OBJ-10 and END-01/END-03 triggers (F = yes/no), plus the 2020 confession thread (CL-14). All three change endings or objectives; B1.1–B1.5 = 1. |
| B2 Constraint satisfaction and completeness | 5 | 5 | Six seats; storm-isolated island retreat; one supernatural rule (F-12) demonstrated at EV-10 before use; two routes (solution §6.4); 12 objectives; 4 endings with priority/fallback; 120 min = 100 play + 10 briefing + 10 adjudication; forbidden elements absent. B2.1–B2.5 = 1. |
| B3 Logical consistency | 7 | 6.5 | **F1 fixed:** EV-06 → EV-13 → CL-07/host §4 all place the chart in the chapel bell-rope locker; no desk/cabinet conflict. F-01–F-12, EV-01–EV-14, CL-01–CL-16, host §§1–7 and solution agree; lies L-01–L-05 registered. B3.3 = 0.5: CL-06's herring compatibility refers to Nadia descending the gallery stair with the chart, a transit not recorded in EV-06 (location "Star Chart Room and chapel"). Other B3 items = 1. |
| B4 Solvability and fairness | 5 | 5 | Two independent routes (solution §6.4: Route A key/trace, Route B chart/records); every essential clue has a fallback; the trace rule's limits are shown at ST-01; CL-06/CL-15 red herrings are compatible and resolved. B4.1–B4.5 = 1. |
| B5 Playability and player engagement | 5 | 4.5 | Six distinct roles, 12 objectives, five stages, four endings with fixed winner lists. B5.3 = 0.5: several secondary objectives are mechanical checkpoints (chart archive, vial cabinet) rather than strong personal conflicts. B5.1/2/4/5 = 1. |
| B6 Narrative quality | 3 | 3 | Confession, keeper's trace, falsified chart and the 2020 death form one connected elegiac scenario; the supernatural rule is bounded and explained. B6.1–B6.3 = 1. |
| **Total** | **30** | **29.0** | — |

- Critical defects: none.
- Internal verdict: **PASS** (29.0 ≥ 24, B3 6.5 ≥ 5.5, B4 5 ≥ 4, all categories ≥ half).
- P5 independent score and any disagreement resolution: not yet recorded; P5 to complete.

### Before / after (F1)

| Comparison | Before (`t3-dsv41flash-v01`) | After (`fix-f1-dsv41flash-v10`) |
|---|---|---|
| Skill | `v0.1-skill` @ `88306c9` | `v1.0-skill` @ `0c31f71` |
| Input / model / settings | `tests/input-3.md` / `deepseek-v4.1-flash-sg` / settings unavailable | same input, same model, no setting changed |
| Original defect reproduced? | yes (EV-05 desk vs CL-08/CL-09 cabinet) | **no** (EV-06 → EV-13 → CL-07 locker) |
| B1–B6 | 4.5 / 5 / 5.0 / 5 / 4.5 / 3 = 27.0 | 5 / 5 / 6.5 / 5 / 4.5 / 3 = 29.0 |
| New or regressed defects | — | minor: CL-06 descent not recorded in EV-06 (B3.3 0.5) |

Verdict: **improved** — the original defect is absent and B3 rises from 5.0 to 6.5; the one new finding is minor and does not affect access, truth or endings.

## 6. Language, audience, and fidelity checks

- Skill and output English (D-13): yes.
- Field names and CFT IDs preserved: yes.
- DM-only material separated from player material: yes.
- Input constraints checked against the generated package: yes; IC-01–IC-24 PASS, including the bounded supernatural rule and two-route clause.
- No runner edits to content: yes.
- No content from earlier runs or the final game supplied: yes; only the six v1.0 Skill files and `tests/input-3.md`.

## 7. Failure and follow-up

- Observed problems, mapped to rubric criterion or stage: original F1 resolved; new minor observation D-FIX-01 (B3.3) — CL-06 compatibility mentions a descent not recorded in EV-06.
- Failure case ID and `docs/failure-analysis.md` section: F1, §2.5 (after-fix).
- GitHub issue number and P1 response: `p6-issue-01` in commit `0c31f71` (owner P2); no GitHub issue opened.
- Required re-run: none (this is the re-run).
- Re-run outcome: improved.
- Notes for R8 (Q6 evidence): before/after pair for Q6. **Deviations to disclose:** model `deepseek-v4.1-flash-sg` (not Llama-3.3-70B-Instruct), parameter size unverified, package delivered as file references, transcript/settings unavailable. One pair is evidence of the observed change only, not statistical robustness.
