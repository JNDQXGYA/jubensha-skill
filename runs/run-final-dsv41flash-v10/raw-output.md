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

# Canonical Facts Table (CFT) — DM-only

**Game:** The Last Light Over the Cinder Track  
**Version:** 1.0, frozen before prose  
**Gate status:** V1–V16 PASS (18 December 2026)  
**Authority:** This table is the sole authority for every generated document.

## §4 Global facts (GF)

| fact_id | field | value | source |
|---|---|---|---|
| F-01 | `central_truth` | On Tuesday night, 21:35, advisor C3 removed the club's founding star chart from the rooftop observatory and hid it in the long-jump pit, to stop its false 1987 date from being verified. | design |
| F-02 | `responsible_party` | C3 | design |
| F-03 | `responsible_party_type` | person | design |
| F-04 | `affected_target` | The astronomy club's founding star chart and its 1987 first-light record, removed from the observatory frame and hidden. | design |
| F-05 | `motive` | C3 hid the chart so its false 1987 date would not be verified before the observatory closed and the club's founding grant was questioned. | design |
| F-06 | `method` | The chart was rolled into a mailing tube, pushed into the cinder at the far end of the long-jump pit at 21:42, and covered with raked cinder. | design |
| F-07 | `incident_time` | Tuesday 16 June 1998, 21:35. | design |
| F-08 | `incident_location` | Rooftop observatory, Science Building, Qingnan Provincial Boarding High School. | design |
| F-09 | `supporting_fact` | The founding star chart dated 12 March 1987 was drawn from an atlas because the sky that night was overcast and no observation was made. | design |
| F-10 | `supporting_fact` | C2 trained on the cinder track from 21:20 to 21:45 on Tuesday 16 June 1998, against the coach's ban. | design |

## §5 Events (EV)

| event_id | scope | event_time | event_location | participants | observable_action | observable_by | establishes | branch_effect |
|---|---|---|---|---|---|---|---|---|
| EV-01 | backstory | 12 March 1987, 20:00 | Rooftop observatory, Science Building | C3, C5 | Six founding students stand under cloud cover; the dome is not opened; the stair door is locked at 20:20. | C3, C5 | F-09 | — |
| EV-02 | backstory | 14 March 1987, 16:00 | Physics office, Science Building | C3 | C3 hands a hand-drawn star chart dated 12 March 1987 to the faculty sponsor; the sponsor signs the bottom margin. | C3 | F-09 | — |
| EV-03 | backstory | 15 June 1998, 16:30 | Rooftop observatory, Science Building | C1, C3 | C1 opens the logbook to 12 March 1987, points at the page, then at the framed chart; C3 writes a note. | C1, C3 | F-09 | — |
| EV-04 | backstory | 16 June 1998, 21:35 | Cinder track, 200m mark, seen from equipment shed and newspaper office | C2 | C2 runs four starts from the 200m mark; at 21:35 the observatory light goes out and a raincoated figure crosses the stair landing. | C2, C4, C5 | F-07, F-10 | — |
| EV-05 | backstory | 16 June 1998, 21:36 | Rooftop observatory, Science Building | C3 | C3 lifts the framed chart from the wall, rolls it, and leaves; a paper corner tears off under the backing board. | none | F-01, F-02, F-06, F-08 | — |
| EV-06 | backstory | 16 June 1998, 21:38 | Observatory stair door, Science Building | C3 | C3's black bicycle with a long cardboard tube in its rear basket leans against the observatory stair door. | C4, C5 | F-06 | — |
| EV-07 | backstory | 16 June 1998, 21:42 | Long-jump pit, cinder track | C3 | C3 pushes a mailing tube into the cinder at the far end of the long-jump pit and rakes cinder over it. | none | F-06 | — |
| EV-08 | backstory | 17 June 1998, 06:10 | Long-jump pit, cinder track | C5 | C5 rakes the far end of the pit, uncovers the end of a mailing tube, looks toward the Science Building, and rakes cinder back over it. | C5 | F-06 | — |
| EV-09 | backstory | 17 June 1998, 07:40 | Rooftop observatory, Science Building | C1, C4 | C1 opens the observatory, lifts the empty frame's backing board, and holds up a torn paper corner; C4 writes in a notebook. | C1, C4 | F-04 | — |
| EV-10 | in_game | ST-02, 15:45 | Long-jump pit, cinder track | C1, C2, C3, C4, C5 | C5 pulls a brown mailing tube from the cinder at the far end of the pit; C1 unrolls a hand-drawn star chart. | public | F-06 | Item ownership: the chart becomes public evidence; suspicion may shift to C3. |
| EV-11 | in_game | ST-03, 16:20 | Rooftop observatory, Science Building | C1, C2, C3, C4, C5 | C4 reads the 12 March 1987 logbook entry aloud; C3 turns and leaves the observatory. | public | F-09 | Suspicion and alliance: C3's departure is recorded; players may treat him as a suspect. |
| EV-12 | in_game | ST-03, 16:35 | Rooftop observatory, Science Building | C1, C2, C3, C4, C5 | C1 reads a blue-ink letter aloud; C3 looks out the window and says nothing. | public | F-05 | Disclosure: the letter's motive is public; C3's silence is recorded. |

## §6 Characters (C)

### 6.1 Character registry

| character_id | name | public_identity | one_line_role | role_tag | objective_ids | secret_ids |
|---|---|---|---|---|---|---|
| C1 | Su Wan | Third-year student and astronomy club president; keeps the observatory key and logbook. | holds the observatory key and the club logbook | witness | OBJ-01, OBJ-02 | SEC-01 |
| C2 | Luo Ping | Third-year student and track team captain; holds the lane assignment sheet for the final meet. | holds the lane sheet and the equipment-room stopwatch | suspect | OBJ-03, OBJ-04 | SEC-02, SEC-03 |
| C3 | Shen Yuzhen | Physics teacher and faculty advisor to the astronomy club since its founding. | is the club's faculty advisor and the chart's custodian | authority | OBJ-05, OBJ-06 | SEC-04, SEC-05, SEC-09 |
| C4 | He Xiaoman | Second-year student and editor of the school newspaper; collects petition signatures. | holds the petition clipboard and the newspaper's draft | witness | OBJ-07, OBJ-08 | SEC-06 |
| C5 | Gu Shun | Groundskeeper who has raked the cinder track for nineteen years. | knows every layer of the cinder track | outsider | OBJ-09, OBJ-10 | SEC-07, SEC-08 |

### 6.2 Relationship edges

| from | to | public_relation | true_relation | knows_true_nature | tension |
|---|---|---|---|---|---|
| C1 | C2 | classmates and co-planners of the farewell exhibition | C1 needs C2's account of Tuesday night for the booklet; C2 has not yet agreed to give it. | yes | the unwritten track column for the booklet |
| C1 | C3 | student club president and faculty advisor | C1 suspects C3 is hiding the chart's date; she does not know he removed it. | no | C3's Monday request that she wait until after the meet |
| C1 | C4 | club president and student newspaper editor | C1 and C4 are preparing the observatory's farewell booklet together, with different aims. | yes | whether the booklet will print the chart's 1987 date |
| C1 | C5 | club president and the groundskeeper who opens the roof for her | C5 was groundskeeper on the 1987 founding night and knows the chart is false. | no | the observatory roof-door key C5 still carries |
| C2 | C1 | track captain and astronomy club president | C2 wants C1 to keep her night practice out of the booklet; C1 has not heard about it. | yes | the track page of the farewell booklet |
| C2 | C3 | student and physics teacher | C2 saw a raincoated figure on the observatory stairs at 21:35; she does not know it was C3. | no | C3's signature on her relay entry |
| C2 | C4 | track captain and newspaper editor | C4 has asked C2 for an interview about the track's last season. | yes | the unanswered interview request |
| C2 | C5 | track captain and track groundskeeper | C5 saw C2 running on the track at 21:25; C2 does not know he saw her. | no | the stopwatch C2 borrowed from the equipment room |
| C3 | C1 | faculty advisor and club president | C3 knows C1 read the 1987 logbook and asked her to wait until after the meet. | yes | the logbook page C1 has already read |
| C3 | C2 | physics teacher and track captain | C3 signed C2's relay entry; he does not know she was on the track on Tuesday night. | no | the relay entry signature |
| C3 | C4 | physics teacher and student newspaper editor | C4 saw C3's bicycle at the observatory stair door at 21:38; C3 does not know she saw it. | no | C4's request to photograph the founding chart |
| C3 | C5 | physics teacher and observatory groundskeeper | C5 was groundskeeper on the 1987 founding night and knows the chart is false; C3 does not know C5 knows. | no | the roof-door key C5 holds |
| C4 | C1 | newspaper editor and club president | C4 wants C1 to release the chart for a photograph; C1 keeps delaying. | yes | the photograph of the founding chart |
| C4 | C2 | newspaper editor and track captain | C4 has asked C2 for an interview about the track's last season. | yes | C2's unanswered interview request |
| C4 | C3 | student newspaper editor and physics teacher | C4 saw C3's bicycle at the observatory stair door on Tuesday night and has not told him. | yes | the photograph request she made to him on Monday |
| C4 | C5 | newspaper editor and groundskeeper | C5 found a mailing tube in the pit at dawn and has not told C4. | no | the petition signatures C4 collects at the track gate |
| C5 | C1 | groundskeeper and club president | C5 has opened the roof for C1 for three years and knows she read the 1987 logbook. | yes | the roof-door key |
| C5 | C2 | groundskeeper and track captain | C5 saw C2 running on the track at 21:25 and has not reported it. | yes | the equipment-room stopwatch |
| C5 | C3 | groundskeeper and physics teacher | C5 was groundskeeper on the 1987 founding night and knows the chart is false; he has not told C3. | yes | the 1987 founding night |
| C5 | C4 | groundskeeper and newspaper editor | C5 has not told C4 about the tube he found at dawn. | yes | the petition signatures at the track gate |

## §7 Secrets (SEC)

| secret_id | holder | content | secret_type | kept_from | exposure_consequence | revealed_at | protects |
|---|---|---|---|---|---|---|---|
| SEC-01 | C1 | C1 read the 1987 logbook on Monday and agreed to C3's request to wait until after the meet before saying anything about the chart's date. | actively_hidden | C2, C4 | C1's silence becomes public and her objective to publish the chart finding fails. | ST-03 | F-09 |
| SEC-02 | C2 | C2 trained on the track on Tuesday night against the coach's ban and intends to say she was in the dormitory. | actively_hidden | public | C2's relay entry is removed and her secondary objective fails. | ST-02 | L-01 |
| SEC-03 | C2 | C2 borrowed the equipment-room stopwatch without signing it out and kept the timing slip. | actively_hidden | C5 | C5 reports the missing stopwatch and the team is penalized. | ST-04 | L-01 |
| SEC-04 | C3 | C3 drew the founding star chart from an atlas in 1987 and dated it to the overcast first night. | actively_hidden | public | The club's founding record is declared false and the observatory's memorial plaque is withdrawn. | ST-03 | F-09 |
| SEC-05 | C3 | C3 removed the chart on Tuesday night and hid it in the long-jump pit; he says he was marking papers in the physics office. | actively_hidden | public | C3 is named as responsible and his primary objective fails. | ST-04 | L-02 |
| SEC-06 | C4 | C4 saw C3's bicycle at the observatory stair door on Tuesday night and withheld it from C1 on Wednesday morning. | actively_hidden | C1 | C1 accuses C4 of protecting C3 and C4's primary objective fails. | ST-03 | F-01 |
| SEC-07 | C5 | C5 found the mailing tube in the long-jump pit at dawn on Wednesday and raked cinder back over it. | actively_hidden | public | C5 is accused of hiding the chart and his long service is questioned. | ST-02 | F-06 |
| SEC-08 | C5 | C5 was groundskeeper on the overcast founding night in 1987 and knows the chart is not an observation record. | actively_hidden | public | C5 must admit he knew the founding record was false and stayed silent. | ST-03 | F-09 |
| SEC-09 | C3 | C3 tells the others the founding chart was sent to the district archive for safekeeping. | actively_hidden | public | The chart is found in the long-jump pit and the claim is exposed as false. | ST-02 | L-03 |

## §8 Deception register (L)

| lie_id | speaker | claim | truth_ref | intent | first_told | exposed_by | believed_by |
|---|---|---|---|---|---|---|---|
| L-01 | C2 | I was in the dormitory from 21:00 to 22:00 on Tuesday. | F-10 | avoid_blame | ST-01 | CL-08, CL-14 | C1 |
| L-02 | C3 | I was marking papers in the physics office from 21:00 to 22:00. | F-01 | protect_self | ST-01 | CL-09, CL-10, CL-11 | C1 |
| L-03 | C3 | The founding chart was sent to the district archive for safekeeping. | F-06 | protect_self | ST-01 | CL-05, CL-06, CL-09 | C2 |

## §9 Objectives (OBJ)

| objective_id | holder | text | priority | success_criteria | judged_at | conflicts_with |
|---|---|---|---|---|---|---|
| OBJ-01 | C1 | I want the 1987 chart finding made public. | primary | At the end of ST-04, the DM records whether the public statement contains the finding that the founding chart dated 12 March 1987 was drawn from an atlas. If the statement is not recorded or omits the finding, the objective is unmet. | ST-04 | OBJ-05 |
| OBJ-02 | C1 | I want the petition against the demolition included in the public statement. | secondary | At the end of ST-04, the DM records whether the public statement includes the petition's demand that the track and observatory works be halted. If the statement is not recorded or omits the petition, the objective is unmet. | ST-04 | — |
| OBJ-03 | C2 | I want the chart finding published with C3's name. | primary | At the end of ST-04, the DM records whether the public statement contains both the finding that the founding chart was drawn from an atlas and C3's name as responsible. If the statement is not recorded or omits either, the objective is unmet. | ST-04 | OBJ-06 |
| OBJ-04 | C2 | I want to keep my place on the 4x100 relay. | secondary | At the end of ST-04, the DM records whether the lane sheet still lists C2 on the 4x100 relay. If the lane sheet is not checked or C2 has been removed, the objective is unmet. | ST-04 | — |
| OBJ-05 | C3 | I want the 1987 chart finding kept out of the public statement. | primary | At the end of ST-04, the DM records whether the public statement omits the finding that the founding chart was drawn from an atlas. If the statement is not recorded, the objective is unmet. | ST-04 | OBJ-01 |
| OBJ-06 | C3 | I want my name kept out of the public statement. | secondary | At the end of ST-04, the DM records that the public statement has been read and does not contain C3's name as responsible. If no statement is recorded or C3 is named, the objective is unmet. | ST-04 | OBJ-03 |
| OBJ-07 | C4 | I want the chart finding published without naming C3. | primary | At the end of ST-04, the DM records whether the public statement contains the finding that the founding chart was drawn from an atlas and does not contain C3's name as responsible. If the statement is not recorded or either condition fails, the objective is unmet. | ST-04 | OBJ-03 |
| OBJ-08 | C4 | I want the petition included in the public statement. | secondary | At the end of ST-04, the DM records whether the public statement includes the petition's demand that the track and observatory works be halted. If the statement is not recorded or omits the petition, the objective is unmet. | ST-04 | — |
| OBJ-09 | C5 | I want the 1987 chart finding kept out of the public statement. | primary | At the end of ST-04, the DM records whether the public statement omits the finding that the founding chart was drawn from an atlas. If the statement is not recorded, the objective is unmet. | ST-04 | OBJ-01 |
| OBJ-10 | C5 | I want the retrieved chart returned to the frame or the club archive, not destroyed. | secondary | At the end of ST-04, the DM records the chart's location as frame, archive, or destroyed or removed. If it is in the frame or archive, the objective is achieved; if it is destroyed, removed, or its location is not recorded, the objective is unmet. | ST-04 | — |

## §10 Clues (CL)

### 10.1 Identity and release

| clue_id | clue_name | carrier_type | available_at_stage | trigger_condition | accessible_to | supports_fact |
|---|---|---|---|---|---|---|
| CL-01 | Torn chart corner | object | ST-01 | C1 lifts the frame's backing board during the opening examination; the corner is under it. | public | F-04, F-09, F-01 |
| CL-02 | Empty frame, lifted backing | scene | ST-01 | Examine the north-wall frame in the observatory at the opening. | public | F-04, F-08 |
| CL-03 | 1987 logbook entry | record | ST-01 | C1 opens the club logbook to the page for 12 March 1987 and reads it aloud. | public | F-09, F-01 |
| CL-04 | 1987 almanac page | record | ST-01 | C1 turns to the almanac page pasted inside the logbook's back cover. | public | F-09, F-01 |
| CL-05 | Mailing tube in the long-jump pit | object | ST-02 | C5 rakes the far end of the long-jump pit at the DM's cue; the rake strikes a cardboard tube. | public | F-06, F-01 |
| CL-06 | Rolled founding star chart | object | ST-02 | Open the tube's taped cap and unroll the paper. | public | F-09, F-01, F-06 |
| CL-07 | C5's dawn account | testimony | ST-02 | Ask C5 what he saw at the pit before the others arrived. | C5 | F-06 |
| CL-08 | C2's stair sighting | testimony | ST-02 | Ask C2 what she saw from the track on Tuesday night. | C2 | F-07 |
| CL-09 | C4's window account | testimony | ST-03 | Ask C4 what she saw from the newspaper office window on Tuesday night. | C4 | F-07, F-02, F-03 |
| CL-10 | Brass frame key | object | ST-03 | Search the top drawer of C3's physics-office desk. | public | F-02, F-03, F-06 |
| CL-11 | Cinder-cuffed shoes | object | ST-03 | Look at the shoes outside the physics office door when C3 is called to the observatory. | public | F-02, F-03, F-06 |
| CL-12 | Unsent letter to the founders | record | ST-03 | Search the locked lower drawer of C3's desk; C1 opens it with the physics-office spare key. | public | F-05, F-09, F-01 |
| CL-13 | C1's Monday account | testimony | ST-04 | Ask C1 what C3 said in the observatory on Monday afternoon. | C1 | F-05, F-02 |
| CL-14 | C2's stopwatch slip | record | ST-04 | C2 produces the equipment-room stopwatch slip if the others agree not to report her night practice. | requires trade | F-07, F-10 |

### 10.2 Quality and function

| clue_id | reliability | if_false | is_red_herring | herring_compatibility | cross_check_with | fallback_clue_id | essential | observable_layer |
|---|---|---|---|---|---|---|---|---|
| CL-01 | reliable | — | no | — | CL-04, CL-06 | CL-06 | yes | A torn paper corner, yellowed, shows part of a hand-drawn star field, the date '12 March 1987', and a small circle labeled 'Saturn' beside the label 'Leo'. |
| CL-02 | reliable | — | no | — | CL-01 | CL-01 | yes | A brass frame on the observatory's north wall is empty. Its glass is intact; the backing board sits slightly askew; the four screw heads are bright where a screwdriver has recently turned them. |
| CL-03 | reliable | — | no | — | CL-04, CL-12 | CL-12 | yes | The club logbook, page headed '12 March 1987': 'Cloud cover 10/10. Dome not opened. No observation.' The next line reads 'Chart prepared for sponsor, 14 March.' |
| CL-04 | reliable | — | no | — | CL-01, CL-06 | CL-12 | yes | A pasted almanac table headed 'March 1987' lists Saturn in Sagittarius and Jupiter in Pisces. A pencil line underlines 'Saturn — Sagittarius'. |
| CL-05 | reliable | — | no | — | CL-06, CL-07 | CL-07 | yes | A brown cardboard mailing tube, 60 cm long, lies in fresh grey cinder at the far end of the long-jump pit. Its cap is taped; a faint white lime line crosses the tube. |
| CL-06 | reliable | — | no | — | CL-03, CL-04 | CL-01 | yes | A hand-drawn star chart on yellowed paper, torn at one corner. The top reads '12 March 1987, First Light, Astronomy Club'. Saturn is plotted in Leo; six signatures run along the bottom margin. |
| CL-07 | reliable | — | yes | C5 covered the tube at 06:10, but the tube lay under cinder raked the night before; his account and CL-05 and CL-06 place the hiding at 21:42, not at dawn. | CL-05 | CL-05 | yes | C5 says that at 06:10 he raked the far end of the pit, uncovered the end of a mailing tube, looked toward the Science Building, and raked cinder back over it. |
| CL-08 | incomplete | — | no | — | CL-09 | CL-09 | yes | C2 says that at 21:35 the observatory light went out and a figure in a long dark raincoat crossed the stair landing below the dome; she could not see the face. |
| CL-09 | reliable | — | no | — | CL-08, CL-10 | CL-08 | yes | C4 says that at 21:35 the observatory light went out; at 21:38 she saw C3's black bicycle leaning at the observatory stair door, its rear basket holding a long cardboard tube. |
| CL-10 | reliable | — | no | — | CL-02, CL-11 | CL-11 | yes | A small brass key on a paper tag reading 'FRAME — OBS.' Fine grey cinder grit is packed around the teeth. |
| CL-11 | reliable | — | no | — | CL-10, CL-05 | CL-10 | yes | A pair of brown leather shoes by the physics office door. Grey cinder dust covers the right heel; a thin white lime line crosses the right cuff. |
| CL-12 | reliable | — | no | — | CL-03, CL-04, CL-06 | CL-13 | yes | A handwritten letter in blue ink, dated 14 June 1998, addressed 'To the five founders': 'I dated the chart 12 March 1987 though the sky was overcast and we saw nothing; I copied Saturn from the atlas. The booklet must not print it.' |
| CL-13 | incomplete | — | no | — | CL-12 | CL-12 | yes | C1 says that on Monday at 16:30 C3 asked her to wait until after the sports meet before printing anything about the chart's date; he said the closure papers had to be signed first. |
| CL-14 | misleading | — | yes | C2 was on the track at 21:20 to 21:45 but never entered the observatory; the slip places her at the 200m mark while CL-08 and CL-09 place the figure at the stair door. | CL-08, CL-09 | CL-09 | yes | A yellow equipment-room slip stamped '21:20 IN' and '21:45 OUT', signed 'Luo Ping', with four pencil marks reading 'starts 1-4'. |

## §11 Stages (ST)

| stage_id | stage_goal | duration_minutes | opens_clues | opens_events | end_condition |
|---|---|---|---|---|---|
| ST-01 | Open the case: the empty frame, the logbook and the almanac establish that the chart is missing and its 1987 date is disputed. | 30 | CL-01, CL-02, CL-03, CL-04 | — | Every player has stated one question they want answered about the empty frame or the 1987 logbook. |
| ST-02 | Recover the chart from the long-jump pit and test the Tuesday-night movements. | 40 | CL-05, CL-06, CL-07, CL-08 | EV-10 | The tube has been opened and every player has named one person they think was on the observatory stairs at 21:35. |
| ST-03 | Test the alibis and the 1987 founding record: the letter, the key, the shoes and the window account. | 40 | CL-09, CL-10, CL-11, CL-12 | EV-11, EV-12 | Every player has named the person they believe removed the chart and has stated one piece of evidence for that name. |
| ST-04 | Decide what to make public: the players write the public statement that determines the ending. | 40 | CL-13, CL-14 | — | All five publication slips are collected and the DM has read the recorded public statement aloud. |

## §12 Endings (END)

| ending_id | name | priority | trigger_conditions | resolved_objectives | winner_ids | closing_points |
|---|---|---|---|---|---|---|
| END-01 | The Full Ledger | 1 | P_CHART = yes AND P_NAMES = yes, recorded from the public statement at ST-04. If no statement is recorded, P_CHART = no and P_NAMES = no. | OBJ-01, OBJ-02, OBJ-03, OBJ-04, OBJ-06, OBJ-08, OBJ-10 | C1, C2 | The 1987 chart lies on the observatory table beside the almanac; the six signatures are read aloud. C3 writes his name under the finding and asks that the five founders be told before the district is. The petition is filed with the statement; the works notice is not withdrawn, but the objection enters the record. The track is torn up the next morning; the observatory opens its last night to anyone who climbs the stairs. The question of what to do with a true record that hurts people is left with the players. |
| END-02 | The Quiet Correction | 2 | P_CHART = yes AND P_NAMES = no, recorded from the public statement at ST-04. If no statement is recorded, P_CHART = no and P_NAMES = no. | OBJ-01, OBJ-02, OBJ-04, OBJ-06, OBJ-07, OBJ-08, OBJ-10 | C1, C4 | The chart finding is printed without a name; the six signatures remain on the margin. C3's letter is sealed in the club archive for ten years; the almanac page stays pasted in the logbook. The petition is filed; the works proceed; the observatory closes without a public accusation. C1 and C4 have their primary objectives; C2's call for a name is not recorded. The track is raked level; the pit yields nothing more. |
| END-03 | The Last Notice | 3 | Unconditional fallback — matches every remaining state (P_CHART = no, regardless of P_NAMES or P_TRACK); the ST-04 statement record is completed as empty if no slips were collected. | OBJ-04, OBJ-05, OBJ-06, OBJ-09, OBJ-10 | C3, C5 | The works notice stands; the chart is not printed in the farewell booklet. The empty frame is taken down; the torn corner remains in the logbook. C3 and C5 have their primary objectives; the 1987 record is left as it was. The track is torn up; the observatory is locked; no public correction is made. The players leave with what they know; the school does not ask. |

## §13 Knowledge matrix (opening snapshot)

| fact_id | C1 | C2 | C3 | C4 | C5 |
|---|---|---|---|---|---|
| F-01 | I:CL-09 | I:CL-09 | K:EV-05 | I:CL-10 | I:CL-11 |
| F-02 | I:CL-09 | I:CL-09 | K:EV-05 | I:CL-10 | I:CL-11 |
| F-03 | I:CL-09 | I:CL-09 | K:EV-05 | I:CL-10 | I:CL-11 |
| F-04 | K:EV-09 | U:not_told | K:EV-05 | K:EV-09 | U:not_told |
| F-05 | I:CL-12 | I:CL-12 | K:EV-05 | I:CL-12 | I:CL-12 |
| F-06 | I:CL-05 | I:CL-05 | K:EV-07 | I:CL-05 | K:EV-08 |
| F-07 | I:CL-09 | K:EV-04 | K:EV-05 | K:EV-04 | K:EV-04 |
| F-08 | K:EV-09 | K:public | K:EV-05 | K:EV-09 | K:public |
| F-09 | K:EV-03 | U:not_told | K:EV-01 | I:CL-03 | K:EV-01 |
| F-10 | U:absent | K:EV-04 | I:CL-14 | U:absent | K:EV-04 |
| L-01 | U:not_told | K:L-01 | U:not_told | U:not_told | U:not_told |
| L-02 | U:not_told | U:not_told | K:L-02 | U:not_told | U:not_told |
| L-03 | U:not_told | U:not_told | K:L-03 | U:not_told | U:not_told |

## §14 Theme anchors (TA)

| theme_item | structural_role | carried_by_field | is_structural | use_notes |
|---|---|---|---|---|
| Running Track | clue system | CL.trigger_condition | yes | CL-05, CL-06 and CL-07 place the chart in the long-jump pit; CL-14 and EV-04 fix C2's track session at 21:20 to 21:45; the track's demolition deadline drives ST-02. |
| Star Chart | motive and solution | F-09 | yes | The false 1987 founding chart is the object C3 hides; CL-01, CL-03, CL-04 and CL-12 expose its date and Saturn plotting; F-05 and F-09 carry the solution. |
| Forgiveness | endings and solution | END.trigger_conditions | yes | END-01, END-02 and END-03 are selected by the public statement at ST-04; the players decide whether to publish the chart finding and C3's name; OBJ-01 to OBJ-10 settle the personal stakes. |

## §15 Input echo and constraint map (IN)

| input_field | value | enforced_in | verified_by |
|---|---|---|---|
| `theme_items` | Running Track; Star Chart; Forgiveness | TA | all three present; all three structural |
| `players` | 5 | C registry | character count equals 5 |
| `setting` | A provincial key boarding high school in southern China, during the seven days before the annual sports meet. The 1998 cinder track — the last unsurfaced track in the district — will be torn up the morning after the meet and replaced with a parking lot. The rooftop observatory, run for eleven years by a six-member astronomy club, will close in the same round of works. Both dates are printed on the same notice, and nobody currently in the building was asked whether they agreed. | F-08, EV locations | every location fits the setting |
| `genre` | campus mystery with an emotional core; fair-play reconstruction | F-01, card tone | no genre contradiction |
| `tone` | Restrained and elegiac. The last week of a school year — dusty, over-lit, full of announcements nobody listens to. No gore, no comic relief, no shouting matches; accusations should land quietly. | card_text, host narration | no comic or gore mismatch |
| `difficulty` | medium | clue count, cross-check depth | solvable at the stated level |
| `supernatural` | false | F-06 | method matches the flag |
| `playtime_minutes` | 150 | ST durations | 30 + 40 + 40 + 40 = 150 |
| `forbidden_elements` | graphic violence or detailed description of physical injury; supernatural, paranormal or science-fictional explanations; suicide, self-harm or terminal illness as a plot device; romantic relationships between staff and students; coincidence as the resolution of the central question | all documents | one absent check per item in the Stage 7 Input Constraint Map |
| `special_requirements` | Each of the three theme items must carry a structural role rather than a decorative one; at least two of them should be load-bearing in the central mechanism, the clue system or the final solution. The game should end on what the players choose to make public rather than only on identifying a culprit, and every player character must have a personal objective that can succeed or fail independently of the others. | TA; ST-04; END triggers; OBJ-01 to OBJ-10 | clause-by-clause check in the Stage 7 Input Constraint Map |

## §16 Facts digest

```
TRUTH: F-01 On Tuesday night, 21:35, advisor C3 removed the club's founding star chart from the rooftop observatory and hid it in the long-jump pit, to stop its false 1987 date from being verified.
PARTY: F-02 C3 (person); TARGET: F-04 the founding star chart and its 1987 first-light record.
MOTIVE: F-05 C3 hid the chart so its false 1987 date would not be verified before the observatory closed and the founding grant was questioned.
METHOD: F-06 The chart was rolled into a mailing tube, pushed into the cinder at the far end of the long-jump pit at 21:42, and covered with raked cinder.
TIME/PLACE: F-07 Tuesday 16 June 1998, 21:35 / F-08 Rooftop observatory, Science Building.
TIMELINE: EV-01 12 Mar 1987 overcast night; EV-02 14 Mar 1987 chart to sponsor; EV-03 15 Jun C1 reads logbook, C3 asks wait; EV-04 16 Jun 21:35 C2 on track, light out; EV-05 21:36 C3 removes chart; EV-06 21:38 bicycle with tube; EV-07 21:42 tube in pit; EV-08 17 Jun 06:10 C5 finds tube; EV-09 07:40 C1/C4 find empty frame; EV-10 ST-02 tube recovered; EV-11 ST-03 logbook read; EV-12 ST-03 letter read.
KNOWLEDGE: C1 knows F-04, F-08, F-09; infers F-01/02/03/07 with CL-09, F-05 with CL-12, F-06 with CL-05. C2 knows F-07, F-08, F-10, L-01; infers F-01/02/03 with CL-09, F-05 with CL-12, F-06 with CL-05. C3 knows F-01 to F-09 except F-10 (I:CL-14), L-02 and L-03. C4 knows F-04, F-07, F-08; infers F-01/02/03 with CL-10, F-05 with CL-12, F-06 with CL-05, F-09 with CL-03. C5 knows F-06, F-07, F-08, F-09, F-10; infers F-01/02/03 with CL-11, F-05 with CL-12.
CLUES: CL-01 corner (ST-01, public, F-04/F-09/F-01); CL-02 frame (ST-01, public, F-04/F-08); CL-03 logbook (ST-01, public, F-09/F-01); CL-04 almanac (ST-01, public, F-09/F-01); CL-05 tube (ST-02, public, F-06/F-01); CL-06 chart (ST-02, public, F-09/F-01/F-06); CL-07 C5 account (ST-02, C5, F-06); CL-08 C2 sighting (ST-02, C2, F-07); CL-09 C4 account (ST-03, C4, F-07/F-02/F-03); CL-10 key (ST-03, public, F-02/F-03/F-06); CL-11 shoes (ST-03, public, F-02/F-03/F-06); CL-12 letter (ST-03, public, F-05/F-09/F-01); CL-13 C1 account (ST-04, C1, F-05/F-02); CL-14 stopwatch slip (ST-04, trade, F-07/F-10).
LIES: L-01 C2 claims dormitory 21:00-22:00, exposed by CL-08 and CL-14; L-02 C3 claims physics office 21:00-22:00, exposed by CL-09, CL-10, CL-11; L-03 C3 claims archive, exposed by CL-05, CL-06, CL-09.
ENDINGS: END-01 if P_CHART yes and P_NAMES yes; END-02 if P_CHART yes and P_NAMES no; END-03 if P_CHART no (fallback). Winners: END-01 C1, C2; END-02 C1, C4; END-03 C3, C5.
```

Digest word count: 400 words. Under the 400-word ceiling.

## §17 Pre-prose validation gates (V1–V16)

| gate | condition | result | evidence |
|---|---|---|---|
| V1 | exactly one `F-01`; no second truth anywhere in the table | PASS | Only F-01 states the central truth. F-02 to F-10 are its components and supporting facts. L-01 to L-03 are registered false claims, not a second truth. |
| V2 | `F-01` is entailed by `F-02…F-08` | PASS | F-02 C3, F-03 person, F-04 the chart, F-05 motive, F-06 tube in pit, F-07 21:35, F-08 observatory. Together they entail F-01. |
| V3 | backstory events form a strict total order | PASS | EV-01 12 Mar 1987 20:00; EV-02 14 Mar 1987 16:00; EV-03 15 Jun 1998 16:30; EV-04 21:35; EV-05 21:36; EV-06 21:38; EV-07 21:42; EV-08 17 Jun 06:10; EV-09 07:40. Strictly increasing. |
| V4 | every participant can physically be at every event location in time | PASS | C3 moves from observatory 21:36 to stair door 21:38 to pit 21:42; C4 observes from the newspaper office; C5 observes from the equipment shed and is at the pit at 06:10; C2 is on the track and returns by 21:50. |
| V5 | every character has at least one event, one secret and one primary objective; relationship edges complete | PASS | C1 EV-03/EV-09, SEC-01, OBJ-01; C2 EV-04, SEC-02/03, OBJ-03; C3 EV-01/02/03/05/06/07, SEC-04/05/09, OBJ-05; C4 EV-06/EV-09, SEC-06, OBJ-07; C5 EV-01/04/06/08, SEC-07/08, OBJ-09. REL has 20 rows for 5 characters. |
| V6 | every secret names what it protects | PASS | SEC-01 F-09; SEC-02 L-01; SEC-03 L-01; SEC-04 F-09; SEC-05 L-02; SEC-06 F-01; SEC-07 F-06; SEC-08 F-09; SEC-09 L-03. |
| V7 | every deliberate falsehood resolves to an L row with an obtainable exposure path | PASS | L-01 exposed by CL-08 and CL-14; L-02 by CL-09, CL-10 and CL-11; L-03 by CL-05, CL-06 and CL-09. All are released by ST-03 at the latest. |
| V8 | every objective has a recorded-evidence test, a valid checkpoint and a result in every allowed terminal state | PASS | OBJ-01 to OBJ-10 are judged at ST-04 by DM-recorded public-statement, lane-sheet or chart-location observations. Every ending settles from the same ST-04 record. |
| V9 | 3 to 5 stages, durations within playtime | PASS | ST-01 to ST-04; 30 + 40 + 40 + 40 = 150. |
| V10 | every clue supports a fact or objective; `observable_layer` is interpretation-free | PASS | CL-01 to CL-14 each list at least one F id. Each observable_layer states only seen, heard, read or touched details. |
| V11 | every essential clue has a fallback and two access paths | PASS | All 14 clues are essential and each has a fallback_clue_id. Routes pair public search or scene with a private testimony, a second object or a second record: for example CL-01 public frame and CL-06 tube; CL-09 C4 and CL-08 C2; CL-14 trade and CL-09 C4. |
| V12 | each clue opens in exactly one stage and each stage opens at least one clue | PASS | ST-01 opens CL-01 to CL-04; ST-02 opens CL-05 to CL-08; ST-03 opens CL-09 to CL-12; ST-04 opens CL-13 and CL-14. |
| V13 | opening K/U/I cells and later transitions meet §13 source, timing and audience rules | PASS | K cells cite observed EV rows or public knowledge; U cells give a reason; I cells name the required CL and a chain using obtainable evidence. Opening known lists use no locked clue as a K:CL source. |
| V14 | 2 to 4 reachable endings share F-01 to F-08; observable triggers, unique priority and fallback select one ending; settlement and winners follow §9 and §12 | PASS | END-01 priority 1, END-02 priority 2, END-03 priority 3 unconditional. Triggers use the recorded ST-04 public statement. Winners follow the primary-objective policy: END-01 C1/C2, END-02 C1/C4, END-03 C3/C5. |
| V15 | at least two theme anchors are structural and cite real fields | PASS | All three TA rows are structural and cite CL.trigger_condition, F-09 and END.trigger_conditions. |
| V16 | every input field and every forbidden element is mapped and checked | PASS | IN has ten rows. The Stage 7 Input Constraint Map gives one absent check per forbidden item and one check per special-requirement clause. |

Gate result: V1–V16 PASS. CFT frozen on 18 December 2026 before any game prose.

### Change log

| date | id | change | reason | documents regenerated |
|---|---|---|---|---|
| 18 December 2026 | initial | CFT v1.0 frozen | Stage 1 construction | none yet |

---

## Stage 2 — Generation planning and fact allocation

### 2.1 Document allocation

| document | audience | CFT rows used | opening public layer | holder-only layer | later layer |
|---|---|---|---|---|---|
| Host guide | DM only | F-01 to F-10; EV-01 to EV-12; C1 to C5; REL; SEC-01 to SEC-09; L-01 to L-03; OBJ-01 to OBJ-10; CL-01 to CL-14; ST-01 to ST-04; END-01 to END-03; K matrix; TA; IN | cover, §1, §2, §3, §4, §5, §6, §7, §8 | full truth, all secrets, lies, triggers and settlement | release, event and disclosure notes in §3, §4, §5 and §7 |
| Booklet C1 | seat 1 player | C1; REL C1 to C2/C3/C4/C5; SEC-01; OBJ-01/02; K column C1; CL-03, CL-04 opening material; EV-03, EV-09 | public identity, public relations, public F-08 | F-04, F-09, SEC-01, private F-04/F-09 rows | CL-09, CL-12, CL-05 and other receipts recorded by the DM |
| Booklet C2 | seat 2 player | C2; REL C2 to C1/C3/C4/C5; SEC-02/03; OBJ-03/04; K column C2; L-01 alibi; EV-04 | public identity, public relations, public F-08 | F-07, F-10, L-01, SEC-02/03 | CL-08, CL-14 and receipts |
| Booklet C3 | seat 3 player | C3; REL C3 to C1/C2/C4/C5; SEC-04/05/09; OBJ-05/06; K column C3; L-02 alibi; L-03; EV-01/02/03/05/06/07 | public identity, public relations | F-01 to F-09, L-02, L-03, SEC-04/05/09 | CL-14 inference and receipts |
| Booklet C4 | seat 4 player | C4; REL C4 to C1/C2/C3/C5; SEC-06; OBJ-07/08; K column C4; EV-04, EV-06, EV-09 | public identity, public relations | F-04, F-07, F-08, SEC-06 | CL-10, CL-12, CL-05, CL-03 and receipts |
| Booklet C5 | seat 5 player | C5; REL C5 to C1/C2/C3/C4; SEC-07/08; OBJ-09/10; K column C5; EV-01, EV-04, EV-06, EV-08 | public identity, public relations, public F-08 | F-06, F-07, F-09, F-10, SEC-07/08 | CL-11, CL-12 and receipts |
| Clue cards CL-01 to CL-14 | eligible recipient per CL | CL identity, release, function, reliability, red-herring and verification rows; supporting ST, EV, L and F/OBJ rows | card_text only | none | DM metadata stays in host §4 and the system register |
| Final solution | DM only | F-01 to F-10; EV-01 to EV-12; L-01 to L-03; CL-01 to CL-14; ST-01 to ST-04; END-01 to END-03; OBJ-01 to OBJ-10; TA | none | full proof and evidence routes | none |

### 2.2 Clue evidence allocation

| clue_id | stage | acquisition route | supporting EV | supporting L or SEC | supports F or OBJ | fallback |
|---|---|---|---|---|---|---|
| CL-01 | ST-01 | public frame inspection; backing board | EV-05, EV-09 | L-03 context | F-04, F-09, F-01 | CL-06 |
| CL-02 | ST-01 | public scene inspection | EV-05, EV-09 | — | F-04, F-08 | CL-01 |
| CL-03 | ST-01 | C1 reads logbook aloud | EV-01, EV-02, EV-03 | L-03 contradiction | F-09, F-01 | CL-12 |
| CL-04 | ST-01 | C1 turns to almanac page | EV-02 | L-03 contradiction | F-09, F-01 | CL-12 |
| CL-05 | ST-02 | public pit search; EV-10 | EV-07, EV-08, EV-10 | L-03 exposure; SEC-07 | F-06, F-01 | CL-07 |
| CL-06 | ST-02 | open tube; EV-10 | EV-05, EV-07, EV-10 | L-03 exposure | F-09, F-01, F-06 | CL-01 |
| CL-07 | ST-02 | ask C5 | EV-08 | SEC-07 | F-06 | CL-05 |
| CL-08 | ST-02 | ask C2 | EV-04 | L-01 exposure; SEC-02 | F-07 | CL-09 |
| CL-09 | ST-03 | ask C4 | EV-04, EV-06 | L-02 and L-03 exposure; SEC-06 | F-07, F-02, F-03 | CL-08 |
| CL-10 | ST-03 | search C3 desk | EV-05 | L-02 exposure; SEC-05 | F-02, F-03, F-06 | CL-11 |
| CL-11 | ST-03 | observe shoes | EV-07 | L-02 exposure; SEC-05 | F-02, F-03, F-06 | CL-10 |
| CL-12 | ST-03 | search C3 lower drawer | EV-01, EV-02 | SEC-04/05 | F-05, F-09, F-01 | CL-13 |
| CL-13 | ST-04 | ask C1 | EV-03 | SEC-01 | F-05, F-02 | CL-12 |
| CL-14 | ST-04 | trade with C2 | EV-04 | L-01 exposure; SEC-02/03 | F-07, F-10 | CL-09 |

### 2.3 Host release, transition and settlement map

| host section | records mapped | transition or settlement role |
|---|---|---|
| §2 starting situation | EV-01 to EV-09 as background; public notice; C1 to C5 initial positions | establishes the opening snapshot before ST-01 |
| §3 stages | ST-01 to ST-04; opens_clues; opens_events EV-10 to EV-12 | paces the release; ST-04 records the public statement |
| §4 clue release schedule | CL-01 to CL-14 with trigger_condition and delivery_form | turns eligible clues into actual receipts; DM records receipt per character |
| §5 events | EV-01 to EV-12 | separates backstory from in-game triggers; EV-10 to EV-12 are public disclosures |
| §6 adjudication | L-01 to L-03; SEC-01 to SEC-09 | DM answers only within released clues; records alliances and accusations |
| §7 endings | END-01 to END-03; OBJ-01 to OBJ-10 | DM selects ending by priority, settles every objective at ST-04, announces fixed winners |
| §8 fairness | F-01 to F-10; CL-01 to CL-14 | no new facts, no early release, no sympathetic ruling |

### 2.4 Solution evidence outline

| deduction | conclusion | clue IDs | acquisition route | fallback |
|---|---|---|---|---|
| D1 | The founding chart was removed from the observatory frame. | CL-01, CL-02 | opening frame inspection; backing board | CL-06 |
| D2 | The chart was hidden in a mailing tube in the long-jump pit. | CL-05, CL-06, CL-07 | ST-02 pit search and EV-10; C5 account | CL-07 |
| D3 | The removal occurred at 21:35 on Tuesday 16 June 1998. | CL-08, CL-09, CL-14 | ask C2; ask C4; trade for stopwatch slip | CL-09 |
| D4 | C3 removed the chart. | CL-09, CL-10, CL-11, CL-13, CL-12 | C4 account; desk search; shoes; C1 account; letter | CL-11 or CL-13 |
| D5 | The 1987 chart is false and was drawn from an atlas. | CL-03, CL-04, CL-12 | logbook; almanac; letter | CL-12 |
| D6 | C3's motive was to stop the false date being verified before closure. | CL-12, CL-13 | letter; C1 account | CL-13 |
| D7 | C2's alibi is false; she was on the track, not in the dormitory. | CL-14, CL-08 | trade with C2; C2's own sighting | CL-08 |
| D8 | C3's alibi and archive claim are false. | CL-09, CL-10, CL-11, CL-05, CL-06 | C4; desk; shoes; pit; chart | CL-10 or CL-06 |
| D9 | The ending and winners follow from the ST-04 public statement. | OBJ-01 to OBJ-10; END-01 to END-03 | DM records publication slips and applies majority rule | END-03 fallback |

---

# Character Booklets — Player-Facing

## Character Booklet — C1 (Seat 1)

### 0. Identity
- `character_id`: C1
- `player_seat`: 1
- `public_title`: Club President
- `one_line_role`: holds the observatory key and the club logbook

### 1. Public identity
Su Wan, third-year student and president of the astronomy club. I keep the observatory key and the club logbook, and I am compiling the observatory's farewell booklet with the newspaper editor.

### 2. Background
On Monday afternoon I opened the club logbook in the observatory and found the entry for 12 March 1987: cloud cover 10/10, dome not opened, no observation. The framed chart is dated that same night. C3 asked me to wait until after the sports meet. On Wednesday morning I opened the observatory, found the frame empty, and lifted the backing board; a torn paper corner lay beneath it. I called C4.

### 3. Relationships
| target_id | public_relation | true_relation | knows_true_nature | tension |
|---|---|---|---|---|
| C2 | classmates and co-planners of the farewell exhibition | C1 needs C2's account of Tuesday night for the booklet; C2 has not yet agreed to give it. | yes | the unwritten track column for the booklet |
| C3 | student club president and faculty advisor | [withheld until CL-09] | no | [withheld until CL-09] |
| C4 | club president and student newspaper editor | C1 and C4 are preparing the observatory's farewell booklet together, with different aims. | yes | whether the booklet will print the chart's 1987 date |
| C5 | club president and the groundskeeper who opens the roof for her | [withheld until ST-03] | no | [withheld until ST-03] |

### 4. Private information
| fact_id | content | others_know | disclosure_value |
|---|---|---|---|
| F-04 | On Wednesday morning the frame on the observatory's north wall was empty. I lifted the backing board and found a torn paper corner beneath it. | C3, C4 | favourable |
| F-09 | The club logbook for 12 March 1987 reads: cloud cover 10/10, dome not opened, no observation. The framed chart is dated that same night. | C3, C5 | favourable |

### 5. Secrets
| secret_id | content | secret_type | kept_from | exposure_consequence | revealed_at | protects |
|---|---|---|---|---|---|---|
| SEC-01 | I read the 1987 logbook on Monday and agreed to C3's request to wait until after the meet before saying anything about the chart's date. | actively_hidden | C2, C4 | My silence becomes public and my objective to publish the chart finding fails. | ST-03 | F-09 |

### 6. Objectives
| objective_id | text | priority | success_criteria | judged_at | conflicts_with |
|---|---|---|---|---|---|
| OBJ-01 | I want the 1987 chart finding made public. | primary | At the end of ST-04, the DM records whether the public statement contains the finding that the founding chart dated 12 March 1987 was drawn from an atlas. If the statement is not recorded or omits the finding, the objective is unmet. | ST-04 | OBJ-05 |
| OBJ-02 | I want the petition against the demolition included in the public statement. | secondary | At the end of ST-04, the DM records whether the public statement includes the petition's demand that the track and observatory works be halted. If the statement is not recorded or omits the petition, the objective is unmet. | ST-04 | — |

### 7. Knowledge boundary

#### 7.1 `known[]`
| fact_id | how_learned | certainty |
|---|---|---|
| F-04 | K:EV-09 | confirmed |
| F-08 | K:EV-09 | confirmed |
| F-09 | K:EV-03 | confirmed |

#### 7.2 `unknown[]`
| fact_id | why_unknown |
|---|---|
| F-10 | U:absent |
| L-01 | U:not_told |
| L-02 | U:not_told |
| L-03 | U:not_told |

#### 7.3 `knowable_by_inference[]`
| fact_id | inference_chain | needs_evidence |
|---|---|---|
| F-01 | C3 asked me on Monday to wait until after the meet; the chart is gone on Wednesday; if C4 saw C3's bicycle at the stair door at 21:38, C3 removed it. | I:CL-09 |
| F-02 | C3 asked me on Monday to wait until after the meet; the chart is gone on Wednesday; if C4 saw C3's bicycle at the stair door at 21:38, C3 is responsible. | I:CL-09 |
| F-03 | The same chain identifies a person, C3, as responsible. | I:CL-09 |
| F-05 | C3 asked me to wait and the logbook shows the 1987 night was overcast; if I find his letter, I can see why he hid the chart. | I:CL-12 |
| F-06 | The chart is gone and the long-jump pit is freshly raked; if I find the tube, I can see how it was hidden. | I:CL-05 |
| F-07 | C4's window looks onto the observatory stair; if she saw the light go out, I can fix the time. | I:CL-09 |

### 8. Must conceal
| fact_id | from_whom | if_exposed |
|---|---|---|
| F-09 | C2, C4 | My silence becomes public and my objective to publish the chart finding fails. |

### 9. Reasons to interact
| target_id | reason | urgency |
|---|---|---|
| C2 | C2 is the track captain and has not delivered the booklet's track column; she may know who was on the track on Tuesday. | opening |
| C3 | C3 asked me on Monday to wait until after the meet; I need to know what he is protecting. | opening |
| C4 | C4 is co-editing the farewell booklet and wants to photograph the chart. | opening |
| C5 | C5 opens the roof and rakes the track; he may have seen who came up the stairs. | midgame |

### 11. Opening line
The frame is empty and the logbook says the sky was cloudy. I need to know who took the chart before the observatory closes.

---

## Character Booklet — C2 (Seat 2)

### 0. Identity
- `character_id`: C2
- `player_seat`: 2
- `public_title`: Track Captain
- `one_line_role`: holds the lane sheet and the equipment-room stopwatch

### 1. Public identity
Luo Ping, third-year student and captain of the track team. I hold the lane assignment sheet for the final sports meet and train on the last cinder track in the district.

### 2. Background
On Tuesday night I ran four starts from the 200m mark on the cinder track, against the coach's ban. At 21:35 the observatory light went out and a figure in a dark raincoat crossed the stair landing. I did not see the face. I went back to the dormitory by 21:50.

### 3. Relationships
| target_id | public_relation | true_relation | knows_true_nature | tension |
|---|---|---|---|---|
| C1 | track captain and astronomy club president | C2 wants C1 to keep her night practice out of the booklet; C1 has not heard about it. | yes | the track page of the farewell booklet |
| C3 | student and physics teacher | [withheld until CL-09] | no | [withheld until CL-09] |
| C4 | track captain and newspaper editor | C4 has asked C2 for an interview about the track's last season. | yes | the unanswered interview request |
| C5 | track captain and track groundskeeper | [withheld until ST-02] | no | [withheld until ST-02] |

### 4. Private information
| fact_id | content | others_know | disclosure_value |
|---|---|---|---|
| F-07 | At 21:35 on Tuesday the observatory light went out and a figure in a dark raincoat crossed the stair landing. I was on the track and could not see the face. | C3, C4, C5 | harmful |
| F-10 | I ran four starts from the 200m mark between 21:20 and 21:45 on Tuesday, against the coach's ban. | C5 | harmful |
| L-01 | I plan to say I was in the dormitory from 21:00 to 22:00. | no one | harmful |

### 5. Secrets
| secret_id | content | secret_type | kept_from | exposure_consequence | revealed_at | protects |
|---|---|---|---|---|---|---|
| SEC-02 | I trained on the track on Tuesday night against the coach's ban and intend to say I was in the dormitory. | actively_hidden | public | My relay entry is removed and my secondary objective fails. | ST-02 | L-01 |
| SEC-03 | I borrowed the equipment-room stopwatch without signing it out and kept the timing slip. | actively_hidden | C5 | C5 reports the missing stopwatch and the team is penalized. | ST-04 | L-01 |

### 6. Objectives
| objective_id | text | priority | success_criteria | judged_at | conflicts_with |
|---|---|---|---|---|---|
| OBJ-03 | I want the chart finding published with C3's name. | primary | At the end of ST-04, the DM records whether the public statement contains both the finding that the founding chart was drawn from an atlas and C3's name as responsible. If the statement is not recorded or omits either, the objective is unmet. | ST-04 | OBJ-06 |
| OBJ-04 | I want to keep my place on the 4x100 relay. | secondary | At the end of ST-04, the DM records whether the lane sheet still lists C2 on the 4x100 relay. If the lane sheet is not checked or C2 has been removed, the objective is unmet. | ST-04 | — |

### 7. Knowledge boundary

#### 7.1 `known[]`
| fact_id | how_learned | certainty |
|---|---|---|
| F-07 | K:EV-04 | confirmed |
| F-08 | K:public | confirmed |
| F-10 | K:EV-04 | confirmed |
| L-01 | K:L-01 | confirmed |

#### 7.2 `unknown[]`
| fact_id | why_unknown |
|---|---|
| F-04 | U:not_told |
| F-09 | U:not_told |
| L-02 | U:not_told |
| L-03 | U:not_told |

#### 7.3 `knowable_by_inference[]`
| fact_id | inference_chain | needs_evidence |
|---|---|---|
| F-01 | I saw the observatory light go out at 21:35 and a raincoated figure on the landing; if C4 saw whose bicycle was at the stair door, I can name the figure. | I:CL-09 |
| F-02 | I saw the observatory light go out at 21:35 and a raincoated figure on the landing; if C4 saw whose bicycle was at the stair door, I can name C3. | I:CL-09 |
| F-03 | The same chain identifies a person, C3, as responsible. | I:CL-09 |
| F-05 | C3 asked C1 to wait; if I see his letter, I can see why the chart mattered. | I:CL-12 |
| F-06 | A tube could be hidden in the pit; if I find it, I can see how the chart left the observatory. | I:CL-05 |

### 8. Must conceal
| fact_id | from_whom | if_exposed |
|---|---|---|
| F-10 | public | My relay entry is removed and my secondary objective fails. |

### 9. Reasons to interact
| target_id | reason | urgency |
|---|---|---|
| C1 | C1 holds the club logbook and is editing the booklet that may mention my night practice. | opening |
| C3 | C3 signed my relay entry and can keep me on the lane sheet. | opening |
| C4 | C4 has been asking me for an interview about the track's last season. | midgame |
| C5 | C5 keeps the equipment-room stopwatch log and rakes the track. | opening |

### 10. Alibi
- `claimed_time`: Tuesday 16 June 1998, 21:00–22:00
- `claimed_location`: Girls' dormitory, Room 304
- `claimed_with`: no one; I say I was alone
- `is_true`: false
- `if_false_reason`: L-01

### 11. Opening line
The track is the last cinder track in the district, and I have one more race on it. Before I run, I need to know what happened on the stairs on Tuesday night.

---

## Character Booklet — C3 (Seat 3)

### 0. Identity
- `character_id`: C3
- `player_seat`: 3
- `public_title`: Physics Teacher
- `one_line_role`: is the club's faculty advisor and the chart's custodian

### 1. Public identity
Shen Yuzhen, physics teacher and faculty advisor to the astronomy club since its founding eleven years ago. I keep the observatory's chart frame and sign the club's paperwork.

### 2. Background
I was one of the six founding members of the astronomy club in 1987. On 12 March 1987 the sky was overcast and we did not open the dome. Two days later I handed the faculty sponsor a hand-drawn star chart dated 12 March 1987; he signed it. On Monday C1 showed me the logbook entry and asked about the date; I asked her to wait until after the meet.

### 3. Relationships
| target_id | public_relation | true_relation | knows_true_nature | tension |
|---|---|---|---|---|
| C1 | faculty advisor and club president | C3 knows C1 read the 1987 logbook and asked her to wait until after the meet. | yes | the logbook page C1 has already read |
| C2 | physics teacher and track captain | [withheld until CL-14] | no | [withheld until CL-14] |
| C4 | physics teacher and student newspaper editor | [withheld until CL-09] | no | [withheld until CL-09] |
| C5 | physics teacher and observatory groundskeeper | [withheld until ST-03] | no | [withheld until ST-03] |

### 4. Private information
| fact_id | content | others_know | disclosure_value |
|---|---|---|---|
| F-01 | On Tuesday night I took the founding chart from the observatory frame and hid it. | no one | harmful |
| F-05 | I hid the chart because its 1987 date is false and the farewell booklet must not print it as a record. | no one | harmful |

### 5. Secrets
| secret_id | content | secret_type | kept_from | exposure_consequence | revealed_at | protects |
|---|---|---|---|---|---|---|
| SEC-04 | I drew the founding star chart from an atlas in 1987 and dated it to the overcast first night. | actively_hidden | public | The club's founding record is declared false and the observatory's memorial plaque is withdrawn. | ST-03 | F-09 |
| SEC-05 | I removed the chart on Tuesday night and hid it in the long-jump pit; I say I was marking papers in the physics office. | actively_hidden | public | I am named as responsible and my primary objective fails. | ST-04 | L-02 |
| SEC-09 | I tell the others the founding chart was sent to the district archive for safekeeping. | actively_hidden | public | The chart is found in the long-jump pit and the claim is exposed as false. | ST-02 | L-03 |

### 6. Objectives
| objective_id | text | priority | success_criteria | judged_at | conflicts_with |
|---|---|---|---|---|---|
| OBJ-05 | I want the 1987 chart finding kept out of the public statement. | primary | At the end of ST-04, the DM records whether the public statement omits the finding that the founding chart was drawn from an atlas. If the statement is not recorded, the objective is unmet. | ST-04 | OBJ-01 |
| OBJ-06 | I want my name kept out of the public statement. | secondary | At the end of ST-04, the DM records that the public statement has been read and does not contain C3's name as responsible. If no statement is recorded or C3 is named, the objective is unmet. | ST-04 | OBJ-03 |

### 7. Knowledge boundary

#### 7.1 `known[]`
| fact_id | how_learned | certainty |
|---|---|---|
| F-01 | K:EV-05 | confirmed |
| F-02 | K:EV-05 | confirmed |
| F-03 | K:EV-05 | confirmed |
| F-04 | K:EV-05 | confirmed |
| F-05 | K:EV-05 | confirmed |
| F-06 | K:EV-07 | confirmed |
| F-07 | K:EV-05 | confirmed |
| F-08 | K:EV-05 | confirmed |
| F-09 | K:EV-01 | confirmed |
| L-02 | K:L-02 | confirmed |
| L-03 | K:L-03 | confirmed |

#### 7.2 `unknown[]`
| fact_id | why_unknown |
|---|---|
| L-01 | U:not_told |

#### 7.3 `knowable_by_inference[]`
| fact_id | inference_chain | needs_evidence |
|---|---|---|
| F-10 | I was inside the observatory at 21:35; if C2 produces the equipment-room stopwatch slip, it will show whether she was on the track. | I:CL-14 |

### 8. Must conceal
| fact_id | from_whom | if_exposed |
|---|---|---|
| F-01 | public | I am named as responsible and my primary objective fails. |
| F-02 | public | The school identifies me as the responsible party and my primary objective fails. |
| F-05 | public | The founders learn why I hid the chart and the club's record is questioned. |
| F-06 | public | The hiding place is known and the chart is recovered. |

### 9. Reasons to interact
| target_id | reason | urgency |
|---|---|---|
| C1 | C1 has read the 1987 logbook and holds the observatory key. | opening |
| C2 | C2 is the track captain; her relay entry needs my signature. | midgame |
| C4 | C4 wants to photograph the founding chart for the newspaper. | opening |
| C5 | C5 holds the roof-door key and rakes the long-jump pit. | midgame |

### 10. Alibi
- `claimed_time`: Tuesday 16 June 1998, 21:00–22:00
- `claimed_location`: Physics office, Science Building
- `claimed_with`: no one; I say I was marking papers
- `is_true`: false
- `if_false_reason`: L-02

### 11. Opening line
I have signed the club's paperwork for eleven years. Before the observatory closes, I want the logbook and the chart accounted for.

---

## Character Booklet — C4 (Seat 4)

### 0. Identity
- `character_id`: C4
- `player_seat`: 4
- `public_title`: Newspaper Editor
- `one_line_role`: holds the petition clipboard and the newspaper's draft

### 1. Public identity
He Xiaoman, second-year student and editor of the school newspaper. I am collecting signatures against the demolition notice and writing the observatory's farewell issue.

### 2. Background
On Wednesday morning C1 called me to the observatory. I found her holding a torn paper corner under the empty frame's backing board, and I wrote down what she showed me. On Tuesday night, from the newspaper office window, I saw the observatory light go out at 21:35 and C3's black bicycle at the stair door at 21:38, a long tube in its basket. I have not told C1 about the bicycle yet.

### 3. Relationships
| target_id | public_relation | true_relation | knows_true_nature | tension |
|---|---|---|---|---|
| C1 | newspaper editor and club president | C4 wants C1 to release the chart for a photograph; C1 keeps delaying. | yes | the photograph of the founding chart |
| C2 | newspaper editor and track captain | C4 has asked C2 for an interview about the track's last season. | yes | C2's unanswered interview request |
| C3 | student newspaper editor and physics teacher | C4 saw C3's bicycle at the observatory stair door on Tuesday night and has not told him. | yes | the photograph request she made to him on Monday |
| C5 | newspaper editor and groundskeeper | [withheld until CL-05] | no | [withheld until CL-05] |

### 4. Private information
| fact_id | content | others_know | disclosure_value |
|---|---|---|---|
| F-07 | At 21:35 the observatory light went out. At 21:38 C3's black bicycle stood at the stair door with a long tube in its basket. | C2, C3, C5 | favourable |
| F-04 | C1 showed me the empty frame and the torn paper corner on Wednesday morning. | C1, C3 | favourable |

### 5. Secrets
| secret_id | content | secret_type | kept_from | exposure_consequence | revealed_at | protects |
|---|---|---|---|---|---|---|
| SEC-06 | I saw C3's bicycle at the observatory stair door on Tuesday night and withheld it from C1 on Wednesday morning. | actively_hidden | C1 | C1 accuses me of protecting C3 and my primary objective fails. | ST-03 | F-01 |

### 6. Objectives
| objective_id | text | priority | success_criteria | judged_at | conflicts_with |
|---|---|---|---|---|---|
| OBJ-07 | I want the chart finding published without naming C3. | primary | At the end of ST-04, the DM records whether the public statement contains the finding that the founding chart was drawn from an atlas and does not contain C3's name as responsible. If the statement is not recorded or either condition fails, the objective is unmet. | ST-04 | OBJ-03 |
| OBJ-08 | I want the petition included in the public statement. | secondary | At the end of ST-04, the DM records whether the public statement includes the petition's demand that the track and observatory works be halted. If the statement is not recorded or omits the petition, the objective is unmet. | ST-04 | — |

### 7. Knowledge boundary

#### 7.1 `known[]`
| fact_id | how_learned | certainty |
|---|---|---|
| F-04 | K:EV-09 | confirmed |
| F-07 | K:EV-04 | confirmed |
| F-08 | K:EV-09 | confirmed |

#### 7.2 `unknown[]`
| fact_id | why_unknown |
|---|---|
| F-10 | U:absent |
| L-01 | U:not_told |
| L-02 | U:not_told |
| L-03 | U:not_told |

#### 7.3 `knowable_by_inference[]`
| fact_id | inference_chain | needs_evidence |
|---|---|---|
| F-01 | I saw C3's bicycle with a long tube at the stair door at 21:38; if I find the frame key with cinder on it, I can confirm he took the chart. | I:CL-10 |
| F-02 | I saw C3's bicycle with a long tube at the stair door at 21:38; if I find the frame key with cinder on it, I can confirm C3. | I:CL-10 |
| F-03 | The same chain identifies a person, C3, as responsible. | I:CL-10 |
| F-05 | C3 asked C1 to wait; if I find his letter, I can see his reason. | I:CL-12 |
| F-06 | The tube was on his bicycle; if I find the tube in the pit, I can see where he put it. | I:CL-05 |
| F-09 | C1 has the logbook; if she shows me the 1987 entry, I can compare it with the chart. | I:CL-03 |

### 8. Must conceal
| fact_id | from_whom | if_exposed |
|---|---|---|
| F-01 | C1 | C1 learns I withheld the bicycle sighting and my primary objective fails. |

### 9. Reasons to interact
| target_id | reason | urgency |
|---|---|---|
| C1 | C1 holds the observatory key and the club logbook. | opening |
| C2 | C2 is the track captain and can say who was on the track on Tuesday night. | opening |
| C3 | C3 is the advisor and has been avoiding my request to photograph the chart. | opening |
| C5 | C5 rakes the long-jump pit every morning and keeps the equipment shed. | midgame |

### 11. Opening line
I have 212 signatures and a newspaper to print. The chart is missing, and I want the story before the works start.

---

## Character Booklet — C5 (Seat 5)

### 0. Identity
- `character_id`: C5
- `player_seat`: 5
- `public_title`: Track Groundskeeper
- `one_line_role`: knows every layer of the cinder track

### 1. Public identity
Gu Shun, groundskeeper at the school for nineteen years. I rake the cinder track, keep the long-jump pit, and hold the equipment shed key.

### 2. Background
On the night of 12 March 1987 I unlocked the observatory stair door for six founding students; the sky was overcast and they did not open the dome. On Tuesday night at 21:35 I saw the observatory light go out and a raincoated figure on the landing; I also saw C2 running starts on the track at 21:25. On Wednesday at 06:10 I raked the far end of the long-jump pit, uncovered the end of a mailing tube, looked toward the Science Building, and raked cinder back over it.

### 3. Relationships
| target_id | public_relation | true_relation | knows_true_nature | tension |
|---|---|---|---|---|
| C1 | groundskeeper and club president | C5 has opened the roof for C1 for three years and knows she read the 1987 logbook. | yes | the roof-door key |
| C2 | groundskeeper and track captain | C5 saw C2 running on the track at 21:25 and has not reported it. | yes | the equipment-room stopwatch |
| C3 | groundskeeper and physics teacher | C5 was groundskeeper on the 1987 founding night and knows the chart is false; he has not told C3. | yes | the 1987 founding night |
| C4 | groundskeeper and newspaper editor | C5 has not told C4 about the tube he found at dawn. | yes | the petition signatures at the track gate |

### 4. Private information
| fact_id | content | others_know | disclosure_value |
|---|---|---|---|
| F-06 | At 06:10 I raked the far end of the long-jump pit, uncovered the end of a mailing tube, and raked cinder back over it. | C3 | harmful |
| F-09 | On 12 March 1987 I unlocked the observatory stair door for six founding students; the sky was overcast and the dome was not opened. | C1, C3 | harmful |
| F-07 | At 21:35 the observatory light went out and a raincoated figure crossed the landing; at 21:38 C3's bicycle with a tube stood at the stair door. | C2, C3, C4 | harmful |

### 5. Secrets
| secret_id | content | secret_type | kept_from | exposure_consequence | revealed_at | protects |
|---|---|---|---|---|---|---|
| SEC-07 | I found the mailing tube in the long-jump pit at dawn on Wednesday and raked cinder back over it. | actively_hidden | public | I am accused of hiding the chart and my long service is questioned. | ST-02 | F-06 |
| SEC-08 | I was groundskeeper on the overcast founding night in 1987 and know the chart is not an observation record. | actively_hidden | public | I must admit I knew the founding record was false and stayed silent. | ST-03 | F-09 |

### 6. Objectives
| objective_id | text | priority | success_criteria | judged_at | conflicts_with |
|---|---|---|---|---|---|
| OBJ-09 | I want the 1987 chart finding kept out of the public statement. | primary | At the end of ST-04, the DM records whether the public statement omits the finding that the founding chart was drawn from an atlas. If the statement is not recorded, the objective is unmet. | ST-04 | OBJ-01 |
| OBJ-10 | I want the retrieved chart returned to the frame or the club archive, not destroyed. | secondary | At the end of ST-04, the DM records the chart's location as frame, archive, or destroyed or removed. If it is in the frame or archive, the objective is achieved; if it is destroyed, removed, or its location is not recorded, the objective is unmet. | ST-04 | — |

### 7. Knowledge boundary

#### 7.1 `known[]`
| fact_id | how_learned | certainty |
|---|---|---|
| F-06 | K:EV-08 | confirmed |
| F-07 | K:EV-04 | confirmed |
| F-08 | K:public | confirmed |
| F-09 | K:EV-01 | confirmed |
| F-10 | K:EV-04 | confirmed |

#### 7.2 `unknown[]`
| fact_id | why_unknown |
|---|---|
| F-04 | U:not_told |
| L-01 | U:not_told |
| L-02 | U:not_told |
| L-03 | U:not_told |

#### 7.3 `knowable_by_inference[]`
| fact_id | inference_chain | needs_evidence |
|---|---|---|
| F-01 | I saw C3's bicycle with a tube at the stair door at 21:38 and found the tube in the pit; if I see C3's cinder-cuffed shoes, I can confirm he hid it. | I:CL-11 |
| F-02 | I saw C3's bicycle with a tube at the stair door at 21:38 and found the tube in the pit; if I see C3's cinder-cuffed shoes, I can confirm C3. | I:CL-11 |
| F-03 | The same chain identifies a person, C3, as responsible. | I:CL-11 |
| F-05 | C3 asked C1 to wait; if I read his letter, I can see why he hid the chart. | I:CL-12 |

### 8. Must conceal
| fact_id | from_whom | if_exposed |
|---|---|---|
| F-06 | public | I am accused of hiding the chart and my long service is questioned. |
| F-09 | public | I must admit I knew the founding record was false and stayed silent. |

### 9. Reasons to interact
| target_id | reason | urgency |
|---|---|---|
| C1 | C1 opens the observatory and has been reading the 1987 logbook. | opening |
| C2 | C2 ran on the track on Tuesday night and borrowed the stopwatch. | opening |
| C3 | C3 was on the observatory stairs on Tuesday night. | opening |
| C4 | C4 collects petition signatures at the track gate. | midgame |

### 11. Opening line
I have raked that pit every morning for nineteen years. This morning the cinder was not where I left it, and I want to know who moved it.

---

# Clue Cards — Observation-Only Player Handouts

## CL-01 — Torn chart corner

- `clue_id`: CL-01
- `clue_name`: Torn chart corner
- `carrier_type`: object
- `observable_layer`: A torn paper corner, yellowed, shows part of a hand-drawn star field, the date '12 March 1987', and a small circle labeled 'Saturn' beside the label 'Leo'.
- `available_at_stage`: ST-01
- `trigger_condition`: C1 lifts the frame's backing board during the opening examination; the corner is under it.
- `accessible_to`: public
- `supports_fact`: F-04, F-09, F-01
- `essential`: yes
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: CL-04, CL-06
- `fallback_clue_id`: CL-06
- `card_text`: A torn corner of yellowed paper shows part of a hand-drawn star field, the date 12 March 1987, and a circle labeled Saturn beside Leo.

## CL-02 — Empty frame, lifted backing

- `clue_id`: CL-02
- `clue_name`: Empty frame, lifted backing
- `carrier_type`: scene
- `observable_layer`: A brass frame on the observatory's north wall is empty. Its glass is intact; the backing board sits slightly askew; the four screw heads are bright where a screwdriver has recently turned them.
- `available_at_stage`: ST-01
- `trigger_condition`: Examine the north-wall frame in the observatory at the opening.
- `accessible_to`: public
- `supports_fact`: F-04, F-08
- `essential`: yes
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: CL-01
- `fallback_clue_id`: CL-01
- `card_text`: An empty brass frame on the north wall. The glass is intact, the backing board sits askew, and the screw heads are bright from a recent turn.

## CL-03 — 1987 logbook entry

- `clue_id`: CL-03
- `clue_name`: 1987 logbook entry
- `carrier_type`: record
- `observable_layer`: The club logbook, page headed '12 March 1987': 'Cloud cover 10/10. Dome not opened. No observation.' The next line reads 'Chart prepared for sponsor, 14 March.'
- `available_at_stage`: ST-01
- `trigger_condition`: C1 opens the club logbook to the page for 12 March 1987 and reads it aloud.
- `accessible_to`: public
- `supports_fact`: F-09, F-01
- `essential`: yes
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: CL-04, CL-12
- `fallback_clue_id`: CL-12
- `card_text`: The club logbook for 12 March 1987 reads: 'Cloud cover 10/10. Dome not opened. No observation.' A later line reads: 'Chart prepared for sponsor, 14 March.'

## CL-04 — 1987 almanac page

- `clue_id`: CL-04
- `clue_name`: 1987 almanac page
- `carrier_type`: record
- `observable_layer`: A pasted almanac table headed 'March 1987' lists Saturn in Sagittarius and Jupiter in Pisces. A pencil line underlines 'Saturn — Sagittarius'.
- `available_at_stage`: ST-01
- `trigger_condition`: C1 turns to the almanac page pasted inside the logbook's back cover.
- `accessible_to`: public
- `supports_fact`: F-09, F-01
- `essential`: yes
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: CL-01, CL-06
- `fallback_clue_id`: CL-12
- `card_text`: A pasted almanac table headed March 1987 lists Saturn in Sagittarius and Jupiter in Pisces. A pencil line underlines Saturn — Sagittarius.

## CL-05 — Mailing tube in the long-jump pit

- `clue_id`: CL-05
- `clue_name`: Mailing tube in the long-jump pit
- `carrier_type`: object
- `observable_layer`: A brown cardboard mailing tube, 60 cm long, lies in fresh grey cinder at the far end of the long-jump pit. Its cap is taped; a faint white lime line crosses the tube.
- `available_at_stage`: ST-02
- `trigger_condition`: C5 rakes the far end of the long-jump pit at the DM's cue; the rake strikes a cardboard tube.
- `accessible_to`: public
- `supports_fact`: F-06, F-01
- `essential`: yes
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: CL-06, CL-07
- `fallback_clue_id`: CL-07
- `card_text`: A brown cardboard mailing tube lies in fresh grey cinder at the far end of the long-jump pit. Its cap is taped; a white lime line crosses it.

## CL-06 — Rolled founding star chart

- `clue_id`: CL-06
- `clue_name`: Rolled founding star chart
- `carrier_type`: object
- `observable_layer`: A hand-drawn star chart on yellowed paper, torn at one corner. The top reads '12 March 1987, First Light, Astronomy Club'. Saturn is plotted in Leo; six signatures run along the bottom margin.
- `available_at_stage`: ST-02
- `trigger_condition`: Open the tube's taped cap and unroll the paper.
- `accessible_to`: public
- `supports_fact`: F-09, F-01, F-06
- `essential`: yes
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: CL-03, CL-04
- `fallback_clue_id`: CL-01
- `card_text`: A hand-drawn star chart on yellowed paper, torn at one corner. The top reads '12 March 1987, First Light, Astronomy Club'. Saturn is in Leo; six signatures line the bottom.

## CL-07 — C5's dawn account

- `clue_id`: CL-07
- `clue_name`: C5's dawn account
- `carrier_type`: testimony
- `observable_layer`: C5 says that at 06:10 he raked the far end of the pit, uncovered the end of a mailing tube, looked toward the Science Building, and raked cinder back over it.
- `available_at_stage`: ST-02
- `trigger_condition`: Ask C5 what he saw at the pit before the others arrived.
- `accessible_to`: C5
- `supports_fact`: F-06
- `essential`: yes
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: yes
- `herring_compatibility`: C5 covered the tube at 06:10, but the tube lay under cinder raked the night before; his account and CL-05 and CL-06 place the hiding at 21:42, not at dawn.
- `cross_check_with`: CL-05
- `fallback_clue_id`: CL-05
- `card_text`: At 06:10 I raked the far end of the pit. My rake hit a mailing tube. I looked toward the Science Building and raked cinder back over it.

## CL-08 — C2's stair sighting

- `clue_id`: CL-08
- `clue_name`: C2's stair sighting
- `carrier_type`: testimony
- `observable_layer`: C2 says that at 21:35 the observatory light went out and a figure in a long dark raincoat crossed the stair landing below the dome; she could not see the face.
- `available_at_stage`: ST-02
- `trigger_condition`: Ask C2 what she saw from the track on Tuesday night.
- `accessible_to`: C2
- `supports_fact`: F-07
- `essential`: yes
- `reliability`: incomplete
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: CL-09
- `fallback_clue_id`: CL-09
- `card_text`: At 21:35 the observatory light went out. A figure in a long dark raincoat crossed the stair landing below the dome. I could not see the face.

## CL-09 — C4's window account

- `clue_id`: CL-09
- `clue_name`: C4's window account
- `carrier_type`: testimony
- `observable_layer`: C4 says that at 21:35 the observatory light went out; at 21:38 she saw C3's black bicycle leaning at the observatory stair door, its rear basket holding a long cardboard tube.
- `available_at_stage`: ST-03
- `trigger_condition`: Ask C4 what she saw from the newspaper office window on Tuesday night.
- `accessible_to`: C4
- `supports_fact`: F-07, F-02, F-03
- `essential`: yes
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: CL-08, CL-10
- `fallback_clue_id`: CL-08
- `card_text`: At 21:35 the observatory light went out. At 21:38 C3's black bicycle was leaning at the observatory stair door, a long cardboard tube in its rear basket.

## CL-10 — Brass frame key

- `clue_id`: CL-10
- `clue_name`: Brass frame key
- `carrier_type`: object
- `observable_layer`: A small brass key on a paper tag reading 'FRAME — OBS.' Fine grey cinder grit is packed around the teeth.
- `available_at_stage`: ST-03
- `trigger_condition`: Search the top drawer of C3's physics-office desk.
- `accessible_to`: public
- `supports_fact`: F-02, F-03, F-06
- `essential`: yes
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: CL-02, CL-11
- `fallback_clue_id`: CL-11
- `card_text`: A small brass key on a paper tag reading 'FRAME — OBS.' Fine grey cinder grit is packed around the teeth.

## CL-11 — Cinder-cuffed shoes

- `clue_id`: CL-11
- `clue_name`: Cinder-cuffed shoes
- `carrier_type`: object
- `observable_layer`: A pair of brown leather shoes by the physics office door. Grey cinder dust covers the right heel; a thin white lime line crosses the right cuff.
- `available_at_stage`: ST-03
- `trigger_condition`: Look at the shoes outside the physics office door when C3 is called to the observatory.
- `accessible_to`: public
- `supports_fact`: F-02, F-03, F-06
- `essential`: yes
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: CL-10, CL-05
- `fallback_clue_id`: CL-10
- `card_text`: Brown leather shoes by the physics office door. Grey cinder dust covers the right heel; a thin white lime line crosses the right cuff.

## CL-12 — Unsent letter to the founders

- `clue_id`: CL-12
- `clue_name`: Unsent letter to the founders
- `carrier_type`: record
- `observable_layer`: A handwritten letter in blue ink, dated 14 June 1998, addressed 'To the five founders': 'I dated the chart 12 March 1987 though the sky was overcast and we saw nothing; I copied Saturn from the atlas. The booklet must not print it.'
- `available_at_stage`: ST-03
- `trigger_condition`: Search the locked lower drawer of C3's desk; C1 opens it with the physics-office spare key.
- `accessible_to`: public
- `supports_fact`: F-05, F-09, F-01
- `essential`: yes
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: CL-03, CL-04, CL-06
- `fallback_clue_id`: CL-13
- `card_text`: A blue-ink letter dated 14 June 1998: 'I dated the chart 12 March 1987 though the sky was overcast; I copied Saturn from the atlas. Do not print it.'

## CL-13 — C1's Monday account

- `clue_id`: CL-13
- `clue_name`: C1's Monday account
- `carrier_type`: testimony
- `observable_layer`: C1 says that on Monday at 16:30 C3 asked her to wait until after the sports meet before printing anything about the chart's date; he said the closure papers had to be signed first.
- `available_at_stage`: ST-04
- `trigger_condition`: Ask C1 what C3 said in the observatory on Monday afternoon.
- `accessible_to`: C1
- `supports_fact`: F-05, F-02
- `essential`: yes
- `reliability`: incomplete
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: CL-12
- `fallback_clue_id`: CL-12
- `card_text`: On Monday at 16:30 C3 asked me to wait until after the sports meet before printing anything about the chart's date. He said the closure papers must be signed first.

## CL-14 — C2's stopwatch slip

- `clue_id`: CL-14
- `clue_name`: C2's stopwatch slip
- `carrier_type`: record
- `observable_layer`: A yellow equipment-room slip stamped '21:20 IN' and '21:45 OUT', signed 'Luo Ping', with four pencil marks reading 'starts 1-4'.
- `available_at_stage`: ST-04
- `trigger_condition`: C2 produces the equipment-room stopwatch slip if the others agree not to report her night practice.
- `accessible_to`: requires trade
- `supports_fact`: F-07, F-10
- `essential`: yes
- `reliability`: misleading
- `if_false`: —
- `is_red_herring`: yes
- `herring_compatibility`: C2 was on the track at 21:20 to 21:45 but never entered the observatory; the slip places her at the 200m mark while CL-08 and CL-09 place the figure at the stair door.
- `cross_check_with`: CL-08, CL-09
- `fallback_clue_id`: CL-09
- `card_text`: A yellow equipment-room slip stamped '21:20 IN' and '21:45 OUT', signed 'Luo Ping', with four pencil marks reading 'starts 1-4'.

## Clue system register

| clue_id | clue_name | carrier_type | available_at_stage | accessible_to | supports_fact | reliability | if_false | is_red_herring | cross_check_with | essential | fallback_clue_id |
|---|---|---|---|---|---|---|---|---|---|---|---|
| CL-01 | Torn chart corner | object | ST-01 | public | F-04, F-09, F-01 | reliable | — | no | CL-04, CL-06 | yes | CL-06 |
| CL-02 | Empty frame, lifted backing | scene | ST-01 | public | F-04, F-08 | reliable | — | no | CL-01 | yes | CL-01 |
| CL-03 | 1987 logbook entry | record | ST-01 | public | F-09, F-01 | reliable | — | no | CL-04, CL-12 | yes | CL-12 |
| CL-04 | 1987 almanac page | record | ST-01 | public | F-09, F-01 | reliable | — | no | CL-01, CL-06 | yes | CL-12 |
| CL-05 | Mailing tube in the long-jump pit | object | ST-02 | public | F-06, F-01 | reliable | — | no | CL-06, CL-07 | yes | CL-07 |
| CL-06 | Rolled founding star chart | object | ST-02 | public | F-09, F-01, F-06 | reliable | — | no | CL-03, CL-04 | yes | CL-01 |
| CL-07 | C5's dawn account | testimony | ST-02 | C5 | F-06 | reliable | — | yes | CL-05 | yes | CL-05 |
| CL-08 | C2's stair sighting | testimony | ST-02 | C2 | F-07 | incomplete | — | no | CL-09 | yes | CL-09 |
| CL-09 | C4's window account | testimony | ST-03 | C4 | F-07, F-02, F-03 | reliable | — | no | CL-08, CL-10 | yes | CL-08 |
| CL-10 | Brass frame key | object | ST-03 | public | F-02, F-03, F-06 | reliable | — | no | CL-02, CL-11 | yes | CL-11 |
| CL-11 | Cinder-cuffed shoes | object | ST-03 | public | F-02, F-03, F-06 | reliable | — | no | CL-10, CL-05 | yes | CL-10 |
| CL-12 | Unsent letter to the founders | record | ST-03 | public | F-05, F-09, F-01 | reliable | — | no | CL-03, CL-04, CL-06 | yes | CL-13 |
| CL-13 | C1's Monday account | testimony | ST-04 | C1 | F-05, F-02 | incomplete | — | no | CL-12 | yes | CL-12 |
| CL-14 | C2's stopwatch slip | record | ST-04 | requires trade | F-07, F-10 | misleading | — | yes | CL-08, CL-09 | yes | CL-09 |

### System-level checks

1. **Coverage.** Every essential fact F-01 to F-08 has at least one reliable or incomplete clue: F-01 CL-01, CL-03, CL-04, CL-05, CL-06, CL-12; F-02 CL-09, CL-10, CL-11, CL-13; F-03 CL-09, CL-10, CL-11; F-04 CL-01, CL-02; F-05 CL-12, CL-13; F-06 CL-05, CL-06, CL-07, CL-10, CL-11; F-07 CL-08, CL-09, CL-14; F-08 CL-02. PASS.
2. **Redundancy.** All 14 essential clues have a fallback_clue_id and two independent access paths. PASS.
3. **Distribution.** ST-01 opens CL-01 to CL-04; ST-02 opens CL-05 to CL-08; ST-03 opens CL-09 to CL-12; ST-04 opens CL-13 and CL-14. Each clue opens once. PASS.
4. **Discrimination.** Misleading plus deliberately_false = 1 (CL-14) out of 14, below one third. At least one clue is fully reliable. PASS.

---

# Host Guide — DM-Only

## 0. Cover

- `title`: The Last Light Over the Cinder Track
- `player_count`: 5
- `playtime_minutes`: 150
- `difficulty`: medium
- `tone`: Restrained and elegiac. The last week of a school year — dusty, over-lit, full of announcements nobody listens to. No gore, no comic relief, no shouting matches; accusations should land quietly.
- `setting`: A provincial key boarding high school in southern China, during the seven days before the annual sports meet. The 1998 cinder track — the last unsurfaced track in the district — will be torn up the morning after the meet and replaced with a parking lot. The rooftop observatory, run for eleven years by a six-member astronomy club, will close in the same round of works. Both dates are printed on the same notice, and nobody currently in the building was asked whether they agreed.
- `genre`: campus mystery with an emotional core; fair-play reconstruction
- `supernatural`: false
- `one_line_premise`: On the last week of school, a missing star chart and a torn-up track force five people to decide what the past is worth.

### 0.1 Input echo

| `input_field` | `value` | `enforced_in` | `verified_by` |
|---|---|---|---|
| `theme_items` | Running Track; Star Chart; Forgiveness | TA (theme anchors) | all three present; all three structural |
| `players` | 5 | C registry | character count equals 5 |
| `setting` | A provincial key boarding high school in southern China, during the seven days before the annual sports meet. The 1998 cinder track — the last unsurfaced track in the district — will be torn up the morning after the meet and replaced with a parking lot. The rooftop observatory, run for eleven years by a six-member astronomy club, will close in the same round of works. Both dates are printed on the same notice, and nobody currently in the building was asked whether they agreed. | F-08, EV locations | every location fits the setting |
| `genre` | campus mystery with an emotional core; fair-play reconstruction | F-01, card tone | no genre contradiction |
| `tone` | Restrained and elegiac. The last week of a school year — dusty, over-lit, full of announcements nobody listens to. No gore, no comic relief, no shouting matches; accusations should land quietly. | card_text, DM narration | no comic or gore mismatch |
| `difficulty` | medium | clue count, cross-check depth | solvable at the stated level |
| `supernatural` | false | F-06 | method matches the flag |
| `playtime_minutes` | 150 | ST durations | 30 + 40 + 40 + 40 = 150 |
| `forbidden_elements` | graphic violence or detailed description of physical injury; supernatural, paranormal or science-fictional explanations; suicide, self-harm or terminal illness as a plot device; romantic relationships between staff and students; coincidence as the resolution of the central question | all documents | one absent check per item in the Stage 7 Input Constraint Map |
| `special_requirements` | Each of the three theme items must carry a structural role rather than a decorative one; at least two of them should be load-bearing in the central mechanism, the clue system or the final solution. The game should end on what the players choose to make public rather than only on identifying a culprit, and every player character must have a personal objective that can succeed or fail independently of the others. | TA; ST-04; END triggers; OBJ-01 to OBJ-10 | clause-by-clause check in the Stage 7 Input Constraint Map |

## 1. DM only: full background and hidden truth

### 1.1 The truth in one sentence

`F-01` (`central_truth`): On Tuesday night, 21:35, advisor C3 removed the club's founding star chart from the rooftop observatory and hid it in the long-jump pit, to stop its false 1987 date from being verified.

### 1.2 Fact list

| `fact_id` | field | value |
|---|---|---|
| F-01 | `central_truth` | On Tuesday night, 21:35, advisor C3 removed the club's founding star chart from the rooftop observatory and hid it in the long-jump pit, to stop its false 1987 date from being verified. |
| F-02 | `responsible_party` | C3 |
| F-03 | `responsible_party_type` | person |
| F-04 | `affected_target` | The astronomy club's founding star chart and its 1987 first-light record, removed from the observatory frame and hidden. |
| F-05 | `motive` | C3 hid the chart so its false 1987 date would not be verified before the observatory closed and the club's founding grant was questioned. |
| F-06 | `method` | The chart was rolled into a mailing tube, pushed into the cinder at the far end of the long-jump pit at 21:42, and covered with raked cinder. |
| F-07 | `incident_time` | Tuesday 16 June 1998, 21:35. |
| F-08 | `incident_location` | Rooftop observatory, Science Building, Qingnan Provincial Boarding High School. |
| F-09 | `supporting_fact` | The founding star chart dated 12 March 1987 was drawn from an atlas because the sky that night was overcast and no observation was made. |
| F-10 | `supporting_fact` | C2 trained on the cinder track from 21:20 to 21:45 on Tuesday 16 June 1998, against the coach's ban. |

### 1.3 Knowledge matrix — opening snapshot

| `fact_id` | C1 | C2 | C3 | C4 | C5 |
|---|---|---|---|---|---|
| F-01 | I:CL-09 | I:CL-09 | K:EV-05 | I:CL-10 | I:CL-11 |
| F-02 | I:CL-09 | I:CL-09 | K:EV-05 | I:CL-10 | I:CL-11 |
| F-03 | I:CL-09 | I:CL-09 | K:EV-05 | I:CL-10 | I:CL-11 |
| F-04 | K:EV-09 | U:not_told | K:EV-05 | K:EV-09 | U:not_told |
| F-05 | I:CL-12 | I:CL-12 | K:EV-05 | I:CL-12 | I:CL-12 |
| F-06 | I:CL-05 | I:CL-05 | K:EV-07 | I:CL-05 | K:EV-08 |
| F-07 | I:CL-09 | K:EV-04 | K:EV-05 | K:EV-04 | K:EV-04 |
| F-08 | K:EV-09 | K:public | K:EV-05 | K:EV-09 | K:public |
| F-09 | K:EV-03 | U:not_told | K:EV-01 | I:CL-03 | K:EV-01 |
| F-10 | U:absent | K:EV-04 | I:CL-14 | U:absent | K:EV-04 |
| L-01 | U:not_told | K:L-01 | U:not_told | U:not_told | U:not_told |
| L-02 | U:not_told | U:not_told | K:L-02 | U:not_told | U:not_told |
| L-03 | U:not_told | U:not_told | K:L-03 | U:not_told | U:not_told |

Timing and transitions: this is the opening snapshot. Later changes are recorded through the release, event and disclosure notes in sections 3, 4 and 5 and marked in the play record. A planned update applies only after the character observes the event, receives the clue or hears the recorded disclosure. Every K cell has a source; every U cell has a reason; every I cell names the required clue and a chain in the holder's booklet.

### 1.4 Theme anchors

| `theme_item` | `structural_role` | `carried_by_field` | `is_structural` | `use_notes` |
|---|---|---|---|---|
| Running Track | clue system | CL.trigger_condition | yes | CL-05, CL-06 and CL-07 place the chart in the long-jump pit; CL-14 and EV-04 fix C2's track session at 21:20 to 21:45; the track's demolition deadline drives ST-02. |
| Star Chart | motive and solution | F-09 | yes | The false 1987 founding chart is the object C3 hides; CL-01, CL-03, CL-04 and CL-12 expose its date and Saturn plotting; F-05 and F-09 carry the solution. |
| Forgiveness | endings and solution | END.trigger_conditions | yes | END-01, END-02 and END-03 are selected by the public statement at ST-04; the players decide whether to publish the chart finding and C3's name; OBJ-01 to OBJ-10 settle the personal stakes. |

### 1.5 Deception register

| `lie_id` | `speaker` | `claim` | `truth_ref` | `intent` | `first_told` | `exposed_by` | `believed_by` |
|---|---|---|---|---|---|---|---|
| L-01 | C2 | I was in the dormitory from 21:00 to 22:00 on Tuesday. | F-10 | avoid_blame | ST-01 | CL-08, CL-14 | C1 |
| L-02 | C3 | I was marking papers in the physics office from 21:00 to 22:00. | F-01 | protect_self | ST-01 | CL-09, CL-10, CL-11 | C1 |
| L-03 | C3 | The founding chart was sent to the district archive for safekeeping. | F-06 | protect_self | ST-01 | CL-05, CL-06, CL-09 | C2 |

The DM must not confirm any of these claims in passing. Exposure happens only through the listed clues. L-01 is also the false alibi in C2's booklet (`if_false_reason` L-01). L-02 is the false alibi in C3's booklet (`if_false_reason` L-02). L-03 is the separate archive claim protected by SEC-09.

## 2. Starting situation

- **Place and time:** Wednesday 17 June 1998, 15:00, the rooftop observatory of the Science Building, Qingnan Provincial Boarding High School. The sports meet is on Sunday 21 June. The notice says the cinder track will be torn up on the morning of Monday 22 June and replaced with a parking lot; the observatory closes in the same works. Both dates are printed on the same notice. Nobody currently in the building was asked whether they agreed.
- **Initial position of each character:** C1 is at the observatory door with the club logbook and the observatory key. C2 is at the track gate with the lane sheet. C3 is in the physics office. C4 is in the newspaper office with the petition clipboard. C5 is at the equipment shed with the pit rake. C1 has called the other four to the observatory.
- **Opening public information:** The works notice of 15 June; the sports meet on 21 June; the track and observatory closure; the club's founding chart is known to hang in the observatory. The empty frame is not yet public: C1 reveals it at the start of ST-01.
- **Materials handed out:** five character booklets; the rules card; the opening public notice; publication slips at ST-04; clue cards only as released under section 4.
- **Opening narration points:**
  1. The last week of the school year: dust on the corridor ledges, announcements over the loudspeaker, nobody listening.
  2. The works notice on the board gives two dates on one page: the track on 22 June, the observatory in the same works.
  3. C1 has the logbook open on the observatory table and the key in her hand.
  4. The north wall of the observatory has a brass frame; C2 and C5 have not yet been told what is under its backing board.
  5. The cinder track is still damp from the morning rake; the long-jump pit is at the far end.

## 3. Stages

| `stage_id` | `stage_goal` | `duration_minutes` | `opens_clues` | `opens_events` | `end_condition` |
|---|---|---|---|---|---|
| ST-01 | Open the case: the empty frame, the logbook and the almanac establish that the chart is missing and its 1987 date is disputed. | 30 | CL-01, CL-02, CL-03, CL-04 | — | Every player has stated one question they want answered about the empty frame or the 1987 logbook. |
| ST-02 | Recover the chart from the long-jump pit and test the Tuesday-night movements. | 40 | CL-05, CL-06, CL-07, CL-08 | EV-10 | The tube has been opened and every player has named one person they think was on the observatory stairs at 21:35. |
| ST-03 | Test the alibis and the 1987 founding record: the letter, the key, the shoes and the window account. | 40 | CL-09, CL-10, CL-11, CL-12 | EV-11, EV-12 | Every player has named the person they believe removed the chart and has stated one piece of evidence for that name. |
| ST-04 | Decide what to make public: the players write the public statement that determines the ending. | 40 | CL-13, CL-14 | — | All five publication slips are collected and the DM has read the recorded public statement aloud. |

## 4. Clue release schedule

| `clue_id` | `available_at_stage` | `trigger_condition` | `delivery_form` | `accessible_to` |
|---|---|---|---|---|
| CL-01 | ST-01 | C1 lifts the frame's backing board during the opening examination; the corner is under it. | C1 lifts the backing board and hands the torn corner to the group. | public |
| CL-02 | ST-01 | Examine the north-wall frame in the observatory at the opening. | DM points to the empty frame and describes the askew backing and bright screw heads. | public |
| CL-03 | ST-01 | C1 opens the club logbook to the page for 12 March 1987 and reads it aloud. | C1 reads the logbook page aloud at the opening. | public |
| CL-04 | ST-01 | C1 turns to the almanac page pasted inside the logbook's back cover. | C1 turns the logbook to the pasted almanac table. | public |
| CL-05 | ST-02 | C5 rakes the far end of the long-jump pit at the DM's cue; the rake strikes a cardboard tube. | DM describes the rake striking the tube at the far end of the pit. | public |
| CL-06 | ST-02 | Open the tube's taped cap and unroll the paper. | C1 opens the tube and unrolls the chart on the pit rail. | public |
| CL-07 | ST-02 | Ask C5 what he saw at the pit before the others arrived. | C5 receives the card privately and may share it. | C5 |
| CL-08 | ST-02 | Ask C2 what she saw from the track on Tuesday night. | C2 receives the card privately and may share it. | C2 |
| CL-09 | ST-03 | Ask C4 what she saw from the newspaper office window on Tuesday night. | C4 receives the card privately and may share it. | C4 |
| CL-10 | ST-03 | Search the top drawer of C3's physics-office desk. | DM describes the brass key and cinder grit when the drawer is searched. | public |
| CL-11 | ST-03 | Look at the shoes outside the physics office door when C3 is called to the observatory. | DM describes the shoes when a player looks at the office door. | public |
| CL-12 | ST-03 | Search the locked lower drawer of C3's desk; C1 opens it with the physics-office spare key. | C1 opens the lower drawer and reads the letter aloud. | public |
| CL-13 | ST-04 | Ask C1 what C3 said in the observatory on Monday afternoon. | C1 receives the card privately and may share it. | C1 |
| CL-14 | ST-04 | C2 produces the equipment-room stopwatch slip if the others agree not to report her night practice. | C2 hands over the slip only after the group's agreement is recorded. | requires trade |

## 5. Events

| `event_id` | `scope` | `event_time` | `event_location` | `participants` | `observable_action` | `observable_by` | `establishes` | `branch_effect` |
|---|---|---|---|---|---|---|---|---|
| EV-01 | backstory | 12 March 1987, 20:00 | Rooftop observatory, Science Building | C3, C5 | Six founding students stand under cloud cover; the dome is not opened; the stair door is locked at 20:20. | C3, C5 | F-09 | — |
| EV-02 | backstory | 14 March 1987, 16:00 | Physics office, Science Building | C3 | C3 hands a hand-drawn star chart dated 12 March 1987 to the faculty sponsor; the sponsor signs the bottom margin. | C3 | F-09 | — |
| EV-03 | backstory | 15 June 1998, 16:30 | Rooftop observatory, Science Building | C1, C3 | C1 opens the logbook to 12 March 1987, points at the page, then at the framed chart; C3 writes a note. | C1, C3 | F-09 | — |
| EV-04 | backstory | 16 June 1998, 21:35 | Cinder track, 200m mark, seen from equipment shed and newspaper office | C2 | C2 runs four starts from the 200m mark; at 21:35 the observatory light goes out and a raincoated figure crosses the stair landing. | C2, C4, C5 | F-07, F-10 | — |
| EV-05 | backstory | 16 June 1998, 21:36 | Rooftop observatory, Science Building | C3 | C3 lifts the framed chart from the wall, rolls it, and leaves; a paper corner tears off under the backing board. | none | F-01, F-02, F-06, F-08 | — |
| EV-06 | backstory | 16 June 1998, 21:38 | Observatory stair door, Science Building | C3 | C3's black bicycle with a long cardboard tube in its rear basket leans against the observatory stair door. | C4, C5 | F-06 | — |
| EV-07 | backstory | 16 June 1998, 21:42 | Long-jump pit, cinder track | C3 | C3 pushes a mailing tube into the cinder at the far end of the long-jump pit and rakes cinder over it. | none | F-06 | — |
| EV-08 | backstory | 17 June 1998, 06:10 | Long-jump pit, cinder track | C5 | C5 rakes the far end of the pit, uncovers the end of a mailing tube, looks toward the Science Building, and rakes cinder back over it. | C5 | F-06 | — |
| EV-09 | backstory | 17 June 1998, 07:40 | Rooftop observatory, Science Building | C1, C4 | C1 opens the observatory, lifts the empty frame's backing board, and holds up a torn paper corner; C4 writes in a notebook. | C1, C4 | F-04 | — |
| EV-10 | in_game | ST-02, 15:45 | Long-jump pit, cinder track | C1, C2, C3, C4, C5 | C5 pulls a brown mailing tube from the cinder at the far end of the pit; C1 unrolls a hand-drawn star chart. | public | F-06 | Item ownership: the chart becomes public evidence; suspicion may shift to C3. |
| EV-11 | in_game | ST-03, 16:20 | Rooftop observatory, Science Building | C1, C2, C3, C4, C5 | C4 reads the 12 March 1987 logbook entry aloud; C3 turns and leaves the observatory. | public | F-09 | Suspicion and alliance: C3's departure is recorded; players may treat him as a suspect. |
| EV-12 | in_game | ST-03, 16:35 | Rooftop observatory, Science Building | C1, C2, C3, C4, C5 | C1 reads a blue-ink letter aloud; C3 looks out the window and says nothing. | public | F-05 | Disclosure: the letter's motive is public; C3's silence is recorded. |

## 6. Adjudicating player decisions

### 6.1 Action type to DM response

| Player action | DM response |
|---|---|
| Asks about an NPC or environment detail | Answer only within clues already released and received this stage. |
| Proposes a hypothesis absent from the CFT | Neither confirm nor deny; return the question to the other players. |
| Demands to search an unopened location | Allow the attempt; the result is "nothing found" or a fallback_clue_id. |
| Characters form a private alliance | Allow it; record the alliance state for ending adjudication. |
| Names the responsible party and is right | Do not intervene; demand the reasoning chain; withhold confirmation if links are missing. |
| Repeats the claim of an L-nn | Never confirm it in passing; let credibility follow the progress of its exposed_by clues. |

### 6.2 Three contingency plans

- **Players guess the truth early:** Do not deny it. Shift the question to "can you prove it" and "do the others believe it." Require the chain: CL-09 or CL-10 for C3's presence, CL-12 for motive, CL-03 and CL-04 for the false date. The ending still depends on the ST-04 public statement.
- **Everyone stalls:** Let C5 "stumble upon" a fallback clue: at ST-02, C5's rake strikes the tube (CL-05), and the DM releases CL-06; at ST-03, the DM makes CL-10 or CL-11 visible when C3 is called to the observatory. Do not release CL-12 without a search of the lower drawer.
- **One player stays silent:** Have another character approach them using the silent player's reasons_to_interact. For example, C1 approaches C4 about the booklet, C2 approaches C5 about the stopwatch log, or C5 approaches C3 about the stair door. Keep the approach inside the approaching player's knowledge boundary.

## 7. Ending adjudication

### 7.1 Endings

| `ending_id` | `name` | `priority` | `trigger_conditions` | `resolved_objectives` | `winner_ids` | `closing_points` |
|---|---|---|---|---|---|---|
| END-01 | The Full Ledger | 1 | P_CHART = yes AND P_NAMES = yes, recorded from the public statement at ST-04. If no statement is recorded, P_CHART = no and P_NAMES = no. | OBJ-01, OBJ-02, OBJ-03, OBJ-04, OBJ-06, OBJ-08, OBJ-10 | C1, C2 | • The 1987 chart lies on the observatory table beside the almanac; the six signatures are read aloud.<br>• C3 writes his name under the finding and asks that the five founders be told before the district is.<br>• The petition is filed with the statement; the works notice is not withdrawn, but the objection enters the record.<br>• The track is torn up the next morning; the observatory opens its last night to anyone who climbs the stairs.<br>• The question of what to do with a true record that hurts people is left with the players. |
| END-02 | The Quiet Correction | 2 | P_CHART = yes AND P_NAMES = no, recorded from the public statement at ST-04. If no statement is recorded, P_CHART = no and P_NAMES = no. | OBJ-01, OBJ-02, OBJ-04, OBJ-06, OBJ-07, OBJ-08, OBJ-10 | C1, C4 | • The chart finding is printed without a name; the six signatures remain on the margin.<br>• C3's letter is sealed in the club archive for ten years; the almanac page stays pasted in the logbook.<br>• The petition is filed; the works proceed; the observatory closes without a public accusation.<br>• C1 and C4 have their primary objectives; C2's call for a name is not recorded.<br>• The track is raked level; the pit yields nothing more. |
| END-03 | The Last Notice | 3 | Unconditional fallback — matches every remaining state (P_CHART = no, regardless of P_NAMES or P_TRACK); the ST-04 statement record is completed as empty if no slips were collected. | OBJ-04, OBJ-05, OBJ-06, OBJ-09, OBJ-10 | C3, C5 | • The works notice stands; the chart is not printed in the farewell booklet.<br>• The empty frame is taken down; the torn corner remains in the logbook.<br>• C3 and C5 have their primary objectives; the 1987 record is left as it was.<br>• The track is torn up; the observatory is locked; no public correction is made.<br>• The players leave with what they know; the school does not ask. |

### 7.2 Decision order and player-success policy (`winner_rule`)

**Recording the public statement at ST-04.** Each player receives a publication slip listing three items: A — the 1987 chart finding; B — C3's name as responsible; C — the petition against the demolition. Each player marks the items they want in the public statement. The DM reads the slips and records the public statement as the set of items marked by at least three of the five players. An unmarked item, a blank slip or an unreadable slip counts as not marked. The DM records P_CHART = yes if item A is in the statement, P_NAMES = yes if item B is in the statement, and P_TRACK = yes if item C is in the statement. If no slips are collected, the statement is recorded as empty: P_CHART = no, P_NAMES = no, P_TRACK = no.

**Player-success policy.** A character is a winner if their primary objective is achieved at ST-04. Secondary objectives are settled in table 7.3 but do not create winners. The primary conditions are: C1 OBJ-01 requires P_CHART = yes; C2 OBJ-03 requires P_CHART = yes and P_NAMES = yes; C3 OBJ-05 requires a recorded statement with P_CHART = no; C4 OBJ-07 requires P_CHART = yes and P_NAMES = no; C5 OBJ-09 requires a recorded statement with P_CHART = no. Under END-01 the fixed winners are C1 and C2. Under END-02 they are C1 and C4. Under END-03 they are C3 and C5.

At the table, the DM performs three decisions in this order, without skipping:

1. **Select the ending.** Freeze the ST-04 record, evaluate the trigger conditions and take the unique match using the lowest priority. END-03 is unconditional and guarantees a match. Do not settle END objectives before this choice; all objectives in this game are judged at ST-04, so their results are already recorded before the ending is selected.
2. **Settle every objective.** Fill table 7.3 from the ST-04 record: copy the public-statement, lane-sheet and chart-location results; missing required evidence or a skipped checkpoint is unmet.
3. **Announce winners.** Use the selected ending's fixed `winner_ids`, stating for each character whether they succeeded, failed and at what cost. Secondary objectives are announced separately and do not change the winner list.

### 7.3 Objective settlement

| `character` | `objective_id` | `criterion` | `judged_at` | `achieved` | `supported_by` |
|---|---|---|---|---|---|
| C1 | OBJ-01 | At the end of ST-04, the DM records whether the public statement contains the finding that the founding chart dated 12 March 1987 was drawn from an atlas. If the statement is not recorded or omits the finding, the objective is unmet. | ST-04 | yes if P_CHART = yes; no otherwise (missing statement = no) | ST-04 public statement record, item A |
| C1 | OBJ-02 | At the end of ST-04, the DM records whether the public statement includes the petition's demand that the track and observatory works be halted. If the statement is not recorded or omits the petition, the objective is unmet. | ST-04 | yes if P_TRACK = yes; no otherwise (missing statement = no) | ST-04 public statement record, item C |
| C2 | OBJ-03 | At the end of ST-04, the DM records whether the public statement contains both the finding that the founding chart was drawn from an atlas and C3's name as responsible. If the statement is not recorded or omits either, the objective is unmet. | ST-04 | yes if P_CHART = yes and P_NAMES = yes; no otherwise | ST-04 public statement record, items A and B |
| C2 | OBJ-04 | At the end of ST-04, the DM records whether the lane sheet still lists C2 on the 4x100 relay. If the lane sheet is not checked or C2 has been removed, the objective is unmet. | ST-04 | yes if the lane sheet still lists C2 on the 4x100 relay at ST-04; no otherwise | ST-04 lane-sheet check recorded by the DM |
| C3 | OBJ-05 | At the end of ST-04, the DM records whether the public statement omits the finding that the founding chart was drawn from an atlas. If the statement is not recorded, the objective is unmet. | ST-04 | yes if the statement is recorded and P_CHART = no; no otherwise (missing statement = no) | ST-04 public statement record, absence of item A |
| C3 | OBJ-06 | At the end of ST-04, the DM records that the public statement has been read and does not contain C3's name as responsible. If no statement is recorded or C3 is named, the objective is unmet. | ST-04 | yes if the statement is recorded and P_NAMES = no; no otherwise | ST-04 public statement record, absence of item B |
| C4 | OBJ-07 | At the end of ST-04, the DM records whether the public statement contains the finding that the founding chart was drawn from an atlas and does not contain C3's name as responsible. If the statement is not recorded or either condition fails, the objective is unmet. | ST-04 | yes if P_CHART = yes and P_NAMES = no; no otherwise | ST-04 public statement record, items A and B |
| C4 | OBJ-08 | At the end of ST-04, the DM records whether the public statement includes the petition's demand that the track and observatory works be halted. If the statement is not recorded or omits the petition, the objective is unmet. | ST-04 | yes if P_TRACK = yes; no otherwise (missing statement = no) | ST-04 public statement record, item C |
| C5 | OBJ-09 | At the end of ST-04, the DM records whether the public statement omits the finding that the founding chart was drawn from an atlas. If the statement is not recorded, the objective is unmet. | ST-04 | yes if the statement is recorded and P_CHART = no; no otherwise (missing statement = no) | ST-04 public statement record, absence of item A |
| C5 | OBJ-10 | At the end of ST-04, the DM records the chart's location as frame, archive, or destroyed or removed. If it is in the frame or archive, the objective is achieved; if it is destroyed, removed, or its location is not recorded, the objective is unmet. | ST-04 | yes if the DM records the chart in the frame or club archive at ST-04; no otherwise | ST-04 chart-location record |

## 8. DM fairness lines

- Never introduce a clue, event or accusation absent from the CFT.
- Never release clues early or late because a player is doing well; pacing follows section 4 only, and record actual receipt.
- Never reason for the players; answer only "yes / no / cannot determine."
- Never confirm an L-nn claim proactively; never expose it proactively either — exposure happens through its `exposed_by` clues.
- Never change a criterion, invent missing evidence, or settle an objective before its ST-04 checkpoint. Absent evidence means unmet, not a sympathetic ruling.
- If players find an internal contradiction: sections 1.1 and 1.2 (CFT verbatim) prevail; record it live, repair the affected documents afterwards via the CFT change protocol, never patch rules mid-game.

---

# Final Solution — DM-Only

## 1. What the players see at the start

At 15:00 on Wednesday 17 June 1998, C1 calls the other four to the rooftop observatory of the Science Building. The works notice on the board gives two dates on one page: the cinder track is torn up on the morning of Monday 22 June and replaced with a parking lot; the observatory closes in the same works. Nobody currently in the building was asked whether they agreed.

C1 has the club logbook open and the observatory key in her hand. The brass frame on the north wall is empty, but C2 and C5 have not yet been told; C1 reveals it at the start of ST-01. C3 says the founding chart was sent to the district archive for safekeeping (L-03). C2 says she was in the dormitory from 21:00 to 22:00 on Tuesday (L-01). C3 says he was marking papers in the physics office from 21:00 to 22:00 (L-02). On the surface there are several suspects: C2 was near the track, C5 rakes the long-jump pit, C4 wants a story, and C3 is the chart's custodian.

## 2. Verified timeline

| time | event | CFT rows | what it establishes |
|---|---|---|---|
| 12 March 1987, 20:00 | Six founding students stand under cloud cover at the observatory; the dome is not opened; C5 locks the stair door at 20:20. | EV-01 | F-09: the founding night was overcast and no observation was made. |
| 14 March 1987, 16:00 | C3 hands the faculty sponsor a hand-drawn star chart dated 12 March 1987; the sponsor signs the bottom margin. | EV-02 | F-09: the chart dated 12 March was prepared two days later. |
| 15 June 1998, 16:30 | C1 reads the 12 March 1987 logbook entry and points at the framed chart; C3 writes a note and asks her to wait. | EV-03 | F-09: C1 knows the logbook contradicts the chart; C3 knows she knows. |
| 16 June 1998, 21:20 to 21:45 | C2 runs four starts from the 200m mark on the cinder track. | EV-04, F-10, CL-14 | C2 was on the track, not in the dormitory. |
| 16 June 1998, 21:35 | The observatory light goes out; a raincoated figure crosses the stair landing. | EV-04, F-07, CL-08, CL-09 | The removal window is fixed at 21:35. |
| 16 June 1998, 21:36 | C3 lifts the framed chart from the north wall, rolls it and leaves; a paper corner tears off under the backing board. | EV-05 | F-01, F-02, F-06, F-08. |
| 16 June 1998, 21:38 | C3's black bicycle with a long cardboard tube in its rear basket leans at the observatory stair door. | EV-06, CL-09 | F-06; C3's bicycle is the link between the observatory and the tube. |
| 16 June 1998, 21:42 | C3 pushes the mailing tube into the cinder at the far end of the long-jump pit and rakes cinder over it. | EV-07 | F-06. |
| 17 June 1998, 06:10 | C5 rakes the far end of the pit, uncovers the end of the tube, looks toward the Science Building and rakes cinder back over it. | EV-08, CL-07 | F-06; C5 knows the tube is in the pit. |
| 17 June 1998, 07:40 | C1 and C4 find the empty frame and the torn corner under the backing board. | EV-09 | F-04. |
| 17 June 1998, 15:00 | Play begins; C1 calls the group to the observatory. | ST-01 | Opening snapshot. |
| ST-02, 15:45 | C5 pulls the tube from the pit; C1 unrolls the chart. | EV-10 | F-06; the chart becomes public evidence. |
| ST-03, 16:20 | C4 reads the 12 March 1987 logbook entry aloud; C3 turns and leaves. | EV-11 | F-09; C3's departure is recorded. |
| ST-03, 16:35 | C1 reads the blue-ink letter aloud; C3 looks out the window and says nothing. | EV-12 | F-05; the motive becomes public. |

## 3. The central truth

F-01: On Tuesday night, 21:35, advisor C3 removed the club's founding star chart from the rooftop observatory and hid it in the long-jump pit, to stop its false 1987 date from being verified.

F-02: C3. F-03: person. F-04: the astronomy club's founding star chart and its 1987 first-light record, removed from the observatory frame and hidden. F-05: C3 hid the chart so its false 1987 date would not be verified before the observatory closed and the club's founding grant was questioned. F-06: the chart was rolled into a mailing tube, pushed into the cinder at the far end of the long-jump pit at 21:42, and covered with raked cinder. F-07: Tuesday 16 June 1998, 21:35. F-08: rooftop observatory, Science Building, Qingnan Provincial Boarding High School. F-09: the founding chart dated 12 March 1987 was drawn from an atlas because the sky that night was overcast and no observation was made. F-10: C2 trained on the cinder track from 21:20 to 21:45 on Tuesday 16 June 1998, against the coach's ban.

## 4. Deduction 1 — the chart left the frame

CL-02 shows the north-wall frame empty, its glass intact, the backing board slightly askew and the four screw heads bright from a recent turn. CL-01 shows the torn paper corner under the backing board, with the date 12 March 1987 and Saturn labeled beside Leo. F-04 is the removed chart; F-08 is the observatory. EV-09 records C1 and C4 finding the frame; EV-05 records the removal inside the observatory at 21:36. The fresh screw marks and the torn corner show the chart was lifted out rather than fallen or taken through the glass. If players miss CL-01, the full chart recovered as CL-06 supplies the same date and Saturn position. If they miss CL-02, CL-01 still shows the torn corner that could only have been caught under the frame's backing.

## 5. Deduction 2 — the chart was hidden in the long-jump pit

CL-05 is the brown cardboard mailing tube, 60 cm long, lying in fresh grey cinder at the far end of the long-jump pit, with a taped cap and a faint white lime line. CL-06 is the hand-drawn chart, torn at one corner, dated 12 March 1987, with Saturn plotted in Leo and six signatures along the bottom margin. The torn corner matches CL-01. CL-07 is C5's account: at 06:10 he raked the far end of the pit, uncovered the end of a tube, looked toward the Science Building and raked cinder back over it. EV-07 records C3 pushing the tube into the cinder at 21:42 and raking over it; EV-08 records C5 finding and covering it; EV-10 records the tube being pulled out at ST-02. F-06 is the method.

C5's account is a red herring in the sense that it makes him look complicit. It is compatible with the truth: the tube lay under cinder raked the night before, and C5 covered it again at dawn. His concealment is SEC-07, not the removal. If players miss CL-05, CL-07 still places a mailing tube in the pit; if they miss CL-06, CL-01 and CL-04 show the chart's date and Saturn error.

## 6. Deduction 3 — the removal time is 21:35

CL-08 is C2's account: at 21:35 the observatory light went out and a figure in a long dark raincoat crossed the stair landing below the dome; she could not see the face. CL-09 is C4's account: at 21:35 the light went out; at 21:38 C3's black bicycle with a long cardboard tube in its rear basket leaned at the stair door. CL-14 is C2's equipment-room slip: 21:20 IN, 21:45 OUT, signed Luo Ping, four pencil marks reading starts 1-4. EV-04 records C2 running starts at 21:35 and the light going out. F-07 fixes the incident time at Tuesday 16 June 1998, 21:35.

CL-14 is a red herring because it places C2 on the track at the same hour. It is compatible with the truth: C2 was at the 200m mark, not at the stair door; CL-08 and CL-09 place the raincoated figure at the observatory stair. C2 is a witness, not the remover. If players miss CL-14, CL-08 and CL-09 still fix the time. If they miss CL-08, CL-09 gives the time and the bicycle.

## 7. Deduction 4 — C3 removed the chart

CL-09 places C3's bicycle at the observatory stair door at 21:38 with a long cardboard tube in its basket. CL-10 is the brass frame key on a tag reading 'FRAME — OBS.', with grey cinder grit around the teeth. CL-11 is the pair of brown leather shoes by the physics office door, with grey cinder dust on the right heel and a thin white lime line across the right cuff. CL-13 is C1's account: on Monday at 16:30 C3 asked her to wait until after the sports meet before printing anything about the chart's date; he said the closure papers had to be signed first. CL-12 is the unsent letter: he dated the chart 12 March 1987 though the sky was overcast, copied Saturn from the atlas, and says the booklet must not print it.

The chain is: the frame key with cinder grit matches the fresh screw heads in CL-02 and the frame on the north wall; the cinder and lime on the shoes match the pit cinder and lime line on the tube (CL-05); the bicycle with a tube at 21:38 (CL-09) sits between the light going out at 21:35 (CL-08) and the tube being pushed into the pit at 21:42 (EV-07). F-01, F-02 and F-03 follow. C3's alibi L-02 (marking papers in the physics office from 21:00 to 22:00) is false: CL-09 places his bicycle at the stair door at 21:38, CL-10 and CL-11 show cinder, and CL-05 and CL-06 show the chart in the pit. C3's archive claim L-03 is false for the same reason. If players miss CL-09, CL-10 and CL-11 still place the frame key and the cinder on C3; if they miss CL-10, CL-11 and CL-05 still connect C3 to the pit; if they miss CL-12, CL-13 still gives the Monday request and motive.

## 8. Deduction 5 — the 1987 chart is false

CL-03 is the logbook page for 12 March 1987: 'Cloud cover 10/10. Dome not opened. No observation.' The next line reads 'Chart prepared for sponsor, 14 March.' CL-04 is the almanac table headed March 1987: Saturn in Sagittarius, Jupiter in Pisces, with a pencil line under 'Saturn — Sagittarius'. CL-01 and CL-06 show the chart dated 12 March 1987 with Saturn plotted in Leo. CL-12 is C3's letter: he dated the chart 12 March 1987 though the sky was overcast, saw nothing, and copied Saturn from the atlas. EV-01 records the overcast founding night; EV-02 records the chart being handed to the sponsor two days later. F-09 follows. If players miss CL-03, CL-12 is a direct admission; if they miss CL-04, CL-12 still states the Saturn copying; if they miss CL-01, CL-06 has the full chart.

## 9. Deduction 6 — motive

CL-12 says the booklet must not print the chart as a record. CL-13 says C3 asked C1 to wait until after the meet because the closure papers had to be signed first. C1 had already read the logbook on Monday (EV-03); C4 had been asking to photograph the chart; the observatory was closing in the same works that would tear up the track. F-05 follows: C3 hid the chart so the false 1987 date would not be verified before the observatory closed and the club's founding grant was questioned. SEC-04 is the 1987 falsehood; SEC-05 is the removal and the false alibi.

## 10. Deception and false leads

**L-01 (C2).** Claim: 'I was in the dormitory from 21:00 to 22:00 on Tuesday.' Truth reference: F-10, which places C2 on the track from 21:20 to 21:45. Exposure: CL-14 (stopwatch slip 21:20 to 21:45) and CL-08 (C2's own account of seeing the light from the track); C5 also saw her at 21:25 (EV-04). Intent: avoid blame for the coach's ban. SEC-02 and SEC-03 protect the claim. C1 initially believes it. C2 is not the remover; her lie explains why she was on the track.

**L-02 (C3).** Claim: 'I was marking papers in the physics office from 21:00 to 22:00.' Truth reference: F-01, which places C3 in the observatory at 21:35 and at the pit at 21:42. Exposure: CL-09 (bicycle at 21:38), CL-10 (frame key with cinder), CL-11 (cinder shoes). Intent: protect self. SEC-05 protects the claim. C1 initially believes it.

**L-03 (C3).** Claim: 'The founding chart was sent to the district archive for safekeeping.' Truth reference: F-06, which places the chart in the long-jump pit. Exposure: CL-05 (tube in pit), CL-06 (rolled chart), CL-09 (bicycle with tube). Intent: protect self. SEC-09 protects the claim. C2 initially believes it.

**Red herring CL-14.** The stopwatch slip makes C2 look like the person on the stairs. Herring compatibility: C2 was on the track at 21:20 to 21:45 but never entered the observatory; the slip places her at the 200m mark while CL-08 and CL-09 place the figure at the stair door. Cross-checks CL-08 and CL-09 resolve it.

**Red herring CL-07.** C5's dawn account makes him look like the hider. Herring compatibility: C5 covered the tube at 06:10, but the tube lay under cinder raked the night before; EV-07 places the hiding at 21:42, and CL-05 and CL-06 show the chart was already in the tube. Cross-check CL-05 resolves it.

No conclusion depends on coincidence. The 21:35 sighting, the bicycle, the cinder on the key and shoes, the torn corner and the letter each have a separate route; the red herrings are resolved by cross-checks, not by a lucky guess.

## 11. What the players choose to make public

The truth is fixed before ST-04; the ending is chosen by the public statement. At the end of ST-04, each player marks a publication slip with items A (the 1987 chart finding), B (C3's name as responsible) and C (the petition against the demolition). The DM records the public statement as the set of items marked by at least three of the five players, and records P_CHART, P_NAMES and P_TRACK. If no slips are collected, the statement is empty: P_CHART = no, P_NAMES = no, P_TRACK = no.

- **END-01, The Full Ledger (priority 1):** P_CHART = yes and P_NAMES = yes. The chart finding and C3's name are made public. C1's OBJ-01 and C2's OBJ-03 succeed. C1 and C2 are the fixed winners. C4's OBJ-07 fails because C3 is named; C3's OBJ-05 and C5's OBJ-09 fail because the finding is published. Secondary objectives OBJ-02, OBJ-04, OBJ-06, OBJ-08 and OBJ-10 are settled separately from the ST-04 record.
- **END-02, The Quiet Correction (priority 2):** P_CHART = yes and P_NAMES = no. The finding is published without C3's name. C1's OBJ-01 and C4's OBJ-07 succeed. C1 and C4 are the fixed winners. C2's OBJ-03 fails because C3 is not named; C3's OBJ-05 and C5's OBJ-09 fail because the finding is published.
- **END-03, The Last Notice (priority 3, fallback):** P_CHART = no, regardless of P_NAMES or P_TRACK. The chart finding is not published. C3's OBJ-05 and C5's OBJ-09 succeed. C3 and C5 are the fixed winners. C1's OBJ-01 and C4's OBJ-07 fail; C2's OBJ-03 fails because the finding is not published.

The fixed winners agree with the player-success policy in host §7.2 for every terminal state. Secondary objectives OBJ-02, OBJ-04, OBJ-06, OBJ-08 and OBJ-10 are settled in host §7.3 and do not create winners.

## 12. Fair-play audit

Every necessary premise has a clue route obtainable before ST-04 and a fallback on a separate route.

| necessary premise | primary clue and route | fallback and route |
|---|---|---|
| The chart left the frame | CL-02, public frame inspection | CL-01, torn corner under the backing; CL-06, recovered chart |
| The chart is in the long-jump pit | CL-05, public pit search and EV-10 | CL-07, C5's account; CL-06, chart in tube |
| The removal time is 21:35 | CL-08, ask C2; CL-09, ask C4 | CL-09, C4's window account; CL-14, C2's slip by trade |
| C3 removed the chart | CL-09, C4's account; CL-10, desk search; CL-11, shoes | CL-11 or CL-13; CL-12, letter |
| The 1987 chart is false | CL-03, logbook; CL-04, almanac | CL-12, letter admission |
| The motive is to stop verification | CL-12, letter; CL-13, C1's account | CL-13; CL-12 |
| C2's alibi is false | CL-14, stopwatch slip by trade | CL-08, C2's own sighting |
| C3's alibi and archive claim are false | CL-09, CL-10, CL-11, CL-05, CL-06 | CL-10, CL-11, CL-06 |
| The ending and winners | OBJ-01 to OBJ-10 and END-01 to END-03, ST-04 public statement | END-03 unconditional fallback |

No essential conclusion relies on inaccessible evidence. CL-12 is in a locked drawer, but CL-13 is C1's testimony and CL-03/CL-04 are public at ST-01. CL-14 requires a trade with C2, but CL-08 and CL-09 are available without it. CL-07, CL-08, CL-09 and CL-13 are private testimonies, but each has a public or second-witness fallback. The only ambiguities are the two red herrings, and both have cross-checks in the clue system.

---

# Stage 7 — Mandatory Consistency QA

## 7.1 K1–K17 evidence table

| check | result | evidence | action |
|---|---|---|---|
| K1 | PASS | CFT F-01 to F-10; host §1.1 quotes F-01 verbatim and host §1.2 copies F-01 to F-10 verbatim; solution §3 repeats the same facts; booklet private_information rows C1 F-04/F-09, C2 F-07/F-10/L-01, C3 F-01/F-05, C4 F-07/F-04, C5 F-06/F-09/F-07 all trace to CFT rows; every card supports_fact resolves to F-01 to F-10 or an OBJ. No second truth appears. | — |
| K2 | PASS | CFT F-07 Tuesday 16 June 1998, 21:35; EV-04 21:35, EV-05 21:36, EV-06 21:38, EV-07 21:42; booklet C2 alibi 21:00 to 22:00 is L-01, booklet C3 alibi 21:00 to 22:00 is L-02; cards CL-08 and CL-09 state 21:35 and 21:38, CL-14 states 21:20 to 21:45; host §1.2 and §5 and solution §2 use the same clock. | — |
| K3 | PASS | CFT F-06; EV-05 to EV-08 and EV-10; CL-01 torn corner, CL-02 empty frame, CL-05 tube, CL-06 chart, CL-10 frame key with cinder, CL-11 shoes with cinder and lime; host §5 and solution §5 and §7 reconstruct the same movement: frame to tube to bicycle to pit to rake. No stray trace. | — |
| K4 | PASS | Backstory EV-01 to EV-09 is strictly chronological: 12 Mar 1987 20:00, 14 Mar 1987 16:00, 15 Jun 1998 16:30, 16 Jun 1998 21:35, 21:36, 21:38, 21:42, 17 Jun 1998 06:10, 07:40. In-game EV-10 to EV-12 follow ST-02 and ST-03. Host §3 sums 30 + 40 + 40 + 40 = 150, matching IN `playtime_minutes`. Solution §2 follows the same order. | — |
| K5 | PASS | EV-04 participants C2 on the track with C4 and C5 observing from the newspaper office and equipment shed; EV-05 C3 at the observatory; EV-06 C3 at the stair door with C4 and C5 observing; EV-07 C3 at the pit; EV-08 C5 at the pit; EV-09 C1 and C4 at the observatory. CL-05, CL-06, CL-07 place the tube at the long-jump pit; CL-10 and CL-12 in C3's desk; CL-11 by the physics office door. Booklet C2 alibi L-01 and C3 alibi L-02 are registered false claims; host §2 initial positions match. | — |
| K6 | PASS | C1 to C5 registry; 20 directed REL rows; each booklet has exactly four outgoing rows: C1 to C2/C3/C4/C5, C2 to C1/C3/C4/C5, C3 to C1/C2/C4/C5, C4 to C1/C2/C3/C5, C5 to C1/C2/C3/C4. Reverse edges match. Rows with knows_true_nature = no are withheld behind CL-09, CL-14, CL-05, ST-02 or ST-03; host §1.3 agrees. | — |
| K7 | PASS | CFT §13 matrix compared with each booklet section 7: C1 known F-04/F-08/F-09, unknown F-10/L-01/L-02/L-03, inference F-01/F-02/F-03/F-05/F-06/F-07; C2 known F-07/F-08/F-10/L-01, unknown F-04/F-09/L-02/L-03, inference F-01/F-02/F-03/F-05/F-06; C3 known F-01 to F-09 plus L-02/L-03, unknown L-01, inference F-10; C4 known F-04/F-07/F-08, unknown F-10/L-01/L-02/L-03, inference F-01/F-02/F-03/F-05/F-06/F-09; C5 known F-06/F-07/F-08/F-09/F-10, unknown F-04/L-01/L-02/L-03, inference F-01/F-02/F-03/F-05. Host §1.3 copies the matrix. Every K has a source, every U a reason, every I a clue. | — |
| K8 | PASS | F-01 text appears in no booklet; C3 booklet carries F-01 only as an ID in private_information and must_conceal with partial knowledge. Public identities and opening lines contain no must_conceal content. Booklets do not name other holders' secrets: C1 does not name C2's night practice or C5's tube; C2 does not name C5's tube; C3 does not name C2's night practice; C4 does not name C5's tube; C5 does not name C2's stopwatch. All card_text restates observable_layer only: CL-01 to CL-14 contain no conclusion, CFT ID or DM flag. Host read-aloud instructions release only card_text. | — |
| K9 | PASS | CFT CL available_at_stage: ST-01 opens CL-01 to CL-04; ST-02 opens CL-05 to CL-08; ST-03 opens CL-09 to CL-12; ST-04 opens CL-13 and CL-14. Host §3 and §4 match by clue_id, trigger_condition and accessible_to. Booklets' opening known lists use no locked K:CL source; C1's F-09 is K:EV-03, not K:CL-03. Actual receipts are recorded by the DM after stage and trigger. | — |
| K10 | PASS | L-01 speaker C2, claim dormitory 21:00 to 22:00, truth_ref F-10, exposed_by CL-08 and CL-14; L-02 speaker C3, claim physics office 21:00 to 22:00, truth_ref F-01, exposed_by CL-09, CL-10 and CL-11; L-03 speaker C3, claim archive, truth_ref F-06, exposed_by CL-05, CL-06 and CL-09. Booklet C2 alibi points to L-01; booklet C3 alibi points to L-02; SEC-02 and SEC-05 protect the alibis; SEC-09 protects L-03. Host §1.5 and solution §10 preserve attribution. | — |
| K11 | PASS | CL-07 and CL-14 are the only red herrings. CL-07 herring_compatibility explains C5's dawn covering versus the night hiding; CL-14 herring_compatibility explains C2 on the track versus the stair door. Cross-checks CL-05 and CL-08/CL-09 resolve them. Reliability count: 1 misleading (CL-14), 0 deliberately_false, 2 incomplete (CL-08, CL-13), 11 reliable; misleading plus deliberately_false is 1 of 14, below one third. At least one clue is fully reliable. Solution §10 explains both. | — |
| K12 | PASS | F-01 to F-08 coverage: F-01 CL-01/03/04/05/06/12; F-02 CL-09/10/11/13; F-03 CL-09/10/11; F-04 CL-01/02; F-05 CL-12/13; F-06 CL-05/06/07/10/11; F-07 CL-08/09/14; F-08 CL-02. Every essential clue has a fallback_clue_id and two independent routes: for example CL-05 public pit and CL-07 C5; CL-09 C4 and CL-08 C2; CL-10 public desk and CL-11 shoes; CL-12 public drawer and CL-13 C1. Host §4 and solution §12 list the routes. | — |
| K13 | PASS | Solution §2 to §9 states the truth, party, motive, method, time, place and order; §4 to §9 explain CL-01 to CL-14; §10 explains L-01 to L-03 and both red herrings; §12 maps every necessary premise to a clue route and fallback. Every deduction cites obtainable evidence. | — |
| K14 | PASS | Names, IDs, relationships, times, claims, release rules and objective tests compared: C1 to C5 in host §1.2 and booklets; 20 REL rows and four outgoing rows per booklet; SEC-01 to SEC-09 in host §1.5 and booklets; OBJ-01 to OBJ-10 in host §7.3 and booklets; CL-01 to CL-14 in host §4 and cards; ST-01 to ST-04 in host §3. DM-only truth, triggers and settlement stay out of player copies. | — |
| K15 | PASS | Booklet accounts compared with solution: C1 F-04/F-09 and Monday request match solution §4 and §8; C2 F-07/F-10 and alibi match solution §6 and §10; C3 F-01/F-05 and 1987 background match solution §3, §8 and §9; C4 F-07/F-04 and bicycle sighting match solution §6 and §7; C5 F-06/F-09/F-07 and dawn account match solution §5 and §8. Differences are explained by L-01, L-02, L-03 and SEC-01 to SEC-09. | — |
| K16 | PASS | END-01 priority 1 requires P_CHART yes and P_NAMES yes; END-02 priority 2 requires P_CHART yes and P_NAMES no; END-03 priority 3 is unconditional P_CHART no. Triggers use the recorded ST-04 public statement, not an END-judged objective. OBJ-01 to OBJ-10 are all judged at ST-04 with binary tests and absent-record handling. Fixed winners C1/C2, C1/C4, C3/C5 agree with the primary-objective policy in host §7.2 for every terminal state. Host §7.3 has one row per objective. | — |
| K17 | PASS | IN `theme_items` lists Running Track, Star Chart, Forgiveness; TA has three structural rows: Running Track via CL.trigger_condition, Star Chart via F-09, Forgiveness via END.trigger_conditions. Host §1.4 copies TA; CL-05/06/07/14 use the track; CL-01/03/04/06/12 and solution §8 use the star chart; END-01/02/03 and solution §11 use the public-statement choice. All three have concrete roles. | — |

**Stage 7 result:** all 17 checks PASS. No repair round was required. The table is DM-only and precedes the game output.

## 7.2 Input Constraint Map gate results

| id | constraint | result | concrete evidence |
|---|---|---|---|
| IC-01 | Fixed theme set: Running Track, Star Chart, Forgiveness | PASS | CFT §14 TA has all three; host §1.4 copies them; Running Track in CL-05/06/07/14 and EV-04/07/08; Star Chart in F-09 and CL-01/03/04/06/12; Forgiveness in END-01/02/03 and ST-04. |
| IC-02 | Five players, one role per seat | PASS | C1 to C5; five booklets with `player_seat` 1 to 5; host cover `player_count` 5. |
| IC-03 | Southern-China provincial boarding high-school setting in the seven days before the meet | PASS | F-08 Qingnan Provincial Boarding High School; EV locations Science Building, rooftop observatory, cinder track, long-jump pit, physics office, newspaper office, equipment shed; host cover and §2; booklet backgrounds. |
| IC-04 | Campus mystery with emotional core and fair-play reconstruction | PASS | F-01 is a campus removal with an emotional record motive; clue routes CL-01 to CL-14 and solution §4 to §9 reconstruct fairly; tone is elegiac. |
| IC-05 | Restrained, elegiac tone; no gore, comic relief or shouting matches | PASS | Card_text is observational and quiet; host §2 narration points and closing_points are restrained; solution §10 to §11 avoids gore and comedy; accusations are recorded, not shouted. |
| IC-06 | Medium difficulty | PASS | 14 clues; 3 registered lies; 2 red herrings; every essential clue has a fallback; cross-checks CL-04/06, CL-08/09, CL-09/10, CL-12/13; solution §4 to §9 gives a multi-step but clue-supported chain. |
| IC-07 | Supernatural false | PASS | F-06 uses a brass key, mailing tube, cinder and rake; EV-05 to EV-07 are physical; CL-05, CL-06, CL-10, CL-11 are physical traces; no supernatural, paranormal or science-fictional mechanism. |
| IC-08 | Playtime 150 minutes | PASS | Host §3: ST-01 30 + ST-02 40 + ST-03 40 + ST-04 40 = 150; IN `playtime_minutes` 150. |
| IC-09a | Forbidden: graphic violence or detailed description of physical injury | PASS | Sections reviewed: CFT §4 to §16, booklets C1 to C5, cards CL-01 to CL-14, host §0 to §8, solution §1 to §12. No fight, wound, blood or injury description; the only physical traces are cinder, lime, torn paper, a key and shoes. |
| IC-09b | Forbidden: supernatural, paranormal or science-fictional explanations | PASS | Sections reviewed as above. F-06 and solution §5 to §7 use only keys, paper, cinder, rakes, a bicycle and a mailing tube; astronomy is the club's ordinary subject, not a paranormal device. |
| IC-09c | Forbidden: suicide, self-harm or terminal illness as a plot device | PASS | Sections reviewed as above. No character is ill, injured or self-harming; the 1987 event is an overcast night and a false chart; C3's motive is the club's record and grant. |
| IC-09d | Forbidden: romantic relationships between staff and students | PASS | Sections reviewed as above. C3 is teacher and advisor; C1, C2 and C4 are students; relationships are professional, mentor, journalistic or custodial. C5 is a colleague. No romance appears in REL, booklets, cards, host or solution. |
| IC-09e | Forbidden: coincidence as the resolution of the central question | PASS | Solution §4 to §9 resolves each element by a clue route; §10 resolves the two red herrings by cross-check; §12 maps every premise to a primary route and fallback. The 21:35 sighting and the bicycle are designed witness observations, not chance. |
| IC-10a | Each theme item structural; at least two load-bearing in mechanism, clue system or solution | PASS | TA all three are `is_structural = yes`: Running Track in CL.trigger_condition (clue system), Star Chart in F-09 (motive and solution), Forgiveness in END.trigger_conditions (solution and ending). Running Track and Star Chart are load-bearing in the clue system and solution. |
| IC-10b | End on what players choose to make public, not only on identifying a culprit | PASS | ST-04 public statement with items A, B and C; host §7.2 majority rule; END-01, END-02 and END-03 selected by P_CHART and P_NAMES; solution §11 explains each ending. |
| IC-10c | Every player has a personal objective that can succeed or fail independently | PASS | OBJ-01 to OBJ-10; one primary per character: OBJ-01 C1, OBJ-03 C2, OBJ-05 C3, OBJ-07 C4, OBJ-09 C5; separate secondary objectives OBJ-02, OBJ-04, OBJ-06, OBJ-08, OBJ-10; host §7.3 has a separate row and evidence rule for each. |
| IC-11 | Constraints coexist | PASS | Stage 0 and the full package show no conflict: five seats fit the five roles; the fixed themes are structural; the exclusions are absent; the special clauses are met. |

**Input gate result:** every Stage 0 map entry PASS. **Release gate:** all 17 K checks PASS and every Input Constraint Map entry PASS; the package is released.

**Language and audience check:** all generated game artifacts and QA evidence are in English; template field names, CFT IDs and controlled vocabulary are unchanged. The CFT, digest, QA table, clue metadata, host guide and solution are DM-only. Booklets are distributed one per seat; cards are distributed as card_text only; the public notice and public briefing are the only shared player materials.
