# Configuration

MDBrain reads configuration from environment variables at process startup. `.env.example` is the copyable local-development template; the source files named in each section define actual defaults and validation.

Do not commit populated environment files, connection strings, or API keys. Browser-visible variables beginning with `NEXT_PUBLIC_` are public configuration and must never contain secrets.

## Wiki MongoDB

The wiki engine stores pages, revisions, mutation intents, and delivery intents in MongoDB. A replica set or sharded cluster is required for transactions.

| Variable | Required | Description |
| --- | --- | --- |
| `MDBRAIN_WIKI_MONGODB_URI` | Yes | Connection string for the wiki MongoDB instance. Must point at a replica set or sharded cluster for transaction support. |
| `MDBRAIN_WIKI_DATABASE` | No | Database name for wiki collections. Defaults to `mdbrain_wiki` per `.env.example`. |
| `MDBRAIN_WIKI_COLLECTION_PREFIX` | No | Prefix applied to all wiki collection names (e.g., `mdbrain_` yields `mdbrain_wiki_pages`). Defaults to `mdbrain_`. |
| `MDBRAIN_DELIVERY_RECONCILE_MS` | No | Interval in milliseconds for the memory-delivery reconciler loop. Defaults to `5000`. |

Source: `packages/wiki-engine/src/wiki-store.ts` opens the client; `packages/wiki-engine/src/wiki-schema.ts` applies the prefix to collection names.

## Memongo HTTP

The memory bridge talks to a separately deployed Memongo service through a pinned HTTP contract.

| Variable | Required | Description |
| --- | --- | --- |
| `MEMONGO_API_URL` | Yes | Base URL of the Memongo HTTP service. |
| `MEMONGO_API_KEY` | Yes | Bearer token for tenant-scoped memory operations. |
| `MEMONGO_CONTROL_API_KEY` | No | Separate credential for control-plane operations. Empty string in local development. |
| `MEMONGO_READINESS_CONTROL_LANES` | No | Comma-separated control lanes checked during readiness probes. Empty skips control-lane readiness. |
| `MEMONGO_TIMEOUT_MS` | No | Per-request timeout in milliseconds. Defaults to `10000`. |
| `MEMONGO_COMPATIBILITY_TTL_MS` | No | How long a cached compatibility check result is considered valid, in milliseconds. Defaults to `60000`. |
| `MEMONGO_ALLOW_INSECURE_LOCAL` | No | When `1`, suppresses TLS verification for local Memongo endpoints. Set only for development. |

Source: `packages/memory-bridge/src/memongo-http-client.ts` applies the timeout, credential selection, and compatibility caching; `packages/memory-bridge/src/memongo-operation-policy.ts` maps operations to credentials.

## HTTP API

The API server and TypeScript client share related but distinct settings.

| Variable | Required | Description |
| --- | --- | --- |
| `MDBRAIN_API_HOST` | No | Address used by the Node HTTP server. Defaults to `127.0.0.1`. |
| `MDBRAIN_API_PORT` | No | Port used by the Node HTTP server. Defaults to `3847`. |
| `MDBRAIN_API_KEY` | Production | Administrator bearer token for `/v1/*`. Also supplies the client or MCP bearer token when no constructor option is provided. |
| `MDBRAIN_API_SCOPED_KEYS` | No | JSON array of per-agent API-key policies that override or supplement the admin key. Each entry requires `token` and at least one of `agentIds`, `scopes`, or `scopeRefs`. |
| `MDBRAIN_API_CORS_ORIGINS` | No | Comma-separated allowed origins passed to Hono CORS middleware. Unset means no explicit origin list. |
| `MDBRAIN_API_RATE_LIMIT_MAX` | No | Maximum requests per in-memory, per-IP window. Defaults to `100`. Set `0` or negative to disable. |
| `MDBRAIN_API_RATE_LIMIT_WINDOW_MS` | No | Sliding rate-limit window in milliseconds. Defaults to `60000`. |
| `MDBRAIN_API_TRUST_PROXY` | No | When exactly `true`, use the first `X-Forwarded-For` address for rate limiting. Otherwise use `X-Real-IP` or `unknown`. Enable only behind a proxy that overwrites forwarding headers. |

Source: `apps/api/src/server.ts` defines the listen address; `apps/api/src/app.ts` defines CORS, rate limiting, authentication, and production startup checks.

When both `MDBRAIN_API_KEY` and `MDBRAIN_API_SCOPED_KEYS` are absent, development starts with a standard-tier, unrestricted in-process principal and logs a warning. Production startup fails closed.

### Scoped API-key policy shape

Each `MDBRAIN_API_SCOPED_KEYS` entry requires `token` and at least one of `agentIds`, `scopes`, or `scopeRefs`. The parser in `apps/api/src/principal.ts` accepts an array of policy objects or an object keyed by token.

```json
[
  {
    "token": "replace-with-a-secret",
    "subjectId": "service:example-agent",
    "agentIds": ["agent-1"],
    "scopes": ["tenant"],
    "scopeRefs": ["tenant-1"],
    "capabilities": ["read", "write"]
  }
]
```

Keep tokens out of documentation and source control.

## Logging

| Variable | Required | Description |
| --- | --- | --- |
| `MDBRAIN_LOG_LEVEL` | No | Log verbosity: `debug`, `info`, `warn`, or `error`. Defaults to `info`. |

Source: `packages/lib/src/logger.ts` reads the level at startup.

## Atlas and Voyage AI

MongoDB Atlas auto-embeds wiki page text using Voyage AI. Specific sub-keys take priority over the generic key.

| Variable | Required | Description |
| --- | --- | --- |
| `VOYAGE_API_KEY` | No | Generic Voyage AI API key used for auto-embedding when no sub-key is set. Use a MongoDB Atlas Model API key with the `al-` prefix. |
| `VOYAGE_API_INDEXING_KEY` | No | Voyage key used for indexing-time embeddings. Overrides `VOYAGE_API_KEY` when set. |
| `VOYAGE_API_QUERY_KEY` | No | Voyage key used for query-time embeddings. Overrides `VOYAGE_API_KEY` when set. |
| `VOYAGE_RERANK_API_KEY` | No | Voyage key for optional reranking in search recipes. |

Source: `packages/wiki-engine/src/wiki-search.ts` uses Atlas `$vectorSearch`, `$rankFusion`, and optional `$rerank`. The auto-embed model is `voyage-4-large` per `packages/wiki-engine/src/wiki-schema.ts`.

## LLM enrichment

Optional OpenAI-compatible LLM enrichment generates wiki page summaries and claims from raw memory.

| Variable | Required | Description |
| --- | --- | --- |
| `MDBRAIN_ENRICHMENT_API_KEY` | No | API key for the enrichment LLM provider. |
| `MDBRAIN_ENRICHMENT_BASE_URL` | No | OpenAI-compatible base URL. Defaults to `https://api.openai.com/v1`. |
| `MDBRAIN_ENRICHMENT_MODEL` | No | Model identifier. Defaults to `gpt-4o-mini`. |
| `MDBRAIN_ENRICHMENT_AUTH_STYLE` | No | Authentication header style. Defaults to `authorization-bearer`. |
| `MDBRAIN_ENRICHMENT_TOKEN_PARAM` | No | Token-limit parameter name. Defaults to `max_tokens`. |

## LLM smoke tests

Optional LLM configuration for real-agent smoke tests and evaluation scripts.

| Variable | Required | Description |
| --- | --- | --- |
| `MDBRAIN_LLM_API_KEY` | No | API key for the smoke-test LLM provider. |
| `MDBRAIN_LLM_BASE_URL` | No | OpenAI-compatible base URL. Defaults to `https://api.openai.com/v1`. |
| `MDBRAIN_LLM_MODEL` | No | Model identifier. Defaults to `gpt-4o-mini`. |
| `MDBRAIN_LLM_AUTH_STYLE` | No | Authentication header style. Defaults to `authorization-bearer`. |
| `MDBRAIN_LLM_TOKEN_PARAM` | No | Token-limit parameter name. Defaults to `max_tokens`. |

Source: `scripts/real-agent-smoke.ts` and `scripts/memory-eval-core.ts` use the LLM variables for optional end-to-end evaluation.

## See also

- [Data models](reference--data-models) for the records these variables configure.
- [Dependencies](reference--dependencies) for the external services behind these settings.
- [Architecture](overview--architecture) for how configuration feeds the runtime path.
- [Security](security) for trust boundaries and secret handling.
