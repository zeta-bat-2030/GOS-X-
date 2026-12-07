# Classification Gap Probe — Task Set

Two small labeling tasks. Each is assembled from 8 items; 16 in total. No code, no data access, no prior knowledge of any implementation.

**Send one item if that is all you have.** Items are collected, not commissioned per person — one good item is worth more than eight rushed ones, and the set is assembled from whatever arrives.

**Purpose**: a study on the *coverage boundary* of a fixed 7-label decision taxonomy — specifically, whether there exist questions that the taxonomy cannot hold. Contributors write the questions; the labels are checked separately.

## The taxonomy (fixed, 7 labels)

Every question in this study is first assigned exactly one of these:

| # | label | meaning |
|---|---|---|
| 1 | `data_available` | the attributes needed are already at hand; the question can be answered directly |
| 2 | `needs_input` | a needed attribute is absent from the records but is written literally in free text you were given |
| 3 | `needs_method` | attributes are present, but no executable algorithm/procedure exists to answer it |
| 4 | `needs_observation` | a needed attribute can only be obtained by going and measuring it |
| 5 | `conflicting_sources` | one attribute has two different values, **and both values carry a traceable source** that lets a reader adjudicate |
| 6 | `underspecified` | the decision target or the constraints are not stated precisely enough to answer |
| 7 | `undecidable` | none of the above applies; a human reader cannot settle it either |

## Task A — find questions the taxonomy cannot hold

Write **up to 8** decision questions that fit **none** of the 7 labels. Realistic business/operations settings preferred (a company, a plant, a store, a lab). For each, state the closest label and why it still fails.

→ [`task-A-taxonomy/instructions.md`](task-A-taxonomy/instructions.md) · [`template.json`](task-A-taxonomy/template.json)

## Task B — records with two competing values and no provenance

Write **up to 8** scenarios: one entity, one attribute, **two records with different values, neither carrying any provenance** (no source, no document, no timestamp — e.g. two internal transcriptions, two verbal relays). All other attributes of that entity are normal and single-valued.

→ [`task-B-conflict/instructions.md`](task-B-conflict/instructions.md) · [`template.json`](task-B-conflict/template.json)

## How to submit

Any one of these works:

- **Issue form** (no git): open a submission issue and paste JSON — [submission form](issues/new?template=submission.yml).
- **Comment** on [the call for contributions](issues/1).
- **Pull request** adding `submissions/<your-github-handle>/task-A.json` and/or `task-B.json`.

Details, including an optional scope check on a single item before you write the rest: [`SUBMIT.md`](SUBMIT.md).

## License

Content in this repository is released under CC0 1.0. See the note in [`SUBMIT.md`](SUBMIT.md#licensing).

## Terms

- Content you submit is published under CC0. Do not submit anything confidential, personal, or taken from an employer without permission.
- Submissions are accepted or returned based on the format and the "fits none / no provenance" conditions only. Rejections are not judgments of quality.
- This repository is unrelated to any product. It collects labeling material only.

## Negative

- Nothing here measures a model. The tasks produce *inputs*; scoring happens elsewhere and is not published in this repository.
- An accepted submission is not an endorsement of its author's competence.
- We cannot verify a contributor's statement that they have not seen a similar task set. That statement is recorded as-is.
