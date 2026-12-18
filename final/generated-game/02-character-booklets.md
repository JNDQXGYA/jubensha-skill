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

