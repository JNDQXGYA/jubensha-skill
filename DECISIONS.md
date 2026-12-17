# DECISIONS — Central Decision Register (Single Source of Truth)

> Owner: R1 (Architect). Version 2 — aligned with the assignment brief's marking scheme (see Change Log). Ratified at D0; **interface freeze** at end of Stage 1 (D2): file paths, schema field names, anchors `q1…q7 / a1…a4 / b1…b6`, input contract fields. After freeze: issue → R1 approval → entry in Change Log.

## D-1 Theme Set
- **Selected: Set 9 — Running Track / Star Chart / Forgiveness**
- Backup (only by whole-group majority overrule): Set 12 — Transfer Student / Pendulum / An Apology Owed.
- Rationale: the three items map onto three different scoring surfaces — Running Track → timeline/lap pacing/alibi checking; Star Chart → clue system (coordinates, codes, position encoding); Forgiveness → motive and core emotional conflict. ≥2 structural roles satisfied by construction; no supernatural elements; high fairness; friendly to a ≤70B general-purpose LLM.

## D-2 Four Iron Rules of the Skill Design
1. **Facts first.** Canonical facts (central truth, motive, method/mechanism, timeline, incident time & location, knowledge boundaries, clue ownership) are frozen *before* any prose is written. All later documents cite these facts.
2. **Knowledge-boundary matrix drives character booklets.** Every character has three mandatory columns: *Knows / Does not know / Can reasonably infer*.
3. **Solvability is built in.** Every important clue records: when available, who can access it, which conclusion it supports, and whether it is reliable, incomplete, misleading, or deliberately false. The final solution never depends on unobtainable information.
4. **Endings are designed, not improvised.** The ending tree (`EN1..ENk` with triggers) and the per-character objective-adjudication rules are frozen as canonical facts *before* prose, and the host guide must give the DM explicit rules for (a) which ending occurred, (b) which objectives were achieved, (c) which player(s) succeeded. (Brief: "Design Requirement: Multiple Endings".)

## D-3 Input Contract
| Field | Required | Accepted values | Default when missing |
|---|---|---|---|
| `theme_items` | yes | the three fixed items of Set 9 | constant |
| `players` | yes | 4 / 5 / 6 | none (must be provided) |
| `setting` | no | free text | a contemporary Chinese boarding high school |
| `genre` | no | free text | campus mystery |
| `tone` | no | free text | restrained, emotional-suspense |
| `difficulty` | no | `easy` / `medium` / `hard` | `medium` |
| `supernatural` | no | `true` / `false` | `false` |
| `playtime_minutes` | no | integer | 150 |
| `forbidden_elements` | no | list of free-text items | none |
| `special_requirements` | no | free text | none |

## D-4 Technology Stack
- Deliverables are pure Markdown (GFM). No runtime, no packages, no executables anywhere in the submission.
- Auxiliary scripts, if any, live only in `tools/` and **never enter the submission package**.
- DOCX export (if required): `pandoc >= 3` only.
- Images prohibited in Skill and report; use text descriptions.

## D-5 Naming, Anchors, and Versions
- File names: kebab-case. Markdown headings start at `##` (`#` reserved for R8's assembled report).
- Report anchors: `q1…q7`, `a1…a4`, `b1…b6`.
- Git tags: `v0.1-skill` (D3), `v1.0-skill` (final generation), `final-submission` (D5).

## D-6 Reference Model and Portability Evidence
- Primary run model: `Llama-3.3-70B-Instruct` (fits "approximately 70B or fewer"); fallback `Qwen2.5-32B-Instruct`. Note: models *larger* than 70B (e.g. 72B-class) are out of scope — do not use them as the reference.
- Every run logs the exact model name in `runs/log-*.md`; the Skill itself remains model-agnostic.
- **Portability evidence:** at least one generation is re-run with a *second* ≤70B model and the outcome recorded in the report (supports A4 portability).

## D-7 Directory Structure and File Ownership
| Path | Owner | Content |
|---|---|---|
| `DECISIONS.md`, `docs/glossary.md`, `docs/compliance-checklist.md` | R1 | this register; ≥40-term glossary; compliance checklist |
| `skill/SKILL.md` | P1 | Q1 design philosophy + Q4 staged workflow, incl. a "design the ending tree" stage and a final QA stage that invokes the consistency checklist |
| `skill/references/consistency-checklist.md`, `skill/references/canonical-facts-schema.md` | P2 | Q5 procedures; schema includes **F13 endings** and **F14 objective-adjudication rules** (see D-10) |
| `skill/assets/*.md` (3 templates) | P3 | templates; **host-guide template contains an Endings section** (see D-10) |
| `docs/concept.md`, `final/input.md` | P4 | Q3 concept + final input (Set 9) |
| `docs/evaluation-plan.md`, `docs/rubric.md`, `tests/input-{1,2,3}.md` | P5 | plan + B1–B6 rubric + inputs; **field-coverage rule (D-11)** |
| `runs/log-*.md`, `docs/failure-analysis.md` | P6 | run logs + five-part failure analysis, incl. **after-fix re-run (D-11)** |
| `report/q1-design-philosophy.md`, `report/q4-workflow.md` | P1 | report drafts, 450–600 words each (see D-9) |
| `report/q3-concept.md` | P4 | report draft, 450–600 words |
| `report/q5-consistency.md` | P2 | report draft, 450–600 words |
| `report/q2-fun.md`, `report/q7-usage.md` | P7 | report drafts, 450–600 words each |
| `report/q6-evaluation.md`, `report/main.md` | R8 | assembly only; R8 does **not** author substance |
| `final/` generation execution | P6 + P1 | the v1.0 run is *executed* by P6/P1 (see D-12) |

## D-8 Unseen-Test Guardrails (protects component C)
- No concrete story content inside `skill/` — process instructions and generic templates only. Story material lives in `final/` and `runs/`.
- Templates contain placeholders only: no named characters, places, or plots.
- Defaults stay permissive (D-3) so any valid unseen input yields a genuinely new game (substantially identical output → 0 for C).

## D-9 Report Ownership and Word Budget
The report is a separate deliverable (brief §8, §9). Each question has a **draft owner** (D-7) who writes `report/q*.md` in English; R8 assembles by anchor and only trims to the 2,500–4,000 word limit. Budget per section: q1–q5 and q7 ≈ 450–600 words; q6 ≈ 700–900 words (it must document ≥3 runs and a retained failure).

## D-10 P1↔P2 Joint Interface: the QA Stage (protects A2)
A checklist file alone scores nothing — the Skill must *execute* it (brief §7.1, §11 A2). Joint DoD:
1. P2 writes `consistency-checklist.md` as **executable checks**, one row per item: `check | evidence to compare (F# vs document) | pass criterion | fix target file & re-run scope`. Coverage: all 15 A2 surfaces (truth, timing, method, locations, relationships, knowledge, boundaries, clue ownership, deliberate lies, red herrings, solution self-containment, booklet↔host-guide, booklet↔solution, theme consistency, ending adjudicability).
2. P2 delivers P1 a **paste-ready QA-stage text block** that walks every checklist item and requires a PASS/FIX table as output.
3. P1 embeds that block as the final stage of `SKILL.md` and references the checklist file by name.
4. P2's schema provides fields **F13** (`EN1..ENk`: trigger / winners / objective adjudication) and **F14** (per-character objective-adjudication rules); P3's host-guide template carries the matching Endings section with the DM's three determination rules.

## D-11 Evaluation Matrix, Re-test, and Field Coverage (protects A3/B/C)
- Every optional field the contract claims to support (D-3) is **varied at least once** across `tests/input-{1,2,3}.md`, and at least one input leaves the campus setting (mirrors the brief's own unseen example changing setting/tone/difficulty). Supporting a field = promising it (brief §5.1).
- The five-part failure analysis (brief Q6) is only complete with item 5 — "whether the change improved later generations": after the Skill is revised to v1.0, **re-run the same failing input** and record a before/after comparison in `runs/` and `docs/failure-analysis.md`.

## D-12 Final-Run Execution vs Acceptance (de-risks the R8 single point)
- The v1.0 final generation is **executed by P6 (runner) with P1 (Skill owner) present**, not by R8. R8 only verifies, archives, and packages. If the run fails at D5, P6/P1 fix forward — assembly is never blocked.
- The `v1.0-skill` tag guarantees the submitted game is reproducible from the submitted Skill.


## D-13 Language Policy (ratified by R1, amended)
- The entire Skill — `SKILL.md`, `references/`, and `assets/` templates — is written in **English**. P3 already rewrote all three templates in English (commits `e53d6f5`, `8a07869`), and the generated game follows the templates, so the game is produced in English as well.
- Rationale: the brief, the report, the input contract, and the teaching team's unseen run are all English; a single language removes an entire class of portability and consistency risks.
- The model must accept user input regardless of its language, but must **not translate field names or CFT IDs**; only narrative prose follows the template language (English).
- The report (Submission 1) is entirely English; no amendment needed there.

## Change Log
- **v2.1 (R1, adjudication #1):** ratified P2's section-ID system (`GF/EV/C/REL/SEC/L/OBJ/CL/ST/END/K/TA/IN`, facts as `F-nn`) as the official interface, superseding the literal "F13/F14" wording in D-10. D-10's intent (endings + objective adjudication as frozen facts) remains binding; the authoritative ID grammar is `canonical-facts-schema.md` §20.
- **v2.1 (R1, adjudication #2, amended):** language policy D-13 — entire Skill in English (P3 template rewrite ratified; supersedes the earlier zh-template draft of this clause before it was ever pushed); P1 must restate it in SKILL.md so the unseen run behaves identically.
- **v2 (R1):** aligned plan with marking scheme — added D-2 rule 4 (multiple endings), D-6 portability run, D-9 report ownership/word budget, D-10 P1↔P2 QA-stage interface + F13/F14 + host-guide Endings, D-11 field-coverage test matrix + after-fix re-run, D-12 final-run executor split; updated D-7 ownership table.
