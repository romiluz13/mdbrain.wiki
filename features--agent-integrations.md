# Agent integrations

Active contributors: Rom Iluz

## Purpose

MDBrain can be called as a typed HTTP client, exposed as MCP tools, inserted around model calls as middleware, or operated through the web console. Each surface converges on the same API rather than opening a separate database connection, which keeps authentication, scope enforcement, durable-write behavior, and remote Memongo compatibility in one place.

See the [apps](apps) and [packages](packages) sections for deployment and ownership details, the [API](api) for the route contract, and the [security model](security) for trust boundaries.

## Key abstractions

| Abstraction | Source | Role |
| --- | --- | --- |
| `MdbrainClient` | `packages/client/src/client.ts` | Typed TypeScript client covering the full HTTP surface |
| `toolList` | `apps/mcp/src/server.ts` | Static array of 30 MCP tool definitions with JSON schemas |
| `handleToolCall` | `apps/mcp/src/server.ts` | Dispatch function mapping tool name to client method |
| `createMdbrainTools` | `packages/tools/src/index.ts` | Factory returning Vercel AI SDK `tool` objects backed by a client |
| `withMdbrain` | `packages/tools/src/vercel/index.ts` | Vercel AI SDK language-model middleware for automatic context injection |
| `createOpenAIMiddleware` | `packages/tools/src/openai/index.ts` | OpenAI-compatible proxy for automatic context injection |

## Integration surfaces

| Surface | Intended caller | Main behavior |
| --- | --- | --- |
| `MdbrainClient` | TypeScript applications | Typed methods over the complete supported HTTP surface |
| MCP server | MCP-capable agents (Claude Desktop, Cursor, etc.) | 30 named tools over stdio |
| AI SDK tools | Vercel AI SDK agents | 14 tool objects backed by an existing client |
| Vercel middleware | AI SDK language models | Injects context and captures user and assistant turns |
| OpenAI middleware | OpenAI-compatible clients | Proxies chat completions to inject context and capture non-streamed turns |
| Web console | Operators and developers | Interactive health, search, profile, write, and wiki inspection |

## End-to-end flow

```mermaid
graph LR
    App[TypeScript app] --> Client[MdbrainClient]
    MCPHost[MCP host] --> MCP[MCP stdio server]
    AISDK[AI SDK agent] --> Tools[createMdbrainTools]
    VercelModel[AI SDK model] --> Vercel[withMdbrain middleware]
    OpenAIApp[OpenAI app] --> OpenAI[OpenAI middleware]
    Operator[Operator] --> Web[Web console]
    Client --> API[Mdbrain API]
    MCP --> Client
    Tools --> Client
    Vercel --> API
    OpenAI --> API
    Web --> Client
    API --> Memory[Memory bridge and Memongo]
    API --> Wiki[Governed wiki]
```

## TypeScript client

`MdbrainClient` in `packages/client/src/client.ts` is the base integration. It covers memory search, detailed search, knowledge-base search, conversation recall, profile and state views, active slate, discovery projections, context bundles, event writes, lifecycle operations, feedback, and wiki operations. The client is constructed with a base URL and API key, defaulting to `MDBRAIN_API_URL` and `MDBRAIN_API_KEY` environment variables.

`buildContextBundle` maps to `POST /v1/context-bundle`, sending agent ID, query, scope, session ID, token budget, section caps, discovery and profile flags, time range, and mode. Wiki methods include `wikiSearch`, `wikiGet`, `wikiApply`, `wikiLint`, `wikiDelete`, `wikiImportOkf`, and `wikiExportOkf`. `wikiApply` is a client-side upsert: it attempts `POST /v1/wiki`, catches a 409 duplicate slug, and issues `PATCH /v1/wiki/:slug`.

## MCP tools

`apps/mcp/src/server.ts` starts an MCP server over stdio using `@modelcontextprotocol/sdk` and constructs one `MdbrainClient` for tool execution. The server name is `mdbrain` version `2.0.0`. Tool definitions in the `toolList` array specify JSON schemas for input validation; `handleToolCall` dispatches each tool name to the matching client method and returns JSON as MCP text content. Errors are returned as error results rather than crashing the server.

The 30 tools break down as 24 memory tools and 6 wiki tools:

**Memory tools (24):**

| Tool | Purpose |
| --- | --- |
| `mdbrain_search` | Search memory with scope and score filters |
| `mdbrain_search_kb` | Search knowledge base chunks only |
| `mdbrain_search_detailed` | Full CRAG pipeline with scored results, trust annotations, and provenance |
| `mdbrain_add` | Add a user message to memory with idempotency |
| `mdbrain_write_event` | Write a conversation event with any role |
| `mdbrain_profile` | Synthesize a profile from memory |
| `mdbrain_build_context_bundle` | Build a prompt-ready context bundle |
| `mdbrain_recall_conversation` | Search past messages with time, session, and role filters |
| `mdbrain_recall_messages` | Semantic alias for `mdbrain_recall_conversation` |
| `mdbrain_hydrate_active_slate` | Load highest-salience active memories |
| `mdbrain_discovery_projection` | Build entity-brief, topic-brief, what-changed, or contradiction-report |
| `mdbrain_state_unified` | Get profile, blocks, and bundle in one call |
| `mdbrain_write_structured` | Write a structured memory entry directly |
| `mdbrain_write_procedure` | Write a step-by-step procedure |
| `mdbrain_lifecycle_get` | Get current structured memory or procedure by handle |
| `mdbrain_memory_get` | Semantic alias for `mdbrain_lifecycle_get` |
| `mdbrain_lifecycle_update` | Update memory or procedure, preserving revision history |
| `mdbrain_memory_update` | Semantic alias for `mdbrain_lifecycle_update` |
| `mdbrain_lifecycle_delete` | Invalidate with history (soft delete) |
| `mdbrain_memory_delete` | Semantic alias for `mdbrain_lifecycle_delete` |
| `mdbrain_lifecycle_history` | Fetch ordered revision history |
| `mdbrain_memory_history` | Semantic alias for `mdbrain_lifecycle_history` |
| `mdbrain_procedure_outcome` | Record procedure success or failure |
| `mdbrain_memory_feedback` | Apply confirm, correct, or irrelevant feedback |

**Wiki tools (6):**

| Tool | Purpose |
| --- | --- |
| `mdbrain_wiki_search` | Hybrid search over wiki pages with governance filters |
| `mdbrain_wiki_get` | Get a wiki page by slug in JSON, markdown, or HTML |
| `mdbrain_wiki_apply` | Create or update a wiki page (upsert by slug and scope) |
| `mdbrain_wiki_lint` | List wiki pages for lint review, including stale and superseded entries |
| `mdbrain_wiki_export_okf` | Export wiki pages to an OKF bundle on disk |
| `mdbrain_wiki_import_okf` | Import an OKF bundle directory into the wiki |

Several memory tools have semantic aliases (for example, `mdbrain_memory_get` mirrors `mdbrain_lifecycle_get`). These provide natural naming for agents that think in terms of "memory" rather than "lifecycle" while dispatching to the same client method.

## AI SDK tool factories

`createMdbrainTools` in `packages/tools/src/index.ts` returns a record of Vercel AI SDK `tool` objects backed by a supplied `MdbrainClient`. It provides 14 tools focused on memory workflows: search, knowledge-base search, add, write-event, profile, context bundle, conversation recall, lifecycle get, update, delete, and history, procedure outcome, memory feedback, and unified state. Each tool has a Zod input schema and an `execute` function that calls the corresponding client method. Wiki-specific tools are available through the MCP server, not this tool factory.

## Vercel middleware

`withMdbrain` in `packages/tools/src/vercel/index.ts` wraps a `LanguageModelV2` with `wrapLanguageModel` from the `ai` package. The middleware has three hooks:

- **`transformParams`**: Before generation or streaming, extracts the latest text user part from the prompt, requests `POST /v1/context-bundle`, and prepends the returned rendering as a `[Memory Context]` system message. A 50-entry, 60-second in-process LRU cache is keyed by user and query hash to avoid redundant bundle fetches. Failed context requests return an empty string, so the model call proceeds without memory.
- **`wrapGenerate`**: After a non-streaming call, saves the user message and assistant response to `/v1/write-event` via `fireWriteEvent`.
- **`wrapStream`**: After a streaming call, saves the user message immediately and collects text deltas through a `TransformStream`. When the stream flushes, the full assistant text is written.

`MdbrainCoreOptions` configures the API URL, API key, user ID, optional agent ID, mode (`wake-up` or `full`), and an `onWriteError` callback. Mode selection is contextual: when a user query is present and mode is not explicitly `wake-up`, the middleware uses `full` mode; otherwise it defaults to `wake-up`.

## OpenAI middleware

`createOpenAIMiddleware` in `packages/tools/src/openai/index.ts` wraps any client matching the `{ chat: { completions: { create } } }` shape. It uses a nested `Proxy` to intercept `chat.completions.create` calls. Before the call, it extracts the latest user message, fetches a context bundle, and prepends it as a `[Memory Context]` system message. After a non-streaming call, it records the user message and assistant response through `fireWriteEvent`.

Streaming calls receive context injection but cannot have their assistant text intercepted through this proxy. The source comments recommend using `writeEvent` manually or switching to the Vercel middleware for streaming callers.

`fireWriteEvent` in `packages/tools/src/write-event.ts` creates a new idempotency key, retries once on network errors, 408, 429, or 5xx responses, and reports the final failure through `onWriteError` or `console.warn` without rejecting the model call.

## How agents connect

Agents connect through three primary paths:

- **MCP hosts** (Claude Desktop, Cursor, Continue, etc.): The MCP server runs as a stdio process. The host discovers tools via `ListToolsRequestSchema` and invokes them via `CallToolRequestSchema`. Configuration points the host at the server entry point with `MDBRAIN_API_URL` and `MDBRAIN_API_KEY` environment variables.
- **Vercel AI SDK agents**: Application code calls `createMdbrainTools(client)` to get tool objects the agent can invoke, or wraps a model with `withMdbrain(model, options)` for automatic context injection on every call.
- **OpenAI-compatible agents**: Application code wraps its OpenAI client with `createOpenAIMiddleware(client, options)` for automatic context injection and conversation capture.

All remote paths require an appropriate bearer principal when API authentication is configured. Scope and capability checks occur in the API even when the integration has already validated its local input.

## Integration points

- [Context delivery](features--context-delivery) defines the bundle and write-receipt contracts used by middleware and tools.
- [Governed wiki](features--governed-wiki) defines the page operations exposed through the client, MCP server, and console.
- [Hybrid retrieval](features--hybrid-retrieval) explains the wiki search that `mdbrain_wiki_search` invokes.
- The [MCP app](apps--mcp), [client package](packages--client), and [tools package](packages--tools) pages cover package ownership and exports.

## Entry points for modification

Add or change HTTP client methods in `packages/client/src/client.ts`. Add MCP-facing tools in both the `toolList` definition array and the `handleToolCall` dispatch function in `apps/mcp/src/server.ts`. Add AI SDK tools in `packages/tools/src/index.ts` with a Zod schema and execute callback. Change automatic prompt injection in `packages/tools/src/vercel/index.ts` or `packages/tools/src/openai/index.ts`, and keep shared write reporting in `packages/tools/src/write-event.ts`. For a public contract change, update `apps/api/src/routes/v1.ts` and `apps/api/src/openapi-spec.ts` alongside the client and MCP server.

## Key source files

| File | Purpose |
| --- | --- |
| `packages/client/src/client.ts` | Typed high-level API methods and response models |
| `packages/client/src/types.ts` | Public operation input types |
| `apps/mcp/src/server.ts` | MCP tool catalog, validation, dispatch, and stdio entry point |
| `packages/tools/src/index.ts` | AI SDK tool factory and middleware exports |
| `packages/tools/src/vercel/index.ts` | Vercel AI SDK context and write middleware |
| `packages/tools/src/openai/index.ts` | OpenAI-compatible context and write proxy |
| `packages/tools/src/write-event.ts` | Best-effort conversation write helper shared by both middlewares |
