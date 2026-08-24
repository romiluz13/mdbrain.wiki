# Development workflow

Active contributors: Rom Iluz

Use a short branch-to-merge loop: claim one issue, branch from `main`, make the smallest coherent change, run progressively broader checks, and open a focused pull request. The local quality gate mirrors CI, so a clean local run is the fastest path to a reviewable PR.

## Prepare the branch

External contributors should fork the repository and clone their fork. All contributors should then:

1. Read the full issue, its comments, labels, and blocking relationships.
2. Assign the issue to yourself.
3. Start from an up-to-date `main`.
4. Create a descriptive branch:

```bash
git checkout -b my-fix
```

5. Install dependencies:

```bash
bun install
```

MDBrain requires Node.js 20.19 or later and declares Bun 1.2.5 in `package.json`.

## Make the change

Keep one logical change per branch and pull request. Locate the owner before editing:

- HTTP orchestration belongs in the [API application](apps--api), primarily under `apps/api/src/`.
- Memongo transport belongs in [`@mdbrain/memory-bridge`](packages--memory-bridge), under `packages/memory-bridge/src/`.
- Wiki storage, retrieval, and governance belong in [`@mdbrain/wiki-engine`](packages--wiki-engine), under `packages/wiki-engine/src/`.
- Public HTTP calls belong in [`@mdbrain/client`](packages--client).
- MCP and model-facing adapters belong in [the MCP application](apps--mcp) and [`@mdbrain/tools`](packages--tools).
- Browser behavior belongs in [the web application](apps--web), under `apps/web/`.

Preserve the rules in [Patterns and conventions](how-to-contribute--patterns-and-conventions). In particular, do not bypass `packages/memory-bridge` to access Memongo-owned data, and do not move wiki storage outside `packages/wiki-engine`.

Update every affected public surface together. An HTTP contract change commonly requires aligned edits to `apps/api/src/routes/v1.ts`, `apps/api/src/openapi-spec.ts`, and `packages/client/src/client.ts`. If agents can call the behavior, also inspect `apps/mcp/src/server.ts` and `packages/tools/src/index.ts`.

## Run the local quality gate

Start with the narrowest test that exercises the change. For example:

```bash
bunx vitest run packages/wiki-engine/src/wiki-search.test.ts
bun run --cwd apps/api test
```

Then run the complete local workflow from the repository root, in the order defined by `CONTRIBUTING.md`:

```bash
bun install
bun run lint
bun run check-types
bun run build
bun run test
bun run check-publishability
```

Each command delegates to Turborepo through the root scripts in `package.json`:

| Command | What it does |
| --- | --- |
| `bun run lint` | Runs `biome check . --diagnostic-level=error` across the repository. |
| `bun run check-types` | Runs `turbo run check-types`, which type-checks each workspace after its upstream builds. |
| `bun run build` | Runs `turbo run build`, compiling workspaces in dependency order (`^build`). |
| `bun run test` | Runs `turbo run test` (after upstream builds), then runs `scripts/*.test.ts` with Vitest. |
| `bun run check-publishability` | Runs `scripts/check-publishability.ts` to validate the publishable package cohort. |

See [Testing](how-to-contribute--testing) for browser, accessibility, and live-dependency gates. A web interaction change should run `bun run --cwd apps/web test:e2e`; a release or production-readiness change should run the integrated proof commands with real dependencies.

## Commit the work

Use a short, action-oriented commit message with an area prefix when useful:

```text
wiki: fix claim dedup
```

Do not combine unrelated cleanup with the issue. Review the diff and working tree before committing so generated output, local configuration, credentials, and unrelated files do not enter the commit.

## Open the pull request

Push the branch and open a pull request against `romiluz13/mdbrain:main`. Fill in the repository pull request template when one is presented, and include:

- The issue and user-visible outcome.
- The implementation boundary that changed.
- The exact checks you ran.
- Any live gate that was not run and why.
- Compatibility, migration, deployment, or release implications.

The GitHub Actions workflow in `.github/workflows/ci.yml` installs with `bun install --frozen-lockfile`, then runs type checking, linting, building, publishability checks, and tests. Keep the pull request current until those checks pass.

## Respond to review and merge

A maintainer reviews the pull request. Address feedback with new commits rather than force-pushing rewritten branch history. Re-run the narrow check after each revision, then re-run every affected broader gate.

Merge only when:

- The issue's acceptance criteria are satisfied.
- Required tests and CI are green.
- Public contracts and documentation agree with the implementation.
- Review threads and requested changes are resolved.
- The pull request contains one coherent change and no secret or unrelated file.

Do not treat a successful merge as permission to publish packages or deploy the web application. Publishing is a separate tagged or manually dispatched workflow in `.github/workflows/publish.yml`, and deployment uses the explicit commands documented in [Tooling](how-to-contribute--tooling).

## Release rules

`CONTRIBUTING.md` defines the release constraints that apply before and during publication:

- Do not claim production readiness unless every release-blocking lane is green. The lanes are defined in `docs/platform/PRODUCTION-READY.md` and `docs/platform/validation-pack.md`.
- Do not publish from a dirty working tree.
- Do not add public package dependencies on private workspace-only packages. `scripts/check-publishability.ts` catches this.
- Prefer deleting dead surfaces over carrying them as implied product commitments.

The publish workflow in `.github/workflows/publish.yml` runs on `v*` tags or manual dispatch. It builds, tests, checks publishability, resolves the package cohort through `scripts/publish-package-cohort.ts`, and publishes each package to npm with provenance. Packages already published at the same version are skipped. See [Tooling](how-to-contribute--tooling) and [Deployment](deployment) for the full pipeline.

## Documentation rules

`CONTRIBUTING.md` defines where different kinds of documentation belong:

- Keep the public product story in `README.md`, `apps/docs`, and `docs/platform`.
- Put migration and historical material under `docs/migration`.
- Put research or brainstorm material under `docs/research`, `docs/experiments`, or `docs/plans`.
- Do not teach deprecated aliases as the primary API shape.

When a change alters public behavior, update the matching documentation in the same pull request. An API contract change should update `apps/api/src/openapi-spec.ts`; a configuration change should update `.env.example` and [Configuration](reference--configuration).

## Definition of done

A contribution is ready for merge when:

- The change implements one coherent issue without adding unrelated product scope.
- Tests cover the changed behavior and its important boundary or failure case.
- `bun run lint`, `bun run check-types`, `bun run build`, `bun run test`, and `bun run check-publishability` pass.
- Relevant browser, accessibility, or live-dependency gates pass when the change affects those surfaces.
- Public behavior is reflected in the appropriate docs, `apps/api/src/openapi-spec.ts`, client, MCP, or tool surface.
- The pull request explains the change and its verification, contains no secrets, and has resolved review feedback.

Production-readiness claims require more than unit tests. Readiness, Memongo contract compatibility, MongoDB transaction support, scope isolation, idempotency replay, delivery reconciliation, and redaction checks must all remain green. See [Getting started](overview--getting-started) for the initial setup and [Security](security) for the trust boundaries behind these checks.
