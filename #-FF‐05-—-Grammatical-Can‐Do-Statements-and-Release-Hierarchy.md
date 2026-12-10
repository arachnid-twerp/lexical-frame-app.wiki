# FF-05 — Grammatical Can-Do Statements and Release Hierarchy

**Project:** FluencyFrames  
**Document type:** Curriculum and release specification  
**Status:** Initial specification; hierarchy and prerequisites to be developed  
**Purpose:** Define grammatical can-do statements, their organisation and controlled release.

## 1. Purpose

Grammar cards organise grammatical learning into themes. Each grammar card contains more specific grammatical can-do statements.

A can-do statement describes an observable productive capability. It should be specific enough to teach, practise and assess.

Example:

- Grammar card: NOUNS
- Can-do statement: "Can use the '-ing' forms of verbs as nouns, in object position, to refer to activities."

## 2. Grammar card versus can-do statement

These are different levels of organisation.

**Grammar card:** A broad learner-facing theme or capability area.

**Can-do statement:** A specific ability within that theme.

The grammar card aggregates performance across its eligible can-do statements. The can-do statement is the unit that is sequenced, released and directly assessed.

## 3. Hierarchical release

Grammatical can-do statements are released according to a defined hierarchy.

The release structure is stricter than the release of lexical units. A can-do statement may depend on prior grammatical capabilities or prerequisite learning.

The system must distinguish:
- Not yet released.
- Released and available.
- Encountered but not yet assessed sufficiently.
- Currently being practised.
- Demonstrated at the required level.
- Due for review, where applicable.

An unreleased can-do statement is not a failed or unmastered capability. It is simply not yet eligible for assessment.

## 4. Prerequisites and dependencies

A can-do statement may have:
- One or more prerequisite can-do statements.
- A release sequence or level.
- A defined relationship to other grammatical themes.
- Suggested lexical units or forms through which it can be practised.

The hierarchy should be explicit and maintainable. Avoid relying on implicit ordering based only on list position.

A prerequisite relationship should be recorded as structured data so that the application can determine which can-do statements are eligible for release.

## 5. Release versus mastery

Release and mastery must never be conflated.

- **Release** determines whether the learner can access the learning objective.
- **Exposure** records that the learner has encountered it.
- **Assessment evidence** records performance.
- **Mastery** describes the demonstrated level of competence.

Unlocking a can-do statement does not mean the learner has mastered it. Not unlocking a can-do statement does not mean the learner has failed it.

## 6. Relationship with lexical units

Lexical units may be released more quickly and through a different progression from grammatical can-do statements.

A lexical unit can be practised through any currently eligible exercise and grammatical objective that is appropriate to it.

A can-do statement can be practised through lexical units from multiple senses.

The system must not require every lexical unit to wait for the complete grammar hierarchy, nor should it treat a lexical unit as fully integrated just because its base form has been introduced.

## 7. Example

Grammar card: `NOUNS`

Can-do statement:

"Can use the '-ing' forms of verbs as nouns, in object position, to refer to activities."

Example lexical unit and sense:
- Sense: ENCOURAGE / DISCOURAGE
- Lexical unit: GOAD
- Target form: GOADING

Target sentence:

"Sales directors must immediately cease acts such as goading employees who are missing sales targets."

This exercise can assess the can-do statement and contribute to the GOAD lexical unit's integration.

The same can-do statement may later be practised through lexical units from other senses.

## 8. Release rules to specify

The detailed curriculum should eventually define:

- The hierarchy of grammar cards and can-do statements.
- Prerequisites for each can-do statement.
- Whether prerequisites are mandatory or recommended.
- Release triggers.
- Review and re-release rules.
- Whether a can-do statement can be revisited outside its normal sequence.
- How a learner's performance affects subsequent release.
- How exceptions or diagnostic assessments are handled.

These rules should be documented before implementing automated release logic.

## 9. Acceptance criteria

The system must:

- Represent each can-do statement as a distinct record.
- Associate each statement with a grammar card.
- Support explicit prerequisites and release ordering.
- Distinguish locked, released, encountered and assessed states.
- Exclude locked statements from current grammar-card performance calculations.
- Allow can-do statements to be practised across multiple senses and lexical units.
- Preserve individual can-do performance.

## 10. Related specifications

- [FF-01 — Product Architecture and Terminology](https://github.com/arachnid-twerp/lexical-frame-app/wiki/%23-FF%E2%80%9001-%E2%80%94-Product-Architecture-and-Terminology)
- [FF-03 — Grammar Card Specification](https://github.com/arachnid-twerp/lexical-frame-app/wiki/%23-FF%E2%80%9003-%E2%80%94-Grammar-Card-Specification)
- [FF-06 — Learning Progress and Mastery Model](https://github.com/arachnid-twerp/lexical-frame-app/wiki/%23-FF%E2%80%9006-%E2%80%94-Learning-Progress-and-Mastery-Model)

