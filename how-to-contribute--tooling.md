# Tooling

Active contributors: Rom Iluz

MDBrain is a Bun-managed TypeScript monorepo. Turborepo schedules workspace tasks, Biome checks formatting and lint rules, Vitest runs code tests, and package-specific TypeScript configurations enforce the shared strict baseline. Repository scripts handle publishability validation, contract capture, evaluation, and package publication.

## Runtime and package manager

`package.json` requires Node.js 20.19 or later and declares Bun 1.2.5 as the package manager. Install dependencies from the repository root:

```bash
bun install
```

CI and release workflows use the lockfile-preserving form:

```bash
bun install --frozen-lockfile
```

Run a workspace script without changing directories:

```bash
bun run --cwd apps/web test
bun run --cwd packages/wiki-engine check-types
```

## Build system

The root scripts in `package.json` delegate `build`, `dev`, `test`, and `check-types` to Turborepo. `turbo.json` defines the task graph and dependency ordering:

| Task | Depends on | Outputs | Notes |
| --- | --- | --- | --- |
| `build` | `^build` (upstream builds first) | `.next/**` (excluding `.next/cache/**`), `dist/**`, `.turbo/docs-integrity.txt` | Cached; inputs include `.env*` |
| `test` | `^build` | none | Runs after upstream builds; not cached |
| `lint` | `^lint` | none | Runs after upstream lint |
| `check-types` | `^build`, `^check-types` | none | Runs after upstream builds and type checks |
| `dev` | none | none | Persistent, uncached |

The `^` prefix in `dependsOn` means a task waits for the same task in upstream workspace dependencies. For example, `build` in `apps/api` waits for `build` in `@mdbrain/lib`, `@mdbrain/memory-bridge`, and `@mdbrain/wiki-engine` before running. This ordering means a downstream workspace always compiles against freshly built upstream output.

Use the root commands for cross-workspace validation:

```bash
bun run dev
bun run build
bun run check-types
bun run test
```

The root test script also runs `scripts/*.test.ts` after Turborepo finishes.

## Biome formatting and linting

`biome.json` is the formatting and linting source of truth:

| Setting | Value |
| --- | --- |
| Indent style | Tab |
| Indent width | 2 |
| Quote style | Double quotes (JavaScript and TypeScript) |
| Semicolons | As needed |
| Lint rules | `recommended` |
| `noUnusedVariables` | warn |
| `noUnusedImports` | warn |
| `noNonNullAssertion` | warn |
| `useAsConstAssertion` | error |
| `useSelfClosingElements` | error |
| Import organization | Off |
| VCS integration | Git, uses `.gitignore` |

Check the repository without modifying files:

```bash
bun run lint        # biome check . --diagnostic-level=error
bun run format      # biome format .
```

Apply fixes deliberately:

```bash
bun run lint:fix    # biome check . --diagnostic-level=error --write
bun run format:fix  # biome format --write .
```

Biome excludes generated and dependency directories such as `node_modules`, `.next`, `.output`, `.turbo`, `dist`, `build`, coverage output, `docker`, and `archive`. Do not hand-format generated artifacts to make a check pass.

## TypeScript configuration

`tsconfig.base.json` establishes the shared strict baseline:

| Option | Value |
| --- | --- |
| `target` | ES2023 |
| `module` | NodeNext |
| `moduleResolution` | NodeNext |
| `strict` | true |
| `noEmit` | true |
| `isolatedModules` | true |
| `declaration` | true |
| `resolveJsonModule` | true |
| `esModuleInterop` | true |
| `skipLibCheck` | true |
| `forceConsistentCasingInFileNames` | true |

The root `tsconfig.json` extends `tsconfig.base.json`, adds `noEmit: true`, and includes `packages/*/src/**/*`, `apps/*/src/**/*`, and `scripts/**/*`. It excludes `node_modules`, `dist`, and `archive`.

Each buildable workspace owns its output configuration. Most packages compile with `tsc`; `apps/api` and `apps/mcp` emit from `src/` to `dist/`. The web type check runs `next typegen` before `tsc`, and `packages/client` also checks `packages/client/tsconfig.type-tests.json`.

Use explicit `.js` extensions in TypeScript imports where the existing NodeNext source does so. Avoid `any`, preserve strict types, and keep files near 500 lines when a meaningful split exists. See [Patterns and conventions](how-to-contribute--patterns-and-conventions) for repository-specific boundary and error-handling rules.

## CI pipeline

`.github/workflows/ci.yml` runs on every pull request and push to `main`. The `quality` job installs with the frozen Bun lockfile and runs five steps in order:

1. **Typecheck** — `bun run check-types`
2. **Lint** — `bun run lint`
3. **Build** — `bun run build`
4. **Check publishability** — `bun run check-publishability`
5. **Test** — `bun run test`

A PR that breaks any step will not pass CI. The local quality gate in [Development workflow](how-to-contribute--development-workflow) mirrors this sequence.

## Publish workflow

`.github/workflows/publish.yml` runs on `v*` tags or manual dispatch. The `publish` job:

1. Installs with `bun install --frozen-lockfile`.
2. Builds, tests, and checks publishability.
3. Resolves the package cohort through `scripts/publish-package-cohort.ts paths`.
4. For each resolved package, reads the name and version from its `package.json`.
5. Checks `npm view` to skip already-published versions.
6. Publishes with `npm publish --access public --provenance` (requires `id-token: write` permissions).
7. If a publish fails with "previously published versions," the workflow treats it as a skip rather than an error.

The `NPM_TOKEN` secret provides authentication. Do not use the publish workflow as a substitute for the pull request gates.

### Publishable package cohort

`scripts/publish-package-cohort.ts` defines the publishable packages:

| Package | Directory | Supported surface |
| --- | --- | --- |
| `@mdbrain/lib` | `packages/lib` | No (internal runtime support) |
| `@mdbrain/wiki-engine` | `packages/wiki-engine` | Yes |
| `@mdbrain/memory-bridge` | `packages/memory-bridge` | Yes |
| `@mdbrain/client` | `packages/client` | Yes |
| `@mdbrain/tools` | `packages/tools` | Yes |
| `@mdbrain/memory` | `packages/mdbrain-memory` | Yes |

The `paths` subcommand prints one directory per line for the publish workflow to iterate. `validatePublishablePackages` checks for duplicate paths and names. `validatePublishWorkflow` verifies the workflow configuration. Public packages must not depend on private workspace-only packages; `check-publishability` enforces this.

### Check publishability

`scripts/check-publishability.ts` runs before publication to catch issues early. It imports `publishablePackages`, `validatePublishablePackages`, and `validatePublishWorkflow` from `scripts/publish-package-cohort.ts`, then runs `npm pack --dry-run` against each package and inspects the resulting tarball. It rejects:

- Source files (`src/`) in the tarball
- Test files (`.test.ts`, `.e2e.test.ts`, `.test-mocks.ts`, `test/`)
- `tsconfig.json` in the tarball

It also validates required metadata fields (`license`, `repository`, `homepage`, `bugs`) in each `package.json`. Run it locally before opening a PR:

```bash
bun run check-publishability
```

## Wiki refresh automation

`.github/workflows/droid-wiki-refresh.yml` runs on every push to `main`. It installs Factory Droid, configures the Grove GLM 5.2 Fireworks model, and runs `droid exec` with the `/wiki` command to regenerate the `droid-wiki` baseline. The workflow commits the refreshed wiki with the identity "Droid Wiki Bot" and uploads it to the GitHub Wiki. It uses `FACTORY_API_KEY` and `GITHUB_TOKEN` secrets and has a 60-minute timeout.

This automation keeps the wiki in sync with the default branch. The wiki content you are reading was generated by this workflow.

## Repository scripts

Run these scripts from the repository root.

| Command | Implementation | Purpose |
| --- | --- | --- |
| `bun run check-publishability` | `scripts/check-publishability.ts` | Validate the publishable package cohort and dependency boundaries. |
| `bun run contract:capture` | `scripts/capture-memongo-contract.ts` | Capture immutable Memongo health, readiness, OpenAPI, digest, and route evidence. |
| `bun run proof-pack` | `scripts/proof-pack.ts` | Produce integrated release evidence against configured dependencies. |
| `bun run mongodb:cluster-preflight` | `scripts/mongodb-cluster-preflight.ts` | Check environment, collection conflicts, and active operations before benchmark publication. |
| `bun run memory-eval` | `scripts/real-memory-eval.ts` | Run the real memory evaluation lane. |
| `bun run compare-memory-eval` | `scripts/compare-memory-eval.ts` | Compare memory evaluation results. |
| `bun run agent-smoke` | `scripts/real-agent-smoke.ts` | Exercise the real agent integration path. |
| `bun run wiki:init` | `scripts/mdbrain-init.ts` | Initialize MDBrain wiki state. |
| `bun run stress-test` | `scripts/stress-test.ts` | Run the configured stress test. |

Scripts with real services depend on environment variables. Start with `.env.example`, keep real keys out of Git, and read the script before running a write or publication-oriented lane.

## Web and documentation tools

The web application uses Next.js 15, React 19, OpenNext, Wrangler, Vitest, Playwright, and axe:

```bash
bun run --cwd apps/web dev
bun run --cwd apps/web build
bun run --cwd apps/web test
bun run --cwd apps/web test:e2e
bun run web:preview
```

`bun run web:deploy` performs a real Cloudflare deployment and should be run only when deployment is intended and the required Wrangler authentication is configured.

The documentation application uses Mintlify. Its build script runs `scripts/check-docs-integrity.mjs`, and `bun run --cwd apps/docs validate:mintlify` runs `scripts/validate-mintlify-build.mjs`.

See the [web application](apps--web), [documentation application](apps--docs), and [Agent integrations](features--agent-integrations) for the surfaces these tools build. For the full contribution cycle, see [Development workflow](how-to-contribute--development-workflow). For CI and deployment details, see [Deployment](deployment). For environment variables, see [Configuration](reference--configuration).
