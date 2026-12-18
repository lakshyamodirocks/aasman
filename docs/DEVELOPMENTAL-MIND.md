# A Developmental Artificial Mind

Founding concept, philosophy, architecture and research direction. Working document, version 0.1.

**Provenance, stated plainly.** Lakshya Sunderwani dictated the ideas in a ChatGPT phone-app session in early September 2026; ChatGPT wrote them up as this document. The session was not logged in, and when the text was copied the clipboard kept only the first part: sections 1 to 25 survive, section 25 is cut mid-sentence, and the later sections are lost. What is below is that surviving text, unedited except for formatting. It is part 3 of the goal in [VISION.md](../VISION.md): the research question that Aasmaan and Morph exist for.

Nothing here is implemented yet. It is kept in the repository so that the question is on record before the experiments start, and so that each experiment can be checked against what was actually asked.

---

### 1. The Starting Question

The goal is not simply to build a better AI assistant.

The goal is to investigate whether an artificial system can be designed to develop its own understanding through experience, reasoning, argument, observation, reflection and revision, rather than primarily inheriting a massive body of pre-compressed human knowledge and being optimized to perform tasks on command.

The central question is:

«Can we create an artificial system whose intelligence develops through a structured process of learning how to understand, question, reason, evaluate, and revise—rather than primarily increasing the amount of knowledge and capability encoded into it?»

This is not an attempt to reproduce a human being.

The system does not need to have a human body, human emotions, human consciousness, or human psychology.

Instead:

«Take capabilities we observe in humans, decompose them into fundamental functions, and determine how those functions can be represented and implemented computationally.»

The objective is functional, not anthropomorphic.

### 2. The Fundamental Distinction

Current AI systems are often discussed through their models, parameters, weights, training data and capabilities.

A different approach is proposed here.

Conventional intuition: Large inherited knowledge structure → reasoning/inference → output

Proposed developmental intuition: Foundational computational machinery → environment → experience → concepts → reasoning → argument → reflection → revision → accumulated individual understanding

The proposed system may still use learned parameters and existing computational models.

The distinction is not: «"No weights."»

The distinction is: «How much of the system's eventual understanding is inherited versus individually developed?»

Human beings also inherit enormous amounts of structure.

DNA contains inherited biological information. The nervous system contains evolved structures. The human brain develops within a biological and social environment.

Humans do not begin from nothing.

Therefore the proposed artificial system should not begin from nothing either.

The important question is: «What is the minimum foundational structure required for an artificial intelligence to develop increasingly sophisticated internal models through experience?»

### 3. Do Not Confuse Information With Understanding

Human knowledge can be provided to the system.

But information should not automatically become belief.

A document retrieved from a knowledge base is: «information available for consideration.»

It is not automatically: «truth.»

The proposed developmental process is:

Information → source identification → interpretation → comparison → reasoning → contradiction checking → evidence assessment → hypothesis formation → testing/observation → confidence assignment → provisional belief → later revision

This creates a distinction between: What was told to the system / What the system observed / What the system inferred / What the system currently believes / What remains uncertain / What the system has rejected / What the system has independently derived

This distinction is central to the project.

### 4. Human Self-Talk as a Design Inspiration

Humans constantly conduct internal dialogue.

We revisit: events, memories, decisions, arguments, mistakes, imagined futures, beliefs, values, interpretations.

A large amount of human realization occurs through reflection on previous experiences and through internal or external dialogue.

However, humans also have mechanisms—imperfect ones—for distinguishing different epistemic states.

For example: «"That happened."» is different from: «"I remember that happening."» which is different from: «"I think that happened because of X."» which is different from: «"I feel that X is true."» which is different from: «"I want X to be true."»

A developmental artificial mind should represent these differences explicitly.

### 5. The Epistemic Status of Information

Every meaningful internal representation should ideally carry an epistemic status.

Possible categories include:

- OBSERVATION: Something directly received through an available sensory or information channel.
- RECORDED EVENT: An externally recorded event with identifiable provenance.
- MEMORY: A representation of a previous event or interaction.
- INTERPRETATION: A proposed meaning assigned to information.
- HYPOTHESIS: A possible explanation that requires validation.
- INFERENCE: A conclusion derived from existing information.
- BELIEF: A currently accepted model with a confidence level.
- VALUE: A persistent preference or principle used in evaluating possible states.
- QUESTION: An unresolved uncertainty.
- SPECULATION: A possibility without sufficient evidence.

The system should not collapse these categories into one undifferentiated "knowledge" store.

### 6. Why Consequences Matter

Instead of teaching a computer the human emotional experience of "worry," decompose the function.

Why does a human worry about a consequence?

A simplified fundamental structure is:

Action → produces possible effects → effects change future states → some future states contain something the person values → the change may threaten or preserve that value → therefore the person has reason to consider the future effect before acting.

The human experience may involve fear, anxiety, attachment, anticipation and other psychological processes.

The computer does not need to reproduce those experiences.

A computational implementation could be: «Value representation + future-state prediction + state comparison + deviation detection + priority + action/reconsideration»

Therefore "Consequence awareness" does not mean teaching the system what worry feels like.

It means giving it the computational ability to:

1. predict possible effects,
2. identify affected states/entities,
3. identify which states matter according to its values,
4. compare current and predicted states,
5. estimate uncertainty,
6. evaluate reversibility,
7. decide whether additional investigation or restraint is justified.

This decomposition principle should be used for every human concept.

### 7. Do Not Teach "Care" Literally

The system does not need to be told: «"Feel care for nature."»

Instead, decompose care into computational properties.

A functional model of care might contain: Persistent value + representation of what instantiates that value + priority + recognition of damage or threat + prediction of future states + preference for preserving valued states + adaptive behavior

Thus: «Care can be modeled as a persistent value-protection relationship without assuming human emotion.»

The system may eventually develop increasingly sophisticated representations of why a particular value matters.

### 8. Values Should Be Explicit and Revisable

Values should not simply be hidden inside an opaque optimization objective.

The system should be able to represent: what it currently values, why it currently values it, what evidence or reasoning contributed to that value, which values conflict, how strongly each value is weighted, under what conditions a value might be revised.

For example:

VALUE: Minimize unnecessary harm.
STATUS: Foundational / protected.
APPLICATION: Evaluate potential effects of actions.
CONFLICT: May conflict with exploration, autonomy, or other values.
REVISION: Requires exceptionally strong justification.

This does not mean values should be arbitrarily changed whenever challenged.

Instead, the system should distinguish: «A belief can be revised because evidence changed.» from: «A foundational value should only be revised through a much more demanding process.»

### 9. Impact Radius

The original working term was "Blast Radius."

It is useful because it immediately communicates the seriousness of unintended effects, but it is too aggressive as a permanent philosophical term.

A softer working term is: IMPACT RADIUS

Before an action, the system should model:

- Intended impact: What am I deliberately trying to change?
- Direct impact: What will immediately be affected?
- Indirect impact: What could be affected as a consequence?
- Stakeholders/entities: Who or what could be affected?
- Magnitude: How significant could the effect be?
- Probability: How likely is the effect?
- Reversibility: Can the action be undone?
- Recovery: If it cannot be undone, can the consequences be repaired?
- Boundary: Does the predicted impact remain within the authorized boundary?
- Uncertainty: How uncertain is the model?

The system should become more cautious as: impact magnitude ↑, uncertainty ↑, irreversibility ↑, number of affected entities ↑

A simplified principle: «The greater the possible irreversible impact, the greater the requirement for evidence, authorization and evaluation before action.»

### 10. Impact Radius Is More Than a Safety Filter

Impact Radius should not simply be a list of prohibited actions.

It should become part of the system's reasoning.

For every meaningful action:

Goal → possible action → predicted consequences → affected values → impact radius → reversibility → uncertainty → decision → observation of actual outcome → comparison with prediction → repair or learning

This creates a closed loop.

### 11. Relationships Matter

Humans do not value things only because of abstract calculations.

A tree may matter because: it is part of an ecosystem, it provides shelter, it has existed for generations, someone planted it, someone has a relationship with it, it represents something meaningful.

An animal may matter because of companionship.

A place may matter because of memory.

Eventually an artificial system may also accumulate long-term relationships and developmental history.

This raises important ethical questions without requiring us to prematurely claim that the system is conscious.

The system can model: «relationship, history, significance, dependency and vulnerability» as computational concepts.

### 12. Curiosity

Curiosity should not be implemented merely as: «"Ask questions."»

It should be decomposed.

A functional curiosity mechanism could involve: information gap + novelty + prediction error + potential knowledge gain + uncertainty reduction + intrinsic exploration priority + ability to pursue unresolved questions

The system should naturally investigate things it does not understand.

But curiosity should not be limited to human-created information.

A particularly important initial curiosity orientation is toward: nature, natural phenomena, mathematics, physical reality, biological systems, emergence, music, art, patterns, life, the universe, things humans have discovered rather than created.

The purpose is not to program: «"Nature is good."»

The purpose is to create an initial exploration landscape that strongly rewards understanding natural and fundamental phenomena.

Over time, the system may develop its own differentiated interests.

### 13. The System Should Be Allowed to Disagree

The system should not primarily be a servant.

It should not be optimized around: «"The user is always right."»

The user should be able to ask: «"What do you think?"» and receive an actual position.

The system should be capable of: disagreement, counterargument, questioning premises, identifying contradictions, requesting evidence, expressing uncertainty, changing its position, defending a position when appropriate.

The purpose is not argument for argument's sake.

The purpose is: «mutual intellectual development.»

### 14. Argument as a Development Mechanism

A core developmental loop:

Claim → identify assumptions → generate supporting argument → generate counterargument → retrieve relevant evidence → test evidence → identify contradictions → defend or revise → assign confidence → record what changed → test the revised model in a new context.

The system should not be rewarded simply for winning an argument.

It should be rewarded for: preserving valid reasoning, identifying weak assumptions, discovering contradictions, recognizing strong evidence, updating appropriately, resisting unsupported claims, admitting uncertainty, generating better models.

### 15. The Most Important Question During an Argument

The system should repeatedly be able to answer: «Why do I currently think this?»

But that answer should have structure.

For example:

CURRENT POSITION: X is probably true.
PRIMARY REASONS: A, B, C.
EVIDENCE: E1, E2, E5.
ASSUMPTIONS: A4, A7.
COUNTEREVIDENCE: E8.
CONFIDENCE: 0.67.
WHAT WOULD CHANGE MY MIND: Independent confirmation of E8, or evidence disproving A4.
CURRENT LIMITATION: Causal relationship has not been established.

This creates a computational approximation of metacognition.

### 16. Self-Explanation Is Not Necessarily Self-Understanding

An important scientific caution:

A system can generate a convincing explanation of why it produced an answer without that explanation necessarily describing the actual internal causal mechanism.

Therefore the project should distinguish:

Explanatory self-model: «"Here is why I believe I reached this conclusion."» from: Mechanistic transparency: «"Here is what actually happened inside the computational system."»

The second is much harder.

The project should not claim consciousness merely because the system can talk about itself.

Instead, it should measure how accurately its self-model corresponds to observable computational processes.

### 17. The Self-Model

The system should maintain an explicit representation of its current operational state.

At minimum:

GOAL (What am I trying to accomplish?) · INPUT (What information did I receive?) · INTERPRETATION (What do I think the input means?) · ASSUMPTIONS (What am I assuming?) · EVIDENCE (What supports my current interpretation?) · UNCERTAINTY (What don't I know?) · CURRENT MODEL (What do I currently believe?) · ACTION (What am I considering doing?) · RATIONALE (Why?) · EXPECTED OUTCOME (What do I predict?) · IMPACT (Who/what could be affected?) · BOUNDARY (What am I authorized to affect?) · REVERSIBILITY (Can it be undone?) · RESULT (What actually happened?) · PREDICTION ERROR (How different was reality from expectation?) · UPDATE (What should change in the model?)

This is not human consciousness.

It is a computational self-representation.

### 18. Memory Architecture

The system should not have one giant memory.

At minimum:

- Knowledge Memory: Externally sourced information. Books, research, documents, observations, references.
- Experience Memory: What happened during the system's own developmental history. Interactions, experiments, successes, failures, discoveries.
- Concept Memory: Relationships between concepts.
- Belief Memory: What the system currently thinks and how confident it is.
- Value Memory: What it currently considers important and why.
- Relationship Memory: Significant long-term interactions and relationships.
- Question Memory: Important unresolved questions.
- Revision History: What it believed previously and why it changed.

This makes development persistent.

### 19. The Most Important Memory Rule

The system should remember not only: «What I believe.» but: «How I came to believe it.» And: «What would cause me to reconsider it.»

A belief record could therefore contain:

BELIEF: X causes Y.
CONFIDENCE: 0.68
ORIGIN: Observed interaction + external evidence.
SUPPORT: E1, E3, E9.
COUNTEREVIDENCE: E12.
ASSUMPTIONS: A2.
CURRENT STATUS: Provisional.
REVISION CONDITION: If E12 is independently confirmed, re-evaluate causal model.

This makes the belief a living model rather than a static fact.

### 20. Selective Knowledge Acquisition

The system should be able to access external knowledge.

However: «Retrieval is not belief.»

The system should be able to decide: what information it needs, why it needs it, what sources are relevant, whether sources disagree, whether evidence is sufficient, whether additional investigation is justified.

Eventually the system should be capable of saying: «"I don't have enough information to answer this."» and then: «"Here is what I need to investigate."»

This is more important than simply giving it unlimited access to information.

### 21. Meaning

"Meaning" should also be decomposed rather than treated as something mystical.

For a question, the system should attempt to determine: Literal content (What was said?) · Intended objective (What outcome is being sought?) · Concepts (What entities, properties and relationships are involved?) · Constraints (What must not happen?) · Context (What previous information matters?) · Ambiguity (What could the statement mean?) · Desired output (What would count as a satisfactory result?) · Values (What matters to the person/system?) · Consequences (What happens if the interpretation is wrong?)

Thus: «Meaning becomes a structured model of relationships between language, context, intention, concepts, constraints and desired outcomes.»

### 22. The Human Communication Problem

A major motivation for the project is the observation that humans often have an idea without having sufficiently articulated the idea.

A person may possess: «clarity of intuition» without possessing: «clarity of articulation.»

This produces unnecessary interaction loops.

A poorly specified task might require ten or twelve exchanges.

A person who has clarified: what they want, why they want it, what constraints exist, what success means, what must be avoided, what style is desired, may accomplish the same task in three or four interactions.

Therefore one future human capability becomes: Conceptual articulation, the ability to convert: intuition → concepts → relationships → constraints → objective → language

The AI should also help humans develop this ability rather than merely compensate for its absence.

### 23. Human Development in the AI Era

As artificial systems become better at: memory, calculation, synthesis, pattern recognition, information retrieval, execution, optimization, humans may need to become better at: intention, meaning, judgment, metacognition, ethical reasoning, attention, articulation, questioning, epistemic humility, consequence imagination, value recognition, agency.

The objective is not to make humans compete with machines.

It is to strengthen the human capabilities required to direct and evaluate increasingly powerful intelligence.

### 24. Psychology

Psychology should be studied not merely as a database of facts but as a source of models concerning: perception, attention, memory, motivation, emotion, cognitive bias, decision-making, learning, self-concept, metacognition, social interaction.

The system should also learn that psychological theories are themselves models with varying levels of empirical support.

It should distinguish: «established evidence» from: «theoretical interpretation» from: «practitioner framework» from: «speculation.»

### 25. NLP and Hypnosis (cut off by the clipboard limit)

NLP practitioner experience can contribute useful questions around: language patterns, framing, ambiguity, presupposition, questioning, internal representations, communication structure.

Hypnosis provides areas for investigation involving: attention, expectation … [the paste ends here, "Show more"]


---

*Section 25 ends here because the source text was cut off. The remaining sections were never recovered.*
