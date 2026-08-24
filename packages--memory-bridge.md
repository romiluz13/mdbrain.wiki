# Memory bridge

Active contributors: Rom Iluz

## Purpose

`@mdbrain/memory-bridge` is the versioned HTTP gateway through which trusted server-side code reaches Memongo. It pins a specific Memongo OpenAPI contract (version 2.0.1), verifies it at runtime, and exposes a stable set of adapter functions that the API server and MCP server call. The package owns four concerns: contract verification, an HTTP client with idempotency and deadline enforcement, an operation policy table that classifies each Memongo call, and a singleton gateway that ties them together.

## Directory layout

```
packages/memory-bridge/src/
  mdbrain-bridge.ts           Stable adapter (public entry point)
  memongo-http-client.ts      HTTP client: contract verify, deadlines, retry
  memongo-gateway-contract.ts Operation type guards and adapt functions
  memongo-memory-gateway.ts   Gateway: execute(), retrieve(), readiness
  memongo-operation-policy.ts Per-operation policy table (24 operations)
  memongo-runtime.ts          Singleton gateway, env config, readiness
  memory-config.ts            mdbrain.json file + env config resolution
  memory-contract-types.ts    Structured memory, procedure, lifecycle types
  mdbrain-export.ts           Signed, deterministic export bundles
```

## Key abstractions

| Abstraction | File | Role |
|---|---|---|
| `MemongoHttpClient` | `packages/memory-bridge/src/memongo-http-client.ts` | Fetch wrapper with contract verification, idempotency, deadlines |
| `MemongoHttpError` | `packages/memory-bridge/src/memongo-http-client.ts` | Typed error with `code`, `retryable`, `outcome` fields |
| `MEMONGO_OPERATION_POLICIES` | `packages/memory-bridge/src/memongo-operation-policy.ts` | Per-operation method, path, kind, credential, idempotency, retry |
| `RETAINED_OPERATION_DEFINITIONS` | `packages/memory-bridge/src/memongo-gateway-contract.ts` | Per-operation transport, validate (type guard), adapt function |
| `MemongoMemoryGateway` | `packages/memory-bridge/src/memongo-memory-gateway.ts` | Implements `MemoryGateway`; dispatches execute/retrieve |
| `MemoryGateway` | `packages/memory-bridge/src/memongo-memory-gateway.ts` | Interface with `execute()` and `retrieve()` |
| `MemongoReadinessError` | `packages/memory-bridge/src/memongo-memory-gateway.ts` | Readiness probe failure tagged by dependency lane |
| `MEMONGO_CONTRACT_VERSION` | `packages/memory-bridge/src/memongo-runtime.ts` | Pinned `"2.0.1"` |
| `MEMONGO_CONTRACT_SHA256` | `packages/memory-bridge/src/memongo-runtime.ts` | Pinned contract digest |
| `StructuredMemoryEntry` | `packages/memory-bridge/src/memory-contract-types.ts` | Typed structured memory record (14 type variants) |
| `MemoryStableHandle` | `packages/memory-bridge/src/memory-contract-types.ts` | Versioned, revisioned handle for lifecycle operations |

## Pinned contract

`packages/memory-bridge/src/memongo-runtime.ts` pins two constants:

```ts
export const MEMONGO_CONTRACT_VERSION = "2.0.1"
export const MEMONGO_CONTRACT_SHA256 =
  "01680e7ba03674ae06c899856d7521e95e66d5d1be465f172080907dc29cb8bc"
```

Before any request is dispatched, `MemongoHttpClient.checkCompatibility()` fetches `/openapi.json` from the Memongo base URL, canonicalizes the JSON (recursively sorting object keys), computes SHA-256, and compares both the version string and the digest against the pinned values. A mismatch throws `MemongoHttpError` with code `INCOMPATIBLE_CONTRACT`. The compatibility check is cached for 60 seconds (configurable via `MEMONGO_COMPATIBILITY_TTL_MS`) so repeated calls do not re-fetch the OpenAPI document on every operation.

## How it works

```mermaid
sequenceDiagram
    participant Bridge as mdbrain-bridge.ts
    participant Runtime as memongo-runtime.ts
    participant Gateway as MemongoMemoryGateway
    participant Client as MemongoHttpClient
    participant Memongo as Memongo HTTP

    Bridge->>Runtime: getMemongoGateway()
    Runtime->>Gateway: new MemongoMemoryGateway(client)
    Bridge->>Gateway: execute("writeEvent", input, opts)
    Gateway->>Client: request({operation, body, validate})
    Client->>Client: checkCompatibility()
    Client->>Memongo: GET /openapi.json
    Memongo-->>Client: OpenAPI document
    Client->>Client: canonicalize + SHA-256 compare
    Client->>Memongo: POST /v1/write-event (Bearer, idempotency-key)
    Memongo-->>Client: JSON response
    Client->>Client: validate(response)
    Client-->>Gateway: validated wire value
    Gateway-->>Bridge: adapted output
```

### HTTP client

`MemongoHttpClient` in `packages/memory-bridge/src/memongo-http-client.ts` handles the wire layer. On construction it validates the base URL (rejecting credentials in the URL, requiring HTTPS except for explicit loopback development via `MEMONGO_ALLOW_INSECURE_LOCAL=1`), the tenant API key, and the contract SHA-256 format. Each `request()` call:

1. Looks up the operation policy and enforces preconditions — a `header`-idempotency operation must carry an idempotency key; a `GET` must not have a body; a `POST` must not have query parameters.
2. Runs `checkCompatibility()` if the cache has expired.
3. Selects the credential: `tenant` for read/write operations, `control` for control-plane probes (`status`, `embeddingProbe`, `vectorProbe`).
4. Sets a deadline via `AbortSignal.timeout` (default 10 seconds, overridable per request) and chains the caller's `AbortSignal`.
5. Attaches `Authorization: Bearer`, `x-request-id` (auto-generated UUID if not supplied), and `idempotency-key` headers.
6. On a non-OK response, maps the HTTP status to a `MemongoHttpError` with a `MemongoFailureCode` and a `MemongoWriteOutcome` (`"not-applied"`, `"applied"`, or `"unknown"`). For write operations that time out or are cancelled, the outcome is `"unknown"` with code `OUTCOME_UNKNOWN` — the caller cannot know whether the write landed.

### Operation policy

`packages/memory-bridge/src/memongo-operation-policy.ts` defines a static table of 24 operations. Each entry specifies:

- **method** — `GET` or `POST`
- **path** — the `/v1/...` route
- **kind** — `read`, `write`, or `control-read`
- **credential** — `tenant` or `control`
- **idempotency** — `none`, `header` (single item), or `per-item` (batch)
- **retry** — `never`, `same-key` (safe to retry with the same idempotency key), or `transient` (retryable on transient failures)

Read operations (`search`, `searchDetailed`, `searchKb`, `recallConversation`, `profile`, `hydrateActiveSlate`, `discoveryProjection`, `contextBundle`, `state`, `lifecycleGet`, `lifecycleHistory`) use tenant credentials, no idempotency, and transient retry. Write operations (`add`, `writeEvent`, `writeEvents`) use tenant credentials, header or per-item idempotency, and same-key retry. Lifecycle mutations (`lifecycleUpdate`, `lifecycleDelete`, `procedureOutcome`, `memoryFeedback`) and extraction use tenant credentials with no idempotency and never-retry. Control-plane reads (`status`, `embeddingProbe`, `vectorProbe`) require the control API key.

### Gateway contract

`packages/memory-bridge/src/memongo-gateway-contract.ts` pairs each operation with a `validate` type guard and an `adapt` function. The type guards are runtime predicates — for example, `isSearchEnvelope` checks that the response is an object with a `results` array where every element has `path`, `startLine`, `endLine`, `score`, `snippet`, and `source` as the right types. The `adapt` function extracts the payload the caller expects (e.g., unwrapping `.results` from the envelope). `MemongoMemoryGateway.execute()` passes the validate function to the HTTP client and runs adapt on the wire value before returning.

### Readiness

`MemongoMemoryGateway.checkReadiness()` probes dependencies in order: contract (via `checkCompatibility`), retrieval (via a `state` call), then optional control lanes (`control`, `embedding`, `vector`). Each lane maps to a probe: `status` for control, `embeddingProbe` for embedding, `vectorProbe` for vector search. A failed lane throws `MemongoReadinessError` tagged with the dependency name. The required control lanes are configured via `MEMONGO_READINESS_CONTROL_LANES` (comma-separated `control,embedding,vector`); enabling any lane requires `MEMONGO_CONTROL_API_KEY`.

### Singleton runtime

`packages/memory-bridge/src/memongo-runtime.ts` lazily creates a single `MemongoMemoryGateway` backed by a single `MemongoHttpClient`. `getMemongoGateway()` returns the singleton, and `checkMemongoReadiness()` augments the readiness report with the pinned contract version and SHA-256. Configuration is resolved from environment variables: `MEMONGO_API_URL` (required), `MEMONGO_API_KEY` (required), `MEMONGO_CONTROL_API_KEY` (optional), `MEMONGO_TIMEOUT_MS` (default 10,000), and `MEMONGO_COMPATIBILITY_TTL_MS` (default 60,000).

### Config resolution

`packages/memory-bridge/src/memory-config.ts` resolves MDBrain configuration from a JSON file (`~/.mdbrain/mdbrain.json` by default, overridable via `MDBRAIN_CONFIG_PATH`) merged with environment variables. `buildMdbrainConfig()` reads the file, then overlays `MDBRAIN_FORCE_MONGODB_URI` or `MDBRAIN_MONGODB_URI` for the connection string, and `MDBRAIN_MONGODB_COLLECTION_PREFIX` for the collection prefix. The workspace directory defaults to `~/.mdbrain/workspace` unless `MDBRAIN_WORKSPACE_DIR` is set.

### Export adapter

`packages/memory-bridge/src/mdbrain-export.ts` provides a deterministic, signed export mechanism. `canonicalizeExportBundle()` deep-sorts object keys and normalizes non-JSON types (`Date` to ISO string, `Buffer`/`Uint8Array` to tagged base64 objects, `Map`/`Set` to tagged arrays, BSON `ObjectId`/`Decimal128`/`Long`/`Timestamp` to tagged objects) so that two exports of the same scope with no intervening writes produce byte-identical JSON. `signExportBundle()` HMAC-SHA256 signs the canonical bytes using `MDBRAIN_EXPORT_SIGNING_KEY`, and `verifyExportBundle()` does a constant-time comparison.

## Stable adapter

`packages/memory-bridge/src/mdbrain-bridge.ts` is the package's main entry point. It exports 25+ async functions that each delegate to `getMemongoGateway().execute(operation, input, options)`. The functions resolve `agentId` from the explicit parameter, `MDBRAIN_AGENT_ID`, or default to `"main"`. Notable functions:

- `mdbrainBridgeSearch` / `mdbrainBridgeSearchKB` / `mdbrainBridgeSearchDetailed` — retrieval
- `mdbrainBridgeWriteConversationEvent` / `mdbrainBridgeAdd` — conversation writes with idempotency
- `mdbrainBridgeWriteStructuredMemory` / `mdbrainBridgeWriteProcedure` — typed memory upserts
- `mdbrainBridgeHydrateActiveSlate` / `mdbrainBridgeBuildDiscoveryProjection` / `mdbrainBridgeBuildContextBundle` — state assembly
- `mdbrainBridgeRecallConversation` — conversation recall with role and time-range filters
- `mdbrainBridgeGetLifecycleItem` / `mdbrainBridgeUpdateLifecycleItem` / `mdbrainBridgeDeleteLifecycleItem` / `mdbrainBridgeGetLifecycleHistory` — lifecycle management
- `mdbrainBridgeReportProcedureOutcome` / `mdbrainBridgeApplyMemoryFeedback` — feedback signals
- `mdbrainBridgeCheckReadiness` / `mdbrainBridgeShutdown` — lifecycle

## Integration points

- [Hono HTTP API server](apps--api) — routes v1 memory requests through these adapter functions
- [MCP stdio adapter](apps--mcp) — calls the same adapter functions server-side
- [Client](packages--client) — the HTTP client SDK that applications use to reach the API that calls this bridge
- [System architecture](overview--architecture) — memory path topology
- [Trust boundaries](security) — why this package is trusted and the client is not
- [Governed wiki engine](wiki-engine/index.md) — the other server-side engine the API calls

## Entry points for modification

- **Add a new Memongo operation**: add it to `MemongoOperationName` and `MEMONGO_OPERATION_POLICIES` in `packages/memory-bridge/src/memongo-operation-policy.ts`, add a type guard and adapt function in `RETAINED_OPERATION_DEFINITIONS` in `packages/memory-bridge/src/memongo-gateway-contract.ts`, add the operation type to `MemoryGatewayOperations`, then expose an adapter function in `packages/memory-bridge/src/mdbrain-bridge.ts`.
- **Change the pinned contract version**: update `MEMONGO_CONTRACT_VERSION` and `MEMONGO_CONTRACT_SHA256` in `packages/memory-bridge/src/memongo-runtime.ts`. The SHA-256 must match the canonicalized OpenAPI document from the new Memongo deployment.
- **Adjust readiness lanes**: change `MEMONGO_CONTROL_READINESS_LANES` handling in `packages/memory-bridge/src/memongo-runtime.ts` or the probe logic in `MemongoMemoryGateway.checkReadiness()`.
- **Add export normalization for a new BSON type**: extend `canonicalize()` in `packages/memory-bridge/src/mdbrain-export.ts`.

## Key source files

| File | Lines | Role |
|---|---|---|
| `packages/memory-bridge/src/mdbrain-bridge.ts` | 608 | Stable adapter; public entry point |
| `packages/memory-bridge/src/memongo-http-client.ts` | 370 | HTTP client with contract verification and deadlines |
| `packages/memory-bridge/src/memongo-gateway-contract.ts` | 340 | Operation type guards and adapt functions |
| `packages/memory-bridge/src/memongo-memory-gateway.ts` | 215 | Gateway implementation and readiness |
| `packages/memory-bridge/src/memongo-operation-policy.ts` | 130 | Per-operation policy table |
| `packages/memory-bridge/src/memongo-runtime.ts` | 120 | Singleton gateway, env config, readiness |
| `packages/memory-bridge/src/memory-contract-types.ts` | 190 | Structured memory, procedure, lifecycle types |
| `packages/memory-bridge/src/memory-config.ts` | 100 | Config file and env resolution |
| `packages/memory-bridge/src/mdbrain-export.ts` | 230 | Signed, deterministic export bundles |
