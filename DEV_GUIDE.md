# Dev Guide

Internal notes for contributors. This content is intentionally kept out of
README.md, which is published to package registries.

## Architecture

### Event flow

| Mocha / process event                                                       | Handler                             | ReportPortal effect                                                                    |
| --------------------------------------------------------------------------- | ----------------------------------- | -------------------------------------------------------------------------------------- |
| constructor                                                                 | `ReportportalAgent`                 | create `RPClient`; subscribe runner events; `registerRPListeners` for `rp:*` events    |
| `EVENT_RUN_BEGIN`                                                           | `onLaunchStart`                     | `startLaunch` with parsed attributes + system attribute                                |
| `EVENT_SUITE_BEGIN`                                                         | `onSuiteStart`                      | `startTestItem(SUITE)` under the parent suite; root suite is skipped                   |
| `EVENT_HOOK_BEGIN`                                                          | `onHookStart`                       | `startTestItem(BEFORE_* / AFTER_*)` only with `reportHooks`                            |
| `EVENT_TEST_BEGIN`                                                          | `onTestStart`                       | finish the previous retry as FAILED; `startTestItem(STEP, retry)`                      |
| `EVENT_TEST_FAIL`                                                           | `onTestFail`                        | ERROR log; for a hook: finish the hook FAILED, log + skip `ctx.currentTest`            |
| `EVENT_TEST_PENDING`                                                        | `onTestPending`                     | start the test if needed, finish SKIPPED                                               |
| `EVENT_TEST_END`                                                            | `onTestFinish` → `finishTest`       | `finishTestItem` with status, stored attributes / description / testCaseId, last error |
| `EVENT_HOOK_END`                                                            | `onHookFinish`                      | `finishTestItem(PASSED)` only with `reportHooks`                                       |
| `EVENT_SUITE_END`                                                           | `onSuiteFinish`                     | `finishTestItem(suite)` with stored suite data                                         |
| `EVENT_RUN_END`                                                             | `onLaunchFinish`                    | `finishLaunch` with `launchStatus` if set                                              |
| `rp:addLog` / `rp:addLaunchLog`                                             | `sendTestItemLog` / `sendLaunchLog` | `sendLog` to the current test (or suite) / the launch                                  |
| `rp:addAttributes`, `rp:setDescription`, `rp:setTestCaseId`, `rp:setStatus` | `onAddAttributes`, …                | stored in `testsInfo` for the current item, applied at finish                          |
| `rp:setLaunchStatus`                                                        | `setLaunchStatus`                   | stored, applied in `onLaunchFinish`                                                    |

### Item tree

```text
Launch  "launch name"                       startLaunch
└─ Suite "describe A"                       SUITE; root suite not reported
   ├─ "before all" hook of B                BEFORE_SUITE; placed under B's parent (reportHooks only)
   └─ Suite "describe B"                    SUITE
      ├─ "before each" hook                 BEFORE_METHOD (reportHooks only)
      ├─ Step "does a thing"                STEP; retry: true from test._retries
      └─ "after each" hook                  AFTER_METHOD (reportHooks only)
```

### Patterns in the code

- **Fire and forget.** Client calls are not awaited; each one gets `promiseErrorHandler(promise, message)`. The client itself orders requests by `tempId`.
- **Process-event side channel.** `lib/publicReportingAPI.js` wraps the client's `PublicReportingAPI`, which `process.emit`s `rp:*` events; `registerRPListeners` routes them to the reporter.
- **Store, apply at finish.** API data goes into `testsInfo` keyed by `tempId` and is merged into the `finishTestItem` payload.
- **Current item.** `getCurrentTestItemId` picks the active test, else the current suite from `suitesStackTempId`.
- **Hook timing.** `getHookStartTime` / `getBeforeHookStartTime` (`lib/utils.js`) shift hook start times so RP shows them before their test or suite.
- **Files.** `lib/mochaReporter.js` (the whole reporter + `promiseErrorHandler`), `lib/publicReportingAPI.js`, `lib/utils.js` (`getCodeRef`, `getAgentInfo`, `parseAttributes`), `lib/constants/` (`itemTypes.js`, `logLevels.js`, `testStatuses.js`).

### Where to look

| Symptom                                          | Look here first                                                      |
| ------------------------------------------------ | -------------------------------------------------------------------- |
| Hooks not reported                               | `reportHooks` option, `onHookStart` / `onHookFinish`                 |
| `setDescription` / `setStatus` ignored           | the `rp:*` handler, then the merge in `finishTest` (`testsInfo`)     |
| Last error not appended to the description       | `finishTest` description build, `extendTestDescriptionWithLastError` |
| Item under the wrong suite                       | `suitesInfo`, `getSuiteTempId`, `suitesStackTempId`                  |
| Retries reported as separate passed/failed items | `onTestStart` retry branch, `finishTest` `retry` flag                |

## Code knowledge graph

This repo carries a local **code knowledge graph** ([colbymchenry/codegraph](https://github.com/colbymchenry/codegraph))
that the ReportPortal AI agents (and your own tooling) use to resolve symbols and
references without scanning raw files.

```bash
npm run codegraph             # build it the first time, fast incremental sync after
npm run codegraph -- --force  # rebuild from scratch
```

The graph lives in `.codegraph/codegraph.db` — it is **gitignored and local to your
machine** (only `.codegraph/.gitignore` is committed). It is a pure derivative of the
source, so regenerate it any time. The engine is fetched on demand via `npx`, so there
is no added project dependency.
