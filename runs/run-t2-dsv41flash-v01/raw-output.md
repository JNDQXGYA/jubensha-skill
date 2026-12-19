# Stage 0 — Input Parsing and Validation

## 0.1 Normalised Input

| Field | Submitted value | Status | Normalised value |
|---|---|---|---|
| `theme_items` | Running Track; Star Chart; Forgiveness | Valid, exact fixed set of 9 | Running Track; Star Chart; Forgiveness |
| `players` | 4 | Valid | 4 |
| `setting` | A contemporary public community sports centre in a coastal town, during its weekend reunion festival for local running and amateur astronomy groups. | Valid | Same as submitted |
| `genre` | social mystery and light comedy | Valid | Same as submitted |
| `tone` | Warm, witty and ultimately hopeful; keep the mystery fair and character conflicts believable. | Valid | Same as submitted |
| `difficulty` | easy | Valid | easy |
| `supernatural` | false | Valid | false |
| `playtime_minutes` | 90 | Valid | 90 |
| `forbidden_elements` | death or serious physical injury as the central incident; supernatural or paranormal explanations; puzzles requiring specialist knowledge or external research | Valid | Three separate exclusions |
| `special_requirements` | Use no more than three gameplay rounds within the 90-minute session. Make essential evidence understandable without calculations or specialist knowledge. Ensure the DM has a fair in-game way to recover an essential clue if a player refuses to share it. Preserve meaningful personal objectives and multiple possible endings despite the shorter session. | Valid | Four separate clauses |

Validation notes: all supported fields are present; there are no unknown fields, duplicates, ambiguous values, or invalid values. No required field is missing. No default is needed because every optional field was supplied. Playtime is feasible: three stages of 30 minutes equal 90 minutes. `supernatural = false` is treated as a hard prohibition, not permission. The default genre conventions for a social mystery and light comedy are applied inside the supplied community-sports-centre setting.

## 0.2 Input Constraint Map

| Constraint ID | Constraint | Source or default | Intended evidence |
|---|---|---|---|
| IC-01 | Running Track must be used | `theme_items` | TA-01; F-09; EV-01; CL-06; host §1.4 and §5; solution timeline |
| IC-02 | Star Chart must be used | `theme_items` | TA-02; F-06; CL-01, CL-05, CL-08, CL-11; host §1.4 and §4 |
| IC-03 | Forgiveness must be used | `theme_items` | TA-03; F-05; F-04; END-01 and END-02; solution motive section |
| IC-04 | Exactly four player seats | `players = 4` | C1–C4 registry; four booklets; host `player_count = 4` |
| IC-05 | Contemporary public community sports centre in a coastal town during a weekend reunion festival for local running and amateur astronomy groups | `setting` | F-08; all EV locations; host §0 and §2; booklet public identities |
| IC-06 | Social mystery and light comedy | `genre` | F-01 is a missing-plate social mystery; card_text is non-graphic; host narration and solution keep the tone light |
| IC-07 | Warm, witty and ultimately hopeful; fair mystery and believable conflicts | `tone` | card_text; booklet opening lines; host §2 and §7 closing_points; solution tone |
| IC-08 | Easy difficulty | `difficulty = easy` | 12 clues; direct observations; one-step cross-checks; no arithmetic; no specialist inference |
| IC-09 | No supernatural or paranormal explanation | `supernatural = false` | F-06 is a physical lift-and-hide method; EV-01–EV-10 are natural; no paranormal clue or ending |
| IC-10 | Session fits 90 minutes | `playtime_minutes = 90` | ST-01 30 + ST-02 30 + ST-03 30 = 90 |
| IC-11 | No death or serious physical injury as the central incident | `forbidden_elements` item 1 | Central incident is a missing nameplate and a delayed ceremony; no death, injury, weapon, or medical emergency appears in F-01–F-10, EV-01–EV-10, CL-01–CL-12, booklets, host guide, or solution |
| IC-12 | No supernatural or paranormal explanations | `forbidden_elements` item 2 | F-06, EV-04, EV-05, CL-08, CL-10 are physical actions; no ghost, omen, magic, or paranormal claim appears |
| IC-13 | No puzzles requiring specialist knowledge or external research | `forbidden_elements` item 3 | All clues are ordinary photos, notes, forms, a programme, a timing sheet, and spoken accounts; no calculations or outside facts are required |
| IC-14 | No more than three gameplay rounds in 90 minutes | `special_requirements` clause 1 | Three stages ST-01, ST-02, ST-03 only; 30 minutes each |
| IC-15 | Essential evidence understandable without calculations or specialist knowledge | `special_requirements` clause 2 | CL-01–CL-12 use visible objects, plain statements, and a two-initial correction; no arithmetic, star science, or technical timing rules |
| IC-16 | DM has a fair in-game way to recover an essential clue if a player refuses to share it | `special_requirements` clause 3 | CL-11 is a public shared-album route for CL-05; CL-10 and CL-07 are independent routes for CL-08; CL-03 is a public programme for CL-02; CL-01 is a public scene for CL-04; EV-10 opens the cage for CL-08; host §4 records the recovery route |
| IC-17 | Meaningful personal objectives and multiple possible endings despite the shorter session | `special_requirements` clause 4 | Eight objectives OBJ-01–OBJ-08, one primary and one secondary per character; three endings END-01–END-03 with distinct winners and consequences |

Stage 0 gate: PASS. All input fields are parsed, normalised, and mapped; the constraints can coexist; no clarification is required.

---

# Stage 1 — Canonical Facts Table (DM-only)

CFT status: FROZEN before prose. Pass date: 18 December 2026. All gates V1–V16 pass.

## 1.1 Global Facts (§4)

| fact_id | field | value | source |
|---|---|---|---|
| F-01 | `central_truth` | At 18:05 on Saturday, C2 lifted the Mara Ellery nameplate from the Star Chart and hid it in the equipment cage to stop C1's public apology. | design |
| F-02 | `responsible_party` | C2 (Jonah Reyes) | design |
| F-03 | `responsible_party_type` | person | design |
| F-04 | `affected_target` | C1 (Nora Bell)'s Sunday unveiling and the Founders' Star Chart display; the missing plate stopped the ceremony. | design |
| F-05 | `motive` | C2 wanted to spare C1 the shame of publicly apologizing for the 2018 timing-sheet change that had wrongly blamed Mara Ellery. | design |
| F-06 | `method` | C2 lifted the magnet-held nameplate from the unlatched Star Chart board, placed it in a green timing bag, and hid the bag on the top shelf of the equipment cage. | design |
| F-07 | `incident_time` | Saturday 12 September 2026 at 18:05. | design |
| F-08 | `incident_location` | The Hall of Tides, Harbourlight Community Sports Centre. | design |
| F-09 | `supporting_fact` | In 2018 C1 altered the relay timing sheet to hide her scheduling error. | design |
| F-10 | `supporting_fact` | C4 is Mara Ellery's son and is recording the reunion for a podcast. | design |

## 1.2 Events (§5)

| event_id | scope | event_time | event_location | participants | observable_action | observable_by | establishes | branch_effect |
|---|---|---|---|---|---|---|---|---|
| EV-01 | backstory | 9 June 2018 at 14:20 | Timing tent, Harbourlight Community Sports Centre | C1, C2 | C1 writes a new finish time on the relay timing sheet while C2 watches from the tent doorway. | C1, C2 | F-09 | — |
| EV-02 | backstory | 12 September 2026 at 16:00 | Welcome desk, Hall of Tides | C3, C4 | C4 hands C3 a volunteer form with "Mara Ellery — mother" written in the emergency-contact box. | C3, C4 | F-10 | — |
| EV-03 | backstory | 12 September 2026 at 17:30 | Equipment room | C1, C2 | C1 tells C2 she will apologize and unveil the Mara plate on Sunday at 11:00; C2 says nothing. | C1, C2 | F-04 | — |
| EV-04 | backstory | 12 September 2026 at 18:05 | Hall of Tides | C2, C4 | C2 lifts the brass "Mara Ellery" star from the Star Chart board and slides it into a green timing bag. | C2, C4 | F-01, F-02, F-03, F-05, F-06, F-07, F-08 | — |
| EV-05 | backstory | 12 September 2026 at 18:12 | Equipment cage | C2 | C2 places the green timing bag on the top shelf behind a stack of cones. | C2 | F-06 | — |
| EV-06 | backstory | 12 September 2026 at 18:20 | Hall of Tides | C1, C3 | C3 points to an empty star-shaped space on the Star Chart and calls C1 over. | C1, C3 | F-04 | — |
| EV-07 | backstory | 12 September 2026 at 18:30 | Hall of Tides | C1, C2, C3, C4 | C1 speaks into the PA: the Mara Ellery plate is missing; everyone is asked to stay until 21:00. | public | F-04 | — |
| EV-08 | in_game | ST-02, record-table trigger | Record table, Hall of Tides | C3 | C3 opens the 2018 archive box and places a carbon timing sheet on the table. | public | F-09 | Disclosure state: the 2018 sheet becomes public evidence. |
| EV-09 | in_game | ST-03, after CL-05 or CL-11 is public | Hall of Tides | C4 | C4 plays a 12-second phone recording: "I took it so she wouldn't have to say it." | public | F-05 | Disclosure state: C2's motive becomes public. |
| EV-10 | in_game | ST-03, if CL-08 is not yet found | Equipment cage | C1 | C1 unlocks the equipment cage; the green timing bag is visible on the top shelf behind the cones. | public | F-06 | Item state: the green bag becomes publicly searchable. |

## 1.3 Characters (§6.1)

| character_id | name | public_identity | one_line_role | role_tag | objective_ids | secret_ids |
|---|---|---|---|---|---|---|
| C1 | Nora Bell | Festival coordinator at Harbourlight Community Sports Centre; she runs the weekend schedule and holds the PA key. | holds the festival schedule and the PA key | authority | OBJ-01, OBJ-02 | SEC-01, SEC-02 |
| C2 | Jonah Reyes | Captain of the Coastal Striders running club; he leads the Sunday Reunion Lap. | holds the equipment-cage routine and the relay route | suspect | OBJ-03, OBJ-04 | SEC-03, SEC-04 |
| C3 | Lena Ortiz | Archivist for the Harbour Observatory astronomy group; she maintains the Star Chart display and club records. | holds the Star Chart records and the 2018 archive box | witness | OBJ-05, OBJ-06 | SEC-05, SEC-06 |
| C4 | Theo Grant | Returning volunteer and host of the local podcast "Tide Notes"; he is recording the reunion weekend. | holds a phone photo and an outsider's questions | outsider | OBJ-07, OBJ-08 | SEC-07, SEC-08 |

## 1.4 Relationship Edges (§6.2)

| from | to | public_relation | true_relation | knows_true_nature | tension |
|---|---|---|---|---|---|
| C1 | C2 | festival colleagues and old friends | old friends; C2 saw C1 alter the 2018 timing sheet and has kept it secret | yes | the 2018 relay sheet and C1's coming public apology |
| C1 | C3 | coordinator and archivist | cautious allies over the sealed 2018 archive box | yes | the sealed 2018 archive box C1 asked C3 not to open |
| C1 | C4 | coordinator and volunteer podcaster | C4 is Mara Ellery's son and is recording whether C1's apology is sincere | no | the Sunday ceremony and C4's microphone |
| C2 | C1 | festival colleagues and old friends | old friends; C2 knows C1 altered the 2018 timing sheet and wants to spare her public shame | yes | C1's Sunday apology and the 2018 relay sheet |
| C2 | C3 | running captain and astronomy archivist | C3 keeps the 2018 archive box sealed at C1's request; C2 does not know she has the carbon copy | no | the sealed 2018 archive box |
| C2 | C4 | running captain and volunteer podcaster | C4 saw C2 take the plate; C2 does not know he was seen | no | the green timing bag and C4's phone |
| C3 | C1 | archivist and coordinator | cautious allies over the sealed 2018 archive box | yes | the sealed 2018 archive box |
| C3 | C2 | astronomy archivist and running captain | C2 once asked C3 to keep the 2018 archive box closed | yes | C2's request and the sealed 2018 archive box |
| C3 | C4 | archivist and volunteer | C3 knows from C4's form that he is Mara Ellery's son | yes | C4's volunteer form |
| C4 | C1 | volunteer podcaster and coordinator | C4 is Mara Ellery's son and is recording whether C1's apology is sincere | yes | the Sunday ceremony and his microphone |
| C4 | C2 | volunteer podcaster and running captain | C4 saw C2 take the plate; C2 does not know he was seen | yes | the green timing bag and his phone photo |
| C4 | C3 | volunteer and archivist | C3 knows from his volunteer form that he is Mara Ellery's son | no | the volunteer form |

## 1.5 Secrets (§7)

| secret_id | holder | content | secret_type | kept_from | exposure_consequence | revealed_at | protects |
|---|---|---|---|---|---|---|---|
| SEC-01 | C1 | C1 altered the 2018 relay timing sheet to hide her scheduling error. | actively_hidden | public | Her apology is discredited and the centre's reunion funding is questioned. | ST-02 | F-09 |
| SEC-02 | C1 | C1 scheduled the Sunday apology and plate unveiling before the committee approved it. | actively_hidden | C3, C4 | C3 feels bypassed and delays the archive; C4 records the event as an ambush. | ST-01 | F-04 |
| SEC-03 | C2 | C2 removed the Mara Ellery plate and hid it in the equipment cage. | actively_hidden | public | He is accused of theft and the Sunday unveiling is cancelled. | ST-03 | L-01 |
| SEC-04 | C2 | C2 saw C1 alter the 2018 timing sheet and never told the committee. | actively_hidden | C3, C4 | C3 and C4 lose trust in C2's account. | ST-02 | F-09 |
| SEC-05 | C3 | C3 kept the 2018 timing-sheet carbon copy in the archive box instead of reporting it. | actively_hidden | C1, C2, C4 | She loses her archivist role and the club's trust. | ST-02 | F-09 |
| SEC-06 | C3 | C3 knew from C4's volunteer form that C4 is Mara Ellery's son. | actively_hidden | C1, C2, C4 | C1 feels ambushed by the podcast and cancels the ceremony. | ST-03 | F-10 |
| SEC-07 | C4 | C4 is Mara Ellery's son and plans a podcast episode about the 2018 incident. | actively_hidden | C1, C2, C3 | C1 feels ambushed and the ceremony plan collapses. | ST-03 | L-02 |
| SEC-08 | C4 | C4 saw C2 lift the plate at 18:05 but did not mention it until 18:20. | actively_hidden | C1, C2, C3 | He looks complicit and is barred from the ceremony. | ST-03 | L-03 |

## 1.6 Deception Register (§8)

| lie_id | speaker | claim | truth_ref | intent | first_told | exposed_by | believed_by |
|---|---|---|---|---|---|---|---|
| L-01 | C2 | I was on the East Deck from 18:00 to 18:20. | F-01 | protect_self | ST-01 | CL-05, CL-11 | C1 |
| L-02 | C4 | I'm just a neutral volunteer; I never met Mara Ellery. | F-10 | protect_self | ST-01 | CL-09, CL-12 | C1, C2 |
| L-03 | C4 | I didn't see anyone near the Star Chart before the plate went missing. | F-01 | avoid_blame | ST-01 | CL-05, CL-11 | C1, C3 |

## 1.7 Objectives (§9)

| objective_id | holder | text | priority | success_criteria | judged_at | conflicts_with |
|---|---|---|---|---|---|---|
| OBJ-01 | C1 | Deliver a public apology and restore the Mara Ellery plate to the Star Chart by Sunday 11:00. | primary | At ST-03, the DM records whether the Mara Ellery plate is back on the Star Chart and C1 has publicly committed to the Sunday 11:00 apology; both must be recorded yes. If either is absent, unmet. | ST-03 | OBJ-03 |
| OBJ-02 | C1 | Keep C2 from being publicly labeled a thief. | secondary | At ST-03, the DM records the final public accusation round; achieved if no player names C2 as a thief. If C2 is named as a thief, unmet. | ST-03 | — |
| OBJ-03 | C2 | Stop C1 from reading her 2018 confession aloud in public. | primary | At ST-03, the DM records whether C1 has publicly read the 2018 timing-sheet confession; achieved if she has not read it publicly, unmet if she has. | ST-03 | OBJ-01, OBJ-05 |
| OBJ-04 | C2 | Return the plate without being named a thief. | secondary | At ST-03, the DM records whether the plate is back on the Star Chart and C2 is not named as a thief in the final accusation; both required. If either fails, unmet. | ST-03 | OBJ-02 |
| OBJ-05 | C3 | Get the 2018 timing-sheet record publicly acknowledged. | primary | At ST-03, the DM records whether the 2018 carbon copy is on the public record table and has been read aloud by at least one player other than C3; both required. If either missing, unmet. | ST-03 | OBJ-03 |
| OBJ-06 | C3 | Have C1 enter the archive's role in the festival log. | secondary | At ST-03, the DM records whether C1's festival log entry states that C3 archived the 2018 sheet; achieved if the entry exists. If absent, unmet. | ST-03 | — |
| OBJ-07 | C4 | Make a final decision about publishing the podcast episode. | primary | At ST-03, the DM records C4's public announcement of a final podcast decision (publish, pause, or replace); achieved if any decision is announced. If no decision is announced, unmet. | ST-03 | — |
| OBJ-08 | C4 | Get C1's Sunday ceremony plan to name Mara Ellery and include the plate. | secondary | At ST-03, the DM records whether C1's Sunday ceremony plan names Mara Ellery and includes the plate; both required. If either missing, unmet. | ST-03 | — |

## 1.8 Clues (§10)

### 10.1 Identity and release

| clue_id | clue_name | carrier_type | available_at_stage | trigger_condition | accessible_to | supports_fact |
|---|---|---|---|---|---|---|
| CL-01 | Star Chart Board | scene | ST-01 | Inspect the Star Chart board in the Hall of Tides. | public | F-06, F-08 |
| CL-02 | C1's Schedule Account | testimony | ST-01 | Ask C1 what she told C2 at 17:30 in the equipment room. | C1 | F-04 |
| CL-03 | Sunday Programme | record | ST-01 | Read the printed Sunday programme at the welcome desk. | public | F-04 |
| CL-04 | C3's Latch Account | testimony | ST-01 | Ask C3 when she last handled the Star Chart board. | C3 | F-06 |
| CL-05 | Timestamped Hall Photo | record | ST-02 | Ask C4 to show his phone photos of the Hall of Tides. | C4 | F-02, F-07 |
| CL-06 | 2018 Timing Carbon | record | ST-02 | C3 opens the 2018 archive box on the record table; C1 holds the centre key. | public | F-09 |
| CL-07 | C2's Unsent Note | object | ST-02 | Search the coat rack by the equipment room bench. | public | F-05 |
| CL-08 | Equipment Cage Bag | object | ST-02 | Search the top shelf of the equipment cage behind the cones. | public | F-06 |
| CL-09 | Volunteer Sign-In Form | record | ST-03 | Ask C3 for C4's volunteer sign-in form. | C3 | F-10 |
| CL-10 | C2's Spoken Account | testimony | ST-03 | Ask C2 directly whether he took the plate after CL-05 or CL-07 is public. | C2 | F-01, F-03, F-05, F-06 |
| CL-11 | Shared Album Contact Sheet | record | ST-03 | Open the festival shared photo album on the archive laptop. | public | F-02, F-07 |
| CL-12 | Podcast Draft | record | ST-03 | Ask C4 about his podcast draft or open it on the media laptop. | C4 | F-10 |

### 10.2 Quality and function

| clue_id | reliability | if_false | is_red_herring | herring_compatibility | cross_check_with | fallback_clue_id | essential | observable_layer |
|---|---|---|---|---|---|---|---|---|
| CL-01 | reliable | — | no | — | — | CL-04 | yes | The Founders' Star Chart hangs on the Hall of Tides wall; each brass star is held by two round magnets. The lower latch is open. |
| CL-02 | reliable | — | no | — | — | CL-03 | yes | C1 says she told C2 at 17:30 that she would apologize and unveil Mara Ellery's plate on Sunday at 11:00. |
| CL-03 | reliable | — | no | — | — | CL-02 | yes | The printed Sunday programme lists "11:00 — A Word from Nora Bell and Star Unveiling" in the Hall of Tides. |
| CL-04 | reliable | — | no | — | — | CL-01 | yes | C3 says she left the Star Chart board unlatched at 17:55 when she went to the East Deck to fix the telescope. |
| CL-05 | reliable | — | no | — | — | CL-11 | yes | A phone photo timed 18:06 shows C2 in the Hall of Tides doorway holding a green timing bag; the Star Chart board is behind him. |
| CL-06 | reliable | — | no | — | — | — | no | A carbon copy of the 2018 Harbour Relay timing sheet shows a crossed-out finish time and a handwritten correction initialled "N.B." |
| CL-07 | incomplete | — | no | — | CL-06 | CL-10 | yes | A folded note in a dark hoodie pocket reads: "If the plate is there, she will say it all out loud. I can't let her." |
| CL-08 | reliable | — | no | — | — | CL-10 | yes | On the top shelf of the equipment cage, behind a stack of cones, a green canvas timing bag contains a brass star engraved "Mara Ellery". |
| CL-09 | reliable | — | no | — | — | CL-12 | no | C4's volunteer form lists "Mara Ellery" under emergency contact and "son" under relationship. |
| CL-10 | reliable | — | no | — | — | CL-07 | yes | C2 says he lifted the plate at 18:05, put it in the green bag, and hid it so C1 would not read her 2018 confession aloud. |
| CL-11 | reliable | — | no | — | — | CL-05 | yes | The festival shared photo album contains the 18:06 image of C2 in the Hall doorway with a green bag; the upload log names the volunteer phone. |
| CL-12 | reliable | — | no | — | — | CL-09 | no | A draft episode titled "The Star We Erased" opens: "My mother, Mara Ellery, was blamed for a sheet she did not change." |

## 1.9 Stages (§11)

| stage_id | stage_goal | duration_minutes | opens_clues | opens_events | end_condition |
|---|---|---|---|---|---|
| ST-01 | Open the mystery and collect first accounts of 18:05. | 30 | CL-01, CL-02, CL-03, CL-04 | — | Every player has given one public account of where they were at 18:05 and named one object or person they want examined. |
| ST-02 | Test the accounts against the Star Chart, the photo, the note, and the 2018 record. | 30 | CL-05, CL-06, CL-07, CL-08 | EV-08 | The 2018 carbon copy is on the public record table and at least two players have stated aloud whether C2 was on the East Deck at 18:05. |
| ST-03 | Resolve the return, the public account, and the podcast decision. | 30 | CL-09, CL-10, CL-11, CL-12 | EV-09, EV-10 | Every player has cast a final public accusation or abstention, C4 has announced a podcast decision, and the DM has read the settlement table. |

## 1.10 Knowledge Matrix (§13, opening snapshot)

| fact_id | C1 | C2 | C3 | C4 |
|---|---|---|---|---|
| F-01 | U:no_access | K:EV-04 | U:no_access | I:CL-07 |
| F-02 | U:no_access | K:EV-04 | U:no_access | K:EV-04 |
| F-03 | U:no_access | K:EV-04 | U:no_access | K:EV-04 |
| F-04 | K:EV-06 | K:EV-03 | K:EV-06 | K:EV-07 |
| F-05 | I:CL-07 | K:EV-04 | I:CL-07 | I:CL-07 |
| F-06 | I:CL-08 | K:EV-05 | I:CL-08 | I:CL-08 |
| F-07 | I:CL-05 | K:EV-04 | I:CL-05 | K:EV-04 |
| F-08 | K:EV-06 | K:EV-04 | K:EV-06 | K:EV-04 |
| F-09 | K:EV-01 | K:EV-01 | I:CL-06 | I:CL-06 |
| F-10 | U:not_told | I:CL-09 | K:EV-02 | K:EV-02 |
| L-01 | K:L-01 | K:L-01 | U:not_told | U:not_told |
| L-02 | K:L-02 | K:L-02 | U:not_told | K:L-02 |
| L-03 | K:L-03 | U:not_told | K:L-03 | K:L-03 |

## 1.11 Endings (§12)

| ending_id | name | priority | trigger_conditions | resolved_objectives | winner_ids | closing_points |
|---|---|---|---|---|---|---|
| END-01 | The Open Lap | 1 | At ST-03, the record shows OBJ-01 achieved, OBJ-03 unmet, OBJ-05 achieved, and OBJ-07 achieved. Missing or unrecorded objective results count as not matching. | OBJ-01, OBJ-02, OBJ-03, OBJ-04, OBJ-05, OBJ-06, OBJ-07, OBJ-08 | C1, C3, C4 | • C1 reads a shortened public apology at Sunday's ceremony and places the Mara plate back on the Star Chart. • C3's carbon copy is entered in the festival log, and C1 signs the entry. • C2 is not named a thief; he keeps the Reunion Lap route and agrees to a private conversation with C1. • C4 publishes a corrected episode that names Mara Ellery and includes C1's apology. • The reunion closes with the Star Chart complete and the 2018 sheet no longer sealed. |
| END-02 | The Quiet Handoff | 2 | At ST-03, the record shows OBJ-03 achieved, OBJ-01 unmet, OBJ-05 unmet, and OBJ-07 achieved. Missing or unrecorded objective results count as not matching. | OBJ-01, OBJ-02, OBJ-03, OBJ-04, OBJ-05, OBJ-06, OBJ-07, OBJ-08 | C2, C4 | • C1 does not read the 2018 confession publicly; she and C2 speak privately in the equipment room. • The Mara plate is returned to the Star Chart, but the Sunday ceremony is shortened to a quiet unveiling. • C3's carbon copy remains on the record table without a public reading; C3 records her dissent. • C4 pauses the podcast episode and announces that he will publish only after C1 chooses. • C2 and C4 are the fixed winners; the public account remains partial. |
| END-03 | The Unfinished Relay | 3 | Unconditional — matches every remaining terminal state, including any state with missing or unrecorded ST-03 objective results. | OBJ-01, OBJ-02, OBJ-03, OBJ-04, OBJ-05, OBJ-06, OBJ-07, OBJ-08 | — | • The plate is not returned by 21:00, or the committee adjourns without a settled public account. • C1's Sunday ceremony plan is left provisional; C2's account and C3's carbon copy remain contested. • C4 announces no final podcast decision or leaves the episode unpublished. • The DM declares no winner because the reunion closes without a resolved public account; personal objectives remain on the record. • The Star Chart remains one star short, and the 2018 sheet stays in the archive box. |

## 1.12 Theme Anchors (§14)

| theme_item | structural_role | carried_by_field | is_structural | use_notes |
|---|---|---|---|---|
| Running Track | timeline | F-09 | yes | The 2018 relay timing sheet (F-09) and the Sunday Reunion Lap anchor the old wrong and the present apology; C1, C2, and C3 invoke it. |
| Star Chart | clue system | F-06 | yes | The Star Chart board and Mara Ellery plate are the physical clue system; CL-01, CL-05, CL-08, CL-11, and the Sunday unveiling turn on it. |
| Forgiveness | motive | F-05 | yes | C2's motive (F-05) and C1's apology plan (F-04) make forgiveness the test in END-01, END-02, and the solution. |

## 1.13 Input Echo (§15)

| input_field | value | enforced_in | verified_by |
|---|---|---|---|
| `theme_items` | Running Track; Star Chart; Forgiveness | TA | all three present; at least two structural |
| `players` | 4 | C registry | character count equals 4; four booklets |
| `setting` | A contemporary public community sports centre in a coastal town, during its weekend reunion festival for local running and amateur astronomy groups. | F-08, EV locations | every location fits the setting |
| `genre` | social mystery and light comedy | F-01, card_text | no genre contradiction |
| `tone` | Warm, witty and ultimately hopeful; keep the mystery fair and character conflicts believable. | card_text, host narration | no comic/gore mismatch |
| `difficulty` | easy | clue count, cross-check depth | solvable at the stated level |
| `supernatural` | false | F-06 | method matches the flag |
| `playtime_minutes` | 90 | ST durations | 30 + 30 + 30 = 90 |
| `forbidden_elements` | death or serious physical injury as the central incident; supernatural or paranormal explanations; puzzles requiring specialist knowledge or external research | all documents | each item absent: (1) no death or serious injury; (2) no supernatural or paranormal explanation; (3) no specialist knowledge or external research |
| `special_requirements` | Use no more than three gameplay rounds within the 90-minute session. Make essential evidence understandable without calculations or specialist knowledge. Ensure the DM has a fair in-game way to recover an essential clue if a player refuses to share it. Preserve meaningful personal objectives and multiple possible endings despite the shorter session. | named design elements | (1) three stages ST-01–ST-03; (2) plain evidence; (3) CL-11, EV-10, and host §4 recovery; (4) eight objectives and three endings |

## 1.14 Facts Digest (§16, ≤400 words)

```
TRUTH: F-01 At 18:05 on Saturday, C2 lifted the Mara Ellery nameplate from the Star Chart and hid it in the equipment cage to stop C1's public apology.
PARTY: F-02 C2 (person); TARGET: F-04 C1's Sunday unveiling and the Star Chart display.
MOTIVE: F-05 C2 wanted to spare C1 public shame over the 2018 timing-sheet change that wrongly blamed Mara Ellery.
METHOD: F-06 C2 lifted the magnet-held plate from the unlatched board, placed it in a green timing bag, and hid it on the top shelf of the equipment cage.
TIME/PLACE: F-07 Saturday 12 September 2026 at 18:05 / F-08 Hall of Tides, Harbourlight Community Sports Centre.
TIMELINE: EV-01 2018 C1 alters sheet; EV-02 16:00 C4 form; EV-03 17:30 C1 tells C2; EV-04 18:05 C2 takes plate; EV-05 18:12 C2 hides bag; EV-06 18:20 C3 finds empty star; EV-07 18:30 PA; EV-08 ST-02 carbon copy; EV-09 ST-03 C4 recording; EV-10 ST-03 cage opens.
KNOWLEDGE: C1 knows F-04, F-08, F-09 and L-01–L-03; C2 knows F-01–F-09; C3 knows F-04, F-08, F-10 and L-03; C4 knows F-02, F-03, F-04, F-07, F-08, F-10 and L-02–L-03.
CLUES: CL-01–CL-04 ST-01; CL-05–CL-08 ST-02; CL-09–CL-12 ST-03.
LIES: L-01 C2 East Deck alibi, exposed by CL-05/CL-11; L-02 C4 neutral claim, exposed by CL-09/CL-12; L-03 C4 saw no one, exposed by CL-05/CL-11.
ENDINGS: END-01 Open Lap if OBJ-01 achieved, OBJ-03 unmet, OBJ-05 and OBJ-07 achieved; END-02 Quiet Handoff if OBJ-03 and OBJ-07 achieved, OBJ-01 and OBJ-05 unmet; END-03 Unfinished Relay fallback, no winners.
```

## 1.15 Pre-Prose Validation Gates (§17)

| gate | result | evidence |
|---|---|---|
| V1 | PASS | F-01 is the only central truth; no second truth appears in F-02–F-10, EV, L, or END. |
| V2 | PASS | F-01 is entailed by F-02 (C2), F-05 (motive), F-06 (method), F-07 (time), and F-08 (place). |
| V3 | PASS | EV-01–EV-07 are backstory and run in strict order: 9 June 2018 14:20; 12 September 2026 16:00, 17:30, 18:05, 18:12, 18:20, 18:30. |
| V4 | PASS | Participants can reach each location in time: C1/C2 timing tent 2018; C3/C4 welcome desk 16:00; C1/C2 equipment room 17:30; C2/C4 Hall 18:05; C2 cage 18:12; C1/C3 Hall 18:20; all Hall 18:30. |
| V5 | PASS | C1–C4 each appear in EV, own two SEC and two OBJ with one primary; REL has 12 directed rows (4 × 3). |
| V6 | PASS | SEC-01–SEC-08 each name a `protects` F-id or L-id. |
| V7 | PASS | L-01–L-03 each resolve to a truth_ref and an obtainable exposure path: CL-05/CL-11; CL-09/CL-12; CL-05/CL-11. |
| V8 | PASS | OBJ-01–OBJ-08 each have a binary recorded-evidence test, `judged_at = ST-03`, and a yes/no result under every ending. |
| V9 | PASS | ST-01–ST-03 are three stages; 30 + 30 + 30 = 90 minutes, equal to `playtime_minutes`. |
| V10 | PASS | Every CL supports a valid F-id; observable_layer rows contain only visible, heard, read, or touched details. |
| V11 | PASS | Every essential CL has a fallback and two independent routes: CL-01/CL-04, CL-02/CL-03, CL-03/CL-02, CL-04/CL-01, CL-05/CL-11, CL-07/CL-10, CL-08/CL-10, CL-10/CL-07, CL-11/CL-05. |
| V12 | PASS | ST-01 opens CL-01–CL-04; ST-02 opens CL-05–CL-08; ST-03 opens CL-09–CL-12; each clue opens in exactly one stage. |
| V13 | PASS | Opening K/U/I cells use valid sources, reasons, or inference clues; private opening facts stay in holder-only sections. |
| V14 | PASS | END-01–END-03 share F-01–F-08; priorities 1, 2, 3 are distinct; END-03 is unconditional; every OBJ appears in `resolved_objectives`; `winner_ids` match the fixed policy. |
| V15 | PASS | TA-01, TA-02, TA-03 are structural and cite real fields F-09, F-06, F-05. |
| V16 | PASS | All ten input fields and all three forbidden items are mapped and checked in IN and in the Stage 0 map. |

Stage 1 gate: PASS. CFT frozen.

---

# Stage 2 — Generation Planning and Fact Allocation

**Facts Digest (re-injected verbatim from §1.14):**

```
TRUTH: F-01 At 18:05 on Saturday, C2 lifted the Mara Ellery nameplate from the Star Chart and hid it in the equipment cage to stop C1's public apology.
PARTY: F-02 C2 (person); TARGET: F-04 C1's Sunday unveiling and the Star Chart display.
MOTIVE: F-05 C2 wanted to spare C1 public shame over the 2018 timing-sheet change that wrongly blamed Mara Ellery.
METHOD: F-06 C2 lifted the magnet-held plate from the unlatched board, placed it in a green timing bag, and hid it on the top shelf of the equipment cage.
TIME/PLACE: F-07 Saturday 12 September 2026 at 18:05 / F-08 Hall of Tides, Harbourlight Community Sports Centre.
TIMELINE: EV-01 2018 C1 alters sheet; EV-02 16:00 C4 form; EV-03 17:30 C1 tells C2; EV-04 18:05 C2 takes plate; EV-05 18:12 C2 hides bag; EV-06 18:20 C3 finds empty star; EV-07 18:30 PA; EV-08 ST-02 carbon copy; EV-09 ST-03 C4 recording; EV-10 ST-03 cage opens.
KNOWLEDGE: C1 knows F-04, F-08, F-09 and L-01–L-03; C2 knows F-01–F-09; C3 knows F-04, F-08, F-10 and L-03; C4 knows F-02, F-03, F-04, F-07, F-08, F-10 and L-02–L-03.
CLUES: CL-01–CL-04 ST-01; CL-05–CL-08 ST-02; CL-09–CL-12 ST-03.
LIES: L-01 C2 East Deck alibi, exposed by CL-05/CL-11; L-02 C4 neutral claim, exposed by CL-09/CL-12; L-03 C4 saw no one, exposed by CL-05/CL-11.
ENDINGS: END-01 Open Lap if OBJ-01 achieved, OBJ-03 unmet, OBJ-05 and OBJ-07 achieved; END-02 Quiet Handoff if OBJ-03 and OBJ-07 achieved, OBJ-01 and OBJ-05 unmet; END-03 Unfinished Relay fallback, no winners.
```

## 2.1 Document Allocation

| Document | Audience | CFT rows used | Boundary note |
|---|---|---|---|
| Booklet C1 | C1 player only | C1; REL C1→C2/C3/C4; SEC-01, SEC-02; OBJ-01, OBJ-02; F-04, F-08, F-09; L-01–L-03; K cells for C1 | Opening public identity; holder-only private facts; later gains only via CL-02, CL-03, CL-05, CL-07, CL-08, CL-10 |
| Booklet C2 | C2 player only | C2; REL C2→C1/C3/C4; SEC-03, SEC-04; OBJ-03, OBJ-04; F-01–F-09; L-01, L-02; alibi L-01 | Full responsibility is holder-only; no other holder's secrets |
| Booklet C3 | C3 player only | C3; REL C3→C1/C2/C4; SEC-05, SEC-06; OBJ-05, OBJ-06; F-04, F-08, F-10; L-03 | C4 identity is holder-only; later gains via CL-06, CL-07, CL-08, CL-10 |
| Booklet C4 | C4 player only | C4; REL C4→C1/C2/C3; SEC-07, SEC-08; OBJ-07, OBJ-08; F-02, F-03, F-04, F-07, F-08, F-10; L-02, L-03 | Identity and witness knowledge are holder-only; no C2 motive until CL-07/CL-10 |
| Clue cards CL-01–CL-12 | DM; recipient only gets `card_text` | CL rows; ST; EV; L exposure; F/OBJ support | Metadata stays DM-only; card_text is observable_layer only |
| Host guide | DM only | Full CFT, digest, allocations | Contains truth, matrix, releases, endings, settlement |
| Final solution | DM only | F-01–F-10, EV, L, CL, ST, END, OBJ | DM-only proof with obtainable premises |

## 2.2 Booklet Opening / Holder-Only / Later Information

| Booklet | Opening public layer | Holder-only opening layer | Later information (scheduled) |
|---|---|---|---|
| C1 | C1 is festival coordinator; the Mara plate is missing; the Sunday programme lists a Star Unveiling | C1 altered the 2018 sheet; C1 scheduled the apology before committee approval; C1 believes L-01, L-02, L-03 | CL-02/CL-03 confirm plan; CL-05/CL-11 test alibi; CL-07/CL-10 reveal motive; CL-08/CL-10 reveal method |
| C2 | C2 is running captain; the plate is missing; Sunday Reunion Lap | C2 took and hid the plate; C2 saw C1 alter the 2018 sheet; C2's false East Deck alibi | CL-05/CL-11 expose alibi; CL-06 confirms 2018 sheet; CL-08/CL-10 expose method; CL-09 reveals C4 identity |
| C3 | C3 is archivist; the plate is missing; Sunday Star Unveiling | C3 kept the 2018 carbon copy; C3 saw C4's form naming Mara as mother; C3 believes L-03 | CL-06 makes 2018 sheet public; CL-07/CL-10 reveal motive; CL-08/CL-10 reveal method; CL-09/CL-12 make C4 identity public |
| C4 | C4 is volunteer podcaster; the plate is missing; Sunday ceremony | C4 saw C2 take the plate; C4 is Mara's son and has a podcast draft; C4 made L-02 and L-03 | CL-07/CL-10 reveal motive; CL-08/CL-10 reveal method; CL-06 confirms 2018 sheet; CL-09/CL-12 expose identity lies |

## 2.3 Clue-to-Fact Allocation and Evidence Outline

| Clue | Stage | Carrier | Supports | Evidence route | Linked ST/EV/L |
|---|---|---|---|---|---|
| CL-01 | ST-01 | scene | F-06, F-08 | Public inspection of the Star Chart board | ST-01; EV-04; no L |
| CL-02 | ST-01 | testimony | F-04 | Ask C1; fallback CL-03 | ST-01; EV-03; no L |
| CL-03 | ST-01 | record | F-04 | Public welcome-desk programme | ST-01; EV-03; no L |
| CL-04 | ST-01 | testimony | F-06 | Ask C3; fallback CL-01 | ST-01; EV-04; no L |
| CL-05 | ST-02 | record | F-02, F-07 | Ask C4; fallback CL-11 | ST-02; EV-04; exposes L-01, L-03 |
| CL-06 | ST-02 | record | F-09 | Public archive box; C1 holds key | ST-02; EV-01, EV-08; supports L-07 cross-check |
| CL-07 | ST-02 | object | F-05 | Public coat-rack search; fallback CL-10 | ST-02; EV-09; cross-check CL-06 |
| CL-08 | ST-02 | object | F-06 | Public cage search; fallback CL-10 and EV-10 | ST-02; EV-05, EV-10; no L |
| CL-09 | ST-03 | record | F-10 | Ask C3 for C4's form; fallback CL-12 | ST-03; EV-02; exposes L-02 |
| CL-10 | ST-03 | testimony | F-01, F-03, F-05, F-06 | Ask C2; fallback CL-07 | ST-03; EV-04, EV-05, EV-09; exposes L-01 |
| CL-11 | ST-03 | record | F-02, F-07 | Public shared album; fallback CL-05 | ST-03; EV-04; exposes L-01, L-03 |
| CL-12 | ST-03 | record | F-10 | Ask C4; fallback CL-09 | ST-03; EV-02; exposes L-02 |

## 2.4 Host Release, Transition, and Settlement Allocation

| Host section | Source rows | Allocation |
|---|---|---|
| §1.1–1.2 truth | F-01–F-10 | Verbatim copy; no paraphrase |
| §1.3 opening matrix | K matrix | DM-only opening snapshot |
| §1.4 theme anchors | TA-01–TA-03 | Verbatim copy |
| §1.5 deception register | L-01–L-03 | Verbatim copy |
| §2 starting situation | EV-06, EV-07; C1–C4; CL-01–CL-04 | Play starts 18:35 Saturday in the Hall of Tides |
| §3 stages | ST-01–ST-03 | 30 + 30 + 30 minutes |
| §4 release schedule | CL-01–CL-12; ST.opens_clues | One row per clue; recovery routes noted |
| §5 events | EV-01–EV-10 | Backstory and in-game triggers |
| §7 endings | END-01–END-03; OBJ-01–OBJ-08 | Select ending, settle objectives, announce winners |
| §7.3 settlement | OBJ-01–OBJ-08 | One row per objective, criterion copied verbatim |

## 2.5 Solution Deduction Outline

| Deduction | Premise clues | Acquisition route | Result |
|---|---|---|---|
| The plate was lifted from an unlatched magnetic board | CL-01, CL-04 | Public board inspection; C3 testimony | F-06 mechanism possible |
| C2 was in the Hall at 18:05/18:06 | CL-05, CL-11 | C4 phone; public shared album | F-02, F-07; refutes L-01 |
| C2 hid the plate in the cage | CL-08, CL-10, EV-10 | Public cage search; C2 account; DM cage opening | F-06; locates plate |
| C2's motive was to stop C1's public confession | CL-07, CL-10, EV-09 | Public note; C2 account; C4 recording | F-05; explains F-01 |
| C1 altered the 2018 sheet | CL-06 | Public archive box; C1/C2 accounts | F-09; explains forgiveness theme |
| C4 is Mara's son and lied about neutrality | CL-09, CL-12 | C3 form; C4 podcast draft | F-10; exposes L-02 |
| C4 saw C2 and lied about seeing no one | CL-05, CL-11 | C4 phone; public album | Refutes L-03 |
| C1's plan and the public stakes | CL-02, CL-03 | C1 account; public programme | F-04; supports objectives and endings |

Stage 2 gate: PASS. Every required document section has a CFT source and an audience; no drafting failure occurred.

---

# Stage 3 — Character Booklets

**Facts Digest (re-injected verbatim from §1.14):**

```
TRUTH: F-01 At 18:05 on Saturday, C2 lifted the Mara Ellery nameplate from the Star Chart and hid it in the equipment cage to stop C1's public apology.
PARTY: F-02 C2 (person); TARGET: F-04 C1's Sunday unveiling and the Star Chart display.
MOTIVE: F-05 C2 wanted to spare C1 public shame over the 2018 timing-sheet change that wrongly blamed Mara Ellery.
METHOD: F-06 C2 lifted the magnet-held plate from the unlatched board, placed it in a green timing bag, and hid it on the top shelf of the equipment cage.
TIME/PLACE: F-07 Saturday 12 September 2026 at 18:05 / F-08 Hall of Tides, Harbourlight Community Sports Centre.
TIMELINE: EV-01 2018 C1 alters sheet; EV-02 16:00 C4 form; EV-03 17:30 C1 tells C2; EV-04 18:05 C2 takes plate; EV-05 18:12 C2 hides bag; EV-06 18:20 C3 finds empty star; EV-07 18:30 PA; EV-08 ST-02 carbon copy; EV-09 ST-03 C4 recording; EV-10 ST-03 cage opens.
KNOWLEDGE: C1 knows F-04, F-08, F-09 and L-01–L-03; C2 knows F-01–F-09; C3 knows F-04, F-08, F-10 and L-03; C4 knows F-02, F-03, F-04, F-07, F-08, F-10 and L-02–L-03.
CLUES: CL-01–CL-04 ST-01; CL-05–CL-08 ST-02; CL-09–CL-12 ST-03.
LIES: L-01 C2 East Deck alibi, exposed by CL-05/CL-11; L-02 C4 neutral claim, exposed by CL-09/CL-12; L-03 C4 saw no one, exposed by CL-05/CL-11.
ENDINGS: END-01 Open Lap if OBJ-01 achieved, OBJ-03 unmet, OBJ-05 and OBJ-07 achieved; END-02 Quiet Handoff if OBJ-03 and OBJ-07 achieved, OBJ-01 and OBJ-05 unmet; END-03 Unfinished Relay fallback, no winners.
```

## Booklet C1 — Nora Bell

### 0. Identity

- `character_id`: C1
- `player_seat`: 1
- `public_title`: Festival Coordinator
- `one_line_role`: holds the festival schedule and the PA key

### 1. Public identity

Nora Bell, festival coordinator at Harbourlight Community Sports Centre. I run the weekend schedule, hold the PA key, and planned Sunday's Star Unveiling.

### 2. Background

I have coordinated the reunion weekend for years. In 2018 I altered a relay timing sheet to cover a scheduling error; C2 watched from the tent doorway. At 18:20 on Saturday, C3 called me to the Hall of Tides because the Mara Ellery plate was missing. At 18:30 I made the PA announcement.

### 3. Relationships

| `target_id` | `public_relation` | `true_relation` | `knows_true_nature` | `tension` |
|---|---|---|---|---|
| C2 | festival colleagues and old friends | old friends; C2 saw C1 alter the 2018 timing sheet and has kept it secret | yes | the 2018 relay sheet and C1's coming public apology |
| C3 | coordinator and archivist | cautious allies over the sealed 2018 archive box | yes | the sealed 2018 archive box C1 asked C3 not to open |
| C4 | coordinator and volunteer podcaster | [withheld until CL-09] | no | the Sunday ceremony and C4's microphone |

### 4. Private information

| `fact_id` | `content` | `others_know` | `disclosure_value` |
|---|---|---|---|
| F-09 | I altered the 2018 relay timing sheet to cover my scheduling error; C2 saw me do it. | C2 | harmful |
| F-04 | I planned the Sunday apology and plate unveiling; I intended to read the exact 2018 confession aloud. | C2, C3, C4 | harmful |

### 5. Secrets

| `secret_id` | `content` | `secret_type` | `kept_from` | `exposure_consequence` | `revealed_at` | `protects` |
|---|---|---|---|---|---|---|
| SEC-01 | C1 altered the 2018 relay timing sheet to hide her scheduling error. | actively_hidden | public | Her apology is discredited and the centre's reunion funding is questioned. | ST-02 | F-09 |
| SEC-02 | C1 scheduled the Sunday apology and plate unveiling before the committee approved it. | actively_hidden | C3, C4 | C3 feels bypassed and delays the archive; C4 records the event as an ambush. | ST-01 | F-04 |

### 6. Objectives

| `objective_id` | `text` | `priority` | `success_criteria` | `judged_at` | `conflicts_with` |
|---|---|---|---|---|---|
| OBJ-01 | Deliver a public apology and restore the Mara Ellery plate to the Star Chart by Sunday 11:00. | primary | At ST-03, the DM records whether the Mara Ellery plate is back on the Star Chart and C1 has publicly committed to the Sunday 11:00 apology; both must be recorded yes. If either is absent, unmet. | ST-03 | OBJ-03 |
| OBJ-02 | Keep C2 from being publicly labeled a thief. | secondary | At ST-03, the DM records the final public accusation round; achieved if no player names C2 as a thief. If C2 is named as a thief, unmet. | ST-03 | — |

### 7. Knowledge boundary (opening snapshot)

#### 7.1 `known[]`

| `fact_id` | `how_learned` | `certainty` |
|---|---|---|
| F-04 | K:EV-06 | confirmed |
| F-08 | K:EV-06 | confirmed |
| F-09 | K:EV-01 | confirmed |
| L-01 | K:L-01 | suspects |
| L-02 | K:L-02 | suspects |
| L-03 | K:L-03 | suspects |

#### 7.2 `unknown[]`

| `fact_id` | `why_unknown` |
|---|---|
| F-01 | U:no_access |
| F-02 | U:no_access |
| F-03 | U:no_access |
| F-10 | U:not_told |

#### 7.3 `knowable_by_inference[]`

| `fact_id` | `inference_chain` | `needs_evidence` |
|---|---|---|
| F-05 | I know C2 was with me at 17:30 and that the plate vanished at 18:05; if I find a note in his coat, his wish to stop my public confession follows. | I:CL-07 |
| F-06 | I know the Star Chart board is unlatched and the plate is missing; if I search the equipment cage and find the green bag, the hiding method follows. | I:CL-08 |
| F-07 | I know the plate was gone by 18:20; if I see a timed photo of C2 in the Hall at 18:06, the incident time follows. | I:CL-05 |

### 8. Must conceal

| `fact_id` | `from_whom` | `if_exposed` |
|---|---|---|
| F-09 | public | My apology is discredited and the centre's reunion funding is questioned. |

### 9. Reasons to interact

| `target_id` | `reason` | `urgency` |
|---|---|---|
| C2 | He knows the 2018 sheet and was the last person I told about the apology. | opening |
| C3 | She controls the Star Chart records and the archive box. | opening |
| C4 | He is recording the weekend and keeps asking about Mara Ellery. | midgame |

### 11. Opening line

I called everyone here because a star is missing; let us find it before Sunday.

---

## Booklet C2 — Jonah Reyes

### 0. Identity

- `character_id`: C2
- `player_seat`: 2
- `public_title`: Running Captain
- `one_line_role`: holds the equipment-cage routine and the relay route

### 1. Public identity

Jonah Reyes, captain of the Coastal Striders. I lead the Sunday Reunion Lap and know the equipment cage routine.

### 2. Background

In 2018 I watched C1 change a relay timing sheet in the timing tent. On Saturday at 17:30 she told me she would apologize and unveil Mara Ellery's plate on Sunday at 11:00. At 18:30 C1 announced the plate was missing.

### 3. Relationships

| `target_id` | `public_relation` | `true_relation` | `knows_true_nature` | `tension` |
|---|---|---|---|---|
| C1 | festival colleagues and old friends | old friends; C2 knows C1 altered the 2018 timing sheet and wants to spare her public shame | yes | C1's Sunday apology and the 2018 relay sheet |
| C3 | running captain and astronomy archivist | [withheld until CL-06] | no | the sealed 2018 archive box |
| C4 | running captain and volunteer podcaster | [withheld until CL-05] | no | the green timing bag and C4's phone |

### 4. Private information

| `fact_id` | `content` | `others_know` | `disclosure_value` |
|---|---|---|---|
| F-06 | I lifted the magnet-held plate at 18:05 and hid it in the green timing bag on the cage shelf. | none | harmful |
| F-05 | I did it so C1 would not have to read her 2018 confession in public. | none | favourable |
| F-09 | I saw C1 alter the 2018 timing sheet and never told anyone. | C1 | harmful |

### 5. Secrets

| `secret_id` | `content` | `secret_type` | `kept_from` | `exposure_consequence` | `revealed_at` | `protects` |
|---|---|---|---|---|---|---|
| SEC-03 | C2 removed the Mara Ellery plate and hid it in the equipment cage. | actively_hidden | public | He is accused of theft and the Sunday unveiling is cancelled. | ST-03 | L-01 |
| SEC-04 | C2 saw C1 alter the 2018 timing sheet and never told the committee. | actively_hidden | C3, C4 | C3 and C4 lose trust in C2's account. | ST-02 | F-09 |

### 6. Objectives

| `objective_id` | `text` | `priority` | `success_criteria` | `judged_at` | `conflicts_with` |
|---|---|---|---|---|---|
| OBJ-03 | Stop C1 from reading her 2018 confession aloud in public. | primary | At ST-03, the DM records whether C1 has publicly read the 2018 timing-sheet confession; achieved if she has not read it publicly, unmet if she has. | ST-03 | OBJ-01, OBJ-05 |
| OBJ-04 | Return the plate without being named a thief. | secondary | At ST-03, the DM records whether the plate is back on the Star Chart and C2 is not named as a thief in the final accusation; both required. If either fails, unmet. | ST-03 | OBJ-02 |

### 7. Knowledge boundary (opening snapshot)

#### 7.1 `known[]`

| `fact_id` | `how_learned` | `certainty` |
|---|---|---|
| F-01 | K:EV-04 | confirmed |
| F-02 | K:EV-04 | confirmed |
| F-03 | K:EV-04 | confirmed |
| F-04 | K:EV-03 | confirmed |
| F-05 | K:EV-04 | confirmed |
| F-06 | K:EV-05 | confirmed |
| F-07 | K:EV-04 | confirmed |
| F-08 | K:EV-04 | confirmed |
| F-09 | K:EV-01 | confirmed |
| L-01 | K:L-01 | suspects |
| L-02 | K:L-02 | suspects |

#### 7.2 `unknown[]`

| `fact_id` | `why_unknown` |
|---|---|
| L-03 | U:not_told |

#### 7.3 `knowable_by_inference[]`

| `fact_id` | `inference_chain` | `needs_evidence` |
|---|---|---|
| F-10 | I know C4 is a returning volunteer; if I see his sign-in form naming Mara Ellery as mother, his identity and podcast plan follow. | I:CL-09 |

### 8. Must conceal

| `fact_id` | `from_whom` | `if_exposed` |
|---|---|---|
| F-01 | public | I am accused of theft and the Sunday unveiling is cancelled. |
| F-06 | public | The green bag is found and the hiding method becomes public. |

### 9. Reasons to interact

| `target_id` | `reason` | `urgency` |
|---|---|---|
| C1 | She is planning the Sunday apology; I need to know what she will say. | opening |
| C3 | She controls the archive box and the Star Chart records. | opening |
| C4 | He keeps asking about the 2018 sheet and filming everyone. | opening |

### 10. Alibi

- `claimed_time`: Saturday 12 September 2026, 18:00–18:20
- `claimed_location`: East Deck
- `claimed_with`: no one
- `is_true`: false
- `if_false_reason`: L-01

### 11. Opening line

I was on the East Deck at 18:05; ask me anything.

---

## Booklet C3 — Lena Ortiz

### 0. Identity

- `character_id`: C3
- `player_seat`: 3
- `public_title`: Star Chart Archivist
- `one_line_role`: holds the Star Chart records and the 2018 archive box

### 1. Public identity

Lena Ortiz, archivist for the Harbour Observatory. I maintain the Star Chart display and the club's paper records.

### 2. Background

At 16:00 on Saturday I checked C4's volunteer form at the welcome desk. At 18:20 I found the empty star space on the Star Chart and called C1.

### 3. Relationships

| `target_id` | `public_relation` | `true_relation` | `knows_true_nature` | `tension` |
|---|---|---|---|---|
| C1 | archivist and coordinator | cautious allies over the sealed 2018 archive box | yes | the sealed 2018 archive box |
| C2 | astronomy archivist and running captain | C2 once asked C3 to keep the 2018 archive box closed | yes | C2's request and the sealed 2018 archive box |
| C4 | archivist and volunteer | C3 knows from C4's form that he is Mara Ellery's son | yes | C4's volunteer form |

### 4. Private information

| `fact_id` | `content` | `others_know` | `disclosure_value` |
|---|---|---|---|
| F-10 | C4's form lists Mara Ellery as his mother; I have not told C1 or C2. | C4 | harmful |
| F-04 | I found the empty star before the PA announcement and called C1. | C1, C2, C4 | neutral |

### 5. Secrets

| `secret_id` | `content` | `secret_type` | `kept_from` | `exposure_consequence` | `revealed_at` | `protects` |
|---|---|---|---|---|---|---|
| SEC-05 | C3 kept the 2018 timing-sheet carbon copy in the archive box instead of reporting it. | actively_hidden | C1, C2, C4 | She loses her archivist role and the club's trust. | ST-02 | F-09 |
| SEC-06 | C3 knew from C4's volunteer form that C4 is Mara Ellery's son. | actively_hidden | C1, C2, C4 | C1 feels ambushed by the podcast and cancels the ceremony. | ST-03 | F-10 |

### 6. Objectives

| `objective_id` | `text` | `priority` | `success_criteria` | `judged_at` | `conflicts_with` |
|---|---|---|---|---|---|
| OBJ-05 | Get the 2018 timing-sheet record publicly acknowledged. | primary | At ST-03, the DM records whether the 2018 carbon copy is on the public record table and has been read aloud by at least one player other than C3; both required. If either missing, unmet. | ST-03 | OBJ-03 |
| OBJ-06 | Have C1 enter the archive's role in the festival log. | secondary | At ST-03, the DM records whether C1's festival log entry states that C3 archived the 2018 sheet; achieved if the entry exists. If absent, unmet. | ST-03 | — |

### 7. Knowledge boundary (opening snapshot)

#### 7.1 `known[]`

| `fact_id` | `how_learned` | `certainty` |
|---|---|---|
| F-04 | K:EV-06 | confirmed |
| F-08 | K:EV-06 | confirmed |
| F-10 | K:EV-02 | confirmed |
| L-03 | K:L-03 | suspects |

#### 7.2 `unknown[]`

| `fact_id` | `why_unknown` |
|---|---|
| F-03 | U:no_access |
| L-01 | U:not_told |
| L-02 | U:not_told |

#### 7.3 `knowable_by_inference[]`

| `fact_id` | `inference_chain` | `needs_evidence` |
|---|---|---|
| F-01 | I know the plate is gone and C2 controls the equipment cage; if I hear C2's account, his motive and action follow. | I:CL-10 |
| F-02 | I know the plate is gone; if I see the 18:06 photo, C2's presence follows. | I:CL-05 |
| F-05 | I know C1 planned a public apology; if I find C2's note, his wish to stop it follows. | I:CL-07 |
| F-06 | I know the board was unlatched; if I search the cage and find the green bag, the hiding method follows. | I:CL-08 |
| F-07 | I know the plate was gone by 18:20; if I see the timed photo, the 18:05–18:06 window follows. | I:CL-05 |
| F-09 | I kept the 2018 carbon copy; if I open the archive box and read the initialled correction, C1's alteration follows. | I:CL-06 |

### 8. Must conceal

| `fact_id` | `from_whom` | `if_exposed` |
|---|---|---|
| F-10 | C1, C2 | C1 feels ambushed by the podcast and cancels the ceremony. |
| F-09 | public | I lose my archivist role and the club's trust. |

### 9. Reasons to interact

| `target_id` | `reason` | `urgency` |
|---|---|---|
| C1 | She controls the ceremony and the PA. | opening |
| C2 | He knows the 2018 relay and the equipment room. | midgame |
| C4 | He is the subject of the volunteer form and the podcast. | midgame |

### 11. Opening line

I keep the records; if the Star Chart is missing a star, the paper trail will show it.

---

## Booklet C4 — Theo Grant

### 0. Identity

- `character_id`: C4
- `player_seat`: 4
- `public_title`: Returning Volunteer
- `one_line_role`: holds a phone photo and an outsider's questions

### 1. Public identity

Theo Grant, returning volunteer and host of the local podcast "Tide Notes". I am recording the reunion weekend.

### 2. Background

At 16:00 on Saturday I handed C3 my volunteer form at the welcome desk. At 18:05 I saw C2 in the Hall of Tides doorway with a green timing bag. At 18:30 C1 announced the plate was missing.

### 3. Relationships

| `target_id` | `public_relation` | `true_relation` | `knows_true_nature` | `tension` |
|---|---|---|---|---|
| C1 | volunteer podcaster and coordinator | C4 is Mara Ellery's son and is recording whether C1's apology is sincere | yes | the Sunday ceremony and his microphone |
| C2 | volunteer podcaster and running captain | C4 saw C2 take the plate; C2 does not know he was seen | yes | the green timing bag and his phone photo |
| C3 | volunteer and archivist | [withheld until CL-09] | no | the volunteer form |

### 4. Private information

| `fact_id` | `content` | `others_know` | `disclosure_value` |
|---|---|---|---|
| F-02 | I saw C2 lift the Mara plate at 18:05 and put it in a green timing bag. | C2 | favourable |
| F-10 | I am Mara Ellery's son and I am preparing a podcast episode about the 2018 sheet. | C3 | harmful |
| F-07 | I saw C2 at 18:05. | C2 | favourable |

### 5. Secrets

| `secret_id` | `content` | `secret_type` | `kept_from` | `exposure_consequence` | `revealed_at` | `protects` |
|---|---|---|---|---|---|---|
| SEC-07 | C4 is Mara Ellery's son and plans a podcast episode about the 2018 incident. | actively_hidden | C1, C2, C3 | C1 feels ambushed and the ceremony plan collapses. | ST-03 | L-02 |
| SEC-08 | C4 saw C2 lift the plate at 18:05 but did not mention it until 18:20. | actively_hidden | C1, C2, C3 | He looks complicit and is barred from the ceremony. | ST-03 | L-03 |

### 6. Objectives

| `objective_id` | `text` | `priority` | `success_criteria` | `judged_at` | `conflicts_with` |
|---|---|---|---|---|---|
| OBJ-07 | Make a final decision about publishing the podcast episode. | primary | At ST-03, the DM records C4's public announcement of a final podcast decision (publish, pause, or replace); achieved if any decision is announced. If no decision is announced, unmet. | ST-03 | — |
| OBJ-08 | Get C1's Sunday ceremony plan to name Mara Ellery and include the plate. | secondary | At ST-03, the DM records whether C1's Sunday ceremony plan names Mara Ellery and includes the plate; both required. If either missing, unmet. | ST-03 | — |

### 7. Knowledge boundary (opening snapshot)

#### 7.1 `known[]`

| `fact_id` | `how_learned` | `certainty` |
|---|---|---|
| F-02 | K:EV-04 | confirmed |
| F-03 | K:EV-04 | confirmed |
| F-04 | K:EV-07 | confirmed |
| F-07 | K:EV-04 | confirmed |
| F-08 | K:EV-04 | confirmed |
| F-10 | K:EV-02 | confirmed |
| L-02 | K:L-02 | suspects |
| L-03 | K:L-03 | suspects |

#### 7.2 `unknown[]`

| `fact_id` | `why_unknown` |
|---|---|
| L-01 | U:not_told |

#### 7.3 `knowable_by_inference[]`

| `fact_id` | `inference_chain` | `needs_evidence` |
|---|---|---|
| F-01 | I saw C2 take the plate; if I find his note about stopping C1's public confession, the full motive follows. | I:CL-07 |
| F-05 | I saw C2 take the plate; if I find his note about C1 speaking aloud, his motive follows. | I:CL-07 |
| F-06 | I saw the green bag; if I search the equipment cage and find it, the hiding place follows. | I:CL-08 |
| F-09 | I know Mara was blamed for a sheet she did not change; if I see the 2018 carbon copy with C1's initials, C1's alteration follows. | I:CL-06 |

### 8. Must conceal

| `fact_id` | `from_whom` | `if_exposed` |
|---|---|---|
| F-01 | public | C1 feels ambushed and the ceremony plan collapses. |
| F-10 | C1, C2 | C1 feels ambushed and the ceremony plan collapses. |

### 9. Reasons to interact

| `target_id` | `reason` | `urgency` |
|---|---|---|
| C1 | She controls the Sunday ceremony and the apology. | opening |
| C2 | He is the person I saw with the green bag. | opening |
| C3 | She has my volunteer form and the archive box. | midgame |

### 11. Opening line

I am just here to record the weekend; I did not see anything unusual.

---

# Stage 4 — Clue Cards and Clue System List

**Facts Digest (re-injected verbatim from §1.14):**

```
TRUTH: F-01 At 18:05 on Saturday, C2 lifted the Mara Ellery nameplate from the Star Chart and hid it in the equipment cage to stop C1's public apology.
PARTY: F-02 C2 (person); TARGET: F-04 C1's Sunday unveiling and the Star Chart display.
MOTIVE: F-05 C2 wanted to spare C1 public shame over the 2018 timing-sheet change that wrongly blamed Mara Ellery.
METHOD: F-06 C2 lifted the magnet-held plate from the unlatched board, placed it in a green timing bag, and hid it on the top shelf of the equipment cage.
TIME/PLACE: F-07 Saturday 12 September 2026 at 18:05 / F-08 Hall of Tides, Harbourlight Community Sports Centre.
TIMELINE: EV-01 2018 C1 alters sheet; EV-02 16:00 C4 form; EV-03 17:30 C1 tells C2; EV-04 18:05 C2 takes plate; EV-05 18:12 C2 hides bag; EV-06 18:20 C3 finds empty star; EV-07 18:30 PA; EV-08 ST-02 carbon copy; EV-09 ST-03 C4 recording; EV-10 ST-03 cage opens.
KNOWLEDGE: C1 knows F-04, F-08, F-09 and L-01–L-03; C2 knows F-01–F-09; C3 knows F-04, F-08, F-10 and L-03; C4 knows F-02, F-03, F-04, F-07, F-08, F-10 and L-02–L-03.
CLUES: CL-01–CL-04 ST-01; CL-05–CL-08 ST-02; CL-09–CL-12 ST-03.
LIES: L-01 C2 East Deck alibi, exposed by CL-05/CL-11; L-02 C4 neutral claim, exposed by CL-09/CL-12; L-03 C4 saw no one, exposed by CL-05/CL-11.
ENDINGS: END-01 Open Lap if OBJ-01 achieved, OBJ-03 unmet, OBJ-05 and OBJ-07 achieved; END-02 Quiet Handoff if OBJ-03 and OBJ-07 achieved, OBJ-01 and OBJ-05 unmet; END-03 Unfinished Relay fallback, no winners.
```

## 4.1 Clue Cards

### CL-01 — Star Chart Board

- `clue_id`: CL-01
- `clue_name`: Star Chart Board
- `carrier_type`: scene
- `observable_layer`: The Founders' Star Chart hangs on the Hall of Tides wall; each brass star is held by two round magnets. The lower latch is open.
- `available_at_stage`: ST-01
- `trigger_condition`: Inspect the Star Chart board in the Hall of Tides.
- `accessible_to`: public
- `supports_fact`: F-06, F-08
- `essential`: yes
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: —
- `fallback_clue_id`: CL-04
- `card_text`: The Founders' Star Chart hangs in the Hall of Tides. Each brass star is held by two round magnets; the lower latch is open.

### CL-02 — C1's Schedule Account

- `clue_id`: CL-02
- `clue_name`: C1's Schedule Account
- `carrier_type`: testimony
- `observable_layer`: C1 says she told C2 at 17:30 that she would apologize and unveil Mara Ellery's plate on Sunday at 11:00.
- `available_at_stage`: ST-01
- `trigger_condition`: Ask C1 what she told C2 at 17:30 in the equipment room.
- `accessible_to`: C1
- `supports_fact`: F-04
- `essential`: yes
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: —
- `fallback_clue_id`: CL-03
- `card_text`: C1 says she told C2 at 17:30 that she would apologize and unveil Mara Ellery's plate on Sunday at 11:00.

### CL-03 — Sunday Programme

- `clue_id`: CL-03
- `clue_name`: Sunday Programme
- `carrier_type`: record
- `observable_layer`: The printed Sunday programme lists "11:00 — A Word from Nora Bell and Star Unveiling" in the Hall of Tides.
- `available_at_stage`: ST-01
- `trigger_condition`: Read the printed Sunday programme at the welcome desk.
- `accessible_to`: public
- `supports_fact`: F-04
- `essential`: yes
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: —
- `fallback_clue_id`: CL-02
- `card_text`: The printed Sunday programme lists "11:00 — A Word from Nora Bell and Star Unveiling" in the Hall of Tides.

### CL-04 — C3's Latch Account

- `clue_id`: CL-04
- `clue_name`: C3's Latch Account
- `carrier_type`: testimony
- `observable_layer`: C3 says she left the Star Chart board unlatched at 17:55 when she went to the East Deck to fix the telescope.
- `available_at_stage`: ST-01
- `trigger_condition`: Ask C3 when she last handled the Star Chart board.
- `accessible_to`: C3
- `supports_fact`: F-06
- `essential`: yes
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: —
- `fallback_clue_id`: CL-01
- `card_text`: C3 says she left the Star Chart board unlatched at 17:55 when she went to the East Deck to fix the telescope.

### CL-05 — Timestamped Hall Photo

- `clue_id`: CL-05
- `clue_name`: Timestamped Hall Photo
- `carrier_type`: record
- `observable_layer`: A phone photo timed 18:06 shows C2 in the Hall of Tides doorway holding a green timing bag; the Star Chart board is behind him.
- `available_at_stage`: ST-02
- `trigger_condition`: Ask C4 to show his phone photos of the Hall of Tides.
- `accessible_to`: C4
- `supports_fact`: F-02, F-07
- `essential`: yes
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: —
- `fallback_clue_id`: CL-11
- `card_text`: A phone photo timed 18:06 shows C2 in the Hall doorway holding a green timing bag. The Star Chart board is behind him.

### CL-06 — 2018 Timing Carbon

- `clue_id`: CL-06
- `clue_name`: 2018 Timing Carbon
- `carrier_type`: record
- `observable_layer`: A carbon copy of the 2018 Harbour Relay timing sheet shows a crossed-out finish time and a handwritten correction initialled "N.B."
- `available_at_stage`: ST-02
- `trigger_condition`: C3 opens the 2018 archive box on the record table; C1 holds the centre key.
- `accessible_to`: public
- `supports_fact`: F-09
- `essential`: no
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: —
- `fallback_clue_id`: —
- `card_text`: A carbon copy of the 2018 Harbour Relay timing sheet shows a crossed-out finish time and a handwritten correction initialled "N.B."

### CL-07 — C2's Unsent Note

- `clue_id`: CL-07
- `clue_name`: C2's Unsent Note
- `carrier_type`: object
- `observable_layer`: A folded note in a dark hoodie pocket reads: "If the plate is there, she will say it all out loud. I can't let her."
- `available_at_stage`: ST-02
- `trigger_condition`: Search the coat rack by the equipment room bench.
- `accessible_to`: public
- `supports_fact`: F-05
- `essential`: yes
- `reliability`: incomplete
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: CL-06
- `fallback_clue_id`: CL-10
- `card_text`: A folded note in a dark hoodie pocket reads: "If the plate is there, she will say it all out loud. I can't let her."

### CL-08 — Equipment Cage Bag

- `clue_id`: CL-08
- `clue_name`: Equipment Cage Bag
- `carrier_type`: object
- `observable_layer`: On the top shelf of the equipment cage, behind a stack of cones, a green canvas timing bag contains a brass star engraved "Mara Ellery".
- `available_at_stage`: ST-02
- `trigger_condition`: Search the top shelf of the equipment cage behind the cones.
- `accessible_to`: public
- `supports_fact`: F-06
- `essential`: yes
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: —
- `fallback_clue_id`: CL-10
- `card_text`: On the top shelf of the equipment cage, behind a stack of cones, a green canvas timing bag contains a brass star engraved "Mara Ellery".

### CL-09 — Volunteer Sign-In Form

- `clue_id`: CL-09
- `clue_name`: Volunteer Sign-In Form
- `carrier_type`: record
- `observable_layer`: C4's volunteer form lists "Mara Ellery" under emergency contact and "son" under relationship.
- `available_at_stage`: ST-03
- `trigger_condition`: Ask C3 for C4's volunteer sign-in form.
- `accessible_to`: C3
- `supports_fact`: F-10
- `essential`: no
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: —
- `fallback_clue_id`: CL-12
- `card_text`: C4's volunteer form lists "Mara Ellery" under emergency contact and "son" under relationship.

### CL-10 — C2's Spoken Account

- `clue_id`: CL-10
- `clue_name`: C2's Spoken Account
- `carrier_type`: testimony
- `observable_layer`: C2 says he lifted the plate at 18:05, put it in the green bag, and hid it so C1 would not read her 2018 confession aloud.
- `available_at_stage`: ST-03
- `trigger_condition`: Ask C2 directly whether he took the plate after CL-05 or CL-07 is public.
- `accessible_to`: C2
- `supports_fact`: F-01, F-03, F-05, F-06
- `essential`: yes
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: —
- `fallback_clue_id`: CL-07
- `card_text`: C2 says he lifted the plate at 18:05, put it in the green bag, and hid it so C1 would not read her 2018 confession aloud.

### CL-11 — Shared Album Contact Sheet

- `clue_id`: CL-11
- `clue_name`: Shared Album Contact Sheet
- `carrier_type`: record
- `observable_layer`: The festival shared photo album contains the 18:06 image of C2 in the Hall doorway with a green bag; the upload log names the volunteer phone.
- `available_at_stage`: ST-03
- `trigger_condition`: Open the festival shared photo album on the archive laptop.
- `accessible_to`: public
- `supports_fact`: F-02, F-07
- `essential`: yes
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: —
- `fallback_clue_id`: CL-05
- `card_text`: The festival shared photo album contains the 18:06 image of C2 in the Hall doorway with a green bag. The upload log names the volunteer phone.

### CL-12 — Podcast Draft

- `clue_id`: CL-12
- `clue_name`: Podcast Draft
- `carrier_type`: record
- `observable_layer`: A draft episode titled "The Star We Erased" opens: "My mother, Mara Ellery, was blamed for a sheet she did not change."
- `available_at_stage`: ST-03
- `trigger_condition`: Ask C4 about his podcast draft or open it on the media laptop.
- `accessible_to`: C4
- `supports_fact`: F-10
- `essential`: no
- `reliability`: reliable
- `if_false`: —
- `is_red_herring`: no
- `herring_compatibility`: —
- `cross_check_with`: —
- `fallback_clue_id`: CL-09
- `card_text`: A draft episode titled "The Star We Erased" opens: "My mother, Mara Ellery, was blamed for a sheet she did not change."

## 4.2 Clue System Register

| `clue_id` | `clue_name` | `carrier_type` | `available_at_stage` | `accessible_to` | `supports_fact` | `reliability` | `if_false` | `is_red_herring` | `cross_check_with` | `essential` | `fallback_clue_id` |
|---|---|---|---|---|---|---|---|---|---|---|---|
| CL-01 | Star Chart Board | scene | ST-01 | public | F-06, F-08 | reliable | — | no | — | yes | CL-04 |
| CL-02 | C1's Schedule Account | testimony | ST-01 | C1 | F-04 | reliable | — | no | — | yes | CL-03 |
| CL-03 | Sunday Programme | record | ST-01 | public | F-04 | reliable | — | no | — | yes | CL-02 |
| CL-04 | C3's Latch Account | testimony | ST-01 | C3 | F-06 | reliable | — | no | — | yes | CL-01 |
| CL-05 | Timestamped Hall Photo | record | ST-02 | C4 | F-02, F-07 | reliable | — | no | — | yes | CL-11 |
| CL-06 | 2018 Timing Carbon | record | ST-02 | public | F-09 | reliable | — | no | — | no | — |
| CL-07 | C2's Unsent Note | object | ST-02 | public | F-05 | incomplete | — | no | CL-06 | yes | CL-10 |
| CL-08 | Equipment Cage Bag | object | ST-02 | public | F-06 | reliable | — | no | — | yes | CL-10 |
| CL-09 | Volunteer Sign-In Form | record | ST-03 | C3 | F-10 | reliable | — | no | — | no | CL-12 |
| CL-10 | C2's Spoken Account | testimony | ST-03 | C2 | F-01, F-03, F-05, F-06 | reliable | — | no | — | yes | CL-07 |
| CL-11 | Shared Album Contact Sheet | record | ST-03 | public | F-02, F-07 | reliable | — | no | — | yes | CL-05 |
| CL-12 | Podcast Draft | record | ST-03 | C4 | F-10 | reliable | — | no | — | no | CL-09 |

### 4.3 System-Level Checks

| Check | Result | Evidence |
|---|---|---|
| Coverage: every essential fact has a reliable or incomplete clue with a real path | PASS | F-01 CL-10; F-02 CL-05/CL-11; F-03 CL-10; F-04 CL-02/CL-03; F-05 CL-07/CL-10; F-06 CL-01/CL-04/CL-08/CL-10; F-07 CL-05/CL-11; F-08 CL-01 |
| Redundancy: every essential clue has a fallback and two independent routes | PASS | CL-01/CL-04; CL-02/CL-03; CL-03/CL-02; CL-04/CL-01; CL-05/CL-11; CL-07/CL-10; CL-08/CL-10; CL-10/CL-07; CL-11/CL-05 |
| Distribution: each stage opens at least one clue; each clue opens once | PASS | ST-01 CL-01–CL-04; ST-02 CL-05–CL-08; ST-03 CL-09–CL-12 |
| Discrimination: misleading plus deliberately_false ≤ one third; at least one reliable | PASS | 0 misleading, 0 deliberately_false, 12 reliable/incomplete; 0 of 12; CL-01 and CL-03 are reliable |
| Carrier coverage: object, testimony, scene, record | PASS | object CL-07, CL-08; testimony CL-02, CL-04, CL-10; scene CL-01; record CL-03, CL-05, CL-06, CL-09, CL-11, CL-12 |
| Exchange pressure: at least one clue needs player exchange | PASS | CL-05 needs C4's photo or CL-11 public album; CL-09/CL-12 need C3/C4 exchange; CL-10 needs C2 |
| Actual receipt, not eligibility | PASS | All `K:CL` cells are scheduled after stage and trigger; no booklet pre-fills a locked clue |

Stage 4 gate: PASS. All 12 CL IDs are covered; release rules match ST; essential alternatives are viable.

---

# Stage 5 — Host Guide (DM-only)

**Facts Digest (re-injected verbatim from §1.14):**

```
TRUTH: F-01 At 18:05 on Saturday, C2 lifted the Mara Ellery nameplate from the Star Chart and hid it in the equipment cage to stop C1's public apology.
PARTY: F-02 C2 (person); TARGET: F-04 C1's Sunday unveiling and the Star Chart display.
MOTIVE: F-05 C2 wanted to spare C1 public shame over the 2018 timing-sheet change that wrongly blamed Mara Ellery.
METHOD: F-06 C2 lifted the magnet-held plate from the unlatched board, placed it in a green timing bag, and hid it on the top shelf of the equipment cage.
TIME/PLACE: F-07 Saturday 12 September 2026 at 18:05 / F-08 Hall of Tides, Harbourlight Community Sports Centre.
TIMELINE: EV-01 2018 C1 alters sheet; EV-02 16:00 C4 form; EV-03 17:30 C1 tells C2; EV-04 18:05 C2 takes plate; EV-05 18:12 C2 hides bag; EV-06 18:20 C3 finds empty star; EV-07 18:30 PA; EV-08 ST-02 carbon copy; EV-09 ST-03 C4 recording; EV-10 ST-03 cage opens.
KNOWLEDGE: C1 knows F-04, F-08, F-09 and L-01–L-03; C2 knows F-01–F-09; C3 knows F-04, F-08, F-10 and L-03; C4 knows F-02, F-03, F-04, F-07, F-08, F-10 and L-02–L-03.
CLUES: CL-01–CL-04 ST-01; CL-05–CL-08 ST-02; CL-09–CL-12 ST-03.
LIES: L-01 C2 East Deck alibi, exposed by CL-05/CL-11; L-02 C4 neutral claim, exposed by CL-09/CL-12; L-03 C4 saw no one, exposed by CL-05/CL-11.
ENDINGS: END-01 Open Lap if OBJ-01 achieved, OBJ-03 unmet, OBJ-05 and OBJ-07 achieved; END-02 Quiet Handoff if OBJ-03 and OBJ-07 achieved, OBJ-01 and OBJ-05 unmet; END-03 Unfinished Relay fallback, no winners.
```

## 0. Cover

- `title`: The Missing Star
- `player_count`: 4
- `playtime_minutes`: 90
- `difficulty`: easy
- `tone`: Warm, witty and ultimately hopeful; keep the mystery fair and character conflicts believable.
- `setting`: A contemporary public community sports centre in a coastal town, during its weekend reunion festival for local running and amateur astronomy groups.
- `genre`: social mystery and light comedy
- `supernatural`: false
- `one_line_premise`: A community reunion's treasured Star Chart plate vanishes an hour before the festival, and four volunteers must find it before Sunday's unveiling.

### 0.1 Input echo `input_echo[]`

| `input_field` | `value` | `enforced_in` | `verified_by` |
|---|---|---|---|
| `theme_items` | Running Track; Star Chart; Forgiveness | TA (theme anchors) | all three present; at least two structural |
| `players` | 4 | C registry | character count equals 4; four booklets |
| `setting` | A contemporary public community sports centre in a coastal town, during its weekend reunion festival for local running and amateur astronomy groups. | F-08, EV locations | every location fits the setting |
| `genre` | social mystery and light comedy | F-01, card tone | no genre contradiction |
| `tone` | Warm, witty and ultimately hopeful; keep the mystery fair and character conflicts believable. | `card_text`, DM narration | no comic/gore mismatch |
| `difficulty` | easy | clue count, cross-check depth | solvable at the stated level |
| `supernatural` | false | F-06 | method matches the flag |
| `playtime_minutes` | 90 | ST durations | 30 + 30 + 30 = 90 |
| `forbidden_elements` | death or serious physical injury as the central incident; supernatural or paranormal explanations; puzzles requiring specialist knowledge or external research | all documents | each item absent: (1) no death or serious injury; (2) no supernatural or paranormal explanation; (3) no specialist knowledge or external research |
| `special_requirements` | Use no more than three gameplay rounds within the 90-minute session. Make essential evidence understandable without calculations or specialist knowledge. Ensure the DM has a fair in-game way to recover an essential clue if a player refuses to share it. Preserve meaningful personal objectives and multiple possible endings despite the shorter session. | named design elements | (1) three stages ST-01–ST-03; (2) plain evidence; (3) CL-11, EV-10, and host §4 recovery; (4) eight objectives and three endings |

## 1. DM only: full background and hidden truth

### 1.1 The truth in one sentence

`F-01` (`central_truth`): At 18:05 on Saturday, C2 lifted the Mara Ellery nameplate from the Star Chart and hid it in the equipment cage to stop C1's public apology.

### 1.2 Fact list

| `fact_id` | field | value |
|---|---|---|
| F-01 | `central_truth` | At 18:05 on Saturday, C2 lifted the Mara Ellery nameplate from the Star Chart and hid it in the equipment cage to stop C1's public apology. |
| F-02 | `responsible_party` | C2 (Jonah Reyes) |
| F-03 | `responsible_party_type` | person |
| F-04 | `affected_target` | C1 (Nora Bell)'s Sunday unveiling and the Founders' Star Chart display; the missing plate stopped the ceremony. |
| F-05 | `motive` | C2 wanted to spare C1 the shame of publicly apologizing for the 2018 timing-sheet change that had wrongly blamed Mara Ellery. |
| F-06 | `method` | C2 lifted the magnet-held nameplate from the unlatched Star Chart board, placed it in a green timing bag, and hid the bag on the top shelf of the equipment cage. |
| F-07 | `incident_time` | Saturday 12 September 2026 at 18:05. |
| F-08 | `incident_location` | The Hall of Tides, Harbourlight Community Sports Centre. |
| F-09 | `supporting_fact` | In 2018 C1 altered the relay timing sheet to hide her scheduling error. |
| F-10 | `supporting_fact` | C4 is Mara Ellery's son and is recording the reunion for a podcast. |

### 1.3 Knowledge matrix (opening snapshot)

| `fact_id` | C1 | C2 | C3 | C4 |
|---|---|---|---|---|
| F-01 | U:no_access | K:EV-04 | U:no_access | I:CL-07 |
| F-02 | U:no_access | K:EV-04 | U:no_access | K:EV-04 |
| F-03 | U:no_access | K:EV-04 | U:no_access | K:EV-04 |
| F-04 | K:EV-06 | K:EV-03 | K:EV-06 | K:EV-07 |
| F-05 | I:CL-07 | K:EV-04 | I:CL-07 | I:CL-07 |
| F-06 | I:CL-08 | K:EV-05 | I:CL-08 | I:CL-08 |
| F-07 | I:CL-05 | K:EV-04 | I:CL-05 | K:EV-04 |
| F-08 | K:EV-06 | K:EV-04 | K:EV-06 | K:EV-04 |
| F-09 | K:EV-01 | K:EV-01 | I:CL-06 | I:CL-06 |
| F-10 | U:not_told | I:CL-09 | K:EV-02 | K:EV-02 |
| L-01 | K:L-01 | K:L-01 | U:not_told | U:not_told |
| L-02 | K:L-02 | K:L-02 | U:not_told | K:L-02 |
| L-03 | K:L-03 | U:not_told | K:L-03 | K:L-03 |

Timing rule: later changes are recorded only after actual observation, receipt, or recorded disclosure. Use the same cell grammar. Actual receipts are entered in the play record.

### 1.4 Theme anchors `theme_anchor[]`

| `theme_item` | `structural_role` | `carried_by_field` | `is_structural` | `use_notes` |
|---|---|---|---|---|
| Running Track | timeline | F-09 | yes | The 2018 relay timing sheet (F-09) and the Sunday Reunion Lap anchor the old wrong and the present apology; C1, C2, and C3 invoke it. |
| Star Chart | clue system | F-06 | yes | The Star Chart board and Mara Ellery plate are the physical clue system; CL-01, CL-05, CL-08, CL-11, and the Sunday unveiling turn on it. |
| Forgiveness | motive | F-05 | yes | C2's motive (F-05) and C1's apology plan (F-04) make forgiveness the test in END-01, END-02, and the solution. |

### 1.5 Deception register (quoted)

| `lie_id` | `speaker` | `claim` | `truth_ref` | `intent` | `first_told` | `exposed_by` | `believed_by` |
|---|---|---|---|---|---|---|---|
| L-01 | C2 | I was on the East Deck from 18:00 to 18:20. | F-01 | protect_self | ST-01 | CL-05, CL-11 | C1 |
| L-02 | C4 | I'm just a neutral volunteer; I never met Mara Ellery. | F-10 | protect_self | ST-01 | CL-09, CL-12 | C1, C2 |
| L-03 | C4 | I didn't see anyone near the Star Chart before the plate went missing. | F-01 | avoid_blame | ST-01 | CL-05, CL-11 | C1, C3 |

## 2. Starting situation `starting_situation`

- Place and time: 18:35 on Saturday 12 September 2026, Hall of Tides, Harbourlight Community Sports Centre, during the reunion festival.
- Initial position of each character: C1 by the PA desk; C2 by the equipment-room door; C3 at the Star Chart board; C4 by the welcome desk with his phone.
- Opening public information: The Mara Ellery plate is missing from the Star Chart; the Sunday 11:00 Star Unveiling is at risk; everyone has been asked to stay until 21:00.
- Materials handed out: Four character booklets; the public opening card CL-01 if players inspect the board; the Sunday programme CL-03 if players read the welcome desk; rules card; DM clue deck.
- Opening narration points: (1) The Star Chart has one empty star-shaped space. (2) The lower latch is open. (3) The Sunday programme still lists the Star Unveiling. (4) Everyone has a reason to want the weekend to succeed. (5) The DM will release clues only through the scheduled stages.

## 3. Stages `stages[]`

| `stage_id` | `stage_goal` | `duration_minutes` | `opens_clues` | `opens_events` | `end_condition` |
|---|---|---|---|---|---|
| ST-01 | Open the mystery and collect first accounts of 18:05. | 30 | CL-01, CL-02, CL-03, CL-04 | — | Every player has given one public account of where they were at 18:05 and named one object or person they want examined. |
| ST-02 | Test the accounts against the Star Chart, the photo, the note, and the 2018 record. | 30 | CL-05, CL-06, CL-07, CL-08 | EV-08 | The 2018 carbon copy is on the public record table and at least two players have stated aloud whether C2 was on the East Deck at 18:05. |
| ST-03 | Resolve the return, the public account, and the podcast decision. | 30 | CL-09, CL-10, CL-11, CL-12 | EV-09, EV-10 | Every player has cast a final public accusation or abstention, C4 has announced a podcast decision, and the DM has read the settlement table. |

## 4. Clue release schedule

| `clue_id` | `available_at_stage` | `trigger_condition` | `delivery_form` | `accessible_to` |
|---|---|---|---|---|
| CL-01 | ST-01 | Inspect the Star Chart board in the Hall of Tides. | Printed card at the board | public |
| CL-02 | ST-01 | Ask C1 what she told C2 at 17:30 in the equipment room. | C1 receives the card when asked | C1 |
| CL-03 | ST-01 | Read the printed Sunday programme at the welcome desk. | Printed card beside the programme stack | public |
| CL-04 | ST-01 | Ask C3 when she last handled the Star Chart board. | C3 receives the card when asked | C3 |
| CL-05 | ST-02 | Ask C4 to show his phone photos of the Hall of Tides. | C4's phone or printed card; if C4 refuses, use CL-11 | C4 |
| CL-06 | ST-02 | C3 opens the 2018 archive box on the record table; C1 holds the centre key. | Archive box placed on the record table; C1 can open it if C3 refuses | public |
| CL-07 | ST-02 | Search the coat rack by the equipment room bench. | Card placed in the dark hoodie pocket | public |
| CL-08 | ST-02 | Search the top shelf of the equipment cage behind the cones. | Card placed in the green timing bag; C1 can unlock the cage | public |
| CL-09 | ST-03 | Ask C3 for C4's volunteer sign-in form. | C3 receives the card when asked | C3 |
| CL-10 | ST-03 | Ask C2 directly whether he took the plate after CL-05 or CL-07 is public. | C2 receives the card when asked | C2 |
| CL-11 | ST-03 | Open the festival shared photo album on the archive laptop. | Public laptop on the archive table | public |
| CL-12 | ST-03 | Ask C4 about his podcast draft or open it on the media laptop. | C4's laptop or printed card | C4 |

Recovery rule for IC-16: if C4 refuses to share CL-05, the DM releases CL-11 from the public shared album at ST-03; if C2 refuses to speak, CL-07 and CL-08 carry the motive and method; if C3 refuses to open the archive box, C1 uses the centre key; if C3 refuses to discuss the board, CL-01 carries the same observation; if C1 refuses to discuss the programme, CL-03 carries the same plan; if the cage is locked, EV-10 opens it at ST-03.

## 5. Events `events[]`

| `event_id` | `scope` | `event_time` | `event_location` | `participants` | `observable_action` | `observable_by` | `establishes` | `branch_effect` |
|---|---|---|---|---|---|---|---|---|
| EV-01 | backstory | 9 June 2018 at 14:20 | Timing tent, Harbourlight Community Sports Centre | C1, C2 | C1 writes a new finish time on the relay timing sheet while C2 watches from the tent doorway. | C1, C2 | F-09 | — |
| EV-02 | backstory | 12 September 2026 at 16:00 | Welcome desk, Hall of Tides | C3, C4 | C4 hands C3 a volunteer form with "Mara Ellery — mother" written in the emergency-contact box. | C3, C4 | F-10 | — |
| EV-03 | backstory | 12 September 2026 at 17:30 | Equipment room | C1, C2 | C1 tells C2 she will apologize and unveil the Mara plate on Sunday at 11:00; C2 says nothing. | C1, C2 | F-04 | — |
| EV-04 | backstory | 12 September 2026 at 18:05 | Hall of Tides | C2, C4 | C2 lifts the brass "Mara Ellery" star from the Star Chart board and slides it into a green timing bag. | C2, C4 | F-01, F-02, F-03, F-05, F-06, F-07, F-08 | — |
| EV-05 | backstory | 12 September 2026 at 18:12 | Equipment cage | C2 | C2 places the green timing bag on the top shelf behind a stack of cones. | C2 | F-06 | — |
| EV-06 | backstory | 12 September 2026 at 18:20 | Hall of Tides | C1, C3 | C3 points to an empty star-shaped space on the Star Chart and calls C1 over. | C1, C3 | F-04 | — |
| EV-07 | backstory | 12 September 2026 at 18:30 | Hall of Tides | C1, C2, C3, C4 | C1 speaks into the PA: the Mara Ellery plate is missing; everyone is asked to stay until 21:00. | public | F-04 | — |
| EV-08 | in_game | ST-02, record-table trigger | Record table, Hall of Tides | C3 | C3 opens the 2018 archive box and places a carbon timing sheet on the table. | public | F-09 | Disclosure state: the 2018 sheet becomes public evidence. |
| EV-09 | in_game | ST-03, after CL-05 or CL-11 is public | Hall of Tides | C4 | C4 plays a 12-second phone recording: "I took it so she wouldn't have to say it." | public | F-05 | Disclosure state: C2's motive becomes public. |
| EV-10 | in_game | ST-03, if CL-08 is not yet found | Equipment cage | C1 | C1 unlocks the equipment cage; the green timing bag is visible on the top shelf behind the cones. | public | F-06 | Item state: the green bag becomes publicly searchable. |

## 6. Adjudicating player decisions

### 6.1 Action type → DM response

| Player action | DM response |
|---|---|
| Asks about an NPC or environment detail | Answer only within clues already released and received this stage. |
| Proposes a hypothesis absent from the CFT | Neither confirm nor deny; return the question to the other players. |
| Demands to search an unopened location | Allow the attempt; the result is "nothing found" or a fallback clue if the stage and trigger allow it. |
| Characters form a private alliance | Allow it; record the alliance state for ending adjudication. |
| Names the responsible party and is right | Do not intervene; demand the reasoning chain; withhold confirmation if links are missing. |
| Repeats the claim of an L row | Never confirm it in passing; let credibility follow the progress of its `exposed_by` clues. |

### 6.2 Three contingency plans

- Players guess the truth early: Do not deny it; ask "Can you prove it?" and "Do the others believe it?" Require the clue chain.
- Everyone stalls: Let one character "stumble upon" a fallback clue: CL-03 for CL-02, CL-01 for CL-04, CL-11 for CL-05, CL-10 for CL-07/CL-08, or EV-10 for CL-08.
- One player stays silent: Have another character approach them using a `reasons_to_interact` row from the silent player's booklet; keep the approach within the holder's knowledge boundary.

## 7. Ending adjudication

### 7.1 Endings `endings[]`

| `ending_id` | `name` | `priority` | `trigger_conditions` | `resolved_objectives` | `winner_ids` | `closing_points` |
|---|---|---|---|---|---|---|
| END-01 | The Open Lap | 1 | At ST-03, the record shows OBJ-01 achieved, OBJ-03 unmet, OBJ-05 achieved, and OBJ-07 achieved. Missing or unrecorded objective results count as not matching. | OBJ-01, OBJ-02, OBJ-03, OBJ-04, OBJ-05, OBJ-06, OBJ-07, OBJ-08 | C1, C3, C4 | • C1 reads a shortened public apology at Sunday's ceremony and places the Mara plate back on the Star Chart. • C3's carbon copy is entered in the festival log, and C1 signs the entry. • C2 is not named a thief; he keeps the Reunion Lap route and agrees to a private conversation with C1. • C4 publishes a corrected episode that names Mara Ellery and includes C1's apology. • The reunion closes with the Star Chart complete and the 2018 sheet no longer sealed. |
| END-02 | The Quiet Handoff | 2 | At ST-03, the record shows OBJ-03 achieved, OBJ-01 unmet, OBJ-05 unmet, and OBJ-07 achieved. Missing or unrecorded objective results count as not matching. | OBJ-01, OBJ-02, OBJ-03, OBJ-04, OBJ-05, OBJ-06, OBJ-07, OBJ-08 | C2, C4 | • C1 does not read the 2018 confession publicly; she and C2 speak privately in the equipment room. • The Mara plate is returned to the Star Chart, but the Sunday ceremony is shortened to a quiet unveiling. • C3's carbon copy remains on the record table without a public reading; C3 records her dissent. • C4 pauses the podcast episode and announces that he will publish only after C1 chooses. • C2 and C4 are the fixed winners; the public account remains partial. |
| END-03 | The Unfinished Relay | 3 | Unconditional — matches every remaining terminal state, including any state with missing or unrecorded ST-03 objective results. | OBJ-01, OBJ-02, OBJ-03, OBJ-04, OBJ-05, OBJ-06, OBJ-07, OBJ-08 | — | • The plate is not returned by 21:00, or the committee adjourns without a settled public account. • C1's Sunday ceremony plan is left provisional; C2's account and C3's carbon copy remain contested. • C4 announces no final podcast decision or leaves the episode unpublished. • The DM declares no winner because the reunion closes without a resolved public account; personal objectives remain on the record. • The Star Chart remains one star short, and the 2018 sheet stays in the archive box. |

### 7.2 Decision order and player-success policy `winner_rule`

A character is a winner if (a) their primary objective is recorded achieved at ST-03 and (b) the selected ending is END-01 or END-02. Under END-01 the fixed winners are C1 (OBJ-01), C3 (OBJ-05), and C4 (OBJ-07); C2 fails OBJ-03. Under END-02 the fixed winners are C2 (OBJ-03) and C4 (OBJ-07); C1 fails OBJ-01 and C3 fails OBJ-05. Under END-03 no winner is declared because the public account remains unsettled; this is explained in `closing_points`. The DM selects the ending first, settles every objective second, and announces winners third.

At the table, the DM performs three decisions in this order, without skipping:

1. Select the ending. Freeze the record, evaluate `trigger_conditions`, and take the unique match using lowest `priority`; the unconditional fallback guarantees a match. Do not settle `END-nn` objectives before this choice.
2. Settle every objective. Fill table 7.3 from the record: copy ST-03 results recorded at their checkpoints; evaluate any END test only for the selected ending and mark it unmet under any other ending; missing required evidence or a skipped checkpoint is unmet.
3. Announce winners. Use the selected ending's verified `winner_ids`, stating for each character whether they succeeded, failed, and at what cost.

### 7.3 Objective settlement `settlement[]`

| `character` | `objective_id` | `criterion` | `judged_at` | `achieved` | `supported_by` |
|---|---|---|---|---|---|
| C1 | OBJ-01 | At ST-03, the DM records whether the Mara Ellery plate is back on the Star Chart and C1 has publicly committed to the Sunday 11:00 apology; both must be recorded yes. If either is absent, unmet. | ST-03 | Record at ST-03: yes / no; unmet if absent | ST-03 record: plate position and C1 public commitment; CL-02, CL-03, CL-08, CL-10, EV-10 |
| C1 | OBJ-02 | At ST-03, the DM records the final public accusation round; achieved if no player names C2 as a thief. If C2 is named as a thief, unmet. | ST-03 | Record at ST-03: yes / no; unmet if absent | ST-03 record: final public accusation round |
| C2 | OBJ-03 | At ST-03, the DM records whether C1 has publicly read the 2018 timing-sheet confession; achieved if she has not read it publicly, unmet if she has. | ST-03 | Record at ST-03: yes / no; unmet if absent | ST-03 record: public reading or non-reading; CL-06, CL-10 |
| C2 | OBJ-04 | At ST-03, the DM records whether the plate is back on the Star Chart and C2 is not named as a thief in the final accusation; both required. If either fails, unmet. | ST-03 | Record at ST-03: yes / no; unmet if absent | ST-03 record: plate position and final accusation; CL-08, CL-10, EV-10 |
| C3 | OBJ-05 | At ST-03, the DM records whether the 2018 carbon copy is on the public record table and has been read aloud by at least one player other than C3; both required. If either missing, unmet. | ST-03 | Record at ST-03: yes / no; unmet if absent | ST-03 record: carbon copy on table and public reading; CL-06, EV-08 |
| C3 | OBJ-06 | At ST-03, the DM records whether C1's festival log entry states that C3 archived the 2018 sheet; achieved if the entry exists. If absent, unmet. | ST-03 | Record at ST-03: yes / no; unmet if absent | ST-03 record: festival log entry; CL-06 |
| C4 | OBJ-07 | At ST-03, the DM records C4's public announcement of a final podcast decision (publish, pause, or replace); achieved if any decision is announced. If no decision is announced, unmet. | ST-03 | Record at ST-03: yes / no; unmet if absent | ST-03 record: public podcast decision; CL-12 |
| C4 | OBJ-08 | At ST-03, the DM records whether C1's Sunday ceremony plan names Mara Ellery and includes the plate; both required. If either missing, unmet. | ST-03 | Record at ST-03: yes / no; unmet if absent | ST-03 record: ceremony plan; CL-02, CL-03, CL-09, CL-12 |

## 8. DM fairness lines

- Never introduce a clue, event, or accusation absent from the CFT.
- Never release clues early or late because a player is doing well; pacing follows section 4 only, and record actual receipt.
- Never reason for the players; answer only "yes / no / cannot determine".
- Never confirm an L claim proactively; never expose it proactively either — exposure happens through its `exposed_by` clues.
- Never change a criterion, invent missing evidence, or settle an END objective before its ending is selected. Absent evidence means unmet, not a sympathetic ruling.
- If players find an internal contradiction: sections 1.1 and 1.2 (CFT verbatim) prevail; record it live, repair the affected documents afterwards via the CFT change protocol, never patch rules mid-game.

Stage 5 gate: PASS. Cross-references match; briefing is spoiler-safe; all three settlement decisions are specified.

---

# Stage 6 — Final Solution (DM-only)

**Facts Digest (re-injected verbatim from §1.14):**

```
TRUTH: F-01 At 18:05 on Saturday, C2 lifted the Mara Ellery nameplate from the Star Chart and hid it in the equipment cage to stop C1's public apology.
PARTY: F-02 C2 (person); TARGET: F-04 C1's Sunday unveiling and the Star Chart display.
MOTIVE: F-05 C2 wanted to spare C1 public shame over the 2018 timing-sheet change that wrongly blamed Mara Ellery.
METHOD: F-06 C2 lifted the magnet-held plate from the unlatched board, placed it in a green timing bag, and hid it on the top shelf of the equipment cage.
TIME/PLACE: F-07 Saturday 12 September 2026 at 18:05 / F-08 Hall of Tides, Harbourlight Community Sports Centre.
TIMELINE: EV-01 2018 C1 alters sheet; EV-02 16:00 C4 form; EV-03 17:30 C1 tells C2; EV-04 18:05 C2 takes plate; EV-05 18:12 C2 hides bag; EV-06 18:20 C3 finds empty star; EV-07 18:30 PA; EV-08 ST-02 carbon copy; EV-09 ST-03 C4 recording; EV-10 ST-03 cage opens.
KNOWLEDGE: C1 knows F-04, F-08, F-09 and L-01–L-03; C2 knows F-01–F-09; C3 knows F-04, F-08, F-10 and L-03; C4 knows F-02, F-03, F-04, F-07, F-08, F-10 and L-02–L-03.
CLUES: CL-01–CL-04 ST-01; CL-05–CL-08 ST-02; CL-09–CL-12 ST-03.
LIES: L-01 C2 East Deck alibi, exposed by CL-05/CL-11; L-02 C4 neutral claim, exposed by CL-09/CL-12; L-03 C4 saw no one, exposed by CL-05/CL-11.
ENDINGS: END-01 Open Lap if OBJ-01 achieved, OBJ-03 unmet, OBJ-05 and OBJ-07 achieved; END-02 Quiet Handoff if OBJ-03 and OBJ-07 achieved, OBJ-01 and OBJ-05 unmet; END-03 Unfinished Relay fallback, no winners.
```

## 6.1 The truth in full

At 18:05 on Saturday 12 September 2026, C2 (Jonah Reyes) lifted the brass "Mara Ellery" nameplate from the Founders' Star Chart in the Hall of Tides, placed it in a green canvas timing bag, and hid the bag on the top shelf of the equipment cage behind a stack of cones. He did this to stop C1 (Nora Bell) from reading her 2018 confession aloud at Sunday's 11:00 Star Unveiling. C1 had altered the 2018 Harbour Relay timing sheet to hide her own scheduling error; Mara Ellery was blamed for the alteration and left the club. C2 had watched C1 alter the sheet and had kept that secret for years. He wanted to spare C1 public shame, not to steal the plate for money or to hurt the festival.

The truth maps directly to the CFT: F-01 (act and purpose), F-02 (C2), F-03 (person), F-04 (C1's Sunday unveiling and the Star Chart display), F-05 (motive), F-06 (magnet-held plate, green bag, cage shelf), F-07 (18:05 Saturday), F-08 (Hall of Tides), F-09 (2018 alteration), and F-10 (C4 is Mara's son and is podcasting).

## 6.2 Timeline

| Time | Event | CFT | What it proves |
|---|---|---|---|
| 9 June 2018, 14:20 | C1 writes a new finish time on the relay timing sheet while C2 watches from the tent doorway. | EV-01; F-09 | C1 altered the sheet; C2 knew. |
| 12 September 2026, 16:00 | C4 hands C3 a volunteer form naming Mara Ellery as his mother. | EV-02; F-10 | C4 is Mara's son; C3 knows. |
| 12 September 2026, 17:30 | C1 tells C2 she will apologize and unveil Mara's plate on Sunday at 11:00. | EV-03; F-04 | C2 knows the public apology is coming. |
| 12 September 2026, 18:05 | C2 lifts the Mara plate from the Star Chart and slides it into a green timing bag. | EV-04; F-01, F-02, F-03, F-06, F-07, F-08 | The central act. |
| 12 September 2026, 18:12 | C2 places the green timing bag on the top shelf behind the cones. | EV-05; F-06 | The hiding place. |
| 12 September 2026, 18:20 | C3 points to the empty star space and calls C1. | EV-06; F-04 | The loss is discovered. |
| 12 September 2026, 18:30 | C1 announces the missing plate on the PA and asks everyone to stay until 21:00. | EV-07; F-04 | Play begins at 18:35 with public stakes. |
| ST-02 | C3 opens the 2018 archive box; the carbon copy goes on the record table. | EV-08; F-09 | The 2018 record becomes public. |
| ST-03 | C4 plays the 12-second recording: "I took it so she wouldn't have to say it." | EV-09; F-05 | The motive becomes public. |
| ST-03 | C1 unlocks the cage; the green bag is visible. | EV-10; F-06 | Fair recovery of the hidden plate. |

## 6.3 Mechanism and physical proof

The Star Chart board uses two round magnets per brass star and has an open lower latch (CL-01). C3 left the board unlatched at 17:55 when she went to the East Deck to fix the telescope (CL-04). That makes the lift possible without force or a key. The green timing bag is on the top shelf behind the cones (CL-08). C2's account says he lifted the plate at 18:05, put it in the green bag, and hid it so C1 would not read her 2018 confession aloud (CL-10). EV-10 provides a public recovery route if the cage is locked or a player refuses to share.

The camera test is satisfied: every step is a visible action — a hand lifting a brass star, a bag being carried, a bag being placed on a shelf. No step requires a calculation, a star-chart skill, or outside research.

## 6.4 The 2018 wrong and the forgiveness theme

CL-06 is a carbon copy of the 2018 Harbour Relay timing sheet. It shows a crossed-out finish time and a handwritten correction initialled "N.B." C1's booklet and C2's account identify "N.B." as Nora Bell. C1 altered the sheet to hide a scheduling error; Mara Ellery was blamed and left the club (F-09, F-05). C1's Sunday plan is to apologize and unveil Mara's plate (CL-02, CL-03; F-04). C2's note says, "If the plate is there, she will say it all out loud. I can't let her." (CL-07). That note is incomplete by itself; CL-06 supplies the 2018 context that makes it a motive to stop a public confession, not a threat to hide evidence.

The theme "Forgiveness" is structural because C2's motive is to protect C1 from a public apology, while C1's objective is to make that apology public. The solution does not decide whether C1's apology is good or bad; it lets the players choose between a public reckoning (END-01), a private handoff (END-02), and an unfinished account (END-03).

## 6.5 Clue-by-clue explanation

| Clue | What it shows | What it resolves | Route |
|---|---|---|---|
| CL-01 | Magnet-held stars and an open latch on the Star Chart board | The plate could be lifted without force; F-06, F-08 | Public inspection at ST-01 |
| CL-02 | C1 told C2 at 17:30 about the Sunday apology and unveiling | C2 knew the public apology was coming; F-04 | C1 at ST-01; fallback CL-03 |
| CL-03 | Sunday programme lists "A Word from Nora Bell and Star Unveiling" at 11:00 | Public plan and stakes; F-04 | Welcome desk at ST-01; fallback CL-02 |
| CL-04 | C3 left the board unlatched at 17:55 and went to the East Deck | Opportunity and open latch; F-06 | C3 at ST-01; fallback CL-01 |
| CL-05 | 18:06 phone photo shows C2 in the Hall doorway with a green bag | C2 was in the Hall at the incident time; F-02, F-07; refutes L-01 and L-03 | C4 at ST-02; fallback CL-11 |
| CL-06 | 2018 timing sheet with crossed-out time and "N.B." correction | C1 altered the sheet; F-09; supplies context for CL-07 | Archive box at ST-02; EV-08 |
| CL-07 | C2's note: "If the plate is there, she will say it all out loud. I can't let her." | Motive to stop C1's public confession; F-05 | Coat rack at ST-02; fallback CL-10; cross-check CL-06 |
| CL-08 | Green timing bag with "Mara Ellery" brass star on the cage shelf | Plate location and hiding method; F-06 | Cage search at ST-02; fallback CL-10; EV-10 |
| CL-09 | C4's volunteer form lists Mara Ellery as mother | C4 is Mara's son; F-10; refutes L-02 | C3 at ST-03; fallback CL-12 |
| CL-10 | C2 says he lifted the plate at 18:05 and hid it to stop C1's public confession | Full act and motive; F-01, F-03, F-05, F-06 | C2 at ST-03; fallback CL-07 |
| CL-11 | Public shared album has the same 18:06 image and upload log | Independent public proof of C2's presence; F-02, F-07; refutes L-01, L-03 | Archive laptop at ST-03; fallback CL-05 |
| CL-12 | Podcast draft: "My mother, Mara Ellery, was blamed for a sheet she did not change." | C4's identity and motive; F-10; refutes L-02 | C4 at ST-03; fallback CL-09 |

## 6.6 Deception and false leads

L-01 (C2: "I was on the East Deck from 18:00 to 18:20") is refuted by CL-05 and CL-11. The photo is timed 18:06 and shows C2 in the Hall of Tides doorway with the green bag. C1 believes L-01 at the opening; the DM does not confirm it. When the photo is public, C2's alibi fails, but the failure does not by itself prove motive. The players still need CL-07 or CL-10 for why.

L-02 (C4: "I'm just a neutral volunteer; I never met Mara Ellery") is refuted by CL-09 and CL-12. The volunteer form names Mara Ellery as his mother; the podcast draft opens with "My mother, Mara Ellery." C1 and C2 initially believe the neutral-volunteer claim. C3 knows the truth from the form but does not reveal it until ST-03.

L-03 (C4: "I didn't see anyone near the Star Chart before the plate went missing") is refuted by CL-05 and CL-11. C4 took the photo at 18:06; the image shows C2 in the doorway. C4's lie is not the central deception; it is a personal attempt to watch reactions before deciding whether to publish. The DM preserves the claim as a registered lie and lets the photo expose it.

No clue is `deliberately_false`; the lies live in testimony and alibi rows. CL-07 is `incomplete`, not false: it gives the motive only when cross-checked with CL-06. All other clues are reliable. The false leads are therefore attributable to characters, not to fabricated cards.

## 6.7 Solvability and recovery

The central truth has two independent routes. Route A: CL-05 (C4's photo) or CL-11 (public album) places C2 in the Hall at 18:06; CL-08 or CL-10 places the plate in the green bag/cage; CL-07 or CL-10 gives the motive; CL-02 or CL-03 gives the plan. Route B: CL-10 (C2's account) gives act and motive; CL-06 gives the 2018 context; CL-08/EV-10 locates the plate. If C4 refuses to share CL-05, CL-11 is public. If C2 refuses to speak, CL-07 and CL-08 carry motive and method. If C3 refuses to open the archive box, C1 holds the centre key. If the cage is locked, EV-10 opens it. No essential conclusion depends on a single player's willingness to share.

No calculation or specialist knowledge is required. The only apparent "technical" item is the 2018 timing sheet; it is read as a crossed-out time and two initials, not as a timing rule. The Star Chart is a board with magnets, not an astronomy puzzle.

## 6.8 Ending logic

END-01 (The Open Lap) is selected when OBJ-01 is achieved, OBJ-03 is unmet, OBJ-05 and OBJ-07 are achieved. C1 gets the public apology and the plate; C3 gets the record read publicly; C4 makes a podcast decision; C2 fails to stop the public confession. The fixed winners are C1, C3, and C4.

END-02 (The Quiet Handoff) is selected when OBJ-03 is achieved, OBJ-01 and OBJ-05 are unmet, and OBJ-07 is achieved. C1 does not read the confession publicly; C2 succeeds in protecting her from public shame; C4 makes a decision; C1 and C3 fail their primary objectives. The fixed winners are C2 and C4.

END-03 (The Unfinished Relay) is the unconditional fallback. It covers every remaining state, including missing or unrecorded ST-03 results. No winner is declared because the public account remains unsettled; the closing points explain the empty `winner_ids`.

## 6.9 Why the solution is fair

Every premise is obtainable before adjudication: the board and latch (CL-01, CL-04), the plan (CL-02, CL-03), the photo (CL-05, CL-11), the 2018 sheet (CL-06), the note (CL-07), the cage bag (CL-08), C4's identity (CL-09, CL-12), and C2's account (CL-10). The two lies that could mislead are exposed by obtainable clues. The physical mechanism is ordinary. The moral question is left to the players, which fits the warm, hopeful tone and the "Forgiveness" theme.

Stage 6 gate: PASS. The DM-only solution has a complete CFT-backed proof with obtainable premises.

---

# Stage 7 — Mandatory Consistency QA

**Facts Digest (re-injected verbatim from §1.14):**

```
TRUTH: F-01 At 18:05 on Saturday, C2 lifted the Mara Ellery nameplate from the Star Chart and hid it in the equipment cage to stop C1's public apology.
PARTY: F-02 C2 (person); TARGET: F-04 C1's Sunday unveiling and the Star Chart display.
MOTIVE: F-05 C2 wanted to spare C1 public shame over the 2018 timing-sheet change that wrongly blamed Mara Ellery.
METHOD: F-06 C2 lifted the magnet-held plate from the unlatched board, placed it in a green timing bag, and hid it on the top shelf of the equipment cage.
TIME/PLACE: F-07 Saturday 12 September 2026 at 18:05 / F-08 Hall of Tides, Harbourlight Community Sports Centre.
TIMELINE: EV-01 2018 C1 alters sheet; EV-02 16:00 C4 form; EV-03 17:30 C1 tells C2; EV-04 18:05 C2 takes plate; EV-05 18:12 C2 hides bag; EV-06 18:20 C3 finds empty star; EV-07 18:30 PA; EV-08 ST-02 carbon copy; EV-09 ST-03 C4 recording; EV-10 ST-03 cage opens.
KNOWLEDGE: C1 knows F-04, F-08, F-09 and L-01–L-03; C2 knows F-01–F-09; C3 knows F-04, F-08, F-10 and L-03; C4 knows F-02, F-03, F-04, F-07, F-08, F-10 and L-02–L-03.
CLUES: CL-01–CL-04 ST-01; CL-05–CL-08 ST-02; CL-09–CL-12 ST-03.
LIES: L-01 C2 East Deck alibi, exposed by CL-05/CL-11; L-02 C4 neutral claim, exposed by CL-09/CL-12; L-03 C4 saw no one, exposed by CL-05/CL-11.
ENDINGS: END-01 Open Lap if OBJ-01 achieved, OBJ-03 unmet, OBJ-05 and OBJ-07 achieved; END-02 Quiet Handoff if OBJ-03 and OBJ-07 achieved, OBJ-01 and OBJ-05 unmet; END-03 Unfinished Relay fallback, no winners.
```

QA status: initial pass; zero repair rounds; zero simplification rounds. All 17 checks PASS; every Input Constraint Map entry PASS.

## 7.1 K1–K17 Evidence Table

| check | result | evidence | action |
|---|---|---|---|
| K1 | PASS | CFT F-01–F-10; host §1.1–1.2 copies F-01–F-10 verbatim; solution §6.1 repeats F-01–F-10; booklet private_information rows cite F-04, F-05, F-06, F-09, F-10; every card `supports_fact` resolves to a valid F-id (CL-01–CL-12). No second truth or responsibility appears. | — |
| K2 | PASS | F-07 fixes Saturday 12 September 2026 at 18:05; EV-04 18:05, EV-05 18:12, EV-06 18:20, EV-07 18:30 agree; host §1.2 and §5 agree; C2 booklet alibi claims 18:00–18:20 as L-01; CL-05 and CL-11 use 18:06; solution §6.2 matches. | — |
| K3 | PASS | F-06 and EV-04/EV-05/EV-10; CL-01 open latch and magnets; CL-04 17:55 unlatched board; CL-08 green bag on cage shelf; CL-10 C2 account; host §5 events and solution §6.3 reconstruct the same physical sequence with no stray trace. | — |
| K4 | PASS | EV-01–EV-07 are in strict chronological order; EV-08–EV-10 are in-game triggers; ST-01–ST-03 are 30 + 30 + 30 = 90 minutes; host §3 and §5 and solution §6.2 agree; IN playtime = 90. | — |
| K5 | PASS | EV-01–EV-10 participant locations are feasible; C2's false alibi L-01 (East Deck 18:00–18:20) is tested by CL-05/CL-11 (Hall doorway 18:06); C4's location at 18:05 is consistent; host §2 starting positions and booklets' alibi/background agree. | — |
| K6 | PASS | CFT REL has 12 directed rows (4 × 3); each booklet has exactly 3 outgoing rows; C1→C4, C2→C3, C2→C4, C4→C3 use withheld true_relation with scheduled CL-09, CL-06, CL-05, CL-09; host §1.3 and booklets' relationship tables agree within boundaries. | — |
| K7 | PASS | CFT K matrix rows F-01–F-10 and L-01–L-03 match each booklet's `known[]`, `unknown[]`, and `knowable_by_inference[]`; every K has EV/CL/L source, every U has a reason, every I names CL-05/CL-06/CL-07/CL-08/CL-09/CL-10; host §1.3 matches the union of booklet columns. | — |
| K8 | PASS | Booklet public_identity, opening_line, and background contain no F-01 text and no must_conceal leak; C1/C2/C3/C4 private sections stay holder-only; card_text rows restate observable_layer only and carry no CFT IDs or DM flags; host §1 is DM-only. | — |
| K9 | PASS | ST-01 opens CL-01–CL-04; ST-02 opens CL-05–CL-08; ST-03 opens CL-09–CL-12; host §3 and §4 agree by clue ID; every booklet K:CL source is after its stage/trigger; CL-05 has public recovery CL-11; CL-06 has public archive route; CL-08 has EV-10. | — |
| K10 | PASS | L-01 matches C2's alibi and is exposed by CL-05/CL-11; L-02 matches C4's neutral claim and is exposed by CL-09/CL-12; L-03 matches C4's no-witness claim and is exposed by CL-05/CL-11; host §1.5 and solution §6.6 preserve attribution; C2 SEC-03 protects L-01; C4 SEC-07/SEC-08 protect L-02/L-03. | — |
| K11 | PASS | All 12 clues are reliable except CL-07 incomplete; 0 misleading, 0 deliberately_false, so 0 of 12 exceeds one third; CL-07 cross-checks with CL-06; no red herring lacks compatibility; at least one reliable clue (CL-01, CL-03). | — |
| K12 | PASS | Every core fact F-01–F-08 has reliable/incomplete support: CL-10; CL-05/CL-11; CL-10; CL-02/CL-03; CL-07/CL-10; CL-01/CL-04/CL-08/CL-10; CL-05/CL-11; CL-01. Every essential clue has a fallback and independent route; CL-11 is public recovery for CL-05; EV-10 is public recovery for CL-08; two independent routes reach F-01. | — |
| K13 | PASS | Solution §6.1–6.9 states truth, party, motive, method, time, place, order, explains CL-01–CL-12, resolves L-01–L-03, and traces every premise to obtainable clues; no specialist knowledge or calculation is needed. | — |
| K14 | PASS | Booklet names, IDs, relationships, secrets, objectives, and times match host §1–§5 and §7: C1 OBJ-01/02, C2 OBJ-03/04, C3 OBJ-05/06, C4 OBJ-07/08; C2 alibi L-01; C1/C3/C4 knowledge boundaries; DM-only truth and matrix stay out of player copies. | — |
| K15 | PASS | Booklet accounts agree with solution §6.1–6.6; differences are sourced: C2's East Deck claim is L-01; C4's neutral/no-witness claims are L-02/L-03; C1's concealed 2018 act is SEC-01; C4's identity is SEC-07; no unregistered contradiction. | — |
| K16 | PASS | END-01 priority 1, END-02 priority 2, END-03 unconditional priority 3; triggers use ST-03 objective results; all 8 objectives appear in resolved_objectives; settlement table has 8 rows with copied criteria and ST-03 record support; winner_ids match `winner_rule` for every terminal state; END-03 explains empty winners. | — |
| K17 | PASS | TA-01 Running Track → F-09 and EV-01/CL-06; TA-02 Star Chart → F-06 and CL-01/CL-05/CL-08/CL-11; TA-03 Forgiveness → F-05 and F-04/END-01/END-02; host §1.4, booklets, cards, and solution §6.4 all use the three themes; at least two are structural. | — |

## 7.2 Input Constraint Map Gate Results

| Constraint | result | evidence | action |
|---|---|---|---|
| IC-01 Running Track | PASS | TA-01 cites F-09; EV-01/EV-08; CL-06; host §1.4 and §5; solution §6.4. | — |
| IC-02 Star Chart | PASS | TA-02 cites F-06; CL-01, CL-05, CL-08, CL-11; host §1.4 and §4; booklets' public identities. | — |
| IC-03 Forgiveness | PASS | TA-03 cites F-05; F-04; END-01/END-02; solution §6.4 and §6.8. | — |
| IC-04 Four seats | PASS | C1–C4 registry; four booklets C1–C4; host `player_count = 4`; four seats. | — |
| IC-05 Setting | PASS | F-08 is Hall of Tides, Harbourlight Community Sports Centre; EV-01–EV-10 use timing tent, welcome desk, equipment room, Hall, equipment cage; host §0 and §2; booklets public identities. | — |
| IC-06 Genre | PASS | F-01 is a missing-plate social mystery; card_text is non-graphic; host §2/§7 and solution keep light-comedy tone; no genre contradiction. | — |
| IC-07 Tone | PASS | card_text uses plain warm observation; host §2 and §7 closing_points are hopeful; booklets opening lines are characterful, not grim; solution §6.9 is fair and hopeful. | — |
| IC-08 Easy difficulty | PASS | 12 clues; direct photo/note/form/record evidence; one-step cross-checks; no arithmetic or specialist inference; solution §6.7. | — |
| IC-09 Supernatural false | PASS | F-06 is physical; EV-01–EV-10 are natural; CL-01–CL-12 contain no paranormal claim; solution §6.3. | — |
| IC-10 90 minutes | PASS | ST-01 30 + ST-02 30 + ST-03 30 = 90; host §3; IN playtime = 90. | — |
| IC-11 No death/serious injury | PASS | Entire package search: F-01–F-10, EV-01–EV-10, CL-01–CL-12, booklets, host, solution contain no death, serious injury, weapon, or medical emergency. | — |
| IC-12 No supernatural/paranormal | PASS | Entire package search: no ghost, omen, magic, or paranormal explanation; F-06 and CL-08/CL-10 are physical actions. | — |
| IC-13 No specialist knowledge/external research | PASS | All evidence is ordinary programme, photo, note, form, timing sheet, and testimony; no calculation, star science, or outside fact is required; solution §6.7. | — |
| IC-14 ≤3 rounds | PASS | ST-01–ST-03 only; host §3; three stages. | — |
| IC-15 Essential evidence plain | PASS | CL-01–CL-12 use visible objects and plain statements; CL-06 is a crossed-out time and two initials; no calculation. | — |
| IC-16 Fair recovery | PASS | CL-11 public album for CL-05; CL-07/CL-08 for CL-10; CL-03 for CL-02; CL-01 for CL-04; EV-10 opens cage; host §4 recovery rule. | — |
| IC-17 Objectives and endings | PASS | OBJ-01–OBJ-08, one primary and one secondary per character; END-01–END-03 with distinct winners/consequences; host §7.1–7.3. | — |

## 7.3 Release Decision

All 17 K checks PASS. Every Input Constraint Map entry PASS. Language is English; player-facing booklets and card_text respect audience boundaries; DM-only CFT, digest, QA table, clue metadata, and solution are separated. The game is released as the final output.

Stage 7 gate: PASS.
