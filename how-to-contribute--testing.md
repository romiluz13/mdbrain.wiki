# Testing

Active contributors: Rom Iluz

MDBrain uses Vitest for package and application tests, Playwright for browser behavior, axe for accessibility checks within the browser suite, and explicit scripts for live dependency evidence. Run the narrowest useful test first, then the gates required by the affected surface.

## Frameworks

| Framework | Scope | Configuration |
| --- | --- | --- |
| Vitest | Unit and integration tests across all packages and apps | Colocated `*.test.ts` and `*.test.tsx` files; `apps/web/vitest.config.ts` adds the React plugin |
| Playwright | Browser end-to-end tests for `apps/web` | `apps/web/playwright.config.ts` targets `apps/web/e2e/*.e2e.ts` |
| axe (via `@axe-core/playwright`) | Accessibility checks embedded in the Playwright suite | Runs WCAG 2 A/AA and WCAG 2.1 A/AA audits inside `apps/web/e2e/showcase.e2e.ts` |

Vitest is the primary test runner. The root `bun run test` script in `package.json` runs `turbo run test` (which builds upstream dependencies first, per `turbo.json`) and then runs `bunx vitest run scripts/*.test.ts` for repository-level script tests.

## Run tests

### Single file

Tests are colocated with source as `*.test.ts` or `*.test.tsx`. Run one file from the repository root while iterating:

```bash
bunx vitest run packages/memory-bridge/src/memongo-http-client.test.ts
bunx vitest run packages/wiki-engine/src/wiki-search.test.ts
bunx vitest run apps/web/app/landing-page.test.tsx
```

### Per package

Run a workspace's test script when the change spans several files:

```bash
bun run --cwd apps/api test
bun run --cwd apps/mcp test
bun run --cwd apps/web test
bun run --cwd packages/wiki-engine test
```

### Full suite

Run the repository suite before opening a pull request:

```bash
bun run test
```

The root command runs each workspace `test` task through Turborepo, after building its dependencies, and then runs `scripts/*.test.ts`. Workspaces without a `test` script do not add a test task.

## Test patterns

### API tests construct the Hono app directly

`apps/api/src/app.test.ts` constructs the real Hono application with `createApp()` from `apps/api/src/app.ts`. It uses `vi.hoisted()` to define mock functions for `@mdbrain/memory-bridge` and `apps/api/src/wiki-store-runtime.ts`, then `vi.mock()` to wire them in. This pattern lets the test exercise the full middleware chain (CORS, content-type validation, rate limiting, authorization, scope derivation) and the route handlers without a live Memongo service or MongoDB instance. Contract-shaped fixtures come from `apps/api/src/__fixtures__/contract-fixtures.ts`.

### Wiki tests use in-memory collection fakes

`packages/wiki-engine/src/wiki-bridge.test.ts` creates a fake MongoDB `Collection` with `vi.fn()` implementations of `insertOne`, `findOne`, `find`, `countDocuments`, `findOneAndUpdate`, `updateOne`, `deleteOne`, and `aggregate`. The fake `find` chain returns the nested `sort` → `skip` → `limit` → `toArray` call chain. This lets the test verify bridge-to-collection behavior (create with embed hook, get, list, update with revision bump, delete with soft vs hard, duplicate-slug mapping) without a live database.

### Memory bridge tests fake fetch

`packages/memory-bridge/src/memongo-http-client.test.ts` supplies a fake `fetch` implementation through the `fetchImpl` option on `MemongoHttpClientOptions`. Each test uses `vi.fn<typeof fetch>().mockResolvedValueOnce(...)` to stage the OpenAPI contract response first, then the scoped request response. This verifies that the client locks the contract before sending a tenant request, checks the expected version and digest, applies authentication headers, handles retries, and validates response shapes.

### Web tests server-render pages

`apps/web/app/landing-page.test.tsx` uses `renderToStaticMarkup` from `react-dom/server` to render the `Home` page component without JavaScript. It then strips HTML tags and asserts that key product messages appear in the text. This verifies the server-rendered content that visitors without JavaScript see. `apps/web/vitest.config.ts` adds the `@vitejs/plugin-react` plugin for JSX support.

## Browser and accessibility tests

Run the Playwright suite for changes to web layout, navigation, responsive behavior, keyboard interaction, or browser-side behavior:

```bash
bun run --cwd apps/web test:e2e
```

`apps/web/playwright.config.ts` starts the Next.js development server on `http://127.0.0.1:3040` as a `webServer` unless a reusable server is already running (reuse is disabled in CI). It runs `apps/web/e2e/*.e2e.ts` against two projects: `desktop-chromium` (Desktop Chrome) and `mobile-chromium` (Pixel 7). In CI mode, `forbidOnly` is set, Playwright retries a failed test up to two times, and a trace is recorded on the first retry.

`apps/web/e2e/showcase.e2e.ts` also runs `@axe-core/playwright` checks for WCAG 2 A/AA and WCAG 2.1 A/AA tags and fails on serious or critical violations. It checks keyboard interaction, horizontal overflow, console errors on key routes, and the product flows on `/`, `/compare`, and `/demo`.

The root `bun run test` command and `.github/workflows/ci.yml` run the web Vitest script, not `test:e2e`. Run Playwright explicitly when browser or accessibility behavior changes.

## Coverage

Vitest is configured with V8 coverage. Workspaces that enable coverage report it alongside their test output. Coverage is not a hard gate in CI, but the CI workflow in `.github/workflows/ci.yml` runs the full test suite on every pull request and push to `main`, so untested behavior that breaks a path will surface as a failing test.

## Eval scripts

Repository-level evaluation scripts live under `scripts/` and have their own test files run by the root `bun run test` command. The core evaluation logic is tested in `scripts/memory-eval-core.test.ts`, which imports from `scripts/memory-eval-core.ts` and verifies:

- `evaluateSearchDetailedCase` scores a search case from content, evidence, and trust fields. A case with matching content, direct evidence, and high confidence scores 1.0.
- A case that expects no results but receives results with indirect evidence is scored as a failed abstention or scope-leak case.
- `compareEvalRuns` compares a baseline and candidate run using release-gate metrics: `releaseReady`, `scoreDelta`, `scopeLeakDelta`, `staleFailureDelta`, and `exactEvidenceDelta`.

Run the real evaluation lanes against live dependencies:

```bash
bun run memory-eval
bun run compare-memory-eval
bun run agent-smoke
bun run proof-pack
```

These checks cover the integrated readiness, retrieval, write, delivery, and agent paths described by `docs/platform/PRODUCTION-READY.md` and `docs/platform/validation-pack.md`. Do not promote a release if readiness, contract compatibility, transaction support, scope isolation, idempotency replay, delivery reconciliation, or redaction checks fail.

## Static repository gates

The complete local gate matches CI:

```bash
bun run lint
bun run check-types
bun run build
bun run test
bun run check-publishability
```

`bun run check-publishability` validates the public package cohort and catches private workspace-only dependencies or invalid package contents before release work.

## Match gates to the change

| Change | Minimum focused evidence before the full local gate |
| --- | --- |
| API route or authorization | Relevant tests in `apps/api/src/`; update contract fixtures when the public shape changes. |
| Memongo transport or operation policy | Tests in `packages/memory-bridge/src/`, including contract, retry, and ambiguous-write behavior. |
| Wiki persistence or governance | Relevant tests in `packages/wiki-engine/src/`; use live MongoDB evidence for transaction or search claims. |
| Client or agent adapter | Tests in `packages/client/src/`, `apps/mcp/src/server.test.ts`, or `packages/tools/src/` as applicable. |
| Web rendering only | Relevant Vitest tests under `apps/web/app/`. |
| Web interaction or accessibility | Vitest plus `bun run --cwd apps/web test:e2e`. |
| Release or production readiness | Full local gate plus `/ready`, `proof-pack`, `memory-eval`, and `agent-smoke` against real dependencies. |

See [Debugging](how-to-contribute--debugging) when a live gate fails and [Patterns and conventions](how-to-contribute--patterns-and-conventions) for the invariants each suite protects. For environment setup, see [Getting started](overview--getting-started) and [Configuration](reference--configuration).
