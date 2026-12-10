# FluencyFrames Documentation Index

This folder contains the initial supporting specifications for the FluencyFrames project.

## Core naming convention

Use filenames in this format:

`FF-[two-digit-number]_[Descriptive_Name].md`

- `FF` identifies FluencyFrames.
- The two-digit number establishes the document's position in the documentation set.
- The descriptive name identifies the subject.
- Use underscores between words.
- Keep existing filenames stable once they are referenced by other documents.

## Initial document set

| Filename | Purpose |
|---|---|
| `FF-00_Project_Background.md` | Main project vision, principles, development plan and links to supporting documents |
| `FF-01_Product_Architecture_and_Terminology.md` | Core entities, definitions and relationships |
| `FF-02_Sense_Card_Specification.md` | Sense-card behaviour, progress bar and expanded lexical-unit list |
| `FF-03_Grammar_Card_Specification.md` | Grammar-card behaviour, circular performance score and cross-sense evidence |
| `FF-04_Lexical_Unit_and_Forms_Specification.md` | Lexical units, parts of speech, inflections, gerunds and derivations |
| `FF-05_Grammatical_Can_Do_and_Release_Hierarchy.md` | Can-do statements, prerequisites and hierarchical release |
| `FF-06_Learning_Progress_and_Mastery_Model.md` | Progress metrics, denominators, performance and coverage |
| `FF-07_Data_Model_and_Relationship_Schema.md` | Future database entities, keys and relationship diagrams |
| `FF-08_Card_Visual_Design_and_Component_Schematics.md` | Future detailed visual schematics and component states |

## How to extend the documentation

1. Search this index for an existing specification before creating a new document.
2. Extend the existing document if the new material belongs to its subject.
3. Create a new numbered document only when the subject needs a distinct specification.
4. Add the new document to this index and to the relevant cross-reference sections.
5. Use the terminology defined in `FF-01_Product_Architecture_and_Terminology.md`.
6. Do not duplicate the same rule in several documents. Define it in one authoritative place and reference it elsewhere.

## Important ownership of decisions

- Sense-card appearance and behaviour: `FF-02`.
- Grammar-card appearance and behaviour: `FF-03`.
- Lexical units and their forms: `FF-04`.
- Can-do hierarchy and release: `FF-05`.
- Calculations and mastery definitions: `FF-06`.
- Technical database implementation: future `FF-07`.
- Detailed visual component layouts: future `FF-08`.

The main project background document should summarise the architecture and link to these specifications rather than reproducing every technical detail.
