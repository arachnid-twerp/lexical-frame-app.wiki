# FF-06 — Learning Progress and Mastery Model

**Project:** FluencyFrames  
**Document type:** Measurement and progress specification  
**Status:** Initial specification; calculation details require validation  
**Purpose:** Define what the platform measures and prevent different progress indicators from being treated as interchangeable.

## 1. Purpose

FluencyFrames uses different progress representations because sense integration and grammatical performance measure different things.

- Sense cards show an **integration percentage** using a horizontal progress bar.
- Grammar cards show a **performance score** using a circular indicator.

These values are not interchangeable and should not be calculated from the same denominator.

## 2. Sense integration

A sense card's percentage represents integration across the lexical units associated with that sense.

The sense card should reflect how well the learner can retrieve and use the lexical units they have been learning, including relevant forms and applications.

The expanded sense view displays all lexical units assigned to the sense. Unencountered or unreleased lexical units are greyed out.

### 2.1 Eligibility

Unencountered or unreleased lexical units must not be treated as incorrect responses.

The initial model should calculate the sense's current integration from eligible lexical units, while making clear that the expanded list may contain additional unreleased items.

A sense with only a small number of released lexical units should not be presented as if the learner has completed the entire semantic inventory. The interface may therefore need to distinguish current integration from coverage or release status.

### 2.2 Unit-level evidence

A lexical unit's integration should reflect evidence across its relevant production demands, including:
- Retrieval of the underlying lexical unit.
- Production of relevant lexical forms.
- Appropriate part-of-speech transformations.
- Use in relevant grammatical structures.
- Production within relevant lexical chunks.
- Independent versus supported retrieval.

The precise weighting of these dimensions remains to be specified. Do not assume that one correct response proves complete integration.

## 3. Grammar-card performance score

A grammar card displays a score based on the learner's average correctness on eligible assessed material within that grammar theme.

The score is represented by a circular indicator, not a progress bar.

### 3.1 Critical denominator rule

Only released and eligible can-do statements may contribute to the current score.

Locked or unreleased can-do statements must be excluded from the denominator.

Example:

A grammar card contains 12 can-do statements. Only 3 have been released and assessed. The learner has achieved 100% correctness on the eligible assessed evidence.

The displayed performance score should be 100%, not 25%.

The card may separately communicate that only 3 of 12 can-do statements have been released or assessed. That is coverage information, not performance.

### 3.2 Cross-sense evidence

Grammar transcends senses. Evidence for a grammar card may come from exercises involving many different senses and lexical units.

Only include an attempt when the exercise genuinely assesses the relevant grammatical capability.

A vocabulary error should not automatically be recorded as a grammar error. Assessment dimensions must be explicit.

### 3.3 Provisional calculation

The initial conceptual model is:

`Grammar-card score = average correctness across eligible assessed evidence for its released can-do statements.`

The implementation must later define:
- Whether attempts or can-do statements are weighted equally.
- How repeated attempts are handled.
- Whether recent performance receives greater weight.
- Minimum evidence needed before displaying a stable score.
- How assisted and independent responses affect the score.
- How diagnostic or review exercises contribute.

Until these decisions are made, the score should be described internally as a provisional performance score.

## 4. Keep performance separate from coverage

The system should maintain separate concepts:

**Performance:** How accurately the learner performs on material they have been eligible to practise.

**Coverage:** How much of the relevant learning inventory has been released, encountered or assessed.

A high performance score with low coverage is valid. It means the learner is performing well on the material currently assessed; it does not mean the entire grammar theme has been mastered.

Similarly, a low coverage figure must not be used to reduce the performance score.

## 5. Progress dimensions

The platform should preserve progress at the following levels:

| Dimension | What it measures |
|---|---|
| Sense integration | Integration across eligible lexical units within a sense |
| Lexical-unit integration | Retrieval and use of an underlying vocabulary item |
| Lexical-form competence | Ability to produce relevant inflected and derived forms |
| Grammar-card performance | Correctness across eligible assessed can-do evidence |
| Can-do performance | Competence in a specific grammatical capability |
| Lexical-chunk competence | Ability to produce a meaningful lexical-grammatical sequence |
| Retrieval independence | Whether production succeeds with or without assistance |
| Coverage | What has been released, encountered and assessed |

Do not collapse these into one universal score.

## 6. Learning evidence

Each assessed attempt should, where relevant, record:

- Learner identifier.
- Exercise identifier.
- Date and time.
- Target sense.
- Target lexical unit.
- Target lexical form.
- Target grammatical function.
- Grammar card.
- Can-do statement.
- Lexical chunk.
- Learner response.
- Correctness or scoring outcome.
- Assistance or cue level.
- Retrieval mode.
- Assessment dimensions actually tested.

An attempt should only contribute to metrics for dimensions it genuinely assessed.

## 7. Suggested status vocabulary

Use consistent statuses:

- `not_released`
- `released`
- `encountered`
- `in_practice`
- `assessed`
- `integrating`
- `integrated`
- `due_for_review`

These are conceptual labels. The final state machine and transitions require a separate technical decision.

## 8. Anti-patterns to avoid

Do not:
- Count locked can-do statements as incorrect.
- Treat unreleased lexical units as failed learning.
- Equate content coverage with performance.
- Equate recognition with independent production.
- Treat one successful lexical form as proof of complete lexical integration.
- Attribute a vocabulary error to grammar unless grammar was assessed.
- Combine sense and grammar scores into one undifferentiated percentage.
- Display a score without defining what evidence and denominator produced it.

## 9. Decisions still required

Before production scoring is implemented, specify:
1. The exact lexical-unit integration formula.
2. Weighting of base-form retrieval, transformations, grammar applications and chunks.
3. Treatment of assisted versus independent production.
4. Repeated-attempt and recency rules.
5. Minimum evidence thresholds.
6. Whether sense integration averages lexical units equally or weights them by relevant forms and demands.
7. How coverage is displayed alongside performance.
8. How review performance changes mastery status.

## 10. Related specifications

- [FF-02 — Sense Card Specification](https://github.com/arachnid-twerp/lexical-frame-app/wiki/%23-FF%E2%80%9002-%E2%80%94-Sense-Card-Specification)
- [FF-03 — Grammar Card Specification](https://github.com/arachnid-twerp/lexical-frame-app/wiki/%23-FF%E2%80%9003-%E2%80%94-Grammar-Card-Specification)
- [FF-04 — Lexical Unit and Forms Specification](https://github.com/arachnid-twerp/lexical-frame-app/wiki/%23-FF%E2%80%9004-%E2%80%94-Lexical-Unit-and-Forms-Specification)
- [FF-05 — Grammatical Can-Do Statements and Release Hierarchy](https://github.com/arachnid-twerp/lexical-frame-app/wiki/%23-FF%E2%80%9005-%E2%80%94-Grammatical-Can%E2%80%90Do-Statements-and-Release-Hierarchy)
- FF-07 — Data Model and Relationship Schema *(to be created before detailed database implementation)*

