# Features

Active contributors: Rom Iluz

## Purpose

MDBrain exposes four cross-cutting capabilities that span packages and apps rather than living in one module. The governed wiki manages scoped, evidence-bearing knowledge pages. Hybrid retrieval ranks those pages by combining vector and lexical search with optional reranking and graph expansion. Context delivery turns durable memory into bounded prompt inputs and records new conversations with replay-safe receipts. Agent integrations adapt all of the above for MCP hosts, AI SDK consumers, and OpenAI-compatible clients. These pages trace each capability end to end without repeating the internal reference material in the [packages](packages) and [apps](apps) sections.

## Capability map

| Capability | What it provides | Detail page |
| --- | --- | --- |
| Governed wiki | Scoped pages, trust tiers, role and department permissions, contradiction detection, supersession audit trail, backlinks | [Governed wiki](features--governed-wiki) |
| Hybrid retrieval | Vector and lexical search, reciprocal rank fusion, native and app-side reranking, multi-hop graph expansion, graceful fallback | [Hybrid retrieval](features--hybrid-retrieval) |
| Context delivery | Token-budgeted context bundles, delivery intent state machine, receipt-gated wiki promotion, bounded reconciler, idempotency | [Context delivery](features--context-delivery) |
| Agent integrations | 30 MCP tools, AI SDK tool factories, Vercel and OpenAI middleware, web console | [Agent integrations](features--agent-integrations) |

## How the capabilities connect

```mermaid
graph LR
    Agent[Agent or application] --> Integration[Client, MCP, or middleware]
    Integration --> API[Mdbrain API]
    API --> MemoryBridge[Memory bridge]
    MemoryBridge --> Memongo[Remote Memongo]
    API --> WikiEngine[Wiki engine]
    WikiEngine --> MongoDB[(MongoDB wiki collections)]
    Memongo --> Context[Context bundles and trust metadata]
    MongoDB --> Wiki[Governed wiki pages]
    Context --> Agent
    Wiki --> Agent
    API --> Delivery[Delivery reconciler]
    Delivery --> MemoryBridge
    Delivery --> WikiEngine
```

`apps/api/src/routes/v1.ts` is the meeting point for the HTTP routes. It delegates durable-memory work through `packages/memory-bridge/src/mdbrain-bridge.ts` and wiki work through exports from `packages/wiki-engine/src/index.ts`. `packages/client/src/client.ts`, `apps/mcp/src/server.ts`, and `packages/tools/src/index.ts` adapt that API for application code and agents.

## Integration points

- The [architecture overview](overview--architecture) describes how the system topology connects these capabilities.
- The [API reference](api) documents the HTTP boundary used by all four capabilities.
- The [wiki engine package](packages--wiki-engine) covers the module-level implementation of governed wiki and retrieval.
- The [memory bridge package](packages--memory-bridge) covers the remote Memongo gateway used by context delivery.
- The [security model](security) explains bearer principals, scope grants, and capabilities.

## Entry points for modification

Start with the feature page for the user-visible behavior, then follow its key source table to the owning app or package. Changes to an HTTP contract usually touch `apps/api/src/routes/v1.ts`, `apps/api/src/openapi-spec.ts`, and `packages/client/src/client.ts`; changes exposed to agents may also require `apps/mcp/src/server.ts` or `packages/tools/src/index.ts`.

## Key source files

| File | Purpose |
| --- | --- |
| `apps/api/src/routes/v1.ts` | Connects public HTTP operations to memory and wiki capabilities |
| `packages/memory-bridge/src/mdbrain-bridge.ts` | Adapts Mdbrain operations to the remote Memongo gateway |
| `packages/wiki-engine/src/index.ts` | Exports the governed wiki and retrieval capability surface |
| `packages/client/src/client.ts` | Provides the typed TypeScript API client |
| `apps/mcp/src/server.ts` | Exposes 30 memory and wiki operations as MCP tools |
| `packages/tools/src/index.ts` | Supplies AI SDK-compatible tool factories and middleware exports |
