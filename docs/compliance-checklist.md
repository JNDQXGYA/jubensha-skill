# Compliance Checklist (Component D + Submission Structure)

> Owner: R1; executed by R8 at D5 with full re-verification. Any unchecked item blocks submission. References are to the assignment brief.

## D. Technical Compliance (brief §11 D, 5 marks)

- [ ] `SKILL.md` present at `skill/SKILL.md` and written in pure Markdown.
- [ ] Skill directory contains **only** `SKILL.md`, `references/`, `assets/` — no other directories or files.
- [ ] Nothing executable anywhere in the Skill: no Python/JavaScript/shell scripts, no binaries, no notebooks.
- [ ] No external tools, APIs, plugins, MCP servers, databases, web browsing, or retrieval systems required to run the Skill.
- [ ] No vendor-specific features: the Skill runs on any general-purpose instruction-following LLM of ≈70B parameters or fewer.
- [ ] Every resource needed to run the Skill is inside the submitted directory or the user input; a text-only LLM can use all assets (no image-only information).
- [ ] `tools/` contents and any helper scripts are excluded from the submission package.

## Submission Structure (brief §9)

- [ ] **Submission 1 — Report:** `report/main.md` contains Q1–Q7 with the exact question numbers; 2,500–4,000 words excluding the generated game; English.
- [ ] **Submission 2 — Skill directory:** complete `skill/` tree as specified above.
- [ ] **Submission 3 — Final input and game:** `final/input.md` complete; `final/generated-game/` produced by the submitted Skill's final version (tag `v1.0-skill`); no manual content rewrites (formatting and file-splitting allowed).
- [ ] Final input uses the theme set declared in Q3 (Set 9).
- [ ] Generated game is a complete 4–6 player Jubensha-style game (overview, host guide, booklets, clues, solution, multiple endings).

## Integrity and Unseen-Test Guards

- [ ] No pre-written concrete story inside `skill/` (no named characters, places, or plots in `SKILL.md` or templates) — protects component C from "substantially the same" = 0.
- [ ] Input contract in Q7 matches D-3 of `DECISIONS.md` exactly (the teaching team builds the unseen input from it).
- [ ] `tests/` contains ≥3 inputs following the contract with meaningful variation (player count, setting, tone, difficulty) plus one difficult combination.
- [ ] `runs/` logs at least 3 runs; `docs/failure-analysis.md` documents at least one retained failure with the five-part analysis.
- [ ] All red herrings verified logically compatible with the true timeline (checked in the consistency stage).
- [ ] Character booklets cross-checked against host guide and final solution (no character knows what they could not know).
