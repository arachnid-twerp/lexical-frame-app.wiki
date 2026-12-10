# FF-00 — Project Background and Development Framework

**Project:** FluencyFrames  
**Document type:** Core project reference  
**Status:** Living document  
**Purpose:** Provide the central overview of the product, learning philosophy, architecture, development priorities and working protocol. Detailed rules belong in the supporting specifications listed below.

## 1. Product vision

FluencyFrames is an online English-learning platform for advanced learners, particularly B2–C1+ international professionals who have reached a vocabulary or fluency plateau.

It addresses the gap between what learners understand and what they can independently retrieve and use in real communication.

**Central proposition:** *Know more than you can currently say. Learn to access what you already know.*

FluencyFrames is not simply a vocabulary memorisation application. It develops productive control over meaning, vocabulary, morphology, grammar and contextual language use.

## 2. Learning philosophy: the Three Rs

- **Rumination:** Explore semantic distinctions, context, register, collocations, word families, grammatical behaviour and why one expression is appropriate.
- **Re-exposure:** Revisit language through spaced repetition, varied contexts and active recall.
- **Repetition:** Produce language through retrieval, sentence construction, speaking and writing, with progressively less assistance.

The objective is automatic, accurate and contextually appropriate production rather than recognition alone.

## 3. Core learning architecture

The architecture connects:

1. **Senses** — semantic categories grouping related lexical units.
2. **Lexical units** — underlying vocabulary items associated with senses.
3. **Lexical forms** — inflected, derived or transformed forms of lexical units.
4. **Grammar cards** — grammatical themes and capability areas.
5. **Grammatical can-do statements** — specific productive capabilities within grammar cards.
6. **Lexical chunks** — meaningful combinations of vocabulary and grammatical structures.
7. **Exercises** — contextual tasks that elicit learning evidence.

A sense is semantic, not grammatical. A sense card may be titled with a verb, noun or adjective, but its lexical units can be practised in relevant forms across different parts of speech.

For example:
- Sense: `ENCOURAGE / DISCOURAGE`
- Lexical unit: `GOAD`
- Required lexical form: `GOADING`
- Grammatical function: gerund functioning as a noun

Target sentence:

"Sales directors must immediately cease acts such as goading employees who are missing sales targets."

This exercise practises GOAD even though the learner must produce GOADING in a nominal function. The form, part of speech and grammatical function are distinct from the underlying lexical unit.

**Complete lexical integration** means independently retrieving and accurately producing a lexical unit across its reasonable forms, parts of speech, grammatical structures and lexical chunks. It does not mean testing every theoretically possible derivation.

Grammar transcends individual senses. A grammar card can draw evidence from exercises involving many senses and lexical units.

## 4. Two distinct card types and progress representations

### 4.1 Sense cards

Sense cards show an **integration percentage** using a horizontal progress bar.

Clicking a sense card opens its lexical-unit list. All lexical units assigned to the sense remain visible; those not yet encountered or released are greyed out. Unencountered items must not count as failed learning or reduce current integration.

The sense percentage aggregates integration across eligible lexical units. It is not a grammar score or a measure of how much of the entire inventory has been unlocked.

### 4.2 Grammar cards

Grammar cards show a **performance score**, potentially expressed as a percentage, using a circular indicator rather than a horizontal progress bar.

Grammar cards contain individual grammatical can-do statements. These statements have a stricter hierarchical release structure than lexical units, which are expected to be released more quickly.

Locked or unreleased can-do statements must not be included in the denominator of the current grammar performance score. A learner who has achieved 100% on all eligible assessed can-do material should not receive a lower score merely because further statements remain locked.

Performance and coverage must be kept separate:
- Performance: correctness on eligible assessed material.
- Coverage: how much has been released, encountered or assessed.

The grammar score may draw evidence from multiple senses, but only where the exercise genuinely assesses the grammatical capability.

## 5. Retrieval progression

Exercises should progressively reduce assistance:

1. **Recognition / supported retrieval:** Target language may be visible.
2. **Guided production:** Target language is partly concealed and cues are provided.
3. **Independent retrieval:** The learner retrieves the item with minimal assistance.
4. **Integrated production:** The learner produces lexical units, transformed forms, grammatical structures and lexical chunks in context.

The same lexical unit should be revisited in different contexts and under different retrieval conditions.

## 6. Product experience

FluencyFrames should feel like a sophisticated professional learning platform, not a children's game.

The core learner journey is:

**Dashboard → Contextual Exercise → Feedback and Progress**

The dashboard should show the next learning session, sense cards, progress and access to learning activities.

The exercise screen should present a meaningful situation, a production task and relevant sense and grammar cards. Visibility of target language should depend on the retrieval challenge.

The completion screen should explain performance and update progress across lexical units, lexical forms, grammatical can-do statements and lexical chunks.

A proposed daily session is approximately 25 exercises over 25 minutes. This is a product hypothesis, not a fixed requirement.

## 7. Content strategy

The longer-term library may contain approximately 10,000 learning units. This is an aspirational scale, not an initial build requirement.

Start with a small, carefully designed sample that validates the architecture and user experience. Content may include professional scenarios, semantic senses, lexical units, word families, grammar can-do statements, lexical chunks, discrimination tasks and spoken or written production.

## 8. Technical environment

The existing development workflow uses:

- **v0.dev:** Interface generation and prototyping.
- **Vercel:** Deployment and hosting.
- **Supabase:** Backend and database.
- **GitHub Codespaces:** Browser-based development.
- **GitHub repository:** `fluencyframes`.

Inspect the existing application and repository before deciding what to build or replace. Extend the existing product rather than rebuilding unnecessarily.

## 9. Supporting documentation

The following documents contain the authoritative detail for their respective subjects:

| Filename | Subject |
|---|---|
| `FF-01_Product_Architecture_and_Terminology.md` | Core entities, terminology and relationships |
| `FF-02_Sense_Card_Specification.md` | Sense-card behaviour, progress bar and expanded lexical-unit list |
| `FF-03_Grammar_Card_Specification.md` | Grammar-card score, circular indicator and cross-sense evidence |
| `FF-04_Lexical_Unit_and_Forms_Specification.md` | Lexical units, forms, parts of speech and derivations |
| `FF-05_Grammatical_Can_Do_and_Release_Hierarchy.md` | Can-do statements, prerequisites and hierarchical release |
| `FF-06_Learning_Progress_and_Mastery_Model.md` | Progress calculations, denominators, performance and coverage |
| `FF-07_Data_Model_and_Relationship_Schema.md` | Future database schema and relationship diagrams |
| `FF-08_Card_Visual_Design_and_Component_Schematics.md` | Future detailed visual schematics and component states |
| `FF-09_Development_Progress_Log.md` | Session-by-session development record |

The `FF-00` document is the central overview. Supporting specifications should define detailed rules without duplicating them inconsistently. Create further documents only when the relevant subject requires dedicated technical or design detail.

## 10. Initial development priorities

The first three deliverables should form one demonstrable user journey.

### Deliverable 01 — Learner dashboard
- Today's learning session.
- Representative sense cards.
- Sense-level integration percentages and horizontal bars.
- Click-through access to lexical units.
- Greyed-out unencountered items.
- Individual lexical-unit progress.
- Clear route into an exercise.

### Deliverable 02 — Interactive scenario exercise
- Professional communication scenario.
- Contextual vocabulary production.
- Relevant sense and grammar cards.
- At least one lexical or grammatical transformation.
- Appropriate visibility or concealment of target language.
- Immediate feedback and progress indication.

### Deliverable 03 — Feedback and completion screen
- Exercise performance and explanations.
- Progress across lexical units and forms.
- Progress across grammar can-do statements.
- Lexical-chunk progress.
- Areas requiring further practice.
- Recommended next activity.

Inspect the existing application before deciding whether these require new components or improvements to existing ones.

## 11. Development working protocol

Every development session must have a clear, visible deliverable.

At the beginning:
1. Retrieve the latest progress log.
2. Summarise completed and verified work.
3. Establish the current application state.
4. Identify the next deliverable and its definition of done.
5. Identify one practical starting action.

Before beginning the second deliverable, decide the third deliverable so the next step is always defined.

During development:
- Work in manageable steps.
- Prioritise visible product improvements.
- Use the existing technical environment.
- Avoid unnecessary infrastructure work.
- Preserve existing functionality.
- Inspect the result rather than assuming code changes worked.

At the end:
- Open and inspect the application.
- Test relevant interactions.
- Record bugs and unfinished work.
- Update `FF-09_Development_Progress_Log.md`.

The progress log must record:
- Completed and verified work.
- Current application state.
- Files, components, database changes and deployments.
- Decisions to preserve.
- Outstanding issues and blockers.
- Next deliverable.
- One specific next starting action.

The progress log is the durable record of the actual project state. Chat history must not be the only source of continuity.

## 12. Guiding principles

1. Meaning before memorisation.
2. Production before recognition.
3. Integration rather than isolated vocabulary and grammar.
4. Semantic organisation with grammatical flexibility.
5. Transformation is part of lexical mastery.
6. Context determines appropriate language use.
7. Progress must be granular and evidence-based.
8. Assistance should progressively decrease.
9. Performance and coverage must remain distinct.
10. Build incrementally and verify visible results.
11. Preserve continuity through explicit documentation.
12. Measure productive competence, not simply activity.