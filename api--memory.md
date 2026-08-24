# Memory endpoints

The memory API writes conversation events, retrieves evidence across memory families, manages revision-aware structured memories and procedures, and assembles prompt-ready context. All handlers live in `apps/api/src/routes/v1.ts` and delegate to `@mdbrain/memory-bridge` rather than touching Memongo storage directly.

## Retrieval endpoints

| Method and path | Purpose | Key parameters |
| --- | --- | --- |
| `POST /v1/search` | General scoped memory search | `query` (required), `agentId`, `limit`, `minScore`, `sessionKey`, `scope`, `scopeRef`. Aliases: `q` for `query`, `maxResults` for `limit`, `containerTag` for `sessionKey` |
| `POST /v1/search-kb` | Search imported reference documents | `query` (required), `agentId`, `limit`, `minScore`, `filter.tags`, `filter.category`, `filter.source` |
| `POST /v1/search-detailed` | Advanced multi-source retrieval with diagnostics | `query` (required), `searchMode` (`auto`/`direct`/`agentic`), `sourcePreference`, `timeRange`, `needExactEvidence`, `maxPasses`, `returnPlan`, `searchConfig.recipe` (`fast`/`hybrid`/`deep`/`temporal`/`chain-of-thought`), family-specific scopes (`conversationScope`, `structuredScope`, `referenceScope`, `proceduralScope`), `searchConfig.recallProfile` |
| `POST /v1/recall-conversation` | Recall canonical conversation events by query or filters | `query`, `sessionId`, `roles` (`user`/`assistant`/`system`/`tool`), `startTime`, `endTime`, `timezone`, `includeToolMessages`, `limit` (max 200) |

`/v1/search` returns `{ results }` with ranked snippets. `/v1/search-detailed` adds pass, rejection, relaxation, fusion, trust, and optional plan metadata to the response. Use the simpler search when ranked snippets are enough; use detailed search when the caller needs provenance, trust factors, or execution diagnostics. See [hybrid retrieval](features--hybrid-retrieval) for the retrieval model.

Conversation recall can run without a query for filter-only retrieval. Date-only boundaries use the supplied IANA timezone; exact timestamps should be ISO 8601. Tool messages are excluded by default unless `includeToolMessages` is true.

## Conversation and direct writes

| Method and path | Purpose | Key parameters |
| --- | --- | --- |
| `POST /v1/add` | Append a user message to memory | `content` (required), `Idempotency-Key` header (required), `agentId`, `sessionId`, `metadata`, `scope`, `scopeRef`, `promotionPolicy` (`none`/`wiki`), `wikiPromotion` |
| `POST /v1/write-event` | Write a `user`, `assistant`, `system`, or `tool` event | `role` (required), `body` (required), `Idempotency-Key` header (required), `agentId`, `sessionId`, `timestamp`, `metadata`, `scope`, `scopeRef`, `promotionPolicy`, `wikiPromotion` |
| `POST /v1/extract` | Schedule extraction from a canonical event ID | `eventId` (required), `agentId`. Returns `202` |
| `POST /v1/write-structured` | Upsert a structured-memory entry | `entry` (required object), `agentId` |
| `POST /v1/write-procedure` | Upsert a procedural-memory entry | `entry` (required object), `agentId` |

`/v1/add` and `/v1/write-event` use durable delivery intents in `apps/api/src/memory-delivery-runtime.ts`. A successful response means the delivery receipt was confirmed. Reusing an idempotency key with a different payload returns `409 IDEMPOTENCY_CONFLICT`; an uncertain or retryable delivery returns `503 MEMORY_DELIVERY_PENDING` for later reconciliation.

Both endpoints resolve omitted values to agent ID `default`, scope `agent`, and scope reference equal to the agent ID. A request may set `promotionPolicy: "wiki"` and provide a complete `wikiPromotion` page with at least one claim; promotion is gated on the memory receipt rather than racing the memory write. The default policy is `none`.

Direct structured and procedure writes are unkeyed upserts. Automatic extraction is not implied by `write-event`; call `/v1/extract` separately when extraction must be scheduled.

## Stable lifecycle handles

Structured memories and procedures return stable handles carrying the family, canonical ID, agent, scope, scope reference, revision, lifecycle state, and family identity. Structured handles identify a `type` and `key`; procedure handles identify a `procedureId`. Callers should pass back the full handle returned by the API rather than reconstructing it.

| Method and path | Purpose | Key parameters |
| --- | --- | --- |
| `POST /v1/lifecycle/get` | Fetch the current structured memory or procedure for a handle | `handle` (required) |
| `POST /v1/lifecycle/update` | Apply a family-specific patch, create a new revision, and preserve the old one | `handle` (required), `patch` (required, shape depends on handle family) |
| `POST /v1/lifecycle/delete` | Invalidate the current item and preserve history (not a hard delete) | `handle` (required), `invalidatedBy` (optional object). Requires `hard-delete` capability |
| `POST /v1/lifecycle/history` | Return current and superseded revisions in lifecycle order | `handle` (required), `limit` (1–200) |

Structured patches cover the memory value and context, confidence and source, tags and salience, temporal fields, provenance, source events, source-agent identity, and optional artifacts. Procedure patches cover the procedure name, intent and trigger metadata, steps, success signals, confidence, and provenance. The handle family determines which patch shape is valid.

The API returns `404 NOT_FOUND` when no current item or history exists. Updates and invalidations are not automatically retried by `@mdbrain/client` because these mutations do not carry required idempotency keys. Lifecycle types in `packages/client/src/types.ts` model wire dates as strings.

## Feedback and procedure outcomes

| Method and path | Purpose | Key parameters |
| --- | --- | --- |
| `POST /v1/procedures/outcome` | Record success or failure against a procedure handle | `handle` (required, must be procedure family), `success` (required boolean), `note` (optional), `actorRole` (`user`/`assistant`/`system`) |
| `POST /v1/memory/feedback` | Apply feedback to a structured-memory handle | `handle` (required, must be structured family), `signal` (required: `confirm`/`correct`/`irrelevant`), `patch` (required for `correct`), `invalidatedBy` (optional for `irrelevant`), `note`, `actorRole` |

`confirm` reinforces the current memory. `correct` requires a valid structured patch and goes through the same revision-preserving update path. `irrelevant` invalidates the current memory and may include `invalidatedBy` provenance. Procedure outcomes update the canonical procedure's success or failure record rather than creating a detached event.

## Context and state endpoints

| Method and path | Purpose | Key parameters |
| --- | --- | --- |
| `POST /v1/profile` | Synthesize preferences, decisions, facts, todos, top entities, recent episodes, and activity patterns | `agentId`, `scope`, `scopeRef`, `maxEntities`, `maxEpisodes`, `maxPerType`, `activityWindowMs` |
| `POST /v1/hydrate-active-slate` | Return a small high-salience active-memory set for the current turn | `agentId`, `scope`, `scopeRef`, `maxItems` (capped at 6) |
| `POST /v1/discovery-projection` | Build an entity-brief, topic-brief, what-changed, or contradiction-report | `kind` (required), `query` (required for entity-brief and topic-brief), `agentId`, `scope`, `scopeRef`, `maxItems`, `timeRange` |
| `POST /v1/context-bundle` | Build rendered, token-budgeted context from active memory, evidence, summaries, events, discovery, and profile | `query`, `agentId`, `scope`, `scopeRef`, `sessionId`, `tokenBudget`, `maxActiveItems`, `maxEvidenceItems`, `maxRecentEvents`, `includeDiscoveryProjection`, `discoveryKind`, `includeProfile`, `timeRange`, `mode` (`full`/`wake-up`) |
| `GET /v1/state` | Return profile, labeled memory blocks, and a context bundle as one unified state | `agentId`, `scope`, `scopeRef` (query parameters) |

`/v1/context-bundle` with `mode: "wake-up"` produces a compact session-start projection and skips query evidence. Omitted or `full` mode builds the normal bundle. Responses report token estimates, truncation, partial results, executed paths, and included sections. The feature flow is documented in [context delivery](features--context-delivery).

## Scoping and authorization

Memory scopes are `session`, `user`, `agent`, `workspace`, `tenant`, and `global`. Session scope needs `sessionId`, `sessionKey`, `scopeRef`, or the deprecated `containerTag`; user and tenant scopes need `scopeRef`. Scoped API keys are checked before route dispatch, including values nested inside lifecycle handles and entries.

Most retrieval and context POSTs require the `read` capability. Writes, updates, feedback, outcomes, and extraction require `write`. Lifecycle invalidation is classified as `hard-delete` even though storage preserves history. Full authentication, rate-limit, and error behavior is described in [API](api) and [security](security).

## Client methods

`MdbrainClient` in `packages/client/src/client.ts` maps the HTTP operations to typed methods: `search`, `searchDetailed`, `searchKB`, `recallConversation`, `add`, `writeEvent`, `extract`, `writeStructured`, `writeProcedure`, `getLifecycleItem`, `updateLifecycleItem`, `deleteLifecycleItem`, `getLifecycleHistory`, `reportProcedureOutcome`, `applyMemoryFeedback`, `profile`, `hydrateActiveSlate`, `buildDiscoveryProjection`, `buildContextBundle`, and `state`.

Read-like methods use the safe retry policy. `add` and `writeEvent` use the same-key retry policy and preserve the caller's idempotency key. Unkeyed mutations use no automatic retries. See the [TypeScript client](packages--client) for deadline and cancellation behavior and [MCP tools](api--mcp) for agent-facing names.

## Key source files

| File | Purpose |
| --- | --- |
| `apps/api/src/routes/v1.ts` | Memory, lifecycle, feedback, retrieval, and context handlers |
| `apps/api/src/openapi-spec.ts` | Public request and response descriptions |
| `apps/api/src/app.ts` | Scope-aware authorization and capability classification |
| `apps/api/src/memory-delivery-runtime.ts` | Durable keyed writes and receipt-gated wiki promotion |
| `packages/client/src/client.ts` | Typed client method implementations |
| `packages/client/src/types.ts` | Stable handles, lifecycle unions, input types, and wire response types |
| `packages/client/src/transport.ts` | Retry classes and total-deadline enforcement |
| `packages/memory-bridge/src/mdbrain-bridge.ts` | Public bridge operations used by the API |

## Related pages

- [API](api)
- [Wiki endpoints](api--wiki)
- [MCP tools](api--mcp)
- [Hono HTTP API server](apps--api)
- [Memory bridge](packages--memory-bridge)
- [Hybrid retrieval](features--hybrid-retrieval)
- [Context delivery](features--context-delivery)
- [Environment variables](reference--configuration)
- [Trust boundaries](security)
- [Data model reference](reference--data-models)
