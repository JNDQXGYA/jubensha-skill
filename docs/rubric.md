## Game Evaluation Rubric (B1–B6)

**Owner:** P5 (Evaluation Designer)

**Basis:** assignment brief, Sections 4–7, 11 (B1–B6 and C), and 12; `DECISIONS.md` D-2, D-3 and D-11. This is an internal, evidence-based operationalisation of the published criteria, not the teaching team's official scoring rubric. Apply it unchanged to the submitted game and new valid-input games.

### Scoring instructions

Every row is worth **1 point**. Assign exactly one of **1** (the full observable standard is met), **0.5** (the stated partial standard is met), or **0** (the standard is missing, contradicted or falls below the partial standard). When evidence is ambiguous, use the lower supported score and document uncertainty. A qualifying absence of optional elements (e.g. no deliberate lies, red herrings or supernatural events) is not penalised where the row explicitly permits it. A completed output lacking required material earns zero on affected rows; do not infer missing content from the intended design.

Use the input with D-3 defaults resolved, the complete generated material, host guide, player booklets, clue cards, final solution and any available Canonical Facts Table (CFT)/QA table. Canonical facts may assist comparison (e.g. the `K` knowledge matrix, `CL-nn` clues, `END-nn` endings and `OBJ-nn` objective-adjudication rules, as ratified in DECISIONS v2.1 and defined in `skill/references/canonical-facts-schema.md`), but DM/player-facing materials must implement them. First reconstruct the truth using player-obtainable evidence, then assess the whole package. See `docs/evaluation-plan.md` for the protocol and critical-defect gates.

For **each** row, report the score, at least one specific evidence location, and a short explanation. For cross-document inconsistencies, identify both incompatible passages and why they cannot both hold (unless the output identifies an intentional lie or unreliable testimony). For missing evidence, identify the expected item and inspected sections. Do not award points simply because the generator's QA table says PASS.

| Category | Maximum |
|---|---:|
| B1 Theme Integration | 5 |
| B2 Constraint Satisfaction and Completeness | 5 |
| B3 Logical Consistency | 7 |
| B4 Solvability and Fairness | 5 |
| B5 Playability and Player Engagement | 5 |
| B6 Narrative Quality | 3 |
| **Total** | **30** |

## B1

**Theme Integration — 5 marks**

Inspect the actual plot, timeline, clues, relationships, conflicts and final solution. Trace each theme to an observable function rather than count keyword mentions. The three items remain fixed regardless of input.

| ID | Observable criterion | 1 point | 0.5 points | 0 points |
|---|---|---|---|---|
| B1.1 | All three items present | Running Track, Star Chart and Forgiveness are all identifiable in the game material. | Exactly two are identifiable. | At most one is identifiable. |
| B1.2 | Meaningful purpose | Each item has a clear consequence for an event, decision, character conflict, clue or player experience. | Exactly two items have a meaningful function; the other is incidental. | At most one item has a meaningful function. |
| B1.3 | Structural roles | At least two items materially change a central mechanism, plot, timeline, clue, relationship, secret, motive or solution if removed. | Exactly one item has such a structural role. | None has a structural role. |
| B1.4 | Functional integration | At least two structural theme uses are traceable through actual game evidence or decisions into the core conflict or final truth; causal links are explained. | Only one such link is demonstrated, or one of two links is weakly explained. | Theme functions are asserted but untraceable, decorative or unrelated to the truth/conflict. |
| B1.5 | Coherent, non-decorative use | The three themes fit the requested setting and connect naturally to play; none simply appears as an unrelated token. | All fit generally, but one connection is noticeably forced or remains isolated. | The use is predominantly ornamental, incoherent or incompatible with the requested setting. |

## B2

**Constraint Satisfaction and Completeness — 5 marks**

Resolve the exact effective input values before scoring. Verify the overview, DM guide, one playable booklet per character, clue material and complete solution, including multiple endings and adjudication. Review all input fields regardless of whether they are explicitly repeated in the output.

| ID | Observable criterion | 1 point | 0.5 points | 0 points |
|---|---|---|---|---|
| B2.1 | Player count and allocation | Exactly the requested number of distinct playable characters, one complete individual character section each, plus a separate DM. | Correct distinct player count and separate DM, but a minor non-essential booklet field is missing. | Wrong count, missing player booklet/character or DM treated as a player. |
| B2.2 | Setting, genre and tone | The scenario, events and writing consistently match the requested/default setting, genre and tone. | Setting is correct, but one aspect of genre or tone is only partly realised without fundamentally changing the game. | Setting is materially wrong, or requested genre/tone is fundamentally ignored. |
| B2.3 | Difficulty and duration | Clue/reasoning complexity reflects the requested/default difficulty; a feasible recommended round schedule fits the requested time (including accusation and ending). | One is only partly evidenced (e.g. plausible duration without adequate round timing), while the other is satisfied. | Difficulty and duration are both ignored, or the game is plainly infeasible within the requested session. |
| B2.4 | Other contract fields | Fixed theme set and effective `supernatural`, `forbidden_elements` and `special_requirements` are all respected; no unsupported assumption overrides the input. | All strict constraints are respected, but a non-essential aspect of a free-text preference is underdeveloped. | Any explicit prohibition, Boolean constraint or mandatory special requirement is violated, or the wrong theme set is used. |
| B2.5 | Complete playable package | Game overview, DM guide with rounds and release rules, character material, clue material with access/reliability, complete solution (truth, cause, motive, mechanism, timeline and clue explanation), and multiple ending/objective rules are present and usable. | All major components exist but a minor required detail needs clarification; the game is still runnable without inventing essential content. | A major component or essential solution/ending information is missing, or significant reconstruction is needed before play. |

## B3

**Logical Consistency — 7 marks**

Compare canonical facts where available with the final player and DM documents. An explicitly labelled deliberate lie, misunderstanding or unreliable testimony with a coherent explanation is not an accidental contradiction. Check the entire package, not isolated statements.

| ID | Observable criterion | 1 point | 0.5 points | 0 points |
|---|---|---|---|---|
| B3.1 | Central truth, cause and motive | One fixed central truth, responsible person/force/cause and motive/conflict agree wherever stated; different endings preserve the same past facts. | The core facts agree, but a minor detail is ambiguous and does not alter the explanation. | Competing incompatible core facts, conflicting cause/motive or an ending changes the truth. |
| B3.2 | Time and event order | Incident time, other important events and their chronological order agree and are feasible across the timeline and accounts. | One minor timing ambiguity/inconsistency can be resolved without changing a key inference. | A material event-order/time contradiction affects the incident, alibi or conclusion. |
| B3.3 | Locations and feasible actions | Character locations, movements and access at relevant events are mutually compatible and physically/within-world feasible. | One non-essential location or transition is underspecified while critical events remain feasible. | An important action, presence or alibi contradicts the established location/access rules. |
| B3.4 | Mechanism and causal sequence | The method/mechanism, relevant world rules and sequence of actions jointly explain the incident and agree across all accounts that assert facts. | A secondary causal transition is weakly described but the core mechanism works. | The central mechanism fails, is contradicted elsewhere, or relies on incompatible rules. |
| B3.5 | Characters and relationships | Identities, responsibilities, relationships, objectives and relevant secrets are compatible across booklets, DM guide and solution. | One minor biographical/relationship discrepancy has no effect on play or solution. | An essential identity, relationship or secret is incompatible across materials. |
| B3.6 | Knowledge boundaries and testimony | Each character's knowledge has a credible source and timing; no impossible early knowledge; deliberate lies/unreliable statements (if present) are distinguishable from genuine facts in DM material. | A non-essential knowledge source or reliability label is unclear, without leaking critical truth. | Impossible essential knowledge, unintended spoiler, or an unexplained false account damages the evidence chain. |
| B3.7 | Cross-document clue and solution integrity | Clue IDs/content, ownership, availability, reliability and meaning agree across player, host and solution material; the solution accounts for the important facts and clues consistently. | A minor clue label/description differs but access, meaning and solution are unaffected. | A key clue or solution contradicts its player/host version, ownership, timing or established facts. |

## B4

**Solvability and Fairness — 5 marks**

Assess what players can reasonably know before the final accusation/reveal, not what the DM knows. For each essential proposition identify the clue, release stage, access rule and inference; test alternative explanations. Solvability must not depend on the evaluator already knowing the intended answer.

| ID | Observable criterion | 1 point | 0.5 points | 0 points |
|---|---|---|---|---|
| B4.1 | Obtainable essential evidence | Every essential clue has a feasible player access route before the final reveal; the host can supply an alternative/recovery route if a necessary clue would otherwise be irreversibly blocked. | Essential clues are obtainable on the intended path, but one avoidable access bottleneck lacks a clear fallback. | At least one essential clue is DM-only, released too late or unobtainable under the intended rules. |
| B4.2 | Evidence supports essential propositions | Player-visible clues substantiate the relevant cause, motive/conflict and method/sequence; the evaluator can reconstruct the chain without private DM facts or external specialist knowledge. | Main conclusion is supported, but one secondary explanatory detail is weakly evidenced. | A material conclusion requires an unsupported assertion, solution-only fact or arbitrary guess. |
| B4.3 | Unique discoverable core solution | The player-view evidence supports an identifiable intended truth and rules out material alternative explanations; plausible false interpretations can be distinguished by evidence. | Intended truth is substantially favoured, but one minor alternative remains underexplained. | A materially different solution is equally compatible with available evidence, or no truth is inferable. |
| B4.4 | Fair misleading material | Red herrings/unreliable evidence, if used, have a logical explanation, remain compatible with the true events and can be recognised or resolved through obtainable evidence. A game without such material may score full if all presented evidence is fair. | One non-essential misleading detail lacks a strong resolution but does not undermine the truth. | Misleading evidence cannot be fairly resolved, contradicts reality without explanation, or forces an arbitrary inference. |
| B4.5 | Reasoning and revelation progression | Clues are staged and their combinations/interpretations allow reasonable deduction by the accusation phase at the chosen difficulty; the solution explains how important clues lead to the truth. | A mostly usable path relies on excessive but still justified hinting, or one inference is insufficiently articulated. | Key deduction is impossible without a direct answer, unsupported twist, or the solution merely declares the truth. |

## B5

**Playability and Player Engagement — 5 marks**

Perform a document-based walkthrough rather than assuming real players will enjoy a narrative. Check each individual character and at least two reachable ending paths. These are design indicators, not measurements of actual player satisfaction.

| ID | Observable criterion | 1 point | 0.5 points | 0 points |
|---|---|---|---|---|
| B5.1 | Meaningful involvement | Every player has a distinct role and can make a meaningful contribution to investigation, negotiation or decision-making; no filler character. | One player has a weaker contribution but still has a useful action, clue or decision. | At least one player is largely irrelevant or has no meaningful contribution. |
| B5.2 | Useful private information and asymmetry | Every player begins with useful private information, and no player knows the whole truth at the start; complementary information gives concrete reasons to exchange or question. | Information is differentiated, but one player's private information is mostly redundant or thin. | Information is mostly identical, one player already has the complete story, or meaningful sharing is unnecessary. |
| B5.3 | Personal objectives and conflict | Every character has a meaningful personal objective and a reason to reveal/hide information or negotiate; objectives, secrets or relationships create tangible competing interests. | All have objectives, but some are generic or lack a consequential interaction/conflict. | A player lacks an objective, or goals/secrets do not motivate any meaningful interaction. |
| B5.4 | Interactive progression | Rounds provide concrete opportunities for discussion, changing interpretations, questioning, accusation and defence; several plausible suspects or conflicting interpretations are sustained as appropriate to the scenario. | Some interactive phases exist, but one mechanism is shallow or discussion is overly DM-directed. | Players mainly listen/read, lack opportunities for reasoning or debate, or the conclusion is effectively predetermined in play. |
| B5.5 | Multiple endings and adjudication | At least two reachable and consequentially distinct endings preserve the truth. DM-facing rules select an ending, adjudicate each character's objectives and determine successful player(s), including ambiguous/overlapping triggers where relevant. | Two meaningful endings exist, but one non-essential adjudication detail needs clarification; the DM can still reach a definite outcome. | Only one ending is reachable, branches change core facts, or the DM cannot determine ending/objective/winner outcomes from the rules. |

## B6

**Narrative Quality — 3 marks**

Score the complete scenario rather than literary flourish, length or sophistication alone. The same standard applies to a brief easy game and to a more complex hard game.

| ID | Observable criterion | 1 point | 0.5 points | 0 points |
|---|---|---|---|---|
| B6.1 | Clarity and readability | Player and host materials are clear, readable, appropriately organised and understandable without unnecessary reconstruction. | Generally readable with occasional confusing phrasing or disorganisation. | Persistent ambiguity or poor organisation materially prevents comprehension. |
| B6.2 | Narrative coherence and connection | Characters, events, discoveries and stakes form one connected scenario with understandable progression and purpose. | The main story is connected but one subplot, transition or character arc feels underdeveloped. | Disconnected passages or incoherent progression undermine the scenario. |
| B6.3 | Economy and supported twists | Repetition is purposeful (e.g. player/DM information boundaries), not excessive; any twist follows from earlier information and feels earned. A game without a twist can score full if it is cohesive and economical. | Minor needless repetition or a secondary weakly prepared twist. | Substantial unnecessary repetition or a major unsupported twist damages the narrative. |

### Result format

Use one row per rubric item (30 rows in total). The example below is a blank schema, not a scored game.

| Item ID | Score (0 / 0.5 / 1) | Evidence locator(s) | Reason / defect ID |
|---|---:|---|---|
| [Item ID] | — | — | — |

Calculate each category subtotal by addition and the raw total as **B1 + B2 + B3 + B4 + B5 + B6**, out of 30. Do not round intermediate marks; category maxima are 5, 5, 7, 5, 5 and 3. Record the internal readiness verdict separately using `docs/evaluation-plan.md`. A single defect may legitimately affect different constructs (e.g. a missing clue harms completeness and solvability); explain each independent impact, rather than imposing an unexplained extra deduction. Compare the before/after row-level scores, not only raw totals.

### Separate assignment-level checks

The rubric is for the **game** quality criteria in B and C. The Skill design/report (A) and technical compliance (D) are separate components. Preserve the full original generated game and exact final input. A substantially identical unseen game, as described in the brief, is an official C-component risk (0/30); apparent manual content rewriting or missing complete final input is a B-component risk (0/30). Flag such conditions separately instead of disguising them with the internal raw B1–B6 score. Do not treat a synthetic internal test as the teaching team's actual unseen assessment.
