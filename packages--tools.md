# Tools

Active contributors: Rom Iluz

## Purpose

`@mdbrain/tools` wraps the `@mdbrain/client` HTTP SDK in AI SDK tool factories and middleware. It provides three integration surfaces: a set of Vercel AI SDK tool definitions for function-calling agents, a Vercel AI SDK middleware that injects memory context into every model call, and an OpenAI-compatible middleware that wraps any client matching the OpenAI chat completions shape. The package depends on `@mdbrain/client` and `zod` at runtime, with `ai` >=5.0.0 as a peer dependency.

## Directory layout

```
packages/tools/src/
  index.ts          Tool factory + subpath re-exports
  write-event.ts    Fire-and-forget write-event helper
  vercel/
    index.ts        withMdbrain middleware (transformParams, wrapGenerate, wrapStream)
  openai/
    index.ts        createOpenAIMiddleware (Proxy-based wrapper)
```

The package's `exports` map exposes three entry points: `.` (the tool factory and re-exports), `./vercel` (the Vercel middleware), and `./openai` (the OpenAI middleware).

## Key abstractions

| Abstraction | File | Role |
|---|---|---|
| `createMdbrainTools` | `packages/tools/src/index.ts` | Returns a `MdbrainToolSet` of Vercel AI SDK tools |
| `MdbrainToolSet` | `packages/tools/src/index.ts` | `Record<string, Tool>` mapping tool names to definitions |
| `withMdbrain` | `packages/tools/src/vercel/index.ts` | Vercel AI SDK middleware wrapping a `LanguageModelV2` |
| `createOpenAIMiddleware` | `packages/tools/src/openai/index.ts` | Proxy wrapper for OpenAI-compatible clients |
| `MdbrainCoreOptions` | `packages/tools/src/vercel/index.ts` | Shared options: `apiUrl`, `apiKey`, `userId`, `agentId`, `mode` |
| `fireWriteEvent` | `packages/tools/src/write-event.ts` | Fire-and-forget conversation event writer |
| `MdbrainWriteFailure` | `packages/tools/src/write-event.ts` | Failure descriptor for write-event errors |

## Tool factory

`createMdbrainTools(client)` in `packages/tools/src/index.ts` returns a record of 14 Vercel AI SDK tools, each with a Zod `inputSchema` and an `execute` function that delegates to the corresponding `MdbrainClient` method:

| Tool | Client method | Description |
|---|---|---|
| `mdbrain_search` | `search` | Hybrid memory retrieval |
| `mdbrain_search_kb` | `searchKB` | Knowledge-base chunk search |
| `mdbrain_add` | `add` | Append a user message |
| `mdbrain_write_event` | `writeEvent` | Write a full conversation event (any role) |
| `mdbrain_profile` | `profile` | Synthesize an agent profile |
| `mdbrain_build_context_bundle` | `buildContextBundle` | Build a prompt-ready context bundle |
| `mdbrain_recall_conversation` | `recallConversation` | Search past conversation messages |
| `mdbrain_lifecycle_get` | `getLifecycleItem` | Fetch a lifecycle item by handle |
| `mdbrain_lifecycle_update` | `updateLifecycleItem` | Revision-aware update |
| `mdbrain_lifecycle_delete` | `deleteLifecycleItem` | Invalidate with history |
| `mdbrain_lifecycle_history` | `getLifecycleHistory` | Revision history |
| `mdbrain_procedure_outcome` | `reportProcedureOutcome` | Record procedure success/failure |
| `mdbrain_memory_feedback` | `applyMemoryFeedback` | Confirm, correct, or irrelevant signal |
| `mdbrain_state_unified` | `state` | Profile, blocks, and bundle in one call |

The Zod schemas enforce the same constraints as the client types — for example, `lifecycleHandleSchema` is a union of `structuredHandleSchema` and `procedureHandleSchema`, and `structuredLifecyclePatchSchema` uses `.refine()` to ensure at least one field is present. The tools return simplified shapes where appropriate: `mdbrain_search` returns `{ results }` rather than the full envelope.

## Vercel AI SDK middleware

`withMdbrain(model, options)` in `packages/tools/src/vercel/index.ts` wraps a `LanguageModelV2` using `wrapLanguageModel` from the `ai` package. The middleware has three hooks:

```mermaid
flowchart LR
    subgraph transformParams
        A[Extract user query] --> B[Fetch context bundle]
        B --> C[Prepend Memory Context system message]
    end
    subgraph wrapGenerate
        D[Run doGenerate] --> E[Fire write user]
        E --> F[Fire write assistant]
    end
    subgraph wrapStream
        G[Run doStream] --> H[Fire write user]
        H --> I[Pipe stream through TransformStream]
        I --> J[Fire write assistant on flush]
    end
```

- **`transformParams`** — extracts the last user message from the prompt, calls `/v1/context-bundle` to fetch rendered memory, and prepends a `[Memory Context]` system message. The fetch is cached in an LRU (50 entries, 60-second TTL) keyed by user ID and a hash of the query.
- **`wrapGenerate`** — after `doGenerate()` completes, fire-and-forget writes both the user query and the assistant response text to `/v1/write-event`.
- **`wrapStream`** — after `doStream()` starts, fire-and-forget writes the user query, then pipes the response stream through a `TransformStream` that accumulates text deltas and fires the assistant write on flush.

The `mode` option controls context bundle behavior: `"full"` (default when a user query is present) includes query evidence, while `"wake-up"` provides session-scoped context without query evidence. Context fetch failures are swallowed — an empty string is returned so the model call proceeds without memory.

## OpenAI-compatible middleware

`createOpenAIMiddleware(client, options)` in `packages/tools/src/openai/index.ts` wraps any client matching the `{ chat: { completions: { create } } }` shape using nested `Proxy` objects. The proxy intercepts `chat.completions.create()`:

1. Extracts the last user message from `params.messages`.
2. Fetches a context bundle and prepends a `[Memory Context]` system message.
3. Calls the original `create` with the enriched messages.
4. Fire-and-forget writes the user query, and for non-streaming calls, the assistant response text.

The middleware does not require the `openai` package as a dependency — it accepts any object matching the shape. Streaming calls inject context but do not save assistant text (stream chunks are not interceptable via Proxy); callers should use `writeEvent` manually or switch to the Vercel middleware for native stream interception.

## Write-event helper

`packages/tools/src/write-event.ts` provides `fireWriteEvent(options, role, body)`, a fire-and-forget function that POSTs to `/v1/write-event` with an auto-generated `Idempotency-Key`. It retries once on retryable HTTP errors (408, 429, 5xx) or network failures. On permanent failure, it calls `options.onWriteError` if provided, otherwise logs a warning. The function never throws — it catches all errors so a failed memory write cannot crash the host application.

## How it fits together

```mermaid
graph TD
    Agent[Agent application] -->|creates| Tools["createMdbrainTools(client)"]
    Agent -->|wraps model| Vercel["withMdbrain(model, opts)"]
    Agent -->|wraps client| OpenAI["createOpenAIMiddleware(client, opts)"]
    Tools -->|delegates| Client["@mdbrain/client"]
    Vercel -->|fetch context + write events| API["MDBrain API /v1"]
    OpenAI -->|fetch context + write events| API
    WriteEvent["fireWriteEvent"] -->|POST /v1/write-event| API
```

## Integration points

- [Client](packages--client) — the SDK that every tool and middleware delegates to
- [MCP stdio adapter](apps--mcp) — alternative integration path using MCP tools
- [MCP tools and AI SDK integrations](features--agent-integrations) — agent integration guide
- [HTTP and MCP API surface](api) — the endpoints the tools and middleware call
- [System architecture](overview--architecture) — tools position in the topology

## Entry points for modification

- **Add a new tool**: define a Zod schema, add an entry to the object returned by `createMdbrainTools` in `packages/tools/src/index.ts`, and add a re-export if the type is needed externally.
- **Change context caching**: modify the LRU cache constants (`MAX_CACHE_SIZE`, `CACHE_TTL_MS`) or the `cacheGet`/`cacheSet` functions in `packages/tools/src/vercel/index.ts`.
- **Change write-event retry logic**: modify the loop in `writeEvent()` in `packages/tools/src/write-event.ts`.
- **Add a new middleware target**: create a new subdirectory under `packages/tools/src/`, add it to the `exports` map in `packages/tools/package.json`, and re-export from `packages/tools/src/index.ts`.

## Key source files

| File | Lines | Role |
|---|---|---|
| `packages/tools/src/index.ts` | 420 | Tool factory with 14 tools and subpath re-exports |
| `packages/tools/src/vercel/index.ts` | 200 | Vercel AI SDK middleware with LRU cache |
| `packages/tools/src/openai/index.ts` | 150 | OpenAI-compatible Proxy middleware |
| `packages/tools/src/write-event.ts` | 85 | Fire-and-forget write-event helper |
