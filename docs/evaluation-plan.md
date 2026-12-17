## Evaluation Plan

**Owner:** P5 (Evaluation Designer)

**Scope:** internal evaluation of generated games; evidence for Q6 and the unseen-input test. This is a plan, not a record of completed experiments.

### 1. Objectives and scope

Evaluate whether the Skill repeatedly produces a complete, coherent, fair and playable 4–6-player Jubensha game from valid inputs, rather than reproducing the submitted game. The selected theme set is fixed: **Running Track / Star Chart / Forgiveness**. Use the same B1–B6 rubric in `docs/rubric.md` for every run, including the final game and any evaluation of a new input. The rubric operationalises the assignment's 30-mark game criteria; it is not an official marking instrument.

Evaluate generated material, not the attractiveness of an input or a promise in the Skill. The Skill's own consistency-checking stage is part of generation; this external evaluation evaluates the resulting game independently. It does not add resources, tools or executable dependencies to `skill/`.

### 2. Test inputs and contract coverage

The input contract is governed by `DECISIONS.md`, D-3. Give the generator only the selected test input and the versioned Skill directory. Use a new context for each run; never provide the final game, earlier outputs, expected findings or this evaluation plan during generation. The three tests intentionally vary supported parameters without supplying a plot, culprit, clue design or predetermined ending. Apply the amended D-13 language policy: the generated game and Skill resources are English, while CFT IDs and input field names are preserved verbatim; the generator must accept input regardless of its language. Use the ratified CFT section/ID grammar in `skill/references/canonical-facts-schema.md` (e.g. `F-01`, `CL-01`, `OBJ-01`, `END-01`) when recording evidence.

| Test | Purpose | File | Principal stress |
|---|---|---|---|
| T1 | Default contract and ordinary five-player game | `tests/input-1.md` | Required fields only; all eight optional fields omitted to exercise their documented defaults. |
| T2 | Easy, short, non-campus game | `tests/input-2.md` | Four characters at a community sports centre; accessible evidence, limited rounds, no blocked essential clue. |
| T3 | Difficult combination and second non-campus game | `tests/input-3.md` | Six characters, hard difficulty, bounded supernatural premise, 120 minutes, two evidence routes and explicit ending adjudication. |

The following matrix shows the **effective** values (including defaults) and the intended variation. T1 is a valid minimal input, not an incomplete run record. T2 and T3 specify every field explicitly.

| Contract field | T1 (omitted options default) | T2 | T3 | Coverage |
|---|---|---|---|---|
| `theme_items` | Set 9 | Set 9 | Set 9 | Fixed, not a varying field |
| `players` | 5 | 4 | 6 | All supported counts |
| `setting` | Contemporary Chinese boarding high school | Community sports centre | Remote island astronomy retreat | Default plus two non-campus settings |
| `genre` | Campus mystery | Social mystery / light comedy | Speculative mystery / drama | Three effective values |
| `tone` | Restrained, emotional-suspense | Warm, witty, hopeful | Unsettling, emotionally serious | Three effective values |
| `difficulty` | `medium` | `easy` | `hard` | All supported levels |
| `supernatural` | `false` | `false` | `true` | Both supported Boolean values |
| `playtime_minutes` | 150 | 90 | 120 | Three durations |
| `forbidden_elements` | None | Explicit short exclusions | Different explicit exclusions | Default and two lists |
| `special_requirements` | None | Accessible clues and no more than three rounds | Bounded rule, evidence routes, objective/ending adjudication | Default and two substantive constraints |

`supernatural: true` in T3 is an intentional D-3 contract test; it is not a change to the non-supernatural final game concept. The rule must be understandable from the generated material and cannot justify arbitrary facts. Difficulty should change the reasoning burden, not make evidence inaccessible.

### 3. Execution schedule and controls (P5/P6 interface)

P6 owns execution, raw outputs, run logs and failure analysis. P5 owns this plan, the rubric and the three inputs; R8 uses the recorded evidence for Q6. Do not present planned runs as observed results.

| Step | Skill version | Input/model | Required record |
|---|---|---|---|
| 1 | `v0.1-skill` | T1; `Llama-3.3-70B-Instruct` | Baseline run, independently scored B1–B6, defects and evidence |
| 2 | `v0.1-skill` | T2; same model | Score and assess short-session/non-campus generalisation |
| 3 | `v0.1-skill` | T3; same model | Score and assess the difficult combination |
| 4 | `v0.1-skill` (or explicitly logged version) | Re-run one selected input with `Qwen2.5-32B-Instruct` | Portability evidence: same input and Skill, second model (D-6) |
| 5 | `v1.0-skill` | Same failing input as its original run, same primary model and settings where available | Before/after evidence and score; retain both outputs |
| 6 | `v1.0-skill` | `final/input.md`; P6 with P1 present | Final raw output (B1–B6), acceptance and provenance for R8 |

Start after the merged `v0.1-skill` is available; do not substitute a manually assembled game for the generator. Run the three distinct inputs before selecting a failure to revise. If the initial tests do not surface a noticeable problem, inspect the weakest evidence-supported criterion and run an additional valid stress input or repeat a test. Do not create a fictional failure or deliberately corrupt a game to satisfy Q6.

Use the exact model identifier (approximately 70B parameters or fewer), Skill tag and commit, and same generation procedure for the primary comparison. If the interface exposes temperature, seed, output limits or similar settings, record and hold them constant for the before/after comparison; otherwise record them as unavailable. Record continuation prompts, truncation, interrupted or invalid runs and any infrastructure failure separately. Do not inject story corrections or evaluator answers into the run. A model may repair its output only through the Skill's prescribed workflow. Archive the full actual output, including failures, before evaluation. Any formatting/file splitting must preserve content.

### 4. Evaluation procedure

1. **Register and validate.** Verify the run input against D-3 and resolve omitted fields to their documented defaults. Verify the intended Skill version, generation history and output completeness. Mark invalid inputs or infrastructure interruptions separately; neither counts as a successful test.
2. **Player-view reconstruction.** Before reading the DM-only solution, inspect the player material and clue release/access rules. Build an evidence chain for the likely central truth using only information obtainable by the players before the final accusation/reveal. Note missing links, alternative explanations, clues dependent on consent or choices, and whether each character can contribute. Where practicable, use a separate evaluator/context for this pass to avoid hindsight bias.
3. **Full-package assessment.** Read the host guide, final solution, character booklets and available canonical facts/QA output. Trace facts across documents and apply every rubric item. Check intentional deception against DM-facing labels. Walk at least two reachable, meaningfully different ending paths and adjudicate objectives and successful players for each. Check the host can resolve ambiguous or simultaneous triggers without changing the truth.
4. **Score independently.** Rate each criterion in `docs/rubric.md` as 0, 0.5 or 1, citing precisely located evidence for the decision. Sum B1–B6 to /30. The generator's PASS claims alone are not evidence that the final package passes. If P5 and P6 disagree, compare their cited passages, apply the anchors and record the reason for the final score. Do not average away a critical factual defect.
5. **Check generalisation.** Compare different valid-input outputs on setting/genre, central incident and truth, mechanism, character network, clues and ending consequences. A change of names or location alone is insufficient. Compare the final game with non-campus T2/T3 once available; verify structural theme integration survives the changed settings. The unseen-input game is not actually known to us, so these are proxy tests, not a claim about its official score.
6. **Triage and retain.** Log scores, concrete defects, severity and responsible artefacts. Preserve the entire original generation. Identify the upstream Skill stage or resource potentially responsible; distinguish observed symptoms from hypotheses. Route changes to file owners through the existing issue and review process.

### 5. Internal readiness and failure rules

These thresholds are **P5's proposed internal quality gates**, not additional assignment marks or official cut-offs.

| Outcome | Rule | Action |
|---|---|---|
| PASS | Score at least 24/30, B3 at least 5.5/7 and B4 at least 4/5; every other category earns at least half its available marks; no critical defect | Preserve score and evidence; continue testing |
| FIX | Any PASS threshold missed, or a critical defect found (even if score is high) | Keep output; record specific defect and targeted Skill revision; re-run the same failing input |
| INVALID RUN | Input violates contract, generator never finishes due to an external interruption, or version/provenance cannot be established | Preserve and label attempt; repeat valid execution; do not score an unobservable item as if tested |

A completed but incomplete game is a quality failure, not automatically an invalid run. A critical defect is any of: wrong player count or missing playable character/DM role; missing central truth/solution; essential evidence unobtainable under the intended rules; unresolved contradiction that invalidates the solution; contradictory/unreachable ending adjudication preventing a valid ending or fixed truth; a required theme absent or fewer than two structural themes; explicit prohibited content; or a materially ignored input constraint that makes the requested game unplayable. Treat technical non-compliance, hard-coded stories, missing final input and manually rewritten final content as separate submission risks under the brief (A/B/C/D). Never waive an official eligibility rule because of a high internal quality score.

### 6. Evidence and score record (copy into P6 run logs)

For each run, record:

- Run ID/date; input file, exact input and input SHA-256 (computed outside the Skill); resolved D-3 values; Skill tag/commit; model/version; available settings; whether any continuation/repair occurred; output location and completion status. Note any language-policy violation separately under the amended D-13.
- Each rubric item ID, points, evidence location (file/section, character, clue/event/ending ID, or exact relevant passage), brief justification and defect ID if applicable. Mark a missing component explicitly with the expected location and inspected scope; never invent a quote.
- Category totals, raw total /30, critical defects and internal verdict. Retain evidence for both successes and failures.
- Player-view proof chain: `Player-accessible clue(s) → intermediate inference → core conclusion`, with release conditions and alternative explanations considered.
- Branch walkthroughs: decision state → applicable ending trigger → ending → objective verdicts by character → successful player(s); include how conflicting/absent triggers are handled.
- Generalisation comparison, if paired with another output; input-field compliance notes; known limitations. No claims of actual playtesting or human engagement unless such tests were performed.

| Criterion | Max | Score (fill after assessment) | Evidence summary / defect IDs |
|---|---:|---:|---|
| B1 Theme integration | 5 | — | — |
| B2 Constraint satisfaction and completeness | 5 | — | — |
| B3 Logical consistency | 7 | — | — |
| B4 Solvability and fairness | 5 | — | — |
| B5 Playability and player engagement | 5 | — | — |
| B6 Narrative quality | 3 | — | — |
| **Total** | **30** | — | — |

### 7. Failure analysis and re-test

P6 must preserve at least one observed noticeable failure and document the five elements required by Q6: (1) exact failing input and run/version/model, (2) symptom with specific evidence and rubric impact, (3) reasoned hypothesis about the cause, (4) the actual Skill change and its owner/version, and (5) whether the change improved the same input on re-run. Revisions must change reusable generation instructions, not hide a hard-coded answer or manually fix the output.

| Comparison field | Before | After |
|---|---|---|
| Run ID, Skill version and commit | To be logged | To be logged |
| Exact same input/model/settings | To be logged | To be logged |
| Failed criterion and cited evidence | To be logged | To be logged |
| B1–B6 totals and overall mark | To be logged | To be logged |
| Critical defect / regression checks | To be logged | To be logged |
| Verdict: improved, unchanged or worse | — | To be determined from evidence |

Compare the original defect specifically, and score all categories again to catch regressions. A higher aggregate score alone is not sufficient if the original defect remains. One paired re-run is evidence of the observed change, not proof of statistical robustness; report variability rather than promising guaranteed performance. Keep failed as well as successful generations in `runs/`. The run records and `docs/failure-analysis.md` are P6's handoff to R8 for Q6, not substitutes for actual experiments.
