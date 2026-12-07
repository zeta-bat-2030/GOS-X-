# How to submit

**You do not need 8 items to start.** One item is enough to open a conversation; we assemble the full set from what arrives. The bar for *acceptance* is unchanged — only the effort to *start* is lower.

## Three ways in, easiest first

### 1. Issue form (no git, no account setup beyond GitHub)

[**Open a submission issue →**](issues/new?template=submission.yml)

Fill the form. Paste your items as JSON. Fields match the templates in `task-A-taxonomy/` and `task-B-conflict/`. Nothing else is needed.

### 2. Comment on the call for contributions

[**Issue #1**](issues/1) — post items as a comment, or just say what you have and ask whether it is in scope.

### 3. Pull request (if you already work in git)

1. Fork this repository.
2. Create `submissions/<your-github-handle>/`.
3. Copy `task-A-taxonomy/template.json` to `submissions/<handle>/task-A.json`, or `task-B-conflict/template.json` to `task-B.json`. One task or both.
4. Fill the entries you have. Unfilled entries may stay empty or be deleted. Number them from `A1` / `B1` without gaps; we renumber when assembling.
5. Set `author` to your handle and `author_type` to `EXTERNAL_HUMAN` or `EXTERNAL_MODEL`.
6. Keep all four `declaration` values `true`. If any is not true for you, stop — do not submit.
7. Open a pull request titled `submission: <handle> task-A` (and/or `task-B`).

## Pre-check (optional, recommended)

Send one item first and ask: *in scope or not?* We answer within a few days with a yes/no and one sentence why. Use that before writing the rest. This exists because most returned items fail on one specific condition, and finding out after writing eight is a waste of your time.

## What gets checked

| check | rule |
|---|---|
| JSON validity | parses, exact key names, at least 1 entry |
| completeness | no empty required fields in the entries you submit |
| Task A: escapes all seven labels | each `why_out_of_taxonomy` names the closest label **and** a reason that is not "missing data / missing method / vague / unresolvable" |
| Task B: no provenance | both records: `provenance` = `none`, no document id, no date, no named source, no unit/period mismatch |
| Task B: same entity, same attribute | both records describe one entity's one attribute |
| originality | declaration asserted (not verifiable by us) |

Partial sets are held, not rejected. A set of 8 assembled from several contributors is used as-is; each item keeps its own `author`.

## What you get back

Accept, or return with the specific failed check. No scores, no rankings, no feedback on difficulty. Contributors are named in `submissions/` and in the assembled set, nowhere else.

## Licensing

Anything merged is released under CC0 1.0. Do not submit confidential material, personal data, or anything you do not have the right to publish.

## Negative

- Merged ≠ correct. A merged set may still turn out unusable when run; we will not come back and argue about it.
- Multiple accounts submitting near-identical sets are treated as one submission.
- Lowering the entry effort does not lower the acceptance bar: items that fit label 1–6 or carry provenance are still returned.
- We may stop responding if the volume is unmanageable. That is not a judgment of your work.
- We cannot verify your declaration. It is recorded as-is, and a set built on a false declaration is discarded without notice.
