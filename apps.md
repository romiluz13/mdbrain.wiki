# Apps

Active contributors: Rom Iluz

## Purpose

MDBrain ships four runnable applications around one shared platform: a central HTTP API, a stdio MCP adapter, a Next.js web application, and a Mintlify documentation site. The API owns runtime orchestration and the only direct access to the memory and wiki packages. The other apps either call the API over HTTP, render product content from it, or document it.

The wider boundaries behind these applications are in [System architecture and request flows](overview--architecture). Package internals live under [Governed wiki engine](packages--wiki-engine) and [Pinned Memongo HTTP gateway](packages--memory-bridge); endpoint contracts under [HTTP and MCP API surface](api); and hosting details under [Deployment and CI/CD](deployment).

## Directory layout

```text
apps/
├── api/   Hono HTTP API, authorization, and delivery reconciler
├── mcp/   Model Context Protocol server over stdio
├── web/   Next.js marketing site, demos, and live console
└── docs/  Mintlify MDX product documentation
```

## Key abstractions

| Abstraction | Source | Role |
| --- | --- | --- |
| `createApp` | `apps/api/src/app.ts` | Composes the Hono application, middleware stack, probes, and v1 router |
| `createV1Router` | `apps/api/src/routes/v1.ts` | Implements the memory, lifecycle, wiki, and admin routes |
| `handleToolCall` | `apps/mcp/src/server.ts` | Maps an MCP tool name and arguments to a typed client call |
| `RootLayout` | `apps/web/app/layout.tsx` | Establishes global metadata and the React shell for all web routes |
| Mintlify navigation | `apps/docs/docs.json` | Defines docs branding, tabs, navigation groups, and redirects |

## How it works

```mermaid
graph LR
    MCP["apps/mcp"] -->|MdbrainClient| API["apps/api"]
    Console["apps/web /console"] -->|browser HTTP| API
    API -->|memory ops| Bridge["@mdbrain/memory-bridge"]
    API -->|wiki ops| Wiki["@mdbrain/wiki-engine"]
    Marketing["apps/web static routes"] --> Reader
    Docs["apps/docs MDX"] -->|Mintlify| Reader
```

The API is the only application that imports `@mdbrain/memory-bridge` and `@mdbrain/wiki-engine`. The MCP server and the live console talk to the API through `@mdbrain/client`, so they stay thin adapters. The marketing routes and the Mintlify docs are static content surfaces that link into the repository and the API contract rather than calling it at runtime.

| Application | Runtime boundary | Entry point | Role |
| --- | --- | --- | --- |
| [API](apps--api) | Hono on Node or Cloudflare Workers | `apps/api/src/server.ts` | Authenticates requests, exposes v1 routes, coordinates memory and wiki work, and reconciles durable writes |
| [MCP](apps--mcp) | Model Context Protocol over stdin/stdout | `apps/mcp/src/server.ts` | Publishes 30 tools backed by `@mdbrain/client` |
| [Web](apps--web) | Next.js 15 and React 19 through OpenNext | `apps/web/app/layout.tsx` | Hosts the marketing landing, system atlas, comparison guide, retrieval demo, and a browser-side console |
| [Docs](apps--docs) | Mintlify static MDX | `apps/docs/docs.json` | Publishes conceptual, setup, integration, and HTTP API documentation |

## Integration points

- `apps/api/package.json` depends on `@mdbrain/lib`, `@mdbrain/memory-bridge`, and `@mdbrain/wiki-engine`.
- `apps/mcp/package.json` depends on `@mdbrain/client` and the Model Context Protocol SDK.
- `apps/web/package.json` depends on `@mdbrain/client` for the live console and OpenNext for Cloudflare deployment.
- `apps/docs/package.json` uses Mintlify plus repository scripts for integrity and validation checks.
- All four apps share the [TypeScript HTTP client SDK](packages--client) contract indirectly: the MCP server and console call it directly, and the docs describe the same endpoints.

## Entry points for modification

Pick the application by deployment boundary. Change request handling in `apps/api/src/app.ts` or `apps/api/src/routes/v1.ts`, agent tool exposure in `apps/mcp/src/server.ts`, web routes under `apps/web/app/`, and documentation navigation or prose under `apps/docs/`. When a change crosses an application boundary, update the shared package first and keep each app a thin adapter. Check [Deployment and CI/CD](deployment) before changing runtime configuration, and [Trust boundaries and security](security) before changing authorization or request handling.

## Key source files

| File | Purpose |
| --- | --- |
| `apps/api/src/server.ts` | Starts the HTTP server and delivery reconciler, then drains both on shutdown |
| `apps/api/src/app.ts` | Builds the Hono application and middleware stack |
| `apps/api/src/routes/v1.ts` | Implements all versioned HTTP operations |
| `apps/mcp/src/server.ts` | Defines the tool catalog and runs the stdio MCP server |
| `apps/web/app/layout.tsx` | Defines the Next.js root layout and metadata |
| `apps/web/app/page.tsx` | Renders the marketing landing page |
| `apps/docs/docs.json` | Configures the Mintlify site and navigation |
