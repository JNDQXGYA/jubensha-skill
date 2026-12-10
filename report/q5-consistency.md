## q5 — How Do You Maintain Consistency?

Consistency here is a property of the order of production, not of a final instruction to "be careful". The Skill makes every fact that must not drift exist as data before any prose is written, then checks each document against that data with named, mechanical checks.

### Facts exist before sentences

Stage 1 fills the canonical-facts table in `references/canonical-facts-schema.md`. It fixes the central truth (F-01), the responsible party and type, the affected target, motive, mechanism, incident time and place, then events, characters, relationship edges, secrets, deception register, objectives, clues, stages, endings and the knowledge matrix. Each row is one declarative sentence with an ID; later documents cite IDs instead of restating facts.

The table is kept small (1,200–1,600 words), stable (IDs are never renamed or reused), and re-injected as a digest of at most 400 words at the start of every later stage instead of trusted to memory. Stage order is fixed: facts, events, characters, relationships, secrets, lies, objectives, stages, clues, knowledge, endings. The knowledge matrix is filled last because it is a join over everything before it: a cell can say "knows" only if an event, clue or recorded conversation gives that character a source.

The timeline lives in the same table: backstory events carry absolute times in strict order, in-game events carry triggers, and every alibi, clue timestamp and solution reconstruction is checked against that order.

### The knowledge boundary is a table, not an intention

For every character and material fact, the matrix records knows (with source), does not know (with reason), or can infer (with the clue needed). A booklet copies its column; the host guide compiles all columns. If a booklet reveals something the matrix marks "does not know", the text is wrong even if it reads well. The same table defines each character's information boundary — what they may reveal, must conceal, or can only infer — and enforces that no booklet contains F-01 verbatim: only the responsible party or a direct witness may "know" it, and then only as a fact to conceal.

Locations and relationships get the same treatment. Every character has one location per event, and every alibi is tested against the true location; a false alibi must name the secret it protects. Relationships are an edge list with exactly n(n−1) directed pairs, so an asymmetry is a recorded choice, and both booklets must contain the reverse edge.

### Clues carry an owner, a stage and a fallback

Each clue records when it becomes available, who can access it, which fact it supports, whether it is reliable, incomplete, misleading or deliberately false, and what it cross-checks against. Essential clues — those supporting the truth, the party, the affected target, the motive, the mechanism, the time or the place — need a fallback and two independent access paths. Red herrings must state why they mislead and why they fit the true timeline; a red herring that cannot is a contradiction.

Deliberate lies are separated from errors by a register. Every false statement has a speaker, the fact it contradicts, an intent and at least one obtainable clue that can expose it. False alibis and deliberately false clues point into the same register. At repair time this matters: a registered lie is not a defect, and "fixing" it would destroy the design. An unregistered contradiction is always a defect.

### The final pass is a checklist, not a vibe

`references/consistency-checklist.md` defines seventeen checks in four passes — facts, world, information, output. Each names what to compare, what counts as a pass, and what to do on failure. The pass produces one row per check, and a PASS without an ID or a short quotation is invalid. The checks cover the brief's list item by item, from one truth and incident timing to solvability, solution checking, and booklets against the host guide and against the solution.

Booklets are also checked against each other: every relationship in one booklet must exist in the other, and every concealment one character carries must appear as a concealment obligation in that character's own material. A contradiction between booklets is a class A defect for whichever one drifted from the table.

Failures are classified before anything is rewritten. Class A is a document defect: the section drifted, so it is regenerated from the table. Class B is a fact defect: the table is inconsistent, so every dependent document is regenerated and the full pass reruns. Class C is a registered deception: verified, not repaired. Class D is a missing fact: appended with a new ID, and the documents that must cite it are regenerated. The pass may repeat twice; after that the design is simplified rather than patched, because a third patch usually creates a new inconsistency elsewhere.

### Why this survives a changed input

Nothing here depends on the Set 9 story. The tables are filled from the input and kept with that game, never reused; the templates contain no names, places or plots; the checks compare documents to whatever table the current input produced. The unseen test changes the input, so it changes the table, and the same checks run against the new one. That is the difference between a Skill with a consistency strategy and a Skill with one very consistent story.
