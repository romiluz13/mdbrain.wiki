# API

Active contributors: Rom Iluz

MDBrain exposes three API surfaces that share the same backend: an HTTP REST API, an MCP tool adapter, and a TypeScript client SDK. All three route through the Hono server in `apps/api`, which dispatches memory operations to `@mdbrain/memory-bridge` and wiki operations to `@mdbrain/wiki-engine`. The OpenAPI 3.0 contract at `apps/api/src/openapi-spec.ts` documents the REST surface.

## Request flow

```mermaid
flowchart TD
    Agent[Agent or application] -->|"REST calls"| API["apps/api · Hono :3847"]
    MCPHost[MCP host] -->|"stdio tools"| McpServer["apps/mcp"]
    Console[Web console] -->|"HTTP"| Client["@mdbrain/client"]
    Agent -->|"typed methods"| Client

    McpServer -->|"MdbrainClient → HTTP"| API
    Client -->|"Bearer token + JSON"| API

    API --> MW["Middleware: CORS, content-type, rate-limit, auth, scope/capability"]
    MW --> Router["apps/api/src/routes/v1.ts · 32 endpoints"]

    Router -->|"memory route"| Bridge["@mdbrain/memory-bridge → Memongo"]
    Router -->|"wiki route"| Wiki["@mdbrain/wiki-engine → MongoDB"]
```

Every caller, whether direct HTTP, MCP stdio, or client SDK, hits the same authentication, scoping, and capability checks in `apps/api/src/app.ts`. The MCP server and client SDK are thin transports; the API is the single enforcement point.

## Three surfaces

| Surface | Entry point | Transport | Use when |
| --- | --- | --- | --- |
| HTTP REST | `apps/api/src/app.ts` | JSON over HTTP, default `http://127.0.0.1:3847` | Direct integration, webhooks, non-TypeScript callers |
| MCP tools | `apps/mcp/src/server.ts` | Model Context Protocol over stdio | Claude Desktop, Cursor, and other MCP-compatible hosts |
| Client SDK | `packages/client/src/client.ts` | Typed TypeScript methods wrapping HTTP | TypeScript agents, `@mdbrain/tools`, `apps/web` |

The REST API dispatches 32 endpoints from `apps/api/src/routes/v1.ts` across three groups: memory (20 endpoints), wiki (11 endpoints), and admin (1 endpoint). The MCP server publishes 30 tool definitions (24 memory plus 6 wiki) in `apps/mcp/src/server.ts`. The client SDK maps every endpoint to a typed method.

Endpoint details are split across [memory endpoints](api--memory), [wiki endpoints](api--wiki), and [MCP tools](api--mcp).

## Base URL and content type

The API listens on port 3847 at `127.0.0.1` by default, configured through `MDBRAIN_API_PORT` and `MDBRAIN_API_HOST` in `apps/api/src/server.ts`. The client SDK and MCP server both default to `http://127.0.0.1:3847` when `MDBRAIN_API_URL` is unset, as seen in `packages/client/src/transport.ts`.

Non-GET `/v1` requests with a body must send `Content-Type: application/json`. Requests with a different media type receive `415 UNSUPPORTED_MEDIA_TYPE`. The one exception is rendered wiki reads: `format=markdown` returns `text/markdown; charset=utf-8` and `format=html` returns HTML.

## Authentication

All `/v1` routes require bearer authentication when `MDBRAIN_API_KEY` or `MDBRAIN_API_SCOPED_KEYS` is configured:

```http
Authorization: Bearer <api-key>
```

The admin key receives the administrator principal with all capabilities. Scoped keys, parsed by `parseScopedApiKeyPolicies` in `apps/api/src/principal.ts`, restrict agent IDs, scopes, scope references, and capabilities per key. When neither key is set, the API installs a development principal and logs a warning; production startup refuses this unauthenticated mode.

The public health (`GET /health`), readiness (`GET /ready`), and OpenAPI (`GET /openapi.json`) routes sit outside the `/v1` authentication middleware.

## Capabilities

`requiredCapability` in `apps/api/src/app.ts` assigns a capability to each request before dispatch:

| Capability | Operations |
| --- | --- |
| `read` | GET and HEAD requests, plus read-like POST routes (search, recall, profile, context, wiki search) |
| `write` | Normal POST mutations, PATCH, and soft DELETE |
| `hard-delete` | `POST /v1/lifecycle/delete` and `DELETE /v1/wiki/*` with `hard=true` |
| `export` | `POST /v1/wiki/okf-export` |
| `change-permissions` | Wiki create or update that changes trust tier or permissions, plus OKF import |
| `administer` | `/v1/admin/*` and any unclassified route |

The middleware returns `401` for missing or invalid credentials, `403` for capability or scope violations, and `400` for conflicting scope values.

## OpenAPI spec

`GET /openapi.json` returns the OpenAPI 3.0.3 document assembled in `apps/api/src/openapi-spec.ts` (2,337 lines). The spec is titled "Mdbrain API" at version 2.0.0. It covers every `/v1` endpoint plus the health and readiness probes. The spec stays in sync with the route handlers by convention; the comment at the top of `apps/api/src/openapi-spec.ts` notes that alignment with `routes/v1.ts` is manual.

## Error envelope

Errors follow one shape across all endpoints:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "query is required",
    "retryable": false,
    "outcome": "rejected",
    "retryAfterMs": 1000
  }
}
```

Only `code` and `message` are always present. Memory-gateway failures may add `retryable`, `outcome`, and `retryAfterMs`. `jsonError` in `apps/api/src/lib/errors.ts` redacts connection strings, API keys, and bearer tokens before returning a message. Common statuses are `400` (validation), `401` (auth), `403` (capability or governance), `404` (missing resource), `409` (duplicate or idempotency conflict), `415` (media type), `429` (rate limited), and `500`/`502`–`504` (dependency failures).

The in-memory per-IP rate limiter defaults to 100 requests per 60 seconds and returns `429 RATE_LIMITED` with a `Retry-After` header. It is configurable through `MDBRAIN_API_RATE_LIMIT_MAX` and `MDBRAIN_API_RATE_LIMIT_WINDOW_MS`; setting `MAX=0` disables it. See [configuration](reference--configuration) for all environment variables.

## Key source files

| File | Purpose |
| --- | --- |
| `apps/api/src/app.ts` | Hono composition, CORS, content-type checks, rate limiting, bearer auth, scoped authorization, probes |
| `apps/api/src/routes/v1.ts` | Runtime endpoint validation and dispatch (2,503 lines, 32 endpoints) |
| `apps/api/src/openapi-spec.ts` | Published OpenAPI 3.0 contract (2,337 lines) |
| `apps/api/src/principal.ts` | Principal model, scoped-key parsing, bearer resolution, capability checks |
| `apps/api/src/lib/errors.ts` | Standard error envelope and secret redaction |
| `apps/api/src/memory-delivery-runtime.ts` | Durable idempotent memory delivery and optional wiki promotion |
| `apps/mcp/src/server.ts` | MCP tool declarations, aliases, dispatch, and result serialization (1,572 lines) |
| `packages/client/src/client.ts` | Typed HTTP method mapping for every endpoint |
| `packages/client/src/transport.ts` | Bearer headers, deadlines, cancellation, retries, and client errors |

## Related pages

- [Memory endpoints](api--memory)
- [Wiki endpoints](api--wiki)
- [MCP tools](api--mcp)
- [Hono HTTP API server](apps--api)
- [MCP stdio adapter](apps--mcp)
- [TypeScript client SDK](packages--client)
- [System architecture](overview--architecture)
- [Cross-cutting capabilities](features)
- [Environment variables](reference--configuration)
- [Trust boundaries](security)
