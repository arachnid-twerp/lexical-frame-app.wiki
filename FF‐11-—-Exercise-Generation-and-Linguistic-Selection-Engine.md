# FF-11 — Exercise Generation and Linguistic Selection Engine

Project: FluencyFrames

Version: 0.1

Date: 10 December 2026

Status: Initial architectural specification

---

## 1. Purpose

This document establishes the architecture through which FluencyFrames selects, contextualises, presents and assesses linguistic material.

The exercise generation engine must combine:

- Authoritative lexical content.
- Authoritative grammatical content.
- Learner-specific learning priorities.
- Universal story arcs.
- Dynamically generated scenarios.
- Appropriate exercise frames.
- Structured assessment and learning evidence.

The objective is to facilitate progressive linguistic integration and grammatical mastery through meaningful contextual learning.

## 2. Fundamental architectural principles

The exercise generation architecture must observe the following principles:

- The authoritative curriculum determines what is learned.
- The learning engine determines what requires attention.
- The narrative architecture establishes communicative circumstances.
- The AI generation engine determines how selected material can be contextualised.
- The exercise frame architecture determines how learning activities are presented.
- The assessment architecture determines what linguistic capabilities have been demonstrated.
- Recorded learning evidence informs subsequent learning priorities.

These responsibilities must remain logically distinguishable.

The AI must not independently determine the authoritative curriculum or directly control learner mastery scores.

## 3. Authoritative curriculum

FluencyFrames will use two principal authoritative linguistic inventories.

### 3.1 Lexical curriculum

The lexical curriculum is based on the project owner's existing revised WordNet-based inventory of approximately 5,000 base senses.

The source inventory includes:

- Base senses.
- Associated lexical items.
- Individual lexical item records.
- Lexical forms.
- Lexical chunks.
- Relevant linguistic properties.

Individual lexical item records provide authoritative information concerning the meaning, usage and linguistic behaviour of each lexical item.

The exact source fields and relationships will be established following inspection of the existing lexical database.

### 3.2 Grammatical curriculum

The grammatical curriculum is based on the project owner's existing revised Cambridge B1–C2 grammatical can-do inventory.

The source inventory includes:

- Main grammatical topics.
- Individual grammatical can-dos.
- Specific instructional descriptions.
- Approved reference sentences.
- Existing classifications and hierarchical relationships, where available.

Each grammatical can-do defines a specific grammatical capability that the learner may develop and demonstrate.

### 3.3 Curriculum authority

The AI must use authoritative curriculum records when generating and assessing learning activities.

AI-generated examples must not automatically become authoritative curriculum records.

AI-generated linguistic information must not overwrite existing authoritative definitions, grammatical properties or usage restrictions.

## 4. Learning methodology

The exercise generation architecture must support the FluencyFrames Three Rs methodology.

### 4.1 Rumination

Rumination supports deliberate examination and understanding of linguistic material.

Activities may involve:

- Examination of lexical meanings.
- Comparison of related lexical units.
- Examination of lexical forms.
- Exploration of lexical chunks.
- Examination of grammatical behaviour.
- Analysis of contextual examples.
- Consideration of semantic and pragmatic distinctions.

### 4.2 Re-exposure

Re-exposure provides repeated encounters with previously encountered linguistic material.

Re-exposure should occur within meaningful and, where appropriate, varied contexts.

Re-exposure does not necessarily require the learner to produce the target material.

### 4.3 Repetition

Repetition provides opportunities for the learner to retrieve and produce linguistic material.

Repetition should progressively reduce dependence on:

- Explicit prompts.
- Recognition-based assistance.
- Provided lexical material.
- Provided grammatical structures.
- Previously memorised examples.

The objective is increasingly independent and accurate contextual production.

## 5. Separation of lexical and grammatical learning

Lexical integration and grammatical performance are distinct learning dimensions.

A learner may demonstrate:

- Accurate lexical retrieval with inaccurate grammatical production.
- Accurate grammatical production with inappropriate lexical selection.
- Successful communicative production without demonstrating an intended target.
- Multiple lexical and grammatical capabilities within a single response.

The exercise generation and assessment architecture must support these distinctions.

Lexical and grammatical learning evidence must remain independently identifiable.

## 6. Linguistic eligibility

Before linguistic material enters the exercise generation process, its eligibility must be established.

Eligibility may depend on:

- Curriculum release status.
- Applicable prerequisite conditions.
- Learner-specific learning progression.
- Exercise frame requirements.
- Relevant pedagogical constraints.
- Availability of authoritative linguistic information.

Unreleased linguistic material must not be treated as an existing learner deficiency.

The use of incidental language outside the intended target inventory must remain distinguishable from formal assessment of that language.

The applicable release architecture is established in FF-05 and FF-06.

## 7. Linguistic candidate pools

The proposed exercise generation architecture uses independently maintained lexical and grammatical candidate pools.

Candidate pools represent linguistic material that is eligible for selection during scenario and exercise generation.

The pools should be sufficiently broad to allow the AI to select natural combinations of linguistic material.

They must not be restricted unnecessarily to a single predetermined lexical target and a single predetermined grammatical target.

Candidate pools may be generated dynamically from learner state and authoritative curriculum records.

The physical storage and calculation methodology will be established during implementation design.

## 8. Lexical candidate pool

The lexical candidate pool contains eligible lexical material requiring learning attention.

Depending on the learning activity, candidates may reference:

- Base senses.
- Lexical units.
- Lexical forms.
- Lexical chunks.
- Relevant lexical usage patterns.

The appropriate granularity of lexical candidates will be determined following inspection of the source inventory.

Each candidate must remain traceable to its authoritative linguistic record.

The lexical candidate pool should reflect the learner's current lexical integration requirements.

## 9. Grammatical candidate pool

The grammatical candidate pool contains eligible grammatical can-dos requiring learning attention.

Each candidate should reference a specific authoritative grammatical can-do.

The associated information may include:

- Grammatical topic.
- Can-do description.
- Approved reference sentences.
- Relevant grammatical restrictions.
- Release status.
- Learner-specific performance information.

The grammatical candidate pool should reflect the learner's current grammatical development requirements.

## 10. Candidate prioritisation

Candidates within each pool should be ranked according to learner-specific pedagogical priorities.

Potential prioritisation factors include:

- Time since previous exposure.
- Time since previous successful retrieval.
- Time since previous independent production.
- Current integration or mastery.
- Previous production failures.
- Previous assessment results.
- Previous assistance requirements.
- Contextual diversity.
- Newly released material.
- Frequency of previous selection.
- Applicable review scheduling requirements.

The precise weighting and combination of these factors remain unresolved.

Candidate priority must be calculated by the learning engine rather than being determined solely by the AI generation engine.

## 11. Exposure and production history

Exposure and production must remain distinct.

Encountering a lexical unit within a generated dialogue is not equivalent to independently retrieving and producing that lexical unit.

Encountering a grammatical structure is not equivalent to demonstrating the corresponding grammatical capability.

The learning engine should maintain sufficient evidence to distinguish:

- Previous exposure.
- Recognition.
- Guided retrieval.
- Assisted production.
- Independent production.
- Accurate production.
- Inaccurate production.

The precise evidence classifications and their contribution to learning progression will be established in accordance with FF-06.

## 12. Linguistic selection strategy

The generation engine should receive ranked candidate pools rather than an unnecessarily restrictive list of compulsory targets.

The AI should be permitted to select compatible combinations of lexical and grammatical material.

Selection should consider:

- Candidate priority.
- Semantic compatibility.
- Grammatical compatibility.
- Narrative relevance.
- Communicative authenticity.
- Exercise frame suitability.
- Learner-specific pedagogical requirements.

The highest-ranked lexical candidate and the highest-ranked grammatical candidate may not always combine naturally.

The architecture should permit selection of alternative high-priority candidates when this produces a more effective learning activity.

The AI must not be required to combine unrelated linguistic material merely because individual candidates have high priority.

## 13. Prevention of target neglect

Flexible linguistic selection must not result in persistent neglect of difficult or inconvenient linguistic targets.

The learning engine should monitor selection and exposure history.

Potential mechanisms include:

- Increasing priority for repeatedly deferred candidates.
- Establishing maximum acceptable review intervals.
- Generating alternative scenarios.
- Selecting alternative exercise frames.
- Establishing compulsory review targets where necessary.
- Reducing the influence of contextual convenience when a target becomes overdue.

The exact mechanisms remain to be established.

The learning engine must retain ultimate control of pedagogical coverage.

## 14. Linguistically informed scenario generation

The scenario generation engine should use the available linguistic candidate pools when establishing new scenarios.

The universal story arc establishes:

- Interpersonal relationship.
- Interlocutor role.
- Learner objective.
- Broad narrative progression.

The available linguistic material may inform:

- Scenario setting.
- Subject matter.
- Relevant circumstances.
- Character motivations.
- Problems and opportunities.
- Narrative developments.

The AI should retain substantial freedom to select circumstances that accommodate the available linguistic material naturally.

Scenario generation must comply with FF-10.

## 15. Scenario continuity

Where an existing scenario remains active, exercise generation should consider its established narrative state.

Relevant information may include:

- Current narrative phase.
- Established characters.
- Previous interactions.
- Relevant facts.
- Learner actions.
- Unresolved problems.
- Current communicative objectives.

The AI must not arbitrarily contradict established scenario facts.

However, scenario continuity must not prevent the learning engine from addressing important linguistic priorities.

Where an existing scenario cannot naturally accommodate relevant targets, the system may use:

- A related narrative development.
- A contextualised learning activity that does not advance the narrative.
- A different exercise frame.
- An alternative scenario.
- A dedicated review activity.

The precise selection rules remain unresolved.

## 16. Scenario generation and exercise generation

Scenario generation and exercise generation are related but distinct responsibilities.

### 16.1 Scenario generation

Scenario generation establishes the broader communicative circumstances.

It determines the characters, setting, relevant motivations, stakes and potential narrative progression.

### 16.2 Exercise generation

Exercise generation establishes an individual learning activity.

It determines:

- Selected linguistic targets.
- Applicable exercise frame.
- Contextual information.
- Learner instructions.
- Interlocutor contributions, where applicable.
- Permitted assistance.
- Intended learning evidence.
- Relevant assessment criteria.

A scenario may support multiple exercise instances.

Candidate pools may be recalculated between exercise instances as learner state changes.

## 17. Exercise frame selection

The generation engine must operate within an approved inventory of exercise frames.

Exercise frames define the structural and pedagogical characteristics of learning activities.

Potential exercise frame categories include:

- Linguistic examination.
- Contextual interpretation.
- Recognition.
- Guided retrieval.
- Controlled production.
- Contextual production.
- Independent communicative production.

These categories are illustrative rather than an approved exercise frame inventory.

The complete exercise frame architecture will be established in FF-12.

## 18. Exercise generation inputs

An exercise generation request may include:

- Learner-specific learning state.
- Ranked lexical candidate pool.
- Ranked grammatical candidate pool.
- Authoritative lexical records.
- Authoritative grammatical can-do records.
- Relevant reference sentences.
- Active story arc.
- Current scenario state.
- Applicable narrative phase.
- Available exercise frames.
- Permitted assistance level.
- Recent exercise history.
- Relevant approved reference examples.
- Generation instructions.
- Applicable validation requirements.

Only information necessary for generation should be supplied to the AI provider.

The precise request structure will be established during implementation design.

## 19. Authoritative linguistic information supplied to the AI

The AI must receive sufficient linguistic information to generate accurate contextual activities.

For lexical targets, relevant information may include:

- Authoritative lexical identity.
- Intended meaning.
- Associated base sense.
- Permitted lexical forms.
- Canonical lexical chunks.
- Grammatical behaviour.
- Semantic restrictions.
- Pragmatic restrictions.
- Register.
- Approved examples.

For grammatical targets, relevant information may include:

- Authoritative can-do identity.
- Exact can-do description.
- Grammatical topic.
- Reference sentences.
- Structural requirements.
- Relevant usage restrictions.

The final fields must be derived from inspection of the existing source inventories rather than assumed in advance.

## 20. Canonical lexical chunks and contextual realisations

The architecture must distinguish authoritative lexical chunks from generated contextual realisations.

A canonical lexical chunk describes a reusable linguistic pattern associated with a lexical unit.

Illustrative canonical chunk:

Goad someone into doing something.

Possible contextual realisation:

Her colleague goaded her into challenging the decision.

Another possible contextual realisation:

They tried to goad him into revealing confidential information.

The contextual realisations may vary while preserving the relevant linguistic properties of the canonical chunk.

The AI must not incorrectly redefine the canonical chunk when generating contextual examples.

The precise representation of canonical lexical chunks will be established following inspection of the lexical source database.

## 21. Grammatical can-dos and contextual realisations

A grammatical can-do defines a particular grammatical capability.

Illustrative can-do:

Can use the simple past form of 'be' + 'on the point of' + '-ing' to talk about things that were expected to happen soon after a point in the past.

Possible contextual realisation:

I was on the point of accepting the offer when my colleague intervened.

Another possible contextual realisation:

She was on the point of leaving when the manager called her back.

The AI should generate contextual realisations that accurately demonstrate the intended grammatical capability.

Approved reference sentences provide guidance but must not be treated as the only acceptable learner responses.

## 22. Reference examples and AI guidance

The exercise generation engine should use approved reference material where appropriate.

Reference material may include:

- Approved scenarios.
- Approved contextual examples.
- Approved exercise examples.
- Approved assessment examples.
- Examples of unacceptable generation.
- Editorial explanations.
- Relevant linguistic reference sentences.

The initial generation methodology should use explicit instructions, few-shot prompting and retrieval of relevant reference examples.

Reference examples should be selected according to relevance rather than supplying the entire reference library with every generation request.

Fine-tuning is not an initial implementation requirement.

Any future fine-tuning decision must be supported by measurable evidence of improved quality, consistency or cost-effectiveness.

## 23. Structured generation outputs

The AI generation engine should return structured outputs rather than unrestricted prose alone.

A generated exercise record may contain:

- Exercise frame identifier.
- Scenario identifier.
- Narrative phase.
- Learner-facing contextual information.
- Learner instructions.
- Interlocutor contributions.
- Selected lexical target identifiers.
- Selected grammatical target identifiers.
- Target-specific learning objectives.
- Permitted assistance.
- Expected evidence.
- Relevant assessment guidance.
- Proposed narrative state changes.

The precise output schema will be established during technical implementation.

Structured outputs must be validated before being presented to the learner.

## 24. Target traceability

Every formally assessed linguistic target must be traceable to an authoritative curriculum record.

Generated exercises must retain the identities of their intended lexical and grammatical targets.

The system must distinguish:

- Intended linguistic targets.
- Linguistic material presented as assistance.
- Linguistic material encountered incidentally.
- Linguistic material independently produced by the learner.
- Additional capabilities demonstrated by the learner.

The application must not infer mastery solely from the presence of a target identifier in a generated exercise.

## 25. Generation validation

Generated learning activities must undergo appropriate validation before presentation.

Validation should consider:

- Output structure.
- Validity of referenced curriculum identifiers.
- Target eligibility.
- Linguistic accuracy.
- Semantic appropriateness.
- Grammatical appropriateness.
- Exercise frame compliance.
- Narrative consistency.
- Communicative authenticity.
- Assistance restrictions.
- Suitability of assessment criteria.

Where validation fails, the system should reject, repair or regenerate the relevant output.

Validation responsibilities may be distributed between deterministic application logic and AI-assisted evaluation.

The exact validation architecture remains unresolved.

## 26. Linguistic authenticity

Generated exercises should provide natural reasons for the learner to communicate.

The learner should not be required to produce unnatural language merely to satisfy the selected target inventory.

Where a lexical item or grammatical structure cannot be naturally contextualised within a particular exercise, the generation engine should select an appropriate alternative or defer the target in accordance with learning priorities.

The generation engine must balance linguistic authenticity with pedagogical coverage.

## 27. Progressive assistance

The exercise generation architecture must support progressively reduced assistance.

Assistance may include:

- Explicit presentation of a target.
- Presentation of a relevant lexical chunk.
- Presentation of a grammatical pattern.
- Semantic clues.
- Contextual clues.
- Partial lexical prompts.
- Partial grammatical prompts.
- Corrective feedback.

The level of assistance must be recorded where relevant to assessment.

Successful production with explicit assistance must remain distinguishable from successful independent production.

The precise assistance hierarchy will be established in FF-12 and the detailed mastery architecture.

## 28. Learner response assessment

The assessment architecture must evaluate learner responses against relevant linguistic and communicative objectives.

Assessment may consider:

- Communicative success.
- Lexical selection.
- Lexical meaning.
- Lexical form.
- Lexical chunk accuracy.
- Grammatical capability.
- Grammatical accuracy.
- Contextual appropriateness.
- Assistance required.
- Independence of production.

The assessment architecture must permit multiple evidence records to be derived from a single learner response.

The precise assessment rubrics and scoring methodology remain unresolved.

## 29. Communicative success and linguistic evidence

Communicative success must remain distinguishable from target-specific linguistic evidence.

For example, an exercise may create an opportunity for the learner to use the lexical chunk:

Goad someone into doing something.

The learner may instead produce:

He deliberately provoked me until I agreed to confront the manager.

The response may communicate successfully.

However, it does not demonstrate independent retrieval of the intended lexical chunk.

The system should distinguish the successful communicative response from the absence of evidence for the intended lexical target.

Where appropriate, additional demonstrated linguistic capabilities may be recorded.

The system must not automatically classify a valid alternative response as communicative failure.

## 30. Assessment evidence classifications

Potential evidence classifications include:

- Correctly demonstrated.
- Partially demonstrated.
- Incorrectly demonstrated.
- Not demonstrated.
- Not assessed.
- Uncertain.

These classifications are provisional and must be reconciled with FF-06 and FF-07.

The architecture must distinguish failure to demonstrate a capability from evidence that the learner attempted and incorrectly produced that capability.

Uncertain assessment must not automatically be converted into definitive evidence of failure.

## 31. Learning evidence recording

Assessment results should produce structured learning evidence.

Evidence records may reference:

- Learner.
- Exercise instance.
- Exercise attempt.
- Authoritative linguistic target.
- Evidence classification.
- Production accuracy.
- Assistance level.
- Independence of production.
- Relevant contextual information.
- Assessment rationale.
- Assessment timestamp.
- Applicable assessment methodology version.

Learning evidence must remain distinguishable from calculated mastery and performance scores.

The physical representation will be established in accordance with FF-07.

## 32. Learning state updates

The learning engine uses recorded evidence to update learner-specific learning state.

Updates may affect:

- Lexical integration.
- Grammatical performance.
- Review priorities.
- Release eligibility.
- Candidate pool rankings.
- Assistance requirements.
- Subsequent exercise selection.

The AI assessment engine should provide structured assessment information.

The application learning engine should apply the approved rules governing learning state updates.

The AI must not independently assign arbitrary mastery scores or alter release eligibility.

## 33. Narrative state updates

Learner responses may also produce narrative developments.

Narrative state updates may include:

- Changes in interpersonal relationships.
- Resolution of a disagreement.
- Introduction of a new complication.
- Progress towards a communicative objective.
- Changes in character attitudes.
- Transition to a subsequent narrative phase.
- Scenario completion.

Narrative state updates must remain distinguishable from linguistic learning state updates.

The proposed narrative development must be consistent with established scenario facts and the learner's actual response.

The precise narrative progression rules will be established in accordance with FF-10.

## 34. Exercise generation lifecycle

The proposed generation lifecycle is:

1. Retrieve the learner's current learning state.
2. Determine eligible lexical material.
3. Determine eligible grammatical material.
4. Calculate lexical candidate priorities.
5. Calculate grammatical candidate priorities.
6. Retrieve or establish the relevant scenario.
7. Retrieve appropriate authoritative linguistic records.
8. Retrieve relevant approved reference examples.
9. Select an appropriate exercise frame.
10. Generate a contextualised exercise using compatible linguistic targets.
11. Validate the generated exercise.
12. Present the exercise to the learner.
13. Receive the learner's response.
14. Assess communicative and linguistic performance.
15. Validate and record learning evidence.
16. Update learner-specific learning state.
17. Update narrative state where appropriate.
18. Recalculate relevant learning priorities.
19. Determine the next learning activity.

The precise ordering and allocation of responsibilities may be refined during implementation.

## 35. Conceptual application architecture

The exercise generation architecture should contain logically distinguishable responsibilities.

### 35.1 Curriculum service

Provides authoritative lexical and grammatical records.

### 35.2 Learning state service

Provides learner-specific learning state and previous learning evidence.

### 35.3 Linguistic prioritisation service

Determines eligibility, candidate rankings and review priorities.

### 35.4 Narrative service

Manages universal story arcs, scenario instances and persistent narrative state.

### 35.5 Reference retrieval service

Selects relevant approved scenarios, exercise examples and other reference material.

### 35.6 Exercise generation service

Produces structured contextual learning activities.

### 35.7 Validation service

Checks generated content against applicable structural, linguistic and pedagogical requirements.

### 35.8 Assessment service

Evaluates learner responses and produces structured assessment information.

### 35.9 Learning evidence service

Records evidence and supports subsequent learning state updates.

These responsibilities may be implemented as modules within the approved modular monolithic application architecture.

They do not require independently deployed microservices.

## 36. AI provider independence

The exercise generation architecture should avoid unnecessary dependence on a particular AI provider.

Authoritative curriculum records, generation instructions, reference examples, assessment requirements and learner evidence should remain under the control of FluencyFrames.

Provider-specific implementation details should remain distinguishable from core application logic.

The application should support evaluation of alternative AI models where appropriate.

No AI provider or model has been selected at the time of this specification.

## 37. Cost and performance considerations

The generation architecture should consider:

- AI request costs.
- Response latency.
- Context size.
- Candidate pool size.
- Reference retrieval efficiency.
- Validation costs.
- Regeneration frequency.
- Assessment costs.
- Scenario continuity requirements.

The system should avoid unnecessarily supplying the complete linguistic curriculum to an AI model for every exercise.

Only relevant candidate records, contextual information and reference examples should be supplied.

The appropriate balance between generation quality, cost and responsiveness must be established through testing.

## 38. Privacy and security

AI generation and assessment requests should contain only information necessary for the intended task.

The system must protect:

- Learner account information.
- Learner-specific learning records.
- Private learner responses.
- Authentication credentials.
- API credentials.
- Commercially sensitive curriculum information.

AI provider data handling and retention policies must be evaluated before production implementation.

The detailed security architecture will be established in accordance with FF-07 and subsequent technical specifications.

## 39. Development and evaluation methodology

The exercise generation engine should initially be developed using a representative subset of the authoritative curriculum.

The representative subset should contain sufficiently varied:

- Base senses.
- Lexical units.
- Lexical forms.
- Lexical chunks.
- Grammatical topics.
- Grammatical can-dos.
- Reference sentences.
- Story arcs.
- Scenario examples.

Testing should evaluate:

- Linguistic accuracy.
- Natural target integration.
- Scenario coherence.
- Exercise frame compliance.
- Target traceability.
- Assessment reliability.
- Contextual diversity.
- Assistance handling.
- Generation consistency.
- Cost and responsiveness.

Full curriculum integration should follow verification of the representative implementation.

## 40. Outstanding decisions

The following matters remain unresolved:

### Curriculum representation

- Exact lexical source fields.
- Exact grammatical source fields.
- Canonical lexical chunk representation.
- Target identity and granularity.
- Physical curriculum data model.

### Linguistic prioritisation

- Candidate pool sizes.
- Candidate ranking formulas.
- Review intervals.
- Overdue target handling.
- Target selection constraints.
- Contextual diversity requirements.

### Exercise architecture

- Complete exercise frame inventory.
- Exercise frame selection rules.
- Assistance hierarchy.
- Exercise generation request schema.
- Exercise generation output schema.
- Validation rules.

### Assessment architecture

- Assessment classifications.
- Assessment rubrics.
- Scoring methodology.
- Evidence weighting.
- Treatment of alternative responses.
- Treatment of uncertain assessment.
- Learning state update rules.

### AI implementation

- AI provider.
- Model selection.
- Prompt architecture.
- Reference retrieval methodology.
- Generation quality thresholds.
- Cost and latency requirements.
- Potential fine-tuning requirements.

These matters must not be treated as established implementation decisions.

## 41. Acceptance criteria

The initial exercise generation architecture will be considered sufficiently established for implementation when:

- The authoritative lexical and grammatical inventories have been inspected.
- Linguistic target identities and relationships have been established.
- The conceptual and physical data models support the required relationships.
- Lexical and grammatical eligibility rules have been defined.
- Candidate prioritisation rules have been established.
- The approved story arc inventory is available.
- Representative approved scenario examples are available.
- The exercise frame architecture has been established.
- Generation inputs and outputs have been defined.
- Appropriate validation requirements have been established.
- Assessment evidence classifications have been established.
- Learning state update responsibilities have been defined.
- Narrative state update responsibilities have been defined.

The implemented exercise generation engine will be considered verified when representative testing demonstrates that:

- Generated exercises reference valid authoritative linguistic targets.
- Selected targets comply with applicable eligibility requirements.
- Lexical and grammatical targets are contextualised naturally.
- Generated scenarios and exercises remain narratively coherent.
- Generated outputs comply with their required structures.
- Invalid outputs are rejected or corrected.
- Learner responses produce traceable assessment evidence.
- Assisted production remains distinguishable from independent production.
- Communicative success remains distinguishable from target-specific evidence.
- Learning state updates follow approved application rules.
- High-priority linguistic targets are not persistently neglected.
- Generation quality, cost and responsiveness meet established acceptance thresholds.

## 42. Related specifications

- FF-00 — Project Background.
- FF-01 — Product Architecture and Terminology.
- FF-02 — Sense Card Specification.
- FF-03 — Grammar Card Specification.
- FF-04 — Lexical Unit and Forms Specification.
- FF-05 — Grammatical Can-Do and Release Hierarchy.
- FF-06 — Learning Progress and Mastery Model.
- FF-07 — Data Model and Relationship Schema.
- FF-10 — Narrative Architecture and Story Arc Model.
- FF-12 — Exercise Frame Architecture (planned).

## 43. Conclusion

The FluencyFrames exercise generation engine combines authoritative linguistic content, learner-specific learning priorities and dynamically generated interpersonal scenarios.

The learning engine determines which linguistic material requires attention.

The AI generation engine determines how compatible linguistic material can be contextualised within meaningful communicative circumstances.

The assessment architecture determines which linguistic capabilities have been demonstrated.

Recorded learning evidence informs subsequent learning priorities.

This creates a continuous adaptive learning cycle in which linguistic priorities inform contextual production, and contextual production generates evidence that informs future linguistic priorities.

The architecture must preserve authoritative curriculum integrity while providing sufficient generative flexibility to support natural, varied and progressively independent language production.