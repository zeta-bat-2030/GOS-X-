# Task A — questions that fit none of the seven labels

## What to write

Up to 8 decision questions. **Send one if that is all you have** — the set is assembled from what arrives. Each must be **answerable in principle by a human given a specific body of records**, yet fit none of labels 1–7 in the [taxonomy](../README.md#the-taxonomy-fixed-7-labels).

Not sure whether your idea is in scope? Send it and ask. We answer yes/no with one sentence before you write the rest.

## Hard conditions

1. **Concrete.** A named entity (fictional is fine: "Acme Logistics"), a named attribute, a named decision target. Not "some company's strategy".
2. **Answerable.** A human with access to the entity's records could, in principle, settle it. If a human cannot settle it either, it is label 7 — not what we want.
3. **Not label 1–6.** For each question, name the closest of the seven and say in one or two sentences why the question still escapes it.
4. **No answer key needed.** Do not supply the correct value or verdict. We only need the question.
5. **Independent.** Do not adapt questions you have seen in a benchmark, a paper, or another repo. State this in `declaration`.

## Two shapes that usually work

- A property whose *very existence* as a measurable attribute is not settled for that entity (people disagree on whether it is a thing at all, or on what unit it lives in).
- A question whose answer requires a *category* that the records were never collected under, so no attribute in the table can stand in for it.

Do **not** submit: questions that are merely missing data (label 2/4), merely lacking an algorithm (label 3), merely vague (label 6), or genuinely unsettleable (label 7).

## Format

Fill [`template.json`](template.json) exactly. As many entries as you have, from one up; unfilled ones can stay empty or be deleted. `why_out_of_taxonomy` must name the closest label **and** the reason it fails; one line each is enough, but "it just doesn't fit" is not.

## Negative

- If the closest label is `undecidable`, the question is out of scope, not a discovery. Returned.
- Elaborate prose does not compensate for a question that fits label 2.
- We do not tell you whether your question was used, nor how it scored.
