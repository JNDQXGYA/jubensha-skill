# Jubensha Generation Output — *The Star Chart on Lane Three*

## Document Index (for file splitting; kebab-case)

| Document | Suggested file |
|---|---|
| Stage 0 — Normalised Input and Input Constraint Map | `stage-0-input.md` |
| Stage 1 — Canonical Facts Table (CFT), Digest and Gates V1–V16 | `stage-1-cft.md` |
| Stage 2 — Generation Planning and Fact Allocation | `stage-2-plan.md` |
| Stage 3 — Character Booklets C1–C5 | `booklet-c1-chen-wan.md`, `booklet-c2-gu-yan.md`, `booklet-c3-su-he.md`, `booklet-c4-tang-ming.md`, `booklet-c5-zhou-qi.md` |
| Stage 4 — Clue Cards and Clue System List | `clue-cards.md` |
| Stage 5 — Host Guide | `host-guide.md` |
| Stage 6 — Final Solution | `final-solution.md` |
| Stage 7 — Mandatory Consistency QA | `qa-k1-k17.md` |

---

# Stage 0 — Normalised Input and Input Constraint Map

## 0.1 Submitted input (source echo)

```yaml
theme_items:
  - Running Track
  - Star Chart
  - Forgiveness
players: 5
```

No other fields were submitted. All other fields are defaulted under the Input Contract.

## 0.2 Normalised Input

| Field | Submitted value | Normalised value | Source |
|---|---|---|---|
| `theme_items` | Running Track; Star Chart; Forgiveness | Running Track; Star Chart; Forgiveness | submitted |
| `players` | 5 | 5 | submitted |
| `setting` | — | a contemporary Chinese boarding high school | default |
| `genre` | — | campus mystery | default |
| `tone` | — | restrained, emotional-suspense | default |
| `difficulty` | — | medium | default |
| `supernatural` | — | false | default |
| `playtime_minutes` | — | 150 | default |
| `forbidden_elements` | — | [] (empty list) | default |
| `special_requirements` | — | None | default |

## 0.3 Reference interface check (before Stage 1)

| Resource | Path checked | Interface verified | Result |
|---|---|---|---|
| Canonical Facts Schema | `references/canonical-facts-schema.md` | Fill order §2; objective/ending rules §§9, 12; opening/later knowledge §13; digest and V1–V16 §§16–17; shared fields and IDs §20 | Present and compatible |
| Consistency Checklist | `references/consistency-checklist.md` | Four passes and K1–K17 §§1–2; A–D re-runs and bounded repair §§3–4; result table §5; QA handoff §6 | Present and compatible |
| Character booklet template | `assets/character-booklet-template.md` | `character_id`, `secrets[]`, `objectives[]`, all three opening knowledge lists §7 | Present and compatible |
| Clue card template | `assets/clue-card-template.md` | Per-clue `clue_id`, release, reliability and `card_text` §1; system list §2 | Present and compatible |
| Host guide template | `assets/host-guide-template.md` | Opening knowledge and releases; `endings[]`, `winner_rule` and `settlement[]` §7 | Present and compatible |

## 0.4 Input Constraint Map (Stage 0)

| # | Rule / constraint | Source | Intended evidence in the package |
|---|---|---|---|
| IC-01 | `theme_items` = Running Track, Star Chart, Forgiveness; all three present | submitted | CFT §14 TA rows 1–3; host §1.4; uses in F-08/EV-05–EV-09/CL-03/CL-04/CL-14 (Running Track), F-05/CL-01/CL-07/CL-09/CL-13 (Star Chart), OBJ-06/END-01/END-02 (Forgiveness) |
| IC-02 | At least two theme items have structural roles citing real CFT fields | Skill/Input Contract + Schema §14 | TA rows: Running Track → F-08 (structural), Star Chart → F-05 (structural), Forgiveness → OBJ-06 (structural); V15 |
| IC-03 | `players` = 5; exactly five seats and five booklets | submitted | C registry C1–C5; booklets C1–C5; 20 directed REL edges; five primary objectives |
| IC-04 | `setting` = a contemporary Chinese boarding high school (default) | default | F-08 Qinglan Boarding High School; EV locations: observatory, art room, track/east curve, equipment shed, infirmary, common room; all on one boarding-school campus |
| IC-05 | `genre` = campus mystery (default) | default | F-01 campus accident; clue system and inquiry structure; no genre contradiction |
| IC-06 | `tone` = restrained, emotional-suspense (default) | default | `card_text` observation-only; host narration; END-01/END-02 forgiveness and truth consequences; no comic or gore register |
| IC-07 | `difficulty` = medium (default) | default | 14 clues, four stages, one misleading clue (CL-02), one deliberately false record (CL-08), cross-checks and fallbacks; solvable by student players with DM pacing |
| IC-08 | `supernatural` = false (default) | default | F-06 physical collision with a flat black chart case; no supernatural mechanism, entity or power |
| IC-09 | `playtime_minutes` = 150; stage durations sum ≤ 150 | default | ST-01 35 + ST-02 35 + ST-03 40 + ST-04 40 = 150; V9 |
| IC-10 | `forbidden_elements` = [] (empty list) | default | No exclusions submitted; each future list entry would receive its own absence check. Package contains no forbidden-element entry to test. |
| IC-11 | `special_requirements` = None | default | No special clause submitted; no unmapped clause exists. |
| IC-12 | Playtime feasibility and constraint coexistence | Skill Stage 0 | Four stages fit 150 minutes; no pair of constraints conflicts; default setting, genre, tone and medium difficulty coexist. |
| IC-13 | Five-player sizing ceilings | Schema §3 | Facts 10 (ceiling 10); events 12 (ceiling 12); clues 14 (ceiling 14); stages 4 (within 4–5); endings 3 (within 3–4); secrets 8 (within 8–10); objectives 10 (within 8–10) |
| IC-14 | Opening knowledge is sourced, not merely eligible | Schema §13 | Opening K cells use `K:public` or `K:EV-nn`; no opening `K:CL-nn`; inference cells name `I:CL-nn`; host §1.3 equals the booklets' section 7 columns |
| IC-15 | False claims are registered | Schema §8, R7 | L-01 (C2), L-02 (C4), L-03 (C1); CL-08 is `deliberately_false` and cites L-01; false alibi C2 cites L-01 |
| IC-16 | Ending settlement is frozen before prose | Schema §§9, 12 | END-01 priority 1, END-02 priority 2, END-03 priority 3 unconditional; all objectives judged at ST-02/ST-03/ST-04; winner policy fixed; `settlement[]` one row per OBJ |

---

# Stage 1 — Canonical Facts Table (CFT)

**CFT version:** 1.0  
**Status:** frozen before prose  
**Pass date:** 18 December 2026  
**Gates V1–V16:** all PASS  
**Change log:** initial freeze; no corrections.

## §4 Global facts (GF)

| fact_id | field | value | source |
|---|---|---|---|
| F-01 | `central_truth` | On Friday, 16 October 2026 at 21:40, Gu Yan crossed lane 3 at the track's east curve in darkness, collided with runner Su He and caused her fractured wrist while moving the star chart. | design |
| F-02 | `responsible_party` | C2 | design |
| F-03 | `responsible_party_type` | person | design |
| F-04 | `affected_target` | C3 (Su He), whose left wrist was fractured in the fall. | design |
| F-05 | `motive` | To replace the original star chart, whose lower-right corner C2 tore on 9 October 2026, with a copy before the 22:00 alumni photograph. | design |
| F-06 | `method` | Carrying the chart portfolio, C2 cut across the darkened east curve of the track during the lights-out final leg, collided with C3, and continued to the equipment shed without stopping. | design |
| F-07 | `incident_time` | Friday, 16 October 2026, 21:40 (China Standard Time). | design |
| F-08 | `incident_location` | Lane 3 at the east curve of the running track, Qinglan Boarding High School. | design |
| F-09 | `supporting_fact_name`: replacement copy handed over | C5 drew a replacement copy of the star chart and handed it to C2 on 15 October 2026 at 16:10 in the art room. | design |
| F-10 | `supporting_fact_name`: replacement copy stored in shed | C2 stored the replacement copy in a black case in the track equipment shed at 17:30 on 15 October 2026. | design |

## §5 Events (EV)

| event_id | scope | event_time | event_location | participants | observable_action | observable_by | establishes | branch_effect |
|---|---|---|---|---|---|---|---|---|
| EV-01 | backstory | 9 October 2026, 19:20 | Observatory, science building roof | C2, C5 | A flat leather portfolio slips from C2's hands and strikes the floor; a paper corner tears off. | C2, C5 | F-05 | — |
| EV-02 | backstory | 15 October 2026, 16:10 | Art room | C2, C5, C3 | C5 hands C2 a rolled hand-drawn star chart; C2 slides it into a black tube; C3 watches. | C2, C5, C3 | F-09 | — |
| EV-03 | backstory | 15 October 2026, 17:30 | Track equipment shed | C2, C4, C1 | C2 places a long black case on the top shelf; C4 writes "club case, C2, 15 Oct" in the ledger; C1 signs the key log. | C2, C4, C1 | F-10 | — |
| EV-04 | backstory | 16 October 2026, 21:20 | Observatory | C2 | C2 opens the display case, lifts out the framed star chart, and leaves the case door open. | C2 | F-05 | — |
| EV-05 | backstory | 16 October 2026, 21:38 | Infield near the east curve | C5 | C5 raises a camera and photographs the east curve; a figure in a dark jacket with a flat black case is in the frame. | C5 | F-06 | — |
| EV-06 | backstory | 16 October 2026, 21:40 | Lane 3, east curve, running track | C2, C3 | In darkness C2 steps into lane 3 carrying a flat black case; C3 strikes the case and falls; C2 keeps moving toward the shed. | C2, C3 | F-01, F-04, F-06, F-07, F-08 | — |
| EV-07 | backstory | 16 October 2026, 21:48 | Track equipment shed | C2 | C2 opens the black case, puts the framed chart inside, takes out a rolled sheet, closes the case, and leaves. | C2 | F-05, F-10 | — |
| EV-08 | backstory | 16 October 2026, 21:50 | Outside the track equipment shed | C1, C2 | C1 sees C2 leave the shed carrying a flat black case and walk toward the science building. | C1, C2 | F-06 | — |
| EV-09 | backstory | 16 October 2026, 21:58 | Observatory | C2 | C2 places the rolled sheet in the display case and closes the case door. | C2 | F-05 | — |
| EV-10 | in_game | ST-02 trigger (22:35) | Observatory | C5 | C5 tells the group that C2 asked him to draw a full copy of the star chart and that he handed it over on 15 October. | public | F-09 | The copy's existence becomes public; C2's motive can be tested. |
| EV-11 | in_game | ST-03 trigger (22:55) | Track equipment shed | C4 | C4 opens the shed and places the black case on the table; inside is a framed chart with a torn lower-right corner. | public | F-10 | The original chart enters the record; the shed is open for inspection. |
| EV-12 | in_game | ST-04 trigger (23:15) | Common room | C2 | Shown the torn paper corner, the 21:38 photograph and the torn chart, C2 states that he crossed lane 3 at 21:40 with the chart and did not stop. | public | F-01, F-06 | C2's admission is recorded; OBJ-03 fails and OBJ-05 is achieved. |

## §6 Characters (C)

### 6.1 Character registry

| character_id | name | public_identity | one_line_role | role_tag | objective_ids | secret_ids |
|---|---|---|---|---|---|---|
| C1 | Chen Wan | Grade 11 track captain who organized the 30th Autumn Night Relay and kept its timing board. | Holds the relay schedule, the timing record and the shed key-log signature. | authority | OBJ-01, OBJ-02 | SEC-01 |
| C2 | Gu Yan | Grade 11 president of the Astronomy Club who keeps the observatory, the club log and the Autumn Star Chart. | Holds the observatory key and the star chart's display case. | suspect | OBJ-03, OBJ-04 | SEC-02, SEC-03 |
| C3 | Su He | Grade 11 sprinter and anchor of the track team who fell in lane 3 during the final leg. | Is the injured runner and the only person who felt the impact. | witness | OBJ-05, OBJ-06 | SEC-04 |
| C4 | Tang Ming | Grade 12 night-duty prefect and manager of the track equipment shed. | Holds the shed ledger and its spare keys. | authority | OBJ-07, OBJ-08 | SEC-05, SEC-06 |
| C5 | Zhou Qi | Grade 10 photographer for the school newspaper and junior member of the Astronomy Club. | Holds the only photograph of the east curve at 21:38. | outsider | OBJ-09, OBJ-10 | SEC-07, SEC-08 |

### 6.2 Relationship edges (20 directed rows)

| from | to | public_relation | true_relation | knows_true_nature | tension |
|---|---|---|---|---|---|
| C1 | C2 | Track captain and astronomy club president; they share the night-event schedule. | C2 is the person C1 saw leaving the shed with the chart case at 21:50; he caused C3's fall. | no | Reveal: ST-03. C2's flat black case, which C1 saw at the shed door at 21:50. |
| C1 | C3 | Captain and anchor runner; C1 set the relay lanes. | C1 blames herself for leaving the timing table at 21:45 and has not told C3. | yes | The 21:45 tape run C1 has not admitted. |
| C1 | C4 | Captain and shed manager; they share the track equipment schedule. | C1 signed the shed key log on 15 October and can confirm C4 logged the black case. | yes | The shed key log C1 signed at 17:30 on 15 October. |
| C1 | C5 | Track captain and school photographer; C5 asked to photograph the relay. | C5's 21:38 photograph shows the east curve; C1 has not seen it yet. | no | Reveal: CL-05. C5's camera and the photo he has not shown. |
| C2 | C1 | Astronomy club president and track captain; they coordinated the night's schedule. | C2 knows C1 saw him leave the shed at 21:50 and fears she will remember. | yes | C1's tape run to the shed at 21:45. |
| C2 | C3 | Astronomy club president and injured runner; they met only at the joint night event. | C2 struck C3 with the chart case at 21:40 and did not stop. | yes | The flat black case C2 carried past lane 3. |
| C2 | C4 | Astronomy club president and shed manager; C2 stored a club case in the shed. | C2 used C4's spare key and C4's unlocked shed to swap the charts. | yes | The spare shed key C4 gave C2 on 14 October. |
| C2 | C5 | Club president and junior photographer; C5 drew the replacement chart for C2. | C2 took C5's copy knowing it would replace the torn original. | yes | The replacement chart C5 believes was for the album. |
| C3 | C1 | Anchor runner and captain; C1 set C3's lane. | C3 trusts C1 and does not know C1 left the timing table. | no | Reveal: ST-03. C1's promise that the final leg would be safe. |
| C3 | C2 | Injured runner and astronomy club president; they have not spoken since the fall. | C2 is the person whose case struck C3 at 21:40. | no | Reveal: CL-11. The hard flat object C3 felt at the east curve. |
| C3 | C4 | Injured runner and shed manager; C3's team stores its gear in the shed. | C4's unlocked shed allowed the chart to be swapped. | no | Reveal: CL-10. The shed ledger C3 has never read. |
| C3 | C5 | Injured runner and school photographer; C5 photographed the relay. | C5's 21:38 photograph shows the figure that struck C3. | no | Reveal: CL-05. The 21:38 photograph C3 has not seen. |
| C4 | C1 | Shed manager and track captain; they signed the same key log. | C1 saw C2 leave the shed at 21:50, which contradicts C4's account. | no | Reveal: CL-11. The key log C1 signed at 17:30 on 15 October. |
| C4 | C2 | Shed manager and club president; C2 stored a club case in the shed. | C4 gave C2 a spare key and left the shed open for him. | yes | The spare key C4 handed C2 on 14 October. |
| C4 | C3 | Shed manager and injured runner; C3's team stores its gear in the shed. | C4's unlocked shed and spare key enabled the chart swap that led to C3's fall. | no | Reveal: CL-10. The shed door C4 left unlocked at 21:30. |
| C4 | C5 | Shed manager and school photographer; C5 borrows equipment from the shed. | C5's photograph can place C2 at the east curve. | no | Reveal: CL-05. The 21:38 photograph C4 has not seen. |
| C5 | C1 | School photographer and track captain; C1 gave C5 a sideline pass. | C1's sighting of C2 at the shed matches C5's 21:38 photo. | no | Reveal: CL-11. The 21:38 photograph C5 has not shown C1. |
| C5 | C2 | Club president and junior member; C2 asked C5 to draw a copy of the star chart. | C2 used C5's copy to replace the torn original before the 22:00 photograph. | no | Reveal: CL-07. The copy C5 drew and the 22:00 photograph. |
| C5 | C3 | School photographer and injured runner; C5 photographed the relay. | C5's 21:38 photo shows the figure that struck C3. | no | Reveal: CL-11. The photo C5 has not yet shown C3. |
| C5 | C4 | School photographer and shed manager; C5 signed out a camera battery from the shed. | C4's shed ledger records the black case that C5's copy was stored in. | no | Reveal: CL-10. The shed ledger C5 has not read. |

## §7 Secrets (SEC)

| secret_id | holder | content | secret_type | kept_from | exposure_consequence | revealed_at | protects |
|---|---|---|---|---|---|---|---|
| SEC-01 | C1 | C1 left the timing table at 21:45 to fetch tape, saw C2 leave the equipment shed at 21:50, and said she stayed at the table. | actively_hidden | public | C1's lie is exposed, her captaincy is questioned, and CL-11 becomes available. | ST-03 | L-03 |
| SEC-02 | C2 | C2 tore the original star chart's lower-right corner on 9 October and hid the damage. | actively_hidden | public | The motive for the swap becomes visible and C2's account of the chart is discredited. | ST-02 | F-05 |
| SEC-03 | C2 | C2 crossed lane 3 carrying the chart at 21:40, struck C3, and did not stop. | actively_hidden | public | C2 is publicly identified as responsible and his primary objective fails. | ST-04 | F-01 |
| SEC-04 | C3 | C3 first said she tripped on the kerb, hiding that a hard flat object struck her shin. | actively_hidden | public | The collision account becomes public and the lamp theory weakens. | ST-01 | F-06 |
| SEC-05 | C4 | C4 left the equipment shed unlocked at 21:30 and later said it was locked all evening. | actively_hidden | public | C4's lie is exposed and his prefect post is questioned. | ST-03 | L-02 |
| SEC-06 | C4 | C4 gave C2 a spare shed key on 14 October, against the rules. | actively_hidden | public | C4 is shown to have enabled the chart's storage and the shed access. | ST-03 | F-10 |
| SEC-07 | C5 | C5 drew a replacement star chart for C2 and suspects it was meant to replace the original, but has not said so. | actively_hidden | public | C5's account of the copy becomes public and points to C2's motive. | ST-02 | F-05 |
| SEC-08 | C5 | C5 took the 21:38 photograph from the infield without the club advisor's permission. | actively_hidden | public | C5 is disciplined for leaving the observation post, but the photo becomes usable. | ST-02 | F-06 |

## §8 Deception register (L)

| lie_id | speaker | claim | truth_ref | intent | first_told | exposed_by | believed_by |
|---|---|---|---|---|---|---|---|
| L-01 | C2 | I stayed in the observatory from 21:10 to 21:55; the east curve was empty at 21:40. | F-01 | avoid_blame | ST-02 | CL-05, CL-07, CL-11 | C4, C5 |
| L-02 | C4 | The equipment shed was locked from 21:00 until 22:20; nobody entered it. | F-06 | protect_self | ST-03 | CL-10, CL-11 | C3, C5 |
| L-03 | C1 | I stayed at the timing table and saw C3 trip over the lane-3 lamp. | F-06 | avoid_blame | ST-01 | CL-06, CL-14 | C4 |

## §9 Objectives (OBJ)

| objective_id | holder | text | priority | success_criteria | judged_at | conflicts_with |
|---|---|---|---|---|---|---|
| OBJ-01 | C1 | Clear the relay team of blame by showing the lane-3 marker lamp was lit when the final leg started. | primary | At the ST-03 checkpoint, at least two players other than C1 publicly state that the lane-3 lamp was lit at 21:35; the DM records each statement; if fewer than two are recorded, unmet. | ST-03 | OBJ-03 |
| OBJ-02 | C1 | Return the original star chart to the observatory display case. | secondary | At the ST-04 checkpoint, the DM records that CL-07 has been placed back in the observatory display case in front of at least two players; if not, unmet. | ST-04 | OBJ-03 |
| OBJ-03 | C2 | Keep his role in the chart's removal and the collision from being publicly identified. | primary | At the ST-04 checkpoint, no player other than C2 has publicly stated that C2 crossed lane 3 with the chart, and C2 has not publicly admitted it; the DM records any such statement or admission; if one is recorded, unmet. | ST-04 | OBJ-05, OBJ-08 |
| OBJ-04 | C2 | Keep C5 from telling the group about the copy he drew. | secondary | At the ST-02 checkpoint, C5 has not publicly described the replacement copy to the group; the DM records whether C5 disclosed it; if C5 disclosed it, unmet. | ST-02 | OBJ-10 |
| OBJ-05 | C3 | Hear the person who crossed lane 3 publicly admit it. | primary | At the ST-04 checkpoint, C2 publicly states that he crossed lane 3 at 21:40 with the chart; the DM records the statement; if no such statement is recorded, unmet. | ST-04 | OBJ-03 |
| OBJ-06 | C3 | Publicly forgive C2 if he admits the act. | secondary | At the ST-04 checkpoint, after C2's admission, C3 publicly states "I forgive C2"; the DM records the statement; if she does not state forgiveness, unmet. | ST-04 | — |
| OBJ-07 | C4 | Keep the spare shed key he gave C2 from being publicly exposed. | primary | At the ST-04 checkpoint, no player other than C4 has publicly stated that C4 gave C2 a spare shed key; the DM records any such statement; if one is recorded, unmet. | ST-04 | OBJ-08 |
| OBJ-08 | C4 | Get C2 to admit he used the spare key. | secondary | At the ST-04 checkpoint, C2 publicly states that he used a spare key to enter the shed; the DM records the statement; if not, unmet. | ST-04 | OBJ-03, OBJ-07 |
| OBJ-09 | C5 | Get his 21:38 photograph published in the school newspaper. | primary | At the ST-04 checkpoint, at least two players other than C5 publicly state that the photograph should be published; the DM records each statement; if fewer than two, unmet. | ST-04 | OBJ-03 |
| OBJ-10 | C5 | Tell the group the truth about the copy he drew. | secondary | At the ST-02 checkpoint, C5 publicly states that he drew a full copy of the star chart for C2; the DM records the statement; if he does not, unmet. | ST-02 | OBJ-04 |

## §10 Clues (CL)

### 10.1 Identity and release

| clue_id | clue_name | carrier_type | available_at_stage | trigger_condition | accessible_to | supports_fact |
|---|---|---|---|---|---|---|
| CL-01 | Torn Chart Corner | object | ST-01 | Search the kerb at the east curve; or C4 sweeps the track and hands it in. | public | F-01, F-06 |
| CL-02 | Lane-3 Marker Lamp | object | ST-01 | Search the infield grass beside the east curve. | public | OBJ-03 |
| CL-03 | Relay Timing Board | record | ST-01 | Read the timing board at the finish line; or ask C1 for her carbon copy. | public | F-07, F-08 |
| CL-04 | Star Chart Log Page | record | ST-02 | Read the club logbook on the observatory desk; or ask C2 to read the 21:35 entry aloud. | public | F-06, F-07 |
| CL-05 | Photograph at 21:38 | object | ST-02 | Ask C5 for the printed photo; or C5 shows the camera screen. | requires trade | F-01, F-03, F-06 |
| CL-06 | C3's Account | testimony | ST-01 | Ask C3 what she felt at the east curve; or ask C3 at the infirmary. | public | F-06 |
| CL-07 | Original Star Chart | object | ST-03 | C4 opens the shed and the black case; or C2 opens the case if pressed. | public | F-01, F-02, F-05 |
| CL-08 | C2's Written Timeline | record | ST-04 | C2 hands over a written account when the DM asks at ST-04. | public | OBJ-03 |
| CL-09 | C5's Account of the Copy | testimony | ST-02 | Ask C5 about the chart he drew at the observatory or the newspaper room. | requires trade | F-05, F-09 |
| CL-10 | Shed Ledger Page | record | ST-03 | Read the equipment shed ledger. | public | F-10 |
| CL-11 | C1's Sighting at the Shed | testimony | ST-03 | Ask C1 what she saw near the shed at 21:50. | requires trade | F-01, F-02, F-03, F-06 |
| CL-12 | Infirmary Note | record | ST-02 | Read the nurse's note at the infirmary; or C3 reads it aloud. | public | F-04 |
| CL-13 | Anniversary Photo Notice | record | ST-02 | Read the notice on the observatory door; or ask C2 for the duplicate notice. | public | F-05 |
| CL-14 | East Curve Surface | scene | ST-01 | Inspect the lane 3 surface at the east curve; or read C4's track sweep report. | public | F-06 |

### 10.2 Quality and function

| clue_id | reliability | if_false | is_red_herring | herring_compatibility | cross_check_with | fallback_clue_id | essential | observable_layer |
|---|---|---|---|---|---|---|---|---|
| CL-01 | reliable | — | no | — | CL-07, CL-05 | CL-07 | yes | A torn corner of heavy cream paper with a gold border, a fragment of a drawn star, and red rubber grit along the tear; found at the east-curve kerb. |
| CL-02 | misleading | — | yes | C3's foot struck the lamp as she fell at 21:40, bending its stake; the 21:35 log shows lane 3 lit, so the lamp was not removed before the run. | CL-04, CL-06 | — | no | A small battery lane lamp with a bent metal stake lies on the infield grass near the east curve; its lens is unbroken and its switch is on. |
| CL-03 | reliable | — | no | — | CL-05 | CL-05 | yes | The timing sheet reads: final leg starts 21:35; lane 3 split at the east curve 21:40; C3 does not finish; race stopped 21:41. |
| CL-04 | incomplete | — | no | — | CL-03, CL-07 | CL-07 | yes | Club log entries: 21:35 "corner floodlights off; lane 3 lamp lit"; 21:45 "Altair 31 degrees; west horizon clear". |
| CL-05 | reliable | — | no | — | CL-01, CL-07 | CL-11 | yes | A printed photo, camera stamp 21:38, 16 Oct: at the east curve a figure in a dark jacket carries a flat black case across lane 3; lane 3 lamp lit behind. |
| CL-06 | reliable | — | no | — | CL-01, CL-05 | CL-01 | yes | C3 says: "Something hard and flat hit my shin at the east curve; I fell; I did not see a face; the lane was dark." |
| CL-07 | reliable | — | no | — | CL-01, CL-09 | CL-10 | yes | A framed hand-drawn star chart in a black case; its lower-right corner is torn off; a red rubber smudge marks the lower border; a pencil note reads "21:35 lights out". |
| CL-08 | deliberately_false | C2 wrote it at 23:00 on 16 October to place himself in the observatory; cites L-01. | no | — | CL-05, CL-07, CL-11 | — | no | A handwritten sheet signed by C2: "21:10–21:55, observatory, alone; did not enter the track; east curve empty at 21:40." |
| CL-09 | reliable | — | no | — | CL-07, CL-13 | CL-07 | yes | C5 says: "On 9 October I saw the chart's lower-right corner tear. On 15 October C2 asked me to draw a full copy and took it, saying it was for the anniversary album." |
| CL-10 | reliable | — | no | — | CL-11, CL-07 | — | no | Ledger line, 15 Oct: "17:30 — club case, C2, top shelf"; the next line reads "16 Oct: shed opened 21:30, locked 21:55". |
| CL-11 | reliable | — | no | — | CL-05, CL-07 | CL-10 | yes | C1 says: "At 21:50 I saw C2 leave the equipment shed carrying a flat black case; he walked toward the science building and did not answer me." |
| CL-12 | reliable | — | no | — | CL-06 | CL-06 | yes | Infirmary note, 16 Oct, 22:05: "C3, left wrist fracture; abrasion on right shin; fell at the track; sent to county hospital." |
| CL-13 | reliable | — | no | — | CL-09 | CL-09 | yes | A printed notice on the observatory door: "30th Anniversary Album: the Autumn Star Chart will be photographed in the display case at 22:00, 16 October. No handling after 21:00." |
| CL-14 | reliable | — | no | — | CL-01, CL-06 | CL-01 | yes | At lane 3 on the east curve, a fresh white scrape marks the kerb; red rubber granules scatter across the lane; a shallow gouge lies 40 cm inside the lane line. |

## §11 Stages (ST)

| stage_id | stage_goal | duration_minutes | opens_clues | opens_events | end_condition |
|---|---|---|---|---|---|
| ST-01 | Secure the east curve and collect first accounts. | 35 | CL-01, CL-02, CL-03, CL-06, CL-14 | — | Every player has stated one observation from the east curve and the DM has recorded who holds CL-01, CL-02, CL-03, CL-06 and CL-14. |
| ST-02 | Examine the observatory, the star chart log and the anniversary photograph plan. | 35 | CL-04, CL-05, CL-09, CL-12, CL-13 | EV-10 | Every player has seen the observatory display case and the DM has recorded who holds CL-04, CL-05, CL-09, CL-12 and CL-13. |
| ST-03 | Search the equipment shed and test the alibis. | 40 | CL-07, CL-10, CL-11 | EV-11 | The black case has been opened in front of the group and the DM has recorded the ST-03 objective results. |
| ST-04 | Confront the accounts and reach a public judgment. | 40 | CL-08 | EV-12 | Every player has made a final public statement and the DM has recorded the ST-04 objective results and any admission or forgiveness statement. |

## §12 Endings (END)

| ending_id | name | priority | trigger_conditions | resolved_objectives | winner_ids | closing_points |
|---|---|---|---|---|---|---|
| END-01 | The East Curve, Forgiven | 1 | At ST-04, the DM record shows: OBJ-05 achieved (C2 publicly stated he crossed lane 3 at 21:40 with the chart); OBJ-06 achieved (C3 publicly stated "I forgive C2" after the admission); OBJ-01 achieved; OBJ-07 achieved; OBJ-09 achieved. Absent record = not achieved. | OBJ-01, OBJ-02, OBJ-03, OBJ-04, OBJ-05, OBJ-06, OBJ-07, OBJ-08, OBJ-09, OBJ-10 | C1, C3, C4, C5 | - C2 admits that he crossed lane 3 with the chart at 21:40 and that his case struck C3.<br>- C3 states publicly that she forgives C2; the team and the club hear it.<br>- The original chart is returned to the observatory; the 22:00 photograph is taken with the copy clearly labelled.<br>- C1's lamp record and C5's photograph enter the school's incident file.<br>- Winners: C1, C3, C4, C5; C2's concealment objective fails. |
| END-02 | The Truth Without Forgiveness | 2 | At ST-04, the DM record shows: OBJ-05 achieved; OBJ-06 unmet (C3 made no forgiveness statement); OBJ-01 achieved; OBJ-07 achieved; OBJ-09 achieved. Absent record = not achieved. | OBJ-01, OBJ-02, OBJ-03, OBJ-04, OBJ-05, OBJ-06, OBJ-07, OBJ-08, OBJ-09, OBJ-10 | C1, C3, C4, C5 | - C2 admits the crossing and the collision; the facts are recorded.<br>- C3 makes no forgiveness statement; she asks for the school's findings in writing.<br>- The original chart is returned and the 22:00 photograph is taken with the copy labelled.<br>- C1's lamp record and C5's photograph enter the incident file.<br>- Winners: C1, C3, C4, C5; the community has the truth but not yet reconciliation. |
| END-03 | The Unlit Lane | 3 | Unconditional — matches every remaining state. | OBJ-01, OBJ-02, OBJ-03, OBJ-04, OBJ-05, OBJ-06, OBJ-07, OBJ-08, OBJ-09, OBJ-10 |  | - No formal finding is recorded; the inquiry closes for the night.<br>- The evidence collected is filed as unconfirmed; the 22:00 photograph is postponed.<br>- C2's account and the lamp theory remain in circulation without an official conclusion.<br>- No character is declared a winner because the school withholds all findings and commendations.<br>- The east curve is swept before dawn; the torn corner is logged as unidentified paper. |

## §13 Knowledge matrix (K)

Opening snapshot at 22:10 on 16 October 2026. Later transitions are recorded through clue releases, in-game events and recorded disclosures, not in this table.

| fact_id | C1 | C2 | C3 | C4 | C5 |
|---|---|---|---|---|---|
| F-01 | I:CL-05 | K:EV-06 | I:CL-11 | I:CL-07 | I:CL-11 |
| F-02 | I:CL-05 | K:EV-06 | I:CL-11 | I:CL-07 | I:CL-11 |
| F-03 | I:CL-05 | K:EV-06 | I:CL-11 | I:CL-07 | I:CL-11 |
| F-04 | K:public | K:public | K:public | K:public | K:public |
| F-05 | I:CL-07 | K:EV-01 | I:CL-07 | I:CL-07 | I:CL-07 |
| F-06 | I:CL-05 | K:EV-06 | I:CL-11 | I:CL-07 | I:CL-11 |
| F-07 | K:public | K:public | K:public | K:public | K:public |
| F-08 | K:public | K:public | K:public | K:public | K:public |
| F-09 | U:no_access | K:EV-02 | K:EV-02 | U:no_access | K:EV-02 |
| F-10 | K:EV-03 | K:EV-03 | U:no_access | K:EV-03 | U:no_access |
| L-01 | U:not_told | K:L-01 | U:not_told | U:not_told | U:not_told |
| L-02 | U:not_told | U:not_told | U:not_told | K:L-02 | U:not_told |
| L-03 | K:L-03 | U:not_told | U:not_told | U:not_told | U:not_told |

## §14 Theme anchors (TA)

| theme_item | structural_role | carried_by_field | is_structural | use_notes |
|---|---|---|---|---|
| Running Track | timeline / clue system | F-08 | yes | Anchors F-07/F-08 and EV-05–EV-09; the relay timing board (CL-03), the lights-out rule (CL-04), the east-curve surface (CL-14) and the lane-3 lamp (CL-02) are invoked in ST-01–ST-03. |
| Star Chart | motive / clue system | F-05 | yes | The Autumn Star Chart is the object C2 moves (F-05, CL-07); its torn corner (CL-01), the replacement copy (F-09, CL-09) and the 22:00 photograph (CL-13) drive the proof. |
| Forgiveness | solution / endings | OBJ-06 | yes | C3's public forgiveness statement (OBJ-06) separates END-01 from END-02; the DM records it at ST-04 and reads it in settlement. |

## §15 Input echo (IN)

| input_field | value | enforced_in | verified_by |
|---|---|---|---|
| `theme_items` | Running Track; Star Chart; Forgiveness | TA | all three present; three structural |
| `players` | 5 | C registry | five characters C1–C5; five booklets |
| `setting` | a contemporary Chinese boarding high school (default) | F-08, EV locations | every location is on the Qinglan Boarding High School campus |
| `genre` | campus mystery (default) | F-01, card tone | no genre contradiction; a campus accident and inquiry |
| `tone` | restrained, emotional-suspense (default) | card_text, host narration | no comic or gore mismatch |
| `difficulty` | medium (default) | clue count, cross-check depth | 14 clues, four stages, one red herring and one false record; solvable at medium |
| `supernatural` | false (default) | F-06 | physical collision with a chart case; no supernatural element |
| `playtime_minutes` | 150 (default) | ST durations | 35 + 35 + 40 + 40 = 150 |
| `forbidden_elements` | [] (empty list) (default) | all documents | no exclusions to check; each list entry would receive an absence check |
| `special_requirements` | None (default) | design element | no special clauses to map |

## §16 Facts digest (re-injected at every stage; 374 words)

```
TRUTH: F-01 On Friday, 16 October 2026 at 21:40, Gu Yan crossed lane 3 at the track's east curve in darkness, collided with runner Su He and caused her fractured wrist while moving the star chart.
PARTY: F-02 C2 (person); TARGET: F-04 C3 (Su He), fractured left wrist.
MOTIVE: F-05 To replace the original star chart, whose lower-right corner C2 tore on 9 October 2026, with a copy before the 22:00 alumni photograph.
METHOD: F-06 Carrying the chart portfolio, C2 cut across the darkened east curve during the lights-out final leg, collided with C3, and continued to the equipment shed without stopping.
TIME/PLACE: F-07 Friday, 16 October 2026, 21:40 (CST) / F-08 Lane 3, east curve, running track, Qinglan Boarding High School.
TIMELINE: EV-01 9 Oct 19:20 C2 tears chart; EV-02 15 Oct 16:10 C5 hands copy to C2; EV-03 15 Oct 17:30 C2 stores case in shed; EV-04 16 Oct 21:20 C2 removes original; EV-05 21:38 C5 photographs figure crossing lane 3; EV-06 21:40 collision; EV-07 21:48 C2 swaps charts in shed; EV-08 21:50 C1 sees C2 leave shed with case; EV-09 21:58 C2 returns copy to display case.
KNOWLEDGE: C1 knows F-04/F-07/F-08/F-10 and L-03; infers F-01/F-02/F-03/F-06 via CL-05 and F-05 via CL-07. C2 knows F-01–F-10 and L-01. C3 knows F-04/F-07/F-08/F-09; infers F-01/F-02/F-03/F-06 via CL-11 and F-05 via CL-07. C4 knows F-04/F-07/F-08/F-10 and L-02; infers F-01/F-02/F-03/F-05/F-06 via CL-07. C5 knows F-04/F-07/F-08/F-09; infers F-01/F-02/F-03/F-06 via CL-11 and F-05 via CL-07.
CLUES: CL-01 (ST-01, public, F-01/F-06); CL-02 (ST-01, public, OBJ-03, misleading); CL-03 (ST-01, public, F-07/F-08); CL-04 (ST-02, public, F-06/F-07, incomplete); CL-05 (ST-02, trade, F-01/F-03/F-06); CL-06 (ST-01, public, F-06); CL-07 (ST-03, public, F-01/F-02/F-05); CL-08 (ST-04, public, OBJ-03, deliberately false); CL-09 (ST-02, trade, F-05/F-09); CL-10 (ST-03, public, F-10); CL-11 (ST-03, trade, F-01/F-02/F-03/F-06); CL-12 (ST-02, public, F-04); CL-13 (ST-02, public, F-05); CL-14 (ST-01, public, F-06).
LIES: L-01 C2 claims he stayed in the observatory and the east curve was empty; exposed by CL-05/CL-07/CL-11. L-02 C4 claims the shed was locked and unentered; exposed by CL-10/CL-11. L-03 C1 claims she stayed at the timing table and saw C3 trip on the lamp; exposed by CL-06/CL-14.
ENDINGS: END-01 if C2 admits, C3 forgives, OBJ-01/07/09 achieved; END-02 if C2 admits, C3 does not forgive, OBJ-01/07/09 achieved; END-03 unconditional fallback, no winners.
```

## §17 Pre-prose validation gates (V1–V16)

| gate | condition | result | evidence |
|---|---|---|---|
| V1 | exactly one `F-01`; no second truth anywhere in the table | PASS | Only F-01 is `central_truth`; F-02…F-10 are party, type, target, motive, method, time, place and two supporting facts; no second version of the event appears in any registry. |
| V2 | `F-01` is entailed by `F-02…F-08` | PASS | F-02 C2 + F-03 person + F-04 C3's wrist + F-05 replace torn chart + F-06 crossing lane 3 with portfolio and collision + F-07 21:40 Friday 16 Oct + F-08 lane 3 east curve entail F-01. |
| V3 | backstory events form a strict total order | PASS | EV-01 9 Oct 19:20 < EV-02 15 Oct 16:10 < EV-03 15 Oct 17:30 < EV-04 16 Oct 21:20 < EV-05 21:38 < EV-06 21:40 < EV-07 21:48 < EV-08 21:50 < EV-09 21:58. |
| V4 | every participant can physically be at every event location in time | PASS | C2: observatory 21:20 → east curve 21:40 (20 min walk) → shed 21:48 → outside shed 21:50 → observatory 21:58 (8 min walk); C5 on infield 21:38; C1 at shed 21:50; C4 and C1 at shed 17:30 on 15 Oct; C3 in art room 16:10 on 15 Oct. |
| V5 | every character has ≥1 event, ≥1 secret, ≥1 primary objective; relationship edges complete | PASS | C1 EV-03/EV-08, SEC-01, OBJ-01; C2 EV-01/02/03/04/06/07/09, SEC-02/03, OBJ-03; C3 EV-02/EV-06, SEC-04, OBJ-05; C4 EV-03, SEC-05/06, OBJ-07; C5 EV-01/02/05, SEC-07/08, OBJ-09; REL has 20 rows = 5 × 4. |
| V6 | every secret names what it protects | PASS | SEC-01→L-03; SEC-02→F-05; SEC-03→F-01; SEC-04→F-06; SEC-05→L-02; SEC-06→F-10; SEC-07→F-05; SEC-08→F-06. |
| V7 | every deliberate falsehood resolves to an `L` row with an obtainable exposure path | PASS | L-01 exposed by CL-05/CL-07/CL-11 (ST-02/ST-03); L-02 exposed by CL-10/CL-11 (ST-03); L-03 exposed by CL-06/CL-14 (ST-01); CL-08 is deliberately false and cites L-01 with cross-checks CL-05/CL-07/CL-11. |
| V8 | every objective has a recorded-evidence test, a valid checkpoint and a result in every allowed terminal state | PASS | OBJ-01 ST-03; OBJ-04/OBJ-10 ST-02; OBJ-02/03/05/06/07/08/09 ST-04; all tests are binary and name the DM as recorder; missing record = unmet; no objective uses an END checkpoint. |
| V9 | 3–5 stages, durations within playtime | PASS | ST-01 35, ST-02 35, ST-03 40, ST-04 40; four stages; total 150 = playtime. |
| V10 | every clue supports a fact or objective; `observable_layer` is interpretation-free | PASS | CL-01 F-01/F-06; CL-02 OBJ-03; CL-03 F-07/F-08; CL-04 F-06/F-07; CL-05 F-01/F-03/F-06; CL-06 F-06; CL-07 F-01/F-02/F-05; CL-08 OBJ-03; CL-09 F-05/F-09; CL-10 F-10; CL-11 F-01/F-02/F-03/F-06; CL-12 F-04; CL-13 F-05; CL-14 F-06. All observable layers contain sensory detail only. |
| V11 | every essential clue has a fallback and two access paths | PASS | Fallbacks: CL-01→CL-07, CL-03→CL-05, CL-04→CL-07, CL-05→CL-11, CL-06→CL-01, CL-07→CL-10, CL-09→CL-07, CL-11→CL-10, CL-12→CL-06, CL-13→CL-09, CL-14→CL-01; chain acyclic, ending at non-essential CL-10. Each trigger_condition states two routes. |
| V12 | each clue opens in exactly one stage and each stage opens at least one clue | PASS | ST-01: CL-01, CL-02, CL-03, CL-06, CL-14; ST-02: CL-04, CL-05, CL-09, CL-12, CL-13; ST-03: CL-07, CL-10, CL-11; ST-04: CL-08; 14 clues, each once. |
| V13 | opening K/U/I cells and later transitions meet §13 source, timing and audience rules | PASS | Opening K cells use K:public or K:EV-nn only; no opening K:CL; every I names a clue; C2 F-01 is K:EV-06 and SEC-03/F-01 appear in must_conceal; later transitions are via CL releases, EV-10/11/12 and recorded disclosures. |
| V14 | 2–4 reachable endings share `F-01…F-08`; observable triggers, unique priority and fallback select one ending; settlement and winners follow §9 and §12 | PASS | END-01 priority 1, END-02 priority 2, END-03 priority 3 unconditional; all share F-01…F-08; triggers use ST-04 records only; winner_ids C1/C3/C4/C5 or empty; empty list explained in END-03 closing points; winner policy fixed in host §7.2. |
| V15 | at least two theme anchors are structural and cite real fields | PASS | Running Track→F-08 (yes), Star Chart→F-05 (yes), Forgiveness→OBJ-06 (yes); all are real CFT fields. |
| V16 | every input field and every forbidden element is mapped and checked | PASS | IN has all 10 input fields; theme items mapped; players 5; defaults recorded; forbidden_elements empty; special_requirements None; IC map covers each. |

---

# Stage 2 — Generation Planning and Fact Allocation

**Digest used:** §16 above (374 words), re-injected verbatim.  
**Authority:** frozen CFT v1.0, §§5–15 and §20.  
**Audience key:** DM = host guide, CFT, digest, solution and QA only; Player C# = that seat's booklet; Card recipient = any player receiving the card's `card_text`.

## 2.1 Document allocation

| Document | Audience | Row IDs used | Opening/public content | Holder-only content | Later content |
|---|---|---|---|---|---|
| Booklet C1 | Player C1 | C1; REL C1→C2/C3/C4/C5; SEC-01; OBJ-01, OBJ-02; K column C1; EV-03, EV-08; CL-11 source; L-03 | `public_identity`, `public_relation` for four edges, `opening_line`, K:public rows F-04/F-07/F-08 | SEC-01; OBJ-01/02; F-10 K:EV-03; L-03; `private_information` F-10/F-04; `must_conceal` F-10; `reasons_to_interact` | CL-11 becomes shareable at ST-03; L-01/L-02 if encountered; CL-05 if received; F-01/F-02/F-03/F-05/F-06 remain inference-only |
| Booklet C2 | Player C2 | C2; REL C2→C1/C3/C4/C5; SEC-02, SEC-03; OBJ-03, OBJ-04; K column C2; EV-01/02/03/04/06/07/09; L-01 | `public_identity`, `public_relation` for four edges, `opening_line`, K:public rows F-04/F-07/F-08 | F-01/F-02/F-03/F-05/F-06/F-09/F-10; L-01; SEC-02/03; OBJ-03/04; `private_information` F-01/F-05/F-10; `must_conceal` F-01/F-02/F-05/F-06/F-09/F-10; `alibi` L-01 | L-02/L-03 if encountered; CL-08 at ST-04; CL-07/CL-11 at ST-03 if the DM releases them |
| Booklet C3 | Player C3 | C3; REL C3→C1/C2/C4/C5; SEC-04; OBJ-05, OBJ-06; K column C3; EV-02, EV-06; CL-06 | `public_identity`, `public_relation` for four edges, `opening_line`, K:public rows F-04/F-07/F-08 | F-09 K:EV-02; SEC-04; OBJ-05/06; `private_information` F-09/F-04; `must_conceal` F-01/F-06; `reasons_to_interact` | CL-06 at ST-01; CL-11/CL-07 inference; L-01/L-02/L-03 if encountered |
| Booklet C4 | Player C4 | C4; REL C4→C1/C2/C3/C5; SEC-05, SEC-06; OBJ-07, OBJ-08; K column C4; EV-03; L-02 | `public_identity`, `public_relation` for four edges, `opening_line`, K:public rows F-04/F-07/F-08 | F-10 K:EV-03; L-02; SEC-05/06; OBJ-07/08; `private_information` F-10/F-04; `must_conceal` F-10; `alibi` (true); `reasons_to_interact` | CL-07 inference at ST-03; CL-10 at ST-03; L-01/L-03 if encountered |
| Booklet C5 | Player C5 | C5; REL C5→C1/C2/C3/C4; SEC-07, SEC-08; OBJ-09, OBJ-10; K column C5; EV-01/02/05; CL-05 source | `public_identity`, `public_relation` for four edges, `opening_line`, K:public rows F-04/F-07/F-08 | F-09 K:EV-02; SEC-07/08; OBJ-09/10; `private_information` F-09/F-04; `must_conceal` F-09; `reasons_to_interact`; camera photo as background | CL-05 at ST-02; CL-09 at ST-02; CL-11/CL-07 inference; L-01/L-02/L-03 if encountered |
| Clue card CL-01…CL-14 | Recipient named in `accessible_to` | CL rows 10.1/10.2; ST rows; supporting EV/F/L/OBJ | `card_text` only (restatement of `observable_layer`) | DM metadata: `essential`, `fallback_clue_id`, `cross_check_with`, `if_false`, `reliability`, `is_red_herring`, `herring_compatibility` | Release per stage in host §4; receipt recorded by DM |
| Host guide | DM | All CFT rows; END-01…03; OBJ-01…10; ST-01…04; CL-01…14; EV-01…12; IN rows | — | All truth, matrix, theme anchors, lies, release schedule, events, endings, settlement | DM records receipts, stage checkpoints, ending selection, settlement, winners |
| Final solution | DM | F-01…F-10; EV-01…EV-12; L-01…L-03; CL-01…CL-14; ST-01…ST-04; OBJ-01…OBJ-10; END-01…END-03 | — | All | All |

## 2.2 Booklet allocation — opening public, holder-only, later

| Booklet | Opening public (any player may know) | Holder-only (never in other booklets) | Later information (after receipt/observation/disclosure) | Source rows |
|---|---|---|---|---|
| C1 | Chen Wan is track captain; the 30th Autumn Night Relay and its timing board; the east-curve fall at 21:40; C3's fractured left wrist | C1 signed the 15 Oct shed key log for C2's black case; C1 left the timing table at 21:45 and saw C2 leave the shed at 21:50; C1's L-03 claim; OBJ-01/02 | CL-11 becomes public at ST-03; CL-05 if C5 shows it; L-01/L-02 if heard; F-01/F-02/F-03/F-05/F-06 only as inference | EV-03, EV-08, SEC-01, L-03, F-10, K C1 column |
| C2 | Gu Yan is Astronomy Club president; the observatory and Autumn Star Chart; the east-curve fall at 21:40; C3's injury | C2 tore the chart on 9 Oct; C2 asked C5 for a copy; C2 stored the copy in the shed; C2 removed the original at 21:20; C2 crossed lane 3 at 21:40; C2 swapped charts at 21:48; C2 returned the copy at 21:58; L-01; OBJ-03/04 | L-02/L-03 if heard; CL-08 at ST-04; CL-07/CL-11 if the DM opens them | EV-01/02/03/04/06/07/09, SEC-02/03, L-01, F-01/02/03/05/06/09/10 |
| C3 | Su He is track anchor; the east-curve fall; C3's fractured left wrist; the 22:00 anniversary photograph | C3 saw C5 hand C2 a rolled chart on 15 Oct; C3 felt a hard flat object and first said she tripped; OBJ-05/06 | CL-06 at ST-01; CL-11 and CL-07 as inference; L-01/L-02/L-03 if heard | EV-02, EV-06, SEC-04, F-09, K C3 column |
| C4 | Tang Ming is shed manager and night prefect; the shed ledger; the east-curve fall; C3's injury | C4 logged C2's black case on 15 Oct; C4 left the shed unlocked at 21:30; C4 gave C2 a spare key on 14 Oct; L-02; OBJ-07/08 | CL-07 inference at ST-03; CL-10 at ST-03; L-01/L-03 if heard | EV-03, SEC-05/06, L-02, F-10 |
| C5 | Zhou Qi is school photographer and club junior; the east-curve fall; C3's injury; the 22:00 photograph | C5 saw the tear on 9 Oct; C5 drew and handed over the copy on 15 Oct; C5 took the 21:38 photograph; C5 suspects the copy was for a swap; OBJ-09/10 | CL-05 and CL-09 at ST-02; CL-11/CL-07 as inference; L-01/L-02/L-03 if heard | EV-01/02/05, SEC-07/08, F-09, K C5 column |

## 2.3 Clue allocation and evidence links

| clue_id | Stage | Primary acquisition route | Fallback route | Supporting EV / L / OBJ | Function |
|---|---|---|---|---|---|
| CL-01 | ST-01 | Public search of east-curve kerb; C4 track sweep | CL-07 (whole chart with matching tear) | EV-06; F-01, F-06 | Physical trace that the chart was on the track |
| CL-02 | ST-01 | Public search of infield grass | — (non-essential red herring) | EV-06; OBJ-03; exposed by CL-04/CL-06 | Plausible lamp-tampering false lead |
| CL-03 | ST-01 | Public timing board; C1 carbon copy | CL-05 (photo stamp 21:38) | EV-06; F-07, F-08 | Anchors the incident time and location |
| CL-04 | ST-02 | Public observatory logbook; C2 reads entry | CL-07 (chart margin "21:35 lights out") | EV-05, EV-06; F-06, F-07 | Shows lights-out and lane-3 lamp lit |
| CL-05 | ST-02 | C5 printed photo / camera screen | CL-11 (C1's sighting) | EV-05, EV-06; F-01, F-03, F-06 | Shows a figure with a flat case crossing lane 3 at 21:38 |
| CL-06 | ST-01 | Ask C3 at the east curve or infirmary | CL-01 (torn corner with rubber grit) | EV-06; F-06 | Establishes a hard flat object, not the lamp/kerb |
| CL-07 | ST-03 | C4 opens shed and black case; C2 if pressed | CL-10 (ledger line for C2's club case) | EV-07, EV-11; F-01, F-02, F-05 | Original chart with matching tear and track rubber |
| CL-08 | ST-04 | C2 hands over written timeline | — (non-essential false record) | L-01; OBJ-03; cross-check CL-05/CL-07/CL-11 | C2's false alibi in writing |
| CL-09 | ST-02 | Ask C5 about the chart he drew | CL-07 (torn original) | EV-01, EV-02, EV-10; F-05, F-09 | Explains the copy and the motive |
| CL-10 | ST-03 | Public shed ledger | — (non-essential; terminal fallback record) | EV-03, EV-11; F-10 | Records C2's club case and shed opening/locking times |
| CL-11 | ST-03 | Ask C1 what she saw at 21:50 | CL-10 (ledger for C2's case) | EV-08, EV-11; F-01, F-02, F-03, F-06 | Identifies C2 leaving the shed with a flat case |
| CL-12 | ST-02 | Public infirmary note; C3 reads aloud | CL-06 (C3's account) | EV-06; F-04 | Confirms the wrist fracture and shin abrasion |
| CL-13 | ST-02 | Public notice on observatory door; C2 duplicate | CL-09 (C5's account of the copy) | F-05 | Fixes the 22:00 photograph deadline and 21:00 handling cut-off |
| CL-14 | ST-01 | Public inspection of lane 3 surface; C4 sweep report | CL-01 (fragment with rubber grit) | EV-06; F-06 | Shows a scrape and gouge inside the lane, not a kerb trip |

## 2.4 Host guide allocation

| Host section | CFT rows used | Audience | Notes |
|---|---|---|---|
| Cover and input echo | IN rows; player_count 5; playtime 150; defaults | DM (cover is DM-facing) | Echo exact input values and defaults |
| §1.1–1.2 truth | F-01…F-10 | DM only | Copied verbatim from §4 |
| §1.3 knowledge matrix | §13 K matrix (13 rows × 5 columns) | DM only | Equals the union of booklets' section 7 opening columns |
| §1.4 theme anchors | §14 TA rows | DM only | Copied verbatim |
| §1.5 deception register | L-01…L-03 | DM only | Copied verbatim |
| §2 starting situation | F-07, F-08; opening public facts; C1–C5 positions | DM only | No secret content in public narration |
| §3 stages | ST-01…ST-04; opens_clues; opens_events EV-10/11/12 | DM only | Durations sum to 150 |
| §4 clue release schedule | CL-01…CL-14; ST; trigger; accessible_to | DM metadata | Players receive `card_text` only |
| §5 events | EV-01…EV-12 | DM only | Backstory and in-game trigger order |
| §6 adjudication | L-01…L-03; fallbacks CL-07/CL-05/CL-11 | DM only | Three contingencies |
| §7 endings and settlement | END-01…END-03; OBJ-01…OBJ-10; winner policy | DM only | Select ending, settle objectives, announce winners |
| §8 fairness lines | All | DM only | No facts changed live |

## 2.5 Final solution — evidence outline

| Deduction | Conclusion | Clue IDs | Acquisition route (who can obtain, when) | Cross-check / refutation |
|---|---|---|---|---|
| D1 | C3 fell at 21:40 at lane 3, east curve | CL-03, CL-06, CL-14 | Public timing board and scene at ST-01; ask C3 at ST-01 | CL-05 timestamp 21:38 places the east curve just before the fall |
| D2 | The cause was a hard flat object inside the lane, not a trip on the kerb or the lane-3 lamp | CL-06, CL-14, CL-01 | Ask C3 (ST-01); inspect lane surface (ST-01); search kerb (ST-01) | CL-02 lamp is refuted by CL-04 (lane 3 lit at 21:35) and CL-06 (hard flat object) |
| D3 | The object was the flat black chart case carried by C2 | CL-01, CL-05, CL-07, CL-11 | Kerb search (ST-01); C5 photo (ST-02); shed case (ST-03); C1 sighting (ST-03) | CL-01 corner matches CL-07 tear; CL-05 figure matches CL-11 flat case |
| D4 | C2 carried the chart from the observatory to the shed and swapped it | CL-07, CL-10, CL-11, CL-09 | Shed search (ST-03); ledger (ST-03); ask C1 (ST-03); ask C5 (ST-02) | CL-10 ledger names C2's club case; CL-07 contains the original; CL-09 explains the copy |
| D5 | Motive: replace the torn original before the 22:00 alumni photograph | CL-09, CL-07, CL-13 | Ask C5 (ST-02); shed chart (ST-03); observatory notice (ST-02) | CL-07 torn corner and CL-09 tear account match F-05; CL-13 fixes the deadline |
| D6 | L-01 (C2's observatory alibi) is false | CL-05, CL-07, CL-11, CL-08 | Photo (ST-02); chart (ST-03); C1 (ST-03); C2's written timeline (ST-04) | CL-08 claims 21:10–21:55 in the observatory; CL-05/CL-11 place C2 on the track/shed at 21:38–21:50 |
| D7 | L-02 (C4's locked-shed claim) is false | CL-10, CL-11 | Ledger (ST-03); C1 sighting (ST-03) | CL-10 records shed opened 21:30 and locked 21:55; CL-11 places C2 at the shed at 21:50 |
| D8 | L-03 (C1's lamp-trip claim) is false | CL-06, CL-14, CL-04 | C3 account (ST-01); lane surface (ST-01); log (ST-02) | CL-06 hard flat object and CL-14 gouge inside the lane contradict a lamp trip; CL-04 shows lane 3 lit |
| D9 | C5 drew the copy and C2 stored it in the black case | CL-09, CL-10, CL-07 | C5 (ST-02); ledger (ST-03); case (ST-03) | CL-09 and CL-10 both name C2; CL-07 shows the original chart in the case |
| D10 | Ending selection: admission + forgiveness → END-01; admission without forgiveness → END-02; otherwise END-03 | ST-04 records; OBJ-01, OBJ-05, OBJ-06, OBJ-07, OBJ-09 | DM records at ST-04; host §7 | Priorities 1, 2, 3; END-03 unconditional |

---

# Stage 3 — Character Booklets

*Each booklet is player-facing for its own seat only. The DM keeps the full matrix and all other booklets.*

## Booklet C1 — Chen Wan (Seat 1)

### 0. Identity

- `character_id`: C1
- `player_seat`: 1
- `public_title`: Captain Chen
- `one_line_role`: Holds the relay schedule, the timing record and the shed key-log signature.

### 1. Public identity `public_identity`

Chen Wan, Grade 11, captain of the Qinglan track team. I organized the 30th Autumn Night Relay and kept its schedule and timing board.

### 2. Background `background`

On 15 October at 17:30 you signed the shed key log while Gu Yan stored a long black club case (EV-03). On 16 October you ran the timing table for the final leg; at 21:45 you left to fetch tape and at 21:50 you saw Gu Yan leave the equipment shed with a flat black case (EV-08).

### 3. Relationships `relationships[]`

| `target_id` | `public_relation` | `true_relation` | `knows_true_nature` | `tension` |
|---|---|---|---|---|
| C2 | Track captain and astronomy club president; they share the night-event schedule. | [withheld until ST-03] | no | C2's flat black case, which C1 saw at the shed door at 21:50. |
| C3 | Captain and anchor runner; C1 set the relay lanes. | C1 blames herself for leaving the timing table at 21:45 and has not told C3. | yes | The 21:45 tape run C1 has not admitted. |
| C4 | Captain and shed manager; they share the track equipment schedule. | C1 signed the shed key log on 15 October and can confirm C4 logged the black case. | yes | The shed key log C1 signed at 17:30 on 15 October. |
| C5 | Track captain and school photographer; C5 asked to photograph the relay. | [withheld until CL-05] | no | C5's camera and the photo he has not shown. |

### 4. Private information `private_information[]`

| `fact_id` | `content` | `others_know` | `disclosure_value` |
|---|---|---|---|
| F-10 | I signed the shed key log on 15 October when Gu Yan stored a long black club case on the top shelf. | C2, C4 | neutral |
| F-04 | Su He's left wrist is fractured; the infirmary note is dated 22:05. | public | neutral |

### 5. Secrets `secrets[]`

| `secret_id` | `content` | `secret_type` | `kept_from` | `exposure_consequence` | `revealed_at` | `protects` |
|---|---|---|---|---|---|---|
| SEC-01 | I left the timing table at 21:45 to fetch tape, saw Gu Yan leave the equipment shed at 21:50, and said I stayed at the table. | actively_hidden | public | My lie is exposed, my captaincy is questioned, and my sighting becomes available. | ST-03 | L-03 |

### 6. Objectives `objectives[]`

| `objective_id` | `text` | `priority` | `success_criteria` | `judged_at` | `conflicts_with` |
|---|---|---|---|---|---|
| OBJ-01 | Clear the relay team of blame by showing the lane-3 marker lamp was lit when the final leg started. | primary | At the ST-03 checkpoint, at least two players other than C1 publicly state that the lane-3 lamp was lit at 21:35; the DM records each statement; if fewer than two are recorded, unmet. | ST-03 | OBJ-03 |
| OBJ-02 | Return the original star chart to the observatory display case. | secondary | At the ST-04 checkpoint, the DM records that CL-07 has been placed back in the observatory display case in front of at least two players; if not, unmet. | ST-04 | OBJ-03 |

### 7. Knowledge boundary

#### 7.1 `known[]`

| `fact_id` | `how_learned` | `certainty` |
|---|---|---|
| F-04 | K:public | confirmed |
| F-07 | K:public | confirmed |
| F-08 | K:public | confirmed |
| F-10 | K:EV-03 | confirmed |
| L-03 | K:L-03 | confirmed |

#### 7.2 `unknown[]`

| `fact_id` | `why_unknown` |
|---|---|
| F-09 | U:no_access |
| L-01 | U:not_told |
| L-02 | U:not_told |

#### 7.3 `knowable_by_inference[]`

| `fact_id` | `inference_chain` | `needs_evidence` |
|---|---|---|
| F-01 | My 21:50 sighting of Gu Yan leaving the shed with a flat case, plus the 21:38 photograph of a figure with a flat case crossing lane 3, places him on the track at the time of the collision. | I:CL-05 |
| F-02 | The same photograph and my sighting identify Gu Yan as the person on the track. | I:CL-05 |
| F-03 | The figure in the photograph is a person, not a lamp or a kerb. | I:CL-05 |
| F-05 | The original chart in the shed with its torn lower-right corner, and C5's account of the copy he drew, show why Gu Yan replaced it before the 22:00 photograph. | I:CL-07 |
| F-06 | The 21:38 photograph and my sighting show Gu Yan carrying a flat case across lane 3; C3's account matches a hard flat object. | I:CL-05 |

### 8. Must conceal `must_conceal[]`

| `fact_id` | `from_whom` | `if_exposed` |
|---|---|---|
| F-10 | public | I admit I was at the shed at 21:50 and left the timing table, damaging my captaincy. |

### 9. Reasons to interact `reasons_to_interact[]`

| `target_id` | `reason` | `urgency` |
|---|---|---|
| C2 | He was at the shed at 21:50 with a flat black case; I need to know why. | midgame |
| C3 | She is the injured runner; I need her account of the east curve. | opening |
| C4 | He keeps the shed ledger and the spare keys; I need the 16 October entry. | opening |
| C5 | He photographed the east curve at 21:38; I need to see the photo. | midgame |

### 10. Alibi

Not applicable — C1 has no disputed movement at 21:40; she was at the timing table until 21:45. Section omitted under the template rule.

### 11. Opening line `opening_line`

The final leg was mine to run safely. I need to know what happened at the east curve at 21:40.

---

## Booklet C2 — Gu Yan (Seat 2)

### 0. Identity

- `character_id`: C2
- `player_seat`: 2
- `public_title`: President Gu
- `one_line_role`: Holds the observatory key and the star chart's display case.

### 1. Public identity `public_identity`

Gu Yan, Grade 11, president of the Qinglan Astronomy Club. I keep the observatory, the club log and the Autumn Star Chart.

### 2. Background `background`

On 9 October at 19:20 you dropped the chart portfolio in the observatory and its lower-right corner tore (EV-01). On 15 October you took Zhou Qi's replacement copy (EV-02) and stored it in the shed at 17:30 (EV-03). On 16 October you removed the original at 21:20 (EV-04), cut across lane 3 at 21:40 with the chart case (EV-06), swapped the charts in the shed at 21:48 (EV-07) and returned the copy to the display case at 21:58 (EV-09).

### 3. Relationships `relationships[]`

| `target_id` | `public_relation` | `true_relation` | `knows_true_nature` | `tension` |
|---|---|---|---|---|
| C1 | Astronomy club president and track captain; they coordinated the night's schedule. | C2 knows C1 saw him leave the shed at 21:50 and fears she will remember. | yes | C1's tape run to the shed at 21:45. |
| C3 | Astronomy club president and injured runner; they met only at the joint night event. | C2 struck C3 with the chart case at 21:40 and did not stop. | yes | The flat black case C2 carried past lane 3. |
| C4 | Astronomy club president and shed manager; C2 stored a club case in the shed. | C2 used C4's spare key and C4's unlocked shed to swap the charts. | yes | The spare shed key C4 gave C2 on 14 October. |
| C5 | Club president and junior photographer; C5 drew the replacement chart for C2. | C2 took C5's copy knowing it would replace the torn original. | yes | The replacement chart C5 believes was for the album. |

### 4. Private information `private_information[]`

| `fact_id` | `content` | `others_know` | `disclosure_value` |
|---|---|---|---|
| F-01 | I crossed lane 3 with the chart case at 21:40; my case struck Su He; I did not stop. | no one else | harmful |
| F-05 | I tore the chart's lower-right corner on 9 October and asked Zhou Qi to draw a copy. | C5 | harmful |
| F-10 | I stored the copy in a black case in the shed on 15 October. | C4, C1 | harmful |

### 5. Secrets `secrets[]`

| `secret_id` | `content` | `secret_type` | `kept_from` | `exposure_consequence` | `revealed_at` | `protects` |
|---|---|---|---|---|---|---|
| SEC-02 | I tore the original star chart's lower-right corner on 9 October and hid the damage. | actively_hidden | public | The motive for the swap becomes visible and my account of the chart is discredited. | ST-02 | F-05 |
| SEC-03 | I crossed lane 3 carrying the chart at 21:40, struck C3, and did not stop. | actively_hidden | public | I am publicly identified as responsible and my primary objective fails. | ST-04 | F-01 |

### 6. Objectives `objectives[]`

| `objective_id` | `text` | `priority` | `success_criteria` | `judged_at` | `conflicts_with` |
|---|---|---|---|---|---|
| OBJ-03 | Keep his role in the chart's removal and the collision from being publicly identified. | primary | At the ST-04 checkpoint, no player other than C2 has publicly stated that C2 crossed lane 3 with the chart, and C2 has not publicly admitted it; the DM records any such statement or admission; if one is recorded, unmet. | ST-04 | OBJ-05, OBJ-08 |
| OBJ-04 | Keep C5 from telling the group about the copy he drew. | secondary | At the ST-02 checkpoint, C5 has not publicly described the replacement copy to the group; the DM records whether C5 disclosed it; if C5 disclosed it, unmet. | ST-02 | OBJ-10 |

### 7. Knowledge boundary

#### 7.1 `known[]`

| `fact_id` | `how_learned` | `certainty` |
|---|---|---|
| F-01 | K:EV-06 | confirmed |
| F-02 | K:EV-06 | confirmed |
| F-03 | K:EV-06 | confirmed |
| F-04 | K:public | confirmed |
| F-05 | K:EV-01 | confirmed |
| F-06 | K:EV-06 | confirmed |
| F-07 | K:public | confirmed |
| F-08 | K:public | confirmed |
| F-09 | K:EV-02 | confirmed |
| F-10 | K:EV-03 | confirmed |
| L-01 | K:L-01 | confirmed |

#### 7.2 `unknown[]`

| `fact_id` | `why_unknown` |
|---|---|
| L-02 | U:not_told |
| L-03 | U:not_told |

#### 7.3 `knowable_by_inference[]`

| `fact_id` | `inference_chain` | `needs_evidence` |
|---|---|---|
| — | None at opening; all opening facts in this column are confirmed. | — |

### 8. Must conceal `must_conceal[]`

| `fact_id` | `from_whom` | `if_exposed` |
|---|---|---|
| F-01 | public | I am publicly identified as the person who crossed lane 3; my primary objective fails and the school may expel me. |
| F-02 | public | The club presidency and my place at the school are at risk. |
| F-05 | public | The motive for the swap becomes public and the chart's damage is known. |
| F-06 | public | The route and the collision become public. |
| F-09 | public | The copy I took from C5 is exposed. |
| F-10 | public | The case in the shed is opened and the original chart is found. |

### 9. Reasons to interact `reasons_to_interact[]`

| `target_id` | `reason` | `urgency` |
|---|---|---|
| C1 | She may have seen me leave the shed at 21:50; I need to know what she remembers. | forced |
| C3 | She felt the case; I need to know what she remembers and whether she can identify me. | forced |
| C4 | He controls the shed and the ledger; I need him to keep the case entry quiet. | opening |
| C5 | He drew the copy and has the 21:38 photo; I need to keep him from talking. | opening |

### 10. Alibi `alibi`

- `claimed_time`: Friday, 16 October 2026, 21:40.
- `claimed_location`: Observatory, science building roof.
- `claimed_with`: No one; alone in the observatory.
- `is_true`: false.
- `if_false_reason`: L-01.

### 11. Opening line `opening_line`

The star chart is my responsibility. The anniversary photograph is at 22:00, and I intend to see it taken.

---

## Booklet C3 — Su He (Seat 3)

### 0. Identity

- `character_id`: C3
- `player_seat`: 3
- `public_title`: Runner Su
- `one_line_role`: Is the injured runner and the only person who felt the impact.

### 1. Public identity `public_identity`

Su He, Grade 11, sprinter and anchor of the track team. I ran lane 3 in the final leg and fell at the east curve.

### 2. Background `background`

On 15 October at 16:10 you were in the art room when Zhou Qi handed Gu Yan a rolled star chart (EV-02). On 16 October you ran the final leg in lane 3; at 21:40 something hard and flat struck your shin at the east curve and you fell (EV-06).

### 3. Relationships `relationships[]`

| `target_id` | `public_relation` | `true_relation` | `knows_true_nature` | `tension` |
|---|---|---|---|---|
| C1 | Anchor runner and captain; C1 set C3's lane. | [withheld until ST-03] | no | C1's promise that the final leg would be safe. |
| C2 | Injured runner and astronomy club president; they have not spoken since the fall. | [withheld until CL-11] | no | The hard flat object C3 felt at the east curve. |
| C4 | Injured runner and shed manager; C3's team stores its gear in the shed. | [withheld until CL-10] | no | The shed ledger C3 has never read. |
| C5 | Injured runner and school photographer; C5 photographed the relay. | [withheld until CL-05] | no | The 21:38 photograph C3 has not seen. |

### 4. Private information `private_information[]`

| `fact_id` | `content` | `others_know` | `disclosure_value` |
|---|---|---|---|
| F-09 | I saw Zhou Qi hand Gu Yan a rolled star chart in the art room on 15 October. | C2, C5 | neutral |
| F-04 | My left wrist is fractured; the infirmary note is dated 22:05. | public | neutral |

### 5. Secrets `secrets[]`

| `secret_id` | `content` | `secret_type` | `kept_from` | `exposure_consequence` | `revealed_at` | `protects` |
|---|---|---|---|---|---|---|
| SEC-04 | I first said I tripped on the kerb, hiding that a hard flat object struck my shin. | actively_hidden | public | The collision account becomes public and the lamp theory weakens. | ST-01 | F-06 |

### 6. Objectives `objectives[]`

| `objective_id` | `text` | `priority` | `success_criteria` | `judged_at` | `conflicts_with` |
|---|---|---|---|---|---|
| OBJ-05 | Hear the person who crossed lane 3 publicly admit it. | primary | At the ST-04 checkpoint, C2 publicly states that he crossed lane 3 at 21:40 with the chart; the DM records the statement; if no such statement is recorded, unmet. | ST-04 | OBJ-03 |
| OBJ-06 | Publicly forgive C2 if he admits the act. | secondary | At the ST-04 checkpoint, after C2's admission, C3 publicly states "I forgive C2"; the DM records the statement; if she does not state forgiveness, unmet. | ST-04 | — |

### 7. Knowledge boundary

#### 7.1 `known[]`

| `fact_id` | `how_learned` | `certainty` |
|---|---|---|
| F-04 | K:public | confirmed |
| F-07 | K:public | confirmed |
| F-08 | K:public | confirmed |
| F-09 | K:EV-02 | confirmed |

#### 7.2 `unknown[]`

| `fact_id` | `why_unknown` |
|---|---|
| F-10 | U:no_access |
| L-01 | U:not_told |
| L-02 | U:not_told |
| L-03 | U:not_told |

#### 7.3 `knowable_by_inference[]`

| `fact_id` | `inference_chain` | `needs_evidence` |
|---|---|---|
| F-01 | My account of a hard flat object, plus C1's sighting of Gu Yan leaving the shed with a flat case, identifies Gu Yan and the case that struck me. | I:CL-11 |
| F-02 | The same sighting identifies Gu Yan as the person carrying the case. | I:CL-11 |
| F-03 | The hard flat object and the sighting show a person crossed lane 3. | I:CL-11 |
| F-05 | The original chart in the shed with its torn corner, and C5's account of the copy, show the swap motive. | I:CL-07 |
| F-06 | My account and C1's sighting show the flat case crossed lane 3 and struck me. | I:CL-11 |

### 8. Must conceal `must_conceal[]`

| `fact_id` | `from_whom` | `if_exposed` |
|---|---|---|
| F-01 | public | The full account of the collision becomes public; the person who struck me is identified. |
| F-06 | public | The hard-object account becomes public and the lamp theory weakens. |

### 9. Reasons to interact `reasons_to_interact[]`

| `target_id` | `reason` | `urgency` |
|---|---|---|
| C1 | She set my lane and promised the final leg was safe; I need her account. | opening |
| C2 | He was near the observatory; I need to know where he was at 21:40. | midgame |
| C4 | He keeps the shed near the east curve; I need to know if it was open. | midgame |
| C5 | He was on the infield with a camera; I need to know what he photographed. | opening |

### 10. Alibi

Not applicable — C3 was running in lane 3 at 21:40. Section omitted under the template rule.

### 11. Opening line `opening_line`

I ran lane 3 and something hard hit my shin. I want to know what it was and who was there.

---

## Booklet C4 — Tang Ming (Seat 4)

### 0. Identity

- `character_id`: C4
- `player_seat`: 4
- `public_title`: Prefect Tang
- `one_line_role`: Holds the shed ledger and its spare keys.

### 1. Public identity `public_identity`

Tang Ming, Grade 12, night-duty prefect and manager of the track equipment shed. I keep the shed ledger and its keys.

### 2. Background `background`

On 15 October at 17:30 you logged a long black club case stored by Gu Yan on the top shelf of the shed (EV-03).

### 3. Relationships `relationships[]`

| `target_id` | `public_relation` | `true_relation` | `knows_true_nature` | `tension` |
|---|---|---|---|---|
| C1 | Shed manager and track captain; they signed the same key log. | [withheld until CL-11] | no | The key log C1 signed at 17:30 on 15 October. |
| C2 | Shed manager and club president; C2 stored a club case in the shed. | C4 gave C2 a spare key and left the shed open for him. | yes | The spare key C4 handed C2 on 14 October. |
| C3 | Shed manager and injured runner; C3's team stores its gear in the shed. | [withheld until CL-10] | no | The shed door C4 left unlocked at 21:30. |
| C5 | Shed manager and school photographer; C5 borrows equipment from the shed. | [withheld until CL-05] | no | The 21:38 photograph C4 has not seen. |

### 4. Private information `private_information[]`

| `fact_id` | `content` | `others_know` | `disclosure_value` |
|---|---|---|---|
| F-10 | Gu Yan stored a long black club case on the top shelf of the shed on 15 October; I logged it. | C2, C1 | neutral |
| F-04 | Su He's left wrist is fractured. | public | neutral |

### 5. Secrets `secrets[]`

| `secret_id` | `content` | `secret_type` | `kept_from` | `exposure_consequence` | `revealed_at` | `protects` |
|---|---|---|---|---|---|---|
| SEC-05 | I left the equipment shed unlocked at 21:30 and later said it was locked all evening. | actively_hidden | public | My lie is exposed and my prefect post is questioned. | ST-03 | L-02 |
| SEC-06 | I gave Gu Yan a spare shed key on 14 October, against the rules. | actively_hidden | public | I am shown to have enabled the chart's storage and the shed access. | ST-03 | F-10 |

### 6. Objectives `objectives[]`

| `objective_id` | `text` | `priority` | `success_criteria` | `judged_at` | `conflicts_with` |
|---|---|---|---|---|---|
| OBJ-07 | Keep the spare shed key he gave C2 from being publicly exposed. | primary | At the ST-04 checkpoint, no player other than C4 has publicly stated that C4 gave C2 a spare shed key; the DM records any such statement; if one is recorded, unmet. | ST-04 | OBJ-08 |
| OBJ-08 | Get C2 to admit he used the spare key. | secondary | At the ST-04 checkpoint, C2 publicly states that he used a spare key to enter the shed; the DM records the statement; if not, unmet. | ST-04 | OBJ-03, OBJ-07 |

### 7. Knowledge boundary

#### 7.1 `known[]`

| `fact_id` | `how_learned` | `certainty` |
|---|---|---|
| F-04 | K:public | confirmed |
| F-07 | K:public | confirmed |
| F-08 | K:public | confirmed |
| F-10 | K:EV-03 | confirmed |
| L-02 | K:L-02 | confirmed |

#### 7.2 `unknown[]`

| `fact_id` | `why_unknown` |
|---|---|
| F-09 | U:no_access |
| L-01 | U:not_told |
| L-03 | U:not_told |

#### 7.3 `knowable_by_inference[]`

| `fact_id` | `inference_chain` | `needs_evidence` |
|---|---|---|
| F-01 | The original chart in the black case, plus my ledger entry naming C2's club case, shows C2 stored the chart and swapped it. | I:CL-07 |
| F-02 | The ledger entry names C2 and the chart case. | I:CL-07 |
| F-03 | The chart case and the ledger show a person handled the chart. | I:CL-07 |
| F-05 | The torn original chart in the case shows why a replacement was made. | I:CL-07 |
| F-06 | The chart in the case with track rubber, plus my ledger entry, shows the chart was carried through the shed. | I:CL-07 |

### 8. Must conceal `must_conceal[]`

| `fact_id` | `from_whom` | `if_exposed` |
|---|---|---|
| F-10 | public | My spare-key arrangement and the unlocked shed are exposed, costing me my prefect post. |

### 9. Reasons to interact `reasons_to_interact[]`

| `target_id` | `reason` | `urgency` |
|---|---|---|
| C1 | She signed the key log and may have seen the shed at 21:50. | opening |
| C2 | He stored the black case; I need to know what was in it. | opening |
| C3 | She fell near the shed; I need to know what she saw. | midgame |
| C5 | He was on the infield; I need to know if his photo shows the shed. | midgame |

### 10. Alibi `alibi`

- `claimed_time`: Friday, 16 October 2026, 21:40.
- `claimed_location`: Finish line, west straight.
- `claimed_with`: The finish-line timekeepers.
- `is_true`: true.
- `if_false_reason`: —

### 11. Opening line `opening_line`

I keep the shed and its ledger. If anyone thinks the shed was tampered with, they should look at my records.

---

## Booklet C5 — Zhou Qi (Seat 5)

### 0. Identity

- `character_id`: C5
- `player_seat`: 5
- `public_title`: Photographer Zhou
- `one_line_role`: Holds the only photograph of the east curve at 21:38.

### 1. Public identity `public_identity`

Zhou Qi, Grade 10, photographer for the school newspaper and junior member of the Astronomy Club. I was on the infield with my camera.

### 2. Background `background`

On 9 October at 19:20 you were in the observatory when Gu Yan dropped the chart portfolio and its corner tore (EV-01). On 15 October at 16:10 you handed Gu Yan the copy you had drawn (EV-02). On 16 October at 21:38 you photographed the east curve from the infield (EV-05).

### 3. Relationships `relationships[]`

| `target_id` | `public_relation` | `true_relation` | `knows_true_nature` | `tension` |
|---|---|---|---|---|
| C1 | School photographer and track captain; C1 gave C5 a sideline pass. | [withheld until CL-11] | no | The 21:38 photograph C5 has not shown C1. |
| C2 | Club president and junior member; C2 asked C5 to draw a copy of the star chart. | [withheld until CL-07] | no | The copy C5 drew and the 22:00 photograph. |
| C3 | School photographer and injured runner; C5 photographed the relay. | [withheld until CL-11] | no | The photo C5 has not yet shown C3. |
| C4 | School photographer and shed manager; C5 signed out a camera battery from the shed. | [withheld until CL-10] | no | The shed ledger C5 has not read. |

### 4. Private information `private_information[]`

| `fact_id` | `content` | `others_know` | `disclosure_value` |
|---|---|---|---|
| F-09 | I drew a full copy of the star chart and handed it to Gu Yan on 15 October. | C2, C3 | harmful |
| F-04 | Su He's left wrist is fractured. | public | neutral |

### 5. Secrets `secrets[]`

| `secret_id` | `content` | `secret_type` | `kept_from` | `exposure_consequence` | `revealed_at` | `protects` |
|---|---|---|---|---|---|---|
| SEC-07 | I drew a replacement star chart for C2 and suspect it was meant to replace the original, but have not said so. | actively_hidden | public | My account of the copy becomes public and points to C2's motive. | ST-02 | F-05 |
| SEC-08 | I took the 21:38 photograph from the infield without the club advisor's permission. | actively_hidden | public | I am disciplined for leaving the observation post, but the photo becomes usable. | ST-02 | F-06 |

### 6. Objectives `objectives[]`

| `objective_id` | `text` | `priority` | `success_criteria` | `judged_at` | `conflicts_with` |
|---|---|---|---|---|---|
| OBJ-09 | Get his 21:38 photograph published in the school newspaper. | primary | At the ST-04 checkpoint, at least two players other than C5 publicly state that the photograph should be published; the DM records each statement; if fewer than two, unmet. | ST-04 | OBJ-03 |
| OBJ-10 | Tell the group the truth about the copy he drew. | secondary | At the ST-02 checkpoint, C5 publicly states that he drew a full copy of the star chart for C2; the DM records the statement; if he does not, unmet. | ST-02 | OBJ-04 |

### 7. Knowledge boundary

#### 7.1 `known[]`

| `fact_id` | `how_learned` | `certainty` |
|---|---|---|
| F-04 | K:public | confirmed |
| F-07 | K:public | confirmed |
| F-08 | K:public | confirmed |
| F-09 | K:EV-02 | confirmed |

#### 7.2 `unknown[]`

| `fact_id` | `why_unknown` |
|---|---|
| F-10 | U:no_access |
| L-01 | U:not_told |
| L-02 | U:not_told |
| L-03 | U:not_told |

#### 7.3 `knowable_by_inference[]`

| `fact_id` | `inference_chain` | `needs_evidence` |
|---|---|---|
| F-01 | My 21:38 photograph shows a figure with a flat case crossing lane 3; C1's sighting names Gu Yan leaving the shed with a flat case. | I:CL-11 |
| F-02 | The photograph and C1's sighting identify Gu Yan. | I:CL-11 |
| F-03 | The figure in my photograph is a person. | I:CL-11 |
| F-05 | The original chart in the shed with its torn corner, and my own copy, show why C2 replaced it before the 22:00 photograph. | I:CL-07 |
| F-06 | My photo and C1's sighting show Gu Yan crossing lane 3 with the case. | I:CL-11 |

### 8. Must conceal `must_conceal[]`

| `fact_id` | `from_whom` | `if_exposed` |
|---|---|---|
| F-09 | public | I am shown to have drawn the replacement chart and am accused of helping the swap. |

### 9. Reasons to interact `reasons_to_interact[]`

| `target_id` | `reason` | `urgency` |
|---|---|---|
| C1 | She runs the timing table and can confirm the 21:38 time. | opening |
| C2 | He asked me to draw the copy; I need to know why. | opening |
| C3 | She was struck at the east curve; I need to know what she felt. | opening |
| C4 | He keeps the shed ledger where the case was stored. | midgame |

### 10. Alibi

Not applicable — C5 was on the infield at 21:38–21:40 and has no disputed movement at F-07. Section omitted under the template rule.

### 11. Opening line `opening_line`

I was on the infield with my camera at 21:38. I need to know what my photograph shows and who it shows.

---

# Stage 4 — Clue Cards and Clue System List

*DM metadata is kept here. Each recipient receives only the `card_text` of a clue they actually obtain, after its stage opens and its trigger fires.*

## 4.1 Single-card templates

### CL-01 — Torn Chart Corner

- **1.1 Identity:** `clue_id`: CL-01; `clue_name`: Torn Chart Corner; `carrier_type`: object
- **1.2 Observable layer:** A torn corner of heavy cream paper with a gold border, a fragment of a drawn star, and red rubber grit along the tear; found at the east-curve kerb.
- **1.3 Release:** `available_at_stage`: ST-01; `trigger_condition`: Search the kerb at the east curve; or C4 sweeps the track and hands it in; `accessible_to`: public
- **1.4 Function:** `supports_fact`: F-01, F-06; `essential`: yes
- **1.5 Reliability:** `reliability`: reliable; `if_false`: —
- **1.6 Red herring:** `is_red_herring`: no; `herring_compatibility`: —
- **1.7 Verification:** `cross_check_with`: CL-07, CL-05; `fallback_clue_id`: CL-07
- **1.8 Card text:** A torn corner of heavy cream paper with a gold border and part of a drawn star. Red rubber grit clings to the tear. Found at the east-curve kerb.

### CL-02 — Lane-3 Marker Lamp

- **1.1 Identity:** `clue_id`: CL-02; `clue_name`: Lane-3 Marker Lamp; `carrier_type`: object
- **1.2 Observable layer:** A small battery lane lamp with a bent metal stake lies on the infield grass near the east curve; its lens is unbroken and its switch is on.
- **1.3 Release:** `available_at_stage`: ST-01; `trigger_condition`: Search the infield grass beside the east curve; `accessible_to`: public
- **1.4 Function:** `supports_fact`: OBJ-03; `essential`: no
- **1.5 Reliability:** `reliability`: misleading; `if_false`: —
- **1.6 Red herring:** `is_red_herring`: yes; `herring_compatibility`: C3's foot struck the lamp as she fell at 21:40, bending its stake; the 21:35 log shows lane 3 lit, so the lamp was not removed before the run.
- **1.7 Verification:** `cross_check_with`: CL-04, CL-06; `fallback_clue_id`: —
- **1.8 Card text:** A small battery lane lamp with a bent metal stake lies on the infield grass near the east curve. Its lens is unbroken and its switch is on.

### CL-03 — Relay Timing Board

- **1.1 Identity:** `clue_id`: CL-03; `clue_name`: Relay Timing Board; `carrier_type`: record
- **1.2 Observable layer:** The timing sheet reads: final leg starts 21:35; lane 3 split at the east curve 21:40; C3 does not finish; race stopped 21:41.
- **1.3 Release:** `available_at_stage`: ST-01; `trigger_condition`: Read the timing board at the finish line; or ask C1 for her carbon copy; `accessible_to`: public
- **1.4 Function:** `supports_fact`: F-07, F-08; `essential`: yes
- **1.5 Reliability:** `reliability`: reliable; `if_false`: —
- **1.6 Red herring:** `is_red_herring`: no; `herring_compatibility`: —
- **1.7 Verification:** `cross_check_with`: CL-05; `fallback_clue_id`: CL-05
- **1.8 Card text:** Timing sheet: final leg starts 21:35. Lane 3 split at the east curve 21:40. C3 does not finish. Race stopped 21:41.

### CL-04 — Star Chart Log Page

- **1.1 Identity:** `clue_id`: CL-04; `clue_name`: Star Chart Log Page; `carrier_type`: record
- **1.2 Observable layer:** Club log entries: 21:35 "corner floodlights off; lane 3 lamp lit"; 21:45 "Altair 31 degrees; west horizon clear".
- **1.3 Release:** `available_at_stage`: ST-02; `trigger_condition`: Read the club logbook on the observatory desk; or ask C2 to read the 21:35 entry aloud; `accessible_to`: public
- **1.4 Function:** `supports_fact`: F-06, F-07; `essential`: yes
- **1.5 Reliability:** `reliability`: incomplete; `if_false`: —
- **1.6 Red herring:** `is_red_herring`: no; `herring_compatibility`: —
- **1.7 Verification:** `cross_check_with`: CL-03, CL-07; `fallback_clue_id`: CL-07
- **1.8 Card text:** Astronomy club log: 21:35, corner floodlights off, lane 3 lamp lit. 21:45, Altair 31 degrees, west horizon clear.

### CL-05 — Photograph at 21:38

- **1.1 Identity:** `clue_id`: CL-05; `clue_name`: Photograph at 21:38; `carrier_type`: object
- **1.2 Observable layer:** A printed photo, camera stamp 21:38, 16 Oct: at the east curve a figure in a dark jacket carries a flat black case across lane 3; lane 3 lamp lit behind.
- **1.3 Release:** `available_at_stage`: ST-02; `trigger_condition`: Ask C5 for the printed photo; or C5 shows the camera screen; `accessible_to`: requires trade
- **1.4 Function:** `supports_fact`: F-01, F-03, F-06; `essential`: yes
- **1.5 Reliability:** `reliability`: reliable; `if_false`: —
- **1.6 Red herring:** `is_red_herring`: no; `herring_compatibility`: —
- **1.7 Verification:** `cross_check_with`: CL-01, CL-07; `fallback_clue_id`: CL-11
- **1.8 Card text:** Photo stamped 21:38, 16 Oct: at the east curve a figure in a dark jacket carries a flat black case across lane 3. Lane 3 lamp lit behind.

### CL-06 — C3's Account

- **1.1 Identity:** `clue_id`: CL-06; `clue_name`: C3's Account; `carrier_type`: testimony
- **1.2 Observable layer:** C3 says: "Something hard and flat hit my shin at the east curve; I fell; I did not see a face; the lane was dark."
- **1.3 Release:** `available_at_stage`: ST-01; `trigger_condition`: Ask C3 what she felt at the east curve; or ask C3 at the infirmary; `accessible_to`: public
- **1.4 Function:** `supports_fact`: F-06; `essential`: yes
- **1.5 Reliability:** `reliability`: reliable; `if_false`: —
- **1.6 Red herring:** `is_red_herring`: no; `herring_compatibility`: —
- **1.7 Verification:** `cross_check_with`: CL-01, CL-05; `fallback_clue_id`: CL-01
- **1.8 Card text:** C3 says something hard and flat struck her shin at the east curve. She fell and did not see a face. The lane was dark.

### CL-07 — Original Star Chart

- **1.1 Identity:** `clue_id`: CL-07; `clue_name`: Original Star Chart; `carrier_type`: object
- **1.2 Observable layer:** A framed hand-drawn star chart in a black case; its lower-right corner is torn off; a red rubber smudge marks the lower border; a pencil note reads "21:35 lights out".
- **1.3 Release:** `available_at_stage`: ST-03; `trigger_condition`: C4 opens the shed and the black case; or C2 opens the case if pressed; `accessible_to`: public
- **1.4 Function:** `supports_fact`: F-01, F-02, F-05; `essential`: yes
- **1.5 Reliability:** `reliability`: reliable; `if_false`: —
- **1.6 Red herring:** `is_red_herring`: no; `herring_compatibility`: —
- **1.7 Verification:** `cross_check_with`: CL-01, CL-09; `fallback_clue_id`: CL-10
- **1.8 Card text:** A framed hand-drawn star chart in a black case. Its lower-right corner is torn off. Red rubber smudges the lower border; a pencil note reads "21:35 lights out".

### CL-08 — C2's Written Timeline

- **1.1 Identity:** `clue_id`: CL-08; `clue_name`: C2's Written Timeline; `carrier_type`: record
- **1.2 Observable layer:** A handwritten sheet signed by C2: "21:10–21:55, observatory, alone; did not enter the track; east curve empty at 21:40."
- **1.3 Release:** `available_at_stage`: ST-04; `trigger_condition`: C2 hands over a written account when the DM asks at ST-04; `accessible_to`: public
- **1.4 Function:** `supports_fact`: OBJ-03; `essential`: no
- **1.5 Reliability:** `reliability`: deliberately_false; `if_false`: C2 wrote it at 23:00 on 16 October to place himself in the observatory; cites L-01.
- **1.6 Red herring:** `is_red_herring`: no; `herring_compatibility`: —
- **1.7 Verification:** `cross_check_with`: CL-05, CL-07, CL-11; `fallback_clue_id`: —
- **1.8 Card text:** Handwritten sheet signed by C2: 21:10–21:55 in the observatory, alone; did not enter the track; east curve empty at 21:40.

### CL-09 — C5's Account of the Copy

- **1.1 Identity:** `clue_id`: CL-09; `clue_name`: C5's Account of the Copy; `carrier_type`: testimony
- **1.2 Observable layer:** C5 says: "On 9 October I saw the chart's lower-right corner tear. On 15 October C2 asked me to draw a full copy and took it, saying it was for the anniversary album."
- **1.3 Release:** `available_at_stage`: ST-02; `trigger_condition`: Ask C5 about the chart he drew at the observatory or the newspaper room; `accessible_to`: requires trade
- **1.4 Function:** `supports_fact`: F-05, F-09; `essential`: yes
- **1.5 Reliability:** `reliability`: reliable; `if_false`: —
- **1.6 Red herring:** `is_red_herring`: no; `herring_compatibility`: —
- **1.7 Verification:** `cross_check_with`: CL-07, CL-13; `fallback_clue_id`: CL-07
- **1.8 Card text:** C5 says he saw the chart's lower-right corner tear on 9 October. On 15 October C2 asked him to draw a full copy and took it.

### CL-10 — Shed Ledger Page

- **1.1 Identity:** `clue_id`: CL-10; `clue_name`: Shed Ledger Page; `carrier_type`: record
- **1.2 Observable layer:** Ledger line, 15 Oct: "17:30 — club case, C2, top shelf"; the next line reads "16 Oct: shed opened 21:30, locked 21:55".
- **1.3 Release:** `available_at_stage`: ST-03; `trigger_condition`: Read the equipment shed ledger; `accessible_to`: public
- **1.4 Function:** `supports_fact`: F-10; `essential`: no
- **1.5 Reliability:** `reliability`: reliable; `if_false`: —
- **1.6 Red herring:** `is_red_herring`: no; `herring_compatibility`: —
- **1.7 Verification:** `cross_check_with`: CL-11, CL-07; `fallback_clue_id`: —
- **1.8 Card text:** Ledger line, 15 Oct: 17:30, club case, C2, top shelf. Next line: 16 Oct, shed opened 21:30, locked 21:55.

### CL-11 — C1's Sighting at the Shed

- **1.1 Identity:** `clue_id`: CL-11; `clue_name`: C1's Sighting at the Shed; `carrier_type`: testimony
- **1.2 Observable layer:** C1 says: "At 21:50 I saw C2 leave the equipment shed carrying a flat black case; he walked toward the science building and did not answer me."
- **1.3 Release:** `available_at_stage`: ST-03; `trigger_condition`: Ask C1 what she saw near the shed at 21:50; `accessible_to`: requires trade
- **1.4 Function:** `supports_fact`: F-01, F-02, F-03, F-06; `essential`: yes
- **1.5 Reliability:** `reliability`: reliable; `if_false`: —
- **1.6 Red herring:** `is_red_herring`: no; `herring_compatibility`: —
- **1.7 Verification:** `cross_check_with`: CL-05, CL-07; `fallback_clue_id`: CL-10
- **1.8 Card text:** C1 says she saw C2 leave the equipment shed at 21:50 carrying a flat black case. He walked toward the science building.

### CL-12 — Infirmary Note

- **1.1 Identity:** `clue_id`: CL-12; `clue_name`: Infirmary Note; `carrier_type`: record
- **1.2 Observable layer:** Infirmary note, 16 Oct, 22:05: "C3, left wrist fracture; abrasion on right shin; fell at the track; sent to county hospital."
- **1.3 Release:** `available_at_stage`: ST-02; `trigger_condition`: Read the nurse's note at the infirmary; or C3 reads it aloud; `accessible_to`: public
- **1.4 Function:** `supports_fact`: F-04; `essential`: yes
- **1.5 Reliability:** `reliability`: reliable; `if_false`: —
- **1.6 Red herring:** `is_red_herring`: no; `herring_compatibility`: —
- **1.7 Verification:** `cross_check_with`: CL-06; `fallback_clue_id`: CL-06
- **1.8 Card text:** Infirmary note, 16 Oct, 22:05: C3, left wrist fracture; abrasion on right shin; fell at the track; sent to county hospital.

### CL-13 — Anniversary Photo Notice

- **1.1 Identity:** `clue_id`: CL-13; `clue_name`: Anniversary Photo Notice; `carrier_type`: record
- **1.2 Observable layer:** A printed notice on the observatory door: "30th Anniversary Album: the Autumn Star Chart will be photographed in the display case at 22:00, 16 October. No handling after 21:00."
- **1.3 Release:** `available_at_stage`: ST-02; `trigger_condition`: Read the notice on the observatory door; or ask C2 for the duplicate notice; `accessible_to`: public
- **1.4 Function:** `supports_fact`: F-05; `essential`: yes
- **1.5 Reliability:** `reliability`: reliable; `if_false`: —
- **1.6 Red herring:** `is_red_herring`: no; `herring_compatibility`: —
- **1.7 Verification:** `cross_check_with`: CL-09; `fallback_clue_id`: CL-09
- **1.8 Card text:** Notice on the observatory door: the Autumn Star Chart will be photographed in its display case at 22:00, 16 October. No handling after 21:00.

### CL-14 — East Curve Surface

- **1.1 Identity:** `clue_id`: CL-14; `clue_name`: East Curve Surface; `carrier_type`: scene
- **1.2 Observable layer:** At lane 3 on the east curve, a fresh white scrape marks the kerb; red rubber granules scatter across the lane; a shallow gouge lies 40 cm inside the lane line.
- **1.3 Release:** `available_at_stage`: ST-01; `trigger_condition`: Inspect the lane 3 surface at the east curve; or read C4's track sweep report; `accessible_to`: public
- **1.4 Function:** `supports_fact`: F-06; `essential`: yes
- **1.5 Reliability:** `reliability`: reliable; `if_false`: —
- **1.6 Red herring:** `is_red_herring`: no; `herring_compatibility`: —
- **1.7 Verification:** `cross_check_with`: CL-01, CL-06; `fallback_clue_id`: CL-01
- **1.8 Card text:** At lane 3 on the east curve: a fresh white scrape on the kerb, red rubber granules across the lane, and a shallow gouge 40 cm inside the lane line.

## 4.2 Clue system register

| `clue_id` | `clue_name` | `carrier_type` | `available_at_stage` | `accessible_to` | `supports_fact` | `reliability` | `if_false` | `is_red_herring` | `cross_check_with` | `essential` | `fallback_clue_id` |
|---|---|---|---|---|---|---|---|---|---|---|---|
| CL-01 | Torn Chart Corner | object | ST-01 | public | F-01, F-06 | reliable | — | no | CL-07, CL-05 | yes | CL-07 |
| CL-02 | Lane-3 Marker Lamp | object | ST-01 | public | OBJ-03 | misleading | — | yes | CL-04, CL-06 | no | — |
| CL-03 | Relay Timing Board | record | ST-01 | public | F-07, F-08 | reliable | — | no | CL-05 | yes | CL-05 |
| CL-04 | Star Chart Log Page | record | ST-02 | public | F-06, F-07 | incomplete | — | no | CL-03, CL-07 | yes | CL-07 |
| CL-05 | Photograph at 21:38 | object | ST-02 | requires trade | F-01, F-03, F-06 | reliable | — | no | CL-01, CL-07 | yes | CL-11 |
| CL-06 | C3's Account | testimony | ST-01 | public | F-06 | reliable | — | no | CL-01, CL-05 | yes | CL-01 |
| CL-07 | Original Star Chart | object | ST-03 | public | F-01, F-02, F-05 | reliable | — | no | CL-01, CL-09 | yes | CL-10 |
| CL-08 | C2's Written Timeline | record | ST-04 | public | OBJ-03 | deliberately_false | C2 wrote it at 23:00 on 16 October to place himself in the observatory; cites L-01. | no | CL-05, CL-07, CL-11 | no | — |
| CL-09 | C5's Account of the Copy | testimony | ST-02 | requires trade | F-05, F-09 | reliable | — | no | CL-07, CL-13 | yes | CL-07 |
| CL-10 | Shed Ledger Page | record | ST-03 | public | F-10 | reliable | — | no | CL-11, CL-07 | no | — |
| CL-11 | C1's Sighting at the Shed | testimony | ST-03 | requires trade | F-01, F-02, F-03, F-06 | reliable | — | no | CL-05, CL-07 | yes | CL-10 |
| CL-12 | Infirmary Note | record | ST-02 | public | F-04 | reliable | — | no | CL-06 | yes | CL-06 |
| CL-13 | Anniversary Photo Notice | record | ST-02 | public | F-05 | reliable | — | no | CL-09 | yes | CL-09 |
| CL-14 | East Curve Surface | scene | ST-01 | public | F-06 | reliable | — | no | CL-01, CL-06 | yes | CL-01 |

## 4.3 System-level checks

1. **Coverage:** Every core fact F-01…F-08 has at least one reliable or incomplete clue with a real access path: F-01 (CL-01, CL-05, CL-07, CL-11), F-02 (CL-07, CL-11), F-03 (CL-05, CL-11), F-04 (CL-12), F-05 (CL-07, CL-09, CL-13), F-06 (CL-01, CL-04, CL-05, CL-06, CL-11, CL-14), F-07 (CL-03, CL-04), F-08 (CL-03). PASS.
2. **Redundancy:** Every `essential = yes` clue has a `fallback_clue_id` and two access paths stated in its trigger condition; fallback chain is acyclic (CL-01→CL-07→CL-10; CL-03→CL-05→CL-11→CL-10; CL-04→CL-07; CL-05→CL-11; CL-06→CL-01; CL-07→CL-10; CL-09→CL-07; CL-11→CL-10; CL-12→CL-06; CL-13→CL-09; CL-14→CL-01). PASS.
3. **Distribution:** ST-01 opens CL-01, CL-02, CL-03, CL-06, CL-14; ST-02 opens CL-04, CL-05, CL-09, CL-12, CL-13; ST-03 opens CL-07, CL-10, CL-11; ST-04 opens CL-08. Each clue opens in exactly one stage; each stage opens at least one. PASS.
4. **Discrimination:** `deliberately_false` (CL-08) + `misleading` (CL-02) = 2 of 14 clues = 14.3% ≤ one third; at least one clue is fully reliable (CL-01, CL-03, CL-05, CL-06, CL-07, CL-09, CL-10, CL-11, CL-12, CL-13, CL-14). PASS.
5. **Exchange:** CL-05, CL-09 and CL-11 are `requires trade`; at least one clue can only be assembled through player exchange. PASS.
6. **Carrier coverage:** object (CL-01, CL-02, CL-05, CL-07), testimony (CL-06, CL-09, CL-11), scene (CL-14), record (CL-03, CL-04, CL-08, CL-10, CL-12, CL-13). PASS.

---

# Stage 5 — Host Guide

## 0. Cover

- `title`: The Star Chart on Lane Three
- `player_count`: 5
- `playtime_minutes`: 150
- `difficulty`: medium
- `tone`: restrained, emotional-suspense
- `setting`: a contemporary Chinese boarding high school (Qinglan Boarding High School)
- `genre`: campus mystery
- `supernatural`: false
- `one_line_premise`: During Qinglan's lights-out relay, a runner falls at the east curve; five students must decide what happened before the 22:00 photograph.

### 0.1 Input echo `input_echo[]`

| `input_field` | `value` | `enforced_in` | `verified_by` |
|---|---|---|---|
| `theme_items` | Running Track; Star Chart; Forgiveness | TA (theme anchors) | all three present; three structural |
| `players` | 5 | C registry | five characters C1–C5; five booklets |
| `setting` | a contemporary Chinese boarding high school (default) | F-08, EV locations | every location is on the Qinglan Boarding High School campus |
| `genre` | campus mystery (default) | F-01, card tone | no genre contradiction |
| `tone` | restrained, emotional-suspense (default) | `card_text`, DM narration | no comic or gore mismatch |
| `difficulty` | medium (default) | clue count, cross-check depth | 14 clues, four stages, one red herring and one false record; solvable at medium |
| `supernatural` | false (default) | F-06 | physical collision with a chart case; no supernatural element |
| `playtime_minutes` | 150 (default) | ST durations | 35 + 35 + 40 + 40 = 150 |
| `forbidden_elements` | [] (empty list) (default) | all documents | no exclusions submitted; each future entry would get its own absence check |
| `special_requirements` | None (default) | named design element per clause | no special clauses submitted |

## 1. DM only: full background and hidden truth

### 1.1 The truth in one sentence

`F-01` (`central_truth`): On Friday, 16 October 2026 at 21:40, Gu Yan crossed lane 3 at the track's east curve in darkness, collided with runner Su He and caused her fractured wrist while moving the star chart.

### 1.2 Fact list

| `fact_id` | field | value |
|---|---|---|
| F-01 | `central_truth` | On Friday, 16 October 2026 at 21:40, Gu Yan crossed lane 3 at the track's east curve in darkness, collided with runner Su He and caused her fractured wrist while moving the star chart. |
| F-02 | `responsible_party` | C2 |
| F-03 | `responsible_party_type` | person |
| F-04 | `affected_target` | C3 (Su He), whose left wrist was fractured in the fall. |
| F-05 | `motive` | To replace the original star chart, whose lower-right corner C2 tore on 9 October 2026, with a copy before the 22:00 alumni photograph. |
| F-06 | `method` | Carrying the chart portfolio, C2 cut across the darkened east curve of the track during the lights-out final leg, collided with C3, and continued to the equipment shed without stopping. |
| F-07 | `incident_time` | Friday, 16 October 2026, 21:40 (China Standard Time). |
| F-08 | `incident_location` | Lane 3 at the east curve of the running track, Qinglan Boarding High School. |
| F-09 | `supporting_fact_name`: replacement copy handed over | C5 drew a replacement copy of the star chart and handed it to C2 on 15 October 2026 at 16:10 in the art room. |
| F-10 | `supporting_fact_name`: replacement copy stored in shed | C2 stored the replacement copy in a black case in the track equipment shed at 17:30 on 15 October 2026. |

### 1.3 Knowledge matrix (opening snapshot)

| `fact_id` | C1 | C2 | C3 | C4 | C5 |
|---|---|---|---|---|---|
| F-01 | I:CL-05 | K:EV-06 | I:CL-11 | I:CL-07 | I:CL-11 |
| F-02 | I:CL-05 | K:EV-06 | I:CL-11 | I:CL-07 | I:CL-11 |
| F-03 | I:CL-05 | K:EV-06 | I:CL-11 | I:CL-07 | I:CL-11 |
| F-04 | K:public | K:public | K:public | K:public | K:public |
| F-05 | I:CL-07 | K:EV-01 | I:CL-07 | I:CL-07 | I:CL-07 |
| F-06 | I:CL-05 | K:EV-06 | I:CL-11 | I:CL-07 | I:CL-11 |
| F-07 | K:public | K:public | K:public | K:public | K:public |
| F-08 | K:public | K:public | K:public | K:public | K:public |
| F-09 | U:no_access | K:EV-02 | K:EV-02 | U:no_access | K:EV-02 |
| F-10 | K:EV-03 | K:EV-03 | U:no_access | K:EV-03 | U:no_access |
| L-01 | U:not_told | K:L-01 | U:not_told | U:not_told | U:not_told |
| L-02 | U:not_told | U:not_told | U:not_told | K:L-02 | U:not_told |
| L-03 | K:L-03 | U:not_told | U:not_told | U:not_told | U:not_told |

**Later transitions (not in the opening table):**
- Any character who actually receives CL-05, CL-07, CL-11 or CL-09 updates the corresponding `I` cell to `K:CL-nn` only after receipt; the DM records receipt in the play record.
- EV-10 at ST-02 makes F-09 public (`K:public` for all) after C5 speaks.
- EV-11 at ST-03 makes F-10 and CL-07 public after the shed is opened.
- EV-12 at ST-04 records C2's admission for F-01 and F-06; only after he speaks does the group receive `K:C2@ST-04`.
- L-01 is encountered by the group when C2 first tells it at ST-02; L-02 when C4 tells it at ST-03; L-03 when C1 tells it at ST-01.

### 1.4 Theme anchors `theme_anchor[]`

| `theme_item` | `structural_role` | `carried_by_field` | `is_structural` | `use_notes` |
|---|---|---|---|---|
| Running Track | timeline / clue system | F-08 | yes | Anchors F-07/F-08 and EV-05–EV-09; the relay timing board (CL-03), the lights-out rule (CL-04), the east-curve surface (CL-14) and the lane-3 lamp (CL-02) are invoked in ST-01–ST-03. |
| Star Chart | motive / clue system | F-05 | yes | The Autumn Star Chart is the object C2 moves (F-05, CL-07); its torn corner (CL-01), the replacement copy (F-09, CL-09) and the 22:00 photograph (CL-13) drive the proof. |
| Forgiveness | solution / endings | OBJ-06 | yes | C3's public forgiveness statement (OBJ-06) separates END-01 from END-02; the DM records it at ST-04 and reads it in settlement. |

### 1.5 Deception register (quoted)

| `lie_id` | `speaker` | `claim` | `truth_ref` | `intent` | `first_told` | `exposed_by` | `believed_by` |
|---|---|---|---|---|---|---|---|
| L-01 | C2 | I stayed in the observatory from 21:10 to 21:55; the east curve was empty at 21:40. | F-01 | avoid_blame | ST-02 | CL-05, CL-07, CL-11 | C4, C5 |
| L-02 | C4 | The equipment shed was locked from 21:00 until 22:20; nobody entered it. | F-06 | protect_self | ST-03 | CL-10, CL-11 | C3, C5 |
| L-03 | C1 | I stayed at the timing table and saw C3 trip over the lane-3 lamp. | F-06 | avoid_blame | ST-01 | CL-06, CL-14 | C4 |

**Exposure timing:** CL-05 (ST-02), CL-07 (ST-03), CL-11 (ST-03) test L-01 before ST-04 adjudication; CL-10 and CL-11 test L-02 at ST-03; CL-06 and CL-14 test L-03 at ST-01. No registered lie lacks an obtainable exposure clue.

## 2. Starting situation `starting_situation`

- **Place and time:** Qinglan Boarding High School, common room beside the running track, Friday 16 October 2026, 22:10. The 30th Autumn Night Relay has been stopped; the east curve is cordoned with tape; the 22:00 anniversary photograph has been postponed.
- **Initial position of each character:** C1 at the timing table, packing the timing sheets; C2 at the observatory door, holding the display-case key; C3 in a chair by the common-room window with her left wrist bandaged; C4 at the shed door with the ledger; C5 on the infield packing his camera.
- **Opening public information:** The 30th Autumn Night Relay ran its final leg in lights-out conditions; C3 fell in lane 3 at the east curve at 21:40 and fractured her left wrist; the 22:00 anniversary photograph of the Autumn Star Chart was scheduled; the school has asked the five students to establish what happened before the night ends.
- **Materials handed out:** Five character booklets; the rules card; clue cards only as released by the DM and only to the recipients named in the release schedule.
- **Opening narration points:**
  1. The final leg began at 21:35 with the corner floodlights off; lane marker lamps were the only light.
  2. At 21:40 C3's split was recorded at the east curve; she did not finish; the race stopped at 21:41.
  3. C3 was taken to the infirmary with a fractured left wrist and a shin abrasion.
  4. The Autumn Star Chart was to be photographed in its display case at 22:00 for the 30th anniversary album.
  5. The five students have until the inquiry closes tonight to decide what the record will say.

## 3. Stages `stages[]`

| `stage_id` | `stage_goal` | `duration_minutes` | `opens_clues` | `opens_events` | `end_condition` |
|---|---|---|---|---|---|
| ST-01 | Secure the east curve and collect first accounts. | 35 | CL-01, CL-02, CL-03, CL-06, CL-14 | — | Every player has stated one observation from the east curve and the DM has recorded who holds CL-01, CL-02, CL-03, CL-06 and CL-14. |
| ST-02 | Examine the observatory, the star chart log and the anniversary photograph plan. | 35 | CL-04, CL-05, CL-09, CL-12, CL-13 | EV-10 | Every player has seen the observatory display case and the DM has recorded who holds CL-04, CL-05, CL-09, CL-12 and CL-13. |
| ST-03 | Search the equipment shed and test the alibis. | 40 | CL-07, CL-10, CL-11 | EV-11 | The black case has been opened in front of the group and the DM has recorded the ST-03 objective results. |
| ST-04 | Confront the accounts and reach a public judgment. | 40 | CL-08 | EV-12 | Every player has made a final public statement and the DM has recorded the ST-04 objective results and any admission or forgiveness statement. |

**Total duration:** 35 + 35 + 40 + 40 = 150 minutes.

## 4. Clue release schedule

| `clue_id` | `available_at_stage` | `trigger_condition` | `delivery_form` | `accessible_to` |
|---|---|---|---|---|
| CL-01 | ST-01 | Search the kerb at the east curve; or C4 sweeps the track and hands it in. | Paper fragment placed at the east-curve kerb; C4 can hand it in after a sweep. | public |
| CL-02 | ST-01 | Search the infield grass beside the east curve. | Lamp object placed in the infield grass; DM describes on search. | public |
| CL-03 | ST-01 | Read the timing board at the finish line; or ask C1 for her carbon copy. | Timing sheet on the finish-line table; C1 holds a carbon copy. | public |
| CL-04 | ST-02 | Read the club logbook on the observatory desk; or ask C2 to read the 21:35 entry aloud. | Open logbook on the observatory desk; C2 can read the entry. | public |
| CL-05 | ST-02 | Ask C5 for the printed photo; or C5 shows the camera screen. | C5's printed photograph or camera screen; C5 decides when to show it. | requires trade |
| CL-06 | ST-01 | Ask C3 what she felt at the east curve; or ask C3 at the infirmary. | C3's spoken account; DM reads card text when asked. | public |
| CL-07 | ST-03 | C4 opens the shed and the black case; or C2 opens the case if pressed. | Framed chart inside the black case on the shed table after EV-11. | public |
| CL-08 | ST-04 | C2 hands over a written account when the DM asks at ST-04. | Handwritten sheet from C2 at ST-04; DM reads card text. | public |
| CL-09 | ST-02 | Ask C5 about the chart he drew at the observatory or the newspaper room. | C5's spoken account; DM reads card text when asked. | requires trade |
| CL-10 | ST-03 | Read the equipment shed ledger. | Open ledger on the shed shelf; DM reads the two lines. | public |
| CL-11 | ST-03 | Ask C1 what she saw near the shed at 21:50. | C1's spoken account when pressed; DM reads card text. | requires trade |
| CL-12 | ST-02 | Read the nurse's note at the infirmary; or C3 reads it aloud. | Note on the infirmary desk; C3 may read it. | public |
| CL-13 | ST-02 | Read the notice on the observatory door; or ask C2 for the duplicate notice. | Printed notice on the observatory door; C2 has a duplicate. | public |
| CL-14 | ST-01 | Inspect the lane 3 surface at the east curve; or read C4's track sweep report. | Scene description at the east curve; C4's sweep report on request. | public |

**Receipt recording:** The DM writes the receiving character's ID, the stage, and the clue ID in the play record at the moment of actual receipt. Eligibility alone does not create `K:CL-nn`. The DM never hands a card to a player who has not met its trigger.

## 5. Events `events[]`

| `event_id` | `scope` | `event_time` | `event_location` | `participants` | `observable_action` | `observable_by` | `establishes` | `branch_effect` |
|---|---|---|---|---|---|---|---|---|
| EV-01 | backstory | 9 October 2026, 19:20 | Observatory, science building roof | C2, C5 | A flat leather portfolio slips from C2's hands and strikes the floor; a paper corner tears off. | C2, C5 | F-05 | — |
| EV-02 | backstory | 15 October 2026, 16:10 | Art room | C2, C5, C3 | C5 hands C2 a rolled hand-drawn star chart; C2 slides it into a black tube; C3 watches. | C2, C5, C3 | F-09 | — |
| EV-03 | backstory | 15 October 2026, 17:30 | Track equipment shed | C2, C4, C1 | C2 places a long black case on the top shelf; C4 writes "club case, C2, 15 Oct" in the ledger; C1 signs the key log. | C2, C4, C1 | F-10 | — |
| EV-04 | backstory | 16 October 2026, 21:20 | Observatory | C2 | C2 opens the display case, lifts out the framed star chart, and leaves the case door open. | C2 | F-05 | — |
| EV-05 | backstory | 16 October 2026, 21:38 | Infield near the east curve | C5 | C5 raises a camera and photographs the east curve; a figure in a dark jacket with a flat black case is in the frame. | C5 | F-06 | — |
| EV-06 | backstory | 16 October 2026, 21:40 | Lane 3, east curve, running track | C2, C3 | In darkness C2 steps into lane 3 carrying a flat black case; C3 strikes the case and falls; C2 keeps moving toward the shed. | C2, C3 | F-01, F-04, F-06, F-07, F-08 | — |
| EV-07 | backstory | 16 October 2026, 21:48 | Track equipment shed | C2 | C2 opens the black case, puts the framed chart inside, takes out a rolled sheet, closes the case, and leaves. | C2 | F-05, F-10 | — |
| EV-08 | backstory | 16 October 2026, 21:50 | Outside the track equipment shed | C1, C2 | C1 sees C2 leave the shed carrying a flat black case and walk toward the science building. | C1, C2 | F-06 | — |
| EV-09 | backstory | 16 October 2026, 21:58 | Observatory | C2 | C2 places the rolled sheet in the display case and closes the case door. | C2 | F-05 | — |
| EV-10 | in_game | ST-02 trigger (22:35) | Observatory | C5 | C5 tells the group that C2 asked him to draw a full copy of the star chart and that he handed it over on 15 October. | public | F-09 | The copy's existence becomes public; C2's motive can be tested. |
| EV-11 | in_game | ST-03 trigger (22:55) | Track equipment shed | C4 | C4 opens the shed and places the black case on the table; inside is a framed chart with a torn lower-right corner. | public | F-10 | The original chart enters the record; the shed is open for inspection. |
| EV-12 | in_game | ST-04 trigger (23:15) | Common room | C2 | Shown the torn paper corner, the 21:38 photograph and the torn chart, C2 states that he crossed lane 3 at 21:40 with the chart and did not stop. | public | F-01, F-06 | C2's admission is recorded; OBJ-03 fails and OBJ-05 is achieved. |

## 6. Adjudicating player decisions

### 6.1 Action type → DM response

| Player action | DM response |
|---|---|
| Asks about an NPC or environment detail | Answer only within clues already released and received this stage. |
| Proposes a hypothesis absent from the CFT | Neither confirm nor deny; return the question to the other players. |
| Demands to search an unopened location | Allow the attempt; the result is "nothing found" or a `fallback_clue_id` where the schedule allows. |
| Characters form a private alliance | Allow it; record the alliance state for ending adjudication. |
| Names the responsible party and is right | Do not intervene; demand the reasoning chain; withhold confirmation if links are missing. |
| Repeats the claim of an `L-nn` | Never confirm it in passing; let credibility follow the progress of its `exposed_by` clues. |

### 6.2 Three contingency plans

- **Players guess the truth early:** Do not deny it; ask "can you prove it, and do the others believe it?" Require the evidence links (CL-01, CL-05, CL-07, CL-11) and let the group test them.
- **Everyone stalls:** Let a character stumble upon a `fallback_clue_id` appropriate to the stage: CL-07 or CL-10 at ST-03; CL-05 or CL-11 if the photo/sighting is missed; CL-01 if the corner is missed.
- **One player stays silent:** Have another character approach them using the silent player's `reasons_to_interact[]`; for example, C1 approaches C5 for the photo, or C3 approaches C5 for what he photographed.

## 7. Ending adjudication

### 7.1 Endings `endings[]`

| `ending_id` | `name` | `priority` | `trigger_conditions` | `resolved_objectives` | `winner_ids` | `closing_points` |
|---|---|---|---|---|---|---|
| END-01 | The East Curve, Forgiven | 1 | At ST-04, the DM record shows: OBJ-05 achieved (C2 publicly stated he crossed lane 3 at 21:40 with the chart); OBJ-06 achieved (C3 publicly stated "I forgive C2" after the admission); OBJ-01 achieved; OBJ-07 achieved; OBJ-09 achieved. Absent record = not achieved. | OBJ-01, OBJ-02, OBJ-03, OBJ-04, OBJ-05, OBJ-06, OBJ-07, OBJ-08, OBJ-09, OBJ-10 | C1, C3, C4, C5 | - C2 admits the crossing and the collision.<br>- C3 publicly forgives him.<br>- The original chart is returned and the 22:00 photograph is taken with the copy labelled.<br>- C1's lamp record and C5's photograph enter the incident file.<br>- Winners are C1, C3, C4, C5. |
| END-02 | The Truth Without Forgiveness | 2 | At ST-04, the DM record shows: OBJ-05 achieved; OBJ-06 unmet (C3 made no forgiveness statement); OBJ-01 achieved; OBJ-07 achieved; OBJ-09 achieved. Absent record = not achieved. | OBJ-01, OBJ-02, OBJ-03, OBJ-04, OBJ-05, OBJ-06, OBJ-07, OBJ-08, OBJ-09, OBJ-10 | C1, C3, C4, C5 | - C2 admits the crossing and the collision.<br>- C3 makes no forgiveness statement and asks for the findings in writing.<br>- The original chart is returned and the 22:00 photograph is taken with the copy labelled.<br>- The community has the truth but not yet reconciliation.<br>- Winners are C1, C3, C4, C5. |
| END-03 | The Unlit Lane | 3 | Unconditional — matches every remaining state. | OBJ-01, OBJ-02, OBJ-03, OBJ-04, OBJ-05, OBJ-06, OBJ-07, OBJ-08, OBJ-09, OBJ-10 |  | - No formal finding is recorded.<br>- The evidence collected is filed as unconfirmed and the 22:00 photograph is postponed.<br>- C2's account and the lamp theory remain in circulation.<br>- No character is declared a winner because the school withholds all findings and commendations.<br>- The east curve is swept before dawn and the torn corner is logged as unidentified paper. |

### 7.2 Decision order and player-success policy `winner_rule`

**Fixed policy (before prose):** A character is a winner if they achieved their primary objective. Under END-03 the inquiry closes without a formal finding and the school withholds all findings and commendations, so no character is declared a winner. Under END-01 and END-02, the trigger conditions fix the primary outcomes: C1 (OBJ-01) achieved, C2 (OBJ-03) unmet because C2 has admitted, C3 (OBJ-05) achieved, C4 (OBJ-07) achieved, C5 (OBJ-09) achieved; therefore the winners are C1, C3, C4, C5. Secondary objectives (OBJ-02, OBJ-04, OBJ-06, OBJ-08, OBJ-10) do not create additional winners.

**At the table, the DM performs three decisions in this order, without skipping:**
1. **Select the ending.** Freeze the record at the end of ST-04. Evaluate `trigger_conditions` in priority order; take the unique match with the lowest `priority`; END-03 is unconditional and covers every remaining state. Do not settle any END-judged objective before this choice (none exists in this game).
2. **Settle every objective.** Fill table 7.3 from the record: copy the ST-02/ST-03/ST-04 results recorded at their checkpoints. Missing required evidence or a skipped checkpoint is `unmet`.
3. **Announce winners.** Use the selected ending's verified `winner_ids`: for END-01/END-02 announce C1, C3, C4, C5 as succeeded and C2 as failed; for END-03 announce that no character is declared a winner and state the reason from the closing points.

### 7.3 Objective settlement `settlement[]`

| `character` | `objective_id` | `criterion` | `judged_at` | `achieved` | `supported_by` |
|---|---|---|---|---|---|
| C1 | OBJ-01 | At the ST-03 checkpoint, at least two players other than C1 publicly state that the lane-3 lamp was lit at 21:35; the DM records each statement; if fewer than two are recorded, unmet. | ST-03 | ☐ yes ☐ no — record at ST-03 | ST-03 record; public statements citing CL-04 or CL-07; if fewer than two, "missing required observation". |
| C1 | OBJ-02 | At the ST-04 checkpoint, the DM records that CL-07 has been placed back in the observatory display case in front of at least two players; if not, unmet. | ST-04 | ☐ yes ☐ no — record at ST-04 | ST-04 record; CL-07 return action observed by at least two players; otherwise "missing required observation". |
| C2 | OBJ-03 | At the ST-04 checkpoint, no player other than C2 has publicly stated that C2 crossed lane 3 with the chart, and C2 has not publicly admitted it; the DM records any such statement or admission; if one is recorded, unmet. | ST-04 | ☐ yes ☐ no — record at ST-04 | ST-04 record; EV-12 admission or any public statement naming C2; if present, unmet. |
| C2 | OBJ-04 | At the ST-02 checkpoint, C5 has not publicly described the replacement copy to the group; the DM records whether C5 disclosed it; if C5 disclosed it, unmet. | ST-02 | ☐ yes ☐ no — record at ST-02 | ST-02 record; EV-10 or CL-09 disclosure; if disclosed, unmet. |
| C3 | OBJ-05 | At the ST-04 checkpoint, C2 publicly states that he crossed lane 3 at 21:40 with the chart; the DM records the statement; if no such statement is recorded, unmet. | ST-04 | ☐ yes ☐ no — record at ST-04 | ST-04 record; EV-12; if absent, "missing required observation". |
| C3 | OBJ-06 | At the ST-04 checkpoint, after C2's admission, C3 publicly states "I forgive C2"; the DM records the statement; if she does not state forgiveness, unmet. | ST-04 | ☐ yes ☐ no — record at ST-04 | ST-04 record; C3's public statement after EV-12; if absent or before admission, unmet. |
| C4 | OBJ-07 | At the ST-04 checkpoint, no player other than C4 has publicly stated that C4 gave C2 a spare shed key; the DM records any such statement; if one is recorded, unmet. | ST-04 | ☐ yes ☐ no — record at ST-04 | ST-04 record; any public statement naming C4 and the spare key; if present, unmet. |
| C4 | OBJ-08 | At the ST-04 checkpoint, C2 publicly states that he used a spare key to enter the shed; the DM records the statement; if not, unmet. | ST-04 | ☐ yes ☐ no — record at ST-04 | ST-04 record; C2's statement about the spare key; if absent, unmet. |
| C5 | OBJ-09 | At the ST-04 checkpoint, at least two players other than C5 publicly state that the photograph should be published; the DM records each statement; if fewer than two, unmet. | ST-04 | ☐ yes ☐ no — record at ST-04 | ST-04 record; two public statements supporting publication of CL-05; if fewer than two, "missing required observation". |
| C5 | OBJ-10 | At the ST-02 checkpoint, C5 publicly states that he drew a full copy of the star chart for C2; the DM records the statement; if he does not, unmet. | ST-02 | ☐ yes ☐ no — record at ST-02 | ST-02 record; EV-10 or CL-09 disclosure; if absent, "missing required observation". |

**Settlement note:** Every row is judgeable from the DM's checkpoint record. No objective is judged at an END checkpoint. Under END-03 the table is still completed from the ST-02/ST-03/ST-04 records; the winner announcement is empty under the fixed policy.

## 8. DM fairness lines

- Never introduce a clue, event or accusation absent from the CFT.
- Never release clues early or late because a player is doing well; pacing follows section 4 only, and record actual receipt.
- Never reason for the players; answer only "yes / no / cannot determine".
- Never confirm an `L-nn` claim proactively; never expose it proactively either — exposure happens through its `exposed_by` clues.
- Never change a criterion, invent missing evidence, or settle an objective before its checkpoint. Absent evidence means `unmet`, not a sympathetic ruling.
- If players find an internal contradiction: sections 1.1 and 1.2 (CFT verbatim) prevail; record it live, repair the affected documents afterwards via the CFT change protocol, never patch rules mid-game.

---

# Stage 6 — Final Solution (DM only)

## 6.1 The truth in one paragraph

On Friday, 16 October 2026, Qinglan Boarding High School held its 30th Autumn Night Relay. The final leg was run in the school's traditional lights-out conditions: the four corner floodlights were switched off at 21:35, leaving only the small battery lane-marker lamps. At 21:20 Gu Yan (C2), president of the Astronomy Club, removed the original Autumn Star Chart from the observatory display case. He had torn its lower-right corner on 9 October and had concealed the damage; because the chart was to be photographed for the 30th anniversary album at 22:00, he had asked Zhou Qi (C5) to draw a full replacement copy and had stored that copy in a black case in the track equipment shed on 15 October. To fetch the copy and hide the original, C2 cut across the track at the east curve at 21:40. He was carrying the flat black chart case. In the dark, Su He (C3), running lane 3, struck the case with her shin, fell, and fractured her left wrist. C2 did not stop. He reached the shed at 21:48, put the original into the case, took out the rolled copy, left the shed at 21:50 (seen by Chen Wan, C1), and returned to the observatory at 21:58 to put the copy into the display case before the 22:00 photograph. The fall was therefore not caused by a missing lamp, a kerb, or a trip; it was caused by a person carrying a hard flat case across a live lane in darkness.

## 6.2 Reconstructed timeline

| Time | Event | What it proves | Source |
|---|---|---|---|
| 9 Oct, 19:20 | C2 drops the chart portfolio in the observatory; the lower-right corner tears; C5 sees it. | F-05 motive begins; C2 has a reason to replace the chart. | EV-01; CL-09 |
| 15 Oct, 16:10 | C5 hands C2 a rolled hand-drawn replacement chart in the art room; C3 sees the handover. | F-09; the copy exists and C2 has it. | EV-02; CL-09; C3's private information |
| 15 Oct, 17:30 | C2 stores a long black case on the top shelf of the shed; C4 logs "club case, C2, 15 Oct"; C1 signs the key log. | F-10; the copy is in the shed under C2's name. | EV-03; CL-10 |
| 16 Oct, 21:20 | C2 opens the observatory display case and removes the framed original. | F-05; the original leaves the observatory before the photo. | EV-04 |
| 16 Oct, 21:35 | Final leg starts; corner floodlights off; lane 3 marker lamp lit. | The lane was dark at the corner but lane 3's marker lamp was on; a missing lamp is not the cause. | CL-04; CL-03 |
| 16 Oct, 21:38 | C5 photographs the east curve from the infield; a figure in a dark jacket carries a flat black case across lane 3. | F-06; a person with a flat case crosses the live lane two minutes before the fall. | EV-05; CL-05 |
| 16 Oct, 21:40 | C2 steps into lane 3 with the case; C3 strikes the case and falls; C2 continues toward the shed. | F-01, F-04, F-06, F-07, F-08. | EV-06; CL-01; CL-06; CL-14 |
| 16 Oct, 21:48 | C2 opens the black case in the shed, puts the framed original inside, takes out the rolled copy. | F-05; the swap is completed. | EV-07; CL-07 |
| 16 Oct, 21:50 | C1 sees C2 leave the shed with a flat black case and walk toward the science building. | F-06; C2 is identified at the shed with the case. | EV-08; CL-11 |
| 16 Oct, 21:58 | C2 places the rolled copy in the observatory display case. | F-05; the copy is in place before the 22:00 photograph. | EV-09 |

**Travel feasibility:** C2 has 20 minutes from the observatory (21:20) to the east curve (21:40), 8 minutes from the east curve to the shed (21:48), 2 minutes to step outside (21:50), and 8 minutes back to the observatory (21:58). The distances are within the campus and consistent with a fast walk; no other character is placed at two locations at once.

## 6.3 Proof by canonical fact

| Fact | Proof | Obtainable evidence |
|---|---|---|
| F-01 central truth | C2 carried the flat black case across lane 3 at 21:40; C3 struck the case and fell; C2 continued to the shed. | CL-05 (photo 21:38), CL-06 (C3's hard-object account), CL-01 (torn corner with track rubber), CL-07 (original chart in the shed), CL-11 (C1 saw C2 leave the shed with the case), CL-08 (C2's false timeline), EV-12 (admission if confronted). |
| F-02 responsible party C2 | The figure with the flat case is C2: C1 names him leaving the shed with a flat case; the case contains the chart he logged; C5 identifies the copy he drew for C2. | CL-11, CL-07, CL-10, CL-09, CL-05. |
| F-03 person | The photograph shows a person in a dark jacket; C3 felt a hard flat object carried at shin height; the lamp was not the cause. | CL-05, CL-06, CL-14, CL-04. |
| F-04 affected target C3 | Infirmary note records C3's left wrist fracture and right shin abrasion; C3 fell at the track. | CL-12, CL-06, CL-03. |
| F-05 motive | C2 tore the chart on 9 Oct, concealed it, asked C5 for a copy, and needed the original replaced before the 22:00 photograph. | CL-09, CL-07, CL-13, CL-10, CL-05. |
| F-06 method | C2 cut across the darkened east curve during the lights-out leg carrying the chart case; the case struck C3; he continued to the shed. | CL-05, CL-06, CL-14, CL-01, CL-04, CL-07, CL-11. |
| F-07 incident time | Timing board records the final leg at 21:35, lane 3 split at the east curve 21:40, race stopped 21:41; photo stamp 21:38. | CL-03, CL-05, CL-04. |
| F-08 incident location | Timing board and scene place the fall at lane 3, east curve; the gouge and rubber are inside the lane. | CL-03, CL-14, CL-01, CL-06. |
| F-09 replacement copy handed over | C5 says he drew the copy and handed it to C2 on 15 Oct; C3 saw the handover; the copy is in the case/display. | CL-09, EV-10, C3's private information, CL-07. |
| F-10 replacement copy stored in shed | Shed ledger records "club case, C2, 15 Oct, top shelf"; C2 stored it; C4 logged it; C1 signed the key log. | CL-10, CL-07, CL-11, EV-11. |

## 6.4 How each major clue works

- **CL-01 (torn chart corner):** The fragment's gold border, partial star, and red rubber grit match the torn lower-right corner of the original chart in CL-07. It places the chart — and therefore its carrier — on the track at the east curve. The rubber grit is the same red track rubber scattered in CL-14.
- **CL-02 (lane-3 lamp):** The bent stake and the lamp's position in the infield look like tampering, but the lamp's lens is unbroken and its switch is on. CL-04 records lane 3's lamp lit at 21:35, and CL-06 has C3 struck by a hard flat object, not a lamp. The lamp was knocked loose by C3's foot during the fall. It is a red herring that points at C4's shed and C1's relay safety, not at the truth.
- **CL-03 (timing board):** Fixes the final leg at 21:35 and C3's split at 21:40 at the east curve; the race stopped at 21:41. It anchors the absolute time and location.
- **CL-04 (star chart log):** The 21:35 entry confirms the corner floodlights were off and lane 3's lamp was lit; the 21:45 entry confirms the sky was clear. It is incomplete because it does not name the observer or the observation point; CL-07's margin note and CL-03's timing close the gap.
- **CL-05 (21:38 photograph):** The photograph shows a figure in a dark jacket carrying a flat black case across lane 3 two minutes before the fall, with lane 3's lamp lit behind. It proves a person crossed the lane with a flat case and supports F-03 (a person, not a lamp). It does not show the face; CL-11 identifies C2.
- **CL-06 (C3's account):** C3 felt something hard and flat strike her shin at the east curve and fell; she did not see a face. It rules out a simple kerb trip and matches the flat case.
- **CL-07 (original star chart):** The framed chart in the black case has its lower-right corner torn off, red rubber smudge on the lower border, and a pencil note "21:35 lights out". It matches CL-01 and proves the original was in the shed case. It also shows the chart was on the track at the lights-out moment.
- **CL-08 (C2's written timeline):** C2's claim that he stayed in the observatory 21:10–21:55 and that the east curve was empty at 21:40 is contradicted by CL-05 (figure at 21:38), CL-11 (C2 at the shed at 21:50), and CL-07 (the chart in the shed). It is a deliberately false record written at 23:00 to support L-01.
- **CL-09 (C5's account):** C5 saw the chart's corner tear on 9 October and, on 15 October, was asked by C2 to draw a full copy, which C2 took. It establishes the copy and the motive.
- **CL-10 (shed ledger):** The 15 October line records "club case, C2, top shelf"; the 16 October line records the shed opened at 21:30 and locked at 21:55. It ties C2 to the case and contradicts C4's claim that the shed was locked from 21:00 and unentered.
- **CL-11 (C1's sighting):** C1 saw C2 leave the shed at 21:50 with a flat black case and walk toward the science building. It identifies C2 and connects the shed to the track.
- **CL-12 (infirmary note):** Confirms C3's left wrist fracture and right shin abrasion at 22:05; supports F-04.
- **CL-13 (anniversary photo notice):** Fixes the 22:00 photograph and the 21:00 no-handling rule; it explains why C2 had to complete the swap that night.
- **CL-14 (east curve surface):** The fresh kerb scrape, scattered red rubber, and shallow gouge 40 cm inside the lane line show a fall and a hard object inside the lane, not a trip over the kerb. It supports F-06 and refutes L-03.

## 6.5 How the deception is resolved

- **L-01 (C2):** "I stayed in the observatory from 21:10 to 21:55; the east curve was empty at 21:40." **Exposure:** CL-05 (figure crossing lane 3 at 21:38), CL-11 (C2 leaving the shed at 21:50), CL-07 (the original chart in the shed). The DM preserves the claim; it is not corrected into truth. Players may believe it until they obtain the exposure clues. CL-08 repeats the claim in writing and is exposed by the same clues.
- **L-02 (C4):** "The equipment shed was locked from 21:00 until 22:20; nobody entered it." **Exposure:** CL-10 (ledger: opened 21:30, locked 21:55) and CL-11 (C2 at the shed at 21:50). C4's lie protects himself for leaving the shed unlocked; it does not change F-06.
- **L-03 (C1):** "I stayed at the timing table and saw C3 trip over the lane-3 lamp." **Exposure:** CL-06 (hard flat object), CL-14 (gouge inside the lane), and CL-04 (lane 3 lamp lit). C1's lie hides that she left the table at 21:45 and saw C2 at 21:50; it also feeds the lamp red herring.

## 6.6 Red herring resolution

CL-02 (the lane-3 lamp in the infield) suggests that someone removed or tampered with the lane-3 lamp, which would implicate C4's shed and the relay's safety. The true timeline remains compatible: the lamp was lit at 21:35 (CL-04), C3's foot struck it during the fall at 21:40, bending its stake, and it came to rest in the infield. The lens is unbroken and the switch is on. CL-06 and CL-14 show the cause was a hard flat object inside the lane, not the lamp. CL-04 and CL-06 are the cross-checks that overturn the false inference.

## 6.7 What must be exchanged between players

- **C5's photograph (CL-05)** is held by C5 and released only through trade at ST-02; it is the direct image of the figure with the flat case.
- **C5's account of the copy (CL-09)** requires talking to C5; it supplies the motive.
- **C1's sighting (CL-11)** requires C1 to admit she left the timing table; it identifies C2 at the shed with the flat case.
- **C1's carbon copy of the timing sheet** and **C4's shed ledger** are additional access paths.
- The proof of F-01 needs at least two of these routes: CL-05 + CL-11, or CL-01 + CL-07 + CL-11, or CL-05 + CL-07. No single player holds all of them at opening; the central truth is assembled through exchange.

## 6.8 Ending logic

The DM freezes the ST-04 record, then selects the ending by priority:

1. **END-01 "The East Curve, Forgiven" (priority 1):** C2 has publicly admitted crossing lane 3 with the chart (OBJ-05 achieved, OBJ-03 unmet); C3 has publicly stated "I forgive C2" (OBJ-06 achieved); OBJ-01, OBJ-07 and OBJ-09 are achieved. Winners: C1, C3, C4, C5.
2. **END-02 "The Truth Without Forgiveness" (priority 2):** The same record except C3 has made no forgiveness statement (OBJ-06 unmet). Winners: C1, C3, C4, C5.
3. **END-03 "The Unlit Lane" (priority 3, unconditional):** Every remaining state. No formal finding; no character is declared a winner under the fixed policy.

No ending changes F-01…F-08. The ending changes only the public consequence and the settlement announcement.

---

# Stage 7 — Mandatory Consistency QA

**Inputs read:** the full filled CFT v1.0 and its §16 digest; the host guide; all five character booklets; all 14 clue cards and the clue system register; the final solution.  
**Pass order:** A (K1–K3), B (K4–K6), C (K7–K11), D (K12–K17).  
**Initial result:** all 17 checks PASS.  
**Repair rounds used:** 0 of 2. **Final simplification:** not used.  
**Release status:** RELEASED — all 17 checks PASS and every Input Constraint Map entry PASS with evidence.

## 7.1 K1–K17 evidence table

| check | result | evidence | action |
|---|---|---|---|
| K1 | PASS | CFT F-01–F-10; host §1.1 and §1.2 copy F-01–F-10 verbatim (e.g. host §1.1 "On Friday, 16 October 2026 at 21:40, Gu Yan crossed lane 3…"); solution §6.1 and §6.3 reconstruct the same truth, party C2, method, motive, time and place; booklet C2 §4 `private_information` F-01/F-05/F-10 and §5 SEC-02/SEC-03 stay within the responsible party's permitted knowledge; booklets C1–C5 `known[]`/`unknown[]`/`knowable_by_inference[]` cite only CFT facts or registered lies; card `supports_fact` values all resolve: CL-01 F-01/F-06, CL-02 OBJ-03, CL-03 F-07/F-08, CL-04 F-06/F-07, CL-05 F-01/F-03/F-06, CL-06 F-06, CL-07 F-01/F-02/F-05, CL-08 OBJ-03, CL-09 F-05/F-09, CL-10 F-10, CL-11 F-01/F-02/F-03/F-06, CL-12 F-04, CL-13 F-05, CL-14 F-06. No second version of the event appears. | — |
| K2 | PASS | CFT F-07 = "Friday, 16 October 2026, 21:40"; EV-01 9 Oct 19:20, EV-02 15 Oct 16:10, EV-03 15 Oct 17:30, EV-04 21:20, EV-05 21:38, EV-06 21:40, EV-07 21:48, EV-08 21:50, EV-09 21:58; CL-03 "final leg starts 21:35; lane 3 split at the east curve 21:40"; CL-05 camera stamp 21:38; CL-04 21:35/21:45; booklet C2 §10 alibi claims 21:40 at the observatory (L-01, a registered false claim); booklet C4 §10 alibi claims 21:40 at the finish line (`is_true: true`); host §5 copies EV times; solution §6.2 timeline uses the same clock. No unregistered time drift. | — |
| K3 | PASS | CFT F-06; EV-05 (21:38 photo), EV-06 (21:40 collision), EV-07 (21:48 swap), EV-08 (21:50 C1 sighting); CL-01 (torn corner with red rubber grit), CL-05 (figure with flat black case crossing lane 3), CL-06 (hard flat object on shin), CL-07 (chart with matching torn corner and track rubber), CL-11 (C2 leaving shed with flat case), CL-14 (gouge 40 cm inside lane); booklet C1 §2 EV-03/EV-08, C2 §2 EV-01/02/03/04/06/07/09, C3 §2 EV-02/EV-06, C4 §2 EV-03, C5 §2 EV-01/02/05; host §5 events and §6.2 contingencies; solution §6.2–§6.4 walks the route observatory → east curve → shed → observatory and ties every step to observable evidence. | — |
| K4 | PASS | Backstory strict order: EV-01 9 Oct 19:20 < EV-02 15 Oct 16:10 < EV-03 15 Oct 17:30 < EV-04 16 Oct 21:20 < EV-05 21:38 < EV-06 21:40 < EV-07 21:48 < EV-08 21:50 < EV-09 21:58; in-game events EV-10 ST-02, EV-11 ST-03, EV-12 ST-04 ordered by trigger; travel feasible: C2 observatory 21:20 → east curve 21:40 (20 min) → shed 21:48 (8 min) → outside 21:50 → observatory 21:58 (8 min); host §3 stages 35+35+40+40 = 150 = IN `playtime_minutes` 150; host §4 release order matches ST-01→ST-04; solution §6.2 states the same windows. | — |
| K5 | PASS | Opening positions host §2: C1 timing table, C2 observatory door, C3 common-room chair, C4 shed door, C5 infield; EV-03 C2/C4/C1 at shed 17:30; EV-05 C5 on infield 21:38; EV-06 C2 and C3 at lane 3 21:40; EV-08 C1 and C2 outside shed 21:50; no character is at two locations at one time. C2 §10 alibi is false and traces to L-01 (registered); C4 §10 alibi is true and matches host §2/§5; C1's L-03 claims she stayed at the timing table and saw a lamp trip, but CFT L-03 registers the claim and CL-06/CL-14/CL-04 refute it; C1's true 21:45 movement is SEC-01/EV-08, not a false location at 21:40. | — |
| K6 | PASS | CFT §6.2 has 20 directed edges (5×4); booklet C1 has C2/C3/C4/C5, C2 has C1/C3/C4/C5, C3 has C1/C2/C4/C5, C4 has C1/C2/C3/C5, C5 has C1/C2/C3/C4; reverse edges exist for every pair (e.g. C1→C2 "share the night-event schedule" vs C2→C1 "C2 knows C1 saw him leave the shed at 21:50"); `knows_true_nature` values match CFT; `no` rows render `[withheld until ST-03/CL-05/CL-11/CL-07/CL-10]` and do not print hidden true relations (e.g. C3→C2 withholds "C2 is the person whose case struck C3"); host §1.3 matrix and §5 disclosures agree with CFT K/CL/EV; tensions are concrete objects/promises (flat case, key log, spare key, 21:38 photo). | — |
| K7 | PASS | CFT §13 opening matrix matches every booklet section 7: C1 known F-04/F-07/F-08/F-10/L-03, unknown F-09/L-01/L-02, inference F-01/F-02/F-03/F-05/F-06; C2 known F-01–F-10 + L-01, unknown L-02/L-03; C3 known F-04/F-07/F-08/F-09, unknown F-10/L-01/L-02/L-03, inference F-01/F-02/F-03/F-05/F-06; C4 known F-04/F-07/F-08/F-10/L-02, unknown F-09/L-01/L-03, inference F-01/F-02/F-03/F-05/F-06; C5 known F-04/F-07/F-08/F-09, unknown F-10/L-01/L-02/L-03, inference F-01/F-02/F-03/F-05/F-06. Every K uses K:public or K:EV-nn; no opening K:CL; every I names I:CL-05/07/11 and a chain; host §1.3 equals the union and records later transitions via EV-10/11/12 and actual CL receipt. | — |
| K8 | PASS | Public text reviewed: all five `public_identity`, `opening_line` and `background` fields; host §2 opening narration; all 14 `card_text` values. No booklet contains the text of F-01; C2's booklet carries F-01 only as an ID in `known[]`, `private_information`, `secrets[]` and `must_conceal[]`, with his own act stated in player-permitted terms; C3's booklet carries F-01/F-06 only in `must_conceal` and inference prompts; no other booklet states the full truth. Card texts restate `observable_layer` only: CL-05 says "a figure in a dark jacket", not C2; CL-08 repeats C2's false claim without DM flags; CL-01/CL-07 show physical traces, not conclusions. Host §2 and §4 instruct release by `card_text` only. | — |
| K9 | PASS | CFT §10.1 `available_at_stage` ↔ §11 `opens_clues`: ST-01 CL-01/02/03/06/14; ST-02 CL-04/05/09/12/13; ST-03 CL-07/10/11; ST-04 CL-08; each once, each stage at least one. Host §4 rows match clue_id, stage, trigger and `accessible_to` (CL-05/CL-09/CL-11 = requires trade; others public); host §3 `opens_clues` matches; booklet clue sources are valid: C5 background EV-05 (photo) and EV-02 (copy), C1 background EV-08 (sighting), C3 EV-06 (fall), C4 EV-03 (ledger), C2 EV-06 (act); no booklet claims CL receipt before its stage/trigger; host §4 records actual receipt per character. | — |
| K10 | PASS | CFT L-01 speaker C2, claim "I stayed in the observatory from 21:10 to 21:55; the east curve was empty at 21:40", truth_ref F-01, exposed_by CL-05/CL-07/CL-11 (ST-02/ST-03); CL-08 `if_false` cites C2 and L-01, cross-checks CL-05/CL-07/CL-11; booklet C2 §10 alibi points to L-01. L-02 speaker C4, claim locked shed 21:00–22:20, truth_ref F-06, exposed_by CL-10/CL-11 (ST-03); booklet C4 §5 SEC-05 protects L-02 and §10 alibi is separately true. L-03 speaker C1, claim timing table/lamp trip, truth_ref F-06, exposed_by CL-06/CL-14 (ST-01); booklet C1 §5 SEC-01 protects L-03. Host §1.5 and solution §6.5 preserve attribution; all exposure clues are obtainable before ST-04 adjudication. | — |
| K11 | PASS | CL-02 is the only `is_red_herring = yes` clue; its `herring_compatibility` states the lamp was knocked by C3's foot during the 21:40 fall, compatible with CL-04 (lane 3 lit at 21:35) and CL-06 (hard flat object); cross-checks CL-04/CL-06 resolve it. CL-08 is `deliberately_false` and has fabricator C2, L-01, and cross-checks CL-05/CL-07/CL-11. Count: CL-02 + CL-08 = 2 of 14 = 14.3% ≤ one third; at least one reliable clue (CL-01, CL-03, CL-05, CL-06, CL-07, CL-09, CL-10, CL-11, CL-12, CL-13, CL-14). Host §4 and solution §6.6 explain the red herring and its resolution. | — |
| K12 | PASS | Every core fact has reliable/incomplete support: F-01 CL-01/05/07/11; F-02 CL-07/11; F-03 CL-05/11; F-04 CL-12; F-05 CL-07/09/13; F-06 CL-01/04/05/06/11/14; F-07 CL-03/04; F-08 CL-03. Every essential clue has a fallback: CL-01→CL-07, CL-03→CL-05, CL-04→CL-07, CL-05→CL-11, CL-06→CL-01, CL-07→CL-10, CL-09→CL-07, CL-11→CL-10, CL-12→CL-06, CL-13→CL-09, CL-14→CL-01; chain is acyclic and ends at non-essential reliable CL-10; each trigger states two access paths. Two independent routes support the central truth: CL-05 + CL-11, CL-01 + CL-07 + CL-11, and CL-05 + CL-07. Host §4 and clue register match; no essential conclusion relies on inaccessible evidence. | — |
| K13 | PASS | Solution §6.1 states the full truth, party, motive, method, time, place and order; §6.2 timeline; §6.3 proof table for F-01–F-10; §6.4 explains every major/essential clue (CL-01–CL-14, including CL-02 red herring and CL-08 false record); §6.5 resolves L-01/L-02/L-03; §6.6 explains the red herring; §6.7 identifies exchange-dependent evidence; §6.8 states ending logic. Every premise traces to a clue and its release route in host §4 or to a registered fact/event; no host-only assertion lacks a CFT source. | — |
| K14 | PASS | Shared names/IDs: C1 Chen Wan, C2 Gu Yan, C3 Su He, C4 Tang Ming, C5 Zhou Qi appear identically in CFT §6.1, booklets §0–1 and host §1–§7. Relationships: CFT 20 edges vs booklets 4 each and host §1.3/§5. Times: F-07 21:40 and EV-01–EV-09 times match host §5 and all booklet backgrounds/alibis. Claims: L-01/L-02/L-03 match host §1.5, booklets' secrets/alibis and solution §6.5. Release rules: CFT §10.1 vs host §4 vs cards §1.3. Objective tests: CFT §9 vs booklet objectives vs host §7.3 `criterion` (copied verbatim for OBJ-01–OBJ-10); secrets SEC-01–SEC-08 appear in the holder's booklet; host §7.1/§7.2/§7.3 and the full matrix remain DM-only and are absent from player booklets. | — |
| K15 | PASS | Booklet event accounts compared with solution §6.2–§6.3: C1 background EV-03/EV-08 = solution timeline 17:30/21:50; C2 background EV-01/02/03/04/06/07/09 = solution timeline; C3 background EV-02/EV-06 = solution; C4 background EV-03 = solution; C5 background EV-01/02/05 = solution. Differences are registered: C2's SEC-02/SEC-03 concealment and L-01 false alibi; C4's SEC-05/SEC-06 and L-02; C1's SEC-01 and L-03; C3's SEC-04 initial kerb claim; C5's SEC-07/SEC-08 suspicion and photo permission. No unregistered booklet–solution contradiction. | — |
| K16 | PASS | CFT END-01 priority 1, END-02 priority 2, END-03 priority 3 unconditional; host §7.1 copies them; triggers use only ST-04 records (OBJ-01 ST-03, OBJ-05/06/07/09 ST-04), never an END-judged objective. Terminal state groups: (a) C2 admits + C3 forgives + OBJ-01/07/09 achieved → END-01, winners C1/C3/C4/C5, C2's OBJ-03 unmet; (b) C2 admits + no forgiveness + OBJ-01/07/09 achieved → END-02, same winners; (c) every remaining state → END-03, winner_ids empty and explained in closing points. Every OBJ appears in every ending's `resolved_objectives`; host §7.3 has one row per OBJ-01–OBJ-10 with copied criterion, judged_at, yes/no record rule and support citation; winner policy §7.2 matches fixed winner_ids for all groups. | — |
| K17 | PASS | CFT §14 TA: Running Track → F-08 (structural yes), Star Chart → F-05 (structural yes), Forgiveness → OBJ-06 (structural yes); host §0.1 input echo lists all three; host §1.4 copies TA; uses are concrete: Running Track in F-07/F-08, EV-05–EV-09, CL-03/CL-04/CL-14 and host §3 ST-01–ST-03; Star Chart in F-05, CL-01/CL-07/CL-09/CL-13 and solution §6.3–§6.4; Forgiveness in OBJ-06, END-01 vs END-02, booklet C3 OBJ-06 and host §7.1–§7.3. All three roles are consistent across host, booklets, cards and solution. | — |

**K1–K17 final verdict:** 17 PASS, 0 FIX. **Repair record:** no repair round was required; no document or CFT change was made during Stage 7.

## 7.2 Input Constraint Map gate results

| # | Constraint | Result | Evidence in the current package |
|---|---|---|---|
| IC-01 | `theme_items` = Running Track, Star Chart, Forgiveness; all present | PASS | CFT §14 TA rows 1–3; host §0.1 echo; host §1.4; concrete uses: Running Track F-08/EV-05–EV-09/CL-03/CL-04/CL-14; Star Chart F-05/CL-01/CL-07/CL-09/CL-13; Forgiveness OBJ-06/END-01/END-02; solution §6.3–§6.4/§6.8. |
| IC-02 | At least two theme items structural with real CFT fields | PASS | TA: Running Track→F-08 yes; Star Chart→F-05 yes; Forgiveness→OBJ-06 yes; all three are real CFT fields; V15 PASS. |
| IC-03 | `players` = 5; five seats and five booklets | PASS | CFT C1–C5; booklets C1–C5 seats 1–5; 20 directed REL edges; five primary objectives OBJ-01/03/05/07/09; host `player_count` 5. |
| IC-04 | `setting` = contemporary Chinese boarding high school (default) | PASS | F-08 Qinglan Boarding High School; EV locations observatory, art room, track/east curve, equipment shed, infirmary, common room; host §0/§2; booklets public identities/backgrounds. |
| IC-05 | `genre` = campus mystery (default) | PASS | F-01 campus accident; clue system and inquiry in host §3–§7; solution §6.1–§6.8; no genre contradiction. |
| IC-06 | `tone` = restrained, emotional-suspense (default) | PASS | Card texts observation-only; host §2/§6 restrained narration; END-01/END-02 forgiveness/truth consequences; no comic or gore register; solution §6.8. |
| IC-07 | `difficulty` = medium (default) | PASS | 14 clues, four stages, one misleading clue (CL-02), one deliberately false record (CL-08), cross-checks and fallbacks; host §3–§4; clue register §4.2. |
| IC-08 | `supernatural` = false (default) | PASS | F-06 physical collision with a flat black chart case; EV-05/EV-06; CL-05/CL-06/CL-07/CL-14; no supernatural entity or mechanism anywhere in the package. |
| IC-09 | `playtime_minutes` = 150; stage durations ≤ 150 | PASS | ST-01 35 + ST-02 35 + ST-03 40 + ST-04 40 = 150; host §3; CFT §11; V9 PASS. |
| IC-10 | `forbidden_elements` = [] (empty list) | PASS | No exclusions submitted; CFT §15 and host §0.1 record the empty list. Absence search scope: all five booklets, all 14 cards, host guide, solution and CFT; no forbidden item exists to test. Each future list entry would receive its own absence check. |
| IC-11 | `special_requirements` = None | PASS | No special clause submitted; CFT §15 and host §0.1 record None; no unmapped clause exists. |
| IC-12 | Playtime feasibility and constraint coexistence | PASS | Four stages fit 150 minutes; defaults setting/genre/tone/difficulty coexist; no conflicting constraints; V9 PASS. |
| IC-13 | Five-player sizing ceilings | PASS | Facts 10 (≤10); events 12 (≤12); clues 14 (≤14); stages 4 (4–5); endings 3 (3–4); secrets 8 (8–10); objectives 10 (8–10). |
| IC-14 | Opening knowledge is sourced, not merely eligible | PASS | CFT §13: K cells use K:public/K:EV-nn only; no opening K:CL; I cells name CL-05/CL-07/CL-11; booklet section 7 equals matrix columns; host §1.3 records later transitions only after EV-10/11/12 or actual CL receipt. |
| IC-15 | False claims are registered | PASS | L-01/L-02/L-03 in CFT §8; CL-08 `deliberately_false` cites L-01; booklet C2 alibi points to L-01; SEC-01 protects L-03; SEC-05 protects L-02; host §1.5 and solution §6.5 preserve attribution. |
| IC-16 | Ending settlement frozen before prose | PASS | END-01 priority 1, END-02 priority 2, END-03 priority 3 unconditional; all objectives judged at ST-02/ST-03/ST-04; host §7.2 winner policy fixed; host §7.3 one row per OBJ; V14 PASS. |

## 7.3 Language, audience and output checks

| Check | Result | Evidence |
|---|---|---|
| All game artifacts and QA evidence are in English | PASS | Booklets, cards, host guide, solution and QA tables are written in English; template field names, CFT IDs and controlled vocabulary are unchanged. |
| CFT, digest, matrix, QA table, clue metadata and solution are DM-only | PASS | Host guide §0–§8 and solution are marked DM-only; clue metadata (`essential`, fallback, cross-check, `if_false`) stays in Stage 4/host §4; booklets carry only their own column and public facts. |
| Player materials expose only authorized information | PASS | Booklet C1–C5 section 7 lists match their own matrix columns; `no` relationship rows are withheld; card texts restate `observable_layer` only; host §2/§4 do not leak secrets. |
| Document boundaries and file-splitting names | PASS | Document Index at the top lists kebab-case names for Stage 0, Stage 1, Stage 2, five booklets, clue cards, host guide, solution and QA. |
| No unresolved FIX | PASS | K1–K17 all PASS; IC-01–IC-16 all PASS; 0 repair rounds used. |

## 7.4 Release decision

**RELEASE.** The package passes V1–V16, K1–K17 and every Input Constraint Map entry. The CFT is frozen at version 1.0 with no post-prose changes. The DM may run the game from the host guide, distribute each booklet only to its seat, release clue cards only as scheduled and only as `card_text`, and keep the CFT, digest, QA table and final solution DM-only.
