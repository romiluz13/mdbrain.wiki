# Wiki endpoints

The wiki API manages scoped, governed pages backed by `@mdbrain/wiki-engine`. It supports revisioned CRUD, rendered reads, transclusion, hybrid search, integrity linting, OKF interchange, and delivery administration. All handlers live in `apps/api/src/routes/v1.ts` and route through the transactional wiki store in `apps/api/src/wiki-store-runtime.ts`.

## Page identity and governance

A page is identified by `slug`, `scope`, and `scopeRef`. Slugs may contain `/`, including OKF concept IDs such as `tables/users`; the wildcard handlers preserve the complete remainder of the path after `/wiki/`. Valid page kinds are `entity`, `concept`, `synthesis`, `source`, `report`, and `procedure`. Trust tiers are `restricted`, `standard`, and `admin`.

Every read builds a `GovernanceContext` from the authenticated principal's subject, groups, roles, departments, trust tier, capabilities, and requested scope. This context filters list, get, search, revision, transclusion, and export results. Creating or updating a page at a different trust tier or with explicit permissions requires the `change-permissions` capability. See [governed wiki](features--governed-wiki) and [security](security) for the policy model.

## Create, list, and read

| Method and path | Purpose | Key parameters |
| --- | --- | --- |
| `POST /v1/wiki` | Create a page and revision record inside a transaction. Returns `201` | `title`, `slug`, `summary`, `kind`, `scope`, `scopeRef`, `trustTier`, `frontmatter.type` (all required), `body`, `frontmatter`, `permissions` |
| `GET /v1/wiki` | List governed pages | `scope`, `scopeRef` (required), `kind`, `trustTier`, `state`, `limit`, `skip`, `agentId` |
| `GET /v1/wiki/{slug}` | Read one governed page | `scope`, `scopeRef` (required), `format` (`json`/`markdown`/`html`), `transclude` (`true`/`false`), `agentId` |

The single-page read defaults to JSON. `format=markdown` returns rendered Markdown as `text/markdown; charset=utf-8`. `format=html` returns rendered HTML. By default the stored body retains raw `{{page:slug}}` transclusion markers so editors see the authored source. `transclude=true` resolves those markers through the same governance context; references the caller cannot read never leak their content.

Duplicate slug identity on create returns `409 DUPLICATE_SLUG`. List and get are scoped reads, not global lookups. An optional `agentId` selects the runtime handle but does not replace `scope` and `scopeRef`.

## Update and delete

| Method and path | Purpose | Key parameters |
| --- | --- | --- |
| `PATCH /v1/wiki/{slug}` | Update an existing governed page and bump its revision | `scope`, `scopeRef` (body or query), `frontmatter.type` (required if frontmatter supplied), plus any writable page fields. `scope`, `scopeRef`, and `slug` are stripped from the patch body |
| `DELETE /v1/wiki/{slug}` | Soft-delete by default; `hard=true` permanently deletes | `scope`, `scopeRef` (query, required), `hard` (`true`/`false`). Hard delete requires `hard-delete` capability |

PATCH first performs a governed read, then updates the page and records a mutation intent in the same transaction. If `trustTier` or `permissions` is in the patch, `change-permissions` is required. DELETE follows the same governed-read-before-write pattern. Soft deletion requires normal `write`; permanent deletion is capability-gated. Both return `404 WIKI_NOT_FOUND` when the caller cannot resolve the target in the requested scope.

Create, update, soft delete, hard delete, and OKF import all record mutation intents. The operation ID comes from `Idempotency-Key`, then `X-Request-ID`, then a generated UUID. Slug uniqueness remains the create endpoint's visible duplicate guard.

## Search and lint

| Method and path | Purpose | Key parameters |
| --- | --- | --- |
| `POST /v1/wiki/search` | Run governed hybrid wiki search | `query`, `scope`, `scopeRef` (all required), `kind`, `trustTier`, `state`, `privacyTier`, `recipe` (`fast`/`hybrid`/`deep`), `maxResults`, `minScore`, `agentId` |
| `GET /v1/wiki/lint` | Return up to 100 governed pages and unresolved contradictions for a scope | `scope`, `scopeRef` (required), `agentId` |

Wiki search fuses vector and text retrieval and supports `fast`, `hybrid`, and `deep` recipes. Ranking runs only over content visible to the principal, so search never changes the governance boundary. The search pipeline is detailed in [wiki search and governance](packages--wiki-engine--search-and-governance).

Lint returns `{ pages, total, unresolvedContradictions }`. It is an inspection surface, not an automatic repair endpoint. Contradiction maintenance is covered in [maintenance and integrity](packages--wiki-engine--maintenance-and-integrity).

## Revision history

| Method and path | Purpose | Key parameters |
| --- | --- | --- |
| `GET /v1/wiki/revisions` | List revisions for a page | `slug`, `scope`, `scopeRef` (all required), `limit` (default 50), `agentId` |
| `GET /v1/wiki/revisions/{revision}` | Return one positive-numbered revision | `slug`, `scope`, `scopeRef` (all required), `revision` (path, positive integer), `agentId` |

Revision access is gated by a governed read of the current page before history is queried. A caller who cannot read the live page cannot use revision history as a side channel. Missing live pages return `404 WIKI_NOT_FOUND`; missing revision numbers return `404 WIKI_REVISION_NOT_FOUND`.

Updates create history automatically. The API does not expose a revision-restore route; a caller can read an old revision and issue a normal PATCH if policy permits.

## OKF interchange

| Method and path | Purpose | Key parameters |
| --- | --- | --- |
| `POST /v1/wiki/okf-import` | Import an OKF bundle directory into pages. Runs transactionally | `bundleDir`, `scope`, `scopeRef`, `trustTier`, `okfBundleId` (all required), `agentId`. Requires `change-permissions` capability |
| `POST /v1/wiki/okf-export` | Export governed pages for a scope to a directory | `scope`, `scopeRef`, `outDir` (all required), `okfBundleId`, `trustTier`, `returnContent`, `agentId`. Requires `export` capability |

Both directory arguments refer to the API server's filesystem, not the caller's local machine. Import records the imported concept IDs in its mutation intent. Export applies the same governance filter as a list or get operation, never an unfiltered dump. `returnContent=true` includes exported file contents in the response for remote callers that cannot access the server filesystem.

The OKF representation and connector boundary are documented in [OKF and connectors](packages--wiki-engine--okf-and-connectors).

## Administration

| Method and path | Purpose | Key parameters |
| --- | --- | --- |
| `GET /v1/admin/deliveries` | List redacted durable delivery intents by state and scope | `state`, `scope`, `scopeRef`, `limit` (1–100). Requires `administer` capability |

The endpoint returns delivery intents with `payload`, `idempotencyKey`, `payloadFingerprint`, and `principalSubjectId` stripped from each record. Valid delivery states are `recorded`, `delivering`, `retryable`, `outcome-unknown`, `confirmed`, `promotion-pending`, `promoted`, `dead-letter`, and `conflict`. This is the only admin endpoint in the v1 router.

## Errors and content types

Wiki validation failures return `400`; authorization or governance failures return `403` or a not-found response where appropriate; duplicate creates return `409`; missing pages and revisions return `404`; store failures use operation-specific `5xx` codes such as `WIKI_SEARCH_FAILED` or `OKF_EXPORT_FAILED`. Responses follow the standard error envelope described in [API](api).

JSON is required for POST and PATCH bodies. A successful rendered get is the exception to JSON responses: Markdown uses `text/markdown; charset=utf-8` and HTML is returned as HTML.

## Client behavior

`MdbrainClient` in `packages/client/src/client.ts` exposes `wikiSearch`, `wikiGet`, `wikiApply`, `wikiDelete`, `wikiLint`, `wikiExportOkf`, and `wikiImportOkf`. `wikiApply` implements create-or-update behavior by attempting POST, then issuing PATCH when creation returns HTTP 409. Both attempts share the original total deadline.

The client does not currently expose list or revision methods, and its wiki result types are `unknown`. Direct HTTP callers should use `apps/api/src/openapi-spec.ts` as the published contract. MCP exposes only a subset, described in [MCP tools](api--mcp).

## Key source files

| File | Purpose |
| --- | --- |
| `apps/api/src/routes/v1.ts` | Wiki validation, governance context, transactions, rendering, revisions, search, lint, and OKF handlers |
| `apps/api/src/openapi-spec.ts` | Published wiki endpoint contract |
| `apps/api/src/app.ts` | Read, write, export, hard-delete, and change-permissions capability assignment |
| `apps/api/src/wiki-store-runtime.ts` | Wiki store lifecycle, readiness, and transaction helper |
| `packages/wiki-engine/src/index.ts` | Public page, search, revision, rendering, governance, and OKF operations |
| `packages/client/src/client.ts` | Wiki client methods and create-or-update fallback |
| `apps/mcp/src/server.ts` | Agent-facing wiki tool schemas and HTTP-client dispatch |

## Related pages

- [API](api)
- [Memory endpoints](api--memory)
- [MCP tools](api--mcp)
- [Hono HTTP API server](apps--api)
- [Wiki engine](packages--wiki-engine)
- [Governed wiki](features--governed-wiki)
- [Cross-cutting capabilities](features)
- [Environment variables](reference--configuration)
- [Trust boundaries](security)
- [Data model reference](reference--data-models)
