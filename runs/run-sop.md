# P6 Run SOP — Model Testing, Evidence, and Scoring

**Owner:** P6 (Testing and Failure Analysis).
**Interfaces:** `DECISIONS.md` (D-3, D-6, D-11, D-12, D-13), `docs/evaluation-plan.md`, `docs/rubric.md`.
**Status:** procedure only. Results and scores go in `runs/log-*.md` and `docs/failure-analysis.md`; this file records no runs.

## 1. Run sequence

| Order | Purpose | Skill version | Input | Model | Output |
|---|---|---|---|---|---|
| 1 | Baseline, default contract | `v0.1-skill` | `tests/input-1.md` | Llama-3.3-70B-Instruct | `runs/run-t1-llama33-70b-v01/` |
| 2 | Easy, short, non-campus | `v0.1-skill` | `tests/input-2.md` | Llama-3.3-70B-Instruct | `runs/run-t2-llama33-70b-v01/` |
| 3 | Difficult combination, non-campus | `v0.1-skill` | `tests/input-3.md` | Llama-3.3-70B-Instruct | `runs/run-t3-llama33-70b-v01/` |
| 4 | Portability (D-6) | same as the chosen run | one selected baseline input | Qwen2.5-32B-Instruct | `runs/run-<id>-qwen25-32b/` |
| 5 | After-fix comparison (D-11) | `v1.0-skill` | the same failing input as its original run | same primary model and settings as the original run | `runs/run-fix-<case>-llama33-70b-v10/` |
| 6 | Final generation (D-12) | `v1.0-skill` | `final/input.md` | Llama-3.3-70B-Instruct | `final/generated-game/` |

Executors: P6 runs steps 1–5. For step 6, P6 executes with P1 present; R8 verifies and archives, and does not execute or edit the output. P5 supplies the inputs and rubric and performs an independent assessment; P5 does not run the tests as P6 evidence.

**Start gate.** Do not count a baseline run until (a) the merged Skill is on `main` or another commit R8 has designated, and (b) R8 has placed `v0.1-skill` on a commit that contains the complete `skill/` directory (SKILL.md, both references, three assets). Record the tag and the resolved commit. If the tag does not contain the Skill version being tested, stop and raise it with R8; an attempt made before this gate is labelled `PRELIM` and is not baseline evidence.

## 2. Fidelity rules

1. **Fresh context.** One new conversation per run. Do not reuse a conversation from another run.
2. **Only the Skill and the input.** Supply the complete contents of the six Skill files and exactly one input file, as described in §3. Do not supply the final game, earlier outputs, the evaluation plan, the rubric, other test inputs, expected answers, defect hints, or resolved default values.
3. **Verbatim input.** Use the input file unchanged. Compute its SHA-256 before the run. The Skill resolves omitted values; the runner does not.
4. **No runner edits.** Do not fix, extend, or reformat the model's content. Formatting-only splitting into files is allowed only when the content is unchanged; the raw transcript remains the canonical record.
5. **Model identity.** Record the exact model identifier, provider, parameter size (about 70B or fewer), and any quantisation note. Hold temperature, top_p, max output tokens, seed, and any other exposed settings constant across the three baselines and across the before/after pair; if the interface exposes no such controls, record `unavailable`.
6. **Language.** The Skill files and the generated game are English; the input may be in any language (D-13). Record any violation separately.
7. **Failure retention.** Keep every completed and failed output exactly as produced. Do not delete failures or replace them with a manually written game.

## 3. Standard prompt package

Start a fresh conversation and send one user message assembled in this fixed order:

1. `skill/SKILL.md`
2. `skill/references/canonical-facts-schema.md`
3. `skill/references/consistency-checklist.md`
4. `skill/assets/character-booklet-template.md`
5. `skill/assets/clue-card-template.md`
6. `skill/assets/host-guide-template.md`
7. The complete test input file

Use this fixed wrapper, changing only the placeholder contents:

```text
Run the Skill below using only the input at the end. Follow its stages and output rules exactly.

=== skill/SKILL.md ===
<complete text>

=== skill/references/canonical-facts-schema.md ===
<complete text>

=== skill/references/consistency-checklist.md ===
<complete text>

=== skill/assets/character-booklet-template.md ===
<complete text>

=== skill/assets/clue-card-template.md ===
<complete text>

=== skill/assets/host-guide-template.md ===
<complete text>

=== Input ===
<complete text of the test input file>
```

Keep the file order and wrapper unchanged between runs. If the platform adds a default system prompt or file headers, record the exact system prompt. If the platform requires file uploads instead of pasted text, supply the same seven files with their paths visible and record the platform behaviour. Do not paraphrase the Skill or the input.

## 4. Continuation policy

If the model stops before it has produced the complete package and the Stage 7 QA plus Input Constraint Gate output, send only this continuation text:

```text
Continue executing the Skill from the next unresolved stage or repair. Preserve the same CFT, digest, and all prior outputs. Do not restart.
```

Record the number of continuations and their exact text. Do not add facts, answers, or repair hints. If the model asks about an invalid input, reports a stop condition, or ends without a gate result, record that as an outcome; do not answer for the Skill or override its decision. If an external limit truncates output, mark the run `INVALID` unless the missing part is recovered by a continuation that follows this policy.

## 5. Recording procedure

1. Before generation, resolve the Skill commit and tag, compute the input hash, and record the model and settings in the run log.
2. Send the package from §3. Save the full raw response. For every continuation, save the exact prompt and the full raw response.
3. Save the transcript at `runs/run-<id>/transcript.md` with numbered turns, role labels, and timestamps. Keep it unedited. If a content-preserving split copy is useful, put the copy under the same run directory and note that the transcript is canonical.
4. Check every item in §6 against the transcript. Mark an item `not produced` if it is absent; absence is evidence, not a reason to fill it in.
5. Score the package independently under `docs/rubric.md` using the procedure in `docs/evaluation-plan.md` §4. Use player-view evidence before reading the DM-only solution. Never award a rubric point because the generator's own QA table says PASS.
6. Enter the score, the internal verdict, and defect IDs in the run log. Keep the log even when the run fails.

## 6. Required evidence per run

- [ ] exact model identifier, provider, parameter-size note, and settings (or `unavailable`)
- [ ] Skill tag, commit, and SHA-256 of each of the six Skill files
- [ ] input filename, input SHA-256, and resolved D-3 values
- [ ] full raw transcript, including every continuation and any interrupted turn
- [ ] Stage 0–7 execution record: what each stage produced and where it appears
- [ ] complete CFT and section-16 Facts Digest
- [ ] V1–V16 pre-validation results with evidence
- [ ] generated character booklets, clue cards and system list, host guide, and final solution
- [ ] K1–K17 PASS/FIX evidence table and the repair record
- [ ] Input Constraint Gate results
- [ ] final output status: complete package, partial, or stop condition
- [ ] language-policy and audience checks
- [ ] independent B1–B6 score with evidence locations and an internal verdict
- [ ] failure notes and the GitHub issue number if one was raised
- [ ] storage paths for the raw transcript and any split copies

## 7. Scoring and verdict

Score each rubric row as 1, 0.5, or 0, cite the evidence location, and sum B1–B6 to /30. Apply the internal thresholds in `docs/evaluation-plan.md` §5:

- **PASS:** at least 24/30, B3 at least 5.5/7, B4 at least 4/5, every other category at least half, and no critical defect.
- **FIX:** any PASS threshold missed, or any critical defect. Keep the output and record the targeted revision.
- **INVALID:** invalid input, external interruption before completion, or unestablished version/provenance. Label and repeat with a valid execution; do not score unobserved items.

P5's independent score and P6's score are both recorded. If they disagree, compare the cited passages, apply the rubric anchors, and record the reason for the final score.

## 8. Failures and Skill changes

1. Report each Skill-flow failure to P1 through a GitHub issue with the run ID, exact input, model, Skill commit, the observed passage, and the rubric impact. Distinguish observed symptoms from a hypothesis about the responsible stage or field.
2. P6 does not edit `skill/`. P1 revises the Skill; R8 merges and manages the next tag. The fix must change reusable instructions, not hard-code an answer or manually repair one game.
3. After the revision is tagged `v1.0-skill`, rerun the same failing input, model, and settings as the original run. Keep both outputs and complete the before/after comparison in `docs/failure-analysis.md` and the corresponding logs.
4. A re-run that does not reproduce the original defect is still evidence only for the observed improvement; do not claim statistical robustness from one pair.

## 9. Storage layout

```text
runs/
  run-sop.md
  log-template.md
  log-<run-id>.md
  run-<run-id>/
    transcript.md            raw, unedited
    <content-preserving split copies, if any>
final/
  generated-game/            final run only, unedited content (D-12)
```

Run IDs are lowercase kebab-case: `<t1|t2|t3|port|fix|final>-<model-short>-<skill-tag-short>`, for example `t1-llama33-70b-v01`. Choose the run ID before the run and use it in both the log filename and the output directory.
