# Schema and storage

Active contributors: Rom Iluz

## Purpose

`packages/wiki-engine/src/wiki-schema.ts` defines the four MongoDB collections that back the wiki engine, their `$jsonSchema` validators, standard indexes, and Atlas Search index definitions. `packages/wiki-engine/src/wiki-store.ts` owns the MongoClient lifecycle and transaction boundary. `packages/wiki-engine/src/wiki-mutation-intents.ts` records fingerprinted audit records for every page mutation.

The `wiki_pages` collection is the Layer 2 synthesis artifact in the Karpathy 3-layer model: Layer 1 is remote memory and raw sources (Memongo), Layer 2 is these LLM-synthesized pages, and Layer 3 is page-kind schemas, maintenance rules, and governance policies.

## Four collections

All collection names are prefixed with the configured `collectionPrefix` (default `mdbrain_`), so the four collections are `mdbrain_wiki_pages`, `mdbrain_wiki_revisions`, `mdbrain_wiki_mutation_intents`, and `mdbrain_memory_delivery_intents`.

| Collection | Schema constant | Purpose |
| --- | --- | --- |
| `wiki_pages` | `WIKI_PAGES_SCHEMA` | LLM-synthesized pages with claims, contradictions, questions, relationships, person cards, governance, maintenance, backlinks, and search fields |
| `wiki_revisions` | `WIKI_REVISIONS_SCHEMA` | Full-content snapshot per edit (one document per create/update/delete), mirroring MediaWiki's revision model |
| `wiki_mutation_intents` | `WIKI_MUTATION_INTENTS_SCHEMA` | Audit records fingerprinting each page mutation for replay detection |
| `memory_delivery_intents` | `MEMORY_DELIVERY_INTENTS_SCHEMA` | Durable ledger for memory delivery and wiki promotion state |

The collection helpers `wikiPagesCollection(db, prefix)`, `wikiRevisionsCollection(db, prefix)`, `wikiMutationIntentsCollection(db, prefix)`, and `memoryDeliveryIntentsCollection(db, prefix)` append the prefix to the base name.

## $jsonSchema validators

Each collection is created with a `$jsonSchema` validator, `validationLevel: "moderate"`, and `validationAction: "error"`. The `VALIDATED_WIKI_COLLECTIONS` map in `packages/wiki-engine/src/wiki-schema.ts` pairs each base name with its validator so `ensureWikiCollections` and `ensureWikiSchemaValidation` iterate one source of truth.

### wiki_pages required fields

The validator requires `kind`, `title`, `slug`, `summary`, `body`, `frontmatter`, `scope`, `scopeRef`, `trustTier`, `state`, `revision`, `validFrom`, `freshness`, `createdAt`, and `updatedAt`. Optional fields include `aliases`, `claims`, `contradictions`, `questions`, `relationships`, `personCard`, `entityId`, `okfConceptId`, `okfBundleId`, `permissions`, `provenance`, `sourceAgent`, `sourceEventIds`, `sourceReliability`, `supersedes`, `supersededBy`, `validTo`, `lastMaintainedAt`, `lastMaintenanceSource`, `maintenanceHash`, `backlinks`, `transcludes`, `embedding`, and `text`.

Enumerated fields and their allowed values:

| Field | Values |
| --- | --- |
| `kind` | `entity`, `concept`, `synthesis`, `source`, `report`, `procedure` |
| `scope` | `session`, `user`, `agent`, `workspace`, `tenant`, `global` |
| `trustTier` | `restricted`, `standard`, `admin` |
| `frontmatter.privacyTier`, `permissions.privacyTier` | `public`, `internal`, `confidential`, `restricted` |
| `claims[].status` | `active`, `superseded`, `contradicted`, `disputed` |
| `state` | `active`, `superseded`, `draft` |
| `freshness` | `fresh`, `stale`, `unknown` |
| `lastMaintenanceSource` | `git-diff`, `dreamer`, `manual`, `api` |
| `contradictions[].resolution` | `unresolved`, `newest_wins`, `authority_wins`, `human_escalation` |
| `frontmatter.status` | `draft`, `stable`, `deprecated` |

These value tuples are re-exported as `WIKI_PAGE_KIND_VALUES`, `WIKI_SCOPE_VALUES`, `WIKI_TRUST_TIER_VALUES`, `WIKI_PRIVACY_TIER_VALUES`, `WIKI_CLAIM_STATUS_VALUES`, `WIKI_PAGE_STATE_VALUES`, and `WIKI_FRESHNESS_VALUES`.

### wiki_revisions required fields

Requires `pageSlug`, `scope`, `scopeRef`, `revision`, `editKind`, `snapshot`, and `createdAt`. The `editKind` enum is `create`, `update`, `delete`. The `snapshot` field is a plain `object` — deliberately not re-validated against `WIKI_PAGES_SCHEMA` because it is a point-in-time record, not a live document.

### wiki_mutation_intents required fields

Requires `operationId`, `kind`, `pageSlug`, `scope`, `scopeRef`, `principalSubjectId`, `payloadFingerprint`, `state`, `createdAt`, and `updatedAt`. The `kind` enum is `create`, `update`, `soft-delete`, `hard-delete`, `okf-import`. The `payloadFingerprint` field is constrained to a 64-character hex string (`pattern: "^[a-f0-9]{64}$"`), which is the output length of SHA-256.

### memory_delivery_intents required fields

Requires `operationId`, `operation`, `idempotencyKey`, `payloadFingerprint`, `payload`, `principalSubjectId`, `agentId`, `scope`, `scopeRef`, `promotionPolicy`, `state`, `attempts`, `reconciliationAttempts`, `promotionAttempts`, `createdAt`, and `updatedAt`. The `operation` enum is `add` and `write-event`. The `promotionPolicy` enum is `none` and `wiki`. The `state` enum is the full `MEMORY_DELIVERY_STATES` list. The `payloadFingerprint` uses the same SHA-256 hex pattern. The `replayConflictFields` array is constrained to a fixed enum of eight field names with `minItems: 1` and `uniqueItems: true`.

## Standard indexes

`ensureWikiStandardIndexes` creates these indexes:

**wiki_pages:**
- `slug_scope_unique` — unique compound on `{ slug: 1, scope: 1, scopeRef: 1 }`, so the same slug can exist in different scopes.
- `kind`, `entityId` (sparse), `okfConceptId` (sparse), `okfBundleId` (sparse), `scope_scopeRef`, `trustTier`, `state`, `freshness`, `frontmatter.tags` (sparse), `aliases_text` (text index), `updatedAt`, `lastMaintainedAt` (sparse).

**wiki_revisions:**
- `page_revision_unique` — unique compound on `{ pageSlug: 1, scope: 1, scopeRef: 1, revision: -1 }`.

**wiki_mutation_intents:**
- `operation_id_unique` — unique on `{ operationId: 1 }`.
- `state_updatedAt` — on `{ state: 1, updatedAt: 1 }`.

**memory_delivery_intents:**
- `operation_id_unique` — unique on `{ operationId: 1 }`.
- `state_updatedAt` — on `{ state: 1, updatedAt: 1 }`.
- `scope_createdAt` — on `{ scope: 1, scopeRef: 1, createdAt: 1 }`.

## Atlas Search index definitions

`WIKI_PAGES_SEARCH_INDEX_TARGETS` defines two search indexes on `wiki_pages`, kept in the schema module as the single source of truth:

**Vector index** (`wiki_pages_vector`, type `vectorSearch`):
- One `autoEmbed` field: `path: "text"`, `model: "voyage-4-large"`, `modality: "text"`. MongoDB Atlas generates embeddings via Voyage AI automatically from the `text` field (title + summary + body, set in `normalizeInput`).
- Six `filter` fields: `kind`, `scope`, `scopeRef`, `trustTier`, `state`, `permissions.privacyTier`.

**Text index** (`wiki_pages_text`, type `search`):
- `dynamic: false` with explicit field mappings.
- `string` fields with `lucene.standard` analyzer: `title`, `summary`, `body`, `aliases`, `frontmatter.tags`.
- `token` fields for Atlas Search `equals()` operator: `kind`, `scope`, `scopeRef`, `trustTier`, `state`, `permissions.privacyTier`.

`ensureWikiSearchIndexes` lists existing search indexes and creates each target if missing. Search index management requires mongot (Atlas or Atlas Local Preview via Docker). On a plain Community Server without mongot, creation is a no-op — the catch block matches `Search Index Management service`, `not supported`, `no such command`, and similar messages, logging and skipping rather than failing.

## Collection prefix and configuration

`resolveWikiStoreConfig()` in `packages/wiki-engine/src/wiki-store.ts` reads three environment variables:

| Variable | Default | Purpose |
| --- | --- | --- |
| `MDBRAIN_WIKI_MONGODB_URI` | required (throws if absent) | MongoDB connection string |
| `MDBRAIN_WIKI_DATABASE` | `mdbrain_wiki` | Database name |
| `MDBRAIN_WIKI_COLLECTION_PREFIX` | `mdbrain_` | Prefix prepended to every collection name |

The prefix lets multiple wiki instances share one database without collisions.

## Transaction boundary

`WikiStore` is the transaction boundary. After `initialize()` connects the client and runs `ensureWikiSchema()`, `handle()` returns a `WikiDbHandle` carrying `db`, `prefix`, and the optional `client`.

`WikiStore.transaction()` wraps an operation in a MongoDB session:

```mermaid
sequenceDiagram
    participant Caller
    participant Store as WikiStore
    participant Session as ClientSession
    participant Mongo as MongoDB

    Caller->>Store: transaction(async session => ...)
    Store->>Session: startSession()
    Store->>Mongo: session.withTransaction(operation)
    Mongo-->>Store: committed or aborted
    Store->>Session: endSession()
    Store-->>Caller: result or throw
```

If `withTransaction` completes without setting `completed = true`, the store throws `"WikiStore transaction completed without a result"`. The API app uses this method to wrap page mutations, OKF imports, and delivery state transitions.

## Mutation intent fingerprinting

`packages/wiki-engine/src/wiki-mutation-intents.ts` records an audit row for every page mutation. `fingerprintWikiMutationPayload()` canonicalizes the payload before hashing:

1. Non-object values are `JSON.stringify`'d directly.
2. Arrays are recursively canonicalized element by element.
3. Object keys are sorted alphabetically, `undefined`-valued keys are dropped, and values are recursively canonicalized.
4. The resulting string is SHA-256 hashed to a 64-character hex digest.

`recordWikiMutationIntent()` inserts a document with `operationId`, `kind`, `pageSlug`, `scope`, `scopeRef`, `principalSubjectId`, the computed `payloadFingerprint`, and `state: "recorded"`. The unique `operationId` index prevents duplicate intent records. The API calls this during wiki promotion to leave durable evidence that a confirmed delivery produced a specific page mutation.

## Ensure sequence

`ensureWikiSchema(db, prefix)` runs four steps in order:

1. `ensureWikiCollections` — creates each collection with its validator if it does not exist.
2. `ensureWikiSchemaValidation` — applies `collMod` with the validator to each existing collection, silently skipping namespaces that do not exist.
3. `ensureWikiStandardIndexes` — creates all standard indexes idempotently.
4. `ensureWikiSearchIndexes` — creates vector and text search indexes if mongot is available.

## Integration points

- `apps/api/src/wiki-store-runtime.ts` constructs the `WikiStore` singleton and calls `initialize()` on startup.
- [Pages and history](packages--wiki-engine--pages-and-history) reads and writes `wiki_pages` and `wiki_revisions`.
- [Search and governance](packages--wiki-engine--search-and-governance) queries `wiki_pages` through the search indexes.
- [Delivery intents](packages--wiki-engine--delivery-intents) reads and writes `memory_delivery_intents`.
- The local MongoDB stack in `docker/mongodb/` provides mongot for search index creation during development.

## Entry points for modification

- Add a collection or change a validator in `packages/wiki-engine/src/wiki-schema.ts` — update `VALIDATED_WIKI_COLLECTIONS`, the collection helper, and the ensure functions together.
- Add a search index field in `WIKI_PAGES_SEARCH_INDEX_TARGETS` and update `ensureWikiSearchIndexes` if the creation logic needs to change.
- Change the default database or prefix in `resolveWikiStoreConfig()` in `packages/wiki-engine/src/wiki-store.ts`.
- Change the canonical JSON or hash algorithm in `packages/wiki-engine/src/wiki-mutation-intents.ts` — keep it aligned with `fingerprintMemoryDeliveryPayload` in `packages/wiki-engine/src/memory-delivery.ts`.

## Key source files

| File | Purpose |
| --- | --- |
| `packages/wiki-engine/src/wiki-schema.ts` | Four `$jsonSchema` validators, collection helpers, standard and search indexes, ensure functions |
| `packages/wiki-engine/src/wiki-store.ts` | `WikiStore` class, `resolveWikiStoreConfig`, transaction boundary |
| `packages/wiki-engine/src/wiki-mutation-intents.ts` | `recordWikiMutationIntent`, `fingerprintWikiMutationPayload`, canonical JSON |
