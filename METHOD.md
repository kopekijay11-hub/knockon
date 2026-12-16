# Method

This document describes how the KnockOn public-repo example digests are
produced and the limitations that apply to them.

## Scope of examples

The example digests (SigNoz and OpenTelemetry) are built from public GitHub
repositories only. No token is used, no private repository is read, and no
customer data is involved. They are public-repo examples, not customer results.

## Evidence rules

- No diff content is quoted in any digest item.
- Every impact claim carries repository-sourced evidence (changed files, service
  layout, helm charts, CI workflows, CODEOWNERS, PR metadata); impact claims
  without evidence are omitted, never invented.
- Each item states what changed (commit/PR link), the affected service/component
  (named, with repository evidence), who owns it (source named, e.g. CODEOWNERS
  or PR author), and an impact class: DOWNSTREAM when a named service/consumer
  other than the changed component is evidenced, SAME-SERVICE when only the
  changed component itself is evidenced. SAME-SERVICE impact is not presented as
  knock-on/downstream impact. Current public example digests evidence
  same-service effects; downstream impact is not yet proven.

## Data handling

- Secrets are redacted before persistence (field name and hash only).
- Observed time and effective time are kept as separate fields; they are not
  conflated.

## Known limitations

- Relevance filtering: digest selection is heuristic and may over- or
  under-represent particular repositories; this is a known limitation, not a
  guarantee of the most important changes.
- Knock-on (downstream) impact is only claimed when evidenced by a named
  service or consumer; single-repo changes are labelled SAME-SERVICE, never
  presented as knock-on impact. The current public digests contain no evidenced
  downstream-impact claims.
- Customer demand is unvalidated. No engineer has been contacted, no payment
  has been received, and no team has committed to use KnockOn.
- Downstream-impact suppression (2026-12-16): cold test on unseen orgs returned
  30/40 items correct; downstream-impact claims produced false positives, with 8
  false downstream claims removed by hand. Downstream claims are suppressed in
  concierge digests until re-proven cold with true claims.
