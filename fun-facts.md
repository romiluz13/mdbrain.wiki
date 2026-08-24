# Fun facts

These facts are measured from the 54 commits and tracked files on `origin/main` through 2026-08-23. Counts describe that Git snapshot, not untracked workspace files. The dated narrative behind each fact is in the companion page, [Project lore](lore).

## Naming archaeology

The imported repository was named Memongo on 2026-07-08. On 2026-07-09, commit `b177c8e` changed the product and package namespace to MBrain and `@mbrain/*`. Later that day, commit `f0674dd` intended to rename MBrain to MDBrain but left the transposed spelling `mdbrian` across 658 exact text matches and paths such as `packages/mdbrian-memory/`. Commit `483cf3a` corrected `mdbrian` to `mdbrain` on 2026-07-12.

That makes the supported chronology Memongo → MBrain → the accidental `mdbrian` spelling → MDBrain. The shorter `mdbrian` → `mdbrain` repair is still visible through Git rename detection. The commit subjects record what changed, but not why the transposition slipped through; the most plausible reading is a mechanical find-and-replace that missed the adjacent-letter swap, though the history alone cannot confirm that.

## The longest active source file

Among current non-test application and package sources, `apps/api/src/routes/v1.ts` is the largest at 2,502 lines. It is also one of the oldest paths in the repository, present since the 2026-07-08 import. The file carries the entire v1 HTTP route surface in one module, which makes it both a useful entry point for understanding the API and an obvious refactoring candidate. The [Cleanup opportunities](cleanup-opportunities) page picks up the same signal.

For scale, the next largest active sources are `apps/api/src/openapi-spec.ts` at 2,337 lines and `apps/mcp/src/server.ts` at 1,571 lines. The single largest tracked text blob overall is not live code at all — it is a captured service-boundary artifact at `docs/research/evidence/2026-08-13/service-boundary/openapi-spec-v200.ts`, 2,803 lines of archived contract evidence.

## Zero TODO and FIXME markers

An exact search of tracked TypeScript, JavaScript, and related source files finds zero `TODO`, zero `FIXME`, and zero `HACK` markers. A case-insensitive search finds six uses of `todo` or `todos`, but all six are domain vocabulary in memory categories, client types, research evidence, or a test fixture rather than code-debt annotations.

This is unusual for a 54-commit, seven-week-old repository. It may reflect a preference for tracking work in GitHub Issues rather than inline markers, or simply that the codebase is young enough that debt has not accumulated in comments. Either way, there is no commented-out backlog hidden in the source.

## The two-line package

`packages/mdbrain-memory/src/index.ts` is exactly two lines:

```typescript
export * from "@mdbrain/memory-bridge"
export * from "@mdbrain/client"
```

It is a pure re-export facade. The package — published as `@mdbrain/memory` — owns no implementation of its own. Despite having only two lines of source, it exposes 83 unique exported symbols, because it merges the surfaces of `@mdbrain/memory-bridge` (31 symbols) and `@mdbrain/client` (52 symbols) into a single import path for consumers. The symbol counts are tabulated in [By the numbers](by-the-numbers).

This is the smallest source file in the monorepo by a wide margin. The next smallest active package entry point is an order of magnitude larger. The facade exists so that agents can install one package and reach both the HTTP client and the gateway contract without learning two namespaces.

## Growth through subtraction

The repository's file count moved the wrong way for a project that was gaining features. The tree opened at 365 files on 2026-07-08 and closed at 313 tracked files on 2026-08-23. Tracked TypeScript and JavaScript files fell from 256 to 152 over the same window.

The reason is the 2026-08-19 Memongo HTTP boundary cutover. Commit `09ca531` deleted all 200 files under `packages/memory-engine/` in a single rewrite. That removal outweighed everything the project added in the same period — the governed wiki, the delivery state machine, the captured Memongo 2.0.1 contract, and the web showcase. The repository became smaller and stricter at the same time: it lost a copied engine and gained a version-pinned HTTP boundary.

For how the post-cutover ownership split maps to the current runtime, read [Architecture](overview--architecture). The design review that motivated the boundary is recorded in [Background](background).
