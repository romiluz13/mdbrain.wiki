# OKF and connectors

Active contributors: Rom Iluz

## Purpose

`packages/wiki-engine/src/okf.ts` implements OKF (Open Knowledge Format) bundle import and export, making wiki pages portable as directories of markdown concept files. `packages/wiki-engine/src/wiki-connectors.ts` defines the source connector interface and six concrete implementations for ingesting external knowledge into wiki pages. `packages/wiki-engine/src/filesystem-containment.ts` prevents path traversal during filesystem writes. `packages/wiki-engine/src/wiki-map-pointer.ts` generates and injects a wiki map block into agent instruction files.

## Directory layout

```text
packages/wiki-engine/src/
├── okf.ts                       OKF bundle import and export (1,221 lines)
├── wiki-connectors.ts           Six connectors and registry (549 lines)
├── filesystem-containment.ts    Path traversal prevention
└── wiki-map-pointer.ts          Wiki map block generation and injection
```

## OKF interchange

OKF is the portable projection of wiki pages. The MDBrain internal `wiki_pages` schema is a strict superset of OKF — export to import round-trips structure, but unexpressible fields (embedding, backlinks, trustTier, permissions) stay in MongoDB.

An OKF bundle is a directory of concept `.md` files. Each file has YAML frontmatter and a markdown body. The concept ID is the file path with `.md` removed (for example, `tables/users.md` becomes `tables/users`). Reserved files `index.md` (directory listing) and `log.md` (update history) are handled separately.

Frontmatter requires `type`; recommended fields are `title`, `description`, `resource`, `tags`, and `timestamp`. The v0.2 provenance vocabulary adds `status` (`draft`/`stable`/`deprecated`), `generated` (`{by, at}`), `verified` (one or a list of `{by, at}`), `stale_after` (`YYYY-MM-DD`), and `sources` (array of source references). Actor Convention strings are `<producer>/<version>` for agents, `human:<id>` for people, `process:<id>` for automated processes.

### Import

`importOkfBundle(handle, bundleDir, opts)` reads a bundle directory and upserts each concept as a wiki page:

```mermaid
sequenceDiagram
    participant API
    participant Import as importOkfBundle
    participant FS as filesystem
    participant Bridge as wiki-bridge

    API->>Import: bundleDir + scope
    Import->>Import: validateOkfPath against allowed roots
    Import->>FS: readBundleConcepts (walk + parse)
    Import->>Import: parseIndexRelationships
    loop Each concept
        Import->>Bridge: getWikiPage (upsert check)
        alt Page exists with okfConceptId
            Import->>Bridge: updateWikiPage
        else Page exists without okfConceptId
            Import-->>API: error (refuse to clobber manual page)
        else No page
            Import->>Bridge: createWikiPage
        end
    end
```

Key behaviors:

- `validateOkfPath` rejects paths containing `..` traversal and resolves the directory against `MDBRAIN_OKF_ALLOWED_ROOTS`. With no allowed roots configured, it refuses unless `MDBRAIN_OKF_ALLOW_UNRESTRICTED=true` is set for local-first dev.
- `readBundleConcepts` enforces bundle-level DoS caps: `MAX_BUNDLE_FILES = 10,000` and `MAX_BUNDLE_TOTAL_BYTES = 200 MiB`. Per-file cap is `MAX_CONCEPT_BYTES = 1 MiB`. YAML frontmatter is capped at 256 KiB. Exceeding a bundle-level cap aborts the whole import.
- `splitFrontmatter` parses YAML with `js-yaml`'s `DEFAULT_SCHEMA` (safe schema) to prevent unsafe tag execution. js-yaml v4 uses references for aliases, so the "billion laughs" attack is not viable.
- Date-like fields (`generated.at`, `stale_after`, `sources[].last_modified`) are coerced back to strings because js-yaml auto-parses unquoted ISO and YYYY-MM-DD values into `Date` objects.
- `verified` is normalized to a list per spec section 5.2: a bare `{by, at}` mapping becomes a one-element list.
- `parseIndexRelationships` groups concept links under headings and treats concepts under the same heading as siblings with `relates_to` relationships.
- `conceptToWikiInput` preserves unknown frontmatter keys as extensions but rejects keys starting with `$` or containing `.` (invalid MongoDB field names).
- The import loop runs inside a MongoDB transaction when a session is provided or when the handle has a client. A page mutation that fails after starting is treated as strict — swallowing a post-write failure would commit a page without required evidence.

### Export

`exportOkfBundle(handle, opts)` writes wiki pages back to an OKF bundle directory:

- Lists all pages in the scope (paginated internally via `listAllWikiPages` with `state: "all"`).
- Filters through `filterPagesByGovernance` — there is no ungoverned export mode. Every exported page is one the requester could read via a governed GET.
- `wikiPageToOkfMarkdown` serializes each page back to frontmatter + body. Extension keys (`entityTypes`, `privacyTier`) round-trip; internal-only fields (embedding, backlinks, trustTier, permissions) never appear in frontmatter.
- `buildIndexMarkdown` writes `index.md` with links to all concepts.
- `writeContainedFiles` writes all files beneath the validated output directory.

### OKF result types

`OkfImportResult` reports `imported`, `skipped`, `conceptIds`, and per-concept `errors`. `OkfExportResult` reports `dir`, `exported`, `files`, and optionally `fileContents` when `returnContent` is true.

## Six connectors

`packages/wiki-engine/src/wiki-connectors.ts` defines the `SourceConnector` interface with four methods: `authenticate()`, `discover(cursor?)`, `ingest(sources, opts)`, and `mapPermissions(source)`. Six concrete implementations cover different external knowledge sources:

| Connector | Config | Auth | Permission mapping |
| --- | --- | --- | --- |
| `ObsidianConnector` | `vaultPath`, `watch` | Verifies vault path exists (local, no auth) | Always `internal` |
| `GitHubConnector` | `repo`, `token`, `branch`, `includeGlobs` | Requires GitHub token | `public` repo → public, `private` → internal, else restricted |
| `ConfluenceConnector` | `host`, `apiToken`, `email`, `spaceKey` | Requires API token and email | Space restrictions → restricted, else internal |
| `NotionConnector` | `integrationToken`, `databaseId` | Requires integration token | Shared with public → public, unshared → restricted, else internal |
| `SlackConnector` | `botToken`, `channelIds` | Requires `xoxb-` bot token | Private channel → restricted, else internal |
| `CrmConnector` | `provider` (salesforce/hubspot), `apiKey`, `instanceUrl` | Requires API key | Owner-only unshared → restricted, else internal |

The `ObsidianConnector` also provides bidirectional sync: `startWatcher` watches the vault for `.md` file changes with 500ms debounce, and `exportToVault` writes wiki pages back as OKF-format `.md` files through `writeContainedFiles`. The `walkVault` method skips hidden directories (`.obsidian`, `.git`).

`ConnectorRegistry` is a simple `Map<string, SourceConnector>` with `register`, `get`, and `list` methods. The API app or CLI registers connectors by name and retrieves them for ingestion runs.

The `discover` methods on GitHub, Confluence, Notion, Slack, and CRM connectors return empty source lists in the current implementation — callers provide pre-fetched sources. The cursor is a git SHA (GitHub), timestamp (Slack), or opaque marker depending on the connector.

## Filesystem containment

`packages/wiki-engine/src/filesystem-containment.ts` provides `writeContainedFiles(root, files, approvedRoots?)`, which writes a complete filesystem export beneath one root with multiple layers of path safety:

1. `resolveRelativeFile` rejects drive-qualified paths, absolute paths, Windows backslash separators, and `..` traversal segments.
2. When `approvedRoots` is provided, the export root itself must resolve within an approved root (via `fs.realpathSync`).
3. Each file's parent directory and target path are checked with `assertExistingPathContained` before writing — this resolves symlinks via `nearestExistingPath` and `fs.realpathSync` to prevent symlink-based escapes.
4. `assertTargetIsNotSymlink` rejects writing to an existing symlink.
5. After writing, `fs.realpathSync` on the final target verifies it is still within the root.

OKF export and the Obsidian connector both use this function, so a bundle path or vault path that resolves outside the configured roots is rejected before any file is written.

## Wiki map pointer generation

`packages/wiki-engine/src/wiki-map-pointer.ts` generates a "## MDBrain Wiki Map" block listing the wiki pages an agent should read before large tasks, and injects it idempotently into `AGENTS.md` or `CLAUDE.md`.

`buildWikiMapBlock(pages, opts)` produces the markdown between `<!-- MDBRAIN-WIKI-MAP:START -->` and `<!-- MDBRAIN-WIKI-MAP:END -->` markers, listing each page as a bullet with title, slug link, and first summary line.

`generateWikiMapBlock(handle, opts)` fetches pages from MongoDB via `listWikiPages` (filtered by `kind`, `scope`, `scopeRef`, capped at `maxPages`, default 50) and builds the block.

`injectWikiMapBlock(fileContent, block)` replaces the existing block between markers, preserving everything outside them. If the file has a malformed block (START without END), it strips the orphan and appends a clean block. If no block exists, it appends one at the end with a separating blank line.

`writeWikiMapToFile(filePath, block)` reads the existing file (treating only `ENOENT` as create-new, rethrowing `EACCES` and `EISDIR`), injects the block, and writes it back. `generateAndWriteWikiMap(handle, targetFiles, opts)` generates the block once and writes it to multiple files.

## Integration points

- `apps/api/src/routes/v1.ts` exposes OKF import and export routes.
- [Pages and history](packages--wiki-engine--pages-and-history) provides `createWikiPage`, `updateWikiPage`, `getWikiPage`, and `listWikiPages` used by OKF import and export.
- [Search and governance](packages--wiki-engine--search-and-governance) provides `filterPagesByGovernance` for governed export and `getWikiPageGoverned` for transclusion.
- [Maintenance and integrity](packages--wiki-engine--maintenance-and-integrity) consumes changed sources discovered by connectors.
- `MDBRAIN_OKF_ALLOWED_ROOTS` environment variable controls which directories are valid OKF import/export targets.

## Entry points for modification

- Add OKF frontmatter handling in `packages/wiki-engine/src/okf.ts` — update `conceptToWikiInput` and `wikiPageToOkfMarkdown` together for round-trip consistency.
- Add a connector in `packages/wiki-engine/src/wiki-connectors.ts` — implement the `SourceConnector` interface and register it in `ConnectorRegistry`.
- Change path safety rules in `packages/wiki-engine/src/filesystem-containment.ts` — keep all validation passes in the same order.
- Change the wiki map block format in `packages/wiki-engine/src/wiki-map-pointer.ts` — keep the START/END markers stable for idempotent injection.

## Key source files

| File | Purpose |
| --- | --- |
| `packages/wiki-engine/src/okf.ts` | `importOkfBundle`, `exportOkfBundle`, `readBundleConcepts`, `splitFrontmatter`, `conceptToWikiInput`, `wikiPageToOkfMarkdown`, `validateOkfPath`, `parseIndexRelationships` |
| `packages/wiki-engine/src/wiki-connectors.ts` | `SourceConnector` interface, `ObsidianConnector`, `GitHubConnector`, `ConfluenceConnector`, `NotionConnector`, `SlackConnector`, `CrmConnector`, `ConnectorRegistry` |
| `packages/wiki-engine/src/filesystem-containment.ts` | `writeContainedFiles`, `resolveRelativeFile`, `isWithinRoot`, `assertExistingPathContained`, `assertTargetIsNotSymlink` |
| `packages/wiki-engine/src/wiki-map-pointer.ts` | `buildWikiMapBlock`, `generateWikiMapBlock`, `injectWikiMapBlock`, `writeWikiMapToFile`, `generateAndWriteWikiMap` |
