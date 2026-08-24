# Docs

Active contributors: Rom Iluz

## Purpose

`@mdbrain/docs` is the Mintlify documentation site for MDBrain. It publishes conceptual, setup, integration, and HTTP API documentation as MDX, configured through a single `docs.json`. The build runs repository integrity and validation scripts rather than compiling code.

It documents the applications in [API](apps--api), [MCP](apps--mcp), and [Web](apps--web), the packages under [Governed wiki engine](packages--wiki-engine) and [Pinned Memongo HTTP gateway](packages--memory-bridge), and the endpoint contracts in [HTTP and MCP API surface](api).

## Directory layout

```text
apps/docs/
├── docs.json              Mintlify site configuration
├── introduction.mdx       Product overview and memory taxonomy
├── quickstart.mdx         Local setup, add/search loop, and common endpoints
├── package.json           Mintlify dev and validation scripts
├── api/
│   └── overview.mdx       HTTP API reference
├── concepts/
│   ├── framework.mdx      Company Brain framework contract
│   ├── memory-taxonomy.mdx Memory type taxonomy
│   ├── memory.mdx         Memory storage and retrieval concepts
│   └── architecture.mdx   Packages and data flow
└── guides/
    ├── company-brain.mdx  Applying MDBrain across apps, agents, and teams
    ├── writeback-policy.mdx Writeback and promotion policy
    ├── adapters.mdx       Connecting MCP clients and AI apps safely
    ├── cli-memory.mdx     Exposing memory to MCP-compatible clients
    ├── memory-config.mdx  Memory configuration
    └── open-source.mdx    Supported open-source map
```

## Key abstractions

| Abstraction | Source | Responsibility |
| --- | --- | --- |
| `docs.json` | `apps/docs/docs.json` | Defines branding, colors, icons, navbar, navigation tabs and groups, redirects, theme, and styling |
| Navigation tabs | `apps/docs/docs.json` | Organizes pages into a Documentation tab (Getting Started and Guides anchors) and an API Reference tab (Endpoints anchor) |
| `introduction.mdx` | `apps/docs/introduction.mdx` | Frames MDBrain as a MongoDB-native Company Brain memory framework and links to concepts and guides |
| `quickstart.mdx` | `apps/docs/quickstart.mdx` | Walks through cloning, starting the database and API, and the add/search loop with TypeScript and cURL examples |
| Integrity check | `scripts/check-docs-integrity.mjs` | Build script that validates the documentation |
| Mintlify validation | `scripts/validate-mintlify-build.mjs` | Validates the Mintlify configuration |

## How it works

Mintlify renders the MDX files into a hosted documentation site driven by `apps/docs/docs.json`. The configuration sets the site name to "Mdbrain | MongoDB-native AI Memory", a green palette (`#00684A` dark, `#00ED64` light), Lucide icons, a GitHub navbar link, and a `mint` theme with breadcrumb eyebrows. A non-permanent redirect sends `/` to `/introduction`.

Navigation is organized into two tabs:

```mermaid
graph TD
    Docs["apps/docs/docs.json"] --> Tab1["Documentation tab"]
    Docs --> Tab2["API Reference tab"]
    Tab1 --> GS["Getting Started anchor"]
    GS --> Overview["Overview group: introduction, quickstart"]
    GS --> Concepts["Concepts group: framework, memory-taxonomy, memory, architecture"]
    Tab1 --> Guides["Guides anchor"]
    Guides --> CB["Company Brain: company-brain, writeback-policy, adapters"]
    Guides --> MCP["MCP: cli-memory"]
    Guides --> Cfg["Configuration: memory-config, open-source"]
    Tab2 --> Endpoints["Endpoints anchor"]
    Endpoints --> MemApi["Memory API: api/overview"]
```

The introduction frames the product as a MongoDB-native Company Brain memory framework and lists what it stores: episodic events, semantic facts, procedural playbooks, workspace knowledge, and provenance. It emphasizes that integrations are read by default and that writes require explicit intent, and it scopes benchmark evidence to selected MemPalace retrieval-lane results only.

The quickstart covers prerequisites (Node 20+, Bun 1.2+, Docker, a compatible Memongo 2.0.1 deployment), starting the local MongoDB stack, configuring environment variables, and booting the API at `http://127.0.0.1:3847`. It verifies with `/health` and `/ready`, then shows the add/search loop in both TypeScript (via `@mdbrain/client`) and cURL. It also documents the optional operator console (`apps/web` on port 3040) and the MCP server, plus a common endpoints table.

## Integration points

- `apps/docs/package.json` depends on Mintlify (`mintlify@^4.2.112`) and runs `mintlify dev` on port 3003.
- The build script (`scripts/check-docs-integrity.mjs`) and validation script (`scripts/validate-mintlify-build.mjs`) live at the repository root and run as `bun run build` and `bun run validate:mintlify`.
- MDX pages link to the same GitHub repository, the same endpoints documented in [HTTP and MCP API surface](api), and the same applications covered in [API](apps--api), [MCP](apps--mcp), and [Web](apps--web).
- The quickstart assumes the local stack from [Deployment and CI/CD](deployment) and the runtime boundaries in [System architecture and request flows](overview--architecture).

## Entry points for modification

Change site branding, navigation, or redirects in `apps/docs/docs.json`. Add or edit conceptual content under `apps/docs/concepts/`, guides under `apps/docs/guides/`, and API reference in `apps/docs/api/overview.mdx`. Update `apps/docs/introduction.mdx` and `apps/docs/quickstart.mdx` when the product pitch or setup steps change. When a new page is added, register it in the `navigation` section of `docs.json` so it appears in the sidebar, and keep the common endpoints table in the quickstart aligned with the OpenAPI spec.

## Key source files

| File | Purpose |
| --- | --- |
| `apps/docs/docs.json` | Mintlify site configuration and navigation |
| `apps/docs/introduction.mdx` | Product overview and memory taxonomy |
| `apps/docs/quickstart.mdx` | Local setup and add/search loop |
| `apps/docs/api/overview.mdx` | HTTP API reference |
| `apps/docs/concepts/framework.mdx` | Company Brain framework contract |
| `apps/docs/concepts/memory-taxonomy.mdx` | Memory type taxonomy |
| `apps/docs/concepts/memory.mdx` | Memory storage and retrieval concepts |
| `apps/docs/concepts/architecture.mdx` | Packages and data flow |
| `apps/docs/guides/company-brain.mdx` | Applying MDBrain across apps, agents, and teams |
| `apps/docs/guides/writeback-policy.mdx` | Writeback and promotion policy |
| `apps/docs/guides/adapters.mdx` | Connecting MCP clients and AI apps safely |
| `apps/docs/guides/cli-memory.mdx` | Exposing memory to MCP-compatible clients |
| `apps/docs/guides/memory-config.mdx` | Memory configuration |
| `apps/docs/guides/open-source.mdx` | Supported open-source map |
| `apps/docs/package.json` | Mintlify dev and validation scripts |
