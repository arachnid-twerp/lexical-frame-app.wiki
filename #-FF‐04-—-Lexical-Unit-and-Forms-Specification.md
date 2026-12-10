# FF-04 — Lexical Unit and Forms Specification

**Project:** FluencyFrames  
**Document type:** Content and data specification  
**Status:** Initial specification; subject to validation  
**Purpose:** Define lexical units, their forms and the way transformations contribute to integration.

## 1. Purpose

This document distinguishes the underlying lexical unit from the particular form a learner encounters or produces.

FluencyFrames must assess more than the learner's ability to reproduce a base word. Learners need to retrieve and transform vocabulary into forms appropriate to the context and grammatical requirement.

## 2. Lexical unit versus lexical form

A **lexical unit** is the underlying vocabulary item being learned.

A **lexical form** is a particular inflected, derived or otherwise transformed form used in a specific context.

Example:

- Lexical unit: GOAD
- Lexical form: GOADING
- Contextual function: gerund functioning as a noun

The lexical unit remains GOAD. The exercise requires the learner to produce the form GOADING.

## 3. Forms associated with a lexical unit

Depending on the item, relevant forms may include:

- Inflectional forms.
- Different verb forms.
- Plural forms.
- Comparative and superlative forms.
- Gerunds and participles.
- Derived nouns.
- Nominalisations.
- Adjectival forms.
- Adverbial forms.
- Other productive derivations.

Not every lexical unit has every form. The content model must record only linguistically valid and relevant relationships.

## 4. Part of speech and grammatical function

Do not assume that a written form has only one grammatical function.

For example, `goading` may function as:
- A participle in a progressive verb construction.
- A modifier.
- A gerund functioning nominally.

The form, part of speech and syntactic function should be represented separately where the distinction matters to the learning objective.

An exercise should identify the function it is testing, not merely the spelling of the expected answer.

## 5. Sense membership

Lexical forms and transformations remain associated with the underlying lexical unit and its relevant sense when they express the intended meaning.

A sense card is not restricted to the part of speech used in its title.

Example:

- Sense: ENCOURAGE / DISCOURAGE
- Lexical unit: GOAD
- Required form: GOADING
- Grammatical function: noun-like gerund

Target sentence:

"Sales directors must immediately cease acts such as goading employees who are missing sales targets."

This exercise contributes to the integration of GOAD under ENCOURAGE / DISCOURAGE.

## 6. Integration across forms

A lexical unit is not fully integrated merely because the learner can produce its base form.

Full integration requires independent and accurate production across the reasonable forms and contexts in which the lexical unit naturally occurs.

The system should be able to distinguish:
- Base-form retrieval.
- Inflectional production.
- Derivational production.
- Part-of-speech transformation.
- Production within relevant grammatical structures.
- Production within lexical chunks.
- Independent versus supported retrieval.

A learner may be strong in one form and weak in another. The data model and progress model should preserve that distinction.

## 7. Content-record recommendations

A lexical-form record should be capable of storing:

- Stable form identifier.
- Parent lexical-unit identifier.
- Written form.
- Pronunciation or phonological information, if available.
- Part of speech.
- Morphological process or relationship.
- Grammatical function where relevant.
- Sense association, where the meaning is sense-specific.
- Example sentence.
- Register or usage notes where relevant.
- Whether the form is a target for active production or supporting information only.

A lexical unit may have multiple forms, and the same surface form may require separate records when its grammatical function or sense differs materially.

## 8. Exercise requirements

An exercise targeting a transformed form should specify:

- The underlying lexical unit.
- The expected lexical form.
- The grammatical function being tested.
- The relevant can-do statement.
- The contextual sentence or situation.
- Acceptable variants.
- The assessment criteria.

The learner may be shown the base lexical unit while being required to produce a different form.

Do not reveal the target form when the purpose is to test independent transformation.

## 9. Acceptance criteria

The implementation must:

- Keep lexical units distinct from their forms.
- Support multiple forms per lexical unit.
- Record part of speech and grammatical function where relevant.
- Associate forms with the appropriate sense.
- Allow transformed-form exercises to contribute to the parent lexical unit's integration.
- Preserve evidence of which forms the learner can and cannot produce.
- Avoid marking a lexical unit fully integrated solely on the basis of one familiar form.

## 10. Related specifications

- [FF-01 — Product Architecture and Terminology](https://github.com/arachnid-twerp/lexical-frame-app/wiki/%23-FF%E2%80%9001-%E2%80%94-Product-Architecture-and-Terminology)
- [FF-02 — Sense Card Specification](https://github.com/arachnid-twerp/lexical-frame-app/wiki/%23-FF%E2%80%9002-%E2%80%94-Sense-Card-Specification)
- [FF-05 — Grammatical Can-Do Statements and Release Hierarchy](https://github.com/arachnid-twerp/lexical-frame-app/wiki/%23-FF%E2%80%9005-%E2%80%94-Grammatical-Can%E2%80%90Do-Statements-and-Release-Hierarchy)
- [FF-06 — Learning Progress and Mastery Model](https://github.com/arachnid-twerp/lexical-frame-app/wiki/%23-FF%E2%80%9006-%E2%80%94-Learning-Progress-and-Mastery-Model)

