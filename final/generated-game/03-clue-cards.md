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

