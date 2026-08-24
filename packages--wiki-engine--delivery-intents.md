# Delivery intents

Active contributors: Rom Iluz

## Purpose

`packages/wiki-engine/src/memory-delivery.ts` owns the durable ledger and state machine for memory delivery. It records each memory write as an intent, tracks dispatch through a receipt-gated state machine, and optionally promotes confirmed deliveries to wiki pages. This makes memory writes recoverable across transient errors, ambiguous outcomes, and process restarts.

The ledger is stored with MDBrain-owned wiki data in `memory_delivery_intents`, but the memory payload is delivered through the [memory bridge](packages--memory-bridge). The API app's `apps/api/src/memory-delivery-runtime.ts` performs the actual Memongo dispatch, retries, and wiki promotion.

## Key abstractions

| Abstraction | Source | Role |
| --- | --- | --- |
| `MemoryDeliveryIntent` | `packages/wiki-engine/src/memory-delivery.ts` | Full stored record with state, counters, receipt, and conflict tracking |
| `MemoryDeliveryIntentInput` | `packages/wiki-engine/src/memory-delivery.ts` | Caller-supplied fields for recording an intent |
| `MemoryDeliveryState` | `packages/wiki-engine/src/memory-delivery.ts` | One of nine states in `MEMORY_DELIVERY_STATES` |
| `MemoryPromotionPolicy` | `packages/wiki-engine/src/memory-delivery.ts` | `"none"` (delivery only) or `"wiki"` (delivery then wiki promotion) |
| `MemoryDeliveryConflictError` | `packages/wiki-engine/src/memory-delivery.ts` | Thrown when a repeated promotion uses a different promotion key |
| `MemoryDeliveryStateError` | `packages/wiki-engine/src/memory-delivery.ts` | Thrown on illegal state transitions or lost atomic claims |

## Delivery state machine

`MEMORY_DELIVERY_STATES` defines nine states:

```mermaid
stateDiagram-v2
    [*] --> recorded
    recorded --> delivering
    retryable --> delivering
    outcome-unknown --> delivering
    delivering --> retryable: known not applied, retryable
    delivering --> outcome-unknown: result unknown
    delivering --> dead-letter: permanent failure
    delivering --> conflict: idempotency conflict
    delivering --> confirmed: receipt, no promotion
    delivering --> promotion-pending: receipt, wiki promotion
    promotion-pending --> promoted: transactional wiki mutation
    promotion-pending --> promotion-pending: retryable promotion failure
    promotion-pending --> dead-letter: promotion limit
    retryable --> dead-letter: delivery limit
    outcome-unknown --> dead-letter: reconciliation limit
```

The code uses hyphenated state values (`outcome-unknown`, `promotion-pending`); the underscore characters in the diagram are Mermaid state identifiers.

## Intent recording and replay detection

`recordMemoryDeliveryIntent(handle, params, session)` is the entry point. It fingerprints the payload with `fingerprintMemoryDeliveryPayload`, which uses the same canonical JSON + SHA-256 pattern as `fingerprintWikiMutationPayload` — sorted keys, `undefined` values dropped, arrays preserved in order.

If an intent with the same `operationId` already exists:

- Each identity field is compared: `payloadFingerprint`, `idempotencyKey`, `promotionPolicy`, `operation`, `principalSubjectId`, `agentId`, `scope`, `scopeRef`.
- Mismatched fields are collected into `replayConflictFields`. If any are found, `replayConflictCount` is incremented, the conflicting fields are added to `replayConflictFields` via `$addToSet`, `lastReplayConflictAt` is set, and the result returns `replayed: true, conflict: true`.
- If all fields match, the existing intent is returned with `replayed: true, conflict: false` — a safe replay.

If no existing intent is found, a new one is inserted with `state: "recorded"`, all attempt counters at zero, and timestamps set to now.

## Dispatch

`beginMemoryDelivery(handle, operationId, session, maxReconciliationAttempts?, staleDispatchMs?, maxDeliveryAttempts?)` claims work for dispatch with an atomic state predicate:

- `delivering` state with a recent `dispatchStartedAt` (within `staleDispatchMs`, default 30 seconds) rejects another claimant with `"delivery intent is already claimed"`.
- A stale `delivering` lease transitions to `outcome-unknown` with `lastErrorCode: "DISPATCH_LEASE_EXPIRED"`, then continues processing.
- `outcome-unknown` with `reconciliationAttempts` at or above the limit (default 3) transitions to `dead-letter`.
- `retryable` with `attempts` at or above the delivery limit (default 5) transitions to `dead-letter`.
- Only `recorded`, `retryable`, and `outcome-unknown` can start delivery; any other state throws `MemoryDeliveryStateError`.
- The atomic `findOneAndUpdate` with `{ operationId, state: current.state }` prevents two workers from claiming the same intent. If the update matches nothing, the error is `"delivery intent is already claimed"`.

`confirmMemoryDelivery(handle, operationId, receipt, session)` stores the receipt and transitions from `delivering`:

- If `promotionPolicy` is `"wiki"`, the state becomes `promotion-pending`.
- If `promotionPolicy` is `"none"`, the state becomes `confirmed`.
- Already confirmed, promotion-pending, or promoted intents are returned as-is (idempotent confirmation).
- Confirming from any state other than `delivering` throws `MemoryDeliveryStateError`.

`failMemoryDelivery(handle, operationId, failure, session)` maps failure knowledge to the next state:

| Failure condition | Next state |
| --- | --- |
| `code === "IDEMPOTENCY_CONFLICT"` | `conflict` |
| `outcome === "unknown"` | `outcome-unknown` |
| `retryable === true` | `retryable` |
| `retryable === false` (permanent) | `dead-letter` |

## Receipt-gated promotion

`promoteMemoryDelivery(handle, operationId, promotionKey, mutateWiki, session)` performs the wiki mutation only after a confirmed receipt:

- If already `promoted` with the same `promotionKey`, returns the existing intent (idempotent).
- If already `promoted` with a different `promotionKey`, throws `MemoryDeliveryConflictError`.
- Requires `state === "promotion-pending"` and a non-null `receipt`; otherwise throws `MemoryDeliveryStateError`.
- Calls `mutateWiki(handle, intent, session)` — the caller's transactional wiki mutation (typically `createWikiPage` or `updateWikiPage` plus `recordWikiMutationIntent`).
- Atomically transitions to `promoted` with `promotionKey` and `promotedAt` via `findOneAndUpdate` with `{ operationId, state: "promotion-pending" }`.

`failMemoryPromotion(handle, operationId, errorCode, session, maxPromotionAttempts?)` handles promotion failures:

- Increments `promotionAttempts`. If it reaches the limit (default 3), transitions to `dead-letter`.
- Otherwise stays in `promotion-pending` for another retry.
- Can only fail from `promotion-pending`; any other state throws `MemoryDeliveryStateError`.

## Reconciliation and idempotency

The state machine's design makes reconciliation safe despite the remote HTTP dispatch being outside the MongoDB transaction:

- The `idempotencyKey` stored on the intent is replayed on every dispatch attempt, so Memongo deduplicates the write.
- `outcome-unknown` means the dispatch may or may not have been applied — the reconciler re-dispatches with the same idempotency key, and Memongo's own idempotency ensures at-most-once application.
- `reconciliationAttempts` bounds the number of times an `outcome-unknown` intent is retried before dead-lettering.
- `attempts` bounds the total delivery attempts for `retryable` intents.
- The API app's `reconcileMemoryDeliveriesOnce` lists intents in `recorded`, `delivering`, `retryable`, `outcome-unknown`, and `promotion-pending`, applies bounded exponential delay, reconstructs the original dispatch, and retries. `startMemoryDeliveryReconciler` runs that pass on an unref'd timer with a minimum one-second interval.

## Listing

`listMemoryDeliveryIntents(handle, options)` returns full stored records filtered by optional `state`, `scope`, and `scopeRef`, sorted by `updatedAt` descending, with `limit` capped between 1 and 200 (default 50). The API's administrative list route strips sensitive fields (payload, idempotency key, payload fingerprint, principal subject) before responding.

## How it works

```mermaid
sequenceDiagram
    participant API
    participant Ledger as memory-delivery.ts
    participant Mongo as memory_delivery_intents
    participant Bridge as memory bridge
    participant Wiki as wiki-bridge.ts

    API->>Ledger: recordMemoryDeliveryIntent
    Ledger->>Mongo: insert or detect replay
    API->>Ledger: beginMemoryDelivery
    Ledger->>Mongo: atomic state -> delivering
    API->>Bridge: dispatch (outside transaction)
    Bridge-->>API: receipt or failure
    alt Success with promotion
        API->>Ledger: confirmMemoryDelivery (receipt)
        Ledger->>Mongo: state -> promotion-pending
        API->>Ledger: promoteMemoryDelivery
        Ledger->>Wiki: mutateWiki (create/update page)
        Ledger->>Mongo: state -> promoted
    else Success without promotion
        API->>Ledger: confirmMemoryDelivery (receipt)
        Ledger->>Mongo: state -> confirmed
    else Failure
        API->>Ledger: failMemoryDelivery
        Ledger->>Mongo: state -> retryable/outcome-unknown/dead-letter/conflict
    end
```

## Integration points

- `apps/api/src/memory-delivery-runtime.ts` owns operation ID generation, dispatch, failure classification, promotion construction, and reconciler scheduling.
- `apps/api/src/routes/v1.ts` exposes memory write and administrative delivery list routes.
- [Schema and storage](packages--wiki-engine--schema-and-storage) defines the `memory_delivery_intents` collection validator and indexes.
- [Pages and history](packages--wiki-engine--pages-and-history) provides `createWikiPage` and `updateWikiPage` used in the `mutateWiki` callback.
- `packages/wiki-engine/src/wiki-mutation-intents.ts` records the audit evidence during wiki promotion.
- The [memory bridge](packages--memory-bridge) provides `mdbrainBridgeAdd` and `mdbrainBridgeWriteConversationEvent` for remote dispatch.

## Entry points for modification

- Change state transitions, replay comparison, or attempt limits in `packages/wiki-engine/src/memory-delivery.ts`.
- Change operation ID generation, failure classification, dispatch reconstruction, or promotion validation in `apps/api/src/memory-delivery-runtime.ts`.
- Keep remote dispatch outside MongoDB transactions and retain the original idempotency key for every retry.
- Keep `fingerprintMemoryDeliveryPayload` aligned with `fingerprintWikiMutationPayload` in `packages/wiki-engine/src/wiki-mutation-intents.ts`.

## Key source files

| File | Purpose |
| --- | --- |
| `packages/wiki-engine/src/memory-delivery.ts` | `MEMORY_DELIVERY_STATES`, `recordMemoryDeliveryIntent`, `beginMemoryDelivery`, `confirmMemoryDelivery`, `failMemoryDelivery`, `promoteMemoryDelivery`, `failMemoryPromotion`, `listMemoryDeliveryIntents`, `fingerprintMemoryDeliveryPayload` |
| `packages/wiki-engine/src/wiki-schema.ts` | `MEMORY_DELIVERY_INTENTS_SCHEMA` validator and `memoryDeliveryIntentsCollection` helper |
| `packages/wiki-engine/src/wiki-mutation-intents.ts` | `recordWikiMutationIntent` and `fingerprintWikiMutationPayload` for promotion audit |
| `apps/api/src/memory-delivery-runtime.ts` | Dispatch, promotion construction, and reconciler (API app) |
| `apps/api/src/routes/v1.ts` | Memory write and administrative delivery routes (API app) |
