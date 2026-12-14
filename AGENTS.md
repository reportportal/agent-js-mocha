# AGENTS.md

`@reportportal/agent-js-mocha`: a **Mocha reporter** (`Mocha.reporters.Base` subclass) that reports runs to ReportPortal via `@reportportal/client-javascript`. Plain CommonJS JS (no build); Node >= 14; Mocha 10; Jest for its own tests.

See `DEV_GUIDE.md` for event flow, item tree, and code patterns.

## Commands

| Task       | Command                                                                                |
| ---------- | -------------------------------------------------------------------------------------- |
| Install    | `npm install`                                                                          |
| Lint       | `npm run lint` (ESLint + Prettier over the repo); fix with `npm run format`            |
| Test       | `npm test`; one file `npx jest test/hooksReporting.test.js`; one test `-t "<name>"`    |
| Coverage   | `npm run test:coverage` (global 80% threshold: branches, functions, lines, statements) |
| Code graph | `npm run codegraph` (sync), `-- --force` (rebuild)                                     |

CI (`.github/workflows/CI-pipeline.yml`, Node 24): `npm install` → lint → test:coverage.

## Rules & gotchas

**Event handlers**

- Subscribe to runner events in the constructor (`runner.on(EVENT_*, …)`) and to `rp:*` process events in `registerRPListeners`.
- Never `await` a client call in a handler: the client orders requests by `tempId`. Attach `promiseErrorHandler(promise, '<message>')` to every call.
- Never throw from a handler; log the error instead.
- Pair every `startTestItem` with a `finishTestItem` under the right parent `tempId`.

**State & lifecycle**

- Keep state in constructor fields: `suitesInfo` (Mocha suite → `{ tempId, startTime }`), `suitesStackTempId`, `hookIds`, `activeTests` (Mocha test → info, so parallel mode works), `testsInfo` (`tempId` → description / attributes / testCaseId / status set through the API).
- The root suite is stored as `undefined` and never reported; top-level `describe`s start under the launch.
- `PublicReportingAPI` data is stored per `tempId` in `testsInfo` and applied only on `finishTestItem` (`finishTest`, `onSuiteFinish`); an explicit `setStatus` beats the automatic status.
- Hooks are reported only with `reportHooks: true`. A failing hook logs the error on `ctx.currentTest` (if any) and finishes it as SKIPPED, whether or not hooks are reported.
- Retries: `onTestStart` finishes the previous attempt as FAILED when `test._retries > 0`, and the new item gets `retry: true`.

**Known traps**

- `extendTestDescriptionWithLastError` and `skippedIssue` arrive as strings from the CLI; the constructor normalizes them with `String(...).toLowerCase()`.
- `lib/publicReportingAPI.js` and `lib/mochaReporter.js` import the client through its legacy `lib/…` subpaths (`@reportportal/client-javascript/lib/publicReportingAPI`, `/lib/constants/events`). When touching them, switch to the short aliases (`/publicReportingAPI`, `/constants`); see `client-javascript` `DEV_GUIDE.md` → Subpath facades.
- HTTP, retries, auth, proxy and config validation belong to `@reportportal/client-javascript`, not here.

## Public contract

Users depend on these. Ask before changing any, and update `README.md` in the same change.

- `index.js` does `module.exports = require('./lib/mochaReporter')`; users pass `reporter: '@reportportal/agent-js-mocha'` and options in `reporterOptions`.
- Options come only from `reporterOptions` (no `RP_*` env vars here), including `reportHooks`, `skippedIssue`, `extendTestDescriptionWithLastError`, `attributes`.
- Public API: `require('@reportportal/agent-js-mocha/lib/publicReportingAPI')`: `log` / `launchLog` and level shortcuts, `addAttributes`, `setDescription`, `setTestCaseId`, `setStatus*`, `setLaunchStatus*`.
- `package.json`: `main: index.js`, `files: ["/lib"]`, `engines.node >=14.x`, scripts.

## Tests

- Jest; specs match `test/*.test.js`, one file per concern (`hooksReporting`, `logReporting`, …). Every `lib/` change comes with a test.
- Reuse `test/mocks.js` (`RPClient`, `getDefaultConfig`, `mockedDate`) instead of new mocks.
- Never hit a real ReportPortal.

## Code graph

When `codegraph` MCP tools are available (`.codegraph/`, gitignored), prefer `codegraph_explore` before reading or editing symbols and check dependents. If results don't match disk, resync with `npm run codegraph` (`-- --force` to rebuild).

## Boundaries

**Always**

- Run `npm run lint` and `npm test` before calling a change done.
- Update `README.md` when a user-facing option or default changes.

**Ask first**

- Any [public contract](#public-contract) change.
- Adding, removing, or upgrading a dependency (runtime deps must pass `npm audit`).
- Editing `CHANGELOG.md` ([keepachangelog](https://keepachangelog.com/en/1.1.0/); version and date headings are added at release time) or `VERSION` / `version_fragment`.

**Never**

- Read, print, or commit `.env*` files (ReportPortal credentials).
- Commit `coverage/`, `*.tgz`, or `.codegraph/` data.
- Put contributor notes in `README.md` (published to npm; use `DEV_GUIDE.md`), or run `npm publish`.
- Branch from or target `master`: `develop` is the working branch, `master` the release branch.
