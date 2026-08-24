# Context delivery

Active contributors: Rom Iluz

## Purpose

Context delivery turns durable memory into bounded, inspectable inputs for an agent and records new conversations with replay-safe receipts. The active slate, discovery projection, and context bundle are computed by the remote Memongo runtime; this repository owns their HTTP contracts, adapters, consumers, and the durable ledger that can promote a confirmed write into the governed wiki.

See the [memory bridge package](packages--memory-bridge), the [client package](packages--client), and the [wiki engine package](packages--wiki-engine) for package boundaries. The [API](api) and [security model](security) cover the public and trust boundaries.

## Key abstractions

| Abstraction | Source | Role |
| --- | --- | --- |
| `MemoryDeliveryIntent` | `packages/wiki-engine/src/memory-delivery.ts` | Durable ledger entry tracking one write operation from recording to promotion |
| `MemoryDeliveryState` | `packages/wiki-engine/src/memory-delivery.ts` | Nine-state lifecycle for a delivery intent |
| `MemoryPromotionPolicy` | `packages/wiki-engine/src/memory-delivery.ts` | `none` or `wiki` — whether a confirmed write should create a wiki page |
| `MemoryWriteReceipt` | `apps/api/src/memory-delivery-runtime.ts` | Receipt with `eventId` and `chunkCreated` returned by Memongo |
| `MemoryWikiPromotion` | `apps/api/src/memory-delivery-runtime.ts` | Promotion plan: a deterministic key and a wiki mutation callback |
| `buildMemoryDeliveryOperationId` | `apps/api/src/memory-delivery-runtime.ts` | SHA-256-derived operation ID from principal, scope, operation, and idempotency key |

## Read surfaces

| Surface | Input focus | Output |
| --- | --- | --- |
| Active slate | Agent, scope, scope reference, item cap | Highest-salience active items plus truncation and source counts |
| Discovery projection | Projection kind, optional query and time range | A synthesized brief with sections and source evidence |
| Context bundle | Query, session, token budget, section caps, mode | Rendered prompt context plus structured sections, trust, and token metadata |

The context bundle endpoint at `POST /v1/context-bundle`, mapped by `buildContextBundle` in `packages/client/src/client.ts`, assembles token-budgeted sections. A bundle may contain active-slate, query-evidence, summary, recent-events, discovery-projection, and profile sections. It reports per-section token estimates and partial or truncated status, while top-level metadata records the token budget, paths executed, sections included, and aggregate trust. `wake-up` mode asks for a compact session-start projection; `full` mode can use the latest user query.

Discovery projections support `entity-brief`, `topic-brief`, `what-changed`, and `contradiction-report`. Entity and topic briefs require a query at the API boundary; change and contradiction projections can be driven by scope and time range.

## Trust metadata

Bundle section items carry trust beside individual evidence. The dimensions include score, confidence, exactness, freshness, contradiction state, scope match, provenance density, source diversity, and explanatory factors. Bundle-level `trustSummary` aggregates the top and average scores, confidence distribution, contradiction and stale counts, exact matches, and source diversity. This metadata lets an agent distinguish a relevant item from a usable one. The rendered string is convenient for prompt injection, while the parallel structured sections retain paths, canonical IDs, timestamps, scope, source event IDs, and trust details for inspection.

## Delivery intent state machine

```mermaid
stateDiagram-v2
    [*] --> recorded
    recorded --> delivering
    retryable --> delivering
    outcome-unknown --> delivering
    delivering --> confirmed: receipt, no promotion
    delivering --> promotion-pending: receipt, wiki promotion
    promotion-pending --> promoted: wiki transaction succeeds
    delivering --> retryable: known not applied, retryable
    delivering --> outcome-unknown: outcome uncertain
    delivering --> conflict: idempotency conflict
    delivering --> dead-letter: permanent failure
    outcome-unknown --> dead-letter: reconciliation exhausted
    retryable --> dead-letter: max delivery attempts
    promotion-pending --> dead-letter: promotion attempts exhausted
    confirmed --> [*]
    promoted --> [*]
    dead-letter --> [*]
    conflict --> [*]
```

The nine states are defined in `MEMORY_DELIVERY_STATES` in `packages/wiki-engine/src/memory-delivery.ts`: `recorded`, `delivering`, `retryable`, `outcome-unknown`, `confirmed`, `promotion-pending`, `promoted`, `dead-letter`, and `conflict`.

`recordMemoryDeliveryIntent` is the entry point. It computes a SHA-256 payload fingerprint, checks for an existing intent with the same operation ID, and either inserts a new intent or returns the stored one. If an existing intent has a different payload fingerprint, idempotency key, promotion policy, operation, principal, agent, scope, or scopeRef, it records the conflicting fields, increments `replayConflictCount`, and returns a conflict. A clean replay returns the stored intent with `replayed: true` and `conflict: false`.

`beginMemoryDelivery` transitions from `recorded`, `retryable`, or `outcome-unknown` to `delivering`. It handles stale dispatch leases: if an intent has been `delivering` for more than 30 seconds without a receipt, it is recovered to `outcome-unknown` with `DISPATCH_LEASE_EXPIRED`. After 3 reconciliation attempts in `outcome-unknown`, the intent moves to `dead-letter`. After 5 delivery attempts in `retryable`, the same thing happens.

`confirmMemoryDelivery` transitions from `delivering` to `confirmed` (no promotion) or `promotion-pending` (wiki promotion), storing the receipt and timestamp.

`failMemoryDelivery` classifies the failure: idempotency conflicts go to `conflict`, uncertain outcomes go to `outcome-unknown`, retryable errors go to `retryable`, and permanent failures go to `dead-letter`.

## Receipt-gated wiki promotion

A caller can set `promotionPolicy: "wiki"` and supply `wikiPromotion.page` on a memory write. `buildMemoryWikiPromotion` in `apps/api/src/memory-delivery-runtime.ts` validates the promotion request:

- The page must use the same scope and scopeRef as the memory event.
- The page kind must be one of the six valid kinds; title, slug, summary, and body must be non-empty.
- The trust tier must be valid and, for non-trusted-persisted contexts, must match the principal's tier unless the principal has `change-permissions`.
- OKF frontmatter with a `type` field is required.
- At least one stable claim with an ID and text is required.

Promotion cannot run until Memongo has returned a confirmed receipt. `promoteMemoryDelivery` in `packages/wiki-engine/src/memory-delivery.ts` requires `state === "promotion-pending"` and a stored receipt. The mutation callback appends the receipt's `eventId` to every promoted claim as `event` evidence and `derivedFrom` provenance, creates the wiki page via `createWikiPage`, records a wiki mutation intent, and marks the delivery `promoted`.

A deterministic promotion key (`${operationId}:wiki:${slug}:v1`) makes replay a no-op: if the intent is already `promoted` with the same key, it returns immediately. A mismatched key on a promoted intent throws `MemoryDeliveryConflictError`. `failMemoryPromotion` handles promotion failures: after 3 attempts, the intent moves to `dead-letter`.

## Bounded reconciler and idempotency

`startMemoryDeliveryReconciler` in `apps/api/src/memory-delivery-runtime.ts` runs a background loop with a configurable interval (minimum 1 second, default 5 seconds). Each tick calls `reconcileMemoryDeliveriesOnce`, which lists intents in the five reconcilable states (`recorded`, `delivering`, `retryable`, `outcome-unknown`, `promotion-pending`), checks whether each is due for reconciliation using exponential backoff, and redelivers through `deliverMemoryWrite`.

The reconciler is bounded: it processes up to 20 intents per state per tick, uses exponential retry delay capped at 60 seconds, and reports attempted, completed, and failed counts. A stale `delivering` lease (30 seconds without progress) is recovered to `outcome-unknown` so a crashed process does not leave an intent claimed forever.

Idempotency is enforced at two levels. The operation ID is a SHA-256 digest of the principal subject ID, scope, scopeRef, operation, and idempotency key, so the same write from the same caller always maps to the same ledger entry. The payload fingerprint is a separate SHA-256 over the canonicalized payload, so a replay with different content is detected and recorded as a conflict rather than silently overwriting the original.

## Integration points

- `packages/client/src/client.ts` exposes `hydrateActiveSlate`, `buildDiscoveryProjection`, `buildContextBundle`, `state`, `add`, and `writeEvent`.
- `apps/mcp/src/server.ts` exposes active-slate, discovery, bundle, unified-state, and memory-write tools. See [Agent integrations](features--agent-integrations).
- `packages/tools/src/index.ts` exposes a context-bundle AI SDK tool; its Vercel and OpenAI middleware inject the rendered bundle automatically.
- `apps/api/src/server.ts` starts the background delivery reconciler.
- [Governed wiki](features--governed-wiki) explains how promoted claims are checked, stored, and governed after the wiki transaction.

## Entry points for modification

Change the public context input and output types in `packages/client/src/types.ts` and `packages/client/src/client.ts`, then keep `packages/memory-bridge/src/mdbrain-bridge.ts`, `packages/memory-bridge/src/memongo-gateway-contract.ts`, `apps/api/src/routes/v1.ts`, and `apps/api/src/openapi-spec.ts` aligned. Change durable write semantics in `packages/wiki-engine/src/memory-delivery.ts`; change dispatch, reconciliation, or promotion orchestration in `apps/api/src/memory-delivery-runtime.ts`.

## Key source files

| File | Purpose |
| --- | --- |
| `packages/wiki-engine/src/memory-delivery.ts` | Delivery-intent state machine, ledger persistence, and promotion enforcement |
| `apps/api/src/memory-delivery-runtime.ts` | Orchestrates dispatch, receipt, promotion, reconciliation, and idempotency |
| `apps/api/src/server.ts` | Starts the background delivery reconciler |
| `packages/memory-bridge/src/mdbrain-bridge.ts` | Forwards context-delivery operations to Memongo |
| `packages/memory-bridge/src/memongo-gateway-contract.ts` | Validates remote context and receipt envelopes |
| `packages/client/src/client.ts` | Publishes typed context, trust, and delivery response models |
| `packages/client/src/types.ts` | Publishes context request and wiki-promotion input types |
| `apps/api/src/routes/v1.ts` | Validates context requests and requires idempotency on writes |
