# Hybrid retrieval

Active contributors: Rom Iluz

## Purpose

Wiki retrieval combines semantic similarity with lexical matching, then optionally refines or expands the result set. The pipeline runs entirely inside `packages/wiki-engine/src/wiki-search.ts` and uses MongoDB Atlas aggregation stages: `$vectorSearch` for semantic recall, `$search` for BM25 full-text matching, `$rankFusion` for reciprocal rank fusion, `$rerank` for native cross-encoder reranking, and `$graphLookup` for multi-hop relationship expansion. Governance filters are applied before ranking where Atlas Search supports them and again after ranking for identity-based permissions.

See the [wiki engine package](packages--wiki-engine) for module-level details, [Governed wiki](features--governed-wiki) for the permission model, and the [API](api) for the route contract.

## Key abstractions

| Abstraction | Source | Role |
| --- | --- | --- |
| `WikiSearchParams` | `packages/wiki-engine/src/wiki-search.ts` | Query, scope filters, recipe, rerank hooks, graph expansion options |
| `WikiSearchRecipe` | `packages/wiki-engine/src/wiki-search.ts` | `fast`, `hybrid`, or `deep` — controls search mode and candidate pool |
| `WikiSearchResult` | `packages/wiki-engine/src/wiki-search.ts` | A page view, score, and source label (`vector`, `text`, `hybrid`, or `graph`) |
| `WikiRerankFn` | `packages/wiki-engine/src/wiki-search.ts` | Application-supplied cross-encoder callback for app-side reranking |
| `WIKI_PAGES_SEARCH_INDEX_TARGETS` | `packages/wiki-engine/src/wiki-schema.ts` | Atlas vector and text index definitions |
| `RecipeConfig` | `packages/wiki-engine/src/wiki-search.ts` | Internal recipe profile: mode, candidate multiplier, score floor |

## Retrieval pipeline

```mermaid
graph TD
    Query[Query and recipe selection] --> Prefilter[Scope, state, kind, trust, privacy prefilter]
    Prefilter --> Vector["$vectorSearch on auto-embedded text (Voyage AI)"]
    Prefilter --> Text["$search: BM25 across title, summary, body, aliases, tags"]
    Vector --> Fusion["$rankFusion: reciprocal rank fusion, equal weights"]
    Text --> Fusion
    Fusion --> NativeRerank["Optional native $rerank (MongoDB 8.3+)"]
    NativeRerank --> Permissions[Post-search governance: subject, group, role, department]
    Permissions --> CallbackRerank["Optional app-side cross-encoder reranker"]
    CallbackRerank --> Graph["$graphLookup: multi-hop relationship expansion"]
    Graph --> Results[Ranked and related pages]
```

## Vector search

`buildVectorStage` in `packages/wiki-engine/src/wiki-search.ts` constructs the `$vectorSearch` stage. The vector index, defined in `WIKI_PAGES_SEARCH_INDEX_TARGETS` in `packages/wiki-engine/src/wiki-schema.ts`, uses MongoDB Atlas auto-embed mode with the `voyage-4-large` model. Atlas generates embeddings from the page's combined `text` field, which `normalizeInput` in `packages/wiki-engine/src/wiki-bridge.ts` sets to `${title} ${summary} ${body}`. No pre-computed query vector is needed: the query text is passed directly to `$vectorSearch` via `{ text: params.query }`.

The candidate pool is `maxResults * numCandidatesMultiplier`, with a floor of 100. The vector stage returns up to `maxResults * 4` documents. When the recipe is `fast`, only the vector pipeline runs and scores come from `$meta: "vectorSearchScore"`.

## Full-text search

`buildTextCompound` constructs an Atlas Search `$search` compound query. The `must` clause searches across `title`, `summary`, `body`, `aliases`, and `frontmatter.tags` using the `lucene.standard` analyzer. Scalar pre-filter axes (kind, scope, scopeRef, trustTier, state, privacyTier) are routed to `compound.filter` as `equals` operators. `$ne` values, such as the default exclusion of superseded pages, are routed to `compound.mustNot` because Atlas Search does not support `$ne` in filter.

When the recipe is `text-only` or no query text is provided, only the text pipeline runs and scores come from `$meta: "searchScore"`.

## Rank fusion

Hybrid and deep recipes place the vector and text pipelines under `$rankFusion` with equal weights (`{ vector: 1, text: 1 }`). Score details are enabled so the fused score is available through `$meta: "scoreDetails"` mapped to `searchScore` via `$scoreDetails.value`. This reciprocal rank fusion approach blends semantic and lexical signals without requiring score normalization.

## Search recipes

| Recipe | Search mode | Candidate multiplier | Intended tradeoff |
| --- | --- | ---: | --- |
| `fast` | Vector only | 10 | Lowest-cost semantic lookup |
| `hybrid` | Vector plus text with rank fusion | 20 | Default balance of recall and precision |
| `deep` | Vector plus text with rank fusion | 40 | Wider candidate pool for thorough retrieval |

The `searchWikiPages` function always caps `maxResults` at 100 and excludes superseded pages unless a state is explicitly requested. The `searchConfig.recallProfile` option exposed through the `mdbrain_search_detailed` MCP tool adds `latency`, `balanced`, and `proof` profiles that map to underlying recipe and candidate settings.

## Reranking

Two independent reranking hooks are available:

- **Native `$rerank`** (MongoDB 8.3+ Public Preview): When `nativeRerank` is true, a `$rerank` stage with the `rerank-2.5` model and the requested `top_k` is appended to the pipeline. This runs server-side with no app-side HTTP round trip. If the server does not support it, `hybridSearch` catches the error, removes only the `$rerank` stage by index, and retries the aggregation so callers still get unranked results instead of an empty set.
- **App-side reranker**: When a `rerank` callback is provided, `searchWikiPages` passes each result's title, summary, and body to the callback and reorders results by the returned scores. If the callback throws, the original fused ordering is retained.

## Graph expansion

`expandGraph` in `packages/wiki-engine/src/wiki-search.ts` uses MongoDB `$graphLookup` to traverse `relationships.targetPageSlug` back to `slug` in the same `wiki_pages` collection. Starting from the search result slugs, it follows relationship edges up to `maxDepth` (default 1), caps expansion at 20 pages, and reuses the search prefilter inside `restrictSearchWithMatch` to keep expanded pages in scope. Duplicate slugs already present in search results are removed before appending graph-expanded pages with `source: "graph"` and a score of 0.

## Post-retrieval governance

The prefilter constrains both rank-fusion branches before scores are combined. Scope and `scopeRef` come from the `GovernanceContext` when present, so caller-supplied values cannot override the server-derived search context. Kind, trust tier, state, and privacy tier further narrow candidates at the index level.

Atlas Search cannot express all subject, group, role, and department rules used by `buildPermissionsFilter` in `packages/wiki-engine/src/wiki-governance.ts`. `searchWikiPages` therefore runs results through `filterPagesByGovernance` after the aggregation and applies the same check to graph-expanded pages. See [Governed wiki](features--governed-wiki) for the full permission model.

## Graceful fallback

Retrieval treats optional search features as degradable capabilities:

1. `ensureWikiSearchIndexes` in `packages/wiki-engine/src/wiki-schema.ts` skips index creation when Search Index Management or `mongot` is unavailable instead of preventing wiki startup.
2. If native `$rerank` fails, `hybridSearch` retries the aggregation after removing only that stage.
3. If the application reranker throws, the original fused ordering is retained.
4. If `$graphLookup` fails, the ranked search results are retained without expansion.
5. If the underlying vector or text search aggregation is unavailable, `searchWikiPages` returns an empty result set rather than throwing.

An empty result can mean either no matching page or search indexes unavailable. Readiness and operational diagnostics should distinguish those cases; callers should not infer absence of knowledge from the empty array alone.

## Integration points

- `apps/api/src/routes/v1.ts` builds the governance context from the authenticated principal and invokes `searchWikiPages` through `/v1/wiki/search`.
- `packages/client/src/client.ts` maps `wikiSearch` to `POST /v1/wiki/search`.
- `apps/mcp/src/server.ts` publishes the `mdbrain_wiki_search` tool with fast, hybrid, and deep recipe choices. See [Agent integrations](features--agent-integrations).
- The API route exposes query, scope, page filters, recipe, and result count. Native reranking, callback reranking, and graph expansion are engine capabilities not yet exposed through the public HTTP route. Extend all three layers (API route, OpenAPI spec, client, MCP) before advertising those options to remote callers.

## Entry points for modification

Change ranking, recipes, reranking, or graph expansion in `packages/wiki-engine/src/wiki-search.ts`. Change searchable fields or filter mappings in `packages/wiki-engine/src/wiki-schema.ts`, then rebuild or recreate the Atlas indexes. To expose a new option remotely, update `apps/api/src/routes/v1.ts`, `apps/api/src/openapi-spec.ts`, `packages/client/src/client.ts`, and `apps/mcp/src/server.ts` together.

## Key source files

| File | Purpose |
| --- | --- |
| `packages/wiki-engine/src/wiki-search.ts` | Builds search pipelines, handles reranking, graph expansion, and fallback |
| `packages/wiki-engine/src/wiki-schema.ts` | Defines vector and Atlas Search index targets and filter field mappings |
| `packages/wiki-engine/src/wiki-governance.ts` | Applies identity-based post-search permission filtering |
| `apps/api/src/routes/v1.ts` | Validates and serves wiki-search requests |
| `packages/client/src/client.ts` | Exposes wiki search to TypeScript callers |
| `apps/mcp/src/server.ts` | Exposes wiki search to MCP clients |
