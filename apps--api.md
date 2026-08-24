# API

Active contributors: Rom Iluz

## Purpose

The API is MDBrain's central runtime. It exposes a Hono HTTP surface for memory, lifecycle, wiki, and admin operations while enforcing content-type checks, rate limits, bearer authentication, scoped authorization, and governed wiki access. It also owns durable memory delivery: writes that can survive transient Memongo failures and optionally promote a memory receipt into a wiki page.

Endpoint-level request and response documentation belongs in [HTTP and MCP API surface](api). The memory and wiki implementations are in [Pinned Memongo HTTP gateway](packages--memory-bridge) and [Governed wiki engine](packages--wiki-engine), and the service boundary is in [System architecture and request flows](overview--architecture).

## Directory layout

```text
apps/api/
├── src/
│   ├── server.ts                   Node server, port binding, shutdown
│   ├── app.ts                      Hono composition, middleware, and probes
│   ├── routes/v1.ts                Versioned product routes (32 handlers)
│   ├── principal.ts                API-key principal and authorization model
│   ├── api-context.ts              Typed Hono request context
│   ├── memory-delivery-runtime.ts  Durable write and promotion reconciler
│   ├── wiki-store-runtime.ts       Wiki store lifecycle and transactions
│   ├── openapi-spec.ts             OpenAPI 3.0 document (2,338 lines)
│   └── lib/errors.ts               Secret-redacted JSON error responses
├── package.json
└── wrangler.jsonc
```

## Key abstractions

| Abstraction | Source | Responsibility |
| --- | --- | --- |
| `createApp` | `apps/api/src/app.ts` | Constructs the Hono app, middleware stack, service probes, and v1 router |
| `ApiPrincipal` | `apps/api/src/principal.ts` | Carries subject identity, groups, roles, departments, trust tier, scope grants, agent grants, capabilities, and identity state |
| `authorizePrincipalRequest` | `apps/api/src/principal.ts` | Rejects stale identities and requests outside a principal's agent, scope, scope-ref, or capability grants |
| `createV1Router` | `apps/api/src/routes/v1.ts` | Validates inputs and dispatches all `/v1` operations |
| `deliverMemoryWrite` | `apps/api/src/memory-delivery-runtime.ts` | Records a durable intent, dispatches a Memongo write, persists its receipt, and optionally promotes it to the wiki |
| `startMemoryDeliveryReconciler` | `apps/api/src/memory-delivery-runtime.ts` | Retries eligible delivery and promotion states with bounded exponential backoff |
| `registerGracefulShutdown` | `apps/api/src/app.ts` | Drains the server, bridge, wiki store, and reconciler on `SIGTERM` or `SIGINT` |
| `openApiSpec` | `apps/api/src/openapi-spec.ts` | Describes the public HTTP contract served at `/openapi.json` |
| `jsonError` | `apps/api/src/lib/errors.ts` | Returns typed error bodies with secrets redacted through `@mdbrain/lib` |

## How it works

`createApp` in `apps/api/src/app.ts` composes middleware in a deliberate order before any v1 route runs:

1. CORS uses `MDBRAIN_API_CORS_ORIGINS` (comma-separated origins) when configured; otherwise it allows all origins.
2. Non-GET `/v1` requests carrying a body must send `application/json`, else a `415 UNSUPPORTED_MEDIA_TYPE` error.
3. An in-memory, per-IP sliding-window rate limiter covers `/v1`. Defaults are 100 requests per 60 seconds, configurable through `MDBRAIN_API_RATE_LIMIT_MAX` and `MDBRAIN_API_RATE_LIMIT_WINDOW_MS`; setting `MAX=0` disables it. IP resolution trusts `X-Forwarded-For` only when `MDBRAIN_API_TRUST_PROXY=true`, otherwise it uses `x-real-ip` or `unknown` to prevent header spoofing.
4. Bearer authentication resolves either the admin token from `MDBRAIN_API_KEY` or a policy from `MDBRAIN_API_SCOPED_KEYS` via `timingSafeBearerEquals`.
5. Scoped authorization derives the required capability from the route and extracts `agentId`, `scope`, and `scopeRef` from the request body and query, rejecting conflicts or out-of-grant values.
6. `createV1Router` validates the operation and calls `@mdbrain/memory-bridge` or `@mdbrain/wiki-engine`.
7. `jsonError` redacts secrets from any error message before it reaches the caller.

```mermaid
sequenceDiagram
    participant Caller
    participant App as Hono middleware
    participant Router as v1 router
    participant Memory as memory-bridge
    participant Wiki as wiki-engine

    Caller->>App: HTTP request
    App->>App: CORS, content type, rate limit
    App->>App: bearer auth, scope authorization
    App->>Router: principal + authorized scope
    alt Memory route
        Router->>Memory: typed bridge operation
        Memory-->>Router: result or classified failure
    else Wiki route
        Router->>Wiki: governed transactional operation
        Wiki-->>Router: page, revision, or search result
    end
    Router-->>Caller: JSON, Markdown, or HTML
```

### Authorization model

`apps/api/src/principal.ts` defines seven capabilities: `read`, `write`, `administer`, `change-permissions`, `hard-delete`, `export`, and `manage-connectors`, and three trust tiers: `restricted`, `standard`, `admin`. The six memory scopes are `session`, `user`, `agent`, `workspace`, `tenant`, and `global`. `requiredCapability` in `apps/api/src/app.ts` maps each request to a capability: `/v1/admin/*` requires `administer`, `/v1/wiki/okf-export` requires `export`, `DELETE` with `hard=true` or `/v1/lifecycle/delete` requires `hard-delete`, `GET`/`HEAD` and a set of read-only `POST` paths require `read`, and write `POST` paths require `write`. Anything unmatched defaults to `administer`.

Production startup refuses to run if neither `MDBRAIN_API_KEY` nor `MDBRAIN_API_SCOPED_KEYS` is configured. Trusted local development instead receives a standard-tier in-process principal and a one-time warning. Scoped keys are parsed from a JSON array or object in `MDBRAIN_API_SCOPED_KEYS`; each policy must constrain at least one of `agentIds`, `scopes`, or `scopeRefs`, and uses unique subject IDs.

### Route families

The v1 router in `apps/api/src/routes/v1.ts` implements 32 handlers, grouped by concern.

| Family | Routes | Behavior |
| --- | --- | --- |
| Recall and context | `/v1/search`, `/v1/search-kb`, `/v1/recall-conversation`, `/v1/search-detailed`, `/v1/hydrate-active-slate`, `/v1/discovery-projection`, `/v1/context-bundle`, `/v1/profile`, `GET /v1/state` | Reads memory through `@mdbrain/memory-bridge` |
| Memory lifecycle | `/v1/lifecycle/get`, `/v1/lifecycle/update`, `/v1/lifecycle/delete`, `/v1/lifecycle/history`, `/v1/procedures/outcome`, `/v1/memory/feedback` | Stable handles and revision-aware update or invalidation semantics |
| Memory writes | `/v1/add`, `/v1/write-event`, `/v1/extract`, `/v1/write-structured`, `/v1/write-procedure` | Writes through the bridge; event-producing writes require caller-provided idempotency |
| Wiki | `/v1/wiki` (POST/GET), `/v1/wiki/*` (GET/PATCH/DELETE), `/v1/wiki/search`, `/v1/wiki/lint`, `/v1/wiki/revisions`, `/v1/wiki/revisions/:revision`, `/v1/wiki/okf-import`, `/v1/wiki/okf-export` | Governed reads and transactional mutations through `@mdbrain/wiki-engine` |
| Administration | `GET /v1/admin/deliveries` | Returns redacted durable-delivery records without payloads or idempotency keys |
| Service | `GET /health`, `GET /ready`, `GET /openapi.json` | Liveness, dependency readiness, and the OpenAPI document |

The router is the executable contract. `apps/api/src/openapi-spec.ts` must stay aligned with it, and endpoint-level documentation should be updated in [HTTP and MCP API surface](api) rather than duplicated here.

### Durable memory delivery

`POST /v1/add` and `POST /v1/write-event` pass through `deliverMemoryWrite` in `apps/api/src/memory-delivery-runtime.ts`. The runtime hashes the principal, scope, operation, and caller idempotency key into an operation ID, records the intent in the wiki database, dispatches to Memongo, then confirms the receipt. An explicit `promotionPolicy: "wiki"` adds a receipt-gated wiki page mutation inside a MongoDB transaction, with the memory event ID appended to each promoted claim's evidence and `derivedFrom`.

```mermaid
stateDiagram-v2
    [*] --> recorded
    recorded --> delivering
    delivering --> confirmed: receipt persisted
    delivering --> retryable: retryable not-applied failure
    delivering --> outcome_unknown: ambiguous result
    delivering --> dead_letter: terminal failure
    confirmed --> promotion_pending: wiki promotion requested
    promotion_pending --> promoted: transaction commits
    promotion_pending --> promotion_failed: promotion fails
    recorded --> conflict: idempotency payload mismatch
```

`startMemoryDeliveryReconciler` revisits `recorded`, `delivering`, `retryable`, `outcome-unknown`, and `promotion-pending` intents every 5 seconds by default. It reuses the original idempotency key, applies exponential backoff capped at 60 seconds, and re-builds the persisted promotion policy with `trustedPersisted: true` so the reconciler can complete promotions even after a restart.

### Readiness and shutdown

`GET /ready` checks the pinned Memongo contract and the wiki store in parallel through `Promise.allSettled`, with a one-second result cache. A rejected Memongo dependency reports as `memongo.<dependency>` (for known sub-dependencies like `contract`, `retrieval`, or `embedding`) and a rejected wiki store reports as `wiki`; either failure returns `503 DEPENDENCY_NOT_READY`. `GET /health` is a lightweight liveness probe.

`apps/api/src/server.ts` binds port `3847` on `127.0.0.1` by default and starts the delivery reconciler. `registerGracefulShutdown` listens for `SIGTERM` and `SIGINT` and runs a 15-second sequence: stop accepting connections, stop the reconciler, close the memory bridge and wiki store in parallel, then exit zero. If the deadline elapses first, it exits non-zero so orchestrators know the process shed work under pressure.

## Integration points

- [Pinned Memongo HTTP gateway](packages--memory-bridge) owns remote Memongo compatibility, operation policy, and typed memory operations.
- [Governed wiki engine](packages--wiki-engine) owns wiki persistence, governance, search, revisions, mutation intents, and delivery intents.
- `@mdbrain/lib` supplies shared scope types and `redactSecrets` for error redaction.
- [MCP](apps--mcp), [Web](apps--web), and external clients call this application over HTTP through [TypeScript HTTP client SDK](packages--client), never by importing its internals.
- Cloudflare Workers configuration lives in `apps/api/wrangler.jsonc`; runtime setup is in [Deployment and CI/CD](deployment).
- [Trust boundaries and security](security) covers the authorization and redaction guarantees in detail.

## Entry points for modification

Start in `apps/api/src/routes/v1.ts` for product behavior, input validation, or route wiring. Add cross-cutting request policy in `apps/api/src/app.ts`, principal semantics in `apps/api/src/principal.ts`, and durable delivery transitions in `apps/api/src/memory-delivery-runtime.ts`. For every route change, update `apps/api/src/openapi-spec.ts` and the relevant colocated tests. Keep database ownership in `@mdbrain/wiki-engine` and Memongo transport ownership in `@mdbrain/memory-bridge` instead of adding persistence logic to the router.

## Key source files

| File | Purpose |
| --- | --- |
| `apps/api/src/server.ts` | Binds the port, starts the reconciler, and drains on `SIGTERM` or `SIGINT` |
| `apps/api/src/app.ts` | Composes middleware, authentication, probes, and routing |
| `apps/api/src/routes/v1.ts` | Implements all 32 versioned HTTP operations |
| `apps/api/src/principal.ts` | Parses API-key policies and authorizes principal requests |
| `apps/api/src/api-context.ts` | Defines typed principal and authorized-scope request variables |
| `apps/api/src/memory-delivery-runtime.ts` | Implements durable Memongo delivery and receipt-gated wiki promotion |
| `apps/api/src/wiki-store-runtime.ts` | Manages the singleton wiki store and transaction boundary |
| `apps/api/src/openapi-spec.ts` | Defines the OpenAPI 3.0 document served at `/openapi.json` |
| `apps/api/src/lib/errors.ts` | Produces secret-redacted JSON error bodies |
