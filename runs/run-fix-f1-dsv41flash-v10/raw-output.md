# Jubensha Package — The Keeper's Trace

# Stage 0 — Normalised Input and Input Constraint Map

## 0.1 Normalised Input

| Field | Submitted value | Status |
|---|---|---|
| `theme_items` | Running Track; Star Chart; Forgiveness | Accepted. Fixed set of 9 supplied exactly. |
| `players` | 6 | Accepted. |
| `setting` | A remote island astronomy retreat with an outdoor running circuit, temporarily isolated during a storm. The setting permits a limited supernatural phenomenon but otherwise follows consistent physical rules. | Accepted. |
| `genre` | speculative mystery and interpersonal drama | Accepted. |
| `tone` | Unsettling, emotionally serious and tense, with moments of empathy rather than horror spectacle. | Accepted. |
| `difficulty` | hard | Accepted. |
| `supernatural` | true | Accepted as permission. |
| `playtime_minutes` | 120 | Accepted. Feasible: 100 minutes of stages plus 20 minutes for briefing and adjudication. |
| `forbidden_elements` | time travel or retrospective alteration of established facts; amnesia as a convenient explanation for missing information; a supernatural revelation that directly announces the final answer; puzzles requiring external astronomical data or specialist knowledge; graphic violence | Accepted and split into five constraints. |
| `special_requirements` | Use exactly one clearly stated supernatural rule and demonstrate its limits to players before any deduction depends on it. Provide two distinct obtainable evidence routes to the main conclusion, with neither route depending on DM-only facts. Give all six characters individually adjudicable personal objectives and a meaningful contribution, include at least two reachable endings, and give the DM explicit rules for simultaneous or conflicting ending triggers. Keep the central truth fixed across all endings and fit the intended rounds, final accusation and adjudication into 120 minutes. | Accepted and split into nine clauses. |

No required field is missing, no unknown field is present, no duplicate field is present, and no value is invalid. No default is needed. The theme set is supplied exactly. Playtime is feasible: the five stages total 100 minutes; 10 minutes are reserved for the opening briefing and 10 minutes for ending selection, objective settlement and winner announcement, for 120 minutes total. The supernatural flag is treated as permission for exactly one limited phenomenon and is not treated as an instruction to add more.

## 0.2 Input Constraint Map

| ID | Rule | Source / default | Intended evidence |
|---|---|---|---|
| IC-01 | Running Track must be a concrete part of the game. | `theme_items` | F-07, F-12, CL-10, CL-11, CL-12, EV-08, EV-10; host §1.4; solution. |
| IC-02 | Star Chart must be a concrete part of the game. | `theme_items` | F-05, F-09, CL-07, CL-08, CL-14, EV-01, EV-06; host §1.4; solution. |
| IC-03 | Forgiveness must be a concrete part of the game. | `theme_items` | OBJ-10, END-01, END-03, host §1.4 and §7; solution. |
| IC-04 | Exactly six player seats and six booklets. | `players` | C1–C6, six booklets, host §0. |
| IC-05 | Every location belongs to the remote island astronomy retreat with an outdoor running circuit. | `setting` | F-08, EV locations, host cover and §2. |
| IC-06 | Speculative mystery and interpersonal drama, not another genre. | `genre` | F-01, F-12, host cover, card tone, solution. |
| IC-07 | Unsettling, serious, tense; empathy rather than horror spectacle. | `tone` | All `card_text`; host narration; solution; no gore. |
| IC-08 | Hard difficulty, solvable by evidence chains and cross-checks. | `difficulty` | 16 clues, 5 stages, cross-check flags, two evidence routes, host §4. |
| IC-09 | Supernatural permitted; method must match the flag. | `supernatural: true` | F-12; EV-08; EV-10; CL-10; CL-11; host §1.2 rule and §2 demonstration. |
| IC-10 | Total playtime 120 minutes. | `playtime_minutes` | ST-01 20 + ST-02 25 + ST-03 20 + ST-04 20 + ST-05 15 = 100; 10 briefing + 10 adjudication = 120. |
| IC-11 | No time travel or retrospective alteration of established facts. | `forbidden_elements` item 1 | F-12 shows footprints only; no character travels or changes a past event; 2020 records are false documents, not altered time. |
| IC-12 | No amnesia as a convenient explanation. | `forbidden_elements` item 2 | Every gap is U:not_told, U:no_access, U:concealed, a registered lie or unreleased clue. No character has amnesia. |
| IC-13 | No supernatural revelation directly announces the final answer. | `forbidden_elements` item 3 | F-12 and EV-10 show footprints only; CL-10 and CL-11 require tread matching and record comparison. |
| IC-14 | No puzzle requires external astronomical data or specialist knowledge. | `forbidden_elements` item 4 | The Orra Star is fictional; the chart proof uses ink, date, closed shutter and confession, not star tables. |
| IC-15 | No graphic violence. | `forbidden_elements` item 5 | Death is a fall; CL-01 and CL-02 describe a body and a head wound clinically; no gore. |
| IC-16 | Exactly one clearly stated supernatural rule. | `special_requirements` clause 1 | F-12 is the only supernatural rule; host §1.2 and §2 state it; no other phenomenon exists. |
| IC-17 | Demonstrate the rule's limits before any deduction depends on it. | `special_requirements` clause 2 | EV-10 at 22:05 in ST-01; CL-10 (the 21:40 trace) opens in ST-02. |
| IC-18 | Two distinct obtainable evidence routes to the main conclusion. | `special_requirements` clause 3 | Route A: CL-10 + CL-11 + CL-12; Route B: CL-04 + CL-05 + CL-06 + CL-07 + CL-08. Both in solution. |
| IC-19 | Neither route depends on DM-only facts. | `special_requirements` clause 4 | All Route A and Route B clues are public or trade, with release triggers in host §4; solution cites only obtainable clues. |
| IC-20 | Six characters each have individually adjudicable personal objectives and a meaningful contribution. | `special_requirements` clause 5 | OBJ-01–OBJ-12; each character has one primary and one secondary; settlement table §7.3; contributions in host §2 and booklets. |
| IC-21 | At least two reachable endings. | `special_requirements` clause 6 | END-01–END-04, all reachable by T/F combinations. |
| IC-22 | Explicit DM rules for simultaneous or conflicting ending triggers. | `special_requirements` clause 7 | Host §7.1–§7.2: distinct priorities 1–4, lowest priority wins, T/F rows mutually exclusive, END-04 unconditional fallback. |
| IC-23 | Central truth fixed across all endings. | `special_requirements` clause 8 | All four END rows share F-01–F-12; closing points vary consequences only. |
| IC-24 | Fit rounds, final accusation and adjudication into 120 minutes. | `special_requirements` clause 9 | ST-01–ST-05 total 100 minutes; ST-05 contains final accusation; 10 minutes briefing and 10 minutes adjudication. |

## 0.3 Stage 0 gate

| Check | Result | Evidence |
|---|---|---|
| Required fields present | PASS | `theme_items`, `players` present. |
| Unknown fields | PASS | None. |
| Duplicates | PASS | None. |
| Invalid values | PASS | `players` = 6; `difficulty` = hard; `supernatural` = true; `playtime_minutes` = 120. |
| Theme set exactly 9 | PASS | Running Track; Star Chart; Forgiveness. |
| Playtime feasibility | PASS | 100 stage minutes + 20 reserved = 120. |
| Constraints coexist | PASS | No conflict between exclusions and special requirements; the single supernatural rule is a footprint trace, not a revelation, time travel or external-data puzzle. |

# Stage 1 — Canonical Facts Table (CFT)

**Game:** The Keeper's Trace  
**CFT version:** 1.0 (frozen)  
**Pass date:** 2026-12-18  
**Status:** Frozen after V1–V16 all PASS. No prose was written before this freeze.

## §4 Global Facts (GF)

| fact_id | field | value | source |
|---|---|---|---|
| F-01 | `central_truth` | Nadia Okoro latched the observatory storm shutter from outside at 21:38, trapping the sedated Elias Ward on the gallery; he fell from the gallery stair at 21:40 and died. | design |
| F-02 | `responsible_party` | C4 (Nadia Okoro) | design |
| F-03 | `responsible_party_type` | person | design |
| F-04 | `affected_target` | Elias Ward, keeper of Orra Light; died at the foot of the outside gallery stair. | design |
| F-05 | `motive` | Nadia wanted to stop Elias publishing the meridian chart, whose 2020 entry was falsified to conceal his role in Tomas Reed's death. | design |
| F-06 | `method` | Nadia latched the gallery shutter from outside, trapping Elias on the open gallery; he tried to climb down the outside stair and fell. | design |
| F-07 | `incident_time` | Friday, 14 November 2025, 21:40. | design |
| F-08 | `incident_location` | The outside gallery stair of the Orra Light Observatory, above the north bend of the running track. | design |
| F-09 | `chart_falsification` | Elias falsified the meridian chart's 2020 entry to place himself at the telescope at 21:30 on the night Tomas Reed died. | design |
| F-10 | `gate_log_falsification` | Elias falsified the 2020 gate log to record the north gate as locked on the night Tomas Reed died. | design |
| F-11 | `sedative` | Selene Hart gave Elias Ward a sedative in tea at 21:15, at his request. | design |
| F-12 | `keepers_trace` | During an active storm, the chapel storm bell causes the east straight's wet clay to show the last twelve footprints of the last person who ran the circuit before the bell. | design |

## §5 Events (EV)

| event_id | scope | event_time | event_location | participants | observable_action | observable_by | establishes | branch_effect |
|---|---|---|---|---|---|---|---|---|
| EV-01 | backstory | 2020-11-14 21:20 | Star Chart Room | Elias Ward (NPC), C1 | Elias inks a 21:30 meridian-chart entry while Mara Voss holds the lamp; the storm shutter is closed. | C1 | F-09 | — |
| EV-02 | backstory | 2020-11-14 21:30 | Keeper's Study | Elias Ward (NPC), C1 | Elias dictates a gate-log line; Mara Voss types "north gate locked 20:00" and initials the page. | C1 | F-10 | — |
| EV-03 | backstory | 2020-11-14 21:45 | North storm gate and cliff path | Tomas Reed (NPC) | Tomas Reed runs through the unchained north gate and falls on the wet cliff path. | none | F-10 | — |
| EV-04 | backstory | 2020-11-14 22:30 | Chapel | Elias Ward (NPC), C5 | Elias kneels at the chapel rail and speaks to Rowan Pike for six minutes. | C5 | F-10 | — |
| EV-05 | backstory | 2025-11-14 21:15 | Keeper's Study | C3, Elias Ward (NPC) | Selene Hart stirs a small brown bottle into a cup of tea and hands it to Elias Ward. | C3 | F-11 | — |
| EV-06 | backstory | 2025-11-14 21:25 | Star Chart Room and chapel | C4 | Nadia Okoro studies the 2020 chart entry, rolls the meridian chart, and hides it in the chapel bell-rope locker. | C4 | F-05, F-09 | — |
| EV-07 | backstory | 2025-11-14 21:38 | Observatory gallery | C4, Elias Ward (NPC) | Nadia Okoro pulls the gallery shutter closed and throws the outside bolt; Elias Ward steps onto the outside stair and falls. | C4 | F-01, F-06 | — |
| EV-08 | backstory | 2025-11-14 21:40 | East straight of the running track | C6 | The storm bell sounds; twelve footprints appear on the east straight and fade within a minute; Bea Lin watches from the south gate. | C6 | F-12, F-07 | — |
| EV-09 | in_game | 2025-11-14 22:00 | Foot of the gallery stair | C1, C2, C3, C4, C5, C6 | Bea Lin opens the track gate and sees Elias Ward at the foot of the gallery stair; she calls the others. | public | F-04, F-08 | Suspicion state; body location fixed. |
| EV-10 | in_game | 2025-11-14 22:05 | Chapel and east straight | C1, C2, C3, C4, C5, C6 | Rowan Pike rings the storm bell; twelve footprints appear on the east straight and fade within a minute. | public | F-12 | Players learn the rule's limits; trust in Rowan. |
| EV-11 | in_game | 2025-11-14 23:10 | Keeper's House common room | C2, C1, C3, C4, C5, C6 | Jonah Reed lays a yellowed 2020 gate-log page on the table; the typed "locked" line is overwritten by hand. | public | F-10 | Disclosure; suspicion of Mara. |
| EV-12 | in_game | 2025-11-14 23:15 | Chapel | C5, C1, C2, C3, C4, C6 | Rowan Pike states that Elias Ward confessed to falsifying the 2020 gate log. | public | F-10 | Disclosure; seal broken. |
| EV-13 | in_game | 2025-11-14 23:20 | Chapel bell-rope locker | C6, C1, C2, C3, C4, C5 | Bea Lin pulls a rolled meridian chart from the bell-rope locker; a corner is torn. | public | F-09 | Item ownership; chart recovered. |
| EV-14 | in_game | 2025-11-14 23:00 | Nadia Okoro's room | C1, C2, C3, C4, C5, C6 | Mara Voss holds up a pair of wet running shoes from Nadia Okoro's room; the soles are red with track clay. | public | F-06, F-02 | Suspicion of Nadia. |

## §6 Characters (C) and Relationships (REL)

### 6.1 Character registry

| character_id | name | public_identity | one_line_role | role_tag | objective_ids | secret_ids |
|---|---|---|---|---|---|---|
| C1 | Dr. Mara Voss | Acting director of Orra Light; keeps the observatory keys and records. | Holds the observatory keys and the official record. | authority | OBJ-01, OBJ-02 | SEC-01, SEC-02 |
| C2 | Jonah Reed | Caretaker of the running circuit and generator; Tomas Reed's older brother. | Keeps the track and the gate log; wants the truth about his brother. | witness | OBJ-03, OBJ-04 | SEC-03, SEC-04 |
| C3 | Dr. Selene Hart | Retreat physician; runs the first-aid station and the medical cabinet. | Controls the medical cabinet and the sedative. | authority | OBJ-05, OBJ-06 | SEC-05, SEC-06 |
| C4 | Nadia Okoro | Guest illustrator; Tomas Reed's fiancée. | Is illustrating the retreat's star chart and has the most to forgive. | suspect | OBJ-07, OBJ-08 | SEC-07, SEC-08 |
| C5 | Rowan Pike | Chaplain of Orra Light; rings the storm bell and keeps the chapel. | Hears confessions and rings the bell that shows the track. | authority | OBJ-09, OBJ-10 | SEC-09, SEC-10 |
| C6 | Beatrice "Bea" Lin | Cook and quartermaster; a keen runner. | Feeds everyone and saw the track at 21:40. | witness | OBJ-11, OBJ-12 | SEC-11, SEC-12 |

### 6.2 Relationship edges (6 × 5 = 30)

| from | to | public_relation | true_relation | knows_true_nature | tension |
|---|---|---|---|---|---|
| C1 | C2 | Elias's deputy and the track caretaker | Mara suspects Jonah took the 2020 log page | yes | the archive key Jonah used two days ago |
| C1 | C3 | colleagues at the retreat | Mara knows Selene signed the 2020 death certificate | yes | the 2020 certificate Selene signed |
| C1 | C4 | host and guest illustrator | Mara knows Nadia has been asking about the 2020 chart entry | yes | the 2020 chart entry Nadia requested |
| C1 | C5 | director and chaplain | [withheld until CL-14] | no | the chapel accounts Rowan has not shown her |
| C1 | C6 | director and cook | Mara relies on Bea's kitchen log for the evening timeline | yes | the kitchen log's missing 21:40 entry |
| C2 | C1 | caretaker and acting director | [withheld until CL-13] | no | the archive key Mara keeps on her ring |
| C2 | C3 | old acquaintances | Jonah blames Selene for signing the 2020 certificate | yes | the certificate Selene signed without noting the gate |
| C2 | C4 | Tomas's brother and fiancée | Jonah and Nadia have not spoken since the funeral | yes | the promise Jonah made to Nadia to find the truth |
| C2 | C5 | caretaker and chaplain | [withheld until CL-14] | no | the chapel visit Elias made in 2020 |
| C2 | C6 | caretaker and cook | Jonah knows Bea runs the track at night | yes | the north gate Bea leaves unlatched on her runs |
| C3 | C1 | physician and acting director | [withheld until CL-14] | no | the 2020 death certificate Selene signed |
| C3 | C2 | physician and caretaker | Selene knows Jonah blames her for the 2020 certificate | yes | the certificate |
| C3 | C4 | physician and guest | [withheld until CL-03] | no | the tea tray Selene carried at 21:15 |
| C3 | C5 | physician and chaplain | Selene told Rowan about Elias's heart condition | yes | the sedative she asked Rowan not to mention |
| C3 | C6 | physician and cook | [withheld until CL-10] | no | the first-aid kit Bea borrowed at 21:50 |
| C4 | C1 | guest and acting director | [withheld until CL-13] | no | the 2020 chart entry Mara guarded |
| C4 | C2 | Tomas's fiancée and brother | Nadia has avoided Jonah since the funeral | yes | the promise she made to Tomas to find out what happened |
| C4 | C3 | guest and physician | [withheld until CL-03] | no | the tea cup Nadia saw in Elias's study |
| C4 | C5 | penitent and chaplain | Nadia told Rowan at 20:50 that she would confront Elias | yes | the seal Rowan keeps |
| C4 | C6 | guest and cook | Nadia borrowed Bea's spare running shoes | yes | the loaner shoes Nadia has not returned |
| C5 | C1 | chaplain and director | Rowan knows Mara typed the false log | yes | the seal of confession |
| C5 | C2 | chaplain and caretaker | [withheld until CL-13] | no | the question Jonah asked about the 2020 log |
| C5 | C3 | chaplain and physician | Rowan knows Selene gave Elias a sedative | yes | the sedative Selene asked him to keep quiet |
| C5 | C4 | chaplain and guest | Rowan told Nadia at 20:50 that Elias would be alone | yes | the counsel he gave her |
| C5 | C6 | chaplain and cook | [withheld until CL-10] | no | the bell rope Bea found loose |
| C6 | C1 | cook and director | Bea knows Mara's key cabinet was unlocked at 21:00 | yes | the key cabinet Bea saw open |
| C6 | C2 | cook and caretaker | Bea knows Jonah has been sleeping in the generator shed | yes | the generator log Bea keeps |
| C6 | C3 | cook and physician | Bea knows Selene carried a tea tray to Elias at 21:15 | yes | the tea tray |
| C6 | C4 | cook and guest | Bea lent Nadia her spare running shoes | yes | the loaner shoes |
| C6 | C5 | cook and chaplain | Bea knows Rowan rang the 22:05 bell to test the trace | yes | the bell rope Bea found loose |

## §7 Secrets (SEC)

| secret_id | holder | content | secret_type | kept_from | exposure_consequence | revealed_at | protects |
|---|---|---|---|---|---|---|---|
| SEC-01 | C1 | Mara typed the false 2020 gate-log entry at Elias's dictation. | actively_hidden | public | Mara loses her post and the archive; the false log becomes public evidence. | ST-04 | F-10 |
| SEC-02 | C1 | Mara saw Elias ink the false 2020 chart entry with the storm shutter closed. | actively_hidden | public | Mara is seen as an accomplice to the chart fraud. | ST-05 | F-09 |
| SEC-03 | C2 | Jonah took the original 2020 gate-log page from the archive two days ago. | actively_hidden | public | Jonah looks like a thief and the page is challenged as evidence. | ST-04 | F-10 |
| SEC-04 | C2 | Jonah's pocket recorder captured Nadia saying "You will not publish that chart" at 21:20. | actively_hidden | public | Jonah is seen as spying and the recording is challenged. | ST-02 | F-05 |
| SEC-05 | C3 | Selene gave Elias a sedative at 21:15 and did not record it. | actively_hidden | public | Selene faces a malpractice inquiry and her license is at risk. | ST-02 | L-03 |
| SEC-06 | C3 | Selene signed Tomas Reed's 2020 death certificate without noting the unlocked gate. | actively_hidden | public | Selene's license and reputation are damaged. | ST-04 | F-10 |
| SEC-07 | C4 | Nadia latched the gallery shutter from outside at 21:38. | actively_hidden | public | Nadia is charged with causing Elias's death. | ST-05 | F-01 |
| SEC-08 | C4 | Nadia removed the meridian chart and hid it in the chapel bell-rope locker. | actively_hidden | public | Nadia is placed in the Star Chart Room and the chapel. | ST-04 | F-09 |
| SEC-09 | C5 | Rowan heard Elias confess in 2020 that he had falsified the gate log. | actively_hidden | public | Rowan breaks the seal of confession and looks complicit. | ST-04 | F-10 |
| SEC-10 | C5 | Rowan told Nadia at 20:50 that Elias would be alone in the Star Chart Room after 21:00. | actively_hidden | public | Rowan looks like he enabled the confrontation. | ST-03 | F-01 |
| SEC-11 | C6 | Bea was on the east straight at 21:40 and saw the trace; she first said she was in the kitchen. | actively_hidden | public | Bea looks negligent and her testimony is challenged. | ST-02 | L-04 |
| SEC-12 | C6 | Bea left the north gate unlatched from 21:20 to 21:30 during her run. | actively_hidden | public | Bea is blamed for the open gate and loses her job. | ST-03 | L-04 |

## §8 Deception Register (L)

| lie_id | speaker | claim | truth_ref | intent | first_told | exposed_by | believed_by |
|---|---|---|---|---|---|---|---|
| L-01 | C4 | I was in my room from 21:20. I saw nothing. | F-06 | protect_self | ST-01 | CL-10, CL-12, CL-05 | C1, C3 |
| L-02 | C1 | The 2020 gate log was never altered; I only filed what Elias wrote. | F-10 | protect_self | ST-01 | CL-13, CL-14 | C3, C6 |
| L-03 | C3 | I gave Elias nothing but his usual heart tea at 21:15. | F-11 | protect_self | ST-01 | CL-03, CL-02 | C1, C6 |
| L-04 | C6 | I stayed in the kitchen from 21:20 until I found the body. | F-12 | protect_self | ST-01 | CL-11, CL-10 | C1, C4 |
| L-05 | C4 | The chart was already gone when I left the Star Chart Room at 21:10. | F-09 | protect_self | ST-02 | CL-07, CL-08 | C3 |

## §9 Objectives (OBJ)

| objective_id | holder | text | priority | success_criteria | judged_at | conflicts_with |
|---|---|---|---|---|---|---|
| OBJ-01 | C1 | At ST-05, fewer than two players publicly state that Nadia latched the gallery shutter. | primary | The DM counts the public statements recorded at ST-05; achieved if the count is 0 or 1, unmet if 2 or more. A skipped checkpoint is recorded as zero statements and treated as held. | ST-05 | OBJ-03, OBJ-11 |
| OBJ-02 | C1 | By ST-04, the meridian chart is back in the observatory archive. | secondary | The DM records the chart's location at the end of ST-04; achieved if it is in the archive, unmet if it is in the chapel locker or elsewhere, or if the checkpoint is skipped. | ST-04 | OBJ-08 |
| OBJ-03 | C2 | At ST-05, at least two players publicly state that Nadia latched the gallery shutter. | primary | The DM counts the public statements recorded at ST-05; achieved if the count is 2 or more, unmet if 0 or 1 or if the checkpoint is skipped. | ST-05 | OBJ-01, OBJ-05, OBJ-07, OBJ-09 |
| OBJ-04 | C2 | By ST-04, Jonah has publicly shown the original 2020 gate-log page to at least one other player. | secondary | The DM records whether Jonah displayed the page to a named player by the end of ST-04; achieved if yes, unmet if not shown or if the checkpoint is skipped. | ST-04 | — |
| OBJ-05 | C3 | At ST-05, fewer than two players publicly state that Nadia latched the gallery shutter. | primary | The DM counts the public statements recorded at ST-05; achieved if the count is 0 or 1, unmet if 2 or more. A skipped checkpoint is recorded as zero statements and treated as held. | ST-05 | OBJ-03, OBJ-11 |
| OBJ-06 | C3 | By ST-04, the sedative vial is back in the medical cabinet. | secondary | The DM records the vial's location at the end of ST-04; achieved if it is in the medical cabinet, unmet if it is in Elias's study or elsewhere, or if the checkpoint is skipped. | ST-04 | — |
| OBJ-07 | C4 | At ST-05, fewer than two players publicly state that Nadia latched the gallery shutter. | primary | The DM counts the public statements recorded at ST-05; achieved if the count is 0 or 1, unmet if 2 or more. A skipped checkpoint is recorded as zero statements and treated as held. | ST-05 | OBJ-03, OBJ-11 |
| OBJ-08 | C4 | By ST-04, the meridian chart is out of the observatory archive. | secondary | The DM records the chart's location at the end of ST-04; achieved if it is not in the archive, unmet if it is in the archive or if the checkpoint is skipped. | ST-04 | OBJ-02 |
| OBJ-09 | C5 | At ST-05, fewer than two players publicly state that Nadia latched the gallery shutter. | primary | The DM counts the public statements recorded at ST-05; achieved if the count is 0 or 1, unmet if 2 or more. A skipped checkpoint is recorded as zero statements and treated as held. | ST-05 | OBJ-03, OBJ-11 |
| OBJ-10 | C5 | At ST-05, at least two characters have publicly forgiven someone for a wrong connected to the 2020 death. | secondary | The DM records public forgiveness statements at ST-05; achieved if at least two named characters each forgive a named person for a wrong connected to the 2020 death or the cover-up, unmet if fewer than two or if the checkpoint is skipped. | ST-05 | — |
| OBJ-11 | C6 | At ST-05, at least two players publicly state that Nadia latched the gallery shutter. | primary | The DM counts the public statements recorded at ST-05; achieved if the count is 2 or more, unmet if 0 or 1 or if the checkpoint is skipped. | ST-05 | OBJ-01, OBJ-05, OBJ-07, OBJ-09 |
| OBJ-12 | C6 | At ST-05, no player publicly accuses Bea Lin of leaving the north gate unlatched in 2020. | secondary | The DM records public accusations at ST-05; achieved if no player names Bea as responsible for the 2020 gate, unmet if any player does or if the checkpoint is skipped. | ST-05 | — |

## §10 Clues (CL)

### 10.1 Identity and release

| clue_id | clue_name | carrier_type | available_at_stage | trigger_condition | accessible_to | supports_fact |
|---|---|---|---|---|---|---|
| CL-01 | Body at the Gallery Stair | scene | ST-01 | public examination of the body at the foot of the stair | public | F-04, F-07, F-08 |
| CL-02 | Selene's First Examination | testimony | ST-01 | ask Selene Hart at the body | public | F-04, F-07, F-11 |
| CL-03 | Sedative Vial and Tea Cup | object | ST-02 | search Elias Ward's study | public | F-11 |
| CL-04 | Key Cabinet Log | record | ST-02 | read the key cabinet log in the observatory office | public | F-02, F-06 |
| CL-05 | Missing Shutter Key | object | ST-03 | search Nadia Okoro's coat in the cloakroom | public | F-02, F-06 |
| CL-06 | Torn Chart Corner | scene | ST-02 | inspect the gallery stair rail | public | F-06, F-09 |
| CL-07 | Hidden Meridian Chart | object | ST-04 | search the chapel bell-rope locker | public | F-05, F-09 |
| CL-08 | Nadia's Notebook | record | ST-03 | search Nadia Okoro's room | public | F-05 |
| CL-09 | Jonah's Recording | testimony | ST-02 | ask Jonah Reed about the argument he heard | public | F-05 |
| CL-10 | Bea's Trace Testimony | testimony | ST-02 | ask Bea Lin what she saw on the east straight at 21:40 | public | F-01, F-02, F-06, F-07 |
| CL-11 | Muddy Tread Rubbing | object | ST-03 | ask Bea Lin for the rubbing she made | requires trade | F-01, F-02, F-06 |
| CL-12 | Loaner Shoes | object | ST-03 | search Nadia Okoro's room | public | F-01, F-02, F-06 |
| CL-13 | Original Gate Log Page | record | ST-04 | ask Jonah Reed to show the page he took | public | F-10 |
| CL-14 | Elias's Confession | testimony | ST-05 | ask Rowan Pike what Elias confessed in 2020 | public | F-05, F-10 |
| CL-15 | Nadia's Kitchen Note | record | ST-03 | read the note pinned to the kitchen board | public | OBJ-07 |
| CL-16 | Storm Bell Clock Log | record | ST-01 | read the chapel storm clock log | public | F-07 |

### 10.2 Quality and function

| clue_id | reliability | if_false | is_red_herring | herring_compatibility | cross_check_with | fallback_clue_id | essential | observable_layer |
|---|---|---|---|---|---|---|---|---|
| CL-01 | reliable | — | no | — | CL-02 | CL-02 | yes | Elias Ward lies at the foot of the outside gallery stair, rain-soaked. The gallery shutter above is closed; its outside bolt is thrown. |
| CL-02 | incomplete | — | no | — | CL-03 | CL-01 | yes | Selene says the body is cold, the pulse absent, and a head wound is visible; she estimates death between 21:35 and 21:45. |
| CL-03 | incomplete | — | no | — | CL-02 | — | no | A brown dropper bottle labeled "heart drops" stands beside a cold cup of tea; the bottle is half empty and dated 14 November. |
| CL-04 | reliable | — | no | — | CL-05 | CL-05 | yes | The cabinet log shows "chart room key" signed out by N. Okoro at 21:05 and returned at 21:50; the "shutter key" hook is empty. |
| CL-05 | reliable | — | no | — | CL-04 | CL-04 | yes | A brass key stamped "GALLERY SHUTTER" is sewn into the lining of Nadia Okoro's coat; the key is scratched along one edge. |
| CL-06 | misleading | — | yes | The fragment lies on the gallery stair, suggesting Elias carried the chart during his fall; the chart was taken at 21:25 and the corner caught on the stair rail as Nadia descended. | CL-07, CL-08 | CL-07 | yes | A torn corner of heavy chart paper is caught on the gallery stair rail; it shows part of a 2020 star position and a red ink stain. |
| CL-07 | reliable | — | no | — | CL-06, CL-08 | CL-14 | yes | A rolled meridian chart lies behind the bell rope; its 2020 entry is inked over an older line, and a torn corner matches the stair fragment. |
| CL-08 | reliable | — | no | — | CL-09, CL-14 | CL-09 | yes | A notebook page reads: "He will publish the 2020 chart as his own. I will stop him tonight. I will not let Tomas disappear twice." |
| CL-09 | incomplete | — | no | — | CL-08 | CL-08 | yes | Jonah plays a short recording: Nadia's voice says "You will not publish that chart"; a man's voice answers "It is already at the printer." |
| CL-10 | reliable | — | no | — | CL-11, CL-12 | CL-11 | yes | Bea says that at the 21:40 bell she saw twelve prints on the east straight, heading north to the gallery stair, and that Nadia came in wet at 21:45. |
| CL-11 | reliable | — | no | — | CL-12, CL-10 | CL-12 | yes | A folded sheet of star-chart paper bears a muddy print with a zigzag tread, size small; Bea says she pressed it onto the 21:40 print. |
| CL-12 | reliable | — | no | — | CL-11 | CL-11 | yes | A pair of wet running shoes sits by Nadia's bed; the soles are red with track clay and carry a zigzag tread, size 39. |
| CL-13 | reliable | — | no | — | CL-14 | — | no | A yellowed 2020 gate-log page shows "north gate locked 20:00" typed over a handwritten "unlatched"; the margin bears Elias Ward's initials. |
| CL-14 | reliable | — | no | — | CL-13 | CL-07 | yes | Rowan says Elias confessed that he left the north gate unlatched and falsified the log, and that the 2020 chart entry was made later to cover it. |
| CL-15 | deliberately_false | Nadia wrote it at 21:50 to support her alibi; L-01. | yes | It places Nadia in her room from 21:20, but the note was written after the fall and the trace and wet shoes place her on the track. | CL-10, CL-12 | — | no | A handwritten note on the kitchen board reads: "I was in my room from 21:20. I saw nothing. — N." The ink is still wet. |
| CL-16 | reliable | — | no | — | CL-01 | CL-01 | yes | The chapel clock log records the high-water bell at 21:40 and a manual ring at 22:05; both entries are initialed by R. Pike. |

## §11 Stages (ST)

| stage_id | stage_goal | duration_minutes | opens_clues | opens_events | end_condition |
|---|---|---|---|---|---|
| ST-01 | Open the case: body, first statements, and the storm-bell demonstration that fixes the trace rule. | 20 | CL-01, CL-02, CL-16 | EV-09, EV-10 | Every player has stated where they were at 21:40 and named one detail they saw at the body. |
| ST-02 | First search and testimony: the study, key cabinet, gallery stair, and Bea's account of the trace. | 25 | CL-03, CL-04, CL-06, CL-09, CL-10 | — | The key cabinet log and Bea's trace account have been read aloud, and at least one player has asked who held the shutter key. |
| ST-03 | Room searches: the kitchen note, the rubbing, the shoes, and Nadia's notebook. | 20 | CL-05, CL-08, CL-11, CL-12, CL-15 | EV-14 | The shoes and one of the two tread records (rubbing or print) have been compared in public. |
| ST-04 | The 2020 file: gate-log page, confession, hidden chart, and the location of the chart at the archive checkpoint. | 20 | CL-07, CL-13 | EV-11, EV-12, EV-13 | The 2020 log page and the hidden chart have been shown, and the archive checkpoint has been recorded. |
| ST-05 | Final accusation and settlement: each player names one suspect with one supporting clue; the DM records T and F. | 15 | CL-14 | — | Every player has named one suspect and one supporting clue; the DM has recorded the counts for T and F. |

## §12 Endings (END)

| ending_id | name | priority | trigger_conditions | resolved_objectives | winner_ids | closing_points |
|---|---|---|---|---|---|---|
| END-01 | The Shutter, Named | 1 | ST-05 checkpoint held AND T = yes (at least two players publicly state Nadia latched the gallery shutter) AND F = yes (at least two characters publicly forgive someone for a wrong connected to the 2020 death). If a required record is absent, treat the test as not met. | OBJ-01–OBJ-12 | C2, C6 | - Nadia is publicly named as the person who latched the shutter; she admits she closed it but says she did not push him.<br>- The group also records public forgiveness; Rowan's call for peace is heard even though his primary objective failed.<br>- The chart and the 2020 log page are sealed as evidence; the storm keeps the police away until dawn.<br>- Mara, Selene and Rowan face the consequences of the 2020 cover-up; Jonah and Bea are vindicated. |
| END-02 | The Shutter, Named, No Peace | 2 | ST-05 checkpoint held AND T = yes AND F = no. If the F record is absent, treat F as no. | OBJ-01–OBJ-12 | C2, C6 | - Nadia is publicly named; she admits the latch but denies pushing Elias.<br>- No public forgiveness is recorded; Jonah and Nadia leave the chapel apart.<br>- The 2020 log page and the hidden chart are entered as evidence; the retreat closes.<br>- Mara, Selene and Rowan are left to answer for the cover-up without any shared act of repair. |
| END-03 | The Keeper's Silence | 3 | ST-05 checkpoint held AND T = no AND F = yes. | OBJ-01–OBJ-12 | C1, C3, C4, C5 | - Fewer than two players publicly name Nadia; the death is recorded as an accident caused by the storm.<br>- The group records public forgiveness; Rowan's primary objective succeeds and the seal of confession is kept.<br>- The chart is returned to the archive; the 2020 log page is sealed.<br>- Nadia keeps her freedom and her secret; Jonah does not get the public truth he wanted. |
| END-04 | The Storm Closes | 4 | Unconditional — matches every remaining state. | OBJ-01–OBJ-12 | C1, C3, C4, C5 | - No public accusation of Nadia is recorded and no public forgiveness is spoken.<br>- The death is entered as an accident; the storm closes the island until morning.<br>- Nadia leaves with the chart's secret intact; Jonah leaves without the public truth.<br>- Mara, Selene, Nadia and Rowan keep their primary objectives; no one wins on the public record. |

## §13 Knowledge Matrix (opening snapshot)

| fact_id | C1 | C2 | C3 | C4 | C5 | C6 |
|---|---|---|---|---|---|---|
| F-01 | I:CL-05 | I:CL-10 | I:CL-10 | K:EV-07 | I:CL-10 | I:CL-11 |
| F-02 | I:CL-05 | I:CL-10 | I:CL-10 | K:EV-07 | I:CL-10 | I:CL-11 |
| F-03 | U:no_access | U:no_access | U:no_access | K:EV-07 | U:no_access | U:no_access |
| F-04 | K:EV-09 | K:EV-09 | K:EV-09 | K:EV-09 | K:EV-09 | K:EV-09 |
| F-05 | U:not_told | I:CL-09 | U:not_told | K:EV-06 | U:not_told | U:no_access |
| F-06 | I:CL-05 | I:CL-10 | I:CL-10 | K:EV-07 | I:CL-10 | I:CL-11 |
| F-07 | I:CL-16 | I:CL-16 | I:CL-16 | K:EV-07 | I:CL-16 | K:EV-08 |
| F-08 | K:EV-09 | K:EV-09 | K:EV-09 | K:EV-09 | K:EV-09 | K:EV-09 |
| F-09 | K:EV-01 | U:no_access | U:no_access | K:EV-06 | U:not_told | U:no_access |
| F-10 | K:EV-02 | I:CL-13 | I:CL-13 | U:no_access | K:EV-04 | U:not_told |
| F-11 | U:no_access | U:no_access | K:EV-05 | U:no_access | U:not_told | U:no_access |
| F-12 | K:public | K:public | K:public | K:public | K:public | K:public |
| L-01 | U:not_told | U:not_told | U:not_told | K:L-01 | U:not_told | U:not_told |
| L-02 | K:L-02 | U:not_told | U:not_told | U:not_told | U:not_told | U:not_told |
| L-03 | U:not_told | U:not_told | K:L-03 | U:not_told | U:not_told | U:not_told |
| L-04 | U:not_told | U:not_told | U:not_told | U:not_told | U:not_told | K:L-04 |
| L-05 | U:not_told | U:not_told | U:not_told | K:L-05 | U:not_told | U:not_told |

Opening transition notes: at ST-01 the speakers make L-01, L-02, L-03 and L-04; listeners who hear them move to K:L-nn. At ST-02 Nadia makes L-05; listeners move to K:L-05. At ST-02 the 22:05 demonstration has already occurred (EV-10), so all players have seen the rule's limits before CL-10 is used.

## §14 Theme Anchors (TA)

| theme_item | structural_role | carried_by_field | is_structural | use_notes |
|---|---|---|---|---|
| Running Track | timeline | F-07, F-12, CL-10 | yes | The 21:40 bell and the trace fix the timeline; the east straight carries the supernatural rule and Bea's testimony. |
| Star Chart | clue system | F-05, F-09, CL-07 | yes | The falsified 2020 chart entry is the motive; the hidden chart is the physical evidence in the chapel locker. |
| Forgiveness | motive and endings | OBJ-10.success_criteria, END-01.trigger_conditions, END-03.trigger_conditions | yes | Nadia's refusal to forgive and Rowan's public forgiveness test shape the endings; the theme is adjudicated by F and closing points. |

## §15 Input Echo and Constraint Map (IN)

| input_field | value | enforced_in | verified_by |
|---|---|---|---|
| `theme_items` | Running Track; Star Chart; Forgiveness | TA | all three present; at least two structural |
| `players` | 6 | C registry | character count equals value |
| `setting` | A remote island astronomy retreat with an outdoor running circuit, temporarily isolated during a storm. The setting permits a limited supernatural phenomenon but otherwise follows consistent physical rules. | F-08, EV locations | every location fits the setting |
| `genre` | speculative mystery and interpersonal drama | F-01, tone of cards | no genre contradiction |
| `tone` | Unsettling, emotionally serious and tense, with moments of empathy rather than horror spectacle. | card_text, host narration | no comic/gore mismatch |
| `difficulty` | hard | clue count, cross-check depth | solvable at the stated level |
| `supernatural` | true | F-12 | method matches the flag |
| `playtime_minutes` | 120 | ST durations | sum ≤ value |
| `forbidden_elements` | time travel or retrospective alteration of established facts; amnesia as a convenient explanation for missing information; a supernatural revelation that directly announces the final answer; puzzles requiring external astronomical data or specialist knowledge; graphic violence | all documents | each item absent, one check per item |
| `special_requirements` | Use exactly one clearly stated supernatural rule and demonstrate its limits to players before any deduction depends on it. Provide two distinct obtainable evidence routes to the main conclusion, with neither route depending on DM-only facts. Give all six characters individually adjudicable personal objectives and a meaningful contribution, include at least two reachable endings, and give the DM explicit rules for simultaneous or conflicting ending triggers. Keep the central truth fixed across all endings and fit the intended rounds, final accusation and adjudication into 120 minutes. | named design element per clause | requirement-by-requirement check |

## §16 Facts Digest (re-inject verbatim at every stage)

```
TRUTH: F-01 Nadia Okoro latched the gallery shutter at 21:38, trapping the sedated Elias Ward; he fell at 21:40 and died.
PARTY: F-02 C4 Nadia Okoro (person); TARGET: F-04 Elias Ward, keeper, dead at the gallery stair.
MOTIVE: F-05 Nadia wanted to stop Elias publishing the meridian chart, whose 2020 entry was falsified to hide his role in Tomas Reed's death.
METHOD: F-06 Nadia latched the shutter from outside; Elias tried to climb down and fell.
TIME/PLACE: F-07 Friday 14 Nov 2025, 21:40 / F-08 outside gallery stair, above the north bend of the running track.
TIMELINE: EV-01 2020-11-14 21:20 Elias inks false chart entry (C1 sees); EV-02 2020 21:30 Mara types false gate log; EV-03 2020 21:45 Tomas falls at unlatched north gate; EV-04 2020 22:30 Elias confesses to Rowan; EV-05 2025 21:15 Selene gives Elias sedative; EV-06 2025 21:25 Nadia studies 2020 chart, hides chart; EV-07 2025 21:38 Nadia latches shutter, Elias falls; EV-08 2025 21:40 trace appears, Bea sees; EV-09 22:00 body found; EV-10 22:05 bell demo; EV-11 23:10 gate page; EV-12 23:15 confession; EV-13 23:20 chart found; EV-14 23:00 shoes found.
KNOWLEDGE: C1 knows F-09,F-10; C2 I F-01,F-02,F-06,F-05,F-10; C3 knows F-11, I F-10; C4 knows F-01,F-02,F-03,F-05,F-06,F-07,F-09; C5 knows F-10; C6 knows F-07; F-12 public; F-04,F-08 public.
CLUES: CL-01 (ST-01, public, F-04/07/08); CL-02 (ST-01, public, F-04/07/11); CL-16 (ST-01, public, F-07); CL-03 (ST-02, public, F-11); CL-04 (ST-02, public, F-02/06); CL-06 (ST-02, public, F-06/09, misleading); CL-09 (ST-02, public, F-05); CL-10 (ST-02, public, F-01/02/06/07); CL-05 (ST-03, public, F-02/06); CL-08 (ST-03, public, F-05); CL-11 (ST-03, trade, F-01/02/06); CL-12 (ST-03, public, F-01/02/06); CL-15 (ST-03, public, OBJ-07, deliberately false); CL-07 (ST-04, public, F-05/09); CL-13 (ST-04, public, F-10); CL-14 (ST-05, public, F-05/10).
LIES: L-01 C4 alibi, exposed by CL-10/CL-12; L-02 C1 log claim, CL-13/CL-14; L-03 C3 tea claim, CL-03/CL-02; L-04 C6 kitchen claim, CL-11/CL-10; L-05 C4 chart claim, CL-07/CL-08.
ENDINGS: END-01 T&F -> C2,C6; END-02 T&¬F -> C2,C6; END-03 ¬T&F -> C1,C3,C4,C5; END-04 fallback -> C1,C3,C4,C5.
```

## §17 Pre-prose Validation Gates V1–V16

| gate | condition | result | evidence |
|---|---|---|---|
| V1 | exactly one `F-01`; no second truth anywhere | PASS | F-01 is the only `central_truth` row; F-02–F-12 are supporting facts. No other row asserts a second cause. |
| V2 | `F-01` entailed by `F-02…F-08` | PASS | F-02 C4; F-03 person; F-04 Elias dead; F-05 motive; F-06 latch/fall; F-07 21:40; F-08 gallery stair. F-01 follows. |
| V3 | backstory events form a strict total order | PASS | EV-01 21:20 < EV-02 21:30 < EV-03 21:45 < EV-04 22:30 (2020) < EV-05 21:15 < EV-06 21:25 < EV-07 21:38 < EV-08 21:40 (2025). |
| V4 | every participant can physically be at every event location in time | PASS | EV-01/02 C1 at Star Chart Room then Keeper's Study, 10 minutes apart; EV-05 C3 at Keeper's Study; EV-06 C4 at Star Chart Room then chapel; EV-07 C4 at gallery; EV-08 C6 at east straight. No simultaneous conflict. |
| V5 | every character has ≥1 event, ≥1 secret, ≥1 primary objective; relationship edges complete | PASS | C1–C6 appear in EV-01–EV-14; SEC-01–SEC-12; OBJ-01/03/05/07/09/11 primary; 30 REL rows. |
| V6 | every secret names what it protects | PASS | SEC-01 F-10; SEC-02 F-09; SEC-03 F-10; SEC-04 F-05; SEC-05 L-03; SEC-06 F-10; SEC-07 F-01; SEC-08 F-09; SEC-09 F-10; SEC-10 F-01; SEC-11 L-04; SEC-12 L-04. |
| V7 | every deliberate falsehood resolves to an `L` row with an obtainable exposure path | PASS | L-01 CL-10/CL-12/CL-05; L-02 CL-13/CL-14; L-03 CL-03/CL-02; L-04 CL-11/CL-10; L-05 CL-07/CL-08. |
| V8 | every objective has a recorded-evidence test, valid checkpoint and result in every terminal state | PASS | OBJ-01–OBJ-12: ST-04 or ST-05; binary counts/locations; skipped checkpoint handled; T/F determine ending and primary outcomes. |
| V9 | 3–5 stages, durations within playtime | PASS | ST-01–ST-05; 20+25+20+20+15 = 100 ≤ 120. |
| V10 | every clue supports a fact or objective; `observable_layer` is interpretation-free | PASS | CL-01–CL-16 supports F/OBJ; each observable_layer is sensory only; no causal or judgment words. |
| V11 | every essential clue has a fallback and two access paths | PASS | CL-01/02, CL-04/05, CL-06/07, CL-07/14, CL-08/09, CL-10/11, CL-11/12, CL-16/01; carrier or accessible_to routes differ. |
| V12 | each clue opens in exactly one stage and each stage opens at least one clue | PASS | ST-01: CL-01/02/16; ST-02: CL-03/04/06/09/10; ST-03: CL-05/08/11/12/15; ST-04: CL-07/13; ST-05: CL-14. |
| V13 | opening K/U/I cells and later transitions meet §13 source, timing and audience rules | PASS | Matrix uses K:EV for pre-play observation, K:public for F-12, I with named clue, U with reason; L rows only for speakers at opening; transitions noted for ST-01/ST-02. |
| V14 | 2–4 reachable endings share F-01–F-08; observable triggers, unique priority, fallback; settlement and winners follow §9/§12 | PASS | END-01–END-04; priorities 1–4; T/F triggers; END-04 unconditional; winner_ids match primary policy; settlement table 12 rows. |
| V15 | at least two theme anchors are structural and cite real fields | PASS | TA Running Track, Star Chart, Forgiveness all `yes`; fields F-07, F-12, CL-10, F-05, F-09, CL-07, OBJ-10, END-01, END-03. |
| V16 | every input field and every forbidden element is mapped and checked | PASS | IN has 10 rows; IC-01–IC-24 map every field, exclusion and special clause. |

**Gate rule:** all sixteen passed before Stage 2 prose. Pass date recorded in the header: 2026-12-18.

## §18 Change log

| date | id | change | reason | documents regenerated |
|---|---|---|---|---|
| 2026-12-18 | — | Initial freeze | Stage 1 completion | None (pre-prose) |

# Stage 2 — Generation Planning and Fact Allocation

The §16 digest is re-injected verbatim for this stage. The full CFT above remains authoritative; this section maps every planned document to the CFT rows it uses and to its audience.

## 2.1 Document allocation

| Document | CFT rows used | Audience | Notes |
|---|---|---|---|
| Host guide | F-01–F-12, EV-01–EV-14, C1–C6, REL, SEC-01–SEC-12, L-01–L-05, OBJ-01–OBJ-12, CL-01–CL-16, ST-01–ST-05, END-01–END-04, K matrix, TA, IN | DM only | Contains the full opening matrix, release schedule, events, endings, winner rule and settlement. |
| Booklet C1 | C1, outgoing REL from C1, SEC-01/02, OBJ-01/02, C1 column of K, permitted F-09/F-10 private facts | Player C1 only | Opening public: F-04/F-08/F-12; holder-only: F-09/F-10, L-02; later: F-01/02/06/07 and L-01/03/04/05. |
| Booklet C2 | C2, outgoing REL from C2, SEC-03/04, OBJ-03/04, C2 column of K, page and recording evidence | Player C2 only | Opening public: F-04/F-08/F-12; holder-only: page/recording secrets; later: F-01/02/05/06/07/10. |
| Booklet C3 | C3, outgoing REL from C3, SEC-05/06, OBJ-05/06, C3 column of K, F-11 | Player C3 only | Opening public: F-04/F-08/F-12; holder-only: F-11, L-03; later: F-01/02/06/07; F-10 inferable via CL-13. |
| Booklet C4 | C4, outgoing REL from C4, SEC-07/08, OBJ-07/08, C4 column of K, permitted partial truth | Player C4 only | Opening public: F-04/F-08/F-12; holder-only: F-01/02/03/05/06/07/09, L-01/L-05; later: F-10/11 and L-02/03/04. |
| Booklet C5 | C5, outgoing REL from C5, SEC-09/10, OBJ-09/10, C5 column of K, F-10 | Player C5 only | Opening public: F-04/F-08/F-12; holder-only: F-10; later: F-01/02/06/07. |
| Booklet C6 | C6, outgoing REL from C6, SEC-11/12, OBJ-11/12, C6 column of K, F-07 | Player C6 only | Opening public: F-04/F-08/F-12; holder-only: F-07, L-04; later: F-01/02/06 and F-05/09/10/11. |
| Clue cards | CL-01–CL-16 `observable_layer` and `card_text` | Players receive `card_text` only; DM keeps metadata | No `essential`, `fallback_clue_id`, `cross_check_with`, `L-nn` or `if_false` on player cards. |
| Clue system list | CL-01–CL-16 full rows | DM only | Register for release, coverage and QA. |
| Final solution | F-01–F-12, EV-01–EV-14, L-01–L-05, CL-01–CL-16, ST-01–ST-05, OBJ-01–OBJ-12, END-01–END-04 | DM only | Proof, routes, deception resolution, red herrings, endings. |

## 2.2 Booklet opening public, holder-only and later information

| Booklet | Opening public (K:public / public EV) | Holder-only at opening | Later information (after release or disclosure) |
|---|---|---|---|
| C1 | F-04, F-08, F-12; the body at the stair | F-09, F-10, L-02, SEC-01, SEC-02 | F-01/02/06 via CL-05; F-07 via CL-16; L-01/03/04/05 when spoken; F-05 via CL-08/CL-14. |
| C2 | F-04, F-08, F-12; the body at the stair | SEC-03, SEC-04; the page and the recorder | F-01/02/06 via CL-10; F-05 via CL-09; F-07 via CL-16; F-10 via CL-13. |
| C3 | F-04, F-08, F-12; the body at the stair | F-11, L-03, SEC-05, SEC-06 | F-01/02/06 via CL-10; F-07 via CL-16; F-10 via CL-14. |
| C4 | F-04, F-08, F-12; the body at the stair | F-01, F-02, F-03, F-05, F-06, F-07, F-09, L-01, L-05, SEC-07, SEC-08 | F-10 via CL-13; F-11 via CL-03; L-02/03/04 when spoken. |
| C5 | F-04, F-08, F-12; the body at the stair | F-10, SEC-09, SEC-10 | F-01/02/06 via CL-10; F-07 via CL-16. |
| C6 | F-04, F-08, F-12; the body at the stair | F-07, L-04, SEC-11, SEC-12 | F-01/02/06 via CL-11; F-05/09/10/11 as released. |

## 2.3 Clue allocation and evidence outline

| clue_id | stage | supporting EV / L / F / OBJ | acquisition route | cross-check / fallback |
|---|---|---|---|---|
| CL-01 | ST-01 | EV-09; F-04, F-07, F-08 | public body examination | CL-02 / CL-02 |
| CL-02 | ST-01 | EV-09, EV-05; F-04, F-07, F-11 | ask Selene at the body | CL-03 / CL-01 |
| CL-03 | ST-02 | EV-05; F-11 | search Elias's study | CL-02 / — |
| CL-04 | ST-02 | EV-02, EV-07; F-02, F-06 | read key cabinet log | CL-05 / CL-05 |
| CL-05 | ST-03 | EV-14; F-02, F-06 | search Nadia's coat | CL-04 / CL-04 |
| CL-06 | ST-02 | EV-06, EV-07; F-06, F-09 | inspect gallery stair rail | CL-07, CL-08 / CL-07 |
| CL-07 | ST-04 | EV-06, EV-13; F-05, F-09 | search chapel bell-rope locker | CL-06, CL-08 / CL-14 |
| CL-08 | ST-03 | EV-06; F-05 | search Nadia's room | CL-09, CL-14 / CL-09 |
| CL-09 | ST-02 | EV-06; F-05 | ask Jonah about the argument | CL-08 / CL-08 |
| CL-10 | ST-02 | EV-08, EV-10; F-01, F-02, F-06, F-07 | ask Bea after the 22:05 demonstration | CL-11, CL-12 / CL-11 |
| CL-11 | ST-03 | EV-08; F-01, F-02, F-06 | trade with Bea | CL-12, CL-10 / CL-12 |
| CL-12 | ST-03 | EV-14; F-01, F-02, F-06 | search Nadia's room | CL-11 / CL-11 |
| CL-13 | ST-04 | EV-02, EV-11; F-10 | ask Jonah to show the page | CL-14 / — |
| CL-14 | ST-05 | EV-04, EV-12; F-05, F-10 | ask Rowan at ST-05 | CL-13 / CL-07 |
| CL-15 | ST-03 | L-01; OBJ-07 | read kitchen board | CL-10, CL-12 / — |
| CL-16 | ST-01 | EV-08; F-07 | read chapel clock log | CL-01 / CL-01 |

## 2.4 Host release, transition and settlement mapping

| Host section | Records used | Audience / use |
|---|---|---|
| §1.1–§1.2 | F-01–F-12 | DM truth; copied verbatim. |
| §1.3 | K matrix | DM opening snapshot; updated only on recorded receipt, observation or disclosure. |
| §1.5 | L-01–L-05 | DM deception register; preserve claims, let exposure follow clues. |
| §2 | EV-09, EV-10; public rule | Starting situation and the one supernatural rule. |
| §3 | ST-01–ST-05 | Pacing; opens_clues and opens_events. |
| §4 | CL-01–CL-16 | Release schedule; actual receipt recorded per character. |
| §5 | EV-01–EV-14 | Backstory and in-game triggers. |
| §7.1–§7.2 | END-01–END-04; OBJ-01–OBJ-12 | Ending selection, priority, T/F tests, winner policy. |
| §7.3 | OBJ-01–OBJ-12 | Settlement at ST-04/ST-05 and announcement. |

## 2.5 Solution deduction outline

| Deduction | Conclusion | Clue IDs | Acquisition route |
|---|---|---|---|
| D1 | Elias died at the gallery stair at 21:40. | CL-01, CL-02, CL-16, CL-10 | Body, Selene, clock log, Bea. |
| D2 | The gallery shutter was latched from outside. | CL-01, CL-04, CL-05 | Body scene, key log, key in coat. |
| D3 | Nadia held the shutter key. | CL-04, CL-05 | Key log and coat search. |
| D4 | Nadia was the last runner before the 21:40 bell. | CL-10, CL-11, CL-12 | Bea's account, rubbing, shoes. |
| D5 | Nadia removed the meridian chart. | CL-06, CL-07, CL-08 | Stair fragment, chapel locker, notebook. |
| D6 | Nadia's motive was to stop the falsified chart. | CL-07, CL-08, CL-09, CL-14 | Chart, notebook, recording, confession. |
| D7 | Elias falsified the 2020 gate log and left the gate unlatched. | CL-13, CL-14 | Original page, confession. |
| D8 | The sedative explains Elias's drowsiness but not the latch. | CL-02, CL-03, EV-05 | Examination, vial, Selene's act. |
| D9 | Each lie is exposed by its scheduled clues. | L-01–L-05; CL sets | See §8 and solution. |
| D10 | Endings follow T/F and winner policy. | OBJ-01/03/05/07/09/11; END-01–END-04 | ST-05 count and priority. |

## 2.6 Stage 2 gate

| Check | Result | Evidence |
|---|---|---|
| Every document has a CFT source | PASS | §2.1 maps all six booklets, cards, host guide and solution to F/EV/C/SEC/OBJ/CL/ST/END rows. |
| Every booklet distinguishes public, holder-only and later information | PASS | §2.2. |
| Every clue links to ST, EV, F/OBJ and acquisition route | PASS | §2.3. |
| Host release, transition and settlement records mapped | PASS | §2.4. |
| Solution deductions cite clues and acquisition routes | PASS | §2.5. |
| Drafting failure rule | Not triggered | No fact gap or conflict found in the frozen CFT. |

# Stage 3 — Character Booklets

One booklet per seat. Each booklet follows the character-booklet template; opening knowledge is the holder's own column of §13. No booklet contains the text of F-01; C4 carries only her permitted partial understanding.

## Booklet C1 — Dr. Mara Voss

### 0. Identity

- `character_id`: C1
- `player_seat`: 1
- `public_title`: Dr. Voss
- `one_line_role`: Holds the observatory keys and the official record.

### 1. Public identity

Acting director of Orra Light, responsible for the observatory, its keys, and its records. I have kept the retreat running since Elias Ward's health declined.

### 2. Background

I was in the observatory office when Bea called us to the gallery stair. I have managed the retreat's records since 2019. Tonight I checked the key cabinet and the storm log.

### 3. Relationships

| target_id | public_relation | true_relation | knows_true_nature | tension |
|---|---|---|---|---|
| C2 | Elias's deputy and the track caretaker | Mara suspects Jonah took the 2020 log page | yes | the archive key Jonah used two days ago |
| C3 | colleagues at the retreat | Mara knows Selene signed the 2020 death certificate | yes | the 2020 certificate Selene signed |
| C4 | host and guest illustrator | Mara knows Nadia has been asking about the 2020 chart entry | yes | the 2020 chart entry Nadia requested |
| C5 | director and chaplain | [withheld until CL-14] | no | the chapel accounts Rowan has not shown her |
| C6 | director and cook | Mara relies on Bea's kitchen log for the evening timeline | yes | the kitchen log's missing 21:40 entry |

### 4. Private information

| fact_id | content | others_know | disclosure_value |
|---|---|---|---|
| F-10 | I typed the 2020 gate-log entry that says the north gate was locked at 20:00; Elias dictated it. | C5 | harmful |
| F-09 | I saw Elias ink the 2020 meridian-chart entry while the storm shutter was closed. | C4 | harmful |

### 5. Secrets

| secret_id | content | secret_type | kept_from | exposure_consequence | revealed_at | protects |
|---|---|---|---|---|---|---|
| SEC-01 | Mara typed the false 2020 gate-log entry at Elias's dictation. | actively_hidden | public | Mara loses her post and the archive; the false log becomes public evidence. | ST-04 | F-10 |
| SEC-02 | Mara saw Elias ink the false 2020 chart entry with the storm shutter closed. | actively_hidden | public | Mara is seen as an accomplice to the chart fraud. | ST-05 | F-09 |

### 6. Objectives

| objective_id | text | priority | success_criteria | judged_at | conflicts_with |
|---|---|---|---|---|---|
| OBJ-01 | At ST-05, fewer than two players publicly state that Nadia latched the gallery shutter. | primary | The DM counts the public statements recorded at ST-05; achieved if the count is 0 or 1, unmet if 2 or more. A skipped checkpoint is recorded as zero statements and treated as held. | ST-05 | OBJ-03, OBJ-11 |
| OBJ-02 | By ST-04, the meridian chart is back in the observatory archive. | secondary | The DM records the chart's location at the end of ST-04; achieved if it is in the archive, unmet if it is in the chapel locker or elsewhere, or if the checkpoint is skipped. | ST-04 | OBJ-08 |

### 7. Knowledge boundary

#### 7.1 `known[]`

| fact_id | how_learned | certainty |
|---|---|---|
| F-04 | K:EV-09 | confirmed |
| F-08 | K:EV-09 | confirmed |
| F-09 | K:EV-01 | confirmed |
| F-10 | K:EV-02 | confirmed |
| F-12 | K:public | confirmed |
| L-02 | K:L-02 | confirmed |

#### 7.2 `unknown[]`

| fact_id | why_unknown |
|---|---|
| F-03 | U:no_access |
| F-05 | U:not_told |
| F-11 | U:no_access |
| L-01 | U:not_told |
| L-03 | U:not_told |
| L-04 | U:not_told |
| L-05 | U:not_told |

#### 7.3 `knowable_by_inference[]`

| fact_id | inference_chain | needs_evidence |
|---|---|---|
| F-01 | If the missing shutter key is in Nadia's coat, she had the means to throw the gallery bolt; the public scene shows the bolt was thrown from outside. | I:CL-05 |
| F-02 | The key log, the missing key and the thrown bolt point to the person who held the key; Nadia signed out the chart-room ring at 21:05. | I:CL-05 |
| F-06 | The bolt was thrown from outside; the person holding the missing shutter key could have closed the gallery shutter. | I:CL-05 |
| F-07 | The chapel clock log records the high-water bell at 21:40; the body was found after that bell. | I:CL-16 |

### 8. Must conceal

| fact_id | from_whom | if_exposed |
|---|---|---|
| F-10 | public | Mara loses her post and the archive; the false log becomes public evidence. |
| F-09 | public | Mara is seen as an accomplice to the chart fraud. |

### 9. Reasons to interact

| target_id | reason | urgency |
|---|---|---|
| C2 | He keeps the track and the gate; ask what he saw at the north bend and whether the gate was open. | opening |
| C3 | She examined the body; ask for the time of death and what she found on him. | opening |
| C4 | She has been asking about the 2020 chart entry; ask why she wanted it. | midgame |
| C5 | He rang the 22:05 bell; ask what the trace showed and what he knows about the 2020 file. | midgame |
| C6 | She found the body and keeps the kitchen log; ask what she saw and when. | opening |

### 10. Alibi

Omitted: Mara's whereabouts are not disputed by a specific clue; she was in the observatory office and the key cabinet log places her there.

### 11. Opening line

I keep the keys and the records; ask me what was logged and when.

---

## Booklet C2 — Jonah Reed

### 0. Identity

- `character_id`: C2
- `player_seat`: 2
- `public_title`: Jonah
- `one_line_role`: Keeps the track and the gate log; wants the truth about his brother.

### 1. Public identity

Caretaker of the running circuit and the generator. I am Tomas Reed's older brother; I returned to Orra Light for the anniversary.

### 2. Background

I was checking the generator when Bea called us. I have kept the track and the gate since I arrived. Five years ago Tomas died on the north bend during a storm.

### 3. Relationships

| target_id | public_relation | true_relation | knows_true_nature | tension |
|---|---|---|---|---|
| C1 | caretaker and acting director | [withheld until CL-13] | no | the archive key Mara keeps on her ring |
| C3 | old acquaintances | Jonah blames Selene for signing the 2020 certificate | yes | the certificate Selene signed without noting the gate |
| C4 | Tomas's brother and fiancée | Jonah and Nadia have not spoken since the funeral | yes | the promise Jonah made to Nadia to find the truth |
| C5 | caretaker and chaplain | [withheld until CL-14] | no | the chapel visit Elias made in 2020 |
| C6 | caretaker and cook | Jonah knows Bea runs the track at night | yes | the north gate Bea leaves unlatched on her runs |

### 4. Private information

| fact_id | content | others_know | disclosure_value |
|---|---|---|---|
| F-10 | I hold a yellowed 2020 gate-log page that does not match the official entry. | C1, C5 | favourable |
| F-05 | I have a pocket recording from the corridor at 21:20; I have not played it for anyone. | C4 | favourable |

### 5. Secrets

| secret_id | content | secret_type | kept_from | exposure_consequence | revealed_at | protects |
|---|---|---|---|---|---|---|
| SEC-03 | Jonah took the original 2020 gate-log page from the archive two days ago. | actively_hidden | public | Jonah looks like a thief and the page is challenged as evidence. | ST-04 | F-10 |
| SEC-04 | Jonah's pocket recorder captured Nadia saying "You will not publish that chart" at 21:20. | actively_hidden | public | Jonah is seen as spying and the recording is challenged. | ST-02 | F-05 |

### 6. Objectives

| objective_id | text | priority | success_criteria | judged_at | conflicts_with |
|---|---|---|---|---|---|
| OBJ-03 | At ST-05, at least two players publicly state that Nadia latched the gallery shutter. | primary | The DM counts the public statements recorded at ST-05; achieved if the count is 2 or more, unmet if 0 or 1 or if the checkpoint is skipped. | ST-05 | OBJ-01, OBJ-05, OBJ-07, OBJ-09 |
| OBJ-04 | By ST-04, Jonah has publicly shown the original 2020 gate-log page to at least one other player. | secondary | The DM records whether Jonah displayed the page to a named player by the end of ST-04; achieved if yes, unmet if not shown or if the checkpoint is skipped. | ST-04 | — |

### 7. Knowledge boundary

#### 7.1 `known[]`

| fact_id | how_learned | certainty |
|---|---|---|
| F-04 | K:EV-09 | confirmed |
| F-08 | K:EV-09 | confirmed |
| F-12 | K:public | confirmed |

#### 7.2 `unknown[]`

| fact_id | why_unknown |
|---|---|
| F-03 | U:no_access |
| F-09 | U:no_access |
| F-11 | U:no_access |
| L-01 | U:not_told |
| L-02 | U:not_told |
| L-03 | U:not_told |
| L-04 | U:not_told |
| L-05 | U:not_told |

#### 7.3 `knowable_by_inference[]`

| fact_id | inference_chain | needs_evidence |
|---|---|---|
| F-01 | If Bea saw prints heading to the gallery stair at the 21:40 bell and the shoes match, the runner was at the shutter when Elias fell. | I:CL-10 |
| F-02 | The runner's tread and the key log point to the person who held the shutter key; Nadia signed out the chart-room ring. | I:CL-10 |
| F-05 | My recording has Nadia saying "You will not publish that chart"; the chart is the 2020 meridian chart Elias guarded. | I:CL-09 |
| F-06 | The trace places a runner at the gallery stair; the bolt was thrown from outside. | I:CL-10 |
| F-07 | The chapel clock log records the high-water bell at 21:40. | I:CL-16 |
| F-10 | My yellowed page has "unlatched" under the typed "locked"; the official archive entry says locked. | I:CL-13 |

### 8. Must conceal

| fact_id | from_whom | if_exposed |
|---|---|---|
| F-10 | public | Jonah looks like a thief and the page is challenged as evidence. |
| F-05 | public | Jonah is seen as spying and the recording is challenged. |

### 9. Reasons to interact

| target_id | reason | urgency |
|---|---|---|
| C1 | She keeps the key cabinet and the archive; ask who signed out the shutter key. | opening |
| C3 | She examined Elias; ask what she found and whether he was ill. | opening |
| C4 | She was Tomas's fiancée; ask what she remembers about the 2020 night and the chart. | midgame |
| C5 | He was Elias's chaplain; ask what Elias told him in 2020. | midgame |
| C6 | She was on the track at 21:40; ask what the clay showed. | opening |

### 10. Alibi

Omitted: Jonah was in the generator shed; no clue disputes his position at 21:40.

### 11. Opening line

I keep the track and the gate log. If it happened on the circuit, I can tell you what the ground says.

---

## Booklet C3 — Dr. Selene Hart

### 0. Identity

- `character_id`: C3
- `player_seat`: 3
- `public_title`: Dr. Hart
- `one_line_role`: Controls the medical cabinet and the sedative.

### 1. Public identity

Retreat physician; I run the first-aid station and the medical cabinet at Orra Light.

### 2. Background

I was in the medical room when the body was found. I examined Elias at the stair and have known his heart condition for years. I also signed the 2020 death certificate for Tomas Reed.

### 3. Relationships

| target_id | public_relation | true_relation | knows_true_nature | tension |
|---|---|---|---|---|
| C1 | physician and acting director | [withheld until CL-14] | no | the 2020 death certificate Selene signed |
| C2 | physician and caretaker | Selene knows Jonah blames her for the 2020 certificate | yes | the certificate |
| C4 | physician and guest | [withheld until CL-03] | no | the tea tray Selene carried at 21:15 |
| C5 | physician and chaplain | Selene told Rowan about Elias's heart condition | yes | the sedative she asked Rowan not to mention |
| C6 | physician and cook | [withheld until CL-10] | no | the first-aid kit Bea borrowed at 21:50 |

### 4. Private information

| fact_id | content | others_know | disclosure_value |
|---|---|---|---|
| F-11 | I stirred a sedative into Elias's tea at 21:15 at his request and did not log it. | none | harmful |
| F-10 | I signed Tomas Reed's 2020 death certificate as accidental fall without checking the gate. | C1, C5 | harmful |

### 5. Secrets

| secret_id | content | secret_type | kept_from | exposure_consequence | revealed_at | protects |
|---|---|---|---|---|---|---|
| SEC-05 | Selene gave Elias a sedative at 21:15 and did not record it. | actively_hidden | public | Selene faces a malpractice inquiry and her license is at risk. | ST-02 | L-03 |
| SEC-06 | Selene signed Tomas Reed's 2020 death certificate without noting the unlocked gate. | actively_hidden | public | Selene's license and reputation are damaged. | ST-04 | F-10 |

### 6. Objectives

| objective_id | text | priority | success_criteria | judged_at | conflicts_with |
|---|---|---|---|---|---|
| OBJ-05 | At ST-05, fewer than two players publicly state that Nadia latched the gallery shutter. | primary | The DM counts the public statements recorded at ST-05; achieved if the count is 0 or 1, unmet if 2 or more. A skipped checkpoint is recorded as zero statements and treated as held. | ST-05 | OBJ-03, OBJ-11 |
| OBJ-06 | By ST-04, the sedative vial is back in the medical cabinet. | secondary | The DM records the vial's location at the end of ST-04; achieved if it is in the medical cabinet, unmet if it is in Elias's study or elsewhere, or if the checkpoint is skipped. | ST-04 | — |

### 7. Knowledge boundary

#### 7.1 `known[]`

| fact_id | how_learned | certainty |
|---|---|---|
| F-04 | K:EV-09 | confirmed |
| F-08 | K:EV-09 | confirmed |
| F-11 | K:EV-05 | confirmed |
| F-12 | K:public | confirmed |
| L-03 | K:L-03 | confirmed |

#### 7.2 `unknown[]`

| fact_id | why_unknown |
|---|---|
| F-03 | U:no_access |
| F-05 | U:not_told |
| F-09 | U:no_access |
| L-01 | U:not_told |
| L-02 | U:not_told |
| L-04 | U:not_told |
| L-05 | U:not_told |

#### 7.3 `knowable_by_inference[]`

| fact_id | inference_chain | needs_evidence |
|---|---|---|
| F-01 | If Bea's trace places a runner at the gallery stair and the shoes match, the runner was at the shutter when Elias fell. | I:CL-10 |
| F-02 | The tread and key log point to the person who held the shutter key; Nadia signed out the chart-room ring. | I:CL-10 |
| F-06 | The trace places a runner at the stair; the bolt was thrown from outside. | I:CL-10 |
| F-07 | The chapel clock log records the high-water bell at 21:40. | I:CL-16 |
| F-10 | If I see the original 2020 gate-log page, the typed "locked" over "unlatched" shows the log was altered; I signed the certificate without checking the gate. | I:CL-13 |

### 8. Must conceal

| fact_id | from_whom | if_exposed |
|---|---|---|
| F-11 | public | Selene faces a malpractice inquiry and her license is at risk. |
| F-10 | public | Selene's license and reputation are damaged. |

### 9. Reasons to interact

| target_id | reason | urgency |
|---|---|---|
| C1 | She keeps the key cabinet and the archive; ask who had the shutter key. | opening |
| C2 | He keeps the track; ask whether the north gate was open and when. | midgame |
| C4 | She was near the chart room; ask what she took and why. | midgame |
| C5 | He heard Elias's confession; ask what Elias told him about the gate. | midgame |
| C6 | She found the body and keeps the kitchen log; ask what she saw at 21:40. | opening |

### 10. Alibi

Omitted: Selene was in the medical room; no clue disputes her position at 21:40.

### 11. Opening line

I examine the living and the dead. Ask me what the body says before you ask who did it.

---

## Booklet C4 — Nadia Okoro

### 0. Identity

- `character_id`: C4
- `player_seat`: 4
- `public_title`: Nadia
- `one_line_role`: Is illustrating the retreat's star chart and has the most to forgive.

### 1. Public identity

Guest illustrator at Orra Light; I am redrawing the retreat's meridian chart. I was Tomas Reed's fiancée.

### 2. Background

I came back to finish the chart and to mark the fifth anniversary of Tomas's death. I took the meridian chart to stop the publication. When Elias followed me onto the gallery, I closed the shutter to keep him away from the room. I went down the outside stair; I heard him fall.

### 3. Relationships

| target_id | public_relation | true_relation | knows_true_nature | tension |
|---|---|---|---|---|
| C1 | guest and acting director | [withheld until CL-13] | no | the 2020 chart entry Mara guarded |
| C2 | Tomas's fiancée and brother | Nadia has avoided Jonah since the funeral | yes | the promise she made to Tomas to find out what happened |
| C3 | guest and physician | [withheld until CL-03] | no | the tea cup Nadia saw in Elias's study |
| C5 | penitent and chaplain | Nadia told Rowan at 20:50 that she would confront Elias | yes | the seal Rowan keeps |
| C6 | guest and cook | Nadia borrowed Bea's spare running shoes | yes | the loaner shoes Nadia has not returned |

### 4. Private information

| fact_id | content | others_know | disclosure_value |
|---|---|---|---|
| F-06 | I closed the gallery shutter on Elias and went down the outside stair. I did not push him. | none | harmful |
| F-05 | I took the meridian chart because Elias was going to publish the falsified 2020 entry as his own. | none | harmful |
| F-09 | I studied the 2020 chart entry; the ink and the closed shutter show it was made later. | C1 | harmful |

### 5. Secrets

| secret_id | content | secret_type | kept_from | exposure_consequence | revealed_at | protects |
|---|---|---|---|---|---|---|
| SEC-07 | Nadia latched the gallery shutter from outside at 21:38. | actively_hidden | public | Nadia is charged with causing Elias's death. | ST-05 | F-01 |
| SEC-08 | Nadia removed the meridian chart and hid it in the chapel bell-rope locker. | actively_hidden | public | Nadia is placed in the Star Chart Room and the chapel. | ST-04 | F-09 |

### 6. Objectives

| objective_id | text | priority | success_criteria | judged_at | conflicts_with |
|---|---|---|---|---|---|
| OBJ-07 | At ST-05, fewer than two players publicly state that Nadia latched the gallery shutter. | primary | The DM counts the public statements recorded at ST-05; achieved if the count is 0 or 1, unmet if 2 or more. A skipped checkpoint is recorded as zero statements and treated as held. | ST-05 | OBJ-03, OBJ-11 |
| OBJ-08 | By ST-04, the meridian chart is out of the observatory archive. | secondary | The DM records the chart's location at the end of ST-04; achieved if it is not in the archive, unmet if it is in the archive or if the checkpoint is skipped. | ST-04 | OBJ-02 |

### 7. Knowledge boundary

#### 7.1 `known[]`

| fact_id | how_learned | certainty |
|---|---|---|
| F-01 | K:EV-07 | confirmed |
| F-02 | K:EV-07 | confirmed |
| F-03 | K:EV-07 | confirmed |
| F-04 | K:EV-09 | confirmed |
| F-05 | K:EV-06 | confirmed |
| F-06 | K:EV-07 | confirmed |
| F-07 | K:EV-07 | confirmed |
| F-08 | K:EV-09 | confirmed |
| F-09 | K:EV-06 | confirmed |
| F-12 | K:public | confirmed |
| L-01 | K:L-01 | confirmed |
| L-05 | K:L-05 | confirmed |

#### 7.2 `unknown[]`

| fact_id | why_unknown |
|---|---|
| F-10 | U:no_access |
| F-11 | U:no_access |
| L-02 | U:not_told |
| L-03 | U:not_told |
| L-04 | U:not_told |

#### 7.3 `knowable_by_inference[]`

| fact_id | inference_chain | needs_evidence |
|---|---|---|
| — | None at opening: every fact I can reach is already in `known[]` or `unknown[]`. | — |

### 8. Must conceal

| fact_id | from_whom | if_exposed |
|---|---|---|
| F-01 | public | Nadia is charged with causing Elias's death. |
| F-06 | public | Nadia is charged with causing Elias's death. |
| F-05 | public | Nadia is seen as having a motive to stop Elias. |
| F-09 | public | Nadia is placed in the Star Chart Room and the chapel. |

### 9. Reasons to interact

| target_id | reason | urgency |
|---|---|---|
| C1 | She keeps the keys and records; ask whether the shutter key was signed out. | opening |
| C2 | He has the old gate log; ask what he found in the archive. | midgame |
| C3 | She gave Elias tea; ask what was in it and when. | midgame |
| C5 | He knows Elias's secrets; ask what Elias told him. | midgame |
| C6 | She saw the track; ask what the clay showed at 21:40. | opening |

### 10. Alibi

- `claimed_time`: 21:20–22:00
- `claimed_location`: my room in the bunkhouse
- `claimed_with`: no one
- `is_true`: false
- `if_false_reason`: L-01

### 11. Opening line

I came back to finish a chart. Ask me what the 2020 entry was worth.

---

## Booklet C5 — Rowan Pike

### 0. Identity

- `character_id`: C5
- `player_seat`: 5
- `public_title`: Rowan
- `one_line_role`: Hears confessions and rings the bell that shows the track.

### 1. Public identity

Chaplain of Orra Light; I keep the chapel, ring the storm bell, and hear confessions.

### 2. Background

I rang the storm bell at 22:05 to show the retreat the Keeper's Trace. I have kept the chapel since 2018. In 2020 Elias Ward made a confession to me that I have never repeated.

### 3. Relationships

| target_id | public_relation | true_relation | knows_true_nature | tension |
|---|---|---|---|---|
| C1 | chaplain and director | Rowan knows Mara typed the false log | yes | the seal of confession |
| C2 | chaplain and caretaker | [withheld until CL-13] | no | the question Jonah asked about the 2020 log |
| C3 | chaplain and physician | Rowan knows Selene gave Elias a sedative | yes | the sedative Selene asked him to keep quiet |
| C4 | chaplain and guest | Rowan told Nadia at 20:50 that Elias would be alone | yes | the counsel he gave her |
| C6 | chaplain and cook | [withheld until CL-10] | no | the bell rope Bea found loose |

### 4. Private information

| fact_id | content | others_know | disclosure_value |
|---|---|---|---|
| F-10 | Elias confessed to me in 2020 that he falsified the gate log. | C1 | harmful |
| F-01 | I told Nadia at 20:50 that Elias would be alone in the Star Chart Room after 21:00. I did not know what she would do. | C4 | harmful |

### 5. Secrets

| secret_id | content | secret_type | kept_from | exposure_consequence | revealed_at | protects |
|---|---|---|---|---|---|---|
| SEC-09 | Rowan heard Elias confess in 2020 that he had falsified the gate log. | actively_hidden | public | Rowan breaks the seal of confession and looks complicit. | ST-04 | F-10 |
| SEC-10 | Rowan told Nadia at 20:50 that Elias would be alone in the Star Chart Room after 21:00. | actively_hidden | public | Rowan looks like he enabled the confrontation. | ST-03 | F-01 |

### 6. Objectives

| objective_id | text | priority | success_criteria | judged_at | conflicts_with |
|---|---|---|---|---|---|
| OBJ-09 | At ST-05, fewer than two players publicly state that Nadia latched the gallery shutter. | primary | The DM counts the public statements recorded at ST-05; achieved if the count is 0 or 1, unmet if 2 or more. A skipped checkpoint is recorded as zero statements and treated as held. | ST-05 | OBJ-03, OBJ-11 |
| OBJ-10 | At ST-05, at least two characters have publicly forgiven someone for a wrong connected to the 2020 death. | secondary | The DM records public forgiveness statements at ST-05; achieved if at least two named characters each forgive a named person for a wrong connected to the 2020 death or the cover-up, unmet if fewer than two or if the checkpoint is skipped. | ST-05 | — |

### 7. Knowledge boundary

#### 7.1 `known[]`

| fact_id | how_learned | certainty |
|---|---|---|
| F-04 | K:EV-09 | confirmed |
| F-08 | K:EV-09 | confirmed |
| F-10 | K:EV-04 | confirmed |
| F-12 | K:public | confirmed |

#### 7.2 `unknown[]`

| fact_id | why_unknown |
|---|---|
| F-03 | U:no_access |
| F-05 | U:not_told |
| F-09 | U:not_told |
| F-11 | U:not_told |
| L-01 | U:not_told |
| L-02 | U:not_told |
| L-03 | U:not_told |
| L-04 | U:not_told |
| L-05 | U:not_told |

#### 7.3 `knowable_by_inference[]`

| fact_id | inference_chain | needs_evidence |
|---|---|---|
| F-01 | If Bea's trace places a runner at the gallery stair and the shoes match, the runner was at the shutter when Elias fell. | I:CL-10 |
| F-02 | The tread and key log point to the person who held the shutter key; Nadia signed out the chart-room ring. | I:CL-10 |
| F-06 | The trace places a runner at the stair; the bolt was thrown from outside. | I:CL-10 |
| F-07 | The chapel clock log records the high-water bell at 21:40. | I:CL-16 |

### 8. Must conceal

| fact_id | from_whom | if_exposed |
|---|---|---|
| F-10 | public | Rowan breaks the seal of confession and looks complicit. |
| F-01 | public | Rowan looks like he enabled the confrontation. |

### 9. Reasons to interact

| target_id | reason | urgency |
|---|---|---|
| C1 | She keeps the records; ask who typed the 2020 gate log. | opening |
| C2 | He keeps the gate log; ask what he found in the archive. | midgame |
| C3 | She gave Elias a sedative; ask what she gave him and when. | midgame |
| C4 | She came to me at 20:50; ask what she intended to do. | midgame |
| C6 | She saw the track at 21:40; ask what the trace showed. | opening |

### 10. Alibi

Omitted: Rowan was in the chapel; no clue disputes his position at 21:40.

### 11. Opening line

I keep the chapel and the bell. If you need to speak without being accused, speak to me.

---

## Booklet C6 — Bea Lin

### 0. Identity

- `character_id`: C6
- `player_seat`: 6
- `public_title`: Bea
- `one_line_role`: Feeds everyone and saw the track at 21:40.

### 1. Public identity

Cook and quartermaster at Orra Light; I keep the kitchen and run the track when the storm allows.

### 2. Background

I found Elias at the foot of the stair at 22:00. At the 21:40 bell I was on the east straight and saw twelve prints appear; I made a rubbing of one. I told the others I had stayed in the kitchen.

### 3. Relationships

| target_id | public_relation | true_relation | knows_true_nature | tension |
|---|---|---|---|---|
| C1 | cook and director | Bea knows Mara's key cabinet was unlocked at 21:00 | yes | the key cabinet Bea saw open |
| C2 | cook and caretaker | Bea knows Jonah has been sleeping in the generator shed | yes | the generator log Bea keeps |
| C3 | cook and physician | Bea knows Selene carried a tea tray to Elias at 21:15 | yes | the tea tray |
| C4 | cook and guest | Bea lent Nadia her spare running shoes | yes | the loaner shoes |
| C5 | cook and chaplain | Bea knows Rowan rang the 22:05 bell to test the trace | yes | the bell rope Bea found loose |

### 4. Private information

| fact_id | content | others_know | disclosure_value |
|---|---|---|---|
| F-07 | At the 21:40 bell I saw twelve prints on the east straight heading for the gallery stair. | C4 | favourable |
| F-01 | I made a rubbing of the print; it has a zigzag tread. | C4 | favourable |

### 5. Secrets

| secret_id | content | secret_type | kept_from | exposure_consequence | revealed_at | protects |
|---|---|---|---|---|---|---|
| SEC-11 | Bea was on the east straight at 21:40 and saw the trace; she first said she was in the kitchen. | actively_hidden | public | Bea looks negligent and her testimony is challenged. | ST-02 | L-04 |
| SEC-12 | Bea left the north gate unlatched from 21:20 to 21:30 during her run. | actively_hidden | public | Bea is blamed for the open gate and loses her job. | ST-03 | L-04 |

### 6. Objectives

| objective_id | text | priority | success_criteria | judged_at | conflicts_with |
|---|---|---|---|---|---|
| OBJ-11 | At ST-05, at least two players publicly state that Nadia latched the gallery shutter. | primary | The DM counts the public statements recorded at ST-05; achieved if the count is 2 or more, unmet if 0 or 1 or if the checkpoint is skipped. | ST-05 | OBJ-01, OBJ-05, OBJ-07, OBJ-09 |
| OBJ-12 | At ST-05, no player publicly accuses Bea Lin of leaving the north gate unlatched in 2020. | secondary | The DM records public accusations at ST-05; achieved if no player names Bea as responsible for the 2020 gate, unmet if any player does or if the checkpoint is skipped. | ST-05 | — |

### 7. Knowledge boundary

#### 7.1 `known[]`

| fact_id | how_learned | certainty |
|---|---|---|
| F-04 | K:EV-09 | confirmed |
| F-07 | K:EV-08 | confirmed |
| F-08 | K:EV-09 | confirmed |
| F-12 | K:public | confirmed |
| L-04 | K:L-04 | confirmed |

#### 7.2 `unknown[]`

| fact_id | why_unknown |
|---|---|
| F-03 | U:no_access |
| F-05 | U:no_access |
| F-09 | U:no_access |
| F-10 | U:not_told |
| F-11 | U:no_access |
| L-01 | U:not_told |
| L-02 | U:not_told |
| L-03 | U:not_told |
| L-05 | U:not_told |

#### 7.3 `knowable_by_inference[]`

| fact_id | inference_chain | needs_evidence |
|---|---|---|
| F-01 | My rubbing has a zigzag tread; if the loaner shoes have the same tread, the runner was Nadia. | I:CL-11 |
| F-02 | The rubbing and the shoes connect the runner to Nadia; she signed out the chart-room key. | I:CL-11 |
| F-06 | The prints ended at the gallery stair; the bolt was thrown from outside. | I:CL-11 |

### 8. Must conceal

| fact_id | from_whom | if_exposed |
|---|---|---|
| F-07 | public | Bea looks negligent and her testimony is challenged. |
| F-01 | public | Bea's evidence is challenged and she looks complicit. |

### 9. Reasons to interact

| target_id | reason | urgency |
|---|---|---|
| C1 | She keeps the keys; ask whether the key cabinet was open at 21:00. | opening |
| C2 | He keeps the track and the gate; ask whether the north gate was open. | opening |
| C3 | She gave Elias tea; ask what was in it. | midgame |
| C4 | She borrowed my spare shoes; ask where she wore them. | midgame |
| C5 | He rang the 22:05 bell; ask what the trace is supposed to show. | opening |

### 10. Alibi

- `claimed_time`: 21:20–22:00
- `claimed_location`: the kitchen
- `claimed_with`: no one
- `is_true`: false
- `if_false_reason`: L-04

### 11. Opening line

I feed everyone and I run the track. Ask me what the clay shows after a bell.

---

# Stage 4 — Clue Cards and Clue System List

## 4.1 Clue cards

### CL-01 — Body at the Gallery Stair

| Field | Value |
|---|---|
| `clue_id` | CL-01 |
| `clue_name` | Body at the Gallery Stair |
| `carrier_type` | scene |
| `observable_layer` | Elias Ward lies at the foot of the outside gallery stair, rain-soaked. The gallery shutter above is closed; its outside bolt is thrown. |
| `available_at_stage` | ST-01 |
| `trigger_condition` | public examination of the body at the foot of the stair |
| `accessible_to` | public |
| `supports_fact` | F-04, F-07, F-08 |
| `essential` | yes |
| `reliability` | reliable |
| `if_false` | — |
| `is_red_herring` | no |
| `herring_compatibility` | — |
| `cross_check_with` | CL-02 |
| `fallback_clue_id` | CL-02 |
| `card_text` | Elias Ward lies at the foot of the outside gallery stair. Above him the gallery shutter is closed and its outside bolt is thrown. |

### CL-02 — Selene's First Examination

| Field | Value |
|---|---|
| `clue_id` | CL-02 |
| `clue_name` | Selene's First Examination |
| `carrier_type` | testimony |
| `observable_layer` | Selene says the body is cold, the pulse absent, and a head wound is visible; she estimates death between 21:35 and 21:45. |
| `available_at_stage` | ST-01 |
| `trigger_condition` | ask Selene Hart at the body |
| `accessible_to` | public |
| `supports_fact` | F-04, F-07, F-11 |
| `essential` | yes |
| `reliability` | incomplete |
| `if_false` | — |
| `is_red_herring` | no |
| `herring_compatibility` | — |
| `cross_check_with` | CL-03 |
| `fallback_clue_id` | CL-01 |
| `card_text` | Selene says the body is cold, the pulse absent, and a head wound is visible. She estimates death between 21:35 and 21:45. |

### CL-03 — Sedative Vial and Tea Cup

| Field | Value |
|---|---|
| `clue_id` | CL-03 |
| `clue_name` | Sedative Vial and Tea Cup |
| `carrier_type` | object |
| `observable_layer` | A brown dropper bottle labeled "heart drops" stands beside a cold cup of tea; the bottle is half empty and dated 14 November. |
| `available_at_stage` | ST-02 |
| `trigger_condition` | search Elias Ward's study |
| `accessible_to` | public |
| `supports_fact` | F-11 |
| `essential` | no |
| `reliability` | incomplete |
| `if_false` | — |
| `is_red_herring` | no |
| `herring_compatibility` | — |
| `cross_check_with` | CL-02 |
| `fallback_clue_id` | — |
| `card_text` | A brown dropper bottle labeled "heart drops" stands beside a cold cup of tea. The bottle is half empty and dated 14 November. |

### CL-04 — Key Cabinet Log

| Field | Value |
|---|---|
| `clue_id` | CL-04 |
| `clue_name` | Key Cabinet Log |
| `carrier_type` | record |
| `observable_layer` | The cabinet log shows "chart room key" signed out by N. Okoro at 21:05 and returned at 21:50; the "shutter key" hook is empty. |
| `available_at_stage` | ST-02 |
| `trigger_condition` | read the key cabinet log in the observatory office |
| `accessible_to` | public |
| `supports_fact` | F-02, F-06 |
| `essential` | yes |
| `reliability` | reliable |
| `if_false` | — |
| `is_red_herring` | no |
| `herring_compatibility` | — |
| `cross_check_with` | CL-05 |
| `fallback_clue_id` | CL-05 |
| `card_text` | The key cabinet log shows the chart room key signed out by N. Okoro at 21:05 and returned at 21:50. The shutter key hook is empty. |

### CL-05 — Missing Shutter Key

| Field | Value |
|---|---|
| `clue_id` | CL-05 |
| `clue_name` | Missing Shutter Key |
| `carrier_type` | object |
| `observable_layer` | A brass key stamped "GALLERY SHUTTER" is sewn into the lining of Nadia Okoro's coat; the key is scratched along one edge. |
| `available_at_stage` | ST-03 |
| `trigger_condition` | search Nadia Okoro's coat in the cloakroom |
| `accessible_to` | public |
| `supports_fact` | F-02, F-06 |
| `essential` | yes |
| `reliability` | reliable |
| `if_false` | — |
| `is_red_herring` | no |
| `herring_compatibility` | — |
| `cross_check_with` | CL-04 |
| `fallback_clue_id` | CL-04 |
| `card_text` | A brass key stamped "GALLERY SHUTTER" is sewn into the lining of Nadia Okoro's coat. The key is scratched along one edge. |

### CL-06 — Torn Chart Corner

| Field | Value |
|---|---|
| `clue_id` | CL-06 |
| `clue_name` | Torn Chart Corner |
| `carrier_type` | scene |
| `observable_layer` | A torn corner of heavy chart paper is caught on the gallery stair rail; it shows part of a 2020 star position and a red ink stain. |
| `available_at_stage` | ST-02 |
| `trigger_condition` | inspect the gallery stair rail |
| `accessible_to` | public |
| `supports_fact` | F-06, F-09 |
| `essential` | yes |
| `reliability` | misleading |
| `if_false` | — |
| `is_red_herring` | yes |
| `herring_compatibility` | The fragment lies on the gallery stair, suggesting Elias carried the chart during his fall; the chart was taken at 21:25 and the corner caught on the stair rail as Nadia descended. |
| `cross_check_with` | CL-07, CL-08 |
| `fallback_clue_id` | CL-07 |
| `card_text` | A torn corner of heavy chart paper is caught on the gallery stair rail. It shows part of a 2020 star position and a red ink stain. |

### CL-07 — Hidden Meridian Chart

| Field | Value |
|---|---|
| `clue_id` | CL-07 |
| `clue_name` | Hidden Meridian Chart |
| `carrier_type` | object |
| `observable_layer` | A rolled meridian chart lies behind the bell rope; its 2020 entry is inked over an older line, and a torn corner matches the stair fragment. |
| `available_at_stage` | ST-04 |
| `trigger_condition` | search the chapel bell-rope locker |
| `accessible_to` | public |
| `supports_fact` | F-05, F-09 |
| `essential` | yes |
| `reliability` | reliable |
| `if_false` | — |
| `is_red_herring` | no |
| `herring_compatibility` | — |
| `cross_check_with` | CL-06, CL-08 |
| `fallback_clue_id` | CL-14 |
| `card_text` | A rolled meridian chart lies behind the bell rope. Its 2020 entry is inked over an older line, and a corner is torn away. |

### CL-08 — Nadia's Notebook

| Field | Value |
|---|---|
| `clue_id` | CL-08 |
| `clue_name` | Nadia's Notebook |
| `carrier_type` | record |
| `observable_layer` | A notebook page reads: "He will publish the 2020 chart as his own. I will stop him tonight. I will not let Tomas disappear twice." |
| `available_at_stage` | ST-03 |
| `trigger_condition` | search Nadia Okoro's room |
| `accessible_to` | public |
| `supports_fact` | F-05 |
| `essential` | yes |
| `reliability` | reliable |
| `if_false` | — |
| `is_red_herring` | no |
| `herring_compatibility` | — |
| `cross_check_with` | CL-09, CL-14 |
| `fallback_clue_id` | CL-09 |
| `card_text` | A notebook page reads: "He will publish the 2020 chart as his own. I will stop him tonight. I will not let Tomas disappear twice." |

### CL-09 — Jonah's Recording

| Field | Value |
|---|---|
| `clue_id` | CL-09 |
| `clue_name` | Jonah's Recording |
| `carrier_type` | testimony |
| `observable_layer` | Jonah plays a short recording: Nadia's voice says "You will not publish that chart"; a man's voice answers "It is already at the printer." |
| `available_at_stage` | ST-02 |
| `trigger_condition` | ask Jonah Reed about the argument he heard |
| `accessible_to` | public |
| `supports_fact` | F-05 |
| `essential` | yes |
| `reliability` | incomplete |
| `if_false` | — |
| `is_red_herring` | no |
| `herring_compatibility` | — |
| `cross_check_with` | CL-08 |
| `fallback_clue_id` | CL-08 |
| `card_text` | Jonah plays a short recording: Nadia's voice says "You will not publish that chart"; a man's voice answers "It is already at the printer." |

### CL-10 — Bea's Trace Testimony

| Field | Value |
|---|---|
| `clue_id` | CL-10 |
| `clue_name` | Bea's Trace Testimony |
| `carrier_type` | testimony |
| `observable_layer` | Bea says that at the 21:40 bell she saw twelve prints on the east straight, heading north to the gallery stair, and that Nadia came in wet at 21:45. |
| `available_at_stage` | ST-02 |
| `trigger_condition` | ask Bea Lin what she saw on the east straight at 21:40 |
| `accessible_to` | public |
| `supports_fact` | F-01, F-02, F-06, F-07 |
| `essential` | yes |
| `reliability` | reliable |
| `if_false` | — |
| `is_red_herring` | no |
| `herring_compatibility` | — |
| `cross_check_with` | CL-11, CL-12 |
| `fallback_clue_id` | CL-11 |
| `card_text` | Bea says that at the 21:40 bell she saw twelve prints on the east straight, heading north to the gallery stair. Nadia came in wet at 21:45. |

### CL-11 — Muddy Tread Rubbing

| Field | Value |
|---|---|
| `clue_id` | CL-11 |
| `clue_name` | Muddy Tread Rubbing |
| `carrier_type` | object |
| `observable_layer` | A folded sheet of star-chart paper bears a muddy print with a zigzag tread, size small; Bea says she pressed it onto the 21:40 print. |
| `available_at_stage` | ST-03 |
| `trigger_condition` | ask Bea Lin for the rubbing she made |
| `accessible_to` | requires trade |
| `supports_fact` | F-01, F-02, F-06 |
| `essential` | yes |
| `reliability` | reliable |
| `if_false` | — |
| `is_red_herring` | no |
| `herring_compatibility` | — |
| `cross_check_with` | CL-12, CL-10 |
| `fallback_clue_id` | CL-12 |
| `card_text` | A folded sheet of star-chart paper bears a muddy print with a zigzag tread, size small. Bea says she pressed it onto the 21:40 print. |

### CL-12 — Loaner Shoes

| Field | Value |
|---|---|
| `clue_id` | CL-12 |
| `clue_name` | Loaner Shoes |
| `carrier_type` | object |
| `observable_layer` | A pair of wet running shoes sits by Nadia's bed; the soles are red with track clay and carry a zigzag tread, size 39. |
| `available_at_stage` | ST-03 |
| `trigger_condition` | search Nadia Okoro's room |
| `accessible_to` | public |
| `supports_fact` | F-01, F-02, F-06 |
| `essential` | yes |
| `reliability` | reliable |
| `if_false` | — |
| `is_red_herring` | no |
| `herring_compatibility` | — |
| `cross_check_with` | CL-11 |
| `fallback_clue_id` | CL-11 |
| `card_text` | A pair of wet running shoes sits by Nadia's bed. The soles are red with track clay and carry a zigzag tread, size 39. |

### CL-13 — Original Gate Log Page

| Field | Value |
|---|---|
| `clue_id` | CL-13 |
| `clue_name` | Original Gate Log Page |
| `carrier_type` | record |
| `observable_layer` | A yellowed 2020 gate-log page shows "north gate locked 20:00" typed over a handwritten "unlatched"; the margin bears Elias Ward's initials. |
| `available_at_stage` | ST-04 |
| `trigger_condition` | ask Jonah Reed to show the page he took |
| `accessible_to` | public |
| `supports_fact` | F-10 |
| `essential` | no |
| `reliability` | reliable |
| `if_false` | — |
| `is_red_herring` | no |
| `herring_compatibility` | — |
| `cross_check_with` | CL-14 |
| `fallback_clue_id` | — |
| `card_text` | A yellowed 2020 gate-log page shows "north gate locked 20:00" typed over a handwritten "unlatched". The margin bears Elias Ward's initials. |

### CL-14 — Elias's Confession

| Field | Value |
|---|---|
| `clue_id` | CL-14 |
| `clue_name` | Elias's Confession |
| `carrier_type` | testimony |
| `observable_layer` | Rowan says Elias confessed that he left the north gate unlatched and falsified the log, and that the 2020 chart entry was made later to cover it. |
| `available_at_stage` | ST-05 |
| `trigger_condition` | ask Rowan Pike what Elias confessed in 2020 |
| `accessible_to` | public |
| `supports_fact` | F-05, F-10 |
| `essential` | yes |
| `reliability` | reliable |
| `if_false` | — |
| `is_red_herring` | no |
| `herring_compatibility` | — |
| `cross_check_with` | CL-13 |
| `fallback_clue_id` | CL-07 |
| `card_text` | Rowan says Elias confessed that he left the north gate unlatched and falsified the log. He says the 2020 chart entry was made later to cover it. |

### CL-15 — Nadia's Kitchen Note

| Field | Value |
|---|---|
| `clue_id` | CL-15 |
| `clue_name` | Nadia's Kitchen Note |
| `carrier_type` | record |
| `observable_layer` | A handwritten note on the kitchen board reads: "I was in my room from 21:20. I saw nothing. — N." The ink is still wet. |
| `available_at_stage` | ST-03 |
| `trigger_condition` | read the note pinned to the kitchen board |
| `accessible_to` | public |
| `supports_fact` | OBJ-07 |
| `essential` | no |
| `reliability` | deliberately_false |
| `if_false` | Nadia wrote it at 21:50 to support her alibi; L-01. |
| `is_red_herring` | yes |
| `herring_compatibility` | It places Nadia in her room from 21:20, but the note was written after the fall and the trace and wet shoes place her on the track. |
| `cross_check_with` | CL-10, CL-12 |
| `fallback_clue_id` | — |
| `card_text` | A handwritten note on the kitchen board reads: "I was in my room from 21:20. I saw nothing. — N." The ink is still wet. |

### CL-16 — Storm Bell Clock Log

| Field | Value |
|---|---|
| `clue_id` | CL-16 |
| `clue_name` | Storm Bell Clock Log |
| `carrier_type` | record |
| `observable_layer` | The chapel clock log records the high-water bell at 21:40 and a manual ring at 22:05; both entries are initialed by R. Pike. |
| `available_at_stage` | ST-01 |
| `trigger_condition` | read the chapel storm clock log |
| `accessible_to` | public |
| `supports_fact` | F-07 |
| `essential` | yes |
| `reliability` | reliable |
| `if_false` | — |
| `is_red_herring` | no |
| `herring_compatibility` | — |
| `cross_check_with` | CL-01 |
| `fallback_clue_id` | CL-01 |
| `card_text` | The chapel clock log records the high-water bell at 21:40 and a manual ring at 22:05. Both entries are initialed by R. Pike. |

## 4.2 Clue system list (DM register)

| `clue_id` | `clue_name` | `carrier_type` | `available_at_stage` | `accessible_to` | `supports_fact` | `reliability` | `if_false` | `is_red_herring` | `cross_check_with` | `essential` | `fallback_clue_id` |
|---|---|---|---|---|---|---|---|---|---|---|---|
| CL-01 | Body at the Gallery Stair | scene | ST-01 | public | F-04, F-07, F-08 | reliable | — | no | CL-02 | yes | CL-02 |
| CL-02 | Selene's First Examination | testimony | ST-01 | public | F-04, F-07, F-11 | incomplete | — | no | CL-03 | yes | CL-01 |
| CL-03 | Sedative Vial and Tea Cup | object | ST-02 | public | F-11 | incomplete | — | no | CL-02 | no | — |
| CL-04 | Key Cabinet Log | record | ST-02 | public | F-02, F-06 | reliable | — | no | CL-05 | yes | CL-05 |
| CL-05 | Missing Shutter Key | object | ST-03 | public | F-02, F-06 | reliable | — | no | CL-04 | yes | CL-04 |
| CL-06 | Torn Chart Corner | scene | ST-02 | public | F-06, F-09 | misleading | — | yes | CL-07, CL-08 | yes | CL-07 |
| CL-07 | Hidden Meridian Chart | object | ST-04 | public | F-05, F-09 | reliable | — | no | CL-06, CL-08 | yes | CL-14 |
| CL-08 | Nadia's Notebook | record | ST-03 | public | F-05 | reliable | — | no | CL-09, CL-14 | yes | CL-09 |
| CL-09 | Jonah's Recording | testimony | ST-02 | public | F-05 | incomplete | — | no | CL-08 | yes | CL-08 |
| CL-10 | Bea's Trace Testimony | testimony | ST-02 | public | F-01, F-02, F-06, F-07 | reliable | — | no | CL-11, CL-12 | yes | CL-11 |
| CL-11 | Muddy Tread Rubbing | object | ST-03 | requires trade | F-01, F-02, F-06 | reliable | — | no | CL-12, CL-10 | yes | CL-12 |
| CL-12 | Loaner Shoes | object | ST-03 | public | F-01, F-02, F-06 | reliable | — | no | CL-11 | yes | CL-11 |
| CL-13 | Original Gate Log Page | record | ST-04 | public | F-10 | reliable | — | no | CL-14 | no | — |
| CL-14 | Elias's Confession | testimony | ST-05 | public | F-05, F-10 | reliable | — | no | CL-13 | yes | CL-07 |
| CL-15 | Nadia's Kitchen Note | record | ST-03 | public | OBJ-07 | deliberately_false | Nadia wrote it at 21:50 to support her alibi; L-01. | yes | CL-10, CL-12 | no | — |
| CL-16 | Storm Bell Clock Log | record | ST-01 | public | F-07 | reliable | — | no | CL-01 | yes | CL-01 |

### 4.2.1 System-level checks

| Check | Result | Evidence |
|---|---|---|
| Coverage: every essential fact has a reliable or incomplete clue with a real access path | PASS | F-01 CL-10/CL-11/CL-12; F-02 CL-04/CL-05/CL-10; F-04 CL-01/CL-02; F-05 CL-07/CL-08/CL-09/CL-14; F-06 CL-04/CL-05/CL-06/CL-10/CL-11/CL-12; F-07 CL-01/CL-02/CL-10/CL-16; F-08 CL-01. |
| Redundancy: every essential clue has a fallback and two access paths | PASS | All 13 essential clues list a fallback; routes differ by carrier type or `accessible_to` (e.g., CL-10 testimony vs CL-11 object requires trade; CL-06 scene vs CL-07 object). |
| Distribution: each stage opens at least one clue and each clue opens in exactly one stage | PASS | ST-01 CL-01/02/16; ST-02 CL-03/04/06/09/10; ST-03 CL-05/08/11/12/15; ST-04 CL-07/13; ST-05 CL-14. |
| Discrimination: deliberately_false + misleading ≤ one third and at least one reliable | PASS | CL-06 misleading + CL-15 deliberately_false = 2 of 16; 15 reliable/incomplete clues; CL-01, CL-04, CL-07, CL-08, CL-10, CL-12, CL-13, CL-14, CL-16 fully reliable. |

### 4.2.2 Player-facing rule

Only `card_text` is printed on or read from a card. `essential`, `fallback_clue_id`, `cross_check_with`, `if_false`, `is_red_herring`, `herring_compatibility` and all release metadata stay in this DM section.

# Stage 5 — Host Guide (DM only)

## 0. Cover

- `title`: The Keeper's Trace
- `player_count`: 6
- `playtime_minutes`: 120
- `difficulty`: hard
- `tone`: Unsettling, emotionally serious and tense, with moments of empathy rather than horror spectacle.
- `setting`: A remote island astronomy retreat with an outdoor running circuit, temporarily isolated during a storm. The setting permits a limited supernatural phenomenon but otherwise follows consistent physical rules.
- `genre`: speculative mystery and interpersonal drama
- `supernatural`: true
- `one_line_premise`: Six people isolated by a storm on a remote astronomy island must decide what happened to the keeper at the foot of the observatory stair.

### 0.1 Input echo

| `input_field` | `value` | `enforced_in` | `verified_by` |
|---|---|---|---|
| `theme_items` | Running Track; Star Chart; Forgiveness | TA | all three present; at least two structural |
| `players` | 6 | C registry | character count equals value |
| `setting` | A remote island astronomy retreat with an outdoor running circuit, temporarily isolated during a storm. The setting permits a limited supernatural phenomenon but otherwise follows consistent physical rules. | F-08, EV locations | every location fits the setting |
| `genre` | speculative mystery and interpersonal drama | F-01, tone of cards | no genre contradiction |
| `tone` | Unsettling, emotionally serious and tense, with moments of empathy rather than horror spectacle. | `card_text`, host narration | no comic/gore mismatch |
| `difficulty` | hard | clue count, cross-check depth | solvable at the stated level |
| `supernatural` | true | F-12 | method matches the flag |
| `playtime_minutes` | 120 | ST durations | sum ≤ value |
| `forbidden_elements` | time travel or retrospective alteration of established facts; amnesia as a convenient explanation for missing information; a supernatural revelation that directly announces the final answer; puzzles requiring external astronomical data or specialist knowledge; graphic violence | all documents | one "absent" check per item |
| `special_requirements` | Use exactly one clearly stated supernatural rule and demonstrate its limits to players before any deduction depends on it. Provide two distinct obtainable evidence routes to the main conclusion, with neither route depending on DM-only facts. Give all six characters individually adjudicable personal objectives and a meaningful contribution, include at least two reachable endings, and give the DM explicit rules for simultaneous or conflicting ending triggers. Keep the central truth fixed across all endings and fit the intended rounds, final accusation and adjudication into 120 minutes. | named design element per clause | requirement-by-requirement check |

## 1. DM only: full background and hidden truth

### 1.1 The truth in one sentence

`F-01` (`central_truth`): Nadia Okoro latched the observatory storm shutter from outside at 21:38, trapping the sedated Elias Ward on the gallery; he fell from the gallery stair at 21:40 and died.

### 1.2 Fact list

| `fact_id` | field | value |
|---|---|---|
| F-01 | `central_truth` | Nadia Okoro latched the observatory storm shutter from outside at 21:38, trapping the sedated Elias Ward on the gallery; he fell from the gallery stair at 21:40 and died. |
| F-02 | `responsible_party` | C4 (Nadia Okoro) |
| F-03 | `responsible_party_type` | person |
| F-04 | `affected_target` | Elias Ward, keeper of Orra Light; died at the foot of the outside gallery stair. |
| F-05 | `motive` | Nadia wanted to stop Elias publishing the meridian chart, whose 2020 entry was falsified to conceal his role in Tomas Reed's death. |
| F-06 | `method` | Nadia latched the gallery shutter from outside, trapping Elias on the open gallery; he tried to climb down the outside stair and fell. |
| F-07 | `incident_time` | Friday, 14 November 2025, 21:40. |
| F-08 | `incident_location` | The outside gallery stair of the Orra Light Observatory, above the north bend of the running track. |
| F-09 | `chart_falsification` | Elias falsified the meridian chart's 2020 entry to place himself at the telescope at 21:30 on the night Tomas Reed died. |
| F-10 | `gate_log_falsification` | Elias falsified the 2020 gate log to record the north gate as locked on the night Tomas Reed died. |
| F-11 | `sedative` | Selene Hart gave Elias Ward a sedative in tea at 21:15, at his request. |
| F-12 | `keepers_trace` | During an active storm, the chapel storm bell causes the east straight's wet clay to show the last twelve footprints of the last person who ran the circuit before the bell. |

### 1.3 Knowledge matrix — opening snapshot

| `fact_id` | C1 | C2 | C3 | C4 | C5 | C6 |
|---|---|---|---|---|---|---|
| F-01 | I:CL-05 | I:CL-10 | I:CL-10 | K:EV-07 | I:CL-10 | I:CL-11 |
| F-02 | I:CL-05 | I:CL-10 | I:CL-10 | K:EV-07 | I:CL-10 | I:CL-11 |
| F-03 | U:no_access | U:no_access | U:no_access | K:EV-07 | U:no_access | U:no_access |
| F-04 | K:EV-09 | K:EV-09 | K:EV-09 | K:EV-09 | K:EV-09 | K:EV-09 |
| F-05 | U:not_told | I:CL-09 | U:not_told | K:EV-06 | U:not_told | U:no_access |
| F-06 | I:CL-05 | I:CL-10 | I:CL-10 | K:EV-07 | I:CL-10 | I:CL-11 |
| F-07 | I:CL-16 | I:CL-16 | I:CL-16 | K:EV-07 | I:CL-16 | K:EV-08 |
| F-08 | K:EV-09 | K:EV-09 | K:EV-09 | K:EV-09 | K:EV-09 | K:EV-09 |
| F-09 | K:EV-01 | U:no_access | U:no_access | K:EV-06 | U:not_told | U:no_access |
| F-10 | K:EV-02 | I:CL-13 | I:CL-13 | U:no_access | K:EV-04 | U:not_told |
| F-11 | U:no_access | U:no_access | K:EV-05 | U:no_access | U:not_told | U:no_access |
| F-12 | K:public | K:public | K:public | K:public | K:public | K:public |
| L-01 | U:not_told | U:not_told | U:not_told | K:L-01 | U:not_told | U:not_told |
| L-02 | K:L-02 | U:not_told | U:not_told | U:not_told | U:not_told | U:not_told |
| L-03 | U:not_told | U:not_told | K:L-03 | U:not_told | U:not_told | U:not_told |
| L-04 | U:not_told | U:not_told | U:not_told | U:not_told | U:not_told | K:L-04 |
| L-05 | U:not_told | U:not_told | U:not_told | K:L-05 | U:not_told | U:not_told |

Cell grammar: `K:EV-nn` observed; `K:CL-nn` actual receipt after stage and trigger; `K:Cn@ST-nn` recorded telling; `K:L-nn` encountered claim; `K:public` shared opening knowledge; `U:absent`, `U:concealed`, `U:no_access`, `U:not_told`; `I:CL-nn` inferable if that clue is obtained.

Transitions: at ST-01 the speakers make L-01 (Nadia), L-02 (Mara), L-03 (Selene) and L-04 (Bea); listeners who hear them move to `K:L-nn`. At ST-02 Nadia makes L-05; listeners move to `K:L-05`. Actual receipt of clues is recorded per character in the play record; a clue's `accessible_to` is eligibility only. The 22:05 demonstration (EV-10) occurs before CL-10 opens in ST-02.

### 1.4 Theme anchors

| `theme_item` | `structural_role` | `carried_by_field` | `is_structural` | `use_notes` |
|---|---|---|---|---|
| Running Track | timeline | F-07, F-12, CL-10 | yes | The 21:40 bell and the trace fix the timeline; the east straight carries the supernatural rule and Bea's testimony. |
| Star Chart | clue system | F-05, F-09, CL-07 | yes | The falsified 2020 chart entry is the motive; the hidden chart is the physical evidence in the chapel locker. |
| Forgiveness | motive and endings | OBJ-10.success_criteria, END-01.trigger_conditions, END-03.trigger_conditions | yes | Nadia's refusal to forgive and Rowan's public forgiveness test shape the endings; the theme is adjudicated by F and closing points. |

### 1.5 Deception register

| `lie_id` | `speaker` | `claim` | `truth_ref` | `intent` | `first_told` | `exposed_by` | `believed_by` |
|---|---|---|---|---|---|---|---|
| L-01 | C4 | I was in my room from 21:20. I saw nothing. | F-06 | protect_self | ST-01 | CL-10, CL-12, CL-05 | C1, C3 |
| L-02 | C1 | The 2020 gate log was never altered; I only filed what Elias wrote. | F-10 | protect_self | ST-01 | CL-13, CL-14 | C3, C6 |
| L-03 | C3 | I gave Elias nothing but his usual heart tea at 21:15. | F-11 | protect_self | ST-01 | CL-03, CL-02 | C1, C6 |
| L-04 | C6 | I stayed in the kitchen from 21:20 until I found the body. | F-12 | protect_self | ST-01 | CL-11, CL-10 | C1, C4 |
| L-05 | C4 | The chart was already gone when I left the Star Chart Room at 21:10. | F-09 | protect_self | ST-02 | CL-07, CL-08 | C3 |

Preserve these claims. Do not correct a claim into the truth. Let exposure follow the listed clues. A false alibi links to its `L` row: Nadia's alibi is L-01; Bea's alibi is L-04; Bea's SEC-11 protects L-04.

### 1.6 The Keeper's Trace — the one supernatural rule

**Public rule text (read to players in the briefing):**

> **The Keeper's Trace.** During an active storm, when the chapel storm bell sounds, the wet clay of the running track's east straight shows the last twelve footprints of the most recent person to run the circuit before the bell. The prints show tread, size and direction only. They fade within about one minute. The bell gives one trace; if no one has run since the previous bell, no prints appear. The trace never shows identity, time, what the runner carried, or anything that happened elsewhere.

**Limits to state and demonstrate:**

1. Footprints only — no image, voice, face or name.
2. Last twelve prints of the last runner before the bell only.
3. One trace per bell; the prints fade in about one minute.
4. Only the east straight's wet clay; not the gallery, chapel, rooms or cliff path.
5. No time stamp: the prints show who was last, not when that person ran.
6. No identity: players must match tread and size.
7. Only during an active storm and only when the bell sounds.
8. The trace never changes what happened.

**Demonstration:** In ST-01 at 22:05 (EV-10), Rowan rings the storm bell. Twelve prints appear on the east straight and fade. The DM asks the players to compare the tread with the shoes of the person who last ran; the prints match that person's shoes. The DM then states the eight limits. CL-10 (Bea's account of the 21:40 trace) opens in ST-02, after this demonstration.

## 2. Starting situation

- **Place and time:** Orra Light, a remote island astronomy retreat; Friday, 14 November 2025, 22:00. The storm has cut the ferry and telephone line. The body of Elias Ward has just been found at the foot of the outside gallery stair.
- **Initial position of each character:** C1 Mara Voss — observatory office; C2 Jonah Reed — generator shed; C3 Selene Hart — medical room; C4 Nadia Okoro — bunkhouse common room; C5 Rowan Pike — chapel; C6 Bea Lin — kitchen. Bea calls everyone to the gallery stair at 22:00.
- **Opening public information:** The storm and isolation; the retreat and its six residents; Elias Ward is dead at the foot of the gallery stair; the gallery shutter above is closed; the Keeper's Trace rule is public legend and will be demonstrated at 22:05; the high-water bell rang at 21:40.
- **Materials handed out:** Six booklets; the public rule card (the Keeper's Trace text); the map of the retreat (observatory, Star Chart Room, gallery, chapel, Keeper's House, bunkhouse, running track, north gate, generator shed); clue cards only as released; a DM play-record sheet.
- **Opening narration points:** (1) The storm has sealed the island; no one has left since Friday afternoon. (2) Elias Ward is dead at the foot of the outside gallery stair. (3) The gallery shutter is closed and its outside bolt is thrown. (4) The 21:40 high-water bell rang during the storm. (5) At 22:05 Rowan will ring the storm bell, and the retreat will see what the Keeper's Trace shows.

## 3. Stages

| `stage_id` | `stage_goal` | `duration_minutes` | `opens_clues` | `opens_events` | `end_condition` |
|---|---|---|---|---|---|
| ST-01 | Open the case: body, first statements, and the storm-bell demonstration that fixes the trace rule. | 20 | CL-01, CL-02, CL-16 | EV-09, EV-10 | Every player has stated where they were at 21:40 and named one detail they saw at the body. |
| ST-02 | First search and testimony: the study, key cabinet, gallery stair, and Bea's account of the trace. | 25 | CL-03, CL-04, CL-06, CL-09, CL-10 | — | The key cabinet log and Bea's trace account have been read aloud, and at least one player has asked who held the shutter key. |
| ST-03 | Room searches: the kitchen note, the rubbing, the shoes, and Nadia's notebook. | 20 | CL-05, CL-08, CL-11, CL-12, CL-15 | EV-14 | The shoes and one of the two tread records (rubbing or print) have been compared in public. |
| ST-04 | The 2020 file: gate-log page, confession, hidden chart, and the location of the chart at the archive checkpoint. | 20 | CL-07, CL-13 | EV-11, EV-12, EV-13 | The 2020 log page and the hidden chart have been shown, and the archive checkpoint has been recorded. |
| ST-05 | Final accusation and settlement: each player names one suspect with one supporting clue; the DM records T and F. | 15 | CL-14 | — | Every player has named one suspect and one supporting clue; the DM has recorded the counts for T and F. |

Total stage time: 20 + 25 + 20 + 20 + 15 = 100 minutes. The remaining 20 minutes are 10 minutes for the opening briefing and 10 minutes for ending selection, settlement and announcement: 120 minutes total.

## 4. Clue release schedule

| `clue_id` | `available_at_stage` | `trigger_condition` | `delivery_form` | `accessible_to` |
|---|---|---|---|---|
| CL-01 | ST-01 | public examination of the body at the foot of the stair | DM describes the body at the stair; players may examine it. | public |
| CL-02 | ST-01 | ask Selene Hart at the body | Selene answers questions at the body. | public |
| CL-03 | ST-02 | search Elias Ward's study | Search the study; the vial and cup are on the desk. | public |
| CL-04 | ST-02 | read the key cabinet log in the observatory office | The log is in the observatory office; Mara has the key. | public |
| CL-05 | ST-03 | search Nadia Okoro's coat in the cloakroom | Search the coat in the cloakroom. | public |
| CL-06 | ST-02 | inspect the gallery stair rail | Inspect the rail; the chart corner is caught on it. | public |
| CL-07 | ST-04 | search the chapel bell-rope locker | Search the bell-rope locker in the chapel. | public |
| CL-08 | ST-03 | search Nadia Okoro's room | Search Nadia's room; the notebook is in her bag. | public |
| CL-09 | ST-02 | ask Jonah Reed about the argument he heard | Jonah plays the recording if asked about the 21:20 argument. | public |
| CL-10 | ST-02 | ask Bea Lin what she saw on the east straight at 21:40 | Bea tells what she saw if asked directly, after the 22:05 demonstration. | public |
| CL-11 | ST-03 | ask Bea Lin for the rubbing she made | Bea gives the rubbing only if a player promises to have it read aloud and believed; otherwise she denies it. | requires trade |
| CL-12 | ST-03 | search Nadia Okoro's room | Search Nadia's room; the shoes are by her bed. | public |
| CL-13 | ST-04 | ask Jonah Reed to show the page he took | Jonah shows the page if asked what he took from the archive. | public |
| CL-14 | ST-05 | ask Rowan Pike what Elias confessed in 2020 | Rowan tells the confession at ST-05, after the 2020 file is opened. | public |
| CL-15 | ST-03 | read the note pinned to the kitchen board | The note is pinned to the kitchen board; anyone may read it. | public |
| CL-16 | ST-01 | read the chapel storm clock log | The clock log is on the chapel lectern; anyone may read it. | public |

### 4.2 Play record and checkpoints

The DM keeps one sheet with: (a) clue ID, stage, trigger and the named characters who actually received or saw each clue; (b) the ST-04 checkpoint — chart location (archive / chapel locker / elsewhere), sedative vial location (medical cabinet / Elias's study / elsewhere), and whether Jonah showed the 2020 page to a named player; (c) the ST-05 checkpoint — each player's final public statement, the count of statements asserting that Nadia latched the gallery shutter (T), the count of public forgiveness statements (F), and any accusation against Bea about the 2020 gate. A skipped ST-04 checkpoint is recorded as "skipped" and the relevant secondary objectives are unmet. A skipped ST-05 is recorded as held with zero statements, as stated in §7.2.

## 5. Events

| `event_id` | `scope` | `event_time` | `event_location` | `participants` | `observable_action` | `observable_by` | `establishes` | `branch_effect` |
|---|---|---|---|---|---|---|---|---|
| EV-01 | backstory | 2020-11-14 21:20 | Star Chart Room | Elias Ward (NPC), C1 | Elias inks a 21:30 meridian-chart entry while Mara Voss holds the lamp; the storm shutter is closed. | C1 | F-09 | — |
| EV-02 | backstory | 2020-11-14 21:30 | Keeper's Study | Elias Ward (NPC), C1 | Elias dictates a gate-log line; Mara Voss types "north gate locked 20:00" and initials the page. | C1 | F-10 | — |
| EV-03 | backstory | 2020-11-14 21:45 | North storm gate and cliff path | Tomas Reed (NPC) | Tomas Reed runs through the unchained north gate and falls on the wet cliff path. | none | F-10 | — |
| EV-04 | backstory | 2020-11-14 22:30 | Chapel | Elias Ward (NPC), C5 | Elias kneels at the chapel rail and speaks to Rowan Pike for six minutes. | C5 | F-10 | — |
| EV-05 | backstory | 2025-11-14 21:15 | Keeper's Study | C3, Elias Ward (NPC) | Selene Hart stirs a small brown bottle into a cup of tea and hands it to Elias Ward. | C3 | F-11 | — |
| EV-06 | backstory | 2025-11-14 21:25 | Star Chart Room and chapel | C4 | Nadia Okoro studies the 2020 chart entry, rolls the meridian chart, and hides it in the chapel bell-rope locker. | C4 | F-05, F-09 | — |
| EV-07 | backstory | 2025-11-14 21:38 | Observatory gallery | C4, Elias Ward (NPC) | Nadia Okoro pulls the gallery shutter closed and throws the outside bolt; Elias Ward steps onto the outside stair and falls. | C4 | F-01, F-06 | — |
| EV-08 | backstory | 2025-11-14 21:40 | East straight of the running track | C6 | The storm bell sounds; twelve footprints appear on the east straight and fade within a minute; Bea Lin watches from the south gate. | C6 | F-12, F-07 | — |
| EV-09 | in_game | 2025-11-14 22:00 | Foot of the gallery stair | C1, C2, C3, C4, C5, C6 | Bea Lin opens the track gate and sees Elias Ward at the foot of the gallery stair; she calls the others. | public | F-04, F-08 | Suspicion state; body location fixed. |
| EV-10 | in_game | 2025-11-14 22:05 | Chapel and east straight | C1, C2, C3, C4, C5, C6 | Rowan Pike rings the storm bell; twelve footprints appear on the east straight and fade within a minute. | public | F-12 | Players learn the rule's limits; trust in Rowan. |
| EV-11 | in_game | 2025-11-14 23:10 | Keeper's House common room | C2, C1, C3, C4, C5, C6 | Jonah Reed lays a yellowed 2020 gate-log page on the table; the typed "locked" line is overwritten by hand. | public | F-10 | Disclosure; suspicion of Mara. |
| EV-12 | in_game | 2025-11-14 23:15 | Chapel | C5, C1, C2, C3, C4, C6 | Rowan Pike states that Elias Ward confessed to falsifying the 2020 gate log. | public | F-10 | Disclosure; seal broken. |
| EV-13 | in_game | 2025-11-14 23:20 | Chapel bell-rope locker | C6, C1, C2, C3, C4, C5 | Bea Lin pulls a rolled meridian chart from the bell-rope locker; a corner is torn. | public | F-09 | Item ownership; chart recovered. |
| EV-14 | in_game | 2025-11-14 23:00 | Nadia Okoro's room | C1, C2, C3, C4, C5, C6 | Mara Voss holds up a pair of wet running shoes from Nadia Okoro's room; the soles are red with track clay. | public | F-06, F-02 | Suspicion of Nadia. |

## 6. Adjudicating player decisions

### 6.1 Action type → DM response

| Player action | DM response |
|---|---|
| Asks about an NPC or environment detail | Answer only within clues already released and received this stage. |
| Proposes a hypothesis absent from the CFT | Neither confirm nor deny; return the question to the other players. |
| Demands to search an unopened location | Allow the attempt; the result is "nothing found" or a `fallback_clue_id`. |
| Characters form a private alliance | Allow it; record the alliance state for ending adjudication. |
| Names the responsible party and is right | Do not intervene; demand the reasoning chain; withhold confirmation if links are missing. |
| Repeats the claim of an `L-nn` | Never confirm it in passing; let credibility follow the progress of its `exposed_by` clues. |

### 6.2 Three contingency plans

- **Players guess the truth early:** Do not deny it. Shift the question to "Can you prove it?" and "Will the others believe it?" Ask for the two routes: the trace route (CL-10/CL-11/CL-12) and the record route (CL-04/CL-05/CL-06/CL-07/CL-08). Do not confirm any L claim.
- **Everyone stalls:** Let one character stumble on a fallback clue. If the trace route stalls, have Bea offer CL-11 or have someone find CL-12. If the record route stalls, have someone search the chapel locker and find CL-07. Re-state the 22:05 demonstration's limits.
- **One player stays silent:** Have another character approach them using their `reasons_to_interact`. For example, Jonah asks Mara about the key log; Selene asks Bea what she saw; Rowan asks Nadia what she intended at 20:50.

## 7. Ending adjudication

### 7.1 Endings

| `ending_id` | `name` | `priority` | `trigger_conditions` | `resolved_objectives` | `winner_ids` | `closing_points` |
|---|---|---|---|---|---|---|
| END-01 | The Shutter, Named | 1 | ST-05 checkpoint held AND T = yes (at least two players publicly state Nadia latched the gallery shutter) AND F = yes (at least two characters publicly forgive someone for a wrong connected to the 2020 death). If a required record is absent, treat the test as not met. | OBJ-01–OBJ-12 | C2, C6 | • Nadia is publicly named as the person who latched the shutter; she admits she closed it but says she did not push him.<br>• The group also records public forgiveness; Rowan's call for peace is heard even though his primary objective failed.<br>• The chart and the 2020 log page are sealed as evidence; the storm keeps the police away until dawn.<br>• Mara, Selene and Rowan face the consequences of the 2020 cover-up; Jonah and Bea are vindicated. |
| END-02 | The Shutter, Named, No Peace | 2 | ST-05 checkpoint held AND T = yes AND F = no. If the F record is absent, treat F as no. | OBJ-01–OBJ-12 | C2, C6 | • Nadia is publicly named; she admits the latch but denies pushing Elias.<br>• No public forgiveness is recorded; Jonah and Nadia leave the chapel apart.<br>• The 2020 log page and the hidden chart are entered as evidence; the retreat closes.<br>• Mara, Selene and Rowan are left to answer for the cover-up without any shared act of repair. |
| END-03 | The Keeper's Silence | 3 | ST-05 checkpoint held AND T = no AND F = yes. | OBJ-01–OBJ-12 | C1, C3, C4, C5 | • Fewer than two players publicly name Nadia; the death is recorded as an accident caused by the storm.<br>• The group records public forgiveness; Rowan's primary objective succeeds and the seal of confession is kept.<br>• The chart is returned to the archive; the 2020 log page is sealed.<br>• Nadia keeps her freedom and her secret; Jonah does not get the public truth he wanted. |
| END-04 | The Storm Closes | 4 | Unconditional — matches every remaining state. | OBJ-01–OBJ-12 | C1, C3, C4, C5 | • No public accusation of Nadia is recorded and no public forgiveness is spoken.<br>• The death is entered as an accident; the storm closes the island until morning.<br>• Nadia leaves with the chart's secret intact; Jonah leaves without the public truth.<br>• Mara, Selene, Nadia and Rowan keep their primary objectives; no one wins on the public record. |

### 7.2 Decision order and player-success policy

**Fixed policy (before prose):** A character is a winner if they achieved their primary objective. Primary objectives are judged at ST-05 on the recorded public-statement counts. The ending triggers are exact tests of T and F, so the winner set is fixed per ending: T = yes gives C2 and C6; T = no gives C1, C3, C4 and C5. Secondary objectives are settled and reported in §7.3 but do not change winner status. Rowan's OBJ-10 (F) changes which ending is selected and the closing consequences, not the winner set.

**T test:** T = yes if at least two players, in their final ST-05 public statement, assert that Nadia latched or closed the gallery shutter, or that she trapped Elias on the gallery. A vague "Nadia did it" without the shutter does not count. **F test:** F = yes if at least two named characters each publicly forgive a named person for a wrong connected to the 2020 death or the cover-up. The DM records the exact words.

**At the table, three decisions in order, without skipping:**

1. **Select the ending.** Freeze the record at the end of ST-05. Evaluate the triggers in priority order 1 → 4. Take the unique matching row with the lowest number. END-01, END-02 and END-03 are mutually exclusive by T and F; END-04 is unconditional and catches every residual state. If players make contradictory statements, count only their final public statements and record retractions; do not use an `END-nn`-judged objective as a trigger.
2. **Settle every objective.** Fill §7.3 from the record. Copy ST-04 results recorded at their checkpoint; evaluate ST-05 results from the T/F and accusation counts. Missing required evidence or a skipped ST-04 checkpoint is `unmet`. A skipped ST-05 is recorded as held with zero statements, so T = no and F = no; the primary objectives are evaluated on that zero record.
3. **Announce winners.** Use the selected ending's verified `winner_ids`: C2 and C6 under END-01/END-02; C1, C3, C4 and C5 under END-03/END-04. State for each character whether they succeeded, failed and at what cost.

**Simultaneous or conflicting triggers:** priority 1 beats 2, 2 beats 3, 3 beats 4. END-01–END-03 cannot both match because T and F are single recorded counts; if a count is disputed, the DM freezes the final count before selection. END-04 is a fallback only; it is selected only when none of END-01–END-03 matches. No ending changes F-01–F-12.

### 7.3 Objective settlement

| `character` | `objective_id` | `criterion` | `judged_at` | `achieved` | `supported_by` |
|---|---|---|---|---|---|
| C1 | OBJ-01 | The DM counts the public statements recorded at ST-05; achieved if the count is 0 or 1, unmet if 2 or more. A skipped checkpoint is recorded as zero statements and treated as held. | ST-05 | yes if count ≤ 1; no if count ≥ 2 | ST-05 public-statement count; CL-10/CL-12; T record |
| C1 | OBJ-02 | The DM records the chart's location at the end of ST-04; achieved if it is in the archive, unmet if it is in the chapel locker or elsewhere, or if the checkpoint is skipped. | ST-04 | yes if chart in archive; no if chapel locker/elsewhere or checkpoint skipped | ST-04 archive record; CL-07 |
| C2 | OBJ-03 | The DM counts the public statements recorded at ST-05; achieved if the count is 2 or more, unmet if 0 or 1 or if the checkpoint is skipped. | ST-05 | yes if count ≥ 2; no if count ≤ 1 or checkpoint skipped | ST-05 public-statement count; CL-10/CL-12; T record |
| C2 | OBJ-04 | The DM records whether Jonah displayed the page to a named player by the end of ST-04; achieved if yes, unmet if not shown or if the checkpoint is skipped. | ST-04 | yes if shown to a named player; no if not shown or checkpoint skipped | ST-04 record; CL-13 |
| C3 | OBJ-05 | The DM counts the public statements recorded at ST-05; achieved if the count is 0 or 1, unmet if 2 or more. A skipped checkpoint is recorded as zero statements and treated as held. | ST-05 | yes if count ≤ 1; no if count ≥ 2 | ST-05 public-statement count; T record |
| C3 | OBJ-06 | The DM records the vial's location at the end of ST-04; achieved if it is in the medical cabinet, unmet if it is in Elias's study or elsewhere, or if the checkpoint is skipped. | ST-04 | yes if vial in cabinet; no if in study/elsewhere or checkpoint skipped | ST-04 record; CL-03 |
| C4 | OBJ-07 | The DM counts the public statements recorded at ST-05; achieved if the count is 0 or 1, unmet if 2 or more. A skipped checkpoint is recorded as zero statements and treated as held. | ST-05 | yes if count ≤ 1; no if count ≥ 2 | ST-05 public-statement count; T record |
| C4 | OBJ-08 | The DM records the chart's location at the end of ST-04; achieved if it is not in the archive, unmet if it is in the archive or if the checkpoint is skipped. | ST-04 | yes if chart not in archive; no if in archive or checkpoint skipped | ST-04 record; CL-07 |
| C5 | OBJ-09 | The DM counts the public statements recorded at ST-05; achieved if the count is 0 or 1, unmet if 2 or more. A skipped checkpoint is recorded as zero statements and treated as held. | ST-05 | yes if count ≤ 1; no if count ≥ 2 | ST-05 public-statement count; T record |
| C5 | OBJ-10 | The DM records public forgiveness statements at ST-05; achieved if at least two named characters each forgive a named person for a wrong connected to the 2020 death or the cover-up, unmet if fewer than two or if the checkpoint is skipped. | ST-05 | yes if F = yes; no if F = no or checkpoint skipped | ST-05 forgiveness record; F record |
| C6 | OBJ-11 | The DM counts the public statements recorded at ST-05; achieved if the count is 2 or more, unmet if 0 or 1 or if the checkpoint is skipped. | ST-05 | yes if count ≥ 2; no if count ≤ 1 or checkpoint skipped | ST-05 public-statement count; CL-10/CL-12; T record |
| C6 | OBJ-12 | The DM records public accusations at ST-05; achieved if no player names Bea as responsible for the 2020 gate, unmet if any player does or if the checkpoint is skipped. | ST-05 | yes if no such accusation; no if any player makes it or checkpoint skipped | ST-05 accusation record |

## 8. DM fairness lines

- Never introduce a clue, event or accusation absent from the CFT.
- Never release clues early or late because a player is doing well; pacing follows §4 only, and record actual receipt.
- Never reason for the players; answer only "yes / no / cannot determine".
- Never confirm an `L-nn` claim proactively; never expose it proactively either — exposure happens through its `exposed_by` clues.
- Never change a criterion, invent missing evidence, or settle an `END-nn` objective before its ending is selected. Absent evidence means `unmet`, not a sympathetic ruling.
- If players find an internal contradiction: §1.1 and §1.2 (CFT verbatim) prevail; record it live, repair the affected documents afterwards via the CFT change protocol, never patch rules mid-game.
- The Keeper's Trace shows footprints only. Never let it show a face, a voice, a name, a time or a scene outside the east straight.

# Stage 6 — Final Solution (DM only)

## 6.1 The truth

Nadia Okoro latched the observatory storm shutter from outside at 21:38, trapping the sedated Elias Ward on the open gallery. Elias tried to climb down the outside stair and fell at 21:40, dying at the foot of the stair (F-01, F-02, F-03, F-04, F-06, F-07, F-08). Nadia's motive was to stop Elias publishing the meridian chart, whose 2020 entry was falsified to conceal his role in Tomas Reed's death (F-05, F-09). The sedative had been given by Selene Hart at 21:15 at Elias's request (F-11); it made him drowsy but was not the latch. The Keeper's Trace at the 21:40 bell recorded Nadia's last twelve prints on the east straight (F-12).

## 6.2 Timeline reconstruction

### 2020 — the cover-up

| Time | Event | What it establishes |
|---|---|---|
| 2020-11-14 21:20 | Elias inks a 21:30 meridian-chart entry while Mara holds the lamp and the storm shutter is closed (EV-01). | F-09: the 2020 chart observation is false. |
| 2020-11-14 21:30 | Elias dictates "north gate locked 20:00"; Mara types and initials the page (EV-02). | F-10: the gate log is falsified. |
| 2020-11-14 21:45 | Tomas Reed runs through the unchained north gate and falls on the wet cliff path (EV-03). | F-10: the gate was not locked; Tomas died. |
| 2020-11-14 22:30 | Elias confesses to Rowan in the chapel (EV-04). | F-10: Rowan has independent knowledge of the falsification. |

### 2025 — the night of the death

| Time | Event | What it establishes |
|---|---|---|
| 21:15 | Selene stirs a brown bottle into Elias's tea and hands it to him (EV-05). | F-11. |
| 21:25 | Nadia studies the 2020 chart entry, rolls the meridian chart, and hides it in the chapel bell-rope locker (EV-06). | F-05, F-09; CL-07 location. |
| 21:38 | Nadia pulls the gallery shutter closed and throws the outside bolt; Elias steps onto the outside stair and falls (EV-07). | F-01, F-06. |
| 21:40 | The storm bell sounds; twelve footprints appear on the east straight and fade; Bea watches from the south gate (EV-08). | F-12, F-07. |
| 22:00 | Bea finds Elias at the foot of the gallery stair and calls the others (EV-09). | F-04, F-08. |
| 22:05 | Rowan rings the storm bell; twelve prints appear and fade (EV-10). | F-12; demonstration of limits before CL-10. |
| 23:00 | Mara holds up Nadia's wet running shoes (EV-14). | F-06, F-02. |
| 23:10 | Jonah lays the original 2020 gate-log page on the table (EV-11). | F-10. |
| 23:15 | Rowan states Elias's confession (EV-12). | F-10. |
| 23:20 | Bea pulls the rolled meridian chart from the bell-rope locker (EV-13). | F-09. |

The in-game events are triggered in the order EV-09, EV-10, EV-14, EV-11, EV-12, EV-13; the clock times are the times recorded on the retreat's clocks, and the order of disclosure follows the stage triggers.

## 6.3 The mechanism

1. **The sedative.** Selene gives Elias a sedative at 21:15 at his request (EV-05, F-11). The vial is labeled "heart drops" and is half empty (CL-03). Selene's first examination estimates death between 21:35 and 21:45 and notes a head wound (CL-02). The sedative explains why Elias was drowsy and slow on the stair; it does not lock the shutter.
2. **The chart removal.** Nadia takes the meridian chart from the Star Chart Room at 21:25 and hides it in the chapel bell-rope locker (EV-06, CL-07). The chart's 2020 entry is inked over an older line (CL-07); the 2020 entry was made with the shutter closed (EV-01, F-09). The torn corner caught on the gallery stair rail (CL-06) matches the hidden chart (CL-07).
3. **The latch.** Nadia pulls the gallery shutter closed and throws the outside bolt at 21:38 (EV-07). The body scene shows the shutter closed and the outside bolt thrown (CL-01). The key cabinet log shows Nadia signed out the chart-room ring at 21:05 and returned it at 21:50; the shutter-key hook is empty (CL-04). The missing shutter key is sewn into her coat lining (CL-05).
4. **The fall.** Elias is on the gallery, locked out of the room. He steps onto the outside stair and falls (EV-07, F-06). He dies at the foot of the stair (F-04, CL-01). There is no push: Nadia is already descending; the physical evidence is a fall from the stair, not a blow from a person.
5. **The trace.** At the 21:40 bell the east straight shows the last twelve prints of the last runner before the bell (EV-08, F-12). Bea sees them heading north to the gallery stair and sees Nadia come in wet at 21:45 (CL-10). She makes a rubbing of one print: zigzag tread, size small (CL-11). The wet shoes in Nadia's room have the same zigzag tread, size 39 (CL-12).
6. **The 2020 lie.** The original gate-log page shows "north gate locked 20:00" typed over a handwritten "unlatched," with Elias's initials (CL-13). Rowan's confession testimony states Elias left the gate unlatched, falsified the log, and made the 2020 chart entry later to cover it (CL-14, F-10).

## 6.4 Two independent evidence routes to the main conclusion

### Route A — the trace route

| Step | Evidence | Acquisition |
|---|---|---|
| A1 | The Keeper's Trace rule and its limits are public; the 22:05 demonstration shows prints appear, fade, and match the last runner's shoes (F-12, EV-10). | ST-01 demonstration; public rule card. |
| A2 | At the 21:40 bell Bea saw twelve prints heading north to the gallery stair; Nadia came in wet at 21:45 (CL-10). | ST-02; ask Bea. |
| A3 | Bea's rubbing shows a zigzag tread, size small (CL-11). | ST-03; trade with Bea. |
| A4 | Nadia's wet shoes have the same zigzag tread, size 39 (CL-12). | ST-03; search Nadia's room. |
| A5 | The shutter bolt was thrown from outside (CL-01); Nadia had the shutter key (CL-04, CL-05). | ST-01 scene; ST-02 log; ST-03 coat. |
| A6 | Conclusion: the last runner before the 21:40 bell was Nadia, she went to the gallery stair, and she held the shutter key; she latched the shutter. | A1–A5. |

**Why Route A is independent:** it does not rely on the 2020 gate log or the confession. It uses the public rule, the public demonstration, Bea's observation, the rubbing, the shoes, the body scene and the key log. Every item is obtainable by a player; CL-11 is a trade, CL-12 is a public search, CL-10 is a public testimony. The route does not use any DM-only fact.

**Limit respected:** the trace does not show time or identity. Route A does not claim the prints prove Nadia ran at 21:38. It uses Bea's 21:45 sighting, the wet shoes and the key log to place Nadia at the stair; the chart/record route supplies the 21:25–21:38 sequence.

### Route B — the record route

| Step | Evidence | Acquisition |
|---|---|---|
| B1 | The key cabinet log shows Nadia signed out the chart-room ring at 21:05 and returned it at 21:50; the shutter-key hook is empty (CL-04). | ST-02; observatory office. |
| B2 | The missing shutter key stamped "GALLERY SHUTTER" is sewn into Nadia's coat lining (CL-05). | ST-03; cloakroom. |
| B3 | The gallery shutter is closed with its outside bolt thrown (CL-01). | ST-01; body scene. |
| B4 | The meridian chart is missing from the Star Chart Room; a torn corner caught on the stair rail matches the chart hidden in the chapel bell-rope locker (CL-06, CL-07). | ST-02 stair; ST-04 chapel locker. |
| B5 | Nadia's notebook says she will stop Elias publishing the 2020 chart "tonight" (CL-08); Jonah's recording has her saying "You will not publish that chart" (CL-09); Rowan's confession states Elias made the 2020 chart entry later to cover the gate log (CL-14). | ST-03 room; ST-02 Jonah; ST-05 Rowan. |
| B6 | Conclusion: Nadia had the shutter key, removed the chart, and had the motive and the opportunity to latch the shutter. | B1–B5. |

**Why Route B is independent:** it does not rely on the Keeper's Trace, Bea's observation, the rubbing or the shoes. It uses the key cabinet log, the key, the body scene, the chart, the notebook, the recording and the confession. Every item is obtainable by a player; CL-07 and CL-13 are public searches/requests at ST-04, CL-14 at ST-05. The route does not use any DM-only fact.

**Convergence:** Route A identifies the runner at the gallery stair as Nadia; Route B identifies the person who held the shutter key and took the chart as Nadia. Both converge on F-01/F-02/F-06. Neither route depends on the other, though each is stronger with the other.

## 6.5 Proof of each core fact

| Fact | Proof | Clues / events |
|---|---|---|
| F-01 | Nadia latched the shutter; Elias fell and died. | Route A A2–A6; Route B B1–B6; CL-01, CL-05, CL-07, CL-10, CL-12; EV-07. |
| F-02 | Responsible party is C4. | CL-04 (N. Okoro signed out the ring), CL-05 (key in her coat), CL-10 (Nadia wet at 21:45), CL-11/CL-12 (tread match). |
| F-03 | Responsible party type is person. | F-02; CL-05; CL-10; no group or institution acted. |
| F-04 | Elias died at the foot of the stair. | CL-01; CL-02; EV-09. |
| F-05 | Nadia's motive was to stop the falsified chart. | CL-07 (chart 2020 entry inked over), CL-08 (notebook), CL-09 (recording), CL-14 (confession). |
| F-06 | Nadia latched the shutter from outside; Elias tried to climb down and fell. | CL-01 (bolt thrown), CL-04/CL-05 (key), CL-06 (torn chart corner), CL-10/CL-11/CL-12 (runner), EV-07. |
| F-07 | Incident time 21:40. | CL-16 (high-water bell 21:40), CL-01/CL-02 (body and death window), CL-10 (21:40 trace). |
| F-08 | Incident location is the outside gallery stair above the north bend. | CL-01; EV-09; CL-10 (prints heading to the gallery stair). |
| F-09 | The 2020 chart entry was falsified. | CL-07 (inked over an older line), CL-08 (Nadia's note), CL-14 (Elias made it later to cover the log); EV-01. |
| F-10 | The 2020 gate log was falsified. | CL-13 (typed "locked" over handwritten "unlatched," Elias's initials), CL-14 (confession); EV-02, EV-04. |
| F-11 | Selene gave Elias a sedative at 21:15. | CL-03 (vial and tea), CL-02 (examination), EV-05; Selene's own account after exposure. |
| F-12 | The Keeper's Trace rule. | EV-08 (21:40 trace), EV-10 (22:05 demonstration), CL-16 (bell log). |

## 6.6 Major clues explained

- **CL-01 Body at the Gallery Stair:** establishes the death, the location and the thrown outside bolt. The bolt is the first sign that the shutter was closed from outside, not by the wind.
- **CL-02 Selene's First Examination:** gives the death window 21:35–21:45 and a head wound. It is incomplete because Selene does not mention the sedative until the vial is found; cross-check CL-03.
- **CL-04 Key Cabinet Log:** Nadia signed out the chart-room key at 21:05 and returned it at 21:50. The chart-room key ring also holds the shutter key; the shutter-key hook is empty. This is the first direct link between Nadia and the shutter.
- **CL-05 Missing Shutter Key:** the physical key is in Nadia's coat. The scratch on its edge matches the scratch on the outside bolt plate (DM description; the observable card only states the scratch).
- **CL-06 Torn Chart Corner:** a misleading clue. It lies on the gallery stair and suggests Elias carried the chart during the fall. In fact the chart was taken at 21:25 and the corner caught on the stair rail as Nadia descended. CL-07 and CL-08 resolve it.
- **CL-07 Hidden Meridian Chart:** the chart's 2020 entry is inked over an older line; the torn corner matches CL-06. It proves the chart was falsified and was hidden in the chapel locker.
- **CL-08 Nadia's Notebook:** states motive in her own hand: "He will publish the 2020 chart as his own. I will stop him tonight." It does not say she latched the shutter.
- **CL-09 Jonah's Recording:** incomplete but corroborates the motive: Nadia says "You will not publish that chart"; a man answers "It is already at the printer." It does not identify the man or show the latch.
- **CL-10 Bea's Trace Testimony:** places a runner at the gallery stair at the 21:40 bell and Nadia wet at 21:45. It is reliable but must be read with the trace limits: the prints show the last runner, not the time; Bea's sighting and the wet shoes supply the time.
- **CL-11 Muddy Tread Rubbing:** preserves the tread after the prints fade. It requires trade with Bea; if missed, CL-12 is public.
- **CL-12 Loaner Shoes:** matches the rubbing's zigzag tread and size; wet with track clay.
- **CL-13 Original Gate Log Page:** proves the 2020 log was altered: typed "locked" over handwritten "unlatched," with Elias's initials.
- **CL-14 Elias's Confession:** Rowan's testimony links the gate log, the unlatched gate and the 2020 chart entry as a later cover. It is the clearest statement of F-10 and supports F-05.
- **CL-16 Storm Bell Clock Log:** fixes the high-water bell at 21:40 and the demonstration ring at 22:05.

## 6.7 Deception and false leads

### Lies

| Lie | Claim | Exposure | What the players must see |
|---|---|---|---|
| L-01 | Nadia: "I was in my room from 21:20. I saw nothing." | CL-10 (Nadia wet at 21:45), CL-12 (wet shoes), CL-05 (key in coat). | The trace and shoes place her on the track; the key places her at the shutter. CL-15 is her written note, not independent support. |
| L-02 | Mara: "The 2020 gate log was never altered; I only filed what Elias wrote." | CL-13 (original page with typed-over "unlatched"), CL-14 (confession). | Mara typed the false entry; the original page and the confession contradict her. |
| L-03 | Selene: "I gave Elias nothing but his usual heart tea at 21:15." | CL-03 (brown dropper bottle, half empty, dated 14 November), CL-02 (examination). | The bottle is a sedative, not ordinary tea; Selene's omission is exposed. |
| L-04 | Bea: "I stayed in the kitchen from 21:20 until I found the body." | CL-11 (rubbing), CL-10 (her own later account). | Bea was on the east straight at 21:40; her rubbing and her account contradict the kitchen claim. |
| L-05 | Nadia: "The chart was already gone when I left the Star Chart Room at 21:10." | CL-07 (chart hidden in the chapel locker), CL-08 (notebook), CL-06 (torn corner). | Nadia took the chart at 21:25; the hidden chart and her notebook contradict the 21:10 claim. |

### Red herrings and false leads

- **CL-06 torn chart corner** suggests Elias carried the chart to the gallery and fell with it. It is compatible with the true timeline because the corner caught on the stair rail as Nadia descended after hiding the chart. Cross-check CL-07 and CL-08.
- **CL-15 kitchen note** suggests Nadia was in her room. It is deliberately false: she wrote it at 21:50, after the fall; the ink is still wet. Cross-check CL-10 and CL-12.
- **CL-03 sedative** suggests Selene caused Elias's death. It explains his drowsiness but not the locked shutter; Selene gave it at his request at 21:15. The latch is Nadia's act.
- **CL-12 wet shoes** could suggest Nadia ran earlier and returned. The trace shows only the last runner, not the time; Bea saw Nadia come in wet at 21:45, and the chart/notebook place Nadia at 21:25–21:38.
- **CL-14 confession** could suggest the 2020 lie is the whole case. It is the motive and the 2020 cover-up, not the 2025 latch.

## 6.8 The supernatural rule and its limits

The only supernatural rule is F-12: during an active storm, the chapel storm bell causes the east straight's wet clay to show the last twelve footprints of the last person who ran the circuit before the bell. It is demonstrated at 22:05 (EV-10) in ST-01, before CL-10 opens in ST-02.

The solution respects all limits: the trace shows footprints only; it does not name Nadia, show her face, speak in her voice, or show the gallery; it shows the last twelve prints of the last runner, not earlier runners; it fades in about a minute; it gives no time stamp; it does not show what she carried; it does not change the past. The identification requires matching the tread to CL-11 and CL-12 and combining with Bea's 21:45 sighting and the key log. There is no time travel, no retrospective alteration and no amnesia. The 2020 records are false documents written by characters, not changed history.

## 6.9 Endings, T/F and settlement

The DM records at ST-05: T = number of final public statements that Nadia latched or closed the gallery shutter; F = number of named characters who publicly forgive a named person for a wrong connected to the 2020 death or the cover-up.

| Ending | Condition | Winners | Why reachable |
|---|---|---|---|
| END-01 | T ≥ 2 and F ≥ 2 | C2, C6 | Two players name Nadia; two characters forgive. |
| END-02 | T ≥ 2 and F < 2 | C2, C6 | Two players name Nadia; no two forgiveness statements. |
| END-03 | T < 2 and F ≥ 2 | C1, C3, C4, C5 | Fewer than two name Nadia; two characters forgive. |
| END-04 | fallback | C1, C3, C4, C5 | Residual: T < 2 and F < 2. |

Winner policy: a character wins if their primary objective is achieved. T ≥ 2 achieves OBJ-03 (C2) and OBJ-11 (C6); T < 2 achieves OBJ-01 (C1), OBJ-05 (C3), OBJ-07 (C4) and OBJ-09 (C5). F changes the ending and the closing consequences but not the winner set. The fixed `winner_ids` therefore agree with the policy for every terminal state. END-04 is unconditional but selected only when END-01–END-03 do not match; its residual states have T < 2 and F < 2, so its winner set is correct. A skipped ST-05 is recorded as held with zero statements; T = 0 and F = 0; the primary objectives are evaluated on that zero record, and END-04 selects with C1, C3, C4, C5 as winners.

## 6.10 Solvability and fairness check

- Every essential clue has a fallback and two independent access paths: CL-01/02, CL-04/05, CL-06/07, CL-07/14, CL-08/09, CL-10/11, CL-11/12, CL-16/01.
- Route A (trace) and Route B (records) each reach F-01/F-02/F-06 without DM-only facts.
- CL-11 is the only trade clue; if players do not trade, CL-12 is public and CL-10 is public.
- CL-06 is misleading but cross-checked by CL-07 and CL-08; CL-15 is deliberately false but exposed by CL-10 and CL-12. Misleading + deliberately false = 2 of 16, below one third.
- The supernatural rule is demonstrated with all limits before CL-10 is used; the solution never treats the trace as a time stamp or an identification.
- All six characters have a primary objective, a secondary objective and a concrete contribution: C1 keys/records, C2 gate log/recording, C3 medical, C4 chart, C5 bell/confession, C6 trace/rubbing.
- The central truth F-01–F-12 is identical in all four endings.

# Stage 7 — Mandatory Consistency QA

QA scope: the full filled CFT, §16 digest, host guide, six booklets, sixteen clue cards and the clue system list, and the final solution. Checks ran in the order K1–K3, K4–K6, K7–K11, K12–K17. All rows below are PASS; no repair round or simplification was required.

## 7.1 K1–K17 evidence table

| check | result | evidence | action |
|---|---|---|---|
| K1 | PASS | F-01–F-08; host §1.1 quote "Nadia Okoro latched the observatory storm shutter from outside at 21:38" matches F-01 verbatim; host §1.2 lists F-01–F-12 verbatim; solution §6.1 states the same truth, party, motive, method, time and place; booklets C1–C6 `known[]`/`private_information[]` cite only their matrix cells (C4 carries partial F-01; C1 carries F-09/F-10; C3 F-11; C5 F-10); card `supports_fact` fields all resolve to F-01–F-12 or OBJ-07. No second truth. | — |
| K2 | PASS | F-07 21:40; EV-05 21:15, EV-06 21:25, EV-07 21:38, EV-08 21:40, EV-09 22:00, EV-10 22:05; host §1.2 and §5 use the same times; C4 alibi claimed 21:20–22:00 is L-01; C6 alibi claimed 21:20–22:00 is L-04; CL-16 records 21:40 and 22:05; solution §6.2 uses the same clock; CL-01/CL-02 death window 21:35–21:45. Registered lies are treated as claims, not times. | — |
| K3 | PASS | F-06; EV-07 observable action (shutter closed, outside bolt thrown, Elias steps onto stair and falls); CL-01 thrown bolt, CL-04/CL-05 shutter key, CL-06/CL-07 chart, CL-10/CL-11/CL-12 runner; host §5; solution §6.3 walks sedative → chart removal → latch → fall → trace → 2020 lie. Each step has an observable trace or event. | — |
| K4 | PASS | EV-01 2020-11-14 21:20 < EV-02 21:30 < EV-03 21:45 < EV-04 22:30 < EV-05 2025-11-14 21:15 < EV-06 21:25 < EV-07 21:38 < EV-08 21:40; in-game EV-09 → EV-10 → EV-14 → EV-11 → EV-12 → EV-13 by trigger; host §3 durations 20+25+20+20+15 = 100; IN playtime 120; solution §6.2. | — |
| K5 | PASS | EV locations and participants; CL-01 stair, CL-03 study, CL-04 observatory office, CL-05 cloakroom, CL-06 stair rail, CL-07 chapel locker (post-EV-06 move), CL-08/CL-12 Nadia's room, CL-13 common room, CL-14 chapel; F-07/F-08; SEC-07/08 and L-01/L-04 against C4/C6 alibis; host §2 initial positions. Each character has one location at a time; each clue object has one recorded location; the chart move EV-06 is recorded and CL-07 cites the post-move location. | — |
| K6 | PASS | C1–C6; REL 30 rows (6 × 5); each booklet has exactly 5 outgoing rows; host §1.3; `knows_true_nature = no` rows C1→C5, C2→C1, C2→C5, C3→C1, C3→C4, C3→C6, C4→C1, C4→C3, C5→C2, C5→C6 are withheld in booklets until CL-13/CL-14/CL-03/CL-10; reverse edges present. Concrete tensions in every row. | — |
| K7 | PASS | K matrix rows F-01–F-12 and L-01–L-05; booklets C1–C6 §7.1 `known[]`, §7.2 `unknown[]`, §7.3 `knowable_by_inference[]` match their columns; host §1.3; transitions L-01–L-04 at ST-01 and L-05 at ST-02 recorded in host §1.3 and §1.5; every K has EV/CL/L/public source; every U has reason; every I names its clue. | — |
| K8 | PASS | F-01 text appears in no booklet; C4 `background` says "I closed the shutter to keep him away from the room. I went down the outside stair; I heard him fall" (partial, no sedative, no full F-01 sentence); `public_identity` and `opening_line` contain no must_conceal content; all `card_text` restate only `observable_layer`; host §4 and §1.6 keep metadata DM-only; solution is DM-only. | — |
| K9 | PASS | CL `available_at_stage` vs ST `opens_clues`: ST-01 CL-01/02/16; ST-02 CL-03/04/06/09/10; ST-03 CL-05/08/11/12/15; ST-04 CL-07/13; ST-05 CL-14. Host §3 and §4 agree by clue ID; each clue opens in one stage and each stage opens at least one; booklet opening `known[]` uses only EV/public/L, not future CL; CL-10 opens ST-02 after EV-10 demonstration. | — |
| K10 | PASS | L-01–L-05: speakers C4, C1, C3, C6, C4; truth refs F-06, F-10, F-11, F-12, F-09; exposure CL-10/CL-12/CL-05, CL-13/CL-14, CL-03/CL-02, CL-11/CL-10, CL-07/CL-08, all obtainable by ST-05; SEC-05 protects L-03; SEC-11 protects L-04; CL-15 `if_false` cites L-01; host §1.5 preserves claims; solution §6.7 explains exposure. | — |
| K11 | PASS | CL-06 `misleading` with `herring_compatibility` (fragment on stair vs chart taken at 21:25 and corner caught as Nadia descended) and `cross_check_with` CL-07/CL-08; CL-15 `deliberately_false` with `herring_compatibility` (note written 21:50, ink wet) and `cross_check_with` CL-10/CL-12; 2 of 16 misleading/deliberately false; CL-01/04/07/08/10/12/13/14/16 reliable; host §4 and solution §6.7. | — |
| K12 | PASS | F-01–F-08 coverage: F-01 CL-10/11/12; F-02 CL-04/05/10; F-04 CL-01/02; F-05 CL-07/08/09/14; F-06 CL-04/05/06/10/11/12; F-07 CL-01/02/10/16; F-08 CL-01; F-03 follows F-02. Every essential clue has a fallback and two access paths (CL-01↔02, CL-04↔05, CL-06→07, CL-07↔14, CL-08↔09, CL-10→11, CL-11↔12, CL-16→01); solution §6.4 Route A and Route B are independent. | — |
| K13 | PASS | Solution §6.1 states truth/party/motive/method/time/place; §6.2 gives the order; §6.3 explains mechanism; §6.5 proves F-01–F-12; §6.6 explains major clues; §6.7 resolves lies and red herrings; §6.8 states the rule's limits; every necessary premise cites an obtainable clue or event; no DM-only fact is used as a premise. | — |
| K14 | PASS | C1–C6 names, IDs, roles, objectives, secrets; REL both directions; K columns; OBJ-01–OBJ-12; ST-01–ST-05; EV-01–EV-14; CL-01–CL-16; booklets vs host §1–§5 and §7: shared names, times, claims, release rules and objective tests agree; host §1.3 full matrix is DM-only; booklets carry only their own column and permitted private facts. | — |
| K15 | PASS | Booklets vs solution: C4 `background` and `private_information` match her partial F-01/F-05/F-06/F-09 knowledge and do not contradict the solution; C1 F-09/F-10, C3 F-11, C5 F-10, C6 F-07 match the solution; L-01–L-05 are attributed as claims; C1/C3/C5 concealment explained by SEC-01/05/09; no unsourced booklet fact. | — |
| K16 | PASS | END-01–END-04; OBJ-01–OBJ-12; T = at least two public statements Nadia latched the shutter; F = at least two public forgiveness statements; priorities 1–4; END-04 unconditional; END-01–END-03 mutually exclusive by T/F; winner_ids C2,C6 for T and C1,C3,C4,C5 for not-T match primary objectives; host §7.3 has 12 settlement rows with copied criteria and support; booklets objectives match; solution §6.9. | — |
| K17 | PASS | IN `theme_items` Running Track; Star Chart; Forgiveness; TA three rows all `is_structural = yes`; host §1.4 copies TA; Running Track used in F-07/F-12/CL-10 and solution §6.4; Star Chart in F-05/F-09/CL-07/CL-08; Forgiveness in OBJ-10 and END-01/END-03; booklets C4/C5/C6 carry the theme in objectives and opening lines; cards CL-10/CL-11/CL-12 and CL-07/CL-08. | — |

**Result:** 17/17 PASS. No FIX rows. No Class A/B/C/D repair was needed. The QA table is DM-only.

## 7.2 Input Constraint Map gate results

| ID | Constraint | Result | Evidence |
|---|---|---|---|
| IC-01 | Running Track concrete | PASS | F-07/F-12; CL-10/CL-11/CL-12; EV-08/EV-10; host §1.4; solution §6.4. |
| IC-02 | Star Chart concrete | PASS | F-05/F-09; CL-07/CL-08/CL-14; EV-01/EV-06; host §1.4; solution §6.4. |
| IC-03 | Forgiveness concrete | PASS | OBJ-10; END-01/END-03; host §1.4 and §7; solution §6.9. |
| IC-04 | Six seats and six booklets | PASS | C1–C6; six booklets in Stage 3; host §0 `player_count` 6. |
| IC-05 | Setting | PASS | F-08; all EV locations; host cover; booklets background. |
| IC-06 | Genre | PASS | F-01; host cover; card tone; solution §6.1. |
| IC-07 | Tone | PASS | All `card_text`; host §1.1–§1.6; solution §6.7; no comic or gore spectacle. |
| IC-08 | Hard difficulty | PASS | 16 clues; 5 stages; cross-check flags; two evidence routes; solution §6.4–§6.5. |
| IC-09 | Supernatural true | PASS | F-12; EV-08/EV-10; CL-10/CL-11; host §1.6. |
| IC-10 | 120 minutes | PASS | ST 20+25+20+20+15 = 100; 10 briefing + 10 adjudication; host §3. |
| IC-11 | No time travel/retrospective alteration | PASS | Reviewed host §1.6, F-12, solution §6.8; trace shows prints only; no character travels or changes a past event; 2020 records are false documents. |
| IC-12 | No amnesia | PASS | Reviewed all booklets §7, host §1.3; gaps are U:not_told/U:no_access/U:concealed, registered lies or unreleased clues; no amnesia. |
| IC-13 | No supernatural answer announcement | PASS | Reviewed F-12, EV-10, CL-10/CL-11, host §1.6; prints only; no face, voice, name, time or scene; identification requires tread matching and records. |
| IC-14 | No external astronomical data | PASS | Reviewed F-05/F-09, CL-07/CL-08, host §1.2, solution §6.3; Orra Star is fictional; proof uses ink, date, closed shutter and confession, not star tables. |
| IC-15 | No graphic violence | PASS | Reviewed F-01/F-04, CL-01/CL-02, host §1–§5, solution §6.3; death described as a fall with a head wound, no gore. |
| IC-16 | Exactly one supernatural rule | PASS | F-12 is the only rule; host §1.6; no second phenomenon anywhere in the CFT or documents. |
| IC-17 | Demonstrate limits before deduction | PASS | EV-10 at 22:05 in ST-01; CL-10 opens in ST-02; host §1.6 and §3; solution §6.8. |
| IC-18 | Two evidence routes | PASS | Solution §6.4 Route A (CL-10/11/12 + CL-01/04/05) and Route B (CL-04/05/06/07/08 + CL-14); both reach F-01/F-02/F-06. |
| IC-19 | Neither route DM-only | PASS | All Route A/B clues are public or trade with release triggers in host §4; solution cites only obtainable clues. |
| IC-20 | Six adjudicable objectives and contributions | PASS | OBJ-01–OBJ-12; host §7.3; each character has one primary and one secondary; contributions C1 keys/records, C2 gate log/recording, C3 medical, C4 chart, C5 bell/confession, C6 trace/rubbing. |
| IC-21 | At least two reachable endings | PASS | END-01–END-04; solution §6.9 gives a reachable T/F combination for each. |
| IC-22 | Conflicting ending triggers | PASS | Host §7.2: distinct priorities 1–4; lowest number wins; T/F rows mutually exclusive; END-04 unconditional fallback; record frozen at ST-05. |
| IC-23 | Central truth fixed | PASS | All four END rows share F-01–F-12; closing points vary consequences only; solution §6.9. |
| IC-24 | 120-minute fit | PASS | ST-01–ST-05 100 minutes; ST-05 contains final accusation; 10 briefing + 10 adjudication = 120. |

**Input gate result:** 24/24 PASS. All Stage 0 map entries, including the five forbidden elements and the nine special-requirement clauses, are verified against the current package.

## 7.3 Shared repair and output gate

| Gate | Result | Evidence |
|---|---|---|
| All 17 K checks PASS | PASS | §7.1: 17/17 PASS; no FIX row. |
| All 24 input map entries PASS | PASS | §7.2: 24/24 PASS. |
| Repair rounds used | 0 | No FIX; no Class A/B/C/D repair; no simplification. |
| Language rules | PASS | All game artifacts and QA evidence are in English; CFT IDs and controlled vocabulary unchanged; input echo preserves submitted values. |
| Audience rules | PASS | CFT, digest, QA table, clue metadata and solution are DM-only; booklets are holder-only; cards carry only `card_text`; public rule card carries only the Keeper's Trace rule. |
| Release decision | PASS | All 17 checks and every map entry PASS with evidence; the game is released. |
