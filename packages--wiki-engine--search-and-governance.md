# Search and governance

Active contributors: Rom Iluz

## Purpose

`packages/wiki-engine/src/wiki-search.ts` runs hybrid retrieval over `wiki_pages` using MongoDB Atlas `$vectorSearch`, `$search`, `$rankFusion`, `$rerank`, and `$graphLookup`. `packages/wiki-engine/src/wiki-governance.ts` centralizes scope enforcement, trust-tier propagation, and role/department permission filtering, applied on every read path — not just the API edge.

## Directory layout

```text
packages/wiki-engine/src/
├── wiki-search.ts        Hybrid search pipelines and graph expansion
└── wiki-governance.ts    Scope, trust tier, and permission filters
```

## Key abstractions

| Abstraction | Source | Role |
| --- | --- | --- |
| `WikiSearchRecipe` | `packages/wiki-engine/src/wiki-search.ts` | `"fast"`, `"hybrid"`, or `"deep"` recipe profile |
| `WikiSearchParams` | `packages/wiki-engine/src/wiki-search.ts` | Query, pre-filters, recipe, rerank, and graph expansion options |
| `WikiSearchResult` | `packages/wiki-engine/src/wiki-search.ts` | A `WikiPageView` with `score` and `source` tag |
| `WikiRerankFn` | `packages/wiki-engine/src/wiki-search.ts` | Cross-encoder rerank callback signature |
| `GovernanceContext` | `packages/wiki-engine/src/wiki-governance.ts` | Requester scope, trust tier, roles, departments, subject ID, groups |
| `TrustTier` | `packages/wiki-engine/src/wiki-governance.ts` | `"restricted"`, `"standard"`, or `"admin"` |
| `PrivacyTier` | `packages/wiki-engine/src/wiki-governance.ts` | `"public"`, `"internal"`, `"confidential"`, `"restricted"` |

## Hybrid search recipes

`recipeDefaults(recipe, maxResults)` returns a `RecipeConfig` with mode, candidate multiplier, and minimum score:

| Recipe | Mode | `numCandidatesMultiplier` | Pipeline |
| --- | --- | --- | --- |
| `fast` | `vector-only` | 10 | `$vectorSearch` only |
| `hybrid` | `hybrid` | 20 | `$rankFusion` of vector + text |
| `deep` | `hybrid` | 40 | `$rankFusion` of vector + text with more candidates |

The default recipe is `hybrid` with `maxResults` defaulting to 10, capped at 100.

### Vector stage

`buildVectorStage` produces a `$vectorSearch` stage using auto-embed mode: Atlas generates the query embedding via Voyage AI (`model: "voyage-4-large"`) from the query text — no pre-computed query vector is needed. The stage uses `path: "text"`, `numCandidates = max(maxResults * multiplier, 100)`, `limit = maxResults * 4`, and the pre-filter for scoped retrieval. If the query is empty or whitespace, the stage returns `null`.

The score metadata keyword is `vectorSearchScore` (not `searchScore`), added via `{ $addFields: { searchScore: { $meta: "vectorSearchScore" } } }`.

### Text stage

`buildTextCompound` produces an Atlas Search `$search` compound query. The `must` clause searches `title`, `summary`, `body`, `aliases`, and `frontmatter.tags` with the query string. Scalar pre-filter axes are routed to `compound.filter` as `equals` operations. `$ne` values (like the default superseded-page exclusion) are routed to `compound.mustNot` because Atlas Search does not support `$ne` in `filter` — `mustNot` with `equals` is the correct equivalent.

### Hybrid fusion

For `hybrid` and `deep` recipes, the pipeline uses `$rankFusion` with two named input pipelines:

```mermaid
graph LR
    Query --> VS["$vectorSearch"]
    Query --> TS["$search"]
    VS --> RRF["$rankFusion weights: vector=1, text=1"]
    TS --> RRF
    RRF --> Score["searchScore = scoreDetails.value"]
    Score --> Limit["$limit"]
```

The `combination.weights` are `{ vector: 1, text: 1 }`. `scoreDetails: true` exposes the fused score through `{ $meta: "scoreDetails" }`, which is then projected to `searchScore` via `$addFields: { searchScore: "$scoreDetails.value" }`.

For `fast` (vector-only) and `text-only` modes, a single stage is used instead of fusion.

### Pre-filter

`buildPrefilter` constructs the filter applied in both vector and text stages so `$rankFusion` receives only in-scope candidates:

- `scope` and `scopeRef` from governance context or explicit params.
- `kind`, `trustTier`, and `privacyTier` (`permissions.privacyTier`) when provided.
- `state` defaults to `{ $ne: "superseded" }` unless the caller explicitly requests a specific state.

## Native rerank and fallback

When `nativeRerank` is true, the pipeline appends a `$rerank` stage:

```json
{ "$rerank": { "query": "<query>", "model": "rerank-2.5", "top_k": maxResults } }
```

This runs server-side in the aggregation pipeline (MongoDB 8.3+, Public Preview). The stage index is tracked so that if the server does not support `$rerank`, the entire aggregation throws and the catch block retries without the `$rerank` stage, returning unranked results instead of blanking the search. If that retry also fails (search indexes genuinely unavailable), an empty array is returned.

## Application-side rerank

When `params.rerank` is provided (a `WikiRerankFn`), results are re-ranked after retrieval. The callback receives the query and candidate docs (each with `text` = `title + summary + body` and `score`), and returns reranked docs with updated scores. The results are reordered to match, and a rerank failure keeps the original results — search never crashes from a rerank error.

## Graph expansion

When `params.graphExpansion` is provided, `expandGraph` runs a native `$graphLookup` on the same `wiki_pages` collection:

```mermaid
graph LR
    Seeds["Match seed slugs"] --> GL["$graphLookup"]
    GL --> Traversal["relationships.targetPageSlug → slug"]
    Traversal --> Related["relatedPages (maxDepth, restricted)"]
    Related --> Dedup["Filter out existing result slugs"]
```

The `$graphLookup` is self-referential: `from` is the same collection, `connectFromField` is `relationships.targetPageSlug`, `connectToField` is `slug`, `maxDepth` defaults to 1, and `restrictSearchWithMatch` applies the pre-filter. Expansion is capped at 20 pages. Graph-expanded pages are tagged with `source: "graph"` and `score: 0`, then filtered through governance and merged, avoiding duplicates from the search result set.

## Governance context

`GovernanceContext` carries the requester's identity for authorization:

| Field | Purpose |
| --- | --- |
| `scope` and `scopeRef` | The scope the requester operates in — required, no cross-scope reads unless admin |
| `trustTier` | `restricted` (own scope only), `standard` (own scope + public/internal from others), `admin` (can propagate cross-scope) |
| `roles` | Matched against `permissions.allowedRoles` |
| `departments` | Matched against `permissions.allowedDepartments` |
| `subjectId` | Stable server-derived subject ID for `permissions.allowedSubjects` |
| `groups` | Namespaced external groups for `permissions.allowedGroups` |
| `capabilities` | Server-derived operation capabilities |
| `agentId` | Requester agent ID for audit logging |

## Permission filter

`buildPermissionsFilter(ctx)` returns a `$or` filter. A page is visible if any of these match:

- No `permissions` block exists.
- No privacy tier, allowed subjects, groups, roles, or departments are set (open access).
- `permissions.privacyTier` is `public` or `internal`.
- The requester's `subjectId` is in `allowedSubjects`.
- The requester's `groups` intersect `allowedGroups`.
- The requester's `roles` intersect `allowedRoles`.
- The requester's `departments` intersect `allowedDepartments`.

Admins (`trustTier: "admin"`) bypass the permission filter entirely — `buildPermissionsFilter` returns `{}`.

`buildGovernanceFilter(ctx)` combines `buildScopeFilter` and `buildPermissionsFilter` into `{ $and: [scope, perms] }`.

## Governed reads

The engine enforces governance on every read path:

| Function | Governance enforcement |
| --- | --- |
| `getWikiPage` | Merges governance `$and` with `{ slug, scope, scopeRef }` equality |
| `listWikiPages` | Merges governance `$and` into the query filter |
| `searchWikiPages` | Pre-filters at the index level, then post-filters results through `filterPagesByGovernance` |
| `getWikiPageGoverned` | Applies `buildGovernanceFilter` with `{ slug }` |
| `getWikiPageByIdGoverned` | Applies `buildGovernanceFilter` with `{ _id }` |
| `graphTraversalGoverned` | BFS over relationships, applying `buildGovernanceFilter` at each node |
| `filterPagesByGovernance` | In-memory filter for OKF export and search post-filtering |

`searchWikiPages` applies governance in two stages: scope and privacy tier are pre-filtered at the Atlas Search index level via `buildPrefilter`, while roles and departments are post-filtered in memory via `filterPagesByGovernance` because they cannot be expressed in Atlas Search compound queries.

## Trust-tier propagation

`canPropagateCrossScope(writerTier, readerTier, pagePrivacyTier)` determines whether a page written by one tier can be read by another tier across scopes:

- `restricted` readers can never propagate cross-scope.
- `admin` readers can always propagate.
- `restricted` writers can never propagate.
- `standard` writers can propagate only `public` or `internal` pages.
- Otherwise, propagation is allowed.

## Supersession audit

`countSupersededClaims(handle, scope, scopeRef)` runs an aggregation that unwinds `claims` and counts those with `status: "superseded"`. This supports the temporal supersession model from arXiv:2606.24535 — superseded claims are retained, not deleted, so the audit trail is preserved.

## Integration points

- `apps/api/src/routes/v1.ts` exposes search and governed page reads as HTTP routes.
- [Schema and storage](packages--wiki-engine--schema-and-storage) defines the search indexes this module queries.
- [Pages and history](packages--wiki-engine--pages-and-history) applies governance filters in `getWikiPage` and `listWikiPages`.
- [Maintenance and integrity](packages--wiki-engine--maintenance-and-integrity) uses `searchWikiPages` in the Dreamer similarity phase.
- [OKF and connectors](packages--wiki-engine--okf-and-connectors) uses `filterPagesByGovernance` and `getWikiPageGoverned` for export and transclusion.

## Entry points for modification

- Add a recipe or change candidate multipliers in `recipeDefaults` in `packages/wiki-engine/src/wiki-search.ts`.
- Add a pre-filter axis in `buildPrefilter` and update the search index `filter` fields in `WIKI_PAGES_SEARCH_INDEX_TARGETS`.
- Change permission logic in `buildPermissionsFilter` in `packages/wiki-engine/src/wiki-governance.ts`.
- Add a governed read path by calling `buildGovernanceFilter` with the appropriate equality fields.

## Key source files

| File | Purpose |
| --- | --- |
| `packages/wiki-engine/src/wiki-search.ts` | Recipe profiles, pre-filter, vector/text/fusion pipelines, rerank fallback, graph expansion, public `searchWikiPages` |
| `packages/wiki-engine/src/wiki-governance.ts` | `GovernanceContext`, `buildScopeFilter`, `buildPermissionsFilter`, `buildGovernanceFilter`, `canPropagateCrossScope`, governed read operations, `filterPagesByGovernance`, `countSupersededClaims` |
