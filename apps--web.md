# Web

Active contributors: Rom Iluz

## Purpose

`@mdbrain/web` is the Next.js application that hosts the MDBrain marketing site, an interactive retrieval demo, a sourced comparison field guide, and a browser-side console for the live API. It is a private package that depends on `@mdbrain/client` for the console and ships as a Cloudflare Worker through OpenNext.

The API it talks to is covered in [API](apps--api), the client SDK in [TypeScript HTTP client SDK](packages--client), and hosting in [Deployment and CI/CD](deployment).

## Directory layout

```text
apps/web/
├── app/
│   ├── layout.tsx                      Root layout and global metadata
│   ├── page.tsx                        Marketing landing page
│   ├── globals.css
│   ├── landing.module.css
│   ├── console/
│   │   ├── page.tsx                    Live API console (client component)
│   │   └── overview.ts                 Overview loader for health and OpenAPI
│   ├── compare/
│   │   ├── page.tsx                    Sourced comparison field guide
│   │   └── compare.module.css
│   ├── demo/
│   │   ├── page.tsx                    Retrieval autopsy demo
│   │   ├── demo.module.css
│   │   └── components/
│   │       ├── retrieval-autopsy.tsx   Guided retrieval walkthrough
│   │       ├── context-bundle.tsx      Context bundle visual
│   │       └── result-stack.tsx        Result stack visual
│   ├── components/
│   │   ├── system-atlas.tsx            Interactive architecture map
│   │   └── scenario-explorer.tsx       Accessible proof-scenario tabs
│   └── lib/marketing/                  Architecture, comparison, and demo data
├── next.config.ts
├── open-next.config.ts
├── wrangler.jsonc
└── package.json
```

## Key abstractions

| Abstraction | Source | Responsibility |
| --- | --- | --- |
| `RootLayout` | `apps/web/app/layout.tsx` | Sets the HTML shell, OpenGraph and Twitter metadata, and site URL from `NEXT_PUBLIC_SITE_URL` |
| `Home` | `apps/web/app/page.tsx` | Renders the marketing landing with hero, thesis, architecture rail, proof scenarios, MongoDB capabilities, comparison table, evidence ledger, and quickstart |
| `SystemAtlas` | `apps/web/app/components/system-atlas.tsx` | Interactive SVG map of the six architecture stages with click and focus selection |
| `ScenarioExplorer` | `apps/web/app/components/scenario-explorer.tsx` | Keyboard-accessible tabbed scenario viewer with arrow and Home/End navigation |
| `Home` (console) | `apps/web/app/console/page.tsx` | Browser-side console that builds a `MdbrainClient` and runs overview, search, KB, profile, write, and wiki actions |
| `loadOverview` | `apps/web/app/console/overview.ts` | Fetches `/health` and `/openapi.json` and counts documented paths and operations |
| `ComparePage` | `apps/web/app/compare/page.tsx` | Renders the sourced field guide across three comparison categories |
| `DemoPage` | `apps/web/app/demo/page.tsx` | Renders the retrieval autopsy with a verdict table and the `RetrievalAutopsy` component |

## How it works

The app has two kinds of routes: static marketing and documentation content, and one live console that calls the API from the browser.

```mermaid
graph LR
    subgraph Static routes
        Landing["/"] --> Atlas[SystemAtlas]
        Landing --> Scenarios[ScenarioExplorer]
        Landing --> Comparison["/compare"]
        Demo["/demo"] --> Autopsy[RetrievalAutopsy]
    end
    subgraph Live console
        Console["/console"] --> Client["@mdbrain/client"]
        Console --> Overview["loadOverview"]
    end
    Client -->|HTTP| API["apps/api"]
    Overview -->|fetch| API
```

### Marketing landing

`apps/web/app/page.tsx` composes the landing page from data modules in `apps/web/app/lib/marketing/`. It opens with a hero pairing a copy block with `SystemAtlas`, then a thesis section framing four fragmentation problems (retrieval without history, memory without governance, graphs without evidence, wikis without recall). The architecture section renders the six stages as a rail, each linking to its source. A proof section uses `ScenarioExplorer` to walk through executable scenarios that link to repository tests. A MongoDB capabilities section explains `$vectorSearch`, `$search`, `$rankFusion`, `$graphLookup`, transactions, and the document model. A comparison table and an evidence ledger (distinguishing `IMPLEMENTED`, `RUNTIME-GATED`, and `EXTERNAL` claims) close the page before a quickstart terminal block.

### System atlas

`apps/web/app/components/system-atlas.tsx` renders an SVG with six positioned nodes — `sources`, `api`, `wiki`, `memory`, `mongodb`, and `context` — connected by concentric circles and a hexagonal path. Clicking or focusing a node updates an `aria-live` detail panel with the stage's title, description, capability, and source link. It is a client component that holds the active stage in local state.

### Comparison field guide

`apps/web/app/compare/page.tsx` groups named comparisons into three categories — Company context, Agent memory, and Open knowledge — and for each product states where it is stronger and where MDBrain is different, with a first-party source link and verification date. A method aside declares first-party sources, public architecture scope, and a differences-not-parity posture. A closing boundary section acknowledges that MDBrain is a blueprint rather than a managed product.

### Retrieval autopsy demo

`apps/web/app/demo/page.tsx` presents a guided synthetic simulation of governed retrieval for coding agents. It loads `demoScenario` from `apps/web/app/lib/marketing/demo-scenario.js` and renders the `RetrievalAutopsy` component from `apps/web/app/demo/components/retrieval-autopsy.tsx`, supported by `context-bundle.tsx` and `result-stack.tsx`. A verdict table contrasts ordinary retrieval (dead page ranked first, buried conflicts, citation only) with MDBrain (superseded page excluded, conflict exposed, inspectable context bundle). The page is explicit that the demo is synthetic with no customer data.

### Live console

`apps/web/app/console/page.tsx` is a client component that instantiates `MdbrainClient` with a configurable base URL and optional API key. It defaults to `NEXT_PUBLIC_MDBRAIN_API_URL` or `http://127.0.0.1:3847`. Six tabs drive actions: overview refreshes health and OpenAPI metrics through `loadOverview`, search and KB run semantic searches, profile synthesizes a profile, write adds a test event, and wiki fetches a page by slug or lists pages. Results render in a JSON output panel. `apps/web/app/console/overview.ts` counts OpenAPI paths and HTTP operations from the `/openapi.json` response.

## Integration points

- `apps/web/package.json` depends on `@mdbrain/client` (workspace), `next` 15, `react` 19, and `gsap` for animation. Dev runs on port 3040.
- `apps/web/next.config.ts` transpiles `@mdbrain/client`, supports a static export when `MDBRAIN_WEB_STATIC_EXPORT=true`, and aliases `.js` imports to `.ts`/`.tsx` so workspace TypeScript packages resolve in the Next.js webpack config.
- The console calls [API](apps--api) directly from the browser; the API's CORS setting (`MDBRAIN_API_CORS_ORIGINS`) must include the console origin.
- Deployment uses OpenNext for Cloudflare: `apps/web/open-next.config.ts` calls `defineCloudflareConfig()`, and `apps/web/wrangler.jsonc` targets a worker named `mdbrain` with `nodejs_compat` and `global_fetch_strictly_public` flags, an `ASSETS` binding, and a self-reference service binding. See [Deployment and CI/CD](deployment).
- Tests use Vitest for units and Playwright with `@axe-core/playwright` for end-to-end accessibility checks.

## Entry points for modification

Change marketing content in `apps/web/app/page.tsx` and the data modules under `apps/web/app/lib/marketing/`. Adjust the architecture visualization in `apps/web/app/components/system-atlas.tsx`, proof scenarios in `apps/web/app/components/scenario-explorer.tsx`, and the demo in `apps/web/app/demo/`. Console behavior lives in `apps/web/app/console/page.tsx` and `apps/web/app/console/overview.ts`. Deployment configuration is split between `apps/web/next.config.ts`, `apps/web/open-next.config.ts`, and `apps/web/wrangler.jsonc`.

## Key source files

| File | Purpose |
| --- | --- |
| `apps/web/app/layout.tsx` | Root layout, global metadata, and site URL |
| `apps/web/app/page.tsx` | Marketing landing page |
| `apps/web/app/components/system-atlas.tsx` | Interactive six-stage architecture map |
| `apps/web/app/components/scenario-explorer.tsx` | Keyboard-accessible proof-scenario tabs |
| `apps/web/app/console/page.tsx` | Browser-side live API console |
| `apps/web/app/console/overview.ts` | Health and OpenAPI overview loader |
| `apps/web/app/compare/page.tsx` | Sourced comparison field guide |
| `apps/web/app/demo/page.tsx` | Retrieval autopsy demo |
| `apps/web/app/demo/components/retrieval-autopsy.tsx` | Guided retrieval walkthrough component |
| `apps/web/next.config.ts` | Next.js configuration and static export toggle |
| `apps/web/open-next.config.ts` | OpenNext Cloudflare configuration |
| `apps/web/wrangler.jsonc` | Cloudflare Worker deployment configuration |
| `apps/web/package.json` | Dependencies and scripts |
