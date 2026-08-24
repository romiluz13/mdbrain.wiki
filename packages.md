# Packages

Active contributors: Rom Iluz

## Purpose

MDBrain is a Turborepo/Bun monorepo whose workspace packages publish typed TypeScript libraries around two boundaries: trusted server code reaches Memongo through `@mdbrain/memory-bridge`, while any application — agent, MCP host, web console — reaches MDBrain through `@mdbrain/client`. The remaining packages fill supporting roles: `@mdbrain/tools` wraps the client in AI SDK tool factories, `@mdbrain/lib` supplies shared utilities consumed by the server-side packages, `@mdbrain/wiki-engine` owns the governed wiki, and `@mdbrain/memory` is a convenience re-export facade.

## Package map

| Package | Version | Description | Runtime deps |
|---|---|---|---|
| `@mdbrain/lib` | 2.0.0 | Shared types and utilities | none |
| `@mdbrain/client` | 2.0.0 | TypeScript HTTP client SDK | none |
| `@mdbrain/memory-bridge` | 2.0.0 | Versioned Memongo HTTP gateway | `@mdbrain/lib` |
| `@mdbrain/tools` | 2.0.0 | AI SDK tool helpers | `@mdbrain/client`, `zod`; peer: `ai` >=5.0.0 |
| `@mdbrain/wiki-engine` | 2.0.0 | Governed LLM wiki and MongoDB store | `@mdbrain/lib`, `js-yaml`, `mongodb` |
| `@mdbrain/memory` | 2.0.0 | Convenience re-export facade | `@mdbrain/client`, `@mdbrain/memory-bridge` |

All six packages are ESM (`"type": "module"`), Apache-2.0 licensed, and build with the workspace TypeScript compiler to `dist/`. The `exports` field in each `package.json` gates public entry points — only `@mdbrain/tools` exposes subpath exports (`./vercel`, `./openai`) in addition to the root.

## Dependency graph

```mermaid
graph TD
    Lib["@mdbrain/lib"]
    Client["@mdbrain/client"]
    Bridge["@mdbrain/memory-bridge"]
    Tools["@mdbrain/tools"]
    Wiki["@mdbrain/wiki-engine"]
    Memory["@mdbrain/memory"]

    Bridge --> Lib
    Wiki --> Lib
    Tools --> Client
    Memory --> Client
    Memory --> Bridge
```

`@mdbrain/lib` and `@mdbrain/client` are leaf packages with no internal workspace dependencies, which keeps them publishable and tree-shakeable. `@mdbrain/memory-bridge` and `@mdbrain/wiki-engine` both depend on `@mdbrain/lib` for shared types and utilities. `@mdbrain/tools` depends on `@mdbrain/client` only — it never touches server-side code. `@mdbrain/memory` pulls in both the client and the bridge so a single import gives access to every memory operation. See [reference/dependencies.md](reference--dependencies) for the full external dependency graph.

## Entry point guidance

### Consumer application or agent

Import `@mdbrain/client` for a zero-dependency HTTP client:

```ts
import { MdbrainClient } from "@mdbrain/client"
const client = new MdbrainClient({ baseUrl: "http://127.0.0.1:3847" })
```

If you are building Vercel AI SDK tools, import `@mdbrain/tools` and pass the client to `createMdbrainTools`. See [features/agent-integrations.md](features--agent-integrations).

### Server-side integration (trusted code)

Import `@mdbrain/memory-bridge` to call Memongo from the API server or MCP server. The package exports adapter functions from `packages/memory-bridge/src/mdbrain-bridge.ts` that dispatch through a singleton gateway. See [Memory bridge](packages--memory-bridge).

### One-import convenience

`@mdbrain/memory` re-exports everything from `@mdbrain/client` and `@mdbrain/memory-bridge`:

```ts
export * from "@mdbrain/memory-bridge"
export * from "@mdbrain/client"
```

This is the package to reach for when you want both the client SDK and the server-side gateway from a single dependency. Because it bundles both sides, it is heavier than importing either package alone.

### Shared utilities

`@mdbrain/lib` exports auth helpers, concurrency control, env parsing, error formatting, a subsystem logger, MIME detection, path resolution, secret redaction, retry logic, and SSRF protection. It also publishes subpath exports `@mdbrain/lib/types` and `@mdbrain/lib/types/memory` for type-only imports. See [Lib](packages--lib).

## Per-package pages

- [Memory bridge](packages--memory-bridge) — pinned Memongo 2.0.1 contract, HTTP client, operation policy, readiness
- [Client](packages--client) — zero-dependency HTTP client SDK, transport, typed methods
- [Tools](packages--tools) — AI SDK tool factories, Vercel and OpenAI middleware
- [Lib](packages--lib) — shared utilities and types
- [Governed wiki engine](wiki-engine/index.md) — wiki pages, OKF, search, governance

## Integration points

- [System architecture](overview--architecture) — how packages compose in the runtime topology
- [Hono HTTP API server](apps--api) — calls `@mdbrain/memory-bridge` and `@mdbrain/wiki-engine`
- [MCP stdio adapter](apps--mcp) — calls the API through `@mdbrain/client`
- [Next.js web console](apps--web) — calls the API through `@mdbrain/client`
- [HTTP and MCP API surface](api) — the endpoints these packages target
- [Trust boundaries](security) — which packages are trusted vs untrusted

## Key source files

| File | Role |
|---|---|
| `packages/lib/src/index.ts` | Barrel export for all shared utilities |
| `packages/client/src/index.ts` | Barrel export for the client SDK |
| `packages/memory-bridge/src/mdbrain-bridge.ts` | Stable compatibility adapter to Memongo |
| `packages/tools/src/index.ts` | AI SDK tool factory and subpath re-exports |
| `packages/mdbrain-memory/src/index.ts` | Two-line re-export facade |
| `packages/wiki-engine/src/index.ts` | Wiki engine public surface |
