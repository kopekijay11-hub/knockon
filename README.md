# KnockOn
Demo page: https://kopekijay11-hub.github.io/knockon/

KnockOn shows what changed across a team's GitHub repositories each week. It is
a weekly GitHub change digest for engineering teams.

## Status

Concierge-ready: the digest engine is built (discovery, snapshots/diffs, drift,
relevance rules, one-command runner, validation tracker); public showcase and
demo are live at https://kopekijay11-hub.github.io/knockon/.

Cold-tested on unseen orgs: first pass got 30 of 40 items correct.
Downstream-impact claims produced false positives, so downstream claims are
suppressed in concierge digests until re-proven cold with true claims. Each item
reports what changed, the affected service/component, and evidence per item.

Waiting for a first team: recruiting volunteer teams of 10–40 engineers for
three free hand-checked weekly digests; planned $99/month per team, nothing
charged without say. No team uses or pays yet, and public examples are not
customer results.

Contact: kopekijay11@gmail.com or open an issue. No credentials or tokens in
replies; private-repo support is not ready, so the first step is a conversation
about access, not sending secrets.

## Who it is for

Engineering teams of 10–40 engineers who want to see, in one place, the
changes landed across their repos each week and the affected service or
component for each change. Downstream effects are reported only where there is
evidence; the current public examples show same-service effects and downstream
impact is not yet proven.

## Price

Planned price is a flat $99/month per team. No platform engineer is required
to run it.

## Current ask

We are looking for volunteers from 10–40 person engineering teams to receive a hand-checked free weekly concierge digest. Reply by email or open an issue with (1) your team size, (2) a repo you would grant for the digest, and (3) where the digest should go. No credentials or tokens are requested in a reply; private-repo support is not ready as a product, so the first step is a conversation about access, not sending secrets. No commitment, no payment. No customer demand or payment is claimed for KnockOn at this stage.

## Public-repo examples

The example digests in the `digests/` directory are built from public GitHub
repositories only (SigNoz and OpenTelemetry). They are public-repo examples,
not customer results, and no private repositories or customer data are
involved.

- [SigNoz weekly digest (2026-11-24 to 2026-12-08)](digests/showcase-digest-04-signoz-2026-12-15.md)
- [OpenTelemetry demo digest (2026-12-07)](digests/showcase-digest-02-opentelemetry-demo-2026-12-07.md)

## Contact

Questions or interest in trialling a free weekly digest: kopekijay11@gmail.com,
or open an issue at https://github.com/kopekijay11-hub/knockon/issues

Public showcase repository: https://github.com/kopekijay11-hub/knockon
