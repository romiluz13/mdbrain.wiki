# Data models

MDBrain's data contracts span MongoDB wiki records, the remote memory boundary, and client-facing request and response types. This page summarizes the principal shapes; use the named TypeScript source and MongoDB validator for field-level changes.

## Collections

`packages/wiki-engine/src/wiki-schema.ts` defines four MongoDB collections, each prefixed with `MDBRAIN_WIKI_COLLECTION_PREFIX` (default `mdbrain_`). All collections use `$jsonSchema` validators with `validationLevel: "moderate"` and `validationAction: "error"`.

| Collection | Purpose | Key index |
| --- | --- | --- |
| `wiki_pages` | Current wiki page documents (Layer 2 synthesis) | Unique compound: `{ slug, scope, scopeRef }` |
| `wiki_revisions` | Full-content snapshots, one per edit | Unique compound: `{ pageSlug, scope, scopeRef, revision }` |
| `wiki_mutation_intents` | Audit trail of authorized write intents | Unique: `{ operationId }` |
| `memory_delivery_intents` | Outbox-style durable delivery and promotion state machine | Unique: `{ operationId }` |

`ensureWikiSchema` in `packages/wiki-engine/src/wiki-schema.ts` creates collections, applies validators, creates standard indexes, and creates search indexes in one idempotent call.

## wiki_pages document

The `WIKI_PAGES_SCHEMA` validator requires the core identity, content, scope, trust, lifecycle, and timestamp fields. Optional fields are listed but not required.

### Identity and content

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `kind` | enum | Yes | Page kind: `entity`, `concept`, `synthesis`, `source`, `report`, `procedure`. |
| `title` | string | Yes | Display title. |
| `slug` | string | Yes | URL-safe ID, unique per scope. Maps to the OKF conceptId. |
| `aliases` | array\<string\> | No | Alternate names for text-index lookup. |
| `summary` | string | Yes | One-paragraph dense summary. |
| `body` | string | Yes | Full markdown body, browsable by humans and agents. |
| `frontmatter` | object | Yes | OKF frontmatter. Requires `type`; supports `title`, `description`, `resource`, `tags`, `timestamp`, `entityTypes`, `privacyTier`, `migratedFrom`, `status` (draft, stable, deprecated), `generated`, `verified`, `stale_after`, and `sources`. |
| `entityId` | string | No | Graph backbone node reference. |
| `okfConceptId` | string | No | File path in the OKF bundle (e.g., `tables/users`). |
| `okfBundleId` | string | No | OKF bundle identifier. |

### Claims

Each entry in the `claims` array carries governance metadata modeled on openclaw `WikiClaim` and arXiv provenance.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | Yes | Claim identifier. |
| `text` | string | Yes | Claim statement. |
| `status` | enum | Yes | `active`, `superseded`, `contradicted`, or `disputed`. |
| `confidence` | number (0–1) | No | Confidence score. |
| `evidence` | array | No | Evidence entries. Each requires `kind` (`file`, `url`, `event`, `api`, `manual`, `agent`) and `sourceId`; supports `path`, `lines`, `weight`, `confidence`, `privacyTier`, and `note`. |
| `writerAgent` | object | No | Agent that wrote the claim. Requires `id` and `name`; optional `runId`. |
| `derivedFrom` | array\<string\> | No | Provenance chain of source claim or event IDs. |
| `supersedesClaimId` | string | No | Temporal supersession link. |
| `validFrom` | date | No | Claim validity start. |
| `validTo` | date | No | Claim validity end. |
| `updatedAt` | date | Yes | Last update timestamp. |
| `sourceMemId` | string | No | Migration provenance from a structured memory entry. |

### Knowledge graph

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `questions` | array | No | Open questions. Each requires `id`, `text`, `status` (`open`, `answered`), and `createdAt`; optional `answeredByClaimId`. |
| `relationships` | array | No | Cross-page links. Each requires `targetPageSlug`, `targetTitle`, and `kind` (e.g., `works_at`, `uses`, `depends_on`); optional `weight`, `confidence`, `evidenceKind`, `privacyTier`. |
| `personCard` | object \| null | No | Person entity card. Supports `canonicalId`, `handles`, `socials`, `emails`, `timezone`, `lane`, `askFor`, `avoidAskingFor`, `bestUsedFor`, `notEnoughFor`. |
| `contradictions` | array | No | Cross-page contradiction records. Each requires `id`, `claimIds` (min 2), `detectedAt`, and `resolution` (`unresolved`, `newest_wins`, `authority_wins`, `human_escalation`); optional `resolvedBy`, `resolvedAt`, `note`. |
| `backlinks` | array | No | Auto-generated inbound links. Each requires `sourcePageSlug` and `sourceTitle`; optional `context`. |
| `transcludes` | array\<string\> | No | Auto-computed slugs embedded via `{{page:slug}}` markers in the body. |

### Governance

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `scope` | enum | Yes | `session`, `user`, `agent`, `workspace`, `tenant`, or `global`. |
| `scopeRef` | string | Yes | Resolved concrete namespace for the scope. |
| `trustTier` | enum | Yes | `restricted`, `standard`, or `admin`. |
| `permissions` | object | No | Access control. Supports `allowedSubjects`, `allowedGroups`, `allowedRoles`, `allowedDepartments`, and `privacyTier` (`public`, `internal`, `confidential`, `restricted`). |

### Lifecycle and maintenance

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `state` | enum | Yes | `active`, `superseded`, or `draft`. |
| `revision` | number (min 1) | Yes | Monotonic revision counter. New pages start at 1. |
| `validFrom` | date | Yes | Page validity start. |
| `validTo` | date | No | Page validity end. Set on soft deletion. |
| `freshness` | enum | Yes | `fresh`, `stale`, or `unknown`. |
| `maintenanceHash` | string | No | Content hash for git-diff detection. |
| `lastMaintainedAt` | date | No | Last maintenance timestamp. |
| `lastMaintenanceSource` | enum | No | `git-diff`, `dreamer`, `manual`, or `api`. |
| `supersedes` | string | No | Page ID this page supersedes. |
| `supersededBy` | string | No | Page ID that supersedes this one. |
| `createdAt` | date | Yes | Creation timestamp. |
| `updatedAt` | date | Yes | Last update timestamp. |

### Provenance and retrieval

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `provenance` | object | No | Free-form provenance record. |
| `sourceAgent` | object | No | Agent that sourced the page. Requires `id` and `name`; optional `runId`. |
| `sourceEventIds` | array\<string\> | No | Source event identifiers. |
| `sourceReliability` | number (0–1) | No | Source reliability score. |
| `embedding` | array | No | Vector embedding, auto-generated by Atlas via Voyage AI. |
| `text` | string | No | Concatenated title + summary + body for Atlas auto-embedding. |

## wiki_revisions snapshot

The `WIKI_REVISIONS_SCHEMA` stores a full-content snapshot for every create, update, and delete edit. This mirrors MediaWiki's "every edit is a revision" model rather than storing only current state plus a diff.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `pageSlug` | string | Yes | Slug of the page this revision belongs to. |
| `scope` | enum | Yes | Same scope vocabulary as wiki_pages. |
| `scopeRef` | string | Yes | Resolved scope namespace. |
| `revision` | number (min 1) | Yes | Revision number. Matches the page's `revision` at the time of the edit. |
| `editKind` | enum | Yes | `create`, `update`, or `delete`. |
| `editor` | object | No | Editor identity. Supports `id`, `name`, and `runId`. |
| `snapshot` | object | Yes | Full page state as of this revision. Deliberately not re-validated against `WIKI_PAGES_SCHEMA` since it is a point-in-time snapshot. |
| `createdAt` | date | Yes | Snapshot timestamp. |

## wiki_mutation_intents

The `WIKI_MUTATION_INTENTS_SCHEMA` records authorized write intents for audit.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `operationId` | string | Yes | Unique operation identifier. |
| `kind` | enum | Yes | `create`, `update`, `soft-delete`, `hard-delete`, or `okf-import`. |
| `pageSlug` | string | Yes | Target page slug. |
| `scope` | enum | Yes | Scope vocabulary. |
| `scopeRef` | string | Yes | Resolved scope namespace. |
| `principalSubjectId` | string | Yes | Authenticated principal who initiated the write. |
| `payloadFingerprint` | string | Yes | SHA-256 hash of the request payload. Pattern: `^[a-f0-9]{64}$`. |
| `state` | enum | Yes | Currently `recorded`. |
| `createdAt` | date | Yes | Creation timestamp. |
| `updatedAt` | date | Yes | Last update timestamp. |

## memory_delivery_intents

The `MEMORY_DELIVERY_INTENTS_SCHEMA` drives the durable delivery state machine. Memory writes that request wiki promotion use this outbox-like record to track dispatch, confirmation, and promotion.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `operationId` | string | Yes | Unique operation identifier. |
| `operation` | enum | Yes | `add` or `write-event`. |
| `idempotencyKey` | string | Yes | Idempotency key for the Memongo request. |
| `payloadFingerprint` | string | Yes | SHA-256 hash. Pattern: `^[a-f0-9]{64}$`. |
| `payload` | object | Yes | Original request payload. |
| `principalSubjectId` | string | Yes | Authenticated principal. |
| `agentId` | string | Yes | Agent identity. |
| `scope` | enum | Yes | Scope vocabulary. |
| `scopeRef` | string | Yes | Resolved scope namespace. |
| `promotionPolicy` | enum | Yes | `none` or `wiki`. |
| `state` | enum | Yes | `recorded`, `delivering`, `retryable`, `outcome-unknown`, `confirmed`, `promotion-pending`, `promoted`, `dead-letter`, or `conflict`. |
| `attempts` | number (min 0) | Yes | Delivery attempt count. |
| `reconciliationAttempts` | number (min 0) | Yes | Reconciler-driven attempt count. |
| `promotionAttempts` | number (min 0) | Yes | Wiki promotion attempt count. |
| `receipt` | object | No | Memongo delivery receipt. |
| `promotionKey` | string | No | Wiki promotion transaction key. |
| `lastErrorCode` | string | No | Last error code from delivery or promotion. |
| `dispatchStartedAt` | date | No | Dispatch start timestamp. |
| `confirmedAt` | date | No | Memory receipt confirmation timestamp. |
| `promotedAt` | date | No | Wiki promotion completion timestamp. |
| `replayConflictCount` | number (min 1) | No | Count of replay conflicts detected. |
| `replayConflictFields` | array | No | Fields that conflicted on replay. Values from: `payloadFingerprint`, `idempotencyKey`, `promotionPolicy`, `operation`, `principalSubjectId`, `agentId`, `scope`, `scopeRef`. |
| `lastReplayConflictAt` | date | No | Last replay conflict timestamp. |
| `createdAt` | date | Yes | Creation timestamp. |
| `updatedAt` | date | Yes | Last update timestamp. |

The reconciler in `apps/api/src/memory-delivery-runtime.ts` retries eligible intents with the original idempotency key. Wiki promotion occurs only after a memory receipt confirms delivery.

## Memory contract types

`packages/memory-bridge/src/memory-contract-types.ts` defines the types exchanged across the Memongo HTTP boundary.

### Stable handles

Every `MemoryStableHandle` contains `id`, `agentId`, `scope`, `scopeRef`, `revision`, lifecycle `state`, and optional `validFrom`, `validTo`, `updatedAt`. A family discriminator splits into two variants:

| Family | Discriminator data |
| --- | --- |
| `structured` | `{ type: string, key: string }` |
| `procedure` | `{ procedureId: string }` |

### Lifecycle entries

`MemoryLifecycleItem` pairs a handle with family-specific data:

| Family | Data fields |
| --- | --- |
| `structured` | `StructuredMemoryEntry` minus partition fields. The entry's `type` union spans `decision`, `preference`, `person`, `todo`, `fact`, `project`, `architecture`, `contact`, `milestone`, `problem`, `emotional`, `identity`, `instruction`, and `custom`. It carries `key`, `value`, optional `context`, `confidence`, `source`, `tags`, `salience` (critical, high, normal, low), `temporalScope` (ongoing, bounded, permanent, transient), `provenance`, `sourceEventIds`, `sourceReliability`, `sourceAgent`, `reviewAt`, `lastConfirmedAt`, and an optional `artifact`. |
| `procedure` | `ProcedureEntry` minus partition fields. Contains `procedureId`, `name`, `steps`, optional `intentTags`, `triggerQueries`, `successSignals`, `confidence`, `provenance`, `sourceEventIds`, and `sourceAgent`. Lifecycle responses may add `successCount`, `failCount`, `lastSuccessAt`, and `lastFailureAt`. |

### Memory artifacts

`MemoryArtifact` represents a reusable code or config artifact attached to a structured memory entry. Its `type` is `solution`, `formula`, `command`, `config`, or `snippet`, with a `title` and `content`.

### Lifecycle state

`MemoryLifecycleState` is `active`, `invalidated`, or `conflicted`. This is separate from wiki page state (`active`, `superseded`, `draft`).

`MemoryLifecycleHistoryEntry` extends `MemoryLifecycleItem` with `historyKind` (`revision` or `current`) and optional `supersededAt`.

## Client-facing types

`packages/client/src/types.ts` defines the request and response shapes consumed by `@mdbrain/client`, `apps/mcp`, `apps/web`, and external applications. These types mirror the memory contract types but use string dates instead of `Date` objects.

### Memory operations

`MdbrainAddInput` is the primary write request. It requires `content` and `idempotencyKey`, and optionally carries `agentId`, `sessionId`, `scope`, `scopeRef`, `promotionPolicy` (`none` or `wiki`), `entityContext`, `customId`, `metadata`, and a `wikiPromotion` payload.

`MdbrainSearchInput` requires `query` and optionally carries `limit`, `agentId`, `minScore`, `sessionKey`, `scope`, and `scopeRef`.

`SearchConfig` tunes retrieval behavior with a `recipe` (`fast`, `hybrid`, `deep`, `temporal`, `chain-of-thought`), `recallProfile` (`latency`, `balanced`, `proof`), `maxResults`, `searchMode` (`auto`, `direct`, `agentic`), `maxPasses`, `sourcePreference`, `timeRange`, `fusionMethod`, `hybridMode`, and other knobs.

### Wiki promotion

`MdbrainWikiPromotion` carries a `page` object with `kind`, `title`, `slug`, `summary`, `body`, `frontmatter` (requiring `type`), `claims`, `scope`, `scopeRef`, `trustTier`, and optional `permissions`. The claim shape in the client type is simpler than the MongoDB validator: each claim has `id`, `text`, optional `confidence`, `evidence`, and `derivedFrom`.

### Lifecycle mirrors

The client re-exports lifecycle types with a `Mdbrain` prefix and string dates: `MdbrainStableHandle`, `MdbrainLifecycleItem`, `MdbrainLifecycleStructuredData`, `MdbrainLifecycleProcedureData`, `MdbrainLifecycleState`, `MdbrainLifecycleFamily`, and `MdbrainLifecycleHistoryKind`.

## See also

- [Configuration](reference--configuration) for the variables that configure these collections and services.
- [Architecture](overview--architecture) for how data flows through the system.
- [Packages](packages) for where each type is defined and consumed.
- [Security](security) for governance and trust-tier enforcement.
