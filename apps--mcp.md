# MCP

Active contributors: Rom Iluz

## Purpose

The MCP server exposes MDBrain's memory and wiki operations to Model Context Protocol hosts over stdio. It is a thin adapter: it declares a catalog of 30 tools with JSON schemas, then forwards each tool call to the HTTP API through `@mdbrain/client`. It owns no persistence or business logic.

The HTTP endpoints behind these tools are documented in [HTTP and MCP API surface](api), and the client SDK it depends on in [TypeScript HTTP client SDK](packages--client). The API application that receives the calls is covered in [API](apps--api).

## Directory layout

```text
apps/mcp/
├── src/
│   ├── server.ts    Tool catalog, request handlers, and stdio transport
│   └── server.test.ts
└── package.json
```

## Key abstractions

| Abstraction | Source | Responsibility |
| --- | --- | --- |
| `toolList` | `apps/mcp/src/server.ts` | Declares all 30 tool definitions with names, descriptions, and JSON schemas |
| `handleToolCall` | `apps/mcp/src/server.ts` | Maps a tool name and arguments to a typed `MdbrainClient` method, validating inputs before dispatch |
| `MdbrainClient` | `@mdbrain/client` | The HTTP client that carries each call to the API |
| `jsonResult` | `apps/mcp/src/server.ts` | Wraps a payload into MCP content and structured content |
| `parseMemoryScope` | `apps/mcp/src/server.ts` | Validates a scope string against the six memory scopes before passing it on |

## How it works

The server uses the official Model Context Protocol SDK. `apps/mcp/src/server.ts` constructs a `Server` named `mdbrain` at version `2.0.0`, declares the `tools` capability, and registers two handlers:

- `ListToolsRequestSchema` returns the full `toolList` array.
- `CallToolRequestSchema` extracts the tool name and arguments and forwards them to `handleToolCall`.

`handleToolCall` accepts an injected `MdbrainMcpClient` so the test suite can stub the HTTP layer. Each branch reads typed arguments (with `typeof` guards rather than trusting the schema blindly), calls the matching client method, and returns the result through `jsonResult`. Errors are caught and returned as `isError` results so a tool failure does not crash the host.

```mermaid
sequenceDiagram
    participant Host as MCP host
    participant Server as apps/mcp
    participant Client as MdbrainClient
    participant API as apps/api

    Host->>Server: ListTools
    Server-->>Host: 30 tool definitions
    Host->>Server: CallTool(name, args)
    Server->>Server: validate + parse args
    Server->>Client: typed method call
    Client->>API: HTTP request
    API-->>Client: JSON result
    Client-->>Server: typed response
    Server-->>Host: content + structuredContent
```

### Tool catalog

The 30 tools split into 24 memory tools and 6 wiki tools. Several memory operations ship under two names so agents can use either vocabulary: the `mdbrain_lifecycle_*` and `mdbrain_memory_*` pairs are aliases resolved through shared name sets at the top of `apps/mcp/src/server.ts`.

| Group | Tool | Maps to | Notes |
| --- | --- | --- | --- |
| Search | `mdbrain_search` | `client.search` | Semantic memory search |
| Search | `mdbrain_search_kb` | `client.searchKB` | Knowledge base search |
| Search | `mdbrain_search_detailed` | `client.searchDetailed` | Detailed search with diagnostics |
| Recall | `mdbrain_recall_conversation` | `client.recallConversation` | Conversation recall |
| Recall | `mdbrain_recall_messages` | `client.recallConversation` | Alias of the above |
| Context | `mdbrain_build_context_bundle` | `client.buildContextBundle` | Answer-ready context bundle |
| Context | `mdbrain_hydrate_active_slate` | `client.hydrateActiveSlate` | Hydrate active session slate |
| Context | `mdbrain_discovery_projection` | `client.buildDiscoveryProjection` | Discovery projection |
| Profile | `mdbrain_profile` | `client.profile` | Profile synthesis |
| State | `mdbrain_state_unified` | `client.state` | Unified memory state |
| Lifecycle | `mdbrain_lifecycle_get` / `mdbrain_memory_get` | `client.getLifecycleItem` | Get a lifecycle item |
| Lifecycle | `mdbrain_lifecycle_update` / `mdbrain_memory_update` | `client.updateLifecycleItem` | Update a lifecycle item |
| Lifecycle | `mdbrain_lifecycle_delete` / `mdbrain_memory_delete` | `client.deleteLifecycleItem` | Delete a lifecycle item |
| Lifecycle | `mdbrain_lifecycle_history` / `mdbrain_memory_history` | `client.getLifecycleHistory` | Lifecycle history |
| Writes | `mdbrain_add` | `client.add` | Add content to memory |
| Writes | `mdbrain_write_event` | `client.writeEvent` | Write a conversation event |
| Writes | `mdbrain_write_structured` | `client.writeStructured` | Write structured memory |
| Writes | `mdbrain_write_procedure` | `client.writeProcedure` | Write a procedure |
| Writes | `mdbrain_extract` | `client.extract` | Extract an event |
| Feedback | `mdbrain_memory_feedback` | `client.applyMemoryFeedback` | Apply memory feedback |
| Procedures | `mdbrain_procedure_outcome` | `client.reportProcedureOutcome` | Report a procedure outcome |
| Wiki | `mdbrain_wiki_search` | `client.wikiSearch` | Governed wiki search |
| Wiki | `mdbrain_wiki_get` | `client.wikiGet` | Get a page by slug, with format option |
| Wiki | `mdbrain_wiki_apply` | `client.wikiApply` | Create or update a page (bumps revision) |
| Wiki | `mdbrain_wiki_export_okf` | `client.wikiExportOkf` | Export an OKF bundle |
| Wiki | `mdbrain_wiki_import_okf` | `client.wikiImportOkf` | Import an OKF bundle |
| Wiki | `mdbrain_wiki_lint` | `client.wikiLint` | List pages for lint review |

Each tool's `inputSchema` is a JSON Schema object. Write tools require `idempotencyKey`; wiki tools require `scope` and `scopeRef`; `mdbrain_wiki_apply` requires `kind`, `title`, `slug`, `summary`, `body`, `frontmatter` (with a required `type`), `scope`, `scopeRef`, and `trustTier`. The `scope` field uses an enum of the six memory scopes (`session`, `user`, `agent`, `workspace`, `tenant`, `global`) wherever it applies.

### Transport and entry

`main()` creates a `StdioServerTransport` and connects the server to it. The module runs `main()` only when executed directly, checked by comparing `import.meta.url` to the entrypoint file URL, so the tool list and `handleToolCall` remain importable for tests.

## Integration points

- `apps/mcp/package.json` depends on `@mdbrain/client` and `@modelcontextprotocol/sdk`.
- Configuration is environment-based: `MDBRAIN_API_URL` sets the API base URL and `MDBRAIN_API_KEY` sets the bearer token passed to the client.
- The server calls [API](apps--api) over HTTP and inherits its authorization, rate limiting, and delivery behavior. It does not import `@mdbrain/memory-bridge` or `@mdbrain/wiki-engine` directly.
- [Trust boundaries and security](security) covers how the API key flows from the MCP host to the API.

## Entry points for modification

Add or change a tool in `apps/mcp/src/server.ts`: extend `toolList` with a new definition, then add a branch in `handleToolCall` that validates arguments and calls the matching client method. Keep argument validation explicit with `typeof` checks so a malformed host payload cannot reach the API. When a tool maps to a new API route, update [TypeScript HTTP client SDK](packages--client), [API](apps--api), and the OpenAPI spec together.

## Key source files

| File | Purpose |
| --- | --- |
| `apps/mcp/src/server.ts` | Tool catalog, request handlers, argument validation, and stdio transport |
| `apps/mcp/src/server.test.ts` | Covers tool dispatch with a stubbed client |
