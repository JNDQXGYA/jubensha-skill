# Final Generated Game — Packaging Manifest

**Game:** *The Last Light Over the Cinder Track*
**Run ID:** `final-dsv41flash-v10`
**Source:** `runs/run-final-dsv41flash-v10/raw-output.md` (SHA-256 `9e017e4f7bc3c4179c1d135944920236a279165e2200312c8dbf183f3c4852f9`), generated from `final/input.md` with Skill tag `v1.0-skill` (commit `0c31f71`).

This directory is a content-preserving split of that raw output. Concatenating `00`–`06` in order reproduces the raw output byte-for-byte (verified with `diff`). `07-endings-extract.md` and `08-game-overview-extract.md` are convenience extracts; their text is duplicated from `01`/`04` and is not part of the concatenation. No wording, order or content was edited by the runner. The raw output remains the canonical record.

| File | Content | Raw-output lines | SHA-256 |
|---|---|---:|---|
| `00-overview.md` | Title, Stage 0 normalised input and Input Constraint Map | 1–47 | `0d97223a715c1505ac13ee5686138a5bdbe799fa70e72ad48efed52626c1868f` |
| `01-canonical-facts-and-planning.md` | CFT (§4–§17), Facts Digest, V1–V16, Stage 2 planning and allocation (DM-only) | 48–368 | `bcb9d4bc2bdab74ce99cb573aca9697d8d8de7629c970d3bff3ef2c08cd9bbbb` |
| `02-character-booklets.md` | Five character booklets, C1–C5 (one per seat; player-facing) | 369–814 | `175b2a2ef00b63e97975eb7f883639a8ea546d5df7589dd516f3224c44833ff8` |
| `03-clue-cards.md` | Fourteen clue cards CL-01–CL-14 and the clue system register | 815–1110 | `ac24c2fcb4aedbbd7a2cc7f6cac65333fb7f3b52681b706d472f6b46fd24cd3d` |
| `04-host-guide.md` | Host guide: cover, background, stages, release schedule, events, adjudication, fairness lines (DM-only) | 1111–1323 | `70b1d41afaab8a0ab9f143cffcd78f603107dfbaa5851030ba44614517d241d8` |
| `05-final-solution.md` | Final solution: truth, timeline, deductions, deception, fair-play audit (DM-only) | 1324–1430 | `190372afc057c9e5fa33882188ffbd83c118c1216dbfa7c0c4109d85bc529f23` |
| `06-consistency-qa.md` | Stage 7 K1–K17 evidence table and Input Constraint Map gate results (DM-only) | 1431–1481 | `7a354d770cf18151247bb5c9db59affe1d4cd78514175d6bd6d7eae9ab548599` |
| `07-endings-extract.md` | Extract: CFT §12 endings and host §7 ending adjudication | 210–217, 1276–1312 | `fb11b801438f01ea7c9fb47fdf27df7d15d2815d9f62d5e1e78697c54aa931e4` |
| `08-game-overview-extract.md` | Extract: host §0 Cover and §0.1 Input echo (title, count, time, tone, premise) | 1113–1139 | `dda78a57467f91093360eef79b15ced13e41b26a3774332afa11564891dc469d` |

**Player / DM split.** `02-character-booklets.md` is distributed one booklet per seat. `03-clue-cards.md` is distributed as `card_text` only; metadata stays with the DM. `00-overview.md` includes the Stage 0 normalised input and the constraint map, which are DM-facing planning material; the public notice and public briefing inside the host guide are the only shared player materials. `01`, `04`, `05`, `06`, `07` and all clue metadata are DM-only.

**Known residual finding (P6 independent review, not edited).** The theme *Forgiveness* is listed in the CFT theme anchors and in the Stage 7 PASS table, but the booklets, clue cards, host guide and solution do not realise it as a decision, objective or ending trigger; the three endings turn on what the players publish (P_CHART, P_NAMES) and on the petition. The other two themes, Running Track and Star Chart, are structurally integrated. This is recorded as a residual defect in `runs/log-final-dsv41flash-v10.md` and `docs/failure-analysis.md` §4; it was not repaired, because the final run is retained unedited under D-12.
