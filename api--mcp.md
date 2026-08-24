# MCP tools

The MCP server is a stdio adapter over `@mdbrain/client`. It publishes 30 agent-friendly tool definitions, validates selected enum inputs, calls the HTTP API, and serializes each result as JSON text. The server never accesses memory or wiki storage directly; its only authority is the bearer credential supplied to `MdbrainClient`.

## Runtime and configuration

`apps/mcp/src/server.ts` creates an MCP `Server` named `mdbrain` at version `2.0.0` and connects it to `StdioServerTransport`. Its `MdbrainClient` reads `MDBRAIN_API_URL` and `MDBRAIN_API_KEY`, so authentication, scoping, rate limits, governance, and server errors are identical to direct HTTP calls.

The default API URL is `http://127.0.0.1:3847` when `MDBRAIN_API_URL` is absent. The bearer token is optional only when the API itself is running in trusted development mode. Deployment and environment details are covered by the [MCP app](apps--mcp), [API](api), and [configuration](reference--configuration) pages.

## Connecting from Claude Desktop

Add the MDBrain MCP server to `claude_desktop_config.json` (macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "mdbrain": {
      "command": "node",
      "args": ["--import", "tsx", "apps/mcp/src/server.ts"],
      "cwd": "/path/to/mdbrain",
      "env": {
        "MDBRAIN_API_URL": "http://127.0.0.1:3847",
        "MDBRAIN_API_KEY": "your-api-key"
      }
    }
  }
}
```

The `cwd` should point to the repository root so `@mdbrain/client` resolves from the workspace. The `start` script in `apps/mcp/package.json` runs `node --import tsx src/server.ts`, which is equivalent. After saving the config, restart Claude Desktop and the 30 `mdbrain_*` tools become available.

## Connecting from Cursor

Add the server to Cursor's MCP settings (`Settings` > `MCP` > `Add new MCP server`):

- **Name:** `mdbrain`
- **Type:** `stdio`
- **Command:** `node --import tsx apps/mcp/src/server.ts`
- **Working directory:** `/path/to/mdbrain`
- **Environment variables:** `MDBRAIN_API_URL=http://127.0.0.1:3847`, `MDBRAIN_API_KEY=your-api-key`

Cursor discovers the tool list through the MCP `ListTools` request and surfaces them in chat. See [agent integrations](features--agent-integrations) for broader integration patterns.

## Search and recall tools

| Tool | Description | HTTP endpoint |
| --- | --- | --- |
| `mdbrain_search` | General scoped memory search | `POST /v1/search` |
| `mdbrain_search_kb` | Knowledge-base search over imported reference documents | `POST /v1/search-kb` |
| `mdbrain_search_detailed` | Full CRAG search pipeline with scored results, trust annotations, and source provenance | `POST /v1/search-detailed` |
| `mdbrain_recall_conversation` | Search and retrieve past conversation messages with canonical citations | `POST /v1/recall-conversation` |
| `mdbrain_recall_messages` | Semantic alias for `mdbrain_recall_conversation` | `POST /v1/recall-conversation` |

`mdbrain_search` accepts `query`, `agentId`, `limit`, `minScore`, `scope`, and `scopeRef`. `mdbrain_search_detailed` exposes the named search recipe and execution overrides through `searchConfig` but not every family-specific HTTP filter. `mdbrain_recall_conversation` and `mdbrain_recall_messages` are aliases that call the same client method; they do not create separate data paths. The server clamps recall and history limits to 1–200 before dispatch.

## Conversation and direct write tools

| Tool | Description | HTTP endpoint | Required arguments |
| --- | --- | --- | --- |
| `mdbrain_add` | Add a user message to memory | `POST /v1/add` | `content`, `idempotencyKey` |
| `mdbrain_write_event` | Write a conversation event of any role | `POST /v1/write-event` | `role` (`user`/`assistant`/`system`/`tool`), `body`, `idempotencyKey` |
| `mdbrain_write_structured` | Write a structured-memory entry directly | `POST /v1/write-structured` | `entry` |
| `mdbrain_write_procedure` | Write a step-by-step procedure | `POST /v1/write-procedure` | `entry` |

`mdbrain_add` and `mdbrain_write_event` use their caller-supplied idempotency keys for same-key retries through the client transport. Both accept `agentId`, `sessionId`, `scope`, `scopeRef`, and `requestId`. Direct structured and procedure writes are unkeyed upserts and are not automatically retried.

## Lifecycle and memory aliases

Several tools have semantic aliases so agents can discover the same operation under either lifecycle or memory language. Each alias pair calls the same client method and endpoint.

| Tool | Description | HTTP endpoint |
| --- | --- | --- |
| `mdbrain_lifecycle_get` | Get the current structured memory or procedure for a stable handle | `POST /v1/lifecycle/get` |
| `mdbrain_memory_get` | Semantic alias for `mdbrain_lifecycle_get` | `POST /v1/lifecycle/get` |
| `mdbrain_lifecycle_update` | Update a structured memory or procedure, creating a new revision and preserving history | `POST /v1/lifecycle/update` |
| `mdbrain_memory_update` | Semantic alias for `mdbrain_lifecycle_update` | `POST /v1/lifecycle/update` |
| `mdbrain_lifecycle_delete` | Invalidate the current version and preserve history (not a hard delete) | `POST /v1/lifecycle/delete` |
| `mdbrain_memory_delete` | Semantic alias for `mdbrain_lifecycle_delete` | `POST /v1/lifecycle/delete` |
| `mdbrain_lifecycle_history` | Fetch ordered revision history for a structured memory or procedure | `POST /v1/lifecycle/history` |
| `mdbrain_memory_history` | Semantic alias for `mdbrain_lifecycle_history` | `POST /v1/lifecycle/history` |

All lifecycle and memory tools require a `handle` argument carrying the full stable handle returned by a prior get or history call. The handle object must include `family`, `id`, `agentId`, `scope`, `scopeRef`, `revision`, `state`, and either `structured.{type,key}` or `procedure.{procedureId}`. Update tools also require a `patch` object whose shape depends on the handle family.

Lifecycle deletion uses invalidate-with-history semantics even though its authorization capability is `hard-delete`. The `invalidatedBy` argument is optional metadata about why the current version was invalidated.

## Feedback and procedure outcome tools

| Tool | Description | HTTP endpoint | Required arguments |
| --- | --- | --- | --- |
| `mdbrain_procedure_outcome` | Record whether a procedure succeeded or failed | `POST /v1/procedures/outcome` | `handle` (procedure family), `success` (boolean) |
| `mdbrain_memory_feedback` | Apply `confirm`, `correct`, or `irrelevant` feedback to a structured memory | `POST /v1/memory/feedback` | `handle` (structured family), `signal` |

`correct` feedback requires a `patch` argument with the same structured lifecycle patch fields as a lifecycle update. `irrelevant` can carry optional `invalidatedBy` provenance. Both tools accept optional `note` and `actorRole` (`user`/`assistant`/`system`) arguments.

## Context and state tools

| Tool | Description | HTTP endpoint |
| --- | --- | --- |
| `mdbrain_profile` | Synthesize a profile from memory (preferences, decisions, facts, todos, entities, episodes) | `POST /v1/profile` |
| `mdbrain_state_unified` | Get all three state surfaces (profile, blocks, bundle) in one call | `GET /v1/state` |
| `mdbrain_hydrate_active_slate` | Load the highest-salience active memories for the current session | `POST /v1/hydrate-active-slate` |
| `mdbrain_discovery_projection` | Build an entity-brief, topic-brief, what-changed, or contradiction-report | `POST /v1/discovery-projection` |
| `mdbrain_build_context_bundle` | Build a prompt-ready context bundle from memory | `POST /v1/context-bundle` |

`mdbrain_discovery_projection` requires `kind` (`entity-brief`/`topic-brief`/`what-changed`/`contradiction-report`); entity and topic briefs also require `query`. `mdbrain_build_context_bundle` is the broadest prompt-assembly tool and can include profile and discovery sections. Its `mode` argument accepts `full` or `wake-up`; `wake-up` returns a compact 250-token projection for session start. See [context delivery](features--context-delivery) for the feature flow.

## Wiki tools

| Tool | Description | HTTP behavior | Required arguments |
| --- | --- | --- | --- |
| `mdbrain_wiki_search` | Hybrid search over the wiki (vector + full-text + RRF fusion) with governance filters | `POST /v1/wiki/search` | `query` |
| `mdbrain_wiki_get` | Get a wiki page by slug (JSON, Markdown, or HTML) | `GET /v1/wiki/{slug}` | `slug`, `scope`, `scopeRef` |
| `mdbrain_wiki_apply` | Create or update a wiki page (bumps revision on update) | `POST /v1/wiki`, then `PATCH` on `409` | `kind`, `title`, `slug`, `summary`, `body`, `frontmatter`, `scope`, `scopeRef`, `trustTier` |
| `mdbrain_wiki_export_okf` | Export wiki pages to an OKF bundle on disk | `POST /v1/wiki/okf-export` | `scope`, `scopeRef`, `outDir` |
| `mdbrain_wiki_import_okf` | Import an OKF bundle directory into the wiki | `POST /v1/wiki/okf-import` | `bundleDir`, `scope`, `scopeRef`, `trustTier`, `okfBundleId` |
| `mdbrain_wiki_lint` | List wiki pages and unresolved contradictions for review | `GET /v1/wiki/lint` | `scope`, `scopeRef` |

The MCP surface does not expose wiki list, delete, or revision-history tools. It also does not expose the memory extraction endpoint or the delivery-administration endpoint. Call the [wiki HTTP API](api--wiki) or [TypeScript client](packages--client) when those operations are needed.

`mdbrain_wiki_apply` requires a complete page shape because it may need to create the page. The client first tries create; only `409` triggers the PATCH fallback. Import requires a valid trust tier and the API's `change-permissions` authorization. Export is governance-filtered and requires the API's `export` capability. See [wiki endpoints](api--wiki) for endpoint semantics.

## Result and error behavior

Every tool response includes JSON serialized into an MCP text content item. Recall, lifecycle, outcome, and feedback paths also use `structuredContent`, wrapping array payloads as `{ items }` and scalar payloads as `{ value }`. Consumers should treat the text JSON as the common representation across all tools.

`handleToolCall` in `apps/mcp/src/server.ts` catches validation, transport, and API errors and returns:

```json
{
  "content": [
    {
      "type": "text",
      "text": "{\"error\":\"message\"}"
    }
  ],
  "structuredContent": {
    "error": "message"
  },
  "isError": true
}
```

Because the MCP process uses `MdbrainClient`, safe reads may retry transient transport failures and HTTP `429` or `503` responses within one total deadline. `mdbrain_add` and `mdbrain_write_event` use their caller-supplied idempotency keys for same-key retries. Lifecycle, feedback, wiki mutation, and direct-write tools are not automatically retried.

Unknown tool names return an MCP error result rather than throwing out of the request handler. Input schemas catch required fields for tool discovery, while `handleToolCall` performs selected runtime checks and the HTTP API remains the authoritative validator.

## Scope and security

Tool callers can pass the same six memory scopes as HTTP callers: `session`, `user`, `agent`, `workspace`, `tenant`, and `global`. The API key's grants still constrain these values. Wiki tools require explicit scope identity where the corresponding endpoint requires it, and all wiki reads remain subject to trust and permission governance.

The MCP server never receives a privileged storage handle. Its only authority is the bearer credential supplied to `MdbrainClient`, which keeps the trust boundary at the HTTP API. See [security](security) for key policy and [governed wiki](features--governed-wiki) for page visibility.

## Key source files

| File | Purpose |
| --- | --- |
| `apps/mcp/src/server.ts` | MCP tool declarations, aliases, argument normalization, dispatch, and result serialization |
| `packages/client/src/client.ts` | MCP-to-HTTP method implementations |
| `packages/client/src/types.ts` | Public memory, lifecycle, recall, and context request types |
| `packages/client/src/transport.ts` | API URL, bearer header, deadlines, retries, and transport errors |
| `apps/api/src/routes/v1.ts` | Authoritative runtime validation and endpoint semantics |
| `apps/api/src/app.ts` | Authentication, scope authorization, and capability checks |

## Related pages

- [API](api)
- [Memory endpoints](api--memory)
- [Wiki endpoints](api--wiki)
- [MCP app](apps--mcp)
- [Hono HTTP API server](apps--api)
- [TypeScript client SDK](packages--client)
- [Agent integrations](features--agent-integrations)
- [Cross-cutting capabilities](features)
- [Environment variables](reference--configuration)
- [Trust boundaries](security)
