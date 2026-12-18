## q7

### Skill Usage Guide

Use a fresh conversation with a general-purpose instruction model of approximately 70B parameters or fewer. Allow enough context for all six files, the input and generated materials. No external tools are needed. Exclude the host (DM) from the player count.

### Prepare the message

Begin one message with this instruction.

> Run the Skill below using only the input at the end. Follow its stages and output rules exactly.

Append each file in full, in the order below. Label each with its path, e.g. `=== skill/SKILL.md ===`.

```text
skill/SKILL.md
skill/references/canonical-facts-schema.md
skill/references/consistency-checklist.md
skill/assets/character-booklet-template.md
skill/assets/clue-card-template.md
skill/assets/host-guide-template.md
```

End with one input as shown below. For another game, start fresh and vary the supported fields within Set 9.

### Input contract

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

Always supply both required fields, including the fixed theme list. Omitted optional fields take the defaults above. Keep field names unchanged. Descriptions may use any language. Games and quality assurance (QA) records use English.

### Complete example input

```text
=== Input ===
theme_items:
- Running Track
- Star Chart
- Forgiveness
players: 5
setting: A boarding school preparing for its last athletics meet before the track closes.
genre: Campus mystery
tone: Quiet and reflective
difficulty: medium
supernatural: false
playtime_minutes: 150
forbidden_elements:
- Graphic violence
- A solution based on coincidence
special_requirements: Let players decide which findings to make public. Give each character a personal objective that the host can judge independently.
```

### Validation and limits

Stage 0 checks the files and input. Supply missing files or correct the reported fields before continuing. Unsupported inputs include other theme sets, player counts outside 4–6, unknown or duplicate fields, invalid values and incompatible requirements. Duration must be a feasible positive integer in minutes. `supernatural: true` permits supernatural elements without requiring them.

Run Stages 1–7 in order. If truncated, send this in the same conversation.

> Continue executing the Skill from the next unresolved stage or repair. Preserve the same CFT, digest, and all prior outputs. Do not restart.

### Check and distribute the output

Release requires PASS for K1–K17 and every input constraint. If final checks remain unresolved, inspect the QA table and constraint map. The game is withheld.

A successful run returns a Markdown host guide with the overview, release schedule, clue list, ending triggers, objective tests and winner rules, plus one booklet per player, clue cards and the solution. Keep the solution, Canonical Facts Table (CFT), digest, clue metadata and QA records with the DM. Share the public briefing, give each player only their own booklet and release card text to authorised recipients as scheduled.
