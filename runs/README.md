# Runs — Index and Reading Order (P6)

**Executed:** 2026-12-18 (Asia/Shanghai).
**Procedure:** `runs/run-sop.md`. **Log template:** `runs/log-template.md`. **Failure record:** `docs/failure-analysis.md`.
**Model used for all five runs:** `deepseek-v4.1-flash-sg` (WorkBuddy sub-agent runtime). The planned `Llama-3.3-70B-Instruct` and the `Qwen2.5-32B-Instruct` portability run were not executed because no external model endpoint or API key was available; see `docs/failure-analysis.md` §5 for the deviations R8 must disclose.

| Run ID | Purpose | Skill | Input (SHA-256 prefix) | Output | Verdict | Total |
|---|---|---|---|---|---|---|
| `t1-dsv41flash-v01` | Baseline T1, defaults only | `v0.1-skill` @ `88306c9` | `tests/input-1.md` (`de6ec742`) | `run-t1-dsv41flash-v01/raw-output.md` | PASS | 29.5 |
| `t2-dsv41flash-v01` | Baseline T2, easy/short/non-campus | `v0.1-skill` @ `88306c9` | `tests/input-2.md` (`343613e7`) | `run-t2-dsv41flash-v01/raw-output.md` | PASS | 29.5 |
| `t3-dsv41flash-v01` | Baseline T3, hard/six-player/supernatural | `v0.1-skill` @ `88306c9` | `tests/input-3.md` (`dd0e6c32`) | `run-t3-dsv41flash-v01/raw-output.md` | **FIX** (F1) | 27.0 |
| `fix-f1-dsv41flash-v10` | After-fix re-run of T3 | `v1.0-skill` @ `0c31f71` | `tests/input-3.md` (`dd0e6c32`) | `run-fix-f1-dsv41flash-v10/raw-output.md` | PASS | 29.0 |
| `final-dsv41flash-v10` | Final game (D-12) | `v1.0-skill` @ `0c31f71` | `final/input.md` (`f90b66f5`) | `run-final-dsv41flash-v10/raw-output.md` | PASS (residual D-FINAL-01) | 28.5 |

Each run directory contains `raw-output.md` (the unedited final response, canonical) and `transcript.md` (reconstructed prompt package, file hashes, continuation record and capture note). The per-run score evidence is in `runs/log-<run-id>.md`.

**Final game packaging:** `final/generated-game/00`–`06` concatenate byte-for-byte to `run-final-dsv41flash-v10/raw-output.md`; `07-endings-extract.md` and `08-game-overview-extract.md` are labelled convenience extracts. See `final/generated-game/README.md` for the manifest and the player/DM split.

**Known residual finding in the final game:** theme *Forgiveness* is asserted in the CFT theme anchors and in the generator's Stage 7 PASS rows but is not realised in any booklet, card, host rule, objective or ending (D-FINAL-01). It was not edited, because the final output is retained unedited under D-12.
