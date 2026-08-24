# Design decisions

MDBrain's architecture follows a few boundaries that are more important than individual classes or routes. Changes should preserve these decisions unless a new design explicitly replaces them.

## Why MongoDB: one platform for storage, search, and graph

The README's "Why MongoDB" section lays out the core argument: a wiki built on Postgres plus pgvector needs five or more separate systems (a vector store, a full-text engine, a graph database, a merge layer, an external reranker, and a sync pipeline to keep them consistent). MongoDB Atlas runs all of those stages in one aggregation pipeline:

```
$vectorSearch → $search → $rankFusion → $rerank → $graphLookup → $limit
```

One query, one round trip, no stitching between systems. [`packages/wiki-engine/src/wiki-search.ts`](../../packages/wiki-engine/src/wiki-search.ts) implements this pipeline with three recipe profiles (fast, hybrid, deep) that trade latency for candidate depth. The `fast` recipe uses vector-only search with a 10x candidate multiplier; `hybrid` combines vector and text with 20x; `deep` uses 40x. The README argues that the synchronization tax between a separate vector store and operational data is the decisive cost, because stale embeddings cause hallucinations. MongoDB puts the embedding and the operational JSON in the same document, same transaction.

### The document model is the natural shape of a wiki

A wiki page is a document: title, summary, body, nested claims with evidence, arrays of questions, relationships to other pages, backlinks, and a person card. In a normalized relational model this is five or more tables with JOINs on every read. MongoDB stores it as one document. [`packages/wiki-engine/src/wiki-bridge.ts`](../../packages/wiki-engine/src/wiki-bridge.ts) defines `WikiPage` with all of these fields as a single aggregate, validated by `$jsonSchema` in [`packages/wiki-engine/src/wiki-schema.ts`](../../packages/wiki-engine/src/wiki-schema.ts).

### Schema evolution without migration windows

The README notes that MDBrain's wiki schema evolved 20+ times during development with zero migration windows. In Postgres, every new field is an `ALTER TABLE` that holds an exclusive lock during backfill. MongoDB lets you add a field at write time with no downtime. The `$jsonSchema` validator in [`packages/wiki-engine/src/wiki-schema.ts`](../../packages/wiki-engine/src/wiki-schema.ts) enforces types on fields that are present, but optional fields can be omitted entirely rather than backfilled.

### Auto-embeddings eliminate the pipeline

MDBrain defines a `text` field on every wiki page (title + summary + body). Atlas auto-generates embeddings via Voyage AI (`voyage-4-large`). There is no app-side embedding code, no batch jobs, and no rate-limit management. When a page is updated, Atlas re-embeds only the changed text. The preview Docker stack at [`docker/mongodb/docker-compose.preview.yml`](../../docker/mongodb/docker-compose.preview.yml) uses `mongodb/mongodb-atlas-local:preview`, which bundles `mongot` and the Atlas Search engine so the same auto-embed path runs locally as in production.

### Graph traversal, natively

Wiki pages are nodes, relationships are directed edges, and backlinks are reverse edges. [`packages/wiki-engine/src/wiki-search.ts`](../../packages/wiki-engine/src/wiki-search.ts) supports `$graphLookup` to expand relationships from retrieved seed pages in the same aggregation pipeline as search. The GraphRAG pattern (semantic retrieval finds seeds, `$graphLookup` expands the graph) gives an LLM graph-enriched context rather than flat chunks. For wiki relationship graphs, 1-3 hops is the range MongoDB's `$graphLookup` is optimized for, so no separate graph database is needed.

### Atlas Search is required for the retrieval stages

`$vectorSearch`, `$search`, `$rankFusion`, and `$rerank` require Atlas Search (`mongot`). Plain MongoDB Community does not support these stages. MDBrain uses Atlas Local Preview for local development, which provides the same engine. See [Pitfalls](background--pitfalls) for the Atlas Search requirement and its failure modes.

## Why the Memongo HTTP boundary: separation of ownership with contract pinning

MDBrain owns the company-wiki domain. Memongo owns long-term memory. The integration boundary is the typed HTTP gateway under `packages/memory-bridge/src/`, not source imports, shared collections, or a shared schema initializer.

### Pin the contract, not only a version label

The first supported Memongo contract is version `2.0.1`. [`packages/memory-bridge/src/memongo-runtime.ts`](../../packages/memory-bridge/src/memongo-runtime.ts) pins both the version and the canonical OpenAPI SHA-256 digest:

```typescript
export const MEMONGO_CONTRACT_VERSION = "2.0.1"
export const MEMONGO_CONTRACT_SHA256 =
	"01680e7ba03674ae06c899856d7521e95e66d5d1be465f172080907dc29cb8bc"
```

A service that reports the expected version but serves a different contract is rejected. [`packages/memory-bridge/src/memongo-http-client.ts`](../../packages/memory-bridge/src/memongo-http-client.ts) fetches `/openapi.json`, canonicalizes the JSON (sorted keys, recursively), computes its SHA-256, and compares it against the pinned digest. If the version or digest does not match, the client throws `INCOMPATIBLE_CONTRACT` and refuses to send traffic. This check is cached with a configurable TTL (`MEMONGO_COMPATIBILITY_TTL_MS`, default 60 seconds) to avoid fetching the OpenAPI document on every request.

### Typed operations and response validation

[`packages/memory-bridge/src/memongo-operation-policy.ts`](../../packages/memory-bridge/src/memongo-operation-policy.ts) centralizes each retained operation's method, path, credential lane, idempotency mode, and retry class. There are 24 operations spanning read, write, and control-read kinds. [`packages/memory-bridge/src/memongo-gateway-contract.ts`](../../packages/memory-bridge/src/memongo-gateway-contract.ts) validates every response before it enters MDBrain, with type guards like `isSearchEnvelope`, `isWriteReceipt`, and `isBatchEnvelope`. This keeps route drift local to one adapter and prevents callers from gaining a generic authenticated proxy to Memongo.

Tenant and control-plane credentials remain distinct. Production transport requires HTTPS; loopback HTTP requires an explicit development opt-in (`MEMONGO_ALLOW_INSECURE_LOCAL=1`). The boundary is intentionally strict: MDBrain does not import Memongo packages, access Memongo collections, or fall back to a local engine when Memongo is unavailable. See [Memory bridge](packages--memory-bridge) for the full package documentation.

## Why governance lives in the query layer

The header comment in [`packages/wiki-engine/src/wiki-governance.ts`](../../packages/wiki-engine/src/wiki-governance.ts) states the design principle directly: governance is "applied on EVERY read path — search, get-by-slug, get-by-id, graph traversal, OKF export — not just the API edge." The module implements the arXiv:2606.24535 governance primitives: scoped retrieval (scope + scopeRef required on every read), temporal supersession (claims retained with `state="superseded"`, not deleted), provenance tracking, and policy-governed propagation through trust tiers.

`buildScopeFilter()` returns a MongoDB filter that enforces exact `scope` and `scopeRef` on every query. `buildPermissionsFilter()` adds role, department, and privacy-tier predicates. An `admin` trust tier bypasses page permission predicates but does not remove exact scope filtering. Filtering only at the API edge is insufficient because an internal expansion (graph traversal, transclusion) can introduce a page that was not in the original result set. Governance is therefore applied before retrieval and again after any operation that materializes additional pages.

Request fields may narrow the principal's authority but must not add roles, groups, trust, scope, or capabilities. The server-derived principal in [`apps/api/src/principal.ts`](../../apps/api/src/principal.ts) is the only authority source. See [Security](security) for the full trust boundary model.

## Why contradictions run before dedup

The header comment in [`packages/wiki-engine/src/wiki-contradictions.ts`](../../packages/wiki-engine/src/wiki-contradictions.ts) describes the ordering decision and its motivation: "CRITICAL: runs BEFORE the near-duplicate (dedup) gate in the write pipeline — a synchronous near-duplicate gate must not reject contradictory writes before the contradiction detector sees them (arXiv:2606.24535 pipeline-ordering bug)."

The problem is that contradictory claims can be textually similar. A claim like "the API port is 3847" and a later claim like "the API port is not 3847" share most of their words. If a near-duplicate gate runs first and rejects the second claim as a duplicate of the first, the contradiction is never recorded. The system silently preserves the old claim and discards the correction.

The detector uses a negation heuristic: [`hasNegation()`](../../packages/wiki-engine/src/wiki-contradictions.ts) checks for markers like "not," "never," "no longer," "discontinued," "deprecated," and "incorrect." When a negated claim textually overlaps an existing positive claim, a contradiction is recorded with a resolution state of `unresolved`, `newest_wins`, `authority_wins`, or `human_escalation`. Contradictions are populated on the affected pages and surfaced through `wiki_lint`.

The write pipeline gate (`runWritePipelineGate`) deliberately performs: contradiction detection, contradiction recording, same-page near-duplicate detection, and rejection only if the deduplication result requires it. Reversing this order can discard a contradictory claim before the system records the conflict. See [Pitfalls](background--pitfalls) for the invariant that protects this ordering.

## Why wiki promotion is receipt-gated

A memory write that may promote wiki content follows a durable sequence defined in [`packages/wiki-engine/src/memory-delivery.ts`](../../packages/wiki-engine/src/memory-delivery.ts). The delivery intent state machine has nine states: `recorded`, `delivering`, `retryable`, `outcome-unknown`, `confirmed`, `promotion-pending`, `promoted`, `dead-letter`, and `conflict`.

The sequence is:

1. Record the local delivery intent and payload fingerprint before dispatch.
2. Claim the intent for dispatch.
3. Call Memongo with the original idempotency key.
4. Persist the confirmed receipt or an explicit retry, unknown, conflict, or dead-letter state.
5. Promote to the wiki only from a confirmed receipt.
6. Commit the promoted page, revision, mutation evidence, and final promotion state together.

The HTTP request cannot participate in a MongoDB transaction, so the intent ledger and stable idempotency key bridge that gap. An ambiguous timeout is `outcome-unknown`, never inferred success. The payload fingerprint (`fingerprintMemoryDeliveryPayload`) uses canonical JSON with sorted keys and undefined-value filtering, so a replay with the same operation ID but a different payload is detected as a conflict rather than silently overwriting.

This design prevents two failure modes: promoting wiki content from a write that Memongo never confirmed, and retrying an ambiguous write with a new idempotency key that could duplicate the upstream event. See [Delivery intents](packages--wiki-engine--delivery-intents) for the full state machine and [Pitfalls](background--pitfalls) for the retry-safety invariants.

## Keep OKF portable and governance local

Open Knowledge Format is the portable Markdown projection of wiki content. MongoDB remains the richer internal model. Embeddings, backlinks, authorization trust tiers, and permissions do not become portable OKF authority. OKF provenance and verification fields describe content history; they do not grant MDBrain authorization. Import and export also enforce configured-root and real-path containment because a page slug eventually becomes a filesystem path. See [OKF and connectors](packages--wiki-engine--okf-and-connectors).
