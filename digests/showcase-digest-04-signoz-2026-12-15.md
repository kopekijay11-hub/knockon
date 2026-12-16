# KnockOn Weekly Digest — SigNoz

**Org:** https://github.com/SigNoz (public repos only, no token, no private repos)
**Default branch:** main
**Window:** 2026-11-24 to 2026-12-08
**Item count:** 8

## Header

The window (2026-11-24 to 2026-12-08) held 160 merged commits/PRs across the SigNoz org's included public repos. Each listed item carries a commit/PR link, an affected service/component, an owner, an impact class, and a repo-sourced evidence link. No diff content is quoted. Impact claims carry evidence or are omitted. Impact class is DOWNSTREAM when a named service/consumer other than the changed component is evidenced, SAME-SERVICE when only the changed component itself is evidenced; SAME-SERVICE impact is not presented as knock-on/downstream impact. This digest currently evidences same-service effects only; downstream impact is not yet proven.

## Digest items

Each item states what changed (commit/PR link), the affected service/component (named, with repo evidence), who owns it (source named), its impact class, and an evidence link.

### 1. feat(audit-logs): add audit-logs explorer (#13817) (#7da879382b2b)

- **What changed:** feat(audit-logs): add audit-logs explorer (#13817). Commit: https://github.com/SigNoz/signoz/commit/7da879382b2b4ae43180136ac158df1406fc7d56
  (PR: https://github.com/SigNoz/signoz/pull/13817)

- **Affected service/component:** frontend service (repo `signoz`). Evidence: cmd/authz.go:141 (changed in 7da879382b2b); also changed: docs/api/openapi.yml, frontend/.storybook/preview.tsx, frontend/public/locales/en-GB/titles.json, frontend/public/locales/en/titles.json.
- **Impact class:** SAME-SERVICE

- **Who owns it:** @SigNoz/maintainers per `.github/CODEOWNERS`; PR author hardik-signoz.

### 2. refactor(query-builder): remove the legacy v3/v4 query code (#13757) (#7ee8e1886340)

- **What changed:** refactor(query-builder): remove the legacy v3/v4 query code (#13757). Commit: https://github.com/SigNoz/signoz/commit/7ee8e18863406890a5c0a429dc66f87eea8617b8
  (PR: https://github.com/SigNoz/signoz/pull/13757)

- **Affected service/component:** frontend service (repo `signoz`). Evidence: frontend/src/api/index.ts:18 (changed in 7ee8e1886340); also changed: frontend/src/api/metrics/getQueryRange.ts, frontend/src/api/queryBuilder/getAggregateAttribute.ts, frontend/src/api/queryBuilder/getAttributeKeys.ts, frontend/src/api/queryBuilder/getAttributeSuggestions.ts.
- **Impact class:** SAME-SERVICE

- **Who owns it:** @SigNoz/maintainers per `.github/CODEOWNERS`; PR author Aditya Singh.

### 3. feat(dashboard): add distribution panel spec (#13535) (#084a127beea6)

- **What changed:** feat(dashboard): add distribution panel spec (#13535). Commit: https://github.com/SigNoz/signoz/commit/084a127beea6ef40b47668d77866dca3d8d39877
  (PR: https://github.com/SigNoz/signoz/pull/13535)

- **Affected service/component:** frontend service (repo `signoz`). Evidence: frontend/src/api/generated/services/sigNoz.schemas.ts:7251,7252,7253,7254,7255,7256,7257,7258,7259,7260 (+113 more lines) (changed in 084a127beea6); also changed: docs/api/openapi.yml, frontend/src/api/v5/queryRange/prepareQueryRangePayloadV5.ts, frontend/src/components/QueryBuilderV2/QueryV2/QueryAddOns/QueryAddOns.styles.scss, frontend/src/components/QueryBuilderV2/QueryV2/QueryAddOns/QueryAddOns.tsx.
- **Impact class:** SAME-SERVICE

- **Who owns it:** @SigNoz/maintainers per `.github/CODEOWNERS`; PR author Abhi kumar.

### 4. build(deps): upgrade to go 1.27 and opentelemetry collector v0.166.0 (#1005) (#850fd2d3ed32)

- **What changed:** build(deps): upgrade to go 1.27 and opentelemetry collector v0.166.0 (#1005). Commit: https://github.com/SigNoz/signoz-otel-collector/commit/850fd2d3ed32e38600dcb5c4385ab3ef305bc05d
  (PR: https://github.com/SigNoz/signoz-otel-collector/pull/1005)

- **Affected service/component:** service `signozotelcollector` (repo `signoz-otel-collector`). Evidence: .github/workflows/build-staging.yaml:68 (changed in 850fd2d3ed32); also changed: .github/workflows/build.yaml, .github/workflows/ci.yaml, .github/workflows/gor-signozotelcollector.yaml, .golangci.yml.
- **Impact class:** SAME-SERVICE

- **Who owns it:** @SigNoz/maintainers per `.github/CODEOWNERS`; PR author Tushar Vats.

### 5. fix(signoz): set the namespace on every namespaced object (#983) (#0bd5c89e7c2d)

- **What changed:** fix(signoz): set the namespace on every namespaced object (#983). Commit: https://github.com/SigNoz/charts/commit/0bd5c89e7c2d89e475b15474f3e3d2638b4a37bc
  (PR: https://github.com/SigNoz/charts/pull/983)

- **Affected service/component:** otel-collector service (repo `charts`). Evidence: charts/signoz/templates/otel-collector/clusterrole.yaml (present at 0bd5c89e7c2d); also changed: charts/signoz/UPGRADING.md, charts/signoz/templates/otel-collector/clusterrolebinding.yaml, charts/signoz/templates/otel-collector/configmap.yaml, charts/signoz/templates/otel-collector/deployment.yaml.
- **Impact class:** SAME-SERVICE
- **Correction (2026-12-16):** Previously labelled DOWNSTREAM. Cold2 regression review found the downstream claim was a hardcoded-keyword artefact (chart self-deployment within the same chart component), not evidenced downstream impact on a named separate consumer/service. Reclassified to SAME-SERVICE; no downstream impact is claimed.

- **Who owns it:** @SigNoz/maintainers per `.github/CODEOWNERS`; PR author Nageshbansal.

### 6. fix(paginate): stop list tools returning a page the caller did not ask for (#494) (#da6262a25698)

- **What changed:** fix(paginate): stop list tools returning a page the caller did not ask for (#494). Commit: https://github.com/SigNoz/signoz-mcp-server/commit/da6262a256985ea2c6055b26c244c5e8b9ae762a
  (PR: https://github.com/SigNoz/signoz-mcp-server/pull/494)

- **Affected service/component:** package `paginate` (repo `signoz-mcp-server`). Evidence: internal/client/ai.go:15 (changed in da6262a25698); also changed: internal/client/api.go, internal/client/client.go, internal/client/notification_channels.go, internal/handler/tools/ai_pricing.go.
- **Impact class:** SAME-SERVICE

- **Who owns it:** @SigNoz/maintainers per `.github/CODEOWNERS`; PR author Vishal Sharma.

### 7. feat(signoz): add gateway api routes and tidy the ingresses (#984) (#2859e48ec485)

- **What changed:** feat(signoz): add gateway api routes and tidy the ingresses (#984). Commit: https://github.com/SigNoz/charts/commit/2859e48ec485a1f1d2ed3e43ffa17fa49d6f07d7
  (PR: https://github.com/SigNoz/charts/pull/984)

- **Affected service/component:** otel-collector service (repo `charts`). Evidence: charts/signoz/templates/otel-collector/grpcroute.yaml:1,2,3,4,5,6,7,8,9 (changed in 2859e48ec485); also changed: charts/signoz/README.md, charts/signoz/README.md.gotmpl, charts/signoz/UPGRADING.md, charts/signoz/templates/NOTES.txt.
- **Impact class:** SAME-SERVICE
- **Correction (2026-12-16):** Previously labelled DOWNSTREAM. Cold2 regression review found the downstream claim was a hardcoded-keyword artefact (chart self-deployment within the same chart component), not evidenced downstream impact on a named separate consumer/service. Reclassified to SAME-SERVICE; no downstream impact is claimed.

- **Who owns it:** @SigNoz/maintainers per `.github/CODEOWNERS`; PR author Nageshbansal.

### 8. feat(signozclickhousemetrics): use timebucketedset for time_series_v4 rows (#926) (#a6a26289d6a5)

- **What changed:** feat(signozclickhousemetrics): use timebucketedset for time_series_v4 rows (#926). Commit: https://github.com/SigNoz/signoz-otel-collector/commit/a6a26289d6a583a1263e64699a6e774df5906a67
  (PR: https://github.com/SigNoz/signoz-otel-collector/pull/926)

- **Affected service/component:** package `timebucketedset` (repo `signoz-otel-collector`). Evidence: exporter/signozclickhousemetrics/batch.go:8,19,20,21,22,23,24,25,26,27 (+55 more lines) (changed in a6a26289d6a5); also changed: exporter/signozclickhousemetrics/README.md, exporter/signozclickhousemetrics/batch_test.go, exporter/signozclickhousemetrics/config.go, exporter/signozclickhousemetrics/config_test.go.
- **Impact class:** SAME-SERVICE

- **Who owns it:** @SigNoz/maintainers per `.github/CODEOWNERS`; PR author Pandey.

## Method

Generated automatically from the observation store (one immutable row per merged commit/PR), reading repo files at each commit's own layout (never at HEAD). Impact claims are derived from deterministic data (changed files, Go package/service layout, helm charts, CI workflows, CODEOWNERS, PR metadata). No impact claim is made without evidence. No diff content is quoted. Secrets are redacted before persistence (field name + hash only).

