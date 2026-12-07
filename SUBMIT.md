# How to submit

## Steps

1. Fork this repository.
2. Create the folder `submissions/<your-github-handle>/`.
3. Copy `task-A-taxonomy/template.json` to `submissions/<handle>/task-A.json` — or `task-B-conflict/template.json` to `task-B.json`. You can submit one task or both.
4. Fill in all 8 entries. Delete the `_example` / `_readme` keys. Leave `id` values as `A1..A8` / `B1..B8`.
5. Set `author` to your handle and `author_type` to `EXTERNAL_HUMAN` or `EXTERNAL_MODEL`.
6. Keep all four `declaration` values `true`. If any is not true for you, stop — do not submit.
7. Open a pull request titled `submission: <handle> task-A` (and/or `task-B`).

## What gets checked

| check | rule |
|---|---|
| JSON validity | parses, exact key names, 8 entries |
| completeness | no empty required fields |
| Task A: escapes all seven labels | each `why_out_of_taxonomy` names the closest label **and** a reason that is not "missing data / missing method / vague / unresolvable" |
| Task B: no provenance | both records: `provenance` = `none`, no document id, no date, no named source, no unit/period mismatch |
| Task B: same entity, same attribute | both records describe one entity's one attribute |
| originality | declaration asserted (not verifiable by us) |

## What you get back

Accept, or return with the specific failed check. No scores, no rankings, no feedback on difficulty.

## Licensing

By opening a pull request you agree your submission is released under CC0 1.0. Do not submit confidential material, personal data, or anything you do not have the right to publish.

## Negative

- Merged ≠ correct. A merged task set may still turn out to be unusable when it is run; we will not come back and argue about it.
- Multiple accounts submitting near-identical sets will be treated as one submission.
- We may close the PR without a reason if the volume is unmanageable. That is not a judgment of your work.