# FF-03 — Grammar Card Specification

**Project:** FluencyFrames  
**Document type:** UI and functional specification  
**Status:** Initial specification; subject to validation  
**Purpose:** Define grammar cards, their score presentation and their relationship with grammatical can-do statements.

## 1. Purpose

A grammar card represents a grammatical theme or capability area. Unlike a sense card, it is not a semantic grouping of vocabulary.

Grammar transcends individual senses. A grammatical capability may be practised through lexical units drawn from many different semantic categories.

A learner's performance may also reflect broader grammatical competence, first-language (L1) interference, or differences in how the learner conceptualises a grammatical distinction. The grammar card therefore provides a cross-context view of performance.

## 2. Grammar card information

A grammar card should display:

1. Grammar theme or title.
2. A concise description of the capability area.
3. A numerical score, potentially expressed as a percentage.
4. A circular score indicator.

**Visual rule:** Grammar-card performance is displayed as a score within or alongside a circular indicator. It is not represented by the horizontal progress bar used on sense cards.

The circle communicates a score or average performance, not the proportion of the grammar syllabus that has been unlocked.

## 3. Why the grammar score differs from sense integration

Lexical units are expected to be released more quickly than the full set of grammatical can-do statements.

Grammatical can-do statements have a stricter hierarchical release structure. A learner may therefore have encountered and answered only a subset of the can-do statements belonging to a grammar card.

It would be misleading to give the learner a low grammar score simply because further can-do statements have not yet been unlocked.

For example:
- A grammar card contains 12 can-do statements.
- The learner has unlocked and attempted 3.
- The learner has answered all eligible questions correctly.

The card should reflect the learner's 100% performance on the assessed material, not 25% merely because only 3 of the 12 statements have been released.

**Core rule:** Locked or unreleased can-do statements must not be included in the denominator of the learner's current grammar performance score.

## 4. Grammar-card score

The displayed score should represent average correctness across eligible assessed evidence for the grammar card.

It should:
- Include only can-do statements that have been released and are eligible for assessment.
- Exclude locked or unreleased can-do statements.
- Avoid treating lack of exposure as an incorrect response.
- Draw evidence from relevant exercises across different senses and lexical units.
- Reflect actual learner performance rather than syllabus completion.

The precise calculation, weighting, minimum evidence requirements and treatment of repeated attempts are defined in `FF-06_Learning_Progress_and_Mastery_Model.md`.

Until those rules are validated, describe the value as a **provisional performance score**, not a definitive measure of overall grammatical competence.

## 5. Cross-sense evidence

A grammar card is independent of any one sense.

For example, a grammar card relating to negation may be practised using:
- PUT OFF, from an encouragement/discouragement sense.
- RULE OUT, from a possibility/consideration sense.
- TAKE FOR GRANTED, from an assumption/expectation sense.

Evidence from all relevant exercises may contribute to the same grammar-card score, provided the exercise genuinely assesses the targeted grammatical capability.

Do not count a vocabulary error as a grammar error unless the task's assessment criteria establish that the grammatical capability itself was being tested.

## 6. Relationship with can-do statements

A grammar card contains individual grammatical can-do statements.

The card is the aggregate learner-facing view. Can-do statements are the specific capabilities being released, taught and assessed.

A learner may:
- Have a high score on currently available can-do statements.
- Have additional can-do statements still locked.
- Have uneven performance across individual can-do statements.
- Encounter the same can-do statement through different lexical units and senses.

The card should not imply that all grammatical capabilities within the theme have been mastered merely because the current score is high.

Where useful, the expanded card view should distinguish:
- Current performance on assessed can-do statements.
- Individual can-do performance.
- Can-do statements not yet released.
- The next available learning objective.

## 7. Conceptual schematic

```text
             ┌───────────────────────────┐
             │          NEGATION         │
             │                           │
             │            92%            │
             │         ◯ score           │
             │                           │
             │   Based on eligible       │
             │   assessed can-do items   │
             └─────────────┬─────────────┘
                           │
                           ▼
             ┌───────────────────────────┐
             │ Available can-do items    │
             │                           │
             │  Can-do A          100%   │
             │  Can-do B           90%   │
             │  Can-do C           85%   │
             │                           │
             │ Locked can-do items       │
             │  Can-do D        greyed   │
             │  Can-do E        greyed   │
             └───────────────────────────┘
```

Illustrative only. The final visual design and score calculation are specified separately.

## 8. Acceptance criteria

A grammar-card implementation is not complete until:

- It identifies a grammatical theme.
- It displays a numerical performance score.
- The score is represented by a circular indicator, not a horizontal progress bar.
- Its score is based on eligible assessed can-do evidence.
- Locked and unreleased can-do statements do not reduce the score.
- It can aggregate evidence from exercises involving different senses and lexical units.
- It distinguishes current performance from the amount of the grammar hierarchy released.
- Individual can-do performance can be inspected in the expanded view.

## 9. Related specifications

- [FF-01 — Product Architecture and Terminology](https://github.com/arachnid-twerp/lexical-frame-app/wiki/%23-FF%E2%80%9001-%E2%80%94-Product-Architecture-and-Terminology)
- [FF-05 — Grammatical Can-Do Statements and Release Hierarchy](https://github.com/arachnid-twerp/lexical-frame-app/wiki/%23-FF%E2%80%9005-%E2%80%94-Grammatical-Can%E2%80%90Do-Statements-and-Release-Hierarchy)
- [FF-06 — Learning Progress and Mastery Model](https://github.com/arachnid-twerp/lexical-frame-app/wiki/%23-FF%E2%80%9006-%E2%80%94-Learning-Progress-and-Mastery-Model)
- FF-08 — Card Visual Design and Component Schematics *(to be created when detailed visual design begins)*

