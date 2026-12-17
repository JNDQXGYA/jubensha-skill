# Failure Analysis — Five-Part Record (P6)

**Owner:** P6.
**Sources:** `runs/log-*.md`, raw transcripts under `runs/run-*/`, the independent rubric scores, and the GitHub issues raised with P1.
**Status:** template. No experimental runs are recorded here yet; this file will be filled from observed evidence, never from planned or invented results.
**Handoff:** this file is P6's source material for Q6. R8 assembles `report/q6-evaluation.md` from it and does not add results.

## 1. Test run overview

| Run | Input | Effective variation | Skill tag and commit | Model | Continuations | Verdict | B1–B6 | Failure / issue |
|---|---|---|---|---|---|---|---|---|
| | | | | | | | | |

Baseline runs cover `tests/input-1.md`, `tests/input-2.md`, and `tests/input-3.md` with `Llama-3.3-70B-Instruct`. One selected input is repeated with `Qwen2.5-32B-Instruct` for portability (D-6). At least one output must contain a noticeable problem; all failed outputs are retained.

## 2. Failure cases

Each important failure uses the five required parts. Repeat the block for each selected failure.

### F1 — <run ID / one-line title>

#### 1. Input and provenance

- Run ID, Skill tag and commit, model and settings:
- Exact input file and SHA-256:
- Effective D-3 values:
- Why this case is representative or difficult:

#### 2. What went wrong (observed evidence)

- Artifact, section, and quotation or line reference:
- Observed defect and rubric criterion / score impact:
- Critical defect according to `docs/evaluation-plan.md` §5: yes / no
- Other defects found in the same output:

#### 3. Likely cause (hypothesis, kept separate from observation)

- Responsible Skill stage or resource:
- Missing or ambiguous instruction, field, template rule, or gate:
- Alternative explanations (model capacity, context, input ambiguity):

#### 4. Change made in the Skill

| File | Change (specific instruction or field) | Owner | Issue / version |
|---|---|---|---|
| | | | |

- The change must alter reusable instructions; it must not hard-code an answer or repair one generated game by hand.

#### 5. After-fix re-run on the same input

Same input, same primary model, and held-constant settings; Skill `v1.0-skill`.

| Comparison | Before | After |
|---|---|---|
| Run ID, Skill tag, commit | | |
| Input / model / settings | | |
| Original defect reproduced? | | |
| B1–B6 scores and total | | |
| New or regressed defects | | |

Verdict: improved / partially improved / unchanged / worse. A higher total does not count as improvement if the original defect remains.

## 3. Iteration timeline

| Round | Run(s) | Defect or issue | Skill change and owner | Re-run result |
|---|---|---|---|---|
| | | | | |

## 4. Final run (D-12)

- Run ID, Skill tag and commit, model, executor:
- Input `final/input.md` and SHA-256:
- P6 and P1 present: yes / no
- Acceptance by R8:
- Raw output location: `final/generated-game/`
- Output status and rubric score:

## 5. Handoff summary for Q6

- Inputs used and their meaningful variation:
- Failures retained and analysed:
- Iteration evidence and the before/after result:
- Claims that the evidence does not support (do not overstate):
