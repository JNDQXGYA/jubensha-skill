# DECISIONS — Central Decision Register (Single Source of Truth)

> Owner: R1 (Architect). Ratified at D0; **interface freeze** takes effect at the end of Stage 1 (file paths, schema field names, anchors `q1…q7 / a1…a4 / b1…b6`, input contract fields). After the freeze, any change requires an issue → R1 approval → an entry in the Change Log at the bottom of this file.

## D-1 Theme Set

- **Selected: Set 9 — Running Track / Star Chart / Forgiveness**
- Backup (used only if the whole group overrules Set 9 by majority): Set 12 — Transfer Student / Pendulum / An Apology Owed.
- Rationale: the three items map naturally onto three different scoring surfaces — Running Track → timeline / lap pacing / alibi checking; Star Chart → clue system (coordinates, codes, position encoding); Forgiveness → motive and core emotional conflict. At least two structural roles are therefore satisfied by construction; the game needs no supernatural elements, keeps fairness high, and is friendly to a ≤70B general-purpose LLM.

## D-2 Three Iron Rules of the Skill Design

1. **Facts first.** Canonical facts (central truth, motive, method/mechanism, timeline, incident time & location, knowledge boundaries, clue ownership) are frozen *before* any prose is written. All later documents cite these facts.
2. **Knowledge-boundary matrix drives character booklets.** For every character, three mandatory columns: *Knows / Does not know / Can reasonably infer*.
3. **Solvability is built in.** Every important clue records: when it becomes available, who can access it, which conclusion it supports, and whether it is reliable, incomplete, misleading, or deliberately false. The final solution must never depend on information players cannot obtain.

## D-3 Input Contract

The teaching team only tests fields the documentation claims to support, and may change any supported field. Therefore: few required fields, robust defaults for everything else.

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

- Deliverables are pure Markdown (GFM dialect). No programming-language runtime, no packages, no executable components anywhere in the submission.
- Auxiliary scripts, if any, live only in `tools/` and **never enter the submission package**; the Skill directory must not depend on them.
- DOCX export (if required): `pandoc >= 3` only.
- Images: prohibited in both the Skill and the report; use text descriptions instead (compliance + usable by a text-only LLM).

## D-5 Naming, Anchors, and Versions

- File names: kebab-case. Markdown headings start at `##` (`#` reserved for R8's assembled report).
- Report anchors: `q1…q7`, `a1…a4`, `b1…b6`. R8 assembles strictly by anchor.
- Git tags: `v0.1-skill` (Stage D3 start), `v1.0-skill` (used for the final generation), `final-submission` (D5).

## D-6 Items Resolved (previously pending)

- **AI-assistance policy (recorded default; revise only if the course states otherwise):** all text inside `skill/` is written and owned by the group; AI tools may assist with brainstorming and evaluation drafting, but every submitted sentence is human-reviewed and owned by the group; a short disclosure appendix is added to the report.
- **Report format:** Markdown master (`report/main.md`); export to DOCX via `pandoc >= 3` at submission time if the course portal requires it. Word count 2,500–4,000 (excluding the generated game), counted on the Markdown master.
- **Reference model for running the Skill:** primary `Llama-3.3-70B-Instruct` (≤70B general-purpose instruction model); fallback `Qwen2.5-32B-Instruct`. Every run logs the exact model name in `runs/log-*.md`; the Skill itself must remain model-agnostic.

## D-7 Directory Structure and File Ownership

| Path | Owner | Content |
|---|---|---|
| `DECISIONS.md`, `docs/glossary.md`, `docs/compliance-checklist.md` | R1 | this register; ≥40-term glossary; D-section compliance checklist |
| `skill/SKILL.md` | P1 | Q1 design philosophy + Q4 staged workflow |
| `skill/references/consistency-checklist.md`, `skill/references/canonical-facts-schema.md` | P2 | Q5 consistency procedures + fact-table schema |
| `skill/assets/*.md` (3 templates) | P3 | character booklet / host guide / clue card templates |
| `docs/concept.md`, `final/input.md` | P4 | Q3 concept + final input (Set 9) |
| `docs/evaluation-plan.md`, `docs/rubric.md`, `tests/input-{1,2,3}.md` | P5 | evaluation plan, B1–B6 rubric, ≥3 test inputs |
| `runs/log-*.md`, `docs/failure-analysis.md` | P6 | run logs + five-part failure analysis |
| `report/q2-fun.md`, `report/q7-usage.md` | P7 | Q2 fun mechanisms + Q7 usage guide |
| `report/main.md`, `report/q6-evaluation.md`, `final/` assembly | R8 | assembly, final v1.0 run, packaging |

## D-8 Unseen-Test Guardrails (protects component C)

- No concrete story content may exist inside `skill/` — only process instructions and *generic* templates. All story material lives in `final/` and `runs/`.
- Templates must not contain named characters, places, or plots; placeholders only.
- The input contract (D-3) keeps defaults permissive so any valid unseen input produces a genuinely new game (substantially identical output → 0 for C).

## Change Log

(Interface freeze: end of Stage 1 / D2. Format: date / proposer / change / approver / affected files.)
