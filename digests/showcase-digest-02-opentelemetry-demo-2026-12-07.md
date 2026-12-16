# Showcase Digest 02 — open-telemetry/opentelemetry-demo

**Repo:** https://github.com/open-telemetry/opentelemetry-demo  
**Default branch:** main  
**Window:** 2026-11-23 to 2026-12-07 (ending 2026-12-07)  
**Item count:** 6  
**Window widenings:** 0

## Header

The initial two-week window (2026-11-23 to 2026-12-07) held **111** merged commits/PRs on main, well above the 5-item minimum, so no window widening was needed. Per the work order I selected 6 with clear platform/shared-config impact and dropped the rest (see "Dropped items"). All 111 merged commits/PRs were reviewed from `git log` on main; each listed below carries a commit/PR link, an affected service/component, an owner, and a repo-sourced evidence link. No diff content is quoted. This digest evidences same-service/platform effects within the demo; downstream impact beyond the changed component is not claimed.

## Digest items (6 of 111 selected)

Each item states what changed, the affected service/component (named, with repo evidence), who owns it (source named), and an evidence link. Downstream effects are reported only where evidenced; this digest's items are same-service/platform effects.

### 1. [ci] Build only changed images in telemetry tests (#4439)

- **What changed:** CI telemetry test workflows now build only the images affected by a PR (detected via `internal/tools/changed_images.py`, which inspects Dockerfile inputs, compose build config, `pb/`, `src/shared/`, `telemetry-schema/` and `.env` build args) and pull the rest from GHCR `latest-*` tags rebuilt from main, instead of rebuilding every demo image (~15 min) on each approval. Pushes to main and manual runs still build everything. PR #4439, merged 2026-12-04 by Juliano Costa. Commit: https://github.com/open-telemetry/opentelemetry-demo/commit/2f1422df0fc348e9302fc3a196af4df9244e60e7  (PR: https://github.com/open-telemetry/opentelemetry-demo/pull/4439)
- **Affected service/component:** Telemetry tests for every service in the demo (platform-wide CI). Evidence: `.github/workflows/run-telemetry-tests.yml`, `.github/workflows/run-agentic-telemetry-tests.yml`, `.github/workflows/component-build-images.yml`, `internal/tools/changed_images.py`, `Makefile` (5 files changed).
- **Who owns it:** `@open-telemetry/demo-approvers` per `.github/CODEOWNERS` (`* @open-telemetry/demo-approvers`); PR author Juliano Costa.

### 2. [product-catalog] Switch OTLP exporters to HTTP (#4437)

- **What changed:** Switched the exporters in the shared `otel-config.yml` from `otlp_grpc` to `otlp_http` (logs/metrics/traces to `${OTEL_EXPORTER_OTLP_ENDPOINT}/v1/{logs,metrics,traces}`) and pointed product-catalog at the collector's OTLP/HTTP port. PR #4437, merged 2026-12-02 by Juliano Costa. Commit: https://github.com/open-telemetry/opentelemetry-demo/commit/2081c5d3eb389a26bdc89dd27c18fb4f0648014a  (PR: https://github.com/open-telemetry/opentelemetry-demo/pull/4437)
- **Affected service/component:** `product-catalog` service telemetry via the shared `otel-config.yml`. Evidence: `otel-config.yml:11-12,17-18,25-26` (`otlp_http` exporters); `compose.yaml:545` product-catalog `OTEL_EXPORTER_OTLP_ENDPOINT=http://${OTEL_COLLECTOR_HOST}:${OTEL_COLLECTOR_PORT_HTTP}` (`compose.yaml:550` `OTEL_SERVICE_NAME=product-catalog`).
- **Who owns it:** `@open-telemetry/demo-approvers` per `.github/CODEOWNERS`; PR author Juliano Costa.

### 3. [ad] Configure the Java agent with a declarative configuration file (#4438)

- **What changed:** The `ad` service Java agent now loads the shared `otel-config.yml` through `OTEL_CONFIG_FILE` instead of `OTEL_*` environment variables, and moves Log4j MDC attributes and SDK self-observability into `instrumentation/development.java`. PR #4438, merged 2026-12-03 by Juliano Costa. Commit: https://github.com/open-telemetry/opentelemetry-demo/commit/7b55b7211ca95d4b1145f133e388085f5545557b  (PR: https://github.com/open-telemetry/opentelemetry-demo/pull/4438)
- **Affected service/component:** `ad` service telemetry (Java agent config via the shared `otel-config.yml`). Evidence: `compose.yaml:60` (`OTEL_CONFIG_FILE=/otel-config.yml` in the `ad` block), `compose.yaml:75` (volume mount `./otel-config.yml:/otel-config.yml`), `otel-config.yml` (file_format 1.2, `instrumentation/development.java`).
- **Who owns it:** `@open-telemetry/demo-approvers` per `.github/CODEOWNERS`; PR author Juliano Costa.

### 4. [frontend] Switch OTLP exporters from GRPC to HTTP (#4441)

- **What changed:** frontend switched its OTLP trace/metric/log exporters from `-otlp-grpc` to `-otlp-proto` (OTLP/HTTP) and pointed the exporter at the collector's HTTP port in compose.yaml. PR #4441, merged 2026-12-03 by Srinjoy Mukherjee. Commit: https://github.com/open-telemetry/opentelemetry-demo/commit/f03539f32c5508508854be5aef402ea2ecb9fcb6  (PR: https://github.com/open-telemetry/opentelemetry-demo/pull/4441)
- **Affected service/component:** `frontend` service telemetry. Evidence: `compose.yaml:284` frontend `OTEL_EXPORTER_OTLP_ENDPOINT=http://${OTEL_COLLECTOR_HOST}:${OTEL_COLLECTOR_PORT_HTTP}` (`compose.yaml:287` `OTEL_SERVICE_NAME=frontend`); `src/frontend/utils/telemetry/Instrumentation.js:6-8` (imports `OTLPTraceExporter`/`OTLPMetricExporter`/`OTLPLogExporter` from `@opentelemetry/exporter-*-otlp-proto`).
- **Who owns it:** `@open-telemetry/demo-approvers` per `.github/CODEOWNERS`; PR author Srinjoy Mukherjee.

### 5. [load-generator] Switch OTLP exporter to HTTP (#4431)

- **What changed:** load-generator switched its OTLP trace/metric/log exporters to the HTTP (`opentelemetry.exporter.otlp.proto.http`) exporters. PR #4431, merged 2026-12-01 by Srinjoy Mukherjee. Commit: https://github.com/open-telemetry/opentelemetry-demo/commit/eae3e8691a3349dee133b8754ec9a47868769e98  (PR: https://github.com/open-telemetry/opentelemetry-demo/pull/4431)
- **Affected service/component:** `load-generator` service telemetry. Evidence: `compose.yaml:451` load-generator `OTEL_EXPORTER_OTLP_ENDPOINT=http://${OTEL_COLLECTOR_HOST}:${OTEL_COLLECTOR_PORT_HTTP}` (`compose.yaml:455` `OTEL_SERVICE_NAME=load-generator`); `src/load-generator/locustfile.py:22-23,30` (imports `OTLPMetricExporter`/`OTLPSpanExporter`/`OTLPLogExporter` from `opentelemetry.exporter.otlp.proto.http`).
- **Who owns it:** `@open-telemetry/demo-approvers` per `.github/CODEOWNERS`; PR author Srinjoy Mukherjee.

### 6. feat(frontend)! instrument the browser with the OpenTelemetry browser SDK (#4329)

- **What changed:** frontend replaced the hand-rolled browser tracer with `@opentelemetry/browser-sdk` and `@opentelemetry/browser-instrumentation` (fetch, XHR, document load, web vitals, click, error, console, navigation timing spans; logs signal exported via OTLP). PR #4329, merged 2026-11-26 by Maxime Quentin. Commit: https://github.com/open-telemetry/opentelemetry-demo/commit/d22825002e48923e451edcc37a965a7db9b50f32  (PR: https://github.com/open-telemetry/opentelemetry-demo/pull/4329)
- **Affected service/component:** `frontend` browser telemetry. Evidence: `src/frontend/package.json:22-23` (`@opentelemetry/browser-sdk: 0.9.1`, `@opentelemetry/browser-instrumentation: 0.12.1`); PR also changed `src/frontend/pages/_document.tsx`, `src/frontend/utils/telemetry/Instrumentation.js`, `src/otel-collector/otelcol-config.yml`.
- **Who owns it:** `@open-telemetry/demo-approvers` per `.github/CODEOWNERS`; PR author Maxime Quentin.

## Dropped items (105 of 111)

Dropped because they are single-service dependency bumps, narrow single-service changes, or duplicate the OTLP/HTTP theme already covered above, so they do not show the clearest platform/shared-config impact:
- ~80 `chore(deps): update src-*` / `fix(deps):` / `chore(deps):` PRs (e.g. #4421–#4430, #4407–#4418) — single-service dependency or docker digest bumps.
- #4401 cart / #4402 payment OTLP/HTTP compose changes — same single-service OTLP/HTTP theme as #4441/#4431/#4437, narrower scope.
- #4440/#4399/#4338/#4336 single-service telemetry/feature changes (product-catalog, currency, checkout) — no shared-file/platform impact.
- #4458 ad JVM memory, #4460 opensearch memory, #4343/#4406 accounting, #4400/#4398 README Tsuga — single-service or doc scope.
- #4325/#4392/#4403/#4452 narrow chore scoped to one service or CI config.

## Per-item derivation log

| Item | Derived from deterministic data | Needed human judgment |
|---|---|---|
| 1. #4439 CI build only changed images | Merge date, author, SHA, PR from `git log` on main; 5 changed files (`.github/workflows/run-telemetry-tests.yml`, `run-agentic-telemetry-tests.yml`, `component-build-images.yml`, `internal/tools/changed_images.py`, `Makefile`) from `git show --stat`. | Judging that "build only changed images" is platform-wide CI affecting telemetry tests for every service, not one service. |
| 2. #4437 product-catalog OTLP HTTP | Merge date, author, SHA, PR from `git log`; `otel-config.yml` `otlp_http` exporters at lines 11-12, 17-18, 25-26; `compose.yaml:545` product-catalog HTTP endpoint (`compose.yaml:550` `OTEL_SERVICE_NAME=product-catalog`). | Judging that the shared `otel-config.yml` makes this cross-service-relevant (collector config used across services). |
| 3. #4438 ad Java agent declarative config | Merge date, author, SHA, PR from `git log`; `compose.yaml:60` `OTEL_CONFIG_FILE=/otel-config.yml` and `:75` volume mount in the `ad` block; `otel-config.yml`. | Judging that loading the shared `otel-config.yml` ties the `ad` Java agent to shared repo config. |
| 4. #4441 frontend OTLP HTTP | Merge date, author, SHA, PR from `git log`; `compose.yaml:284` frontend HTTP endpoint (`compose.yaml:287` `OTEL_SERVICE_NAME=frontend`); `src/frontend/utils/telemetry/Instrumentation.js:6-8` `exporter-*-otlp-proto` imports. | Judging that `-otlp-grpc` → `-otlp-proto` plus the HTTP compose endpoint equals an OTLP/HTTP switch for the frontend service. |
| 5. #4431 load-generator OTLP HTTP | Merge date, author, SHA, PR from `git log`; `compose.yaml:451` load-generator HTTP endpoint (`compose.yaml:455` `OTEL_SERVICE_NAME=load-generator`); `src/load-generator/locustfile.py:22-23,30` `otlp.proto.http` imports. | Judging that `opentelemetry.exporter.otlp.proto.http` imports constitute an OTLP/HTTP switch for load-generator. |
| 6. #4329 frontend browser SDK | Merge date, author, SHA, PR from `git log`; `src/frontend/package.json:22-23` `@opentelemetry/browser-sdk`/`@opentelemetry/browser-instrumentation`; PR file list from `git show --stat`. | Judging that replacing the hand-rolled browser tracer with `@opentelemetry/browser-sdk` is frontend browser telemetry (client-side, distinct from the Node SDK in Instrumentation.js). |
| Ownership (all items) | `.github/CODEOWNERS` default owner `* @open-telemetry/demo-approvers`; PR authors from `git log`. | None — CODEOWNERS is deterministic; PR author is recorded metadata. |

## Verdict

DIGEST_ITEMS: 6  
ITEMS_WITH_EVIDENCE: 6  
ITEMS_WITHOUT_EVIDENCE_OMITTED: 0  
WINDOW_WIDENINGS: 0  
READY_TO_PUBLISH: YES  
READY_REASON: The digest holds 6 items, each with a commit/PR link, an affected service, an owner, and a repo-sourced evidence link, with no impact claims made without evidence.

Note: the repo was mid-migration from gRPC to HTTP, which is why several items share that theme.
