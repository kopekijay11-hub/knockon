# KnockOn

Release notes you can check against your commits.

- Landing / demo page: https://kopekijay11-hub.github.io/knockon/
- Earlier team-digest demo (archive, kept for the record): https://kopekijay11-hub.github.io/knockon/archive.html

## Status

Prototype, now focused on release notes. KnockOn reads a repository's commits
in a date window and writes customer-facing release notes - New / Improved /
Fixed - plus an "Also changed - review" tier, with every item linked to its
commit or pull request and every excluded change counted. Deterministic (same
input, same output), runs locally/privately, nothing sent to third-party AI.

No customers yet, and nothing is charged. Price is a hypothesis only:
$9-15/month.

## Install

Published on PyPI (Python 3.10+):

```bash
pip install knockon
knockon-notes --help
knockon-notes-ui        # local web UI at http://127.0.0.1:8765/
```

From a source checkout today: `python3 -m pip install .`, which installs the
same `knockon-notes` and `knockon-notes-ui` commands.

## GitHub Action

A composite action is at the root of this repository (`action.yml`): it
installs `knockon` from PyPI and runs the CLI on a trailing or fixed window.
A ready example is in `examples/release-notes.yml`. Marketplace listing is
prepared but not yet published. Example workflow steps:

```yaml
- id: notes
  uses: kopekijay11-hub/knockon@main
  with:
    repo: ${{ github.repository }}
    days: "30"
    out: RELEASE-NOTES.md
- run: cat "${{ steps.notes.outputs.notes }}"
```

## What the cold test showed

On five unseen public repositories, with the set, rubric and labels committed
before the runs: pooled recall 97.5% (77 of 79 customer-facing commits),
top-section noise 5.7%, 23 actions needed versus 71 for GitHub generated
release notes and 63 for git-cliff, 0 wrong items and 0 false claims.

The pre-registered verdict is still NOT_CLEARLY_LESS_WORK: the rule requires
every bar, and recall on one repo was 88.2% (bar 90%), top-section recall
missed on three repos and the review section exceeded its cap on three. The
landing page states the same numbers and limitation.

Reproducibility: the scoring scripts and their inputs are committed in the
source repository at `releasenotes/examples/cold-v3-2026-12-21/score.py` and
`releasenotes/examples/bench-2026-12-21/score.py` (inputs and committed outputs
beside them); one notesnook label was added after the run for UTC window
membership, recorded in `releasenotes/examples/COLD-V3-2026-12-21.md`.

## Waitlist

Email kopekijay11@gmail.com with the subject "KnockOn release-notes waitlist",
or open an issue at https://github.com/kopekijay11-hub/knockon/issues/new.
No form service, no account, no mailing list: a reply is the waitlist.

## Archive

The earlier weekly team-digest direction is kept for the record on the
[archive page](https://kopekijay11-hub.github.io/knockon/archive.html) and in
the `digests/` directory:

- [SigNoz weekly digest (2026-11-24 to 2026-12-08)](digests/showcase-digest-04-signoz-2026-12-15.md)
- [OpenTelemetry demo digest (2026-12-07)](digests/showcase-digest-02-opentelemetry-demo-2026-12-07.md)

Public showcase repository: https://github.com/kopekijay11-hub/knockon
