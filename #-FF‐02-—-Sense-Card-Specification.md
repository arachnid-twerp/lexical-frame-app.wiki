# FF-02 — Sense Card Specification

**Project:** FluencyFrames  
**Document type:** UI and functional specification  
**Status:** Initial specification; subject to validation  
**Purpose:** Define the sense card, its progress indicator, expanded view and relationship with lexical units.

## 1. Purpose

A sense card is the learner-facing representation of a semantic category. It gives the learner a high-level view of integration across the lexical units associated with that sense.

Example sense: `ENCOURAGE / DISCOURAGE`.

The card is semantic rather than grammatical. Its title may contain a verb, noun or adjective, but the sense can include relevant lexical units and forms from different parts of speech.

## 2. Main-card information

The main sense card should display:

1. Sense title.
2. Sense description or concise semantic cue, where useful.
3. Integrated percentage.
4. Horizontal progress bar representing that percentage.
5. Optional count or status information, provided it does not clutter the card.

The percentage and progress bar represent integration across the sense's lexical units, according to the rules in `FF-06_Learning_Progress_and_Mastery_Model.md`.

**Visual rule:** Sense progress is represented by a horizontal progress bar. Do not use the grammar-card circular score treatment for sense cards.

## 3. Expanded sense view

Clicking a sense card opens its detailed view.

The expanded view must show all lexical units assigned to that sense, including units the learner has not yet encountered.

### 3.1 Encountered lexical units

Lexical units already released or encountered should be displayed normally, with their individual progress or mastery status.

The learner should be able to identify which items are being learned and which are more fully integrated.

### 3.2 Unencountered lexical units

Lexical units not yet encountered should remain visible but be visually greyed out.

This is intentional: the learner can see the scope of the sense without being presented with unreleased content as if it were already available.

Greyed-out items must not be counted as failures or reduce the learner's integration percentage.

Do not expose unreleased answer content merely because the item is visible in the list. The display can show the lexical-unit label if that is part of the chosen product design, but detailed teaching content and exercises remain subject to release rules.

## 4. Lexical-unit detail

Selecting an encountered lexical unit should open its detail view or learning history.

The detail should be capable of showing:
- The underlying lexical unit.
- Relevant lexical forms.
- Parts of speech and transformations.
- Grammatical can-do statements through which it has been practised.
- Relevant lexical chunks.
- Exercise history and retrieval conditions.
- Progress by relevant form or application, where supported.

The lexical unit must not be treated as mastered merely because one familiar form has been produced successfully.

## 5. Sense membership and parts of speech

A sense may contain lexical units whose relevant forms span different parts of speech.

Example:

- Sense: `ENCOURAGE / DISCOURAGE`
- Lexical unit: `GOAD`
- Form: `goading`
- Function in a particular sentence: gerund functioning as a noun

Target sentence:

"Sales directors must immediately cease acts such as goading employees who are missing sales targets."

This exercise contributes to the GOAD lexical unit's integration even though the learner produces GOADING in a nominal function.

The sense card must not be restricted to the part of speech used in its title.

## 6. What the sense percentage means

The sense percentage is an aggregate measure of integration across the sense's lexical units.

It is not:
- The percentage of all words in the sense that have been unlocked.
- A simple count of correct answers.
- A score for one exercise.
- A measure of grammar competence.

The exact calculation, eligibility rules and treatment of partially integrated lexical units are defined centrally in `FF-06_Learning_Progress_and_Mastery_Model.md`.

At minimum, unreleased or unencountered lexical units must not be treated as incorrect or unmastered attempts in a way that artificially lowers the learner's score.

## 7. Conceptual schematic

```text
┌──────────────────────────────────────────────┐
│ ENCOURAGE / DISCOURAGE                       │
│                                              │
│ Sense integration: 62%                      │
│ ████████████░░░░░░░░                         │
│                                              │
│ Click to view lexical units                  │
└──────────────────────────────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────────┐
│ ENCOURAGE / DISCOURAGE — LEXICAL UNITS       │
│                                              │
│  PUT OFF             85%                     │
│  DETER               70%                     │
│  GOAD                35%                     │
│  DISHEARTEN          20%                     │
│  [unreleased item]   greyed out              │
│  [unreleased item]   greyed out              │
└──────────────────────────────────────────────┘
```

Illustrative percentages only. The final visual design and aggregation formula are defined separately.

## 8. Acceptance criteria

A sense-card implementation is not complete until:

- The main card identifies the sense.
- The main card displays a percentage and horizontal progress bar.
- The percentage follows the central mastery model.
- Clicking the card opens the associated lexical-unit list.
- All assigned lexical units are represented in that list.
- Unencountered items are visibly greyed out.
- Unencountered items do not count as failed attempts.
- Encountered lexical units can display their own progress.
- The system supports forms from different parts of speech under the same lexical unit and sense.

## 9. Related specifications

- [FF-01 — Product Architecture and Terminology](https://github.com/arachnid-twerp/lexical-frame-app/wiki/%23-FF%E2%80%9001-%E2%80%94-Product-Architecture-and-Terminology)
- [FF-04 — Lexical Unit and Forms Specification](https://github.com/arachnid-twerp/lexical-frame-app/wiki/%23-FF%E2%80%9004-%E2%80%94-Lexical-Unit-and-Forms-Specification)
- [FF-06 — Learning Progress and Mastery Model](https://github.com/arachnid-twerp/lexical-frame-app/wiki/%23-FF%E2%80%9006-%E2%80%94-Learning-Progress-and-Mastery-Model)
- FF-08 — Card Visual Design and Component Schematics *(to be created when detailed visual design begins)*

