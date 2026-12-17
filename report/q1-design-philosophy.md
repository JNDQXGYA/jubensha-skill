---
status: draft
owner: P1
---

## q1

### Design Philosophy

The Skill turns a structured request into a game that four to six people can play with a host. It aims to give each player a reason to act, enough evidence to investigate, and a personal outcome they can understand. Those goals shape the design more than any particular mystery premise. A host should be able to run the game from its materials, and a different valid input should lead to a different case.

### One source of facts

The Canonical Facts Table (CFT) is built before the narrative. It fixes what happened, who could have observed it and what evidence survives. These decisions affect several documents at once. A change to the incident time, for example, can invalidate an alibi, a clue timestamp and the solution's explanation. A shared table with stable identifiers gives the model a place to resolve those dependencies before drafting. It also lets a reviewer trace a disputed statement to a specific record.

The Skill controls the order of work. The schema defines the facts and validation gates, the checklist defines the final comparisons and repairs, and the templates define how information is presented to the host and players. A compatibility check catches missing rules or fields before generation starts. This division lets each document serve its audience while drawing from the same source, and leaves one place to update a shared rule when a review identifies a design defect.

### Fair investigation and meaningful choices

The knowledge matrix makes partial information deliberate. A booklet gives its holder an opening perspective, including confirmed knowledge, gaps and possibilities for inference. Later observations and disclosures can expand that perspective. This timing matters because merely offering a search opportunity can create a productive choice, while treating every available clue as already known removes that choice. The host retains the complete picture and distributes material as play permits.

Solvability is a design constraint from the first draft of the facts. An essential conclusion needs evidence the players can obtain and an alternative route if a key clue is missed. Unreliable testimony and misleading clues can create disagreement because there is evidence players can use to resolve it. The solution must explain that reasoning in terms of the evidence available during play.

The ending tree and personal objectives are fixed before any booklet is written. That order lets every player receive a playable objective with an observable test and lets the host record the decisions that can affect settlement. Branches can change the consequences of a discovery while preserving the evidence and history the players have been investigating. The host can select the ending, assess objectives and determine who succeeded from the play record.

### Portability and unseen inputs

The staged workflow keeps each generation task focused. A short facts digest and the relevant table rows accompany each drafting step, and templates provide a concrete structure for the document being written. This reduces how much context a general-purpose instruction model of approximately 70B parameters or fewer must reconcile at once. Final QA restores the full fact context so it can compare across documents. This is a design choice whose effectiveness still needs evaluation in model runs.

The Skill accepts input in any language and uses English for the game and its QA evidence. Stable field names and identifiers link each output to the same records. For an unseen input, the Skill builds a fresh CFT from the supplied setting and constraints. The three theme items stay fixed, while the case, people and routes to evidence are designed afresh.
