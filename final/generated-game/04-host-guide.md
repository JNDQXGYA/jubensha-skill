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

