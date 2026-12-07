# Method

KnockOn digests are hand-made, one per repo per window.

## Item selection

Target 5–8 items per digest. Select only changes with the clearest cross-service or platform impact; drop single-service dependency bumps, narrow single-service changes, and duplicates of an already-covered theme.

## Evidence requirement

Every impact claim carries evidence from the repo itself (file paths and line numbers, CODEOWNERS, PR metadata) or is omitted. No diff content is quoted.

## Per-item derivation log

Each item is logged as:

- Derived from deterministic data — merge date, author, SHA, PR from `git log` on the default branch; changed files from `git show --stat`; file contents and line references from the repo.
- Needed human judgment — only the interpretive step (e.g. judging that a shared config change is cross-service-relevant).

Ownership is deterministic (CODEOWNERS default owner plus PR author from `git log`).

## Rules

- 5–8 items per digest.
- No impact claim without evidence.
- No diff content quoted.
- One per-item log of deterministic data vs human judgment.
