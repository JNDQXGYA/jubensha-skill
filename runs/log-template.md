# Run Log — <run-id>

> Copy this file to `runs/log-<run-id>.md` before the run. Fill every field that applies; write `not produced` or `unavailable` where evidence is missing. Do not delete failed runs. See `runs/run-sop.md` and `docs/evaluation-plan.md` §6.

## 1. Provenance

| Field | Value |
|---|---|
| Run ID | |
| Date and time (Asia/Shanghai) | |
| Executor | P6 (for the final run: P6 with P1 present) |
| Run purpose | baseline T1 / baseline T2 / baseline T3 / portability / after-fix / final |
| Input file | |
| Input SHA-256 | |
| Skill tag | |
| Skill commit | |
| Skill file hashes | `skill/SKILL.md` … `skill/assets/host-guide-template.md` (list SHA-256 values) |
| Model identifier (exact) | |
| Provider / endpoint | |
| Parameter size evidence | |
| Quantisation / deployment note | |
| Temperature / top_p / max output tokens / seed / system prompt | |
| Context or output limit issues | |
| Number of continuations | |
| Transcript path | `runs/run-<run-id>/transcript.md` |
| Output status | complete / partial / interrupted / invalid |

## 2. Input and contract values

- Input used verbatim: yes / no (explain)
- Effective D-3 values (theme set, players, setting, genre, tone, difficulty, supernatural, playtime, forbidden elements, special requirements):
- Input valid under the contract: yes / no (explain)

## 3. Stage 0–7 execution record

| Stage | Required output | Produced? | Location in transcript | Notes |
|---|---|---|---|---|
| 0 Input parsing and validation | Normalised Input and Input Constraint Map | | | |
| 1 Canonical facts | complete CFT, digest, V1–V16 results | | | |
| 2 Planning and allocation | allocation and evidence outline | | | |
| 3 Character booklets | one complete booklet per seat | | | |
| 4 Clue cards | cards and system list | | | |
| 5 Host guide | guide with endings, winner rule, settlement | | | |
| 6 Final solution | CFT-backed proof and evidence chain | | | |
| 7 Consistency QA | K1–K17 PASS/FIX table and input gate | | | |

## 4. Evidence inventory

| Evidence | Produced? | Location / summary |
|---|---|---|
| Complete CFT and section-16 Facts Digest | | |
| V1–V16 results | | |
| Character booklets | | |
| Clue cards and system list | | |
| Host guide | | |
| Final solution | | |
| K1–K17 PASS/FIX table | | |
| Input Constraint Gate | | |
| Repair record (rounds, targets, re-run checks) | | |
| Final output status | | |

Generator-reported results (record, do not accept as proof):

- V1–V16:
- K1–K17:
- Input Constraint Gate:
- Repair rounds used:

## 5. Independent assessment

### Player-view proof chain

`Player-accessible clue(s) → intermediate inference → core conclusion`

- Chain:
- Release conditions:
- Alternative explanations considered:
- Missing or inaccessible links:

### Ending walkthroughs

At least two meaningfully different reachable endings: decision state → trigger → ending → per-character objective verdicts → successful players.

1.
2.

### Rubric scores

| Criterion | Max | Score | Evidence location and justification |
|---|---:|---:|---|
| B1 Theme integration | 5 | | |
| B2 Constraint satisfaction and completeness | 5 | | |
| B3 Logical consistency | 7 | | |
| B4 Solvability and fairness | 5 | | |
| B5 Playability and player engagement | 5 | | |
| B6 Narrative quality | 3 | | |
| **Total** | **30** | | |

- Critical defects (with severity and artifact):
- Internal verdict: PASS / FIX / INVALID
- P5 independent score and any disagreement resolution:

## 6. Language, audience, and fidelity checks

- Skill and output English (D-13):
- Field names and CFT IDs preserved:
- DM-only material separated from player material:
- Input constraints checked against the generated package:
- No runner edits to content:
- No content from earlier runs or the final game supplied:

## 7. Failure and follow-up

- Observed problems, mapped to rubric criterion or stage:
- Failure case ID and `docs/failure-analysis.md` section:
- GitHub issue number and P1 response:
- Required re-run: same input / model / settings (record run ID):
- Re-run outcome:
- Notes for R8 (Q6 evidence):
