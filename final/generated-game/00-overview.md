# The Last Light Over the Cinder Track — Final Output

## Stage 0 — Normalised Input and Input Constraint Map

### 0.1 Normalised Input

| input_field | submitted value | normalised value | status |
|---|---|---|---|
| `theme_items` | Running Track; Star Chart; Forgiveness | Running Track; Star Chart; Forgiveness | required fixed set present exactly |
| `players` | 5 | 5 | valid (4, 5 or 6) |
| `setting` | A provincial key boarding high school in southern China, during the seven days before the annual sports meet. The 1998 cinder track — the last unsurfaced track in the district — will be torn up the morning after the meet and replaced with a parking lot. The rooftop observatory, run for eleven years by a six-member astronomy club, will close in the same round of works. Both dates are printed on the same notice, and nobody currently in the building was asked whether they agreed. | preserved verbatim | free text |
| `genre` | campus mystery with an emotional core; fair-play reconstruction | preserved verbatim | free text |
| `tone` | Restrained and elegiac. The last week of a school year — dusty, over-lit, full of announcements nobody listens to. No gore, no comic relief, no shouting matches; accusations should land quietly. | preserved verbatim | free text |
| `difficulty` | medium | medium | valid |
| `supernatural` | false | false | valid boolean |
| `playtime_minutes` | 150 | 150 | positive integer; feasible for four stages |
| `forbidden_elements` | graphic violence or detailed description of physical injury; supernatural, paranormal or science-fictional explanations; suicide, self-harm or terminal illness as a plot device; romantic relationships between staff and students; coincidence as the resolution of the central question | five separate exclusions | valid list |
| `special_requirements` | Each of the three theme items must carry a structural role rather than a decorative one; at least two of them should be load-bearing in the central mechanism, the clue system or the final solution. The game should end on what the players choose to make public rather than only on identifying a culprit, and every player character must have a personal objective that can succeed or fail independently of the others. | three separate clauses | valid free text |

No required field is missing, no unknown field is present, no duplicate field is present, and no submitted value is invalid. All optional fields were supplied, so no default was applied.

### 0.2 Input Constraint Map

| id | rule or constraint | source | intended evidence |
|---|---|---|---|
| IC-01 | Use the fixed theme set exactly: Running Track, Star Chart, Forgiveness. | input `theme_items` | CFT §14 TA rows; host §1.4; three concrete uses in booklets, cards and solution |
| IC-02 | Seat exactly five players, one role per seat. | input `players` | C1–C5; five booklets; seats 1–5 |
| IC-03 | Keep every location inside the supplied southern-China provincial boarding high-school setting during the seven days before the sports meet. | input `setting` | F-08; EV locations; host cover and §2; booklet backgrounds |
| IC-04 | Deliver a campus mystery with an emotional core and fair-play reconstruction. | input `genre` | F-01; clue routes; solution; card tone |
| IC-05 | Keep narration restrained and elegiac; no gore, no comic relief, no shouting matches. | input `tone` | card_text; host narration; closing_points; solution tone |
| IC-06 | Calibrate to medium difficulty: solvable from clues with cross-checks, but not trivially given. | input `difficulty` | 14 clues; 3 registered lies; 2 red herrings; cross-check and fallback columns; solution deduction chain |
| IC-07 | No supernatural permission; the method must be physical and social. | input `supernatural = false` | F-06; EV-05, EV-06, EV-07; CL-05, CL-06, CL-10, CL-11 |
| IC-08 | Fit the game inside 150 minutes. | input `playtime_minutes` | ST-01 30 + ST-02 40 + ST-03 40 + ST-04 40 = 150 |
| IC-09a | Exclude graphic violence or detailed description of physical injury. | input `forbidden_elements` item 1 | search of CFT, booklets, cards, host guide and solution; no injury scene or injury detail |
| IC-09b | Exclude supernatural, paranormal or science-fictional explanations. | input `forbidden_elements` item 2 | search of all documents; F-06 and solution use only keys, paper, cinder and rakes |
| IC-09c | Exclude suicide, self-harm or terminal illness as a plot device. | input `forbidden_elements` item 3 | search of all documents; no such event, condition or motive |
| IC-09d | Exclude romantic relationships between staff and students. | input `forbidden_elements` item 4 | search of all documents; C3 is advisor and teacher only; relationships are professional, collegial or custodial |
| IC-09e | Exclude coincidence as the resolution of the central question. | input `forbidden_elements` item 5 | solution §4–§9: every conclusion follows from a clue route and cross-check, not from a chance discovery |
| IC-10a | Each theme item must carry a structural role; at least two must be load-bearing in the central mechanism, clue system or final solution. | input `special_requirements` clause 1 | TA rows all structural: Running Track in CL.trigger_condition; Star Chart in F-09 and the solution; Forgiveness in END.trigger_conditions and OBJ success criteria |
| IC-10b | End on what the players choose to make public, not only on identifying a culprit. | input `special_requirements` clause 2 | ST-04 public statement; END-01, END-02 and END-03 triggers; host §7.2 |
| IC-10c | Every player character must have a personal objective that can succeed or fail independently of the others. | input `special_requirements` clause 3 | OBJ-01 to OBJ-10; one primary per character; separate binary tests at ST-04 |
| IC-11 | The constraints must coexist. | Stage 0 validation | no conflict found: the fixed themes, five seats, 150 minutes, five exclusions and three special clauses are jointly satisfiable by the design below |

Stage 0 gate: PASS. Input and dependency checks succeed; proceed to Stage 1.

---

