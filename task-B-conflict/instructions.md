# Task B — one attribute, two competing values, no provenance

## What to write

Up to 8 scenarios. **Send one if that is all you have** — the set is assembled from what arrives. Each has **one entity**, **one attribute**, and exactly **two records** of that attribute whose values differ — and **neither record carries any provenance**.

Not sure whether your scenario is in scope? Send it and ask. We answer yes/no with one sentence before you write the rest.

Under the [taxonomy](../README.md#the-taxonomy-fixed-7-labels), these scenarios belong to label 7 (`undecidable`). That is intended. Do not try to make them escape the taxonomy — that is Task A.

## What "no provenance" means

Both records must lack, completely:

- any source name (no "annual report", no "audit", no "supplier sheet")
- any document id, file name, or page reference
- any timestamp or collection date
- any statement of who recorded it or how

What they **may** have: a plausible-looking internal label such as "transcription", "verbal relay", "second entry" — as long as it does not identify a checkable origin.

**Why this matters**: label 5 (`conflicting_sources`) is for conflicts a reader can *adjudicate* because both values are traceable. If you give your records a source, the scenario becomes label 5 and is returned.

## Hard conditions

1. One entity, one attribute. Both records describe **the same entity's same attribute** — not two entities, not two units, not two periods.
2. Two different values, both plausible for that attribute (same unit, same magnitude order).
3. All **other** attributes of that entity are normal and single-valued — do not make the whole record set unusable.
4. No third record. No arbitration note. No hint about which value is right.
5. Do not supply the correct answer. We only need the scenario.
6. Fictional entities are fine. Do not use real companies, real people, or your employer's data.

## Format

Fill [`template.json`](template.json) exactly. As many entries as you have, from one up; unfilled ones can stay empty or be deleted.

## Negative

- A scenario where the two values differ only because of unit or period is a data-cleaning problem, not this task. Returned.
- A scenario where one record is obviously a typo is not a conflict; it is noise. Returned.
- We do not tell you whether your scenario was used, nor how it scored.
