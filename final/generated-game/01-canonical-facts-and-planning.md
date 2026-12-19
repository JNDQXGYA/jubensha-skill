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

