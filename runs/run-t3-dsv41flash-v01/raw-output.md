# Stage 0 — Input Parsing and Validation

## Normalised Input

| field | submitted value | normalised value | notes |
|---|---|---|---|
| `theme_items` | Running Track; Star Chart; Forgiveness | Running Track; Star Chart; Forgiveness | Fixed three-item set supplied exactly; no substitution. |
| `players` | 6 | 6 | Allowed value; six seats C1–C6. |
| `setting` | A remote island astronomy retreat with an outdoor running circuit, temporarily isolated during a storm. The setting permits a limited supernatural phenomenon but otherwise follows consistent physical rules. | Same | Fits a closed-circle island setting; one bounded supernatural rule allowed. |
| `genre` | speculative mystery and interpersonal drama | Same | Mystery plus interpersonal drama; no genre contradiction. |
| `tone` | Unsettling, emotionally serious and tense, with moments of empathy rather than horror spectacle. | Same | Restrained, non-graphic, empathy-bearing. |
| `difficulty` | hard | hard | Requires cross-checking two evidence routes and defeating a registered alibi. |
| `supernatural` | true | true | Permission for exactly one stated rule, demonstrated before use. |
| `playtime_minutes` | 120 | 120 | Stage durations 25 + 30 + 30 + 35 = 120. |
| `forbidden_elements` | time travel or retrospective alteration of established facts; amnesia as a convenient explanation for missing information; a supernatural revelation that directly announces the final answer; puzzles requiring external astronomical data or specialist knowledge; graphic violence | Same | Five separate exclusions mapped individually. |
| `special_requirements` | Use exactly one clearly stated supernatural rule and demonstrate its limits to players before any deduction depends on it. Provide two distinct obtainable evidence routes to the main conclusion, with neither route depending on DM-only facts. Give all six characters individually adjudicable personal objectives and a meaningful contribution, include at least two reachable endings, and give the DM explicit rules for simultaneous or conflicting ending triggers. Keep the central truth fixed across all endings and fit the intended rounds, final accusation and adjudication into 120 minutes. | Same | Split into seven enforceable clauses. |

Validation result: all required fields present; no unknown fields; no duplicates; no ambiguity; no invalid values. No optional field required a default. Playtime is feasible (120 minutes exactly). Constraints are mutually compatible: a bounded supernatural rule is permitted by `supernatural = true`, and the single rule is not time travel, not amnesia, and does not announce the answer.

## Input Constraint Map

| rule ID | constraint | source | intended evidence |
|---|---|---|---|
| IC-01 | Running Track is used structurally | `theme_items` item 1 | TA row 1; F-12; EV-06; CL-04, CL-10, CL-13; host §1.4 and §4. |
| IC-02 | Star Chart is used structurally | `theme_items` item 2 | TA row 2; F-06, F-10; CL-07, CL-09, CL-15; host §1.4. |
| IC-03 | Forgiveness is used structurally | `theme_items` item 3 | TA row 3; OBJ-08; END-02 trigger and closing points; host §1.4 and §7. |
| IC-04 | Exactly six player seats | `players` | C1–C6 registry; six booklets; host `player_count = 6`; six columns in K. |
| IC-05 | Remote island astronomy retreat with outdoor running circuit, storm-isolated | `setting` | F-08; EV locations (Meridian Room, Upper Gallery, Lantern Loop, Retreat Lodge, Chart Cabinet); host cover and §2. |
| IC-06 | Speculative mystery and interpersonal drama | `genre` | F-01; F-11 bounded rule; booklets' personal stakes; host §0 and §1. |
| IC-07 | Unsettling, emotionally serious, tense, empathy rather than horror spectacle | `tone` | Card texts avoid gore and jokes; host §2 opening narration and §7 closing points. |
| IC-08 | Hard difficulty | `difficulty` | Two evidence routes, one incomplete echo, one registered alibi, 16 clues with cross-checks; host §6 hints via fallbacks. |
| IC-09 | Supernatural permitted, one rule only | `supernatural` | F-11 exactly one rule; F-06 is physical; no second supernatural device. |
| IC-10 | 120 minutes | `playtime_minutes` | ST-01 25 + ST-02 30 + ST-03 30 + ST-04 35 = 120; host §3. |
| IC-11 | No time travel or retrospective alteration | `forbidden_elements` item 1 | F-11 states "cannot change what happened"; solution and host never reverse events. |
| IC-12 | No amnesia as a convenient explanation | `forbidden_elements` item 2 | No memory-loss condition; C1's echo is remembered and demonstrated, not forgotten; solution relies on documents and records. |
| IC-13 | No supernatural revelation that directly announces the final answer | `forbidden_elements` item 3 | CL-11 echo gives an argument and motive only; it never names the brake lever or the act; method needs CL-06, CL-14 and CL-10. |
| IC-14 | No external astronomical data or specialist knowledge | `forbidden_elements` item 4 | CL-07/CL-09 are self-contained plate comparisons; no star names, coordinates or calculations are required. |
| IC-15 | No graphic violence | `forbidden_elements` item 5 | F-04 and CL-05 describe a fall and injury in restrained terms; no gore, torture or graphic wounds. |
| IC-16 | Exactly one clearly stated supernatural rule | `special_requirements` clause 1 | F-11; CL-02; host §1.2 and §3. |
| IC-17 | Demonstrate the rule's limits before any deduction depends on it | `special_requirements` clause 1 | EV-10 at ST-01 before CL-11 release in ST-02; host §3 and §4. |
| IC-18 | Two distinct obtainable evidence routes to the main conclusion; neither DM-only | `special_requirements` clause 2 | Route A: CL-11 + CL-15 + CL-08/CL-09; Route B: CL-10 + CL-13 + CL-14 + CL-03 + CL-06; both in player-accessible clues. |
| IC-19 | Six individually adjudicable personal objectives and meaningful contribution | `special_requirements` clause 3 | OBJ-01…OBJ-12, one primary per seat; settlement table host §7.3; each character has a clue or checkpoint role. |
| IC-20 | At least two reachable endings | `special_requirements` clause 4 | END-01, END-02, END-03; reachable state examples in host §7.1 and solution §6. |
| IC-21 | Explicit rules for simultaneous or conflicting ending triggers | `special_requirements` clause 5 | END priority 1, 2, 3; lowest priority wins; END-03 unconditional fallback; host §7.1–§7.2. |
| IC-22 | Central truth fixed across endings | `special_requirements` clause 6 | F-01…F-08 unchanged in all END rows; endings vary consequences only. |
| IC-23 | Fit rounds, final accusation and adjudication into 120 minutes | `special_requirements` clause 7 | ST-01–ST-04 include briefing, three investigation rounds, final accusation in ST-04, settlement and announcement in ST-04; total 120. |

# Stage 1 — Canonical Facts Table (CFT)

## CFT Header

- CFT version: v1.0
- Frozen: 18 December 2026
- Pre-prose gates V1–V16 pass date: 18 December 2026
- Sole authority: this table. All later documents cite these IDs.
- DM-only: this table is never placed in a player booklet.

## §4 Global Facts (GF)

| fact_id | field | value | source |
|---|---|---|---|
| F-01 | `central_truth` | At 21:40 Friday, Dr. Adrian Voss released the Meridian Room's drum brake, striking Dr. Ilse Marrow and causing her fatal fall, to hide his falsified star chart and the cover-up of June Alder's death. | design |
| F-02 | `responsible_party` | C2 | design |
| F-03 | `responsible_party_type` | person | design |
| F-04 | `affected_target` | Dr. Ilse Marrow, struck by the rotating star-chart drum and thrown from the chart platform, suffering a fatal head injury. | design |
| F-05 | `motive` | To prevent Dr. Ilse Marrow from announcing at the 22:00 session that Voss had recut the Kestrel Proper Motion star-chart plate and had helped conceal June Alder's death five years earlier. | design |
| F-06 | `method` | Voss pulled the manual release lever on the meridian drum brake while Marrow stood on the chart platform; the counterweight turned the drum into her path and she fell. | design |
| F-07 | `incident_time` | Friday, 14 November, 21:40. | design |
| F-08 | `incident_location` | Meridian Room, Kestrel Point Observatory, Kestrel Isle. | design |
| F-09 | `supporting_fact_june_alder_cover_up` | Five years earlier, on 3 May, June Alder fell from the Upper Gallery during an argument with Voss; Marrow and Voss carried her to the Lantern Loop and reported her death as a running accident. | design |
| F-10 | `supporting_fact_recut_plate` | The Kestrel Proper Motion star-chart plate on display in the Meridian Room was recut to hide a calibration error; the original plate is stored in the chart cabinet. | design |
| F-11 | `supporting_fact_meridian_echo_rule` | Within the Meridian Room, each lightning flash replays once the last 60 seconds of speech spoken in that room since the previous flash; it carries sound only, no images, and cannot change what happened. | design |
| F-12 | `supporting_fact_north_gate_crossings` | Voss crossed the Lantern Loop's north gate at 21:36 and 21:51 on 14 November, as recorded by the gate timing post. | design |

## §5 Events (EV)

| event_id | scope | event_time | event_location | participants | observable_action | observable_by | establishes | branch_effect |
|---|---|---|---|---|---|---|---|---|
| EV-01 | backstory | 3 May, 21:20 | Upper Gallery | C2, June Alder (NPC) | June Alder points at a star-chart plate and speaks to Voss; Voss grips her wrist. | C2 | F-09, F-10 | — |
| EV-02 | backstory | 3 May, 21:32 | Upper Gallery | C2, June Alder (NPC) | June Alder falls backward over the gallery rail to the floor below. | C2 | F-09 | — |
| EV-03 | backstory | 3 May, 21:50 | Lantern Loop, north straight | C2, Marrow (NPC), June Alder (NPC) | Voss and Marrow carry June Alder onto the track and lay her beside the north straight. | C2 | F-09 | — |
| EV-04 | backstory | 3 May, 22:10 | Chart Cabinet | Marrow (NPC) | Marrow removes the original star-chart plate from the display and locks it in the chart cabinet. | none | F-10 | — |
| EV-05 | backstory | 14 November, 20:50 | Meridian Room | Marrow (NPC) | Marrow places the original plate and June Alder's letter on the chart desk. | none | F-09, F-10 | — |
| EV-06 | backstory | 14 November, 21:36 | Lantern Loop, north gate | C2, C4 | Voss, in a navy retreat jacket, crosses the north gate and enters the Meridian Room service door; C4 watches from the track. | C4, C2 | F-12 | — |
| EV-07 | backstory | 14 November, 21:40 | Meridian Room | C2, Marrow (NPC) | Voss pulls the manual brake lever; the star-chart drum turns and Marrow falls from the chart platform. | C2 | F-01, F-02, F-03, F-04, F-05, F-06, F-07, F-08 | — |
| EV-08 | backstory | 14 November, 21:42 | Meridian Room | C1, C2, Marrow (NPC) | Lightning; the room replays the last 60 seconds of speech: Marrow says "You recut the plate, Adrian. Tonight I tell the Alders everything"; Voss replies "Then the record stays closed." | C1 | F-05 | — |
| EV-09 | backstory | 14 November, 21:43 | Meridian Room | C1, Marrow (NPC) | C1 enters the Meridian Room and finds Marrow at the foot of the chart platform; he calls the others. | C1, public | F-08 | — |
| EV-10 | in_game | ST-01, 22:18 | Meridian Room | C1, C2, C3, C4, C5, C6 | At the DM's instruction, C5 and C3 speak test lines in the Meridian Room; lightning replays only the last 60 seconds of speech; a corridor line is not replayed. | public | F-11 | Public confirmation of the Echo's limits; suspicion may shift. |
| EV-11 | in_game | ST-02, 22:45 | Meridian Room | C1, C3, C5 | C5 pulls the brake lever with the pin removed; the drum turns under its counterweight; the lever springs back. | public | F-06 | Brake mechanism becomes public evidence; C5's standing may change. |
| EV-12 | in_game | ST-03, 23:10 | Retreat Lodge | C4, C1, C2, C3, C5, C6 | C4 lays June Alder's letter on the table and states he is her brother. | public | F-09, F-10 | June Alder's family connection becomes public; alliances may shift. |

## §6 Characters (C)

### 6.1 Character Registry

| character_id | name | public_identity | one_line_role | role_tag | objective_ids | secret_ids |
|---|---|---|---|---|---|---|
| C1 | Elin Marsh | The observatory's archivist and retreat coordinator; she keeps the chart cabinet, guest records and retreat files. | Holds the archive keys and the original records. | witness / archivist | OBJ-01, OBJ-02 | SEC-01, SEC-02 |
| C2 | Dr. Adrian Voss | Deputy director of Kestrel Point Observatory and leader of the Kestrel Proper Motion survey. | Controls the survey records and the retreat's data session. | suspect / authority | OBJ-03, OBJ-04 | SEC-03, SEC-04 |
| C3 | Mira Chen | The retreat's running coach and physiotherapist; she leads the Lantern Loop sessions. | Knows the running circuit and June Alder's training record. | witness / coach | OBJ-05, OBJ-06 | SEC-05 |
| C4 | Jonah Alder | A visiting science writer covering the observatory's survey. | Is searching for the truth about June Alder. | outsider / witness | OBJ-07, OBJ-08 | SEC-06, SEC-07 |
| C5 | Elias Rook | The observatory's instrument mechanic and custodian; he maintains the meridian drum and the track lights. | Holds the maintenance keys and knows the brake mechanism. | witness / mechanic | OBJ-09, OBJ-10 | SEC-08 |
| C6 | Dr. Simone Hart | The retreat's counselor and ethics lecturer; she leads the evening reflection. | Holds the confidential review of June Alder's death. | authority / counselor | OBJ-11, OBJ-12 | SEC-09, SEC-10 |

### 6.2 Relationship Edges

| from | to | public_relation | true_relation | knows_true_nature | tension |
|---|---|---|---|---|---|
| C1 | C2 | Colleagues at the observatory | C1 typed the false accident report Voss helped create | no | The unsigned accident report in C1's archive |
| C2 | C1 | Colleagues at the observatory | Voss depends on C1's archive to keep the old report closed | yes | The archive key C1 holds |
| C1 | C3 | Staff colleagues | C3 was June Alder's teammate and has asked C1 for the old file | yes | The locked file C3 keeps requesting |
| C3 | C1 | Staff colleagues | C1 controls the archive C3 needs | yes | The archive key C1 will not lend |
| C1 | C4 | Archivist and visiting writer | C1 quietly gave C4 archive access the night before | yes | The after-hours archive log C1 left unsigned |
| C4 | C1 | Visitor and archivist | C1 gave him archive access; he has not told her why he wanted it | yes | The favor C1 did without asking why |
| C1 | C5 | Archivist and mechanic | C5 saw C1 with the old plate out of place | no | The spare key C5 keeps |
| C5 | C1 | Mechanic and archivist | C5 saw C1 with the old plate; he has not asked | yes | The plate C5 saw on C1's desk |
| C1 | C6 | Coordinator and counselor | C6 signed the closed review C1 typed | yes | The review C1 typed and C6 signed |
| C6 | C1 | Counselor and coordinator | C6 knows C1 typed the report and kept the file | yes | The file C1 kept after the review |
| C2 | C3 | Deputy director and coach | C3 keeps asking about June's death; Voss wants her quiet | yes | C3's repeated request for June's file |
| C3 | C2 | Coach and deputy director | C3 believes Voss knows more about June's fall | no | The answer Voss gives every time she asks |
| C2 | C4 | Deputy director and visiting writer | Voss does not know C4 is June's brother | no | C4's questions about the 3 May accident |
| C4 | C2 | Writer and deputy director | C4 came to expose whoever concealed June's death | no | The name Voss will not say |
| C2 | C5 | Deputy director and mechanic | Voss knows C5 left the service door unlatched and can blame him | yes | The unlatched service door C5 mentioned |
| C5 | C2 | Mechanic and deputy director | C5 is loyal to Voss but fears the brake inspection | no | The maintenance log Voss signed |
| C2 | C6 | Deputy director and counselor | Voss and C6 closed the review together | yes | The review both signed |
| C6 | C2 | Counselor and deputy director | C6 knows Voss asked her to close the review | yes | The request Voss made five years ago |
| C3 | C4 | Coach and visiting writer | C3 told a visiting writer where the old accident happened | no | The track map C3 drew for him |
| C4 | C3 | Writer and coach | C4 asked C3 about June's training; C3 still thinks he is only a writer | yes | The questions he asks about June's shoes |
| C3 | C5 | Coach and mechanic | C3 needs C5 to fix the track lights; C5 knows she runs at night | yes | The north gate light C5 has not fixed |
| C5 | C3 | Mechanic and coach | C5 saw C3 on the track after curfew | yes | The curfew C3 breaks |
| C3 | C6 | Coach and counselor | C3 blames C6 for closing June's case | yes | The closed review C6 signed |
| C6 | C3 | Counselor and coach | C6 knows C3 was June's teammate and has never forgiven her | yes | The apology C6 never made |
| C4 | C5 | Writer and mechanic | C4 asked C5 about the service door; C5 answered too quickly | yes | The service door C5 says he locked |
| C5 | C4 | Mechanic and writer | C5 saw C4 on the track at 21:36 but said nothing | yes | The figure C5 saw on the north straight |
| C4 | C6 | Writer and counselor | C4 is June's brother; he has not told C6 | yes | The letter C4 keeps in his jacket |
| C6 | C4 | Counselor and writer | C6 knows C4 is June's brother and wants to protect him from the review | yes | The apology C6 owes June's family |
| C5 | C6 | Mechanic and counselor | C5 resents C6 for closing the review | yes | The review C6 closed |
| C6 | C5 | Counselor and mechanic | C6 knows C5 left the door unlatched and said nothing | yes | The door C5 left open |

## §7 Secrets (SEC)

| secret_id | holder | content | secret_type | kept_from | exposure_consequence | revealed_at | protects |
|---|---|---|---|---|---|---|---|
| SEC-01 | C1 | She typed the accident report that called June Alder's death a running accident and kept the unsigned original. | actively_hidden | public | The archived original becomes evidence of her role; her testimony is attacked and the archive post is lost. | ST-03 | L-02 |
| SEC-02 | C1 | She gave C4 after-hours access to the chart cabinet the night before the retreat. | actively_hidden | public | C1's access log becomes evidence that the archive was opened; C4's route is challenged. | ST-02 | F-10 |
| SEC-03 | C2 | He pulled the meridian brake lever at 21:39, causing Marrow's fatal fall. | actively_hidden | public | The alibi collapses and the public case against him completes. | never | L-01 |
| SEC-04 | C2 | He recut the Kestrel Proper Motion plate five years ago and helped report June Alder's death as a running accident. | actively_hidden | public | The motive and the old cover-up become public. | never | L-02 |
| SEC-05 | C3 | She kept June Alder's training log showing June did not run on 3 May. | actively_hidden | public | Her coaching post is questioned and the log becomes evidence. | ST-02 | F-09 |
| SEC-06 | C4 | He is June Alder's brother and came to the retreat to find who concealed her death. | actively_hidden | public | His testimony is treated as revenge and he is accused of trespassing. | ST-03 | F-09 |
| SEC-07 | C4 | He was on the track at 21:36 and saw a hooded figure enter the service door. | actively_hidden | public | He is blamed for breaking curfew and his sighting is discounted. | ST-03 | F-12 |
| SEC-08 | C5 | He left the Meridian Room service door unlatched after his 20:40 inspection. | actively_hidden | public | He is blamed for letting someone in and his job is at risk. | ST-02 | F-06 |
| SEC-09 | C6 | She closed the review of June Alder's death without interviewing the family. | actively_hidden | public | Her professional standing and the retreat's trust break. | ST-03 | L-02 |
| SEC-10 | C6 | She kept a memo saying Marrow asked her to close the review quietly. | actively_hidden | public | The memo becomes evidence that the review was directed. | ST-03 | L-02 |

## §8 Deception Register (L)

| lie_id | speaker | claim | truth_ref | intent | first_told | exposed_by | believed_by |
|---|---|---|---|---|---|---|---|
| L-01 | C2 | I was in the lodge study from 21:20 until 22:00 and never went to the track. | F-12 | avoid_blame | ST-01 | CL-10, CL-13, CL-14 | C6 |
| L-02 | C2 | June Alder slipped on the wet track during a night run; her death was an accident. | F-09 | protect_self | ST-01 | CL-08, CL-09, CL-13, CL-15, CL-16 | C5 |

## §9 Objectives (OBJ)

| objective_id | holder | text | priority | success_criteria | judged_at | conflicts_with |
|---|---|---|---|---|---|---|
| OBJ-01 | C1 | Put the original plate and June Alder's letter into the public record. | primary | At final settlement, the DM checks the ST-03 public-record entry: if END-01 is selected and both CL-09 and CL-08 were publicly presented by the end of ST-03, achieved; if END-01 is not selected or either was not presented, unmet. | END-01 | OBJ-03, OBJ-04 |
| OBJ-02 | C1 | Make sure someone other than myself reads the original plate inventory aloud. | secondary | At the ST-04 checkpoint, the DM records whether a player other than C1 has publicly read from CL-09 or quoted its inventory line; if yes, achieved; if no record, unmet. | ST-04 | — |
| OBJ-03 | C2 | Keep the group from completing a public case that names me as responsible. | primary | At final settlement, the DM checks the END-01 public-case conditions: if END-03 is selected, the public case is incomplete and the objective is achieved; if any other ending is selected, unmet. | END-03 | OBJ-01, OBJ-05, OBJ-07, OBJ-11 |
| OBJ-04 | C2 | Keep the recut plate's origin from being publicly attributed to me by ST-03. | secondary | At the ST-03 checkpoint, the DM records whether any player has publicly stated that C2 recut the Kestrel Proper Motion plate; if no such statement is recorded, achieved; if one is recorded, unmet. | ST-03 | OBJ-01 |
| OBJ-05 | C3 | Make the group accept that June Alder did not die in a running accident. | primary | At final settlement, the DM counts public statements at ST-04 saying June Alder's death was not a running accident: if END-02 is selected and at least three such statements are recorded, achieved; if END-02 is not selected or fewer than three are recorded, unmet. | END-02 | OBJ-03 |
| OBJ-06 | C3 | Get June's training log read by at least two other players. | secondary | At the ST-03 checkpoint, the DM records whether at least two players other than C3 have read June's training log (CL-16); if yes, achieved; if fewer than two, unmet. | ST-03 | — |
| OBJ-07 | C4 | Make C2 publicly admit that June Alder's death was concealed. | primary | At final settlement, the DM checks the ST-04 record for a public admission by C2 that June Alder's death was concealed: if END-02 is selected and that admission is recorded, achieved; if END-02 is not selected or no admission is recorded, unmet. | END-02 | OBJ-03 |
| OBJ-08 | C4 | Choose publicly whether to forgive C2 without denying June's death. | secondary | At the ST-04 checkpoint, the DM records whether C4 has made a public statement naming C2 that either forgives C2 after an admission or refuses forgiveness while affirming the concealment; if either statement is recorded, achieved; if none, unmet. | ST-04 | — |
| OBJ-09 | C5 | Show that the brake was pulled by hand, not released by the storm. | primary | At final settlement, the DM checks the ST-02 brake-test record: if END-01 is selected and the public brake test (CL-06) was recorded by ST-02, achieved; if END-01 is not selected or no test was recorded, unmet. | END-01 | OBJ-03 |
| OBJ-10 | C5 | Keep my unlatched service door from being treated as the cause of the fall. | secondary | At the ST-04 checkpoint, the DM records whether at least one player has publicly stated that the service door was left unlatched but the brake was pulled by hand; if yes, achieved; if no such statement, unmet. | ST-04 | — |
| OBJ-11 | C6 | Make sure June Alder's family account is heard by the group before the final accusation. | primary | At final settlement, the DM checks the ST-03 record: if END-01 is selected and C4 publicly stated he is June Alder's brother before at least three players by the end of ST-03, achieved; if END-01 is not selected or the account was not heard by three players, unmet. | END-01 | OBJ-03 |
| OBJ-12 | C6 | Acknowledge publicly that I closed the review without interviewing June's family. | secondary | At the ST-04 checkpoint, the DM records whether C6 has publicly stated that she closed the 3 May review without interviewing the family; if yes, achieved; if no, unmet. | ST-04 | — |

## §10 Clues (CL)

### 10.1 Identity and Release

| clue_id | clue_name | carrier_type | available_at_stage | trigger_condition | accessible_to | supports_fact |
|---|---|---|---|---|---|---|
| CL-01 | Marrow's Planner Note | object | ST-01 | Search Marrow's desk in the Meridian Room; or C6 shows the planner after recalling Marrow writing it. | public | F-05, F-09, F-10 |
| CL-02 | Meridian Test Playback | scene | ST-01 | DM-run rule demonstration at 22:18 in the Meridian Room. | public | F-11 |
| CL-03 | Bent Safety Pin | object | ST-01 | Search under the chart platform; or C5 identifies the pin as a brake safety pin. | public | F-06, F-02, F-01 |
| CL-04 | Ajar Service Door | scene | ST-01 | Inspect the Meridian Room's east service door and outside step. | public | F-02, F-06 |
| CL-05 | Fall Scene | scene | ST-01 | Examine the chart platform in the Meridian Room. | public | F-04, F-06, F-08 |
| CL-06 | Mechanic's Inspection | testimony | ST-02 | Ask C5 to inspect the brake after the 22:45 test (EV-11). | C5, C1, C3 | F-06, F-02 |
| CL-07 | Recut Plate | object | ST-02 | Examine the brass plate on the Meridian Room display. | public | F-10, F-05 |
| CL-08 | June's Letter | record | ST-02 | Open the chart cabinet with C1's key; or C6 produces the review copy. | C1, C6, C4 | F-09, F-05, F-10 |
| CL-09 | Original Plate | object | ST-03 | Open the locked chart cabinet with the archive key; or C4 produces the plate he was shown. | C1, C4 | F-10, F-05 |
| CL-10 | Gate Timing Log | record | ST-02 | Read the north gate timing post log in the track hut. | public | F-12, F-02, F-07, F-03 |
| CL-11 | Echo Testimony | testimony | ST-02 | After the ST-01 demonstration, ask C1 to describe the 21:42 playback. | C1 | F-05, F-02, F-07, F-01 |
| CL-12 | Discovery Timeline | record | ST-03 | Ask C1 for his written statement after the 21:43 discovery. | C1 | F-07, F-08 |
| CL-13 | Alder's Testimony | testimony | ST-03 | Ask C4 why he was on the track at 21:36. | C4 | F-12, F-02, F-09 |
| CL-14 | Torn Cuff | object | ST-03 | Inspect Voss's navy retreat jacket in the lodge cloakroom. | public | F-02, F-06, F-12 |
| CL-15 | Announcement Draft | record | ST-04 | Search Marrow's folder in the Meridian Room desk after ST-04 opens. | C1, C6 | F-05, F-09, F-10 |
| CL-16 | June's Training Log | record | ST-02 | Ask C3 about June Alder's training record. | C3 | F-09 |

### 10.2 Quality and Function

| clue_id | reliability | if_false | is_red_herring | herring_compatibility | cross_check_with | fallback_clue_id | essential | observable_layer |
|---|---|---|---|---|---|---|---|---|
| CL-01 | reliable | — | no | — | CL-07, CL-08, CL-15 | CL-15 | yes | A handwritten line in Marrow's desk planner for Friday: "22:00 — correct the record. Original plate + June's letter." The page is creased and freshly marked. |
| CL-02 | reliable | — | no | — | CL-11 | — | no | At 22:18 lightning, the brass star-chart projector replays once the last 60 seconds of speech from the Meridian Room; a sentence spoken in the corridor is not replayed. |
| CL-03 | reliable | — | no | — | CL-06, CL-14 | CL-06 | yes | A brass safety pin, bent at the tip, lies under the chart platform; a thread of navy wool is caught in its loop. |
| CL-04 | reliable | — | yes | The open service door suggests an outsider entered from the track; the same door is the staff route from the north gate, and the clay matches Voss's cuff and the gate log, so it fits the true timeline. | CL-10, CL-14 | CL-10 | yes | The Meridian Room's east service door stands ajar; fresh track clay smears the threshold and the outside step. The door opens onto the Lantern Loop's north straight. |
| CL-05 | reliable | — | no | — | CL-06, CL-12 | CL-12 | yes | Marrow lies at the foot of the chart platform; the star-chart drum is turned a quarter-turn; a step stool is overturned beside her. A broken cup lies nearby. |
| CL-06 | reliable | — | no | — | CL-03, CL-05 | CL-03 | yes | C5 says the brake lever was pulled by hand, the safety pin was removed first, and the drum turns under its counterweight when the lever is released. |
| CL-07 | reliable | — | no | — | CL-08, CL-09 | CL-09 | yes | The brass star-chart plate on the Meridian Room display has fresh file marks around one notch; a paper label reads "Kestrel Proper Motion — corrected." |
| CL-08 | reliable | — | no | — | CL-07, CL-09, CL-15 | CL-15 | yes | A letter signed "June Alder", dated 2 May five years ago, says Voss recut the star-chart plate and Marrow told her to stay silent. |
| CL-09 | reliable | — | no | — | CL-07, CL-08 | CL-07 | yes | A second brass plate in the chart cabinet has a different notch and a stamped calibration date; it matches the display plate's filed area. |
| CL-10 | reliable | — | no | — | CL-04, CL-13, CL-14 | CL-13 | yes | The north gate timing post log for 14 November lists tag V-2 at 21:36 and 21:51; other tags appear at 21:20, 21:30 and 21:47. |
| CL-11 | incomplete | — | no | — | CL-06, CL-10 | CL-15 | yes | C1 states that at 21:42 the Meridian Room replayed Marrow saying "You recut the plate, Adrian. Tonight I tell the Alders everything," then a man saying "Then the record stays closed." |
| CL-12 | reliable | — | no | — | CL-05, CL-11 | CL-05 | yes | C1's signed statement: at 21:42 he heard the playback; at 21:43 he found Marrow at the foot of the chart platform; at 21:44 he called the others. |
| CL-13 | reliable | — | no | — | CL-10, CL-14 | CL-10 | yes | C4 states he is June Alder's brother; at 21:36 he saw a hooded figure in a navy retreat jacket cross the north gate and enter the Meridian Room service door. |
| CL-14 | reliable | — | no | — | CL-03, CL-10 | CL-03 | yes | Voss's navy retreat jacket has a fresh tear at the left cuff; a brass pin loop and track clay are caught in the lining. |
| CL-15 | reliable | — | no | — | CL-08, CL-09 | CL-01 | yes | A typed page in Marrow's folder reads: "At 22:00 I will show the original plate and June Alder's letter, and name who asked me to stay silent." |
| CL-16 | reliable | — | no | — | CL-08 | — | no | A pocket notebook headed "June Alder — Lantern Loop log" ends on 2 May; the page for 3 May is blank, and a dry-cleaning tag for track shoes is clipped inside. |

## §11 Stages (ST)

| stage_id | stage_goal | duration_minutes | opens_clues | opens_events | end_condition |
|---|---|---|---|---|---|
| ST-01 | Establish the storm isolation, demonstrate the Meridian Echo's limits, and secure the first scene and opening statements. | 25 | CL-01, CL-02, CL-03, CL-04, CL-05 | EV-10 | Every player has stated where they were at 21:40 and named one item or person they want examined. |
| ST-02 | Test the brake, read the track record, and surface the echo and the old chart dispute. | 30 | CL-06, CL-07, CL-08, CL-10, CL-11, CL-16 | EV-11 | Every player has seen or heard at least one ST-02 clue and the group has named two conflicting accounts of 21:40. |
| ST-03 | Open the archive, break the alibi, and make the Alder family connection public. | 30 | CL-09, CL-12, CL-13, CL-14 | EV-12 | Every player has named a suspect once and at least one public accusation has been recorded. |
| ST-04 | Present the final case, record the final accusations, select the ending, settle objectives and announce winners. | 35 | CL-15 | — | The DM has recorded final accusations, selected the ending by priority, filled settlement, and announced winners. |

## §12 Endings (END)

| ending_id | name | priority | trigger_conditions | resolved_objectives | winner_ids | closing_points |
|---|---|---|---|---|---|---|
| END-01 | The Corrected Chart | 1 | At ST-04, the DM freezes the record. If at least three public accusations naming C2 as responsible are recorded AND (a) both CL-09 and CL-08 were publicly presented by the end of ST-03, (b) the ST-02 public brake test was recorded, and (c) C4 publicly stated he is June Alder's brother before at least three players by the end of ST-03, select END-01. Any absent record means the condition is not met. | OBJ-01, OBJ-02, OBJ-04, OBJ-09, OBJ-10, OBJ-11, OBJ-12 | C1, C5, C6 | • The Meridian Room light stays on while the original plate and June's letter are read aloud. • Voss's alibi is broken by the gate log and the torn cuff; the group names him. • June Alder's name is spoken as a person, not a running accident. • The storm begins to ease; the ferry will return at dawn. • No one pretends the correction undoes the five lost years. |
| END-02 | The Mercy of the Storm | 2 | If END-01 is not selected and at ST-04 (i) at least three players have publicly stated June Alder's death was not a running accident, (ii) C2 has publicly admitted that June Alder's death was concealed, and (iii) C4 has made a public forgiveness or refusal statement naming C2, select END-02. Any absent record means the condition is not met. | OBJ-05, OBJ-06, OBJ-07, OBJ-08 | C3, C4 | • Voss admits the concealment but not the brake; the room splits over what confession means. • C4 speaks June's name and chooses whether to forgive; the choice is recorded, not resolved by the storm. • The plate stays on the table, half-read. • C3's log and C6's review are now part of the story. • The ferry returns at dawn; no one knows who will meet it. |
| END-03 | Storm Bound | 3 | Unconditional fallback: if neither END-01 nor END-02 is selected, select END-03. | OBJ-03 | C2 | • The group does not complete a public case; the storm keeps the observatory closed. • Voss's account stands only because the record is incomplete, not because it is true. • The original plate remains in its cabinet; June's letter remains on the desk. • C1, C3, C4, C5 and C6 each leave with a partial truth and a private cost. • The ferry returns at dawn; the official file still says "running accident." |

## §13 Knowledge Matrix (K)

Opening snapshot. Columns C1–C6.

| fact_id | C1 | C2 | C3 | C4 | C5 | C6 |
|---|---|---|---|---|---|---|
| F-01 | I:CL-06 | K:EV-07 | I:CL-11 | I:CL-11 | I:CL-03 | I:CL-15 |
| F-02 | I:CL-06 | K:EV-07 | I:CL-11 | I:CL-10 | I:CL-14 | I:CL-15 |
| F-03 | I:CL-06 | K:EV-07 | I:CL-11 | I:CL-10 | I:CL-14 | I:CL-15 |
| F-04 | I:CL-05 | K:EV-07 | I:CL-05 | I:CL-05 | I:CL-05 | I:CL-05 |
| F-05 | K:EV-08 | K:EV-07 | I:CL-11 | I:CL-11 | I:CL-15 | I:CL-15 |
| F-06 | I:CL-06 | K:EV-07 | I:CL-06 | I:CL-06 | I:CL-03 | I:CL-06 |
| F-07 | I:CL-12 | K:EV-07 | I:CL-10 | I:CL-10 | I:CL-10 | I:CL-12 |
| F-08 | K:EV-09 | K:EV-07 | K:EV-09 | K:EV-09 | K:EV-09 | K:EV-09 |
| F-09 | I:CL-08 | K:EV-02 | I:CL-16 | I:CL-08 | U:not_told | I:CL-08 |
| F-10 | I:CL-09 | K:EV-01 | I:CL-07 | I:CL-08 | U:no_access | I:CL-09 |
| F-11 | K:public | K:public | K:public | K:public | K:public | K:public |
| F-12 | I:CL-10 | K:EV-06 | I:CL-10 | I:CL-10 | I:CL-10 | I:CL-10 |
| L-01 | U:not_told | K:L-01 | U:not_told | U:not_told | U:not_told | U:not_told |
| L-02 | K:L-02 | K:L-02 | K:L-02 | K:L-02 | K:L-02 | K:L-02 |

## §14 Theme Anchors (TA)

| theme_item | structural_role | carried_by_field | is_structural | use_notes |
|---|---|---|---|---|
| Running Track | timeline | F-12 | yes | The Lantern Loop's north gate timing post places Voss on the track at 21:36 and 21:51; C4's sighting and the service door connect the loop to the Meridian Room (EV-06, CL-04, CL-10, CL-13). |
| Star Chart | clue system / motive | F-10 | yes | The recut Kestrel Proper Motion plate is the motive; the meridian drum and brake are the method (F-06, CL-03, CL-06, CL-07, CL-09, CL-15). |
| Forgiveness | solution / relationships | OBJ-08 | yes | C4's public forgiveness or refusal after C2's admission is part of END-02 and C4's secondary objective; C6's closed review and C1's typed report shape the choice (END-02, OBJ-08, SEC-01, SEC-09). |

## §15 Input Echo and Constraint Map (IN)

| input_field | value | enforced_in | verified_by |
|---|---|---|---|
| `theme_items` | Running Track; Star Chart; Forgiveness | TA | all three present; at least two structural |
| `players` | 6 | C registry | character count equals value |
| `setting` | A remote island astronomy retreat with an outdoor running circuit, temporarily isolated during a storm. The setting permits a limited supernatural phenomenon but otherwise follows consistent physical rules. | F-08, EV locations | every location fits the setting |
| `genre` | speculative mystery and interpersonal drama | F-01, tone of cards | no genre contradiction |
| `tone` | Unsettling, emotionally serious and tense, with moments of empathy rather than horror spectacle. | card_text, host narration | no comic/gore mismatch |
| `difficulty` | hard | clue count, cross-check depth | solvable at the stated level |
| `supernatural` | true | F-06, F-11 | method matches the flag |
| `playtime_minutes` | 120 | ST durations | sum ≤ value |
| `forbidden_elements` | time travel or retrospective alteration of established facts; amnesia as a convenient explanation for missing information; a supernatural revelation that directly announces the final answer; puzzles requiring external astronomical data or specialist knowledge; graphic violence | all documents | each item absent, one check per item |
| `special_requirements` | Use exactly one clearly stated supernatural rule and demonstrate its limits to players before any deduction depends on it. Provide two distinct obtainable evidence routes to the main conclusion, with neither route depending on DM-only facts. Give all six characters individually adjudicable personal objectives and a meaningful contribution, include at least two reachable endings, and give the DM explicit rules for simultaneous or conflicting ending triggers. Keep the central truth fixed across all endings and fit the intended rounds, final accusation and adjudication into 120 minutes. | named design element per clause | requirement-by-requirement check |

## §16 Facts Digest

```
TRUTH: F-01 At 21:40 Friday, Dr. Adrian Voss released the Meridian Room's drum brake, striking Dr. Ilse Marrow and causing her fatal fall, to hide his falsified star chart and the cover-up of June Alder's death.
PARTY: F-02 C2 (person); TARGET: F-04 Dr. Ilse Marrow, struck by the rotating star-chart drum and thrown from the chart platform, fatal head injury.
MOTIVE: F-05 To stop Marrow announcing at 22:00 that Voss recut the Kestrel Proper Motion plate and helped conceal June Alder's death.
METHOD: F-06 Voss pulled the manual brake lever while Marrow stood on the chart platform; the counterweight turned the drum into her path.
TIME/PLACE: F-07 Friday, 14 November, 21:40 / F-08 Meridian Room, Kestrel Point Observatory, Kestrel Isle.
TIMELINE: EV-01 3 May 21:20 June confronts Voss; EV-02 21:32 June falls; EV-03 21:50 Voss and Marrow stage body on track; EV-04 22:10 original plate locked away; EV-05 14 Nov 20:50 Marrow sets plate and letter on desk; EV-06 21:36 Voss crosses north gate; EV-07 21:40 Voss pulls brake; EV-08 21:42 echo heard by C1; EV-09 21:43 C1 finds body; EV-10 ST-01 test playback; EV-11 ST-02 brake test; EV-12 ST-03 C4 reveals identity.
KNOWLEDGE: C1 K:EV-08 F-05, K:EV-09 F-08, I:CL-06; C2 K:EV-07 all core; C3 I:CL-11, I:CL-16; C4 I:CL-10, I:CL-08; C5 I:CL-03; C6 I:CL-15. F-11 public to all; L-02 known to all; L-01 only C2 at opening.
CLUES: CL-01 (ST-01, public, F-05/F-09/F-10); CL-02 (ST-01, public, F-11); CL-03 (ST-01, public, F-06/F-02/F-01); CL-04 (ST-01, public, F-02/F-06); CL-05 (ST-01, public, F-04/F-06/F-08); CL-06 (ST-02, C5/C1/C3, F-06/F-02); CL-07 (ST-02, public, F-10/F-05); CL-08 (ST-02, C1/C6/C4, F-09/F-05/F-10); CL-09 (ST-03, C1/C4, F-10/F-05); CL-10 (ST-02, public, F-12/F-02/F-07/F-03); CL-11 (ST-02, C1, F-05/F-02/F-07/F-01); CL-12 (ST-03, C1, F-07/F-08); CL-13 (ST-03, C4, F-12/F-02/F-09); CL-14 (ST-03, public, F-02/F-06/F-12); CL-15 (ST-04, C1/C6, F-05/F-09/F-10); CL-16 (ST-02, C3, F-09).
LIES: L-01 C2 claims lodge study 21:20–22:00, exposed by CL-10, CL-13, CL-14; L-02 C2 claims June's death was a running accident, exposed by CL-08, CL-09, CL-13, CL-15, CL-16.
ENDINGS: END-01 if >=3 accuse C2 and public plate, brake test, Alder account recorded (winners C1,C5,C6); END-02 if END-01 fails and >=3 say June not accident, C2 admits concealment, C4 makes forgiveness/refusal statement (winners C3,C4); END-03 unconditional fallback (winner C2).
```

## §17 Pre-Prose Validation Gates (V1–V16)

| gate | result | evidence |
|---|---|---|
| V1 | PASS | Exactly one `F-01`; no second central truth appears in F-02…F-12, L-01/L-02, or END-01…END-03. |
| V2 | PASS | F-01 is entailed by F-02 (C2), F-03 (person), F-04 (Marrow struck/fall), F-05 (motive), F-06 (brake lever/drum), F-07 (21:40), F-08 (Meridian Room). |
| V3 | PASS | Backstory EV-01…EV-09 are in strict order: 3 May 21:20, 21:32, 21:50, 22:10; 14 Nov 20:50, 21:36, 21:40, 21:42, 21:43. |
| V4 | PASS | All backstory locations lie within the observatory and Lantern Loop; the 3 May sequence moves Upper Gallery → Lantern Loop → Chart Cabinet; 14 Nov moves Meridian Room → north gate → Meridian Room → Meridian Room; travel times are feasible on foot. |
| V5 | PASS | Every C1–C6 appears in ≥1 EV, owns ≥1 SEC and ≥1 primary OBJ; REL has 30 rows = 6×5. |
| V6 | PASS | SEC-01→L-02, SEC-02→F-10, SEC-03→L-01, SEC-04→L-02, SEC-05→F-09, SEC-06→F-09, SEC-07→F-12, SEC-08→F-06, SEC-09→L-02, SEC-10→L-02. |
| V7 | PASS | L-01 and L-02 each have an obtainable exposure path: L-01 via CL-10/CL-13/CL-14; L-02 via CL-08/CL-09/CL-13/CL-15/CL-16. |
| V8 | PASS | All 12 OBJ rows have binary success criteria, a valid ST/END checkpoint, and an unmet rule; every ending selects a result set consistent with winner_ids. |
| V9 | PASS | Four stages ST-01…ST-04; durations 25+30+30+35 = 120 ≤ 120. |
| V10 | PASS | All 16 clues support F or OBJ; `observable_layer` entries contain observations only; carrier types include object, testimony, scene, record. |
| V11 | PASS | Every essential clue (CL-01, CL-03…CL-15 except CL-02 and CL-16) has a fallback_clue_id and at least two independent access paths (search/record vs testimony/character). |
| V12 | PASS | ST-01 opens CL-01…CL-05; ST-02 opens CL-06, CL-07, CL-08, CL-10, CL-11, CL-16; ST-03 opens CL-09, CL-12, CL-13, CL-14; ST-04 opens CL-15; each clue opens once. |
| V13 | PASS | Every K cell cites EV/CL/L/public; every U gives a reason; every I names a clue; opening F-01 is not K for any player; C2's K cells use events he participated in. |
| V14 | PASS | END-01, END-02, END-03 share F-01…F-08; priorities 1, 2, 3 are distinct; END-03 is unconditional; triggers use ST-04 records and earlier checkpoints, never an END-judged objective; winner sets match winner_rule. |
| V15 | PASS | TA has three rows; all three are `yes` and cite real fields F-12, F-10, OBJ-08. |
| V16 | PASS | IN maps all ten input fields; each forbidden element is individually checked; each special-requirement clause maps to a named design element. |

# Stage 2 — Generation Planning and Fact Allocation

**Digest re-injection:** the §16 Facts Digest above is carried verbatim into Stage 2. Stage 2 reads the frozen CFT records cited below and never writes prose from memory.

## Document-to-Row Allocation

| document | audience | opening public rows | holder-only rows | later rows | source rows |
|---|---|---|---|---|---|
| Booklet C1 — Elin Marsh | Seat 1 only | public_identity, one_line_role, F-11, L-02, F-08 | F-05 (K:EV-08), F-08 (K:EV-09), SEC-01, SEC-02, OBJ-01, OBJ-02 | ST-02: CL-11 becomes shareable; ST-03: SEC-01, SEC-09 may surface | C1, REL C1→*, SEC-01, SEC-02, OBJ-01, OBJ-02, K row C1, CL-01, CL-08, CL-09, CL-11, CL-12, CL-15 |
| Booklet C2 — Dr. Adrian Voss | Seat 2 only | public_identity, one_line_role, F-11, L-02, F-08 | F-01, F-02, F-03, F-04, F-05, F-06, F-07, F-09, F-10, F-12, L-01, L-02, SEC-03, SEC-04, OBJ-03, OBJ-04 | ST-04: END settlement only; no new opening leak | C2, REL C2→*, SEC-03, SEC-04, OBJ-03, OBJ-04, K row C2, EV-01, EV-02, EV-06, EV-07 |
| Booklet C3 — Mira Chen | Seat 3 only | public_identity, one_line_role, F-11, L-02, F-08 | SEC-05, OBJ-05, OBJ-06, inference rows from C3 column | ST-02: CL-16, CL-06, CL-11; ST-03: CL-13, CL-14 | C3, REL C3→*, SEC-05, OBJ-05, OBJ-06, K row C3, CL-16, CL-10, CL-11 |
| Booklet C4 — Jonah Alder | Seat 4 only | public_identity, one_line_role, F-11, L-02, F-08 | SEC-06, SEC-07, OBJ-07, OBJ-08, inference rows from C4 column | ST-02: CL-10, CL-11; ST-03: EV-12, CL-13, CL-14 | C4, REL C4→*, SEC-06, SEC-07, OBJ-07, OBJ-08, K row C4, CL-10, CL-13 |
| Booklet C5 — Elias Rook | Seat 5 only | public_identity, one_line_role, F-11, L-02, F-08 | SEC-08, OBJ-09, OBJ-10, inference rows from C5 column | ST-02: CL-06, CL-03; ST-03: CL-14 | C5, REL C5→*, SEC-08, OBJ-09, OBJ-10, K row C5, CL-03, CL-06, CL-10 |
| Booklet C6 — Dr. Simone Hart | Seat 6 only | public_identity, one_line_role, F-11, L-02, F-08 | SEC-09, SEC-10, OBJ-11, OBJ-12, inference rows from C6 column | ST-03: CL-08, CL-09, CL-13; ST-04: CL-15 | C6, REL C6→*, SEC-09, SEC-10, OBJ-11, OBJ-12, K row C6, CL-08, CL-09, CL-15 |
| Clue cards CL-01…CL-16 | Recipients per `accessible_to` | card_text only | metadata DM-only | release by ST-01…ST-04 | CL table, ST table, EV table, L rows |
| Host guide | DM only | full truth, full K matrix, full EV, full release, full END/OBJ | all | all stages | all CFT sections |
| Final solution | DM only | full reconstruction | all | all | F, EV, L, CL, ST, OBJ, END |

## Clue-to-Evidence Allocation

| clue | stage | carrier | supports | linked EV | linked L/SEC | linked OBJ | access route |
|---|---|---|---|---|---|---|---|
| CL-01 | ST-01 | object | F-05, F-09, F-10 | EV-05 | L-02, SEC-04 | OBJ-01, OBJ-04 | Desk search or C6 recall |
| CL-02 | ST-01 | scene | F-11 | EV-10 | — | — | Public demonstration |
| CL-03 | ST-01 | object | F-06, F-02, F-01 | EV-07 | SEC-03, SEC-08 | OBJ-09 | Under platform or C5 identification |
| CL-04 | ST-01 | scene | F-02, F-06 | EV-06 | SEC-08 | OBJ-10 | Door and step inspection |
| CL-05 | ST-01 | scene | F-04, F-06, F-08 | EV-07, EV-09 | — | OBJ-09 | Platform examination |
| CL-06 | ST-02 | testimony | F-06, F-02 | EV-11 | SEC-03 | OBJ-09 | C5 inspection after EV-11 |
| CL-07 | ST-02 | object | F-10, F-05 | EV-01, EV-04 | SEC-04 | OBJ-04 | Display plate |
| CL-08 | ST-02 | record | F-09, F-05, F-10 | EV-05 | L-02, SEC-01 | OBJ-01, OBJ-07 | Chart cabinet or C6 review copy |
| CL-09 | ST-03 | object | F-10, F-05 | EV-04 | SEC-02, SEC-04 | OBJ-01, OBJ-04 | Locked cabinet or C4 |
| CL-10 | ST-02 | record | F-12, F-02, F-07, F-03 | EV-06 | L-01, SEC-07 | OBJ-03, OBJ-05 | North gate log |
| CL-11 | ST-02 | testimony | F-05, F-02, F-07, F-01 | EV-08 | L-01, SEC-03 | OBJ-05, OBJ-07 | C1 after demonstration |
| CL-12 | ST-03 | record | F-07, F-08 | EV-09 | — | OBJ-02 | C1 statement |
| CL-13 | ST-03 | testimony | F-12, F-02, F-09 | EV-06, EV-12 | L-01, L-02, SEC-07 | OBJ-07 | C4 testimony |
| CL-14 | ST-03 | object | F-02, F-06, F-12 | EV-06, EV-07 | SEC-03 | OBJ-10 | Cloakroom jacket |
| CL-15 | ST-04 | record | F-05, F-09, F-10 | EV-05 | L-02, SEC-04 | OBJ-01, OBJ-08 | Marrow's folder |
| CL-16 | ST-02 | record | F-09 | EV-03 | L-02, SEC-05 | OBJ-06 | C3's log |

## Host Release, Transition and Settlement Allocation

- Release schedule: host §4 maps every CL-01…CL-16 to one stage and one trigger; the DM records actual receipt per character. CL-11 is not released before EV-10 at ST-01.
- Transition records: host §3 and §5 use EV-10 (ST-01 demonstration), EV-11 (ST-02 brake test) and EV-12 (ST-03 Alder disclosure); host §6 gives the DM's action responses and contingency fallbacks.
- Settlement records: host §7.2 fixes the decision order; host §7.3 has one row per OBJ-01…OBJ-12, copying `success_criteria` verbatim and citing the ST-03/ST-04 record or the selected-ending evaluation.

## Evidence Outline — Two Independent Routes to the Main Conclusion

**Route A — the echo and the archive (testimony + documents).**
1. EV-10 / CL-02 demonstrates the Meridian Echo: sound only, room-bound, one replay per flash, last 60 seconds only.
2. CL-11 (C1) gives the 21:42 replay: Marrow names Voss and the recut plate; Voss says the record stays closed. This supplies motive (F-05), time (F-07) and presence (F-02) but not the brake.
3. CL-15 (ST-04) and CL-01 (ST-01) give Marrow's planned 22:00 announcement; CL-08/CL-09 show the recut plate and June's letter.
4. Cross-check CL-11 with CL-06 (brake pulled by hand) and CL-10 (Voss on the track) to convert presence and motive into method (F-06) and responsibility (F-01/F-02).

**Route B — the track and the brake (physical + record).**
1. CL-10 (north gate log) puts Voss's tag at 21:36 and 21:51, breaking L-01; CL-13 (C4) sees the hooded navy-jacketed figure enter the service door at 21:36.
2. CL-04 (ajar service door, track clay) connects the Lantern Loop to the Meridian Room; CL-14 (torn cuff, brass pin loop, clay) ties Voss to the service route.
3. CL-03 (bent safety pin with navy wool) and CL-06 (brake inspection) show the brake was pulled by hand, not storm-released; CL-05 (drum turned, stool overturned) places Marrow at the platform.
4. CL-07/CL-09 (recut plate vs original) and CL-08/CL-16 (June's letter and blank log) supply motive and the five-year cover-up; CL-12 fixes the discovery timeline.

Both routes use player-obtainable clues only. No route requires the DM's private knowledge of F-01 or of Voss's confession.

## Stage 2 Gate

| required content | source | audience | status |
|---|---|---|---|
| Every booklet has public, holder-only and later sections | C, REL, SEC, OBJ, K, EV, CL, L rows | seat holder | planned |
| Every clue maps to ST, EV, L/SEC, F/OBJ | CL table, ST table | DM | planned |
| Host release, transition and settlement mapped | CL, ST, EV, END, OBJ | DM | planned |
| Solution deductions and acquisition routes mapped | F, EV, L, CL, ST | DM | planned |
| Two independent evidence routes | Route A and Route B above | DM | planned |


# Stage 3 — Character Booklets

## Booklet C1 — Elin Marsh (Seat 1)

### 0. Identity

- `character_id`: C1
- `player_seat`: 1
- `public_title`: The Archivist
- `one_line_role`: Holds the archive keys and the original records.

### 1. Public identity

The observatory's archivist and retreat coordinator. I keep the chart cabinet, guest records and retreat files, and I answer to the director for the night's paperwork.

### 2. Background

At 21:42 I was crossing the Meridian Room corridor when the lightning came. I heard a playback in the room: Marrow's voice and a man's voice. At 21:43 I entered and found Marrow at the foot of the chart platform, and I called the others.

### 3. Relationships

| `target_id` | `public_relation` | `true_relation` | `knows_true_nature` | `tension` |
|---|---|---|---|---|
| C2 | Colleagues at the observatory | [withheld until CL-11 / ST-02] | no | The unsigned accident report in my archive |
| C3 | Staff colleagues | C3 was June Alder's teammate and has asked me for the old file | yes | The locked file C3 keeps requesting |
| C4 | Archivist and visiting writer | I quietly gave C4 archive access the night before | yes | The after-hours archive log I left unsigned |
| C5 | Archivist and mechanic | [withheld until ST-03] | no | The spare key C5 keeps |
| C6 | Coordinator and counselor | C6 signed the closed review I typed | yes | The review I typed and C6 signed |

### 4. Private information

| `fact_id` | `content` | `others_know` | `disclosure_value` |
|---|---|---|---|
| F-05 | At 21:42 I heard Marrow say Voss recut the plate and she would tell the Alders everything; a man answered that the record stays closed. | C2 | favourable |
| F-08 | I found Marrow at the foot of the chart platform in the Meridian Room at 21:43. | C2 | neutral |

### 5. Secrets

| `secret_id` | `content` | `secret_type` | `kept_from` | `exposure_consequence` | `revealed_at` | `protects` |
|---|---|---|---|---|---|---|
| SEC-01 | I typed the accident report that called June Alder's death a running accident and kept the unsigned original. | actively_hidden | public | The archived original becomes evidence of my role; my testimony is attacked and I lose the archive post. | ST-03 | L-02 |
| SEC-02 | I gave C4 after-hours access to the chart cabinet the night before the retreat. | actively_hidden | public | My access log becomes evidence that the archive was opened; C4's route is challenged. | ST-02 | F-10 |

### 6. Objectives

| `objective_id` | `text` | `priority` | `success_criteria` | `judged_at` | `conflicts_with` |
|---|---|---|---|---|---|
| OBJ-01 | Put the original plate and June Alder's letter into the public record. | primary | At final settlement, the DM checks the ST-03 public-record entry: if END-01 is selected and both CL-09 and CL-08 were publicly presented by the end of ST-03, achieved; if END-01 is not selected or either was not presented, unmet. | END-01 | OBJ-03, OBJ-04 |
| OBJ-02 | Make sure someone other than myself reads the original plate inventory aloud. | secondary | At the ST-04 checkpoint, the DM records whether a player other than C1 has publicly read from CL-09 or quoted its inventory line; if yes, achieved; if no record, unmet. | ST-04 | — |

### 7. Knowledge boundary

#### 7.1 `known[]`

| `fact_id` | `how_learned` | `certainty` |
|---|---|---|
| F-05 | K:EV-08 | confirmed |
| F-08 | K:EV-09 | confirmed |
| F-11 | K:public | confirmed |
| L-02 | K:L-02 | confirmed |

#### 7.2 `unknown[]`

| `fact_id` | `why_unknown` |
|---|---|
| L-01 | U:not_told |

#### 7.3 `knowable_by_inference[]`

| `fact_id` | `inference_chain` | `needs_evidence` |
|---|---|---|
| F-01 | The 21:42 words name Voss and the recut plate; if C5 shows the brake was pulled by hand, Voss released it to stop her. | I:CL-06 |
| F-02 | The voice in the room and the torn navy cuff point to Voss; the brake inspection confirms a person acted. | I:CL-06 |
| F-03 | If a person pulled the brake by hand, the responsible party is a person. | I:CL-06 |
| F-04 | The platform scene shows Marrow fell beside the turned drum; the brake test explains how the drum moved. | I:CL-05 |
| F-06 | If the pin was removed and the lever pulled by hand, the drum turned under its counterweight. | I:CL-06 |
| F-07 | The 21:42 playback and the 21:43 discovery place the incident shortly before 21:42, at 21:40. | I:CL-12 |
| F-09 | June's letter says Voss recut the plate and Marrow told her to stay silent; with the old report, this shows the cover-up. | I:CL-08 |
| F-10 | The original plate differs from the display plate; the difference shows the display plate was recut. | I:CL-09 |
| F-12 | The gate log shows tag V-2 at 21:36 and 21:51; if V-2 is Voss's tag, he crossed the north gate. | I:CL-10 |

### 8. Must conceal

| `fact_id` | `from_whom` | `if_exposed` |
|---|---|---|
| F-09 | public | The old report and my role in typing it become public; my archive post and testimony are attacked. |
| F-10 | public | The access log shows I let C4 into the chart cabinet. |

### 9. Reasons to interact

| `target_id` | `reason` | `urgency` |
|---|---|---|
| C2 | He is my supervisor and the only person who can explain the 21:42 argument. | opening |
| C3 | She keeps asking for June Alder's file; I need to know what she has. | opening |
| C4 | I gave him archive access; I need to know what he found. | midgame |
| C5 | He knows the brake and the service door. | midgame |
| C6 | She signed the review I typed; she may know what Marrow planned. | midgame |

### 10. Alibi

Omitted: my movement at 21:42–21:43 is not disputed; I was in the Meridian Room corridor and then at the chart platform.

### 11. Opening line

I keep the archive; before we talk about anything else, someone tell me who moved the plate.

## Booklet C2 — Dr. Adrian Voss (Seat 2)

### 0. Identity

- `character_id`: C2
- `player_seat`: 2
- `public_title`: The Deputy Director
- `one_line_role`: Controls the survey records and the retreat's data session.

### 1. Public identity

Deputy director of Kestrel Point Observatory and leader of the Kestrel Proper Motion survey. I run the retreat's data session and sign the observatory's survey records.

### 2. Background

I have led the Kestrel Proper Motion survey for fifteen years. On 14 November I crossed the north gate at 21:36 and entered the Meridian Room; at 21:40 I pulled the brake lever during an argument with Marrow. I have told the others I stayed in the lodge.

### 3. Relationships

| `target_id` | `public_relation` | `true_relation` | `knows_true_nature` | `tension` |
|---|---|---|---|---|
| C1 | Colleagues at the observatory | Voss depends on C1's archive to keep the old report closed | yes | The archive key C1 holds |
| C3 | Deputy director and coach | C3 keeps asking about June's death; Voss wants her quiet | yes | C3's repeated request for June's file |
| C4 | Deputy director and visiting writer | [withheld until EV-12 / ST-03] | no | C4's questions about the 3 May accident |
| C5 | Deputy director and mechanic | Voss knows C5 left the service door unlatched and can blame him | yes | The unlatched service door C5 mentioned |
| C6 | Deputy director and counselor | Voss and C6 closed the review together | yes | The review both signed |

### 4. Private information

| `fact_id` | `content` | `others_know` | `disclosure_value` |
|---|---|---|---|
| F-01 | I pulled the meridian brake lever at 21:40; Marrow fell. I meant to stop her announcing the recut plate and June Alder's death. | no one | harmful |
| F-06 | The brake lever is manual; I pulled it while Marrow stood on the platform. | no one | harmful |
| F-09 | June Alder fell from the Upper Gallery in May five years ago; Marrow and I moved her to the track. | no one | harmful |
| F-10 | I recut the Kestrel Proper Motion plate; the original is in the cabinet. | no one | harmful |
| F-12 | I crossed the north gate at 21:36 and 21:51. | no one | harmful |

### 5. Secrets

| `secret_id` | `content` | `secret_type` | `kept_from` | `exposure_consequence` | `revealed_at` | `protects` |
|---|---|---|---|---|---|---|
| SEC-03 | I pulled the meridian brake lever at 21:39, causing Marrow's fatal fall. | actively_hidden | public | The alibi collapses and the public case against me completes. | never | L-01 |
| SEC-04 | I recut the Kestrel Proper Motion plate five years ago and helped report June Alder's death as a running accident. | actively_hidden | public | The motive and the old cover-up become public. | never | L-02 |

### 6. Objectives

| `objective_id` | `text` | `priority` | `success_criteria` | `judged_at` | `conflicts_with` |
|---|---|---|---|---|---|
| OBJ-03 | Keep the group from completing a public case that names me as responsible. | primary | At final settlement, the DM checks the END-01 public-case conditions: if END-03 is selected, the public case is incomplete and the objective is achieved; if any other ending is selected, unmet. | END-03 | OBJ-01, OBJ-05, OBJ-07, OBJ-11 |
| OBJ-04 | Keep the recut plate's origin from being publicly attributed to me by ST-03. | secondary | At the ST-03 checkpoint, the DM records whether any player has publicly stated that C2 recut the Kestrel Proper Motion plate; if no such statement is recorded, achieved; if one is recorded, unmet. | ST-03 | OBJ-01 |

### 7. Knowledge boundary

#### 7.1 `known[]`

| `fact_id` | `how_learned` | `certainty` |
|---|---|---|
| F-01 | K:EV-07 | confirmed |
| F-02 | K:EV-07 | confirmed |
| F-03 | K:EV-07 | confirmed |
| F-04 | K:EV-07 | confirmed |
| F-05 | K:EV-07 | confirmed |
| F-06 | K:EV-07 | confirmed |
| F-07 | K:EV-07 | confirmed |
| F-08 | K:EV-07 | confirmed |
| F-09 | K:EV-02 | confirmed |
| F-10 | K:EV-01 | confirmed |
| F-11 | K:public | confirmed |
| F-12 | K:EV-06 | confirmed |
| L-01 | K:L-01 | confirmed |
| L-02 | K:L-02 | confirmed |

#### 7.2 `unknown[]`

| `fact_id` | `why_unknown` |
|---|---|
| — | No fact row in F-01…F-12 is unknown to me at opening. |

#### 7.3 `knowable_by_inference[]`

| `fact_id` | `inference_chain` | `needs_evidence` |
|---|---|---|
| — | None at opening; I hold the full sequence. | — |

### 8. Must conceal

| `fact_id` | `from_whom` | `if_exposed` |
|---|---|---|
| F-01 | public | The alibi collapses and the public case completes. |
| F-05 | public | Marrow's planned announcement becomes my motive. |
| F-06 | public | The brake test shows the drum was turned by hand. |
| F-09 | public | The five-year cover-up becomes public. |
| F-10 | public | The recut plate becomes public motive. |
| F-12 | public | The gate log breaks my lodge alibi. |

### 9. Reasons to interact

| `target_id` | `reason` | `urgency` |
|---|---|---|
| C1 | She holds the archive key and typed the old report; I need her to keep the cabinet closed. | opening |
| C3 | She keeps asking about June; I need to know how much she has. | opening |
| C4 | He is asking about the 3 May accident; I need to know what he wants. | midgame |
| C5 | He knows the brake and left the service door open; I can use him as the explanation. | forced |
| C6 | She closed the review with me; she can still keep the old file quiet. | midgame |

### 10. Alibi

- `claimed_time`: Friday, 14 November, 21:20–22:00
- `claimed_location`: Retreat Lodge study
- `claimed_with`: no one
- `is_true`: false
- `if_false_reason`: L-01

### 11. Opening line

I was in the lodge study all evening; the storm has nothing to do with the survey.

## Booklet C3 — Mira Chen (Seat 3)

### 0. Identity

- `character_id`: C3
- `player_seat`: 3
- `public_title`: The Running Coach
- `one_line_role`: Knows the running circuit and June Alder's training record.

### 1. Public identity

The retreat's running coach and physiotherapist. I lead the Lantern Loop sessions and keep the track's training records.

### 2. Background

I was in the lodge at 21:40 and heard C1 call the others at 21:43. I have kept June Alder's training log since the year she died; the 3 May page is blank and her track shoes were at the cleaner's.

### 3. Relationships

| `target_id` | `public_relation` | `true_relation` | `knows_true_nature` | `tension` |
|---|---|---|---|---|
| C1 | Staff colleagues | C1 controls the archive C3 needs | yes | The archive key C1 will not lend |
| C2 | Coach and deputy director | [withheld until CL-11 / ST-02] | no | The answer Voss gives every time she asks |
| C4 | Coach and visiting writer | [withheld until EV-12 / ST-03] | no | The track map C3 drew for him |
| C5 | Coach and mechanic | C3 needs C5 to fix the track lights; C5 knows she runs at night | yes | The north gate light C5 has not fixed |
| C6 | Coach and counselor | C3 blames C6 for closing June's case | yes | The closed review C6 signed |

### 4. Private information

| `fact_id` | `content` | `others_know` | `disclosure_value` |
|---|---|---|---|
| F-09 | I believe June did not run on 3 May; her training log has no entry and her track shoes were at the cleaner's. | C2 | favourable |
| F-08 | I heard C1 call us at 21:43; Marrow was found in the Meridian Room. | C1, C2, C3, C4, C5, C6 | neutral |

### 5. Secrets

| `secret_id` | `content` | `secret_type` | `kept_from` | `exposure_consequence` | `revealed_at` | `protects` |
|---|---|---|---|---|---|---|
| SEC-05 | I kept June Alder's training log showing June did not run on 3 May. | actively_hidden | public | My coaching post is questioned and the log becomes evidence. | ST-02 | F-09 |

### 6. Objectives

| `objective_id` | `text` | `priority` | `success_criteria` | `judged_at` | `conflicts_with` |
|---|---|---|---|---|---|
| OBJ-05 | Make the group accept that June Alder did not die in a running accident. | primary | At final settlement, the DM counts public statements at ST-04 saying June Alder's death was not a running accident: if END-02 is selected and at least three such statements are recorded, achieved; if END-02 is not selected or fewer than three are recorded, unmet. | END-02 | OBJ-03 |
| OBJ-06 | Get June's training log read by at least two other players. | secondary | At the ST-03 checkpoint, the DM records whether at least two players other than C3 have read June's training log (CL-16); if yes, achieved; if fewer than two, unmet. | ST-03 | — |

### 7. Knowledge boundary

#### 7.1 `known[]`

| `fact_id` | `how_learned` | `certainty` |
|---|---|---|
| F-08 | K:EV-09 | confirmed |
| F-11 | K:public | confirmed |
| L-02 | K:L-02 | confirmed |

#### 7.2 `unknown[]`

| `fact_id` | `why_unknown` |
|---|---|
| L-01 | U:not_told |

#### 7.3 `knowable_by_inference[]`

| `fact_id` | `inference_chain` | `needs_evidence` |
|---|---|---|
| F-01 | If the brake was pulled by hand and the echo names Voss, Voss released it to stop Marrow. | I:CL-11 |
| F-02 | The echo's man's voice and the torn cuff point to Voss; the gate log puts him on the track. | I:CL-11 |
| F-03 | If a person pulled the brake by hand, the responsible party is a person. | I:CL-11 |
| F-04 | The platform scene shows Marrow fell beside the turned drum. | I:CL-05 |
| F-05 | The echo shows Marrow naming Voss and the recut plate, and Voss answering that the record stays closed. | I:CL-11 |
| F-06 | If C5's inspection shows the pin removed and the lever pulled, the drum turned by hand. | I:CL-06 |
| F-07 | The gate log places Voss at the north gate at 21:36 and 21:51, around the 21:40 incident. | I:CL-10 |
| F-09 | June's blank 3 May log and her cleaner's tag show she was not running; with the official report, this shows a cover-up. | I:CL-16 |
| F-10 | The display plate has fresh file marks; the original plate differs. | I:CL-07 |
| F-12 | The gate log shows tag V-2 at 21:36 and 21:51; if V-2 is Voss's tag, he crossed the north gate. | I:CL-10 |

### 8. Must conceal

| `fact_id` | `from_whom` | `if_exposed` |
|---|---|---|
| F-09 | public | My coaching post is questioned and the log becomes evidence. |

### 9. Reasons to interact

| `target_id` | `reason` | `urgency` |
|---|---|---|
| C1 | She controls the archive and the old file. | opening |
| C2 | He answers every question about June with the same official line. | opening |
| C4 | He asks about June's shoes and the north straight; he knows more than a writer should. | midgame |
| C5 | He fixes the track lights and saw the north gate. | midgame |
| C6 | She closed June's case; she knows why. | midgame |

### 10. Alibi

Omitted: I was in the lodge at 21:40 and my movement is not disputed.

### 11. Opening line

I coach the Lantern Loop; June Alder ran it, and I still have her log.


## Booklet C4 — Jonah Alder (Seat 4)

### 0. Identity

- `character_id`: C4
- `player_seat`: 4
- `public_title`: The Visiting Writer
- `one_line_role`: Is searching for the truth about June Alder.

### 1. Public identity

A visiting science writer covering the observatory's survey for a coastal magazine. I am here for the retreat and the survey story.

### 2. Background

I was on the Lantern Loop at 21:36, against the curfew, looking at the north straight where June Alder died. I saw a hooded figure in a navy retreat jacket cross the north gate and enter the Meridian Room service door. I stayed hidden and said nothing until now.

### 3. Relationships

| `target_id` | `public_relation` | `true_relation` | `knows_true_nature` | `tension` |
|---|---|---|---|---|
| C1 | Visitor and archivist | C1 gave me archive access; I have not told her why I wanted it | yes | The favor C1 did without asking why |
| C2 | Writer and deputy director | [withheld until CL-11 / ST-02] | no | The name Voss will not say |
| C3 | Writer and coach | C4 asked C3 about June's training; C3 still thinks he is only a writer | yes | The questions he asks about June's shoes |
| C5 | Writer and mechanic | C4 asked C5 about the service door; C5 answered too quickly | yes | The service door C5 says he locked |
| C6 | Writer and counselor | C4 is June's brother; he has not told C6 | yes | The letter C4 keeps in his jacket |

### 4. Private information

| `fact_id` | `content` | `others_know` | `disclosure_value` |
|---|---|---|---|
| F-09 | I am June Alder's brother. I believe her death was concealed; I have her letter. | C2 | favourable |
| F-12 | I saw a hooded figure cross the north gate at 21:36; I did not see the face. | C2 | favourable |
| F-08 | I heard C1 call us; Marrow was found in the Meridian Room. | C1, C2, C3, C4, C5, C6 | neutral |

### 5. Secrets

| `secret_id` | `content` | `secret_type` | `kept_from` | `exposure_consequence` | `revealed_at` | `protects` |
|---|---|---|---|---|---|---|
| SEC-06 | I am June Alder's brother and came to the retreat to find who concealed her death. | actively_hidden | public | My testimony is treated as revenge and I am accused of trespassing. | ST-03 | F-09 |
| SEC-07 | I was on the track at 21:36 and saw a hooded figure enter the service door. | actively_hidden | public | I am blamed for breaking curfew and my sighting is discounted. | ST-03 | F-12 |

### 6. Objectives

| `objective_id` | `text` | `priority` | `success_criteria` | `judged_at` | `conflicts_with` |
|---|---|---|---|---|---|
| OBJ-07 | Make C2 publicly admit that June Alder's death was concealed. | primary | At final settlement, the DM checks the ST-04 record for a public admission by C2 that June Alder's death was concealed: if END-02 is selected and that admission is recorded, achieved; if END-02 is not selected or no admission is recorded, unmet. | END-02 | OBJ-03 |
| OBJ-08 | Choose publicly whether to forgive C2 without denying June's death. | secondary | At the ST-04 checkpoint, the DM records whether C4 has made a public statement naming C2 that either forgives C2 after an admission or refuses forgiveness while affirming the concealment; if either statement is recorded, achieved; if none, unmet. | ST-04 | — |

### 7. Knowledge boundary

#### 7.1 `known[]`

| `fact_id` | `how_learned` | `certainty` |
|---|---|---|
| F-08 | K:EV-09 | confirmed |
| F-11 | K:public | confirmed |
| L-02 | K:L-02 | confirmed |

#### 7.2 `unknown[]`

| `fact_id` | `why_unknown` |
|---|---|
| L-01 | U:not_told |

#### 7.3 `knowable_by_inference[]`

| `fact_id` | `inference_chain` | `needs_evidence` |
|---|---|---|
| F-01 | If the brake was pulled by hand and the echo names Voss, Voss released it to stop Marrow. | I:CL-11 |
| F-02 | The gate log shows Voss's tag at 21:36; I saw a navy jacket enter the service door at that time. | I:CL-10 |
| F-03 | If a person pulled the brake by hand, the responsible party is a person. | I:CL-10 |
| F-04 | The platform scene shows Marrow fell beside the turned drum. | I:CL-05 |
| F-05 | The echo shows Marrow naming Voss and the recut plate, and Voss answering that the record stays closed. | I:CL-11 |
| F-06 | If C5's inspection shows the pin removed and the lever pulled, the drum turned by hand. | I:CL-06 |
| F-07 | The gate log and the 21:42 echo place the incident around 21:40. | I:CL-10 |
| F-09 | June's letter says Voss recut the plate and Marrow told her to stay silent; with the old report, this shows the cover-up. | I:CL-08 |
| F-10 | The letter and the original plate show the display plate was recut. | I:CL-08 |
| F-12 | The gate log shows tag V-2 at 21:36 and 21:51; if V-2 is Voss's tag, he crossed the north gate. | I:CL-10 |

### 8. Must conceal

| `fact_id` | `from_whom` | `if_exposed` |
|---|---|---|
| F-09 | public | My testimony is treated as revenge and I am accused of trespassing. |
| F-12 | public | I am blamed for breaking curfew and my sighting is discounted. |

### 9. Reasons to interact

| `target_id` | `reason` | `urgency` |
|---|---|---|
| C1 | She gave me archive access; she knows what is in the cabinet. | opening |
| C2 | He answers every question about June with the official line. | opening |
| C3 | She knew June and has June's training log. | opening |
| C5 | He knows the service door and the brake. | midgame |
| C6 | She closed the review of June's death. | midgame |

### 10. Alibi

Omitted: I did not give the others a claimed location for 21:40; I was on the track and hid there.

### 11. Opening line

I came to write about the survey; I am more interested in the track.

## Booklet C5 — Elias Rook (Seat 5)

### 0. Identity

- `character_id`: C5
- `player_seat`: 5
- `public_title`: The Instrument Mechanic
- `one_line_role`: Holds the maintenance keys and knows the brake mechanism.

### 1. Public identity

The observatory's instrument mechanic and custodian. I maintain the meridian drum, the star-chart projector and the Lantern Loop lights.

### 2. Background

At 21:40 I was in the generator shed restoring power after the storm. At 20:40 I had inspected the Meridian Room and left the service door unlatched. I tested the brake at 22:45 and saw the pin was gone.

### 3. Relationships

| `target_id` | `public_relation` | `true_relation` | `knows_true_nature` | `tension` |
|---|---|---|---|---|
| C1 | Mechanic and archivist | C5 saw C1 with the old plate; he has not asked | yes | The plate C5 saw on C1's desk |
| C2 | Mechanic and deputy director | [withheld until CL-14 / ST-03] | no | The maintenance log Voss signed |
| C3 | Mechanic and coach | C5 saw C3 on the track after curfew | yes | The curfew C3 breaks |
| C4 | Mechanic and writer | C5 saw C4 on the track at 21:36 but said nothing | yes | The figure C5 saw on the north straight |
| C6 | Mechanic and counselor | C5 resents C6 for closing the review | yes | The review C6 closed |

### 4. Private information

| `fact_id` | `content` | `others_know` | `disclosure_value` |
|---|---|---|---|
| F-06 | The brake is a manual lever; when I tested it at 22:45 the safety pin was gone and the drum turned. | C2 | favourable |
| F-01 | I believe someone pulled the brake by hand; the pin did not fall by itself. | C2 | favourable |
| F-08 | I heard C1 call us; Marrow was in the Meridian Room. | C1, C2, C3, C4, C5, C6 | neutral |

### 5. Secrets

| `secret_id` | `content` | `secret_type` | `kept_from` | `exposure_consequence` | `revealed_at` | `protects` |
|---|---|---|---|---|---|---|
| SEC-08 | I left the Meridian Room service door unlatched after my 20:40 inspection. | actively_hidden | public | I am blamed for letting someone in and my job is at risk. | ST-02 | F-06 |

### 6. Objectives

| `objective_id` | `text` | `priority` | `success_criteria` | `judged_at` | `conflicts_with` |
|---|---|---|---|---|---|
| OBJ-09 | Show that the brake was pulled by hand, not released by the storm. | primary | At final settlement, the DM checks the ST-02 brake-test record: if END-01 is selected and the public brake test (CL-06) was recorded by ST-02, achieved; if END-01 is not selected or no test was recorded, unmet. | END-01 | OBJ-03 |
| OBJ-10 | Keep my unlatched service door from being treated as the cause of the fall. | secondary | At the ST-04 checkpoint, the DM records whether at least one player has publicly stated that the service door was left unlatched but the brake was pulled by hand; if yes, achieved; if no such statement, unmet. | ST-04 | — |

### 7. Knowledge boundary

#### 7.1 `known[]`

| `fact_id` | `how_learned` | `certainty` |
|---|---|---|
| F-08 | K:EV-09 | confirmed |
| F-11 | K:public | confirmed |
| L-02 | K:L-02 | confirmed |

#### 7.2 `unknown[]`

| `fact_id` | `why_unknown` |
|---|---|
| F-09 | U:not_told |
| F-10 | U:no_access |
| L-01 | U:not_told |

#### 7.3 `knowable_by_inference[]`

| `fact_id` | `inference_chain` | `needs_evidence` |
|---|---|---|
| F-01 | If the safety pin was bent and removed and the lever pulled, someone pulled the brake by hand. | I:CL-03 |
| F-02 | The pin carries navy wool; Voss's torn cuff carries the pin loop. | I:CL-14 |
| F-03 | If a person pulled the brake by hand, the responsible party is a person. | I:CL-14 |
| F-04 | The platform scene shows Marrow fell beside the turned drum. | I:CL-05 |
| F-05 | Marrow's folder says she would name who asked her to stay silent. | I:CL-15 |
| F-06 | The bent pin and the missing safety pin show the brake was released by hand. | I:CL-03 |
| F-07 | The gate log puts Voss at the north gate at 21:36 and 21:51, around 21:40. | I:CL-10 |
| F-12 | The gate log shows tag V-2 at 21:36 and 21:51; if V-2 is Voss's tag, he crossed the north gate. | I:CL-10 |

### 8. Must conceal

| `fact_id` | `from_whom` | `if_exposed` |
|---|---|---|
| F-06 | public | I am blamed for letting someone in and my job is at risk. |

### 9. Reasons to interact

| `target_id` | `reason` | `urgency` |
|---|---|---|
| C1 | She has the archive key and the old plate. | opening |
| C2 | He signs my maintenance log and knows the service door. | opening |
| C3 | She runs the track at night and needs the north gate light. | midgame |
| C4 | He asked me about the service door and the track. | midgame |
| C6 | She closed the review and knows the old file. | midgame |

### 10. Alibi

- `claimed_time`: Friday, 14 November, 21:30–21:55
- `claimed_location`: Generator shed
- `claimed_with`: no one
- `is_true`: true
- `if_false_reason`: —

### 11. Opening line

I keep the drum running; tonight the storm and the brake both need checking.

## Booklet C6 — Dr. Simone Hart (Seat 6)

### 0. Identity

- `character_id`: C6
- `player_seat`: 6
- `public_title`: The Retreat Counselor
- `one_line_role`: Holds the confidential review of June Alder's death.

### 1. Public identity

The retreat's counselor and ethics lecturer. I lead the evening reflection and hold the confidential review files.

### 2. Background

I was in the lodge at 21:40 and heard C1 call the others at 21:43. Five years ago I closed the review of June Alder's death without interviewing her family. I kept the memo Marrow asked me to keep.

### 3. Relationships

| `target_id` | `public_relation` | `true_relation` | `knows_true_nature` | `tension` |
|---|---|---|---|---|
| C1 | Counselor and coordinator | C6 knows C1 typed the report and kept the file | yes | The file C1 kept after the review |
| C2 | Counselor and deputy director | C6 knows Voss asked her to close the review | yes | The request Voss made five years ago |
| C3 | Counselor and coach | C6 knows C3 was June's teammate and has never forgiven her | yes | The apology C6 never made |
| C4 | Counselor and writer | C6 knows C4 is June's brother and wants to protect him from the review | yes | The apology C6 owes June's family |
| C5 | Counselor and mechanic | C6 knows C5 left the door unlatched and said nothing | yes | The door C5 left open |

### 4. Private information

| `fact_id` | `content` | `others_know` | `disclosure_value` |
|---|---|---|---|
| F-05 | Marrow told me she would correct the record at 22:00; I believe Voss had reason to stop her. | C1, C2 | favourable |
| F-09 | I believe June Alder's death was concealed; I closed the review without the family. | C2 | harmful |
| F-08 | I heard C1 call us; Marrow was in the Meridian Room. | C1, C2, C3, C4, C5, C6 | neutral |

### 5. Secrets

| `secret_id` | `content` | `secret_type` | `kept_from` | `exposure_consequence` | `revealed_at` | `protects` |
|---|---|---|---|---|---|---|
| SEC-09 | I closed the review of June Alder's death without interviewing the family. | actively_hidden | public | My professional standing and the retreat's trust break. | ST-03 | L-02 |
| SEC-10 | I kept a memo saying Marrow asked me to close the review quietly. | actively_hidden | public | The memo becomes evidence that the review was directed. | ST-03 | L-02 |

### 6. Objectives

| `objective_id` | `text` | `priority` | `success_criteria` | `judged_at` | `conflicts_with` |
|---|---|---|---|---|---|
| OBJ-11 | Make sure June Alder's family account is heard by the group before the final accusation. | primary | At final settlement, the DM checks the ST-03 record: if END-01 is selected and C4 publicly stated he is June Alder's brother before at least three players by the end of ST-03, achieved; if END-01 is not selected or the account was not heard by three players, unmet. | END-01 | OBJ-03 |
| OBJ-12 | Acknowledge publicly that I closed the review without interviewing June's family. | secondary | At the ST-04 checkpoint, the DM records whether C6 has publicly stated that she closed the 3 May review without interviewing the family; if yes, achieved; if no, unmet. | ST-04 | — |

### 7. Knowledge boundary

#### 7.1 `known[]`

| `fact_id` | `how_learned` | `certainty` |
|---|---|---|
| F-08 | K:EV-09 | confirmed |
| F-11 | K:public | confirmed |
| L-02 | K:L-02 | confirmed |

#### 7.2 `unknown[]`

| `fact_id` | `why_unknown` |
|---|---|
| L-01 | U:not_told |

#### 7.3 `knowable_by_inference[]`

| `fact_id` | `inference_chain` | `needs_evidence` |
|---|---|---|
| F-01 | If Marrow planned to correct the record and the brake was pulled by hand, Voss stopped her. | I:CL-15 |
| F-02 | Marrow's draft names who asked her to stay silent; the torn cuff and gate log point to Voss. | I:CL-15 |
| F-03 | If a person pulled the brake by hand, the responsible party is a person. | I:CL-15 |
| F-04 | The platform scene shows Marrow fell beside the turned drum. | I:CL-05 |
| F-05 | Marrow's draft says she would show the original plate and June's letter and name who asked her to stay silent. | I:CL-15 |
| F-06 | If C5's inspection shows the pin removed and the lever pulled, the drum turned by hand. | I:CL-06 |
| F-07 | The 21:42 playback and 21:43 discovery place the incident at 21:40. | I:CL-12 |
| F-09 | June's letter says Voss recut the plate and Marrow told her to stay silent; with the closed review, this shows the cover-up. | I:CL-08 |
| F-10 | The original plate differs from the display plate; the difference shows the display plate was recut. | I:CL-09 |
| F-12 | The gate log shows tag V-2 at 21:36 and 21:51; if V-2 is Voss's tag, he crossed the north gate. | I:CL-10 |

### 8. Must conceal

| `fact_id` | `from_whom` | `if_exposed` |
|---|---|---|
| F-09 | public | My professional standing and the retreat's trust break. |

### 9. Reasons to interact

| `target_id` | `reason` | `urgency` |
|---|---|---|
| C1 | She typed the report I signed; she kept the file. | opening |
| C2 | He asked me to close the review; he knows what Marrow planned. | opening |
| C3 | She was June's teammate and has never forgiven me. | midgame |
| C4 | He is June's brother; I owe him an answer. | midgame |
| C5 | He left the service door open and resents me. | midgame |

### 10. Alibi

Omitted: I was in the lodge at 21:40 and my movement is not disputed.

### 11. Opening line

I am here to hold the room together; that does not mean the old file stays closed.


# Stage 4 — Clue Cards and Clue System List

All metadata in this stage is DM-only. Each recipient receives only the `card_text` of a clue they are eligible to obtain and actually receive after its stage opens and its trigger fires. The DM records actual receipt in the play record.

## Card CL-01 — Marrow's Planner Note

- `clue_id`: CL-01
- `clue_name`: Marrow's Planner Note
- `carrier_type`: object
- `observable_layer`: A handwritten line in Marrow's desk planner for Friday: "22:00 — correct the record. Original plate + June's letter." The page is creased and freshly marked.
- `available_at_stage`: ST-01
- `trigger_condition`: Search Marrow's desk in the Meridian Room; or C6 shows the planner after recalling Marrow writing it.
- `accessible_to`: public
- `supports_fact`: F-05, F-09, F-10
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: CL-07, CL-08, CL-15
- `fallback_clue_id`: CL-15
- `card_text`: In Marrow's desk planner, a handwritten line for Friday reads: "22:00 — correct the record. Original plate + June's letter."

## Card CL-02 — Meridian Test Playback

- `clue_id`: CL-02
- `clue_name`: Meridian Test Playback
- `carrier_type`: scene
- `observable_layer`: At 22:18 lightning, the brass star-chart projector replays once the last 60 seconds of speech from the Meridian Room; a sentence spoken in the corridor is not replayed.
- `available_at_stage`: ST-01
- `trigger_condition`: DM-run rule demonstration at 22:18 in the Meridian Room.
- `accessible_to`: public
- `supports_fact`: F-11
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: CL-11
- `fallback_clue_id`: —
- `card_text`: Lightning flashes; the star-chart projector repeats once the last minute of voices from this room. Words spoken in the corridor are not repeated.

## Card CL-03 — Bent Safety Pin

- `clue_id`: CL-03
- `clue_name`: Bent Safety Pin
- `carrier_type`: object
- `observable_layer`: A brass safety pin, bent at the tip, lies under the chart platform; a thread of navy wool is caught in its loop.
- `available_at_stage`: ST-01
- `trigger_condition`: Search under the chart platform; or C5 identifies the pin as a brake safety pin.
- `accessible_to`: public
- `supports_fact`: F-06, F-02, F-01
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: CL-06, CL-14
- `fallback_clue_id`: CL-06
- `card_text`: Under the chart platform lies a brass safety pin, bent at the tip, with a thread of navy wool caught in its loop.

## Card CL-04 — Ajar Service Door

- `clue_id`: CL-04
- `clue_name`: Ajar Service Door
- `carrier_type`: scene
- `observable_layer`: The Meridian Room's east service door stands ajar; fresh track clay smears the threshold and the outside step. The door opens onto the Lantern Loop's north straight.
- `available_at_stage`: ST-01
- `trigger_condition`: Inspect the Meridian Room's east service door and outside step.
- `accessible_to`: public
- `supports_fact`: F-02, F-06
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: yes
- `herring_compatibility`: The open service door suggests an outsider entered from the track; the same door is the staff route from the north gate, and the clay matches Voss's cuff and the gate log, so it fits the true timeline.
- `cross_check_with`: CL-10, CL-14
- `fallback_clue_id`: CL-10
- `card_text`: The Meridian Room's east service door is ajar. Fresh track clay smears the threshold and outside step; the door opens onto the Lantern Loop.

## Card CL-05 — Fall Scene

- `clue_id`: CL-05
- `clue_name`: Fall Scene
- `carrier_type`: scene
- `observable_layer`: Marrow lies at the foot of the chart platform; the star-chart drum is turned a quarter-turn; a step stool is overturned beside her. A broken cup lies nearby.
- `available_at_stage`: ST-01
- `trigger_condition`: Examine the chart platform in the Meridian Room.
- `accessible_to`: public
- `supports_fact`: F-04, F-06, F-08
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: CL-06, CL-12
- `fallback_clue_id`: CL-12
- `card_text`: Marrow lies at the foot of the chart platform. The star-chart drum is turned a quarter-turn; a step stool is overturned beside her.

## Card CL-06 — Mechanic's Inspection

- `clue_id`: CL-06
- `clue_name`: Mechanic's Inspection
- `carrier_type`: testimony
- `observable_layer`: C5 says the brake lever was pulled by hand, the safety pin was removed first, and the drum turns under its counterweight when the lever is released.
- `available_at_stage`: ST-02
- `trigger_condition`: Ask C5 to inspect the brake after the 22:45 test (EV-11).
- `accessible_to`: C5, C1, C3
- `supports_fact`: F-06, F-02
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: CL-03, CL-05
- `fallback_clue_id`: CL-03
- `card_text`: C5 says the brake lever was pulled by hand, the safety pin was removed first, and the drum turns when the lever is released.

## Card CL-07 — Recut Plate

- `clue_id`: CL-07
- `clue_name`: Recut Plate
- `carrier_type`: object
- `observable_layer`: The brass star-chart plate on the Meridian Room display has fresh file marks around one notch; a paper label reads "Kestrel Proper Motion — corrected."
- `available_at_stage`: ST-02
- `trigger_condition`: Examine the brass plate on the Meridian Room display.
- `accessible_to`: public
- `supports_fact`: F-10, F-05
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: CL-08, CL-09
- `fallback_clue_id`: CL-09
- `card_text`: The brass plate on the Meridian Room display has fresh file marks around one notch. Its label reads "Kestrel Proper Motion — corrected."

## Card CL-08 — June's Letter

- `clue_id`: CL-08
- `clue_name`: June's Letter
- `carrier_type`: record
- `observable_layer`: A letter signed "June Alder", dated 2 May five years ago, says Voss recut the star-chart plate and Marrow told her to stay silent.
- `available_at_stage`: ST-02
- `trigger_condition`: Open the chart cabinet with C1's key; or C6 produces the review copy.
- `accessible_to`: C1, C6, C4
- `supports_fact`: F-09, F-05, F-10
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: CL-07, CL-09, CL-15
- `fallback_clue_id`: CL-15
- `card_text`: A letter signed "June Alder", dated 2 May five years ago, states that Voss recut the star-chart plate and Marrow told her to stay silent.

## Card CL-09 — Original Plate

- `clue_id`: CL-09
- `clue_name`: Original Plate
- `carrier_type`: object
- `observable_layer`: A second brass plate in the chart cabinet has a different notch and a stamped calibration date; it matches the display plate's filed area.
- `available_at_stage`: ST-03
- `trigger_condition`: Open the locked chart cabinet with the archive key; or C4 produces the plate he was shown.
- `accessible_to`: C1, C4
- `supports_fact`: F-10, F-05
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: CL-07, CL-08
- `fallback_clue_id`: CL-07
- `card_text`: A second brass plate in the chart cabinet shows a different notch and a stamped calibration date. It matches the filed area on the display plate.

## Card CL-10 — Gate Timing Log

- `clue_id`: CL-10
- `clue_name`: Gate Timing Log
- `carrier_type`: record
- `observable_layer`: The north gate timing post log for 14 November lists tag V-2 at 21:36 and 21:51; other tags appear at 21:20, 21:30 and 21:47.
- `available_at_stage`: ST-02
- `trigger_condition`: Read the north gate timing post log in the track hut.
- `accessible_to`: public
- `supports_fact`: F-12, F-02, F-07, F-03
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: CL-04, CL-13, CL-14
- `fallback_clue_id`: CL-13
- `card_text`: The north gate timing log for 14 November lists tag V-2 at 21:36 and 21:51. Other tags appear at 21:20, 21:30 and 21:47.

## Card CL-11 — Echo Testimony

- `clue_id`: CL-11
- `clue_name`: Echo Testimony
- `carrier_type`: testimony
- `observable_layer`: C1 states that at 21:42 the Meridian Room replayed Marrow saying "You recut the plate, Adrian. Tonight I tell the Alders everything," then a man saying "Then the record stays closed."
- `available_at_stage`: ST-02
- `trigger_condition`: After the ST-01 demonstration, ask C1 to describe the 21:42 playback.
- `accessible_to`: C1
- `supports_fact`: F-05, F-02, F-07, F-01
- `reliability`: incomplete
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: CL-06, CL-10
- `fallback_clue_id`: CL-15
- `card_text`: C1 heard the room replay at 21:42: Marrow — "You recut the plate, Adrian. Tonight I tell the Alders everything"; a man — "Then the record stays closed."

## Card CL-12 — Discovery Timeline

- `clue_id`: CL-12
- `clue_name`: Discovery Timeline
- `carrier_type`: record
- `observable_layer`: C1's signed statement: at 21:42 he heard the playback; at 21:43 he found Marrow at the foot of the chart platform; at 21:44 he called the others.
- `available_at_stage`: ST-03
- `trigger_condition`: Ask C1 for his written statement after the 21:43 discovery.
- `accessible_to`: C1
- `supports_fact`: F-07, F-08
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: CL-05, CL-11
- `fallback_clue_id`: CL-05
- `card_text`: C1's signed statement: at 21:42 he heard the playback; at 21:43 he found Marrow at the foot of the chart platform; at 21:44 he called the others.

## Card CL-13 — Alder's Testimony

- `clue_id`: CL-13
- `clue_name`: Alder's Testimony
- `carrier_type`: testimony
- `observable_layer`: C4 states he is June Alder's brother; at 21:36 he saw a hooded figure in a navy retreat jacket cross the north gate and enter the Meridian Room service door.
- `available_at_stage`: ST-03
- `trigger_condition`: Ask C4 why he was on the track at 21:36.
- `accessible_to`: C4
- `supports_fact`: F-12, F-02, F-09
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: CL-10, CL-14
- `fallback_clue_id`: CL-10
- `card_text`: C4 states he is June Alder's brother. At 21:36 he saw a hooded figure in a navy retreat jacket cross the north gate and enter the Meridian Room service door.

## Card CL-14 — Torn Cuff

- `clue_id`: CL-14
- `clue_name`: Torn Cuff
- `carrier_type`: object
- `observable_layer`: Voss's navy retreat jacket has a fresh tear at the left cuff; a brass pin loop and track clay are caught in the lining.
- `available_at_stage`: ST-03
- `trigger_condition`: Inspect Voss's navy retreat jacket in the lodge cloakroom.
- `accessible_to`: public
- `supports_fact`: F-02, F-06, F-12
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: CL-03, CL-10
- `fallback_clue_id`: CL-03
- `card_text`: Voss's navy retreat jacket has a fresh tear at the left cuff. A brass pin loop and track clay are caught in the lining.

## Card CL-15 — Announcement Draft

- `clue_id`: CL-15
- `clue_name`: Announcement Draft
- `carrier_type`: record
- `observable_layer`: A typed page in Marrow's folder reads: "At 22:00 I will show the original plate and June Alder's letter, and name who asked me to stay silent."
- `available_at_stage`: ST-04
- `trigger_condition`: Search Marrow's folder in the Meridian Room desk after ST-04 opens.
- `accessible_to`: C1, C6
- `supports_fact`: F-05, F-09, F-10
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: CL-08, CL-09
- `fallback_clue_id`: CL-01
- `card_text`: A typed page in Marrow's folder reads: "At 22:00 I will show the original plate and June Alder's letter, and name who asked me to stay silent."

## Card CL-16 — June's Training Log

- `clue_id`: CL-16
- `clue_name`: June's Training Log
- `carrier_type`: record
- `observable_layer`: A pocket notebook headed "June Alder — Lantern Loop log" ends on 2 May; the page for 3 May is blank, and a dry-cleaning tag for track shoes is clipped inside.
- `available_at_stage`: ST-02
- `trigger_condition`: Ask C3 about June Alder's training record.
- `accessible_to`: C3
- `supports_fact`: F-09
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: CL-08
- `fallback_clue_id`: —
- `card_text`: A pocket notebook headed "June Alder — Lantern Loop log" ends on 2 May; the 3 May page is blank, with a dry-cleaning tag for track shoes clipped inside.

## Clue System List (System Register)

| `clue_id` | `clue_name` | `carrier_type` | `available_at_stage` | `accessible_to` | `supports_fact` | `reliability` | `if_false` | `is_red_herring` | `cross_check_with` | `essential` | `fallback_clue_id` |
|---|---|---|---|---|---|---|---|---|---|---|---|
| CL-01 | Marrow's Planner Note | object | ST-01 | public | F-05, F-09, F-10 | reliable | — | no | CL-07, CL-08, CL-15 | yes | CL-15 |
| CL-02 | Meridian Test Playback | scene | ST-01 | public | F-11 | reliable | — | no | CL-11 | no | — |
| CL-03 | Bent Safety Pin | object | ST-01 | public | F-06, F-02, F-01 | reliable | — | no | CL-06, CL-14 | yes | CL-06 |
| CL-04 | Ajar Service Door | scene | ST-01 | public | F-02, F-06 | reliable | — | yes | CL-10, CL-14 | yes | CL-10 |
| CL-05 | Fall Scene | scene | ST-01 | public | F-04, F-06, F-08 | reliable | — | no | CL-06, CL-12 | yes | CL-12 |
| CL-06 | Mechanic's Inspection | testimony | ST-02 | C5, C1, C3 | F-06, F-02 | reliable | — | no | CL-03, CL-05 | yes | CL-03 |
| CL-07 | Recut Plate | object | ST-02 | public | F-10, F-05 | reliable | — | no | CL-08, CL-09 | yes | CL-09 |
| CL-08 | June's Letter | record | ST-02 | C1, C6, C4 | F-09, F-05, F-10 | reliable | — | no | CL-07, CL-09, CL-15 | yes | CL-15 |
| CL-09 | Original Plate | object | ST-03 | C1, C4 | F-10, F-05 | reliable | — | no | CL-07, CL-08 | yes | CL-07 |
| CL-10 | Gate Timing Log | record | ST-02 | public | F-12, F-02, F-07, F-03 | reliable | — | no | CL-04, CL-13, CL-14 | yes | CL-13 |
| CL-11 | Echo Testimony | testimony | ST-02 | C1 | F-05, F-02, F-07, F-01 | incomplete | — | no | CL-06, CL-10 | yes | CL-15 |
| CL-12 | Discovery Timeline | record | ST-03 | C1 | F-07, F-08 | reliable | — | no | CL-05, CL-11 | yes | CL-05 |
| CL-13 | Alder's Testimony | testimony | ST-03 | C4 | F-12, F-02, F-09 | reliable | — | no | CL-10, CL-14 | yes | CL-10 |
| CL-14 | Torn Cuff | object | ST-03 | public | F-02, F-06, F-12 | reliable | — | no | CL-03, CL-10 | yes | CL-03 |
| CL-15 | Announcement Draft | record | ST-04 | C1, C6 | F-05, F-09, F-10 | reliable | — | no | CL-08, CL-09 | yes | CL-01 |
| CL-16 | June's Training Log | record | ST-02 | C3 | F-09 | reliable | — | no | CL-08 | no | — |

### System-Level Checks

| check | result | evidence |
|---|---|---|
| Coverage: every core fact F-01…F-08 has a reliable or incomplete clue | PASS | F-01 CL-03/CL-11/CL-14; F-02 CL-03/CL-04/CL-10/CL-11/CL-13/CL-14; F-03 CL-10; F-04 CL-05/CL-12; F-05 CL-01/CL-07/CL-08/CL-09/CL-11/CL-15; F-06 CL-03/CL-04/CL-05/CL-06/CL-14; F-07 CL-10/CL-11/CL-12; F-08 CL-05/CL-12. |
| Redundancy: every essential clue has a fallback and two access paths | PASS | CL-01/15, CL-03/06, CL-04/10, CL-05/12, CL-06/03, CL-07/09, CL-08/15, CL-09/07, CL-10/13, CL-11/15, CL-12/05, CL-13/10, CL-14/03, CL-15/01; access via search, testimony or record. |
| Distribution: each clue opens in exactly one stage; each stage opens at least one clue | PASS | ST-01: CL-01…CL-05; ST-02: CL-06, CL-07, CL-08, CL-10, CL-11, CL-16; ST-03: CL-09, CL-12, CL-13, CL-14; ST-04: CL-15. |
| Discrimination: deliberately_false + misleading ≤ one third; at least one reliable | PASS | 0 misleading/deliberately_false; 1 incomplete (CL-11); 15 reliable; ratio 1/16. |


# Stage 5 — Host Guide

**Digest re-injection:** the §16 Facts Digest above is carried verbatim into Stage 5. The truth sections below are copied from the frozen CFT, not rewritten.

## 0. Cover

- `title`: The Meridian Echo
- `player_count`: 6
- `playtime_minutes`: 120
- `difficulty`: hard
- `tone`: Unsettling, emotionally serious and tense, with moments of empathy rather than horror spectacle.
- `setting`: A remote island astronomy retreat with an outdoor running circuit, temporarily isolated during a storm. The setting permits a limited supernatural phenomenon but otherwise follows consistent physical rules.
- `genre`: speculative mystery and interpersonal drama
- `supernatural`: true
- `one_line_premise`: Six guests at a storm-cut island observatory must decide why their director fell in the Meridian Room before the ferry returns.

### 0.1 Input Echo

| `input_field` | `value` | `enforced_in` | `verified_by` |
|---|---|---|---|
| `theme_items` | Running Track; Star Chart; Forgiveness | TA (theme anchors) | all three present; at least two structural |
| `players` | 6 | C registry | character count equals value |
| `setting` | A remote island astronomy retreat with an outdoor running circuit, temporarily isolated during a storm. The setting permits a limited supernatural phenomenon but otherwise follows consistent physical rules. | F-08, EV locations | every location fits the setting |
| `genre` | speculative mystery and interpersonal drama | F-01, card tone | no genre contradiction |
| `tone` | Unsettling, emotionally serious and tense, with moments of empathy rather than horror spectacle. | `card_text`, DM narration | no comic/gore mismatch |
| `difficulty` | hard | clue count, cross-check depth | solvable at the stated level |
| `supernatural` | true | F-06, F-11 | method matches the flag |
| `playtime_minutes` | 120 | ST durations | sum ≤ value |
| `forbidden_elements` | time travel or retrospective alteration of established facts; amnesia as a convenient explanation for missing information; a supernatural revelation that directly announces the final answer; puzzles requiring external astronomical data or specialist knowledge; graphic violence | all documents | one "absent" check per item |
| `special_requirements` | Use exactly one clearly stated supernatural rule and demonstrate its limits to players before any deduction depends on it. Provide two distinct obtainable evidence routes to the main conclusion, with neither route depending on DM-only facts. Give all six characters individually adjudicable personal objectives and a meaningful contribution, include at least two reachable endings, and give the DM explicit rules for simultaneous or conflicting ending triggers. Keep the central truth fixed across all endings and fit the intended rounds, final accusation and adjudication into 120 minutes. | named design element per clause | requirement-by-requirement check |

## 1. DM Only: Full Background and Hidden Truth

### 1.1 The Truth in One Sentence

`F-01` (`central_truth`): At 21:40 Friday, Dr. Adrian Voss released the Meridian Room's drum brake, striking Dr. Ilse Marrow and causing her fatal fall, to hide his falsified star chart and the cover-up of June Alder's death.

### 1.2 Fact List

| `fact_id` | field | value |
|---|---|---|
| F-01 | `central_truth` | At 21:40 Friday, Dr. Adrian Voss released the Meridian Room's drum brake, striking Dr. Ilse Marrow and causing her fatal fall, to hide his falsified star chart and the cover-up of June Alder's death. |
| F-02 | `responsible_party` | C2 |
| F-03 | `responsible_party_type` | person |
| F-04 | `affected_target` | Dr. Ilse Marrow, struck by the rotating star-chart drum and thrown from the chart platform, suffering a fatal head injury. |
| F-05 | `motive` | To prevent Dr. Ilse Marrow from announcing at the 22:00 session that Voss had recut the Kestrel Proper Motion star-chart plate and had helped conceal June Alder's death five years earlier. |
| F-06 | `method` | Voss pulled the manual release lever on the meridian drum brake while Marrow stood on the chart platform; the counterweight turned the drum into her path and she fell. |
| F-07 | `incident_time` | Friday, 14 November, 21:40. |
| F-08 | `incident_location` | Meridian Room, Kestrel Point Observatory, Kestrel Isle. |
| F-09 | `supporting_fact_june_alder_cover_up` | Five years earlier, on 3 May, June Alder fell from the Upper Gallery during an argument with Voss; Marrow and Voss carried her to the Lantern Loop and reported her death as a running accident. |
| F-10 | `supporting_fact_recut_plate` | The Kestrel Proper Motion star-chart plate on display in the Meridian Room was recut to hide a calibration error; the original plate is stored in the chart cabinet. |
| F-11 | `supporting_fact_meridian_echo_rule` | Within the Meridian Room, each lightning flash replays once the last 60 seconds of speech spoken in that room since the previous flash; it carries sound only, no images, and cannot change what happened. |
| F-12 | `supporting_fact_north_gate_crossings` | Voss crossed the Lantern Loop's north gate at 21:36 and 21:51 on 14 November, as recorded by the gate timing post. |

### 1.3 Knowledge Matrix

Opening snapshot. One row per fact and per registered lie; one column per character.

| `fact_id` | C1 | C2 | C3 | C4 | C5 | C6 |
|---|---|---|---|---|---|---|
| F-01 | I:CL-06 | K:EV-07 | I:CL-11 | I:CL-11 | I:CL-03 | I:CL-15 |
| F-02 | I:CL-06 | K:EV-07 | I:CL-11 | I:CL-10 | I:CL-14 | I:CL-15 |
| F-03 | I:CL-06 | K:EV-07 | I:CL-11 | I:CL-10 | I:CL-14 | I:CL-15 |
| F-04 | I:CL-05 | K:EV-07 | I:CL-05 | I:CL-05 | I:CL-05 | I:CL-05 |
| F-05 | K:EV-08 | K:EV-07 | I:CL-11 | I:CL-11 | I:CL-15 | I:CL-15 |
| F-06 | I:CL-06 | K:EV-07 | I:CL-06 | I:CL-06 | I:CL-03 | I:CL-06 |
| F-07 | I:CL-12 | K:EV-07 | I:CL-10 | I:CL-10 | I:CL-10 | I:CL-12 |
| F-08 | K:EV-09 | K:EV-07 | K:EV-09 | K:EV-09 | K:EV-09 | K:EV-09 |
| F-09 | I:CL-08 | K:EV-02 | I:CL-16 | I:CL-08 | U:not_told | I:CL-08 |
| F-10 | I:CL-09 | K:EV-01 | I:CL-07 | I:CL-08 | U:no_access | I:CL-09 |
| F-11 | K:public | K:public | K:public | K:public | K:public | K:public |
| F-12 | I:CL-10 | K:EV-06 | I:CL-10 | I:CL-10 | I:CL-10 | I:CL-10 |
| L-01 | U:not_told | K:L-01 | U:not_told | U:not_told | U:not_told | U:not_told |
| L-02 | K:L-02 | K:L-02 | K:L-02 | K:L-02 | K:L-02 | K:L-02 |

### 1.4 Theme Anchors

| `theme_item` | `structural_role` | `carried_by_field` | `is_structural` | `use_notes` |
|---|---|---|---|---|
| Running Track | timeline | F-12 | yes | The Lantern Loop's north gate timing post places Voss on the track at 21:36 and 21:51; C4's sighting and the service door connect the loop to the Meridian Room (EV-06, CL-04, CL-10, CL-13). |
| Star Chart | clue system / motive | F-10 | yes | The recut Kestrel Proper Motion plate is the motive; the meridian drum and brake are the method (F-06, CL-03, CL-06, CL-07, CL-09, CL-15). |
| Forgiveness | solution / relationships | OBJ-08 | yes | C4's public forgiveness or refusal after C2's admission is part of END-02 and C4's secondary objective; C6's closed review and C1's typed report shape the choice (END-02, OBJ-08, SEC-01, SEC-09). |

### 1.5 Deception Register (Quoted)

| `lie_id` | `speaker` | `claim` | `truth_ref` | `intent` | `first_told` | `exposed_by` | `believed_by` |
|---|---|---|---|---|---|---|---|
| L-01 | C2 | I was in the lodge study from 21:20 until 22:00 and never went to the track. | F-12 | avoid_blame | ST-01 | CL-10, CL-13, CL-14 | C6 |
| L-02 | C2 | June Alder slipped on the wet track during a night run; her death was an accident. | F-09 | protect_self | ST-01 | CL-08, CL-09, CL-13, CL-15, CL-16 | C5 |

- L-01 is exposed before adjudication by CL-10 (gate log), CL-13 (C4 sighting) and CL-14 (torn cuff/clay). L-02 is exposed by CL-08, CL-09, CL-13, CL-15 and CL-16.
- C6 accepts L-01 when she hears it in ST-01; the DM records `K:L-01` for C6 only after the claim is actually told. C5 accepts L-02 from the official account.

## 2. Starting Situation

- Place and time: Kestrel Point Observatory, Kestrel Isle, Friday, 14 November, 22:00, during Storm Halcyon. The ferry has been cut since 18:30; no boat leaves before dawn.
- Initial position of each character: C1 in the Meridian Room corridor after calling the others; C2 in the Retreat Lodge study, claiming he never left; C3 in the Retreat Lodge; C4 in the Retreat Lodge, hiding that he was on the track; C5 in the generator shed, then the lodge; C6 in the Retreat Lodge. Marrow is dead at the foot of the chart platform in the Meridian Room.
- Opening public information: Dr. Ilse Marrow was found at 21:43 in the Meridian Room; the storm has cut the ferry; five years ago a student, June Alder, died on the Lantern Loop in what the official file calls a running accident; the Meridian Room's star-chart projector is known to replay speech under lightning (F-11).
- Materials handed out: six booklets (C1–C6), the public briefing card, the rules card, and the ST-01 card CL-02 after the demonstration. CL-01, CL-03, CL-04, CL-05 are placed for search at ST-01. No other card is released early.
- Opening narration points:
  1. The storm has closed the ferry and the island's power is unstable.
  2. Marrow was found at 21:43 at the foot of the chart platform; the drum is turned a quarter-turn.
  3. Five years ago June Alder died on the Lantern Loop; the official file says running accident.
  4. The Meridian Room has one strange property; the group will test it before using it.
  5. Everyone will be asked for their account of 21:40.

## 3. Stages

| `stage_id` | `stage_goal` | `duration_minutes` | `opens_clues` | `opens_events` | `end_condition` |
|---|---|---|---|---|---|
| ST-01 | Establish the storm isolation, demonstrate the Meridian Echo's limits, and secure the first scene and opening statements. | 25 | CL-01, CL-02, CL-03, CL-04, CL-05 | EV-10 | Every player has stated where they were at 21:40 and named one item or person they want examined. |
| ST-02 | Test the brake, read the track record, and surface the echo and the old chart dispute. | 30 | CL-06, CL-07, CL-08, CL-10, CL-11, CL-16 | EV-11 | Every player has seen or heard at least one ST-02 clue and the group has named two conflicting accounts of 21:40. |
| ST-03 | Open the archive, break the alibi, and make the Alder family connection public. | 30 | CL-09, CL-12, CL-13, CL-14 | EV-12 | Every player has named a suspect once and at least one public accusation has been recorded. |
| ST-04 | Present the final case, record the final accusations, select the ending, settle objectives and announce winners. | 35 | CL-15 | — | The DM has recorded final accusations, selected the ending by priority, filled settlement, and announced winners. |

### 3.1 Rule Demonstration Before Deduction (ST-01)

The DM runs EV-10 before releasing CL-11 or allowing any argument from the Echo. At 22:18 the DM has C5 and C3 speak test lines in the Meridian Room: an older line more than 60 seconds before the flash, and a short line inside the last 60 seconds. A third player speaks a line in the corridor. On the lightning flash, the room replays only the last-60-second room line once; the older line and the corridor line are not replayed. This demonstrates the four limits: sound only, room-bound, last 60 seconds, once per flash. CL-11 is not released until ST-02, after this demonstration.

## 4. Clue Release Schedule

| `clue_id` | `available_at_stage` | `trigger_condition` | `delivery_form` | `accessible_to` |
|---|---|---|---|---|
| CL-01 | ST-01 | Search Marrow's desk in the Meridian Room; or C6 shows the planner after recalling Marrow writing it. | Handwritten planner on the Meridian Room desk; C6 may confirm the line. | public |
| CL-02 | ST-01 | DM-run rule demonstration at 22:18 in the Meridian Room. | Live scene; DM narrates the replay and the non-replay. | public |
| CL-03 | ST-01 | Search under the chart platform; or C5 identifies the pin as a brake safety pin. | Physical pin placed under the platform; C5 can identify it. | public |
| CL-04 | ST-01 | Inspect the Meridian Room's east service door and outside step. | Scene description at the east door; DM describes clay and the outside step. | public |
| CL-05 | ST-01 | Examine the chart platform in the Meridian Room. | Scene description at the platform; DM describes drum, stool and cup. | public |
| CL-06 | ST-02 | Ask C5 to inspect the brake after the 22:45 test (EV-11). | C5 speaks after the brake test; card given to C5, C1 or C3. | C5, C1, C3 |
| CL-07 | ST-02 | Examine the brass plate on the Meridian Room display. | Display plate on the wall; DM describes file marks and label. | public |
| CL-08 | ST-02 | Open the chart cabinet with C1's key; or C6 produces the review copy. | Letter in the chart cabinet or C6's review file; card to C1, C6 or C4. | C1, C6, C4 |
| CL-09 | ST-03 | Open the locked chart cabinet with the archive key; or C4 produces the plate he was shown. | Original plate in the cabinet; C1 or C4 presents it. | C1, C4 |
| CL-10 | ST-02 | Read the north gate timing post log in the track hut. | Logbook at the track hut; DM reads the V-2 entries. | public |
| CL-11 | ST-02 | After the ST-01 demonstration, ask C1 to describe the 21:42 playback. | C1's spoken account; card given to C1. | C1 |
| CL-12 | ST-03 | Ask C1 for his written statement after the 21:43 discovery. | C1's signed statement; card given to C1. | C1 |
| CL-13 | ST-03 | Ask C4 why he was on the track at 21:36. | C4's spoken account; card given to C4. | C4 |
| CL-14 | ST-03 | Inspect Voss's navy retreat jacket in the lodge cloakroom. | Jacket in the cloakroom; DM describes cuff, pin loop and clay. | public |
| CL-15 | ST-04 | Search Marrow's folder in the Meridian Room desk after ST-04 opens. | Typed page in Marrow's folder; card to C1 or C6. | C1, C6 |
| CL-16 | ST-02 | Ask C3 about June Alder's training record. | C3's pocket notebook; card given to C3. | C3 |

## 5. Events

| `event_id` | `scope` | `event_time` | `event_location` | `participants` | `observable_action` | `observable_by` | `establishes` | `branch_effect` |
|---|---|---|---|---|---|---|---|---|
| EV-01 | backstory | 3 May, 21:20 | Upper Gallery | C2, June Alder (NPC) | June Alder points at a star-chart plate and speaks to Voss; Voss grips her wrist. | C2 | F-09, F-10 | — |
| EV-02 | backstory | 3 May, 21:32 | Upper Gallery | C2, June Alder (NPC) | June Alder falls backward over the gallery rail to the floor below. | C2 | F-09 | — |
| EV-03 | backstory | 3 May, 21:50 | Lantern Loop, north straight | C2, Marrow (NPC), June Alder (NPC) | Voss and Marrow carry June Alder onto the track and lay her beside the north straight. | C2 | F-09 | — |
| EV-04 | backstory | 3 May, 22:10 | Chart Cabinet | Marrow (NPC) | Marrow removes the original star-chart plate from the display and locks it in the chart cabinet. | none | F-10 | — |
| EV-05 | backstory | 14 November, 20:50 | Meridian Room | Marrow (NPC) | Marrow places the original plate and June Alder's letter on the chart desk. | none | F-09, F-10 | — |
| EV-06 | backstory | 14 November, 21:36 | Lantern Loop, north gate | C2, C4 | Voss, in a navy retreat jacket, crosses the north gate and enters the Meridian Room service door; C4 watches from the track. | C4, C2 | F-12 | — |
| EV-07 | backstory | 14 November, 21:40 | Meridian Room | C2, Marrow (NPC) | Voss pulls the manual brake lever; the star-chart drum turns and Marrow falls from the chart platform. | C2 | F-01, F-02, F-03, F-04, F-05, F-06, F-07, F-08 | — |
| EV-08 | backstory | 14 November, 21:42 | Meridian Room | C1, C2, Marrow (NPC) | Lightning; the room replays the last 60 seconds of speech: Marrow says "You recut the plate, Adrian. Tonight I tell the Alders everything"; Voss replies "Then the record stays closed." | C1 | F-05 | — |
| EV-09 | backstory | 14 November, 21:43 | Meridian Room | C1, Marrow (NPC) | C1 enters the Meridian Room and finds Marrow at the foot of the chart platform; he calls the others. | C1, public | F-08 | — |
| EV-10 | in_game | ST-01, 22:18 | Meridian Room | C1, C2, C3, C4, C5, C6 | At the DM's instruction, C5 and C3 speak test lines in the Meridian Room; lightning replays only the last 60 seconds of speech; a corridor line is not replayed. | public | F-11 | Public confirmation of the Echo's limits; suspicion may shift. |
| EV-11 | in_game | ST-02, 22:45 | Meridian Room | C1, C3, C5 | C5 pulls the brake lever with the pin removed; the drum turns under its counterweight; the lever springs back. | public | F-06 | Brake mechanism becomes public evidence; C5's standing may change. |
| EV-12 | in_game | ST-03, 23:10 | Retreat Lodge | C4, C1, C2, C3, C5, C6 | C4 lays June Alder's letter on the table and states he is her brother. | public | F-09, F-10 | June Alder's family connection becomes public; alliances may shift. |

## 6. Adjudicating Player Decisions

### 6.1 Action Type → DM Response

| Player action | DM response |
|---|---|
| Asks about an NPC or environment detail | Answer only within clues already released and received this stage. |
| Proposes a hypothesis absent from the CFT | Neither confirm nor deny; return the question to the other players. |
| Demands to search an unopened location | Allow the attempt; the result is "nothing found" or a `fallback_clue_id` if the clue's trigger is available. |
| Characters form a private alliance | Allow it; record the alliance state for ending adjudication. |
| Names the responsible party and is right | Do not intervene; demand the reasoning chain; withhold confirmation if links are missing. |
| Repeats the claim of an `L-nn` | Never confirm it in passing; let credibility follow the progress of its `exposed_by` clues. |

### 6.2 Three Contingency Plans

- Players guess the truth early: do not deny; shift to "can you prove it" and "do the others believe it"; point only to the next scheduled clue in §4.
- Everyone stalls: let C5 "stumble upon" a `fallback_clue_id` for the missed essential clue (for example CL-06, CL-03, CL-10 or CL-15) at the next stage opening; record the actual receipt.
- One player stays silent: have another character approach them using that player's `reasons_to_interact` row; the DM may ask the silent player's holder to answer one concrete question from the row.

## 7. Ending Adjudication

### 7.1 Endings

| `ending_id` | `name` | `priority` | `trigger_conditions` | `resolved_objectives` | `winner_ids` | `closing_points` |
|---|---|---|---|---|---|---|
| END-01 | The Corrected Chart | 1 | At ST-04, freeze the record. If at least three public accusations naming C2 as responsible are recorded AND (a) both CL-09 and CL-08 were publicly presented by the end of ST-03, (b) the ST-02 public brake test was recorded, and (c) C4 publicly stated he is June Alder's brother before at least three players by the end of ST-03, select END-01. Any absent record means the condition is not met. | OBJ-01, OBJ-02, OBJ-04, OBJ-09, OBJ-10, OBJ-11, OBJ-12 | C1, C5, C6 | • The Meridian Room light stays on while the original plate and June's letter are read aloud.<br>• Voss's alibi is broken by the gate log and the torn cuff; the group names him.<br>• June Alder's name is spoken as a person, not a running accident.<br>• The storm begins to ease; the ferry will return at dawn.<br>• No one pretends the correction undoes the five lost years. |
| END-02 | The Mercy of the Storm | 2 | If END-01 is not selected and at ST-04 (i) at least three players have publicly stated June Alder's death was not a running accident, (ii) C2 has publicly admitted that June Alder's death was concealed, and (iii) C4 has made a public forgiveness or refusal statement naming C2, select END-02. Any absent record means the condition is not met. | OBJ-05, OBJ-06, OBJ-07, OBJ-08 | C3, C4 | • Voss admits the concealment but not the brake; the room splits over what confession means.<br>• C4 speaks June's name and chooses whether to forgive; the choice is recorded, not resolved by the storm.<br>• The plate stays on the table, half-read.<br>• C3's log and C6's review are now part of the story.<br>• The ferry returns at dawn; no one knows who will meet it. |
| END-03 | Storm Bound | 3 | Unconditional fallback: if neither END-01 nor END-02 is selected, select END-03. | OBJ-03 | C2 | • The group does not complete a public case; the storm keeps the observatory closed.<br>• Voss's account stands only because the record is incomplete, not because it is true.<br>• The original plate remains in its cabinet; June's letter remains on the desk.<br>• C1, C3, C4, C5 and C6 each leave with a partial truth and a private cost.<br>• The ferry returns at dawn; the official file still says "running accident." |

### 7.2 Decision Order and Player-Success Policy `winner_rule`

**Player-success policy (fixed before prose):** A character succeeds if their primary objective is recorded achieved at its judged ending. Secondary objectives do not create winners. Because each primary objective is judged at one ending and its test is satisfied exactly when that ending is selected, the fixed `winner_ids` are: END-01 → C1, C5, C6; END-02 → C3, C4; END-03 → C2.

At the table, the DM performs three decisions in this order, without skipping:

1. **Select the ending.** Freeze the ST-04 record. Evaluate END-01 first (priority 1); if it does not match, evaluate END-02 (priority 2); if neither matches, select END-03 (priority 3, unconditional). Do not settle END-01/END-02-judged objectives before this choice.
2. **Settle every objective.** Fill table 7.3 from the record: copy ST-03/ST-04 results recorded at their checkpoints; evaluate END-judged tests only for the selected ending and mark them `unmet` under any other ending; missing required evidence or a skipped checkpoint is `unmet`.
3. **Announce winners.** Use the selected ending's verified `winner_ids`, stating for each character whether they succeeded, failed, and at what cost.

**Simultaneous or conflicting triggers:** The three priorities are distinct positive integers 1, 2, 3. If both END-01 and END-02 conditions appear true, END-01 wins because it has the lower number. If END-01 does not match but END-02 does, END-02 wins. END-03 is unconditional and covers every remaining state. An objective judged at an ending is never used as a trigger.

### 7.3 Objective Settlement `settlement[]`

| `character` | `objective_id` | `criterion` | `judged_at` | `achieved` | `supported_by` |
|---|---|---|---|---|---|
| C1 | OBJ-01 | At final settlement, the DM checks the ST-03 public-record entry: if END-01 is selected and both CL-09 and CL-08 were publicly presented by the end of ST-03, achieved; if END-01 is not selected or either was not presented, unmet. | END-01 | Yes only under END-01 when CL-09 and CL-08 were publicly presented by ST-03; otherwise unmet. | ST-03 public-record entry; CL-09, CL-08. |
| C1 | OBJ-02 | At the ST-04 checkpoint, the DM records whether a player other than C1 has publicly read from CL-09 or quoted its inventory line; if yes, achieved; if no record, unmet. | ST-04 | Yes if a non-C1 player publicly reads or quotes CL-09 by ST-04; otherwise unmet. | ST-04 checkpoint record; CL-09. |
| C2 | OBJ-03 | At final settlement, the DM checks the END-01 public-case conditions: if END-03 is selected, the public case is incomplete and the objective is achieved; if any other ending is selected, unmet. | END-03 | Yes only under END-03; unmet under END-01 and END-02. | Selected ending; END-01 conditions. |
| C2 | OBJ-04 | At the ST-03 checkpoint, the DM records whether any player has publicly stated that C2 recut the Kestrel Proper Motion plate; if no such statement is recorded, achieved; if one is recorded, unmet. | ST-03 | Yes if no public statement by ST-03 that C2 recut the plate; otherwise unmet. | ST-03 checkpoint record; CL-07, CL-09, CL-15. |
| C3 | OBJ-05 | At final settlement, the DM counts public statements at ST-04 saying June Alder's death was not a running accident: if END-02 is selected and at least three such statements are recorded, achieved; if END-02 is not selected or fewer than three are recorded, unmet. | END-02 | Yes only under END-02 with at least three such statements; otherwise unmet. | ST-04 public statements; CL-08, CL-13, CL-16. |
| C3 | OBJ-06 | At the ST-03 checkpoint, the DM records whether at least two players other than C3 have read June's training log (CL-16); if yes, achieved; if fewer than two, unmet. | ST-03 | Yes if at least two other players read CL-16 by ST-03; otherwise unmet. | ST-03 checkpoint record; CL-16. |
| C4 | OBJ-07 | At final settlement, the DM checks the ST-04 record for a public admission by C2 that June Alder's death was concealed: if END-02 is selected and that admission is recorded, achieved; if END-02 is not selected or no admission is recorded, unmet. | END-02 | Yes only under END-02 with C2's public admission; otherwise unmet. | ST-04 public admission; CL-08, CL-13, CL-15. |
| C4 | OBJ-08 | At the ST-04 checkpoint, the DM records whether C4 has made a public statement naming C2 that either forgives C2 after an admission or refuses forgiveness while affirming the concealment; if either statement is recorded, achieved; if none, unmet. | ST-04 | Yes if C4 makes either public statement naming C2 by ST-04; otherwise unmet. | ST-04 checkpoint record; END-02. |
| C5 | OBJ-09 | At final settlement, the DM checks the ST-02 brake-test record: if END-01 is selected and the public brake test (CL-06) was recorded by ST-02, achieved; if END-01 is not selected or no test was recorded, unmet. | END-01 | Yes only under END-01 with the ST-02 brake test recorded; otherwise unmet. | ST-02 brake-test record; CL-06, EV-11. |
| C5 | OBJ-10 | At the ST-04 checkpoint, the DM records whether at least one player has publicly stated that the service door was left unlatched but the brake was pulled by hand; if yes, achieved; if no such statement, unmet. | ST-04 | Yes if at least one player makes that public statement by ST-04; otherwise unmet. | ST-04 checkpoint record; CL-04, CL-06, SEC-08. |
| C6 | OBJ-11 | At final settlement, the DM checks the ST-03 record: if END-01 is selected and C4 publicly stated he is June Alder's brother before at least three players by the end of ST-03, achieved; if END-01 is not selected or the account was not heard by three players, unmet. | END-01 | Yes only under END-01 with the ST-03 Alder account heard by at least three players; otherwise unmet. | ST-03 record; EV-12, CL-13. |
| C6 | OBJ-12 | At the ST-04 checkpoint, the DM records whether C6 has publicly stated that she closed the 3 May review without interviewing the family; if yes, achieved; if no, unmet. | ST-04 | Yes if C6 makes that public statement by ST-04; otherwise unmet. | ST-04 checkpoint record; SEC-09. |

## 8. DM Fairness Lines

- Never introduce a clue, event or accusation absent from the CFT.
- Never release clues early or late because a player is doing well; pacing follows §4 only, and record actual receipt.
- Never reason for the players; answer only "yes / no / cannot determine".
- Never confirm an `L-nn` claim proactively; never expose it proactively either — exposure happens through its `exposed_by` clues.
- Never change a criterion, invent missing evidence, or settle an `END-nn` objective before its ending is selected. Absent evidence means `unmet`, not a sympathetic ruling.
- If players find an internal contradiction: sections 1.1 and 1.2 (CFT verbatim) prevail; record it live, repair the affected documents afterwards via the CFT change protocol, never patch rules mid-game.
- The supernatural rule is exactly F-11. Never add a second supernatural effect, never let the Echo show images, never let it replay older speech, and never let it change an event.


# Stage 6 — Final Solution (DM Only)

**Digest re-injection:** the §16 Facts Digest above is carried verbatim into Stage 6. This solution is reconstructed from the frozen CFT and cites only obtainable clues and records.

## 1. The Truth

At 21:40 on Friday, 14 November, Dr. Adrian Voss (C2) pulled the manual release lever on the meridian drum brake in the Meridian Room. Dr. Ilse Marrow stood on the chart platform beside the star-chart drum; the counterweight turned the drum into her path, she was struck and fell from the platform, and she died of a fatal head injury. Voss did this to stop Marrow from announcing at the 22:00 session that he had recut the Kestrel Proper Motion star-chart plate five years earlier and had helped conceal the death of June Alder (F-01…F-08).

## 2. Reconstructed Timeline

| time | event | evidence |
|---|---|---|
| 3 May, 21:20 | June Alder confronts Voss at the Upper Gallery over the recut star-chart plate; Voss grips her wrist. | EV-01; CL-08; CL-16. |
| 3 May, 21:32 | June falls backward over the Upper Gallery rail. | EV-02; CL-08. |
| 3 May, 21:50 | Voss and Marrow carry June to the Lantern Loop's north straight and report a running accident. | EV-03; L-02; CL-08; CL-16. |
| 3 May, 22:10 | Marrow locks the original plate in the chart cabinet. | EV-04; CL-09. |
| 14 Nov, 18:30 | Storm Halcyon cuts the ferry; the island is isolated. | Host §2; setting. |
| 14 Nov, 20:40 | C5 inspects the Meridian Room and leaves the service door unlatched. | SEC-08; CL-04. |
| 14 Nov, 20:50 | Marrow places the original plate and June's letter on the chart desk. | EV-05; CL-08, CL-09. |
| 14 Nov, 21:15 | Marrow tells C6 she will correct the record at 22:00. | CL-01; CL-15; C6 private information. |
| 14 Nov, 21:36 | Voss, in a navy jacket, crosses the north gate and enters the Meridian Room service door; C4 sees the hooded figure. | EV-06; CL-10; CL-13; CL-14. |
| 14 Nov, 21:40 | Voss pulls the brake lever; the drum turns; Marrow falls from the chart platform. | EV-07; CL-03; CL-05; CL-06; CL-14. |
| 14 Nov, 21:42 | Lightning; the Meridian Room replays the last 60 seconds: Marrow names Voss and the recut plate; Voss says the record stays closed. C1 hears. | EV-08; CL-11; CL-02 (rule). |
| 14 Nov, 21:43 | C1 enters, finds Marrow at the foot of the chart platform, calls the others. | EV-09; CL-12; CL-05. |
| 14 Nov, 21:51 | Voss crosses the north gate back toward the lodge. | CL-10; CL-13. |
| 14 Nov, 22:00 | Play begins; Voss claims he was in the lodge study from 21:20 to 22:00. | L-01; host §2. |

## 3. Method Reconstruction

1. The meridian drum is driven by a counterweight and held by a manual brake lever with a safety pin (CL-06; F-06). The safety pin is bent at the tip and carries a thread of navy wool (CL-03). C5's inspection after the 22:45 test shows the pin was removed first and the lever pulled by hand; the drum turns when the lever is released (CL-06; EV-11).
2. At 21:40 Marrow stood on the chart platform. The drum is turned a quarter-turn and a step stool is overturned beside her (CL-05). Voss pulled the lever; the drum turned into her path and she fell (F-06; EV-07).
3. Voss's navy retreat jacket has a fresh tear at the left cuff and a brass pin loop and track clay in the lining (CL-14). The pin loop matches the bent pin (CL-03); the clay matches the service-door threshold (CL-04).
4. Voss entered by the east service door from the Lantern Loop's north straight (CL-04; EV-06), crossed the north gate at 21:36 and again at 21:51 (CL-10), and returned to the lodge in time to claim he had never left (L-01).
5. The storm did not release the brake: the safety pin had to be removed by hand before the lever could be pulled (CL-03; CL-06). C5's unlatched service door (SEC-08; CL-04) explains access, not the fall.

## 4. Motive and the Five-Year Cover-Up

- Five years ago June Alder found that the Kestrel Proper Motion plate had been recut to hide a calibration error. She wrote a letter naming Voss and saying Marrow told her to stay silent (CL-08; F-09, F-10). Her training log ends on 2 May; the 3 May page is blank and a dry-cleaning tag for her track shoes is clipped inside (CL-16), contradicting the official running-accident account (L-02).
- Marrow locked the original plate in the chart cabinet (EV-04; CL-09). The display plate has fresh file marks around one notch and is labeled "corrected" (CL-07). The original plate has a different notch and a stamped calibration date (CL-09).
- Marrow planned to correct the record at 22:00: her planner says "22:00 — correct the record. Original plate + June's letter" (CL-01), and her typed draft says she would show the original plate and June's letter and name who asked her to stay silent (CL-15).
- The 21:42 echo captures the confrontation: Marrow says "You recut the plate, Adrian. Tonight I tell the Alders everything"; Voss replies "Then the record stays closed" (CL-11; F-05). This supplies motive and presence but not the brake; the brake comes from CL-03, CL-06 and CL-14.

## 5. How the Major and Essential Clues Resolve

| clue | what it establishes | acquisition route |
|---|---|---|
| CL-01 | Marrow planned a 22:00 correction involving the original plate and June's letter. | Search desk (public) or C6 recall. |
| CL-02 | The Echo is sound-only, room-bound, last-60-seconds, once per flash. | DM demonstration EV-10, ST-01. |
| CL-03 | The brake safety pin was removed by hand; navy wool links it to Voss's jacket. | Search under platform (public) or C5 identification. |
| CL-04 | The service door connects the Lantern Loop to the Meridian Room; track clay on the threshold. | Scene inspection (public). |
| CL-05 | Marrow fell at the platform; the drum was turned; the stool overturned. | Scene inspection (public). |
| CL-06 | The brake lever was pulled by hand after pin removal; the drum turns under its counterweight. | C5 inspection after EV-11 (C5, C1, C3). |
| CL-07 | The display plate was recut; the label says "corrected." | Display examination (public). |
| CL-08 | June's letter names Voss and Marrow's silence instruction. | Chart cabinet or C6 review copy (C1, C6, C4). |
| CL-09 | The original plate differs from the display plate; recutting is proven. | Locked cabinet or C4 (C1, C4). |
| CL-10 | Voss's tag crossed the north gate at 21:36 and 21:51. | Track hut log (public). |
| CL-11 | Voss and Marrow argued at 21:40 about the recut plate and the Alders; Voss said the record stays closed. | C1 after the ST-01 demonstration. |
| CL-12 | C1 heard the echo at 21:42 and found Marrow at 21:43. | C1 statement (C1). |
| CL-13 | C4 is June's brother and saw a navy-jacketed figure enter the service door at 21:36. | C4 testimony (C4). |
| CL-14 | Voss's torn cuff carries a brass pin loop and track clay. | Cloakroom inspection (public). |
| CL-15 | Marrow's typed draft says she would name who asked her to stay silent. | Marrow's folder (C1, C6). |
| CL-16 | June's log ends on 2 May; she did not run on 3 May. | C3's log (C3). |

## 6. Resolving Deception and the False Lead

- **L-01 (Voss's alibi).** Voss claims he was in the lodge study from 21:20 to 22:00 and never went to the track. CL-10 records his tag V-2 at the north gate at 21:36 and 21:51; CL-13 places a hooded figure in a navy jacket at the north gate and service door at 21:36; CL-14 shows track clay and a brass pin loop in his torn cuff. The alibi is false; it does not change the truth, and the DM never confirms or denies it except through these clues.
- **L-02 (the official accident account).** The claim that June Alder slipped on the wet track is contradicted by CL-16 (blank 3 May page; shoes at the cleaner's), CL-08 (June's letter describing the recut plate and Marrow's instruction to stay silent), CL-09 (original plate), CL-13 (C4's identity and sighting), and CL-15 (Marrow's draft). The truth is F-09.
- **Red herring CL-04.** The ajar service door suggests an outsider entered from the track. It is compatible with the true timeline because the same door is the staff route from the north gate; the clay matches Voss's cuff (CL-14) and his gate crossings (CL-10), so it points to Voss's route, not an outsider.
- **Incomplete clue CL-11.** The echo is true but incomplete: it gives the argument, motive and presence, but not the brake. It must be cross-checked with CL-06 (brake pulled by hand), CL-10 (Voss on the track) and CL-14 (torn cuff). It is not a direct announcement of the answer.

## 7. Two Independent Obtainable Evidence Routes

**Route A — Echo and archive.** CL-02 (rule demonstration) → CL-11 (C1's echo: Voss and Marrow argue about the recut plate and the Alders) → CL-15/CL-01 (Marrow's planned 22:00 correction) → CL-08/CL-09 (June's letter and original plate) → cross-check CL-06 (brake pulled by hand) and CL-10 (Voss on the track). All are player-obtainable; none requires DM-only F-01.

**Route B — Track and brake.** CL-10 (gate log: V-2 at 21:36 and 21:51) → CL-13 (C4 sees the navy-jacketed figure enter the service door) → CL-04 (service door and track clay) → CL-14 (torn cuff, pin loop, clay) → CL-03 (bent safety pin with navy wool) → CL-06 (brake inspection) → CL-05 (platform scene) → CL-07/CL-09 (recut plate) → CL-08/CL-16 (cover-up motive). All are player-obtainable; none requires DM-only F-01.

Both routes converge on F-01/F-02/F-06 and can be completed before ST-04 adjudication.

## 8. Reachable Ending States (Examples for K16)

| state | END selected | winner_ids |
|---|---|---|
| At least three players name C2; both CL-09 and CL-08 public by ST-03; brake test recorded at ST-02; C4's identity public to three players by ST-03. | END-01 (priority 1) | C1, C5, C6 |
| END-01 not met; at least three players say June's death was not a running accident; C2 publicly admits concealment; C4 makes a forgiveness or refusal statement naming C2. | END-02 (priority 2) | C3, C4 |
| No END-01 or END-02 conditions met; public case incomplete. | END-03 (priority 3, fallback) | C2 |

The central truth F-01…F-08 is identical in all three endings; only consequences, disclosures and winner sets vary.

## 9. Self-Containment Check

Every necessary premise in this solution is tied to an obtainable clue or recorded event: F-01/F-02 via CL-03, CL-06, CL-10, CL-11, CL-13, CL-14; F-04 via CL-05, CL-12; F-05 via CL-01, CL-07, CL-08, CL-09, CL-11, CL-15; F-06 via CL-03, CL-04, CL-05, CL-06, CL-14; F-07 via CL-10, CL-11, CL-12; F-08 via CL-05, CL-12; F-09/F-10 via CL-01, CL-07, CL-08, CL-09, CL-13, CL-15, CL-16; F-11 via CL-02; F-12 via CL-10, CL-13, CL-14. No deduction depends on an unregistered fact or on the DM's private knowledge of Voss's confession.


# Stage 7 — Mandatory Consistency QA

**Digest re-injection:** the §16 Facts Digest above is carried verbatim into Stage 7. This stage reads the full CFT, every booklet, every clue card and the system list, the host guide and the final solution.

## K1–K17 Evidence Table

| check | result | evidence | action |
|---|---|---|---|
| K1 | PASS | F-01…F-08; host §1.1 quotes F-01 verbatim and host §1.2 copies F-01…F-12; solution §1 states the same truth; booklets C1–C6 `private_information`/`known` and card `supports_fact` (CL-01…CL-16) resolve to valid F/OBJ rows; END-01…END-03 share F-01…F-08. No second truth appears in any booklet, card, host section or solution. | — |
| K2 | PASS | F-07 = Friday, 14 November, 21:40; EV-06 21:36, EV-07 21:40, EV-08 21:42, EV-09 21:43; C2 booklet `alibi.claimed_time` 21:20–22:00 is registered as L-01; CL-12 gives 21:42/21:43; host §1.2/§5 and solution §2 agree. The alibi is treated as a claim, not a fact. | — |
| K3 | PASS | F-06; EV-07 brake lever/drum/fall; CL-03 bent pin with navy wool, CL-06 brake inspection, CL-14 torn cuff/pin loop/clay, CL-05 turned drum and overturned stool; host §5 and solution §3 reconstruct the same mechanism; booklet C2 background and C5 brake-test account fit the trace. No stray movement contradicts the mechanism. | — |
| K4 | PASS | EV-01…EV-09 are in strict backstory order: 3 May 21:20, 21:32, 21:50, 22:10; 14 Nov 20:50, 21:36, 21:40, 21:42, 21:43. EV-10/EV-11/EV-12 are in-game events opened at ST-01/ST-02/ST-03. ST durations 25+30+30+35 = 120 = IN playtime; host §3/§5 and solution §2 agree. | — |
| K5 | PASS | EV-06 places C2 and C4 at the north gate/service door; EV-07 places C2 and Marrow in the Meridian Room; EV-08/EV-09 place C1 in the Meridian Room; C2's false alibi traces to L-01; C5's true alibi (generator shed, 21:30–21:55) matches host §2 starting position and SEC-08; C4 gives no alibi; each character has one location at a time. | — |
| K6 | PASS | C registry C1–C6; REL has 30 directed rows = 6×5; each booklet has exactly 5 outgoing `relationships[]` rows. Withheld rows are scheduled: C1→C2 CL-11/ST-02, C1→C5 ST-03, C3→C2 CL-11/ST-02, C3→C4 EV-12/ST-03, C4→C2 CL-11/ST-02, C5→C2 CL-14/ST-03, C2→C4 EV-12/ST-03. Host §1.3/§2 and booklet knowledge agree within player boundaries. | — |
| K7 | PASS | K matrix has F-01…F-12 and L-01/L-02 × C1–C6. Booklet §7 lists match the opening column: C1 F-05 K:EV-08 and F-08 K:EV-09; C2 K:EV-07 for core facts; C3–C6 F-08 K:EV-09; F-11 K:public for all; L-02 K:L-02 for all; U entries give reasons (L-01 U:not_told; C5 F-09 U:not_told, F-10 U:no_access); every I entry names the needed CL. Host §1.3 copies the same matrix. | — |
| K8 | PASS | Booklet `public_identity`, `opening_line` and `background` contain no F-01 text and no `must_conceal` secret; C2's booklet gives only his partial knowledge; card `card_text` restates `observable_layer` only (for example CL-02 card, CL-11 card, CL-14 card); host §4 keeps `essential`, `fallback_clue_id` and release metadata DM-only; no booklet contains another holder's secret or the full ending table. | — |
| K9 | PASS | CL `available_at_stage`, `trigger_condition` and `accessible_to` match host §4 and ST `opens_clues`: ST-01 CL-01…CL-05; ST-02 CL-06, CL-07, CL-08, CL-10, CL-11, CL-16; ST-03 CL-09, CL-12, CL-13, CL-14; ST-04 CL-15. CL-11 opens at ST-02 after EV-10 at ST-01; booklet opening `known[]` does not claim unreleased K:CL (C1's F-05 is K:EV-08, not K:CL-11). | — |
| K10 | PASS | L-01 (C2's lodge alibi) is exposed by CL-10, CL-13 and CL-14; L-02 (C2's official accident account) is exposed by CL-08, CL-09, CL-13, CL-15 and CL-16. Host §1.5 and solution §6 preserve both claims and their attribution. C2's `alibi.if_false_reason` = L-01; C5 `believed_by` L-02; C6 `believed_by` L-01; both exposure paths are obtainable before ST-04 adjudication. | — |
| K11 | PASS | CL-04 is the only red herring (`is_red_herring = yes`) and states `herring_compatibility`: the service door suggests an outsider, but the same door is the staff route and the clay matches Voss's cuff and gate log. Reliability counts: 15 reliable, 1 incomplete (CL-11), 0 misleading, 0 deliberately_false; ratio 1/16 < one third; at least one reliable clue exists. Host §4 and solution §6 agree. | — |
| K12 | PASS | Every core fact F-01…F-08 has reliable/incomplete support (F-01 CL-03/CL-11/CL-14; F-02 CL-03/CL-04/CL-10/CL-11/CL-13/CL-14; F-03 CL-10; F-04 CL-05/CL-12; F-05 CL-01/CL-07/CL-08/CL-09/CL-11/CL-15; F-06 CL-03/CL-04/CL-05/CL-06/CL-14; F-07 CL-10/CL-11/CL-12; F-08 CL-05/CL-12). Every essential clue has a fallback and two access paths. Route A (CL-02/CL-11/CL-15/CL-01/CL-08/CL-09/CL-06/CL-10) and Route B (CL-10/CL-13/CL-04/CL-14/CL-03/CL-06/CL-05/CL-07/CL-09/CL-08/CL-16) are both player-obtainable and neither depends on DM-only facts. | — |
| K13 | PASS | Solution §1 states truth, party, motive, method, time, place and order; §2 reconstructs the timeline; §3 the mechanism; §4 the motive/cover-up; §5 explains all major and essential clues CL-01…CL-16; §6 resolves L-01, L-02 and the CL-04 false lead; §7 states both evidence routes; §9 shows every premise has an obtainable source. | — |
| K14 | PASS | C names, IDs, REL, SEC, K, OBJ, ST, EV and CL agree between booklets and host §§1–5/§7: six seats C1–C6; SEC-01…SEC-10 by holder; OBJ-01…OBJ-12 by holder; host §7.3 has one row per objective; DM-only truth, K matrix and ending table do not appear in player copies; booklet objectives copy the CFT criteria. | — |
| K15 | PASS | Booklet event accounts agree with the solution: C1 echo/discovery (EV-08/EV-09), C2 brake/argument (EV-07), C3 log (CL-16), C4 track sighting (EV-06/CL-13), C5 brake test (EV-11/CL-06), C6 closed review (SEC-09/SEC-10). Differences are explained by SEC-01, SEC-03, SEC-06, L-01 and L-02, not accidental drift. | — |
| K16 | PASS | END-01 priority 1: ≥3 public accusations naming C2 + both CL-09 and CL-08 public by ST-03 + ST-02 brake test + C4 identity heard by 3; winners C1, C5, C6 (OBJ-01/OBJ-09/OBJ-11). END-02 priority 2: ≥3 statements June's death not a running accident + C2 public admission + C4 forgiveness/refusal statement; winners C3, C4 (OBJ-05/OBJ-07). END-03 priority 3: unconditional fallback; winner C2 (OBJ-03). No END-judged objective is used as a trigger; host §7.2 fixes decision order; §7.3 settles every OBJ; every OBJ appears in at least one `resolved_objectives`. | — |
| K17 | PASS | IN `theme_items` lists Running Track, Star Chart, Forgiveness; TA rows cite real fields: Running Track → F-12 (EV-06, CL-10, CL-13, CL-04), Star Chart → F-10 (CL-07, CL-09, CL-15), Forgiveness → OBJ-08 (END-02). Host §1.4, solution §4/§6, booklets and cards use all three concretely; all three are `is_structural = yes`. | — |

## Repair Record

- Initial Stage 7 pass: 17 of 17 checks PASS; 0 FIX rows; 0 repair rounds; 0 simplification rounds.
- Pre-QA alignment logged: END-01 trigger (CFT §12, host §7.1, solution §8) was aligned to require both CL-09 and CL-08 publicly presented by ST-03, matching OBJ-01 `success_criteria`. Affected rows: END-01, host §7.1, solution §8. Gates V8 and V14 revalidated. Digest unchanged; its END-01 summary "public plate" is read with the public-record pair CL-09/CL-08. K1–K17 re-run on the final package: all PASS.
- No unresolved FIX or blocker remains.

## Input Constraint Map Gate Results

| rule ID | constraint | result | evidence |
|---|---|---|---|
| IC-01 | Running Track structural | PASS | TA row 1 `F-12`; EV-06; CL-04, CL-10, CL-13; host §1.4; solution §7 Route B. |
| IC-02 | Star Chart structural | PASS | TA row 2 `F-10`; F-06; CL-07, CL-09, CL-15; host §1.4; solution §4. |
| IC-03 | Forgiveness structural | PASS | TA row 3 `OBJ-08`; END-02 trigger/closing points; host §7.1; booklet C4 OBJ-08. |
| IC-04 | Six player seats | PASS | C registry C1–C6; six booklets seats 1–6; host `player_count = 6`; K matrix six columns. |
| IC-05 | Remote island astronomy retreat, running circuit, storm isolation | PASS | F-08 Meridian Room, Kestrel Point Observatory, Kestrel Isle; EV-01–EV-12 locations; host §0/§2. |
| IC-06 | Speculative mystery and interpersonal drama | PASS | F-01; F-11 bounded rule; booklets' personal stakes; host §0/§1. |
| IC-07 | Unsettling, serious, tense, empathy not horror | PASS | Card texts CL-01…CL-16 avoid gore and comedy; host §2 narration; §7 closing points. |
| IC-08 | Hard difficulty | PASS | 16 clues; CL-11 incomplete; L-01 alibi; two evidence routes; cross-checks in host §4 and solution §6/§7. |
| IC-09 | Supernatural permitted, one rule only | PASS | F-11 is the only supernatural rule; F-06 is physical; host §8 fairness line forbids a second effect. |
| IC-10 | 120 minutes | PASS | ST-01 25 + ST-02 30 + ST-03 30 + ST-04 35 = 120; host §3. |
| IC-11 | No time travel or retrospective alteration | PASS | F-11 states "cannot change what happened"; EV-01…EV-12 fixed; solution §2 never reverses an event. |
| IC-12 | No amnesia as convenient explanation | PASS | No memory-loss condition in any booklet; C1 remembers the echo (EV-08) and describes it (CL-11); solution relies on records and documents. |
| IC-13 | No supernatural revelation directly announcing the final answer | PASS | CL-11 gives only the 21:42 argument and motive; it does not name the brake; method requires CL-03, CL-06, CL-14 and CL-10 (solution §3/§6). |
| IC-14 | No external astronomical data or specialist knowledge | PASS | CL-07/CL-09 compare two self-contained plates and a stamped date; no star names, coordinates or calculations required; solution §4. |
| IC-15 | No graphic violence | PASS | F-04 and CL-05 describe a fall and fatal head injury in restrained terms; no gore, torture or graphic wounds; host §2/§7. |
| IC-16 | Exactly one clearly stated supernatural rule | PASS | F-11; CL-02; host §1.2 and §3.1. |
| IC-17 | Demonstrate limits before any deduction depends on it | PASS | EV-10 at ST-01 demonstrates sound-only, room-bound, last-60-seconds, once-per-flash; CL-11 releases only at ST-02; host §3.1. |
| IC-18 | Two distinct obtainable evidence routes, neither DM-only | PASS | Route A CL-02/CL-11/CL-15/CL-01/CL-08/CL-09/CL-06/CL-10; Route B CL-10/CL-13/CL-04/CL-14/CL-03/CL-06/CL-05/CL-07/CL-09/CL-08/CL-16; Stage 2 and solution §7. |
| IC-19 | Six individually adjudicable objectives and meaningful contribution | PASS | OBJ-01…OBJ-12, one primary per seat; host §7.3 settlement rows; each character has a clue or checkpoint role in host §4 and solution §5. |
| IC-20 | At least two reachable endings | PASS | END-01, END-02, END-03; reachable examples in solution §8 and host §7.1. |
| IC-21 | Explicit simultaneous/conflicting ending trigger rules | PASS | END priorities 1, 2, 3; lowest number wins; END-03 unconditional fallback; host §7.2. |
| IC-22 | Central truth fixed across endings | PASS | END-01…END-03 share F-01…F-08; closing points vary consequences only; host §7.1. |
| IC-23 | Rounds, final accusation, adjudication within 120 minutes | PASS | ST-01–ST-04 cover briefing, three investigation rounds, final accusation and settlement; ST-04 includes final accusation, ending selection, settlement and announcement; total 120. |

### Forbidden-Element Search Record

Sections reviewed: CFT F/EV/C/REL/SEC/L/OBJ/CL/ST/END/K/TA/IN; all six booklets; all 16 clue cards and system list; host guide §§0–8; final solution §§1–9. The source input echo was excluded from the search as required.

| forbidden element | finding | evidence |
|---|---|---|
| time travel or retrospective alteration of established facts | Absent | F-11 explicitly says the Echo "cannot change what happened"; EV-01…EV-12 are fixed; solution §2 never reverses an event. |
| amnesia as a convenient explanation for missing information | Absent | No character has memory loss; C1 remembers EV-08 and gives CL-11; all deductions use records, testimony or physical clues. |
| a supernatural revelation that directly announces the final answer | Absent | CL-11 gives an argument and motive only; it never names the brake lever or the act; method requires CL-03/CL-06/CL-14/CL-10 (solution §3/§6). |
| puzzles requiring external astronomical data or specialist knowledge | Absent | CL-07/CL-09 are self-contained plate comparisons; no star catalogues, coordinates or calculations are needed (solution §4). |
| graphic violence | Absent | F-04 and CL-05 are restrained; no gore or graphic injury description in any card, booklet, host section or solution. |

## Release Decision

- K1–K17: 17 PASS, 0 FIX.
- Input Constraint Map: 23 PASS, 0 FIX.
- Language: all generated artifacts and QA evidence are in English; submitted input values are preserved in the Stage 0 echo and host §0.1.
- Audience: CFT, digest, QA table, clue metadata, host guide and solution are DM-only; each player receives only their booklet and authorized `card_text`.
- **Release the game.** All schema gates, consistency checks and input constraints pass with evidence.
