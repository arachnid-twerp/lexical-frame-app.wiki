# FF-01 — Product Architecture and Terminology

**Project:** FluencyFrames  
**Document type:** Foundational architecture specification  
**Status:** Initial specification; subject to validation  
**Purpose:** Define the core learning entities, their relationships and the terminology used throughout the project.

## 1. Architectural principle

FluencyFrames organises learning around meaning, vocabulary, grammatical capability and contextual production. These are connected entities, not separate courses.

The principal entities are:

1. **Sense** — a semantic category that groups related lexical units.
2. **Lexical unit** — the underlying vocabulary item being learned.
3. **Lexical form** — a particular inflected, derived or part-of-speech form associated with a lexical unit.
4. **Grammar card** — a learner-facing representation of a grammatical theme or capability area.
5. **Grammatical can-do statement** — a specific productive capability within a grammar card.
6. **Lexical chunk** — a meaningful combination of lexical material and grammatical structure.
7. **Exercise** — a task that elicits recognition or production under defined retrieval conditions.
8. **Learning evidence / attempt** — a recorded learner response used to update progress.

## 2. Entity definitions

### 2.1 Sense

A sense represents a particular semantic concept or category. It is the organising parent for lexical units that express that concept.

A sense is not restricted to one part of speech. Its title or description may use a verb, noun or adjective, but its contents may include relevant forms and lexical units from different parts of speech.

Example: `ENCOURAGE / DISCOURAGE`.

### 2.2 Lexical unit

A lexical unit is the underlying vocabulary item or expression associated with a sense.

Example: `GOAD`, associated with `ENCOURAGE / DISCOURAGE`.

A lexical unit is not identical to one surface form. Its relevant forms may include inflections, gerunds, nominalisations and derivations.

### 2.3 Lexical form

A lexical form is the actual form encountered or produced in a particular task.

Examples associated with GOAD:
- goad — base verb
- goads — third-person singular
- goaded — past form / past participle
- goading — gerund or present participle, depending on syntactic function
- goading — noun-like gerund in a nominal position

The same spelling may have different grammatical functions. The task's syntactic context determines the function being assessed.

A form should be associated with its lexical unit and, where necessary, tagged with part of speech, morphological process and grammatical function.

### 2.4 Grammar card

A grammar card represents a grammatical theme or capability area that can be practised across multiple senses and lexical units.

Grammar is not owned by a sense. The same grammatical capability may apply to lexical material from many different senses.

Example card theme: `NEGATION`.

### 2.5 Grammatical can-do statement

A can-do statement defines a specific ability within a grammar card.

Example:
- Grammar card: `NOUNS`
- Can-do statement: `Can use the '-ing' forms of verbs as nouns, in object position, to refer to activities.`

Can-do statements may have prerequisites and a defined release order.

### 2.6 Lexical chunk

A lexical chunk is a meaningful sequence or construction that learners should be able to produce.

Example: `DIDN'T PUT HER OFF IN THE LEAST`.

A chunk may connect:
- One or more lexical units.
- Specific lexical forms.
- One or more grammatical can-do statements.
- A sense or senses.
- A contextual use.

### 2.7 Exercise

An exercise defines the task, context, target response, expected learning evidence and retrieval conditions. It may assess multiple entities at once.

### 2.8 Learning evidence

Learning evidence records what the learner actually did: the target, response, correctness, assistance level, context, date and the learning objectives assessed.

Do not infer mastery solely from exposure or from a content item being unlocked.

## 3. Relationship model

The following relationships are fundamental:

- One sense contains many lexical units.
- One lexical unit belongs to one or more relevant senses only where the meaning genuinely warrants it; sense membership must be explicit rather than inferred from spelling.
- One lexical unit can have many lexical forms.
- One grammar card contains many can-do statements.
- Can-do statements can have prerequisites and release dependencies.
- One lexical unit can be practised through many can-do statements.
- One can-do statement can be practised using many lexical units and senses.
- One lexical chunk can involve multiple lexical units, forms and can-do statements.
- One exercise can assess multiple learning objectives.
- One learning attempt can contribute evidence to more than one progress record, but the same evidence must not be double-counted within a single metric.

## 4. Separation of semantic and grammatical organisation

The sense system and grammar system are deliberately independent dimensions.

A sense groups vocabulary by meaning. A grammar card groups grammatical capabilities by linguistic function or theme.

Therefore:
- Sense cards aggregate progress across their associated lexical units.
- Grammar cards aggregate performance across eligible can-do statements within that grammar theme.
- A grammar card can draw evidence from exercises associated with many different senses.
- A lexical unit can contribute evidence to grammar learning without making that grammar card part of its sense.

## 5. Naming and terminology rules

Use these terms consistently:

| Preferred term | Avoid using as a synonym |
|---|---|
| Sense | Topic, vocabulary set |
| Lexical unit | Word form, answer |
| Lexical form | Lexical unit |
| Grammar card | Grammar topic, sense card |
| Grammatical can-do statement | Grammar question, grammar unit |
| Lexical chunk | Collocation (unless it is specifically a collocation) |
| Integration | Familiarity, exposure |
| Release / unlock | Mastery |
| Learning evidence | Progress (when referring to an individual attempt) |

A lexical unit is the underlying vocabulary item; a lexical form is the form produced in a particular context. Keep that distinction throughout the database, UI and content documentation.

## 6. Related specifications

- [Sense Card Specification](https://github.com/arachnid-twerp/lexical-frame-app/wiki/%23-FF%E2%80%9002-%E2%80%94-Sense-Card-Specification)
- [Grammar Card Specification](https://github.com/arachnid-twerp/lexical-frame-app/wiki/%23-FF%E2%80%9003-%E2%80%94-Grammar-Card-Specification)
- [Lexical Unit and Forms Specification](https://github.com/arachnid-twerp/lexical-frame-app/wiki/%23-FF%E2%80%9004-%E2%80%94-Lexical-Unit-and-Forms-Specification)
- [Grammatical Can-Do and Release Hierarchy](https://github.com/arachnid-twerp/lexical-frame-app/wiki/%23-FF%E2%80%9005-%E2%80%94-Grammatical-Can-Do-and-Release-Hierarchy)
- [Learning Progress and Mastery Model](https://github.com/arachnid-twerp/lexical-frame-app/wiki/%23-FF%E2%80%9006-%E2%80%94-Learning-Progress-and-Mastery-Model)

