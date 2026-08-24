# Cleanup opportunities

Active contributors: Rom Iluz

This page lists maintenance opportunities verified against the current source tree. It does not infer dead code from names or import counts, and it does not make dependency-freshness claims.

## Complexity hotspots

Repository guidance prefers files under about 500 lines. The following maintained source files currently exceed that guideline by the widest margin; generated output, dependencies, build artifacts, and tests are excluded.

| File | Lines | Refactoring suggestion |
| --- | ---: | --- |
| `apps/api/src/routes/v1.ts` | 2,502 | Separate memory, wiki, lifecycle, delivery-admin, and route-validation modules. Each route domain becomes its own file, with `v1.ts` assembling the router. |
| `apps/api/src/openapi-spec.ts` | 2,337 | Split schemas and path groups into one module per resource, then assemble a single exported OpenAPI document. |
| `apps/mcp/src/server.ts` | 1,571 | Separate tool definitions, input schemas, and handlers by domain (memory, wiki, lifecycle, admin). |
| `packages/wiki-engine/src/okf.ts` | 1,220 | Separate parsing, normalization, projection, import, and export into focused modules. |
| `packages/client/src/client.ts` | 1,078 | Separate memory, wiki, lifecycle, and administrative client methods into domain files. |
| `packages/wiki-engine/src/wiki-schema.ts` | 941 | Separate page, revision, mutation-intent, and delivery-intent schemas and indexes. |
| `packages/client/src/types.ts` | 869 | Group public types by client domain (memory, wiki, lifecycle, admin) to mirror the client split. |
| `packages/wiki-engine/src/wiki-bridge.ts` | 786 | Separate normalization, reads, writes, and rendering-facing conversion. |

Line count alone does not prove a module is incorrect. Each split should follow an existing domain seam rather than creating generic helper files, and should preserve public exports and tests.

## TODOs and FIXMEs

A case-sensitive search for `TODO`, `FIXME`, and `HACK` across active TypeScript and JavaScript under `apps/`, `packages/`, and `scripts/` returns zero matches. The codebase has no accumulated technical-debt markers.

Keep this baseline by linking deferred work to a GitHub issue or this page instead of leaving unactionable markers in code. This result does not prove all cleanup work is complete; the concrete opportunities above come from file size and package structure.

## Dead ends

### `@mdbrain/memory` convenience re-export

`packages/mdbrain-memory/src/index.ts` is two lines:

```typescript
export * from "@mdbrain/memory-bridge"
export * from "@mdbrain/client"
```

The package has no logic of its own. Its `package.json` declares dependencies on `@mdbrain/client` and `@mdbrain/memory-bridge` at exact `2.0.0` versions, plus TypeScript and Node types for development. The build and type-check scripts run `tsc` against the two-line entry point, producing a `dist/` that re-exports both packages.

Inlining this package is technically possible: consumers that install `@mdbrain/memory` could instead install `@mdbrain/client` and `@mdbrain/memory-bridge` directly and import from each. The trade-off is convenience. The re-export gives consumers a single dependency to add when they want both the server-side gateway and the public client SDK. The [packages index](packages) already recommends using the direct packages when a consumer needs only one surface.

**Assessment:** The package is thin but intentional. It adds no maintenance cost beyond a version bump on each release, and removing it would break existing consumers who import from `@mdbrain/memory`. Leave it unless the publishable surface is being simplified.

### Thin wrappers

No other thin-wrapper packages were found. `@mdbrain/lib` (zero runtime dependencies) contains shared types and utilities rather than re-exports, and all other packages contain substantive logic.

## Suggested order

1. Split the API router and OpenAPI document around route domains, with parity tests in place first.
2. Split the MCP server and client along the same domains.
3. Split wiki schema, OKF, and bridge modules without changing their public package surface.

See [by the numbers](by-the-numbers) for the broader source inventory, [coding patterns](how-to-contribute--patterns-and-conventions) for the file-size guideline, and [build system and CI](how-to-contribute--tooling) for the test and lint workflow.
