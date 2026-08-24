# Dependencies

MDBrain is a Bun workspace with four applications and six packages. `package.json` declares Node.js `>=20.19.0`, Bun `1.2.5`, and the `apps/*` and `packages/*` workspace globs. Turborepo runs package scripts in dependency order.

Counts below are direct manifest entries, not transitive lockfile packages. An internal dependency includes both `workspace:*` references and pinned `@mdbrain/*` versions used by publishable packages.

## Workspace dependency graph

The diagram shows runtime workspace edges only. Dashed lines are development-only dependencies (test or build helpers from another workspace).

```mermaid
graph TD
    subgraph Apps
        API["apps/api"]
        MCP["apps/mcp"]
        Web["apps/web"]
        Docs["apps/docs"]
    end

    subgraph Packages
        Bridge["@mdbrain/memory-bridge"]
        Wiki["@mdbrain/wiki-engine"]
        Client["@mdbrain/client"]
        Tools["@mdbrain/tools"]
        Lib["@mdbrain/lib"]
        Memory["@mdbrain/memory"]
    end

    API --> Bridge
    API --> Wiki
    API --> Lib
    MCP --> Client
    Web --> Client
    Bridge --> Lib
    Wiki --> Lib
    Tools --> Client
    Memory --> Client
    Memory --> Bridge

    Bridge -.->|dev| Client
    Bridge -.->|dev| Tools
```

Publishable packages use exact `2.0.0` internal versions where their npm artifacts must depend on other published MDBrain packages. Private applications use `workspace:*`.

| Consumer | Internal dependency | Why it exists |
| --- | --- | --- |
| `apps/api` | `@mdbrain/lib` | Shared scopes, types, logging, and utility behavior. |
| `apps/api` | `@mdbrain/memory-bridge` | Version-pinned server-side access to Memongo. |
| `apps/api` | `@mdbrain/wiki-engine` | Wiki storage, governance, revisions, search, delivery, and mutation intents. |
| `apps/mcp` | `@mdbrain/client` | Typed calls from stdio MCP tools to the HTTP API. |
| `apps/web` | `@mdbrain/client` | Browser-side console access and shared response types. |
| `packages/memory-bridge` | `@mdbrain/lib` | Shared memory scope and configuration types. |
| `packages/wiki-engine` | `@mdbrain/lib` | Shared logger and common types. |
| `packages/tools` | `@mdbrain/client` | API transport behind AI SDK tool definitions and middleware. |
| `packages/mdbrain-memory` | `@mdbrain/client`, `@mdbrain/memory-bridge` | Convenience re-export of both surfaces. |

## Runtime dependencies per package

| Package | Runtime deps | Peer deps |
| --- | ---: | ---: |
| `@mdbrain/client` | 0 (zero production dependencies) | 0 |
| `@mdbrain/lib` | 0 (zero production dependencies) | 0 |
| `@mdbrain/memory-bridge` | 1 (`@mdbrain/lib`) | 0 |
| `@mdbrain/wiki-engine` | 3 (`@mdbrain/lib`, `js-yaml`, `mongodb`) | 0 |
| `@mdbrain/tools` | 2 (`@mdbrain/client`, `zod`) | 1 (`ai` >= 5.0.0) |
| `@mdbrain/memory` | 2 (`@mdbrain/client`, `@mdbrain/memory-bridge`) | 0 |

`packages/client` and `packages/lib` intentionally have no production dependencies. `packages/memory-bridge` has no external production dependency; its HTTP transport uses platform APIs and its only runtime manifest edge is `@mdbrain/lib`.

## External runtime dependencies

| Dependency | Used by | Why it exists |
| --- | --- | --- |
| `hono` | `apps/api` | HTTP routing, middleware, request contexts, and responses. |
| `@hono/node-server` | `apps/api` | Runs the Hono fetch application on Node.js. |
| `tsx` | `apps/api`, `apps/mcp` | Executes TypeScript entry points directly for start and development scripts. |
| `@modelcontextprotocol/sdk` | `apps/mcp` | Implements the stdio MCP server and tool protocol. |
| `next` | `apps/web` | Web application framework and production build. |
| `react`, `react-dom` | `apps/web` | Web interface rendering. |
| `gsap` | `apps/web` | Marketing and demo animation. |
| `mongodb` | `packages/wiki-engine` | MongoDB client, sessions, collections, indexes, validators, and search-index administration. |
| `js-yaml` | `packages/wiki-engine` | Reads and writes YAML used by OKF interchange. |
| `zod` | `packages/tools` | Defines validated AI tool input schemas. |
| `ai` | `packages/tools` (peer) | Vercel AI SDK integration; version `>=5.0.0` required when that adapter is used. |

## Development and build dependencies

| Dependency | Scope | Why it exists |
| --- | --- | --- |
| `typescript` | Root and every TypeScript workspace | Type checking and package compilation. |
| `vitest` | Applications and packages with tests | Unit and integration test runner. |
| `@types/node` | Node-facing workspaces | Node.js type declarations. |
| `@biomejs/biome` | Root | Repository linting and formatting. |
| `turbo` | Root | Monorepo task graph and caching. |
| `fast-check` | Root | Property-based tests used by repository scripts. |
| `@playwright/test`, `@axe-core/playwright` | `apps/web` | Browser end-to-end and accessibility tests. |
| `@vitejs/plugin-react` | `apps/web` | React integration for the Vitest/Vite test pipeline. |
| `@types/react`, `@types/react-dom` | `apps/web` | React TypeScript declarations. |
| `@opennextjs/cloudflare`, `wrangler` | `apps/web` | Builds, previews, and deploys the Next.js application as a Cloudflare Worker. |
| `mintlify` | `apps/docs` | Local product-documentation development. |
| `@types/js-yaml` | `packages/wiki-engine` | Type declarations for `js-yaml`. |
| `ai`, `@ai-sdk/provider` | `packages/tools` | Builds and tests optional AI SDK integrations. |

Exact versions and version ranges remain authoritative in the corresponding package manifests and `bun.lock`.

## External service dependencies

| Service | Role | Source |
| --- | --- | --- |
| MongoDB Atlas | Stores wiki documents, revisions, and intents. Atlas Search or Atlas Local provides vector search, hybrid search, reranking, and graph-enriched retrieval. | `packages/wiki-engine/src/wiki-store.ts`, `docker/mongodb/` |
| Memongo | Owns long-term memory storage and retrieval behind a pinned HTTP contract. Deployed separately from this repository. | `packages/memory-bridge/src/memongo-runtime.ts`, `docs/contracts/memongo/` |
| Voyage AI | Supplies auto-embeddings and optional reranking through MongoDB Atlas. | `packages/wiki-engine/src/wiki-schema.ts`, `packages/wiki-engine/src/wiki-search.ts` |
| Cloudflare Workers | Hosts the API, MCP configuration, and the OpenNext web build. | `apps/api/wrangler.jsonc`, `apps/mcp/wrangler.jsonc`, `apps/web/wrangler.jsonc` |
| Mintlify | Renders the product documentation. | `apps/docs/docs.json` |

The wiki requires a replica set or sharded MongoDB deployment for transactions. Vector and Atlas Search features additionally require Atlas or a local `mongot` profile. The API also requires network access to the separately operated Memongo service.

## See also

- [Configuration](reference--configuration) for the variables that point at these services.
- [Architecture](overview--architecture) for how dependencies participate in the runtime path.
- [Build system and CI](how-to-contribute--tooling) for how Turborepo, Biome, and Vitest run across the workspace.
- [Security](security) for trust boundaries between these services.
