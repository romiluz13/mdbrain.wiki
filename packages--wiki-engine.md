# Wiki engine

Active contributors: Rom Iluz

## Purpose

`@mdbrain/wiki-engine` owns MDBrain's MongoDB-backed governed wiki. It stores LLM-synthesized pages in MongoDB, keeps full revision history, enforces scope and permission filters on every read, runs hybrid vector-and-text retrieval, detects cross-page contradictions, regenerates pages from changed sources, interchanges OKF bundles, connects external knowledge bases, and records durable memory delivery state.

The package is published as `@mdbrain/wiki-engine` at version `2.0.0`, matching the exported `WIKI_ENGINE_VERSION` constant in `packages/wiki-engine/src/index.ts`. Its only runtime dependencies are `@mdbrain/lib`, `js-yaml`, and the MongoDB driver.

The wiki engine does not own long-term memory storage. Memory requests go through the [memory bridge](packages--memory-bridge); the [API app](apps--api) decides whether a request is a memory operation, a wiki operation, or a memory write followed by wiki promotion.

## Directory layout

```text
packages/wiki-engine/
├── src/
│   ├── index.ts                      Public exports (142 symbols)
│   ├── wiki-store.ts                 MongoDB connection and transactions
│   ├── wiki-schema.ts                Collections, $jsonSchema validators, indexes
│   ├── wiki-mutation-intents.ts      Mutation audit fingerprints
│   ├── wiki-bridge.ts                Page CRUD, normalize, governance-aware reads
│   ├── wiki-renderer.ts              Markdown and HTML page rendering
│   ├── wiki-revisions.ts             Full-content revision snapshots
│   ├── wiki-transclusion.ts          {{page:slug}} inline embed resolution
│   ├── wiki-search.ts                Hybrid vector, text, and graph retrieval
│   ├── wiki-governance.ts            Scope, trust tier, and permission filters
│   ├── wiki-contradictions.ts        Cross-page contradiction and dedup gate
│   ├── wiki-backlinks.ts             Backlink recomputation
│   ├── wiki-maintenance.ts           Git-diff and Dreamer 5-phase maintenance
│   ├── okf.ts                        OKF bundle import and export
│   ├── wiki-connectors.ts            Six source connector implementations
│   ├── filesystem-containment.ts     Path traversal prevention for exports
│   ├── wiki-map-pointer.ts           AGENTS.md / CLAUDE.md wiki map injection
│   └── memory-delivery.ts            Durable delivery state machine
└── package.json
```

## Six functional areas

The engine is organized around six functional areas, each covered by its own guide page:

| Area | Modules | Guide |
| --- | --- | --- |
| Schema and storage | `wiki-store.ts`, `wiki-schema.ts`, `wiki-mutation-intents.ts` | [Schema and storage](packages--wiki-engine--schema-and-storage) |
| Pages and history | `wiki-bridge.ts`, `wiki-renderer.ts`, `wiki-revisions.ts`, `wiki-transclusion.ts` | [Pages and history](packages--wiki-engine--pages-and-history) |
| Search and governance | `wiki-search.ts`, `wiki-governance.ts` | [Search and governance](packages--wiki-engine--search-and-governance) |
| Maintenance and integrity | `wiki-maintenance.ts`, `wiki-contradictions.ts`, `wiki-backlinks.ts` | [Maintenance and integrity](packages--wiki-engine--maintenance-and-integrity) |
| OKF and connectors | `okf.ts`, `wiki-connectors.ts`, `filesystem-containment.ts`, `wiki-map-pointer.ts` | [OKF and connectors](packages--wiki-engine--okf-and-connectors) |
| Delivery intents | `memory-delivery.ts` | [Delivery intents](packages--wiki-engine--delivery-intents) |

## Key abstractions

| Abstraction | Source | Role |
| --- | --- | --- |
| `WikiStore` | `packages/wiki-engine/src/wiki-store.ts` | Owns the MongoDB client, schema initialization, handle access, and transaction sessions |
| `WikiDbHandle` | `packages/wiki-engine/src/wiki-bridge.ts` | Carries `db`, `prefix`, and optional `client` to every engine function |
| `WikiPageInput` and `WikiPageView` | `packages/wiki-engine/src/wiki-bridge.ts` | Define caller input and the embedding-free page returned to consumers |
| `GovernanceContext` | `packages/wiki-engine/src/wiki-governance.ts` | Carries scope, trust tier, identity, groups, roles, and departments for read authorization |
| `WikiSearchParams` | `packages/wiki-engine/src/wiki-search.ts` | Selects a retrieval recipe, pre-filters, reranking, and graph expansion |
| `SourceConnector` | `packages/wiki-engine/src/wiki-connectors.ts` | Defines authenticate, discover, ingest, and mapPermissions for external sources |
| `MemoryDeliveryIntent` | `packages/wiki-engine/src/memory-delivery.ts` | Records retryable memory delivery and optional wiki promotion state |
| `WIKI_ENGINE_VERSION` | `packages/wiki-engine/src/index.ts` | Package version string exported as `"2.0.0"` |

## How it works

```mermaid
graph LR
    API["apps/api"] --> Store[WikiStore]
    Store --> Schema["ensureWikiSchema"]
    Schema --> Pages[(wiki_pages)]
    Schema --> Revisions[(wiki_revisions)]
    Schema --> Intents[(wiki_mutation_intents)]
    Schema --> Delivery[(memory_delivery_intents)]
    API --> CRUD[Page CRUD]
    CRUD --> Pages
    CRUD --> Revisions
    CRUD --> Backlinks[Backlinks]
    CRUD --> Gate["Claim pipeline gate"]
    API --> Search[Hybrid search]
    Search --> Pages
    Search --> Governance[Governance filter]
    API --> Maintenance[Maintenance]
    Maintenance --> CRUD
    API --> OKF[OKF import/export]
    OKF --> CRUD
    API --> Connectors[Connectors]
    Connectors --> Maintenance
    API --> DeliveryLedger[Delivery ledger]
    DeliveryLedger --> Delivery
    DeliveryLedger --> MemoryBridge["@mdbrain/memory-bridge"]
```

`WikiStore.initialize()` connects the MongoClient and runs `ensureWikiSchema()` before exposing a handle. Page writes through `packages/wiki-engine/src/wiki-bridge.ts` normalize persisted fields, extract transclusion targets, recompute backlinks, run the claim pipeline gate (contradiction detection before dedup), and capture a revision snapshot. The API wraps externally initiated mutations and delivery transitions in MongoDB transactions.

## Connection to apps/api

The API app is the primary consumer of the wiki engine. `apps/api/src/wiki-store-runtime.ts` constructs a singleton `WikiStore` from `resolveWikiStoreConfig()`, which reads `MDBRAIN_WIKI_MONGODB_URI`, `MDBRAIN_WIKI_DATABASE` (default `mdbrain_wiki`), and `MDBRAIN_WIKI_COLLECTION_PREFIX` (default `mdbrain_`). Route handlers in `apps/api/src/routes/v1.ts` call `createWikiPage`, `getWikiPage`, `listWikiPages`, `updateWikiPage`, `deleteWikiPage`, `searchWikiPages`, and the OKF and delivery functions, passing governance context derived from the authenticated principal.

The MCP server in `apps/mcp` calls the same HTTP API rather than importing the engine directly, keeping all MongoDB access behind the API app.

## Integration points

- `apps/api/src/routes/v1.ts` maps public HTTP routes to engine functions.
- `apps/api/src/wiki-store-runtime.ts` owns the `WikiStore` singleton and transaction sessions.
- `apps/api/src/memory-delivery-runtime.ts` records intents, dispatches to the [memory bridge](packages--memory-bridge), and promotes confirmed deliveries to wiki pages.
- `packages/wiki-engine/src/index.ts` re-exports everything through the public `@mdbrain/wiki-engine` entry point.
- `@mdbrain/lib` provides `createSubsystemLogger` used across schema, search, revisions, and transclusion modules.

## Entry points for modification

Start in `packages/wiki-engine/src/index.ts` when changing the public API surface. Use `packages/wiki-engine/src/wiki-bridge.ts` for page behavior, `packages/wiki-engine/src/wiki-schema.ts` for persistence contracts, and the focused module for the area you are changing. Add colocated Vitest coverage (`*.test.ts`) before changing a public contract.

## Key source files

| File | Purpose |
| --- | --- |
| `packages/wiki-engine/src/index.ts` | Public package exports and `WIKI_ENGINE_VERSION` |
| `packages/wiki-engine/src/wiki-store.ts` | Connection, schema init, handle, and transaction owner |
| `packages/wiki-engine/src/wiki-schema.ts` | Four collections, `$jsonSchema` validators, standard and search indexes |
| `packages/wiki-engine/src/wiki-bridge.ts` | Page CRUD, `normalizeInput`, governance-aware reads |
| `packages/wiki-engine/src/wiki-search.ts` | Hybrid search aggregation pipelines |
| `packages/wiki-engine/src/wiki-governance.ts` | Scope, trust tier, and permission filters for governed reads |
| `packages/wiki-engine/src/wiki-contradictions.ts` | Contradiction detection and near-duplicate gate |
| `packages/wiki-engine/src/wiki-maintenance.ts` | Git-diff and Dreamer 5-phase maintenance |
| `packages/wiki-engine/src/okf.ts` | OKF bundle import and export |
| `packages/wiki-engine/src/wiki-connectors.ts` | Six source connectors and registry |
| `packages/wiki-engine/src/memory-delivery.ts` | Delivery state machine and wiki promotion |
