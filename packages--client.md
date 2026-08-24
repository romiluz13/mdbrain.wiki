# Client

Active contributors: Rom Iluz

## Purpose

`@mdbrain/client` is the TypeScript HTTP client SDK for the MDBrain API. It has zero runtime dependencies — only `@types/node`, `typescript`, and `vitest` as dev dependencies — which makes it safe to import from any JavaScript runtime. The package provides a single `MdbrainClient` class with typed methods for every supported API endpoint, backed by a transport layer that handles deadlines, abort signals, and retry policies.

## Directory layout

```
packages/client/src/
  client.ts      MdbrainClient class with all API methods
  transport.ts   Fetch wrapper: deadlines, retries, error mapping
  types.ts       Request and response type definitions
  index.ts       Barrel export
```

## Key abstractions

| Abstraction | File | Role |
|---|---|---|
| `MdbrainClient` | `packages/client/src/client.ts` | HTTP client class with 25+ typed methods |
| `MdbrainClientError` | `packages/client/src/transport.ts` | Error with `status`, `body`, and optional `code` |
| `MdbrainClientOptions` | `packages/client/src/transport.ts` | Constructor options: `baseUrl`, `apiKey`, `maxRetries`, `defaultDeadlineMs` |
| `MdbrainRequestOptions` | `packages/client/src/transport.ts` | Per-call options: `timeoutMs`, `signal` |
| `apiPost` / `apiGet` / `apiPatch` / `apiDelete` | `packages/client/src/transport.ts` | Typed request helpers with retry policies |
| `SearchConfig` | `packages/client/src/types.ts` | Recall recipe and fusion configuration |
| `MdbrainStableHandle` | `packages/client/src/types.ts` | Versioned handle for lifecycle operations |

## Transport layer

`packages/client/src/transport.ts` is the wire layer. The `apiFetch` function orchestrates each request:

1. **Deadline management** — `createRequestContext()` creates an `AbortController` with a deadline timer (default 10,000 ms, overridable per call via `timeoutMs`). If the caller passes an `AbortSignal`, it is chained so that caller cancellation aborts the request independently of other client calls.
2. **Retry policy** — each helper declares a `RetryPolicy`: `"safe"` (retries on transport errors and 429/503), `"same-key"` (same as safe, intended for idempotent writes), or `"never"`. The client retries up to `maxRetries` (default 2) with exponential backoff (`200 * 2^attempt`), honoring `Retry-After` headers when present. A retry is skipped if the delay would exceed the remaining deadline.
3. **Error mapping** — a non-OK response throws `MdbrainClientError` with the status code and response body. Abort and timeout are distinguished by `code`: `"DEADLINE_EXCEEDED"` (status 408) for timeouts and `"REQUEST_ABORTED"` (status 499) for caller cancellation.
4. **Header construction** — `buildHeaders()` attaches `Authorization: Bearer` when an API key is resolved (from the constructor or `MDBRAIN_API_KEY`), and `Content-Type: application/json` for non-GET methods.

Base URL resolution falls back to `MDBRAIN_API_URL` and then `http://127.0.0.1:3847`. The trailing slash is stripped.

## How it works

```mermaid
sequenceDiagram
    participant Caller
    participant Client as MdbrainClient
    participant Transport as apiFetch
    participant API as MDBrain API

    Caller->>Client: client.add(input, opts)
    Client->>Transport: apiPost(opts, "/v1/add", body, headers, "same-key")
    Transport->>Transport: createRequestContext(deadline, signal)
    Transport->>API: POST /v1/add (Bearer, Idempotency-Key)
    API-->>Transport: 200 OK { ok, eventId, chunkCreated }
    Transport-->>Client: parsed JSON
    Client-->>Caller: { ok: true, eventId, chunkCreated }
```

## Memory methods

`MdbrainClient` in `packages/client/src/client.ts` exposes the full memory API surface:

| Method | Path | Retry | Notes |
|---|---|---|---|
| `add` | `POST /v1/add` | same-key | Sends `Idempotency-Key` and optional `X-Request-ID` headers |
| `search` | `POST /v1/search` | safe | Hybrid retrieval with scope and session filtering |
| `searchDetailed` | `POST /v1/search-detailed` | safe | Multi-pass agentic search with `SearchConfig` |
| `searchKB` | `POST /v1/search-kb` | safe | Knowledge-base chunks only |
| `recallConversation` | `POST /v1/recall-conversation` | safe | Conversation recall by content, session, role, time range |
| `writeEvent` | `POST /v1/write-event` | same-key | Full conversation event (any role) with idempotency |
| `writeStructured` | `POST /v1/write-structured` | never | Structured memory upsert |
| `writeProcedure` | `POST /v1/write-procedure` | never | Procedure upsert |
| `extract` | `POST /v1/extract` | never | Schedule extraction job for an event |
| `profile` | `POST /v1/profile` | safe | Synthesize agent profile |
| `hydrateActiveSlate` | `POST /v1/hydrate-active-slate` | safe | Current active memory items |
| `state` | `GET /v1/state` | safe | Profile, blocks, and bundle in one call |
| `buildDiscoveryProjection` | `POST /v1/discovery-projection` | safe | Entity/topic/what-changed/contradiction projections |
| `buildContextBundle` | `POST /v1/context-bundle` | safe | Prompt-ready context with token budget |

### Lifecycle methods

| Method | Path | Retry | Notes |
|---|---|---|---|
| `getLifecycleItem` | `POST /v1/lifecycle/get` | safe | Fetch current item by stable handle |
| `updateLifecycleItem` | `POST /v1/lifecycle/update` | never | Revision-aware update |
| `deleteLifecycleItem` | `POST /v1/lifecycle/delete` | never | Invalidate with history preserved |
| `getLifecycleHistory` | `POST /v1/lifecycle/history` | safe | Ordered revision history |
| `reportProcedureOutcome` | `POST /v1/procedures/outcome` | never | Record success/failure counters |
| `applyMemoryFeedback` | `POST /v1/memory/feedback` | never | Confirm, correct (with patch), or irrelevant signal |

### Wiki methods

The client also covers the wiki API surface, returning `unknown` typed responses (the wiki types live in `@mdbrain/wiki-engine`):

| Method | Path | Notes |
|---|---|---|
| `wikiSearch` | `POST /v1/wiki/search` | Filter by kind, trust tier, state, privacy tier |
| `wikiGet` | `GET /v1/wiki/:slug` | JSON, markdown, or HTML format |
| `wikiApply` | `POST /v1/wiki` then `PATCH /v1/wiki/:slug` | Upsert: tries POST create, falls back to PATCH on 409 |
| `wikiExportOkf` | `POST /v1/wiki/okf-export` | Export OKF bundle to a directory |
| `wikiImportOkf` | `POST /v1/wiki/okf-import` | Import OKF bundle from a directory |
| `wikiLint` | `GET /v1/wiki/lint` | List pages for review |
| `wikiDelete` | `DELETE /v1/wiki/:slug` | Soft or hard delete |

The `wikiApply` method implements a create-or-update contract: it attempts a POST, and on a 409 (duplicate slug) it falls back to a PATCH using the remaining deadline budget. This lets the same call handle both insert and update without the caller needing to check first.

## Recall profiles and search config

`SearchConfig` in `packages/client/src/types.ts` defines the retrieval tuning surface:

- **recipe** — `fast`, `hybrid`, `deep`, `temporal`, or `chain-of-thought`
- **recallProfile** — `latency`, `balanced`, or `proof`
- **searchMode** — `auto`, `direct`, or `agentic`
- **fusionMethod** — `scoreFusion`, `rankFusion`, or `js-merge`
- **hybridMode** — `hybrid` or `vector-only`
- **sourcePreference** — ordered list of sources (`reference`, `conversation`, `structured`, `procedural`, `episodic`, `graph`)
- **timeRange** — preset or explicit start/end
- **needExactEvidence** — require exact-match evidence
- **numCandidates** — vector search candidate count
- **maxPasses** — agentic search pass limit

The `searchDetailed` response includes a `MdbrainSearchDetailedMetadata` object that reports the resolved config, each pass executed (`MdbrainSearchPass`), constraints applied, rejected results, and a trust summary with score distribution and contradiction count.

## Context bundles

`buildContextBundle` assembles a prompt-ready context string. The response (`MdbrainContextBundleResponse`) includes:

- **rendered** — the final text to inject into a prompt
- **sections** — typed sections (`active-slate`, `query-evidence`, `summary`, `recent-events`, `discovery-projection`, `profile`), each with items, estimated tokens, and truncation flags
- **metadata** — token budget, tokens used, paths executed, and a trust summary

The `mode` parameter controls behavior: `"full"` (query-aware, includes evidence) or `"wake-up"` (session-scoped context without query evidence).

## Type definitions

`packages/client/src/types.ts` (870 lines) defines the request and response shapes for every API method. Lifecycle types are discriminated unions: `MdbrainStableHandle` is either `MdbrainStructuredStableHandle` or `MdbrainProcedureStableHandle`, each carrying a `family` literal, an `id`, `agentId`, `scope`, `scopeRef`, `revision`, and `state`. `MdbrainMemoryFeedbackInput` is a union keyed by the `signal` field — `confirm` takes no patch, `correct` requires a patch, and `irrelevant` accepts an `invalidatedBy` record.

`packages/client/src/index.ts` re-exports `MdbrainClient` and `MdbrainClientError` as values, and re-exports all request and response types from `types.ts` as type-only exports.

## Integration points

- [Tools](packages--tools) — wraps `MdbrainClient` in AI SDK tool factories
- [Memory bridge](packages--memory-bridge) — the server-side gateway that the API calls; the client targets the same `/v1` routes
- [MCP stdio adapter](apps--mcp) — uses this client to call the API
- [Next.js web console](apps--web) — uses this client to call the API
- [HTTP and MCP API surface](api) — the endpoints this client targets
- [System architecture](overview--architecture) — client position in the topology

## Entry points for modification

- **Add a new API method**: add the input/response types to `packages/client/src/types.ts`, add a method to `MdbrainClient` in `packages/client/src/client.ts` calling the appropriate transport helper, and add the type re-export to `packages/client/src/index.ts`.
- **Change retry behavior**: adjust the `RetryPolicy` argument in the `apiPost`/`apiGet` call, or modify `apiFetch` / `retryDelayMs` in `packages/client/src/transport.ts`.
- **Change default deadline**: modify `DEFAULT_DEADLINE_MS` in `packages/client/src/transport.ts` or the `defaultDeadlineMs` option.

## Key source files

| File | Lines | Role |
|---|---|---|
| `packages/client/src/client.ts` | 1,079 | `MdbrainClient` class with all API methods |
| `packages/client/src/types.ts` | 870 | Request and response type definitions |
| `packages/client/src/transport.ts` | 300 | Fetch wrapper, deadlines, retries, error mapping |
| `packages/client/src/index.ts` | 60 | Barrel export of values and types |
