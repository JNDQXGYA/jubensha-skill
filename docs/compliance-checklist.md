# Compliance Checklist (Component D + Submission Structure + Marking-Scheme Alignment)

> Owner: R1; executed by R8 at D5 with full re-verification. Any unchecked item blocks submission. References are to the assignment brief.

## D. Technical Compliance (brief §11 D, 5 marks)
- [ ] `SKILL.md` present at `skill/SKILL.md` and written in pure Markdown.
- [ ] Skill directory contains **only** `SKILL.md`, `references/`, `assets/`.
- [ ] Nothing executable in the Skill: no scripts, binaries, notebooks.
- [ ] No external tools, APIs, plugins, MCP servers, databases, web browsing, or retrieval systems required.
- [ ] No vendor-specific features; runs on a general-purpose instruction-following LLM of ≈70B parameters or fewer.
- [ ] All resources are inside the submitted directory or the user input; a text-only LLM can use every asset.
- [ ] `tools/` contents excluded from the submission package.

## Submission Structure (brief §9)
- [ ] **Submission 1 — Report:** `report/main.md` contains Q1–Q7 with exact question numbers; 2,500–4,000 words excluding the generated game; English.
- [ ] **Submission 2 — Skill directory:** complete `skill/` tree.
- [ ] **Submission 3 — Final input and game:** `final/input.md` complete; `final/generated-game/` produced by the submitted Skill's final version (tag `v1.0-skill`); no manual content rewrites (formatting/file-splitting allowed).
- [ ] Final input uses the theme set declared in Q3 (Set 9).
- [ ] Generated game is complete for 4–6 players: overview, host guide, booklets, clues, solution, multiple endings.

## Multiple Endings (brief "Design Requirement: Multiple Endings"; protects B2/C)
- [ ] Canonical schema contains F13 (endings `EN1..ENk` with triggers) and F14 (per-character objective-adjudication rules).
- [ ] Host guide template has an Endings section giving the DM rules for: which ending occurred / which objectives achieved / which player(s) succeeded.
- [ ] Endings branch on player decisions and objective outcomes without altering the fixed central truth.

## Executed Consistency Stage (brief §7.1, §11 A2)
- [ ] `SKILL.md` contains a final QA stage that invokes every item of `references/consistency-checklist.md` by name and requires a PASS/FIX table as output (not a vague "be consistent").
- [ ] Checklist items are executable: each states what to compare, the pass criterion, and the fix target.
- [ ] Coverage spans all 15 A2 surfaces (truth, timing, method, locations, relationships, knowledge, boundaries, clue ownership, deliberate lies, red herrings, solution self-containment, booklet↔host-guide, booklet↔solution, theme consistency, ending adjudicability).

## Integrity, Evaluation, and Portability
- [ ] No pre-written concrete story inside `skill/` (protects component C).
- [ ] Q7 input contract matches D-3 of `DECISIONS.md` exactly.
- [ ] `tests/` contains ≥3 contract-valid inputs with meaningful variation; **every supported optional field varied at least once; ≥1 non-campus setting**.
- [ ] `runs/` logs ≥3 runs, each with model name (≤70B) and input reference; **≥1 portability re-run with a second ≤70B model**.
- [ ] `docs/failure-analysis.md` retains ≥1 failure with the five-part analysis, including an after-fix re-run of the same input with before/after comparison.
- [ ] All red herrings verified logically compatible with the true timeline; no character knows what they could not know; booklets cross-checked against host guide and solution.
