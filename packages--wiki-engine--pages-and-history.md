# Pages and history

Active contributors: Rom Iluz

## Purpose

`packages/wiki-engine/src/wiki-bridge.ts` is the main CRUD facade over `wiki_pages`. It normalizes caller input, enforces unique slugs per scope, runs the claim pipeline gate on writes, recomputes backlinks, captures revision snapshots, and exposes governance-aware reads. `packages/wiki-engine/src/wiki-renderer.ts` renders pages as markdown or HTML. `packages/wiki-engine/src/wiki-revisions.ts` stores and retrieves full-content snapshots. `packages/wiki-engine/src/wiki-transclusion.ts` resolves `{{page:slug}}` inline embeds at render time.

## Directory layout

```text
packages/wiki-engine/src/
├── wiki-bridge.ts          Page CRUD, normalizeInput, governance-aware reads
├── wiki-renderer.ts        Markdown and HTML rendering
├── wiki-revisions.ts       Revision snapshot recording and retrieval
└── wiki-transclusion.ts    Transclusion target extraction and resolution
```

## Key abstractions

| Abstraction | Source | Role |
| --- | --- | --- |
| `WikiPageInput` | `packages/wiki-engine/src/wiki-bridge.ts` | Fields a caller supplies when creating a page |
| `WikiPageView` | `packages/wiki-engine/src/wiki-bridge.ts` | Shape returned to API consumers — excludes the raw embedding vector and `text` field |
| `WikiDbHandle` | `packages/wiki-engine/src/wiki-bridge.ts` | Carries `db`, `prefix`, and optional `client` to every function |
| `WikiEmbedFn` | `packages/wiki-engine/src/wiki-bridge.ts` | Optional embedding hook `(text: string) => Promise<number[]>` |
| `WikiPageRevisionRecord` | `packages/wiki-engine/src/wiki-revisions.ts` | Full snapshot with `editKind`, `editor`, `revision`, and `createdAt` |
| `WikiDuplicateSlugError` | `packages/wiki-engine/src/wiki-bridge.ts` | Thrown when a slug already exists in the same scope |
| `WikiNotFoundError` | `packages/wiki-engine/src/wiki-bridge.ts` | Thrown when a page is not found in the given scope |

## Page CRUD

### Create

`createWikiPage(handle, input, opts)` normalizes the input, optionally generates an embedding via `opts.embed`, inserts the document, then:

1. Recomputes backlinks for each relationship target the new page references.
2. Runs `runWritePipelineGate` for each claim — contradiction detection before dedup.
3. Records a revision snapshot with `editKind: "create"` and `revision: 1`.

A duplicate slug within the same scope produces an `E11000` duplicate key error, which the bridge translates into `WikiDuplicateSlugError(slug, scope, scopeRef)`.

### Read

`getWikiPage(handle, slug, scope, scopeRef, governance?, session?)` fetches by the compound key `{ slug, scope, scopeRef }`. When a `GovernanceContext` is passed, it merges the governance filter's `$and` clause with the equality fields so a page the requester cannot read returns `undefined` rather than restricted content.

`listWikiPages(handle, opts)` supports filters by `kind`, `scope`, `scopeRef`, `trustTier`, and `state`, with `limit` (capped at 100) and `skip`. By default it excludes superseded pages (`state: { $ne: "superseded" }`); passing `state: "all"` disables that filter for OKF export or archive listings. When governance context is provided, the permissions `$and` is merged into the query filter.

### Update

`updateWikiPage(handle, slug, scope, scopeRef, patch, opts)` applies a partial patch:

- Changed `title`, `summary`, or `body` triggers a recompute of the `text` auto-embed field, merging old and new values so partial patches produce correct text.
- Changed `body` triggers `extractTransclusionTargets` to update `transcludes[]`.
- Changed `relationships` triggers backlink recomputation for gained and lost targets.
- Claims are processed through the pipeline gate: existing claims are preserved, and only accepted new claims (those not rejected by dedup) are appended. An empty `claims` array clears all claims.
- `$inc: { revision: 1 }` bumps the revision counter, and a revision snapshot with `editKind: "update"` is recorded.

### Delete

`deleteWikiPage(handle, slug, scope, scopeRef, opts)` defaults to a soft delete: `findOneAndUpdate` sets `state: "superseded"`, `validTo: now`, and bumps revision. Passing `{ hard: true }` performs a real `deleteOne`. Both paths record a revision snapshot with `editKind: "delete"`. After any successful delete, backlinks are recomputed for pages that referenced the deleted slug.

## normalizeInput and the conditional spread pattern

`normalizeInput` in `packages/wiki-engine/src/wiki-bridge.ts` transforms a `WikiPageInput` into a document ready for insert. It fills in system fields: `aliases` defaults to `[]`, `claims` defaults to `[]` with each claim getting `status: "active"`, `confidence: 0`, `evidence: []`, `derivedFrom: []`, `validFrom: now`, and `updatedAt: now`. Questions default to `status: "open"` with `createdAt: now`. Relationships default to `weight: 0` and `confidence: 0`. The page gets `state: "active"`, `revision: 1`, `freshness: "fresh"`, empty `backlinks`, and a `text` field set to `` `${title} ${summary} ${body}` `` for Atlas auto-embedding.

Optional fields that may be absent (`entityId`, `okfConceptId`, `okfBundleId`, `sourceAgent`) use conditional spread instead of being set to `undefined`:

```typescript
...(input.entityId ? { entityId: input.entityId } : {}),
...(input.okfConceptId ? { okfConceptId: input.okfConceptId } : {}),
...(input.okfBundleId ? { okfBundleId: input.okfBundleId } : {}),
...(input.sourceAgent ? { sourceAgent: input.sourceAgent } : {}),
```

This is required because MongoDB `$jsonSchema` validators with `bsonType: "array"` reject `undefined`-valued fields. Setting `embedding: undefined` when the schema says `bsonType: "array"` causes a "Document failed validation" error on every insert. The conditional spread pattern ensures only present, truthy values become document fields.

Within claims and questions, optional sub-fields (`writerAgent`, `supersedesClaimId`, `sourceMemId`, `validTo`, `answeredByClaimId`) use the same conditional pattern at the individual field level rather than spreading the whole object.

## Rendering

`packages/wiki-engine/src/wiki-renderer.ts` produces two output formats from a `WikiPageView`:

**Markdown** (`renderWikiPageMarkdown`): agent-readable, dense structure. Emits the title as `#`, aliases, a blockquote summary, the body, then sections for Claims, Contradictions, Open Questions, Relationships, Person Card, and Backlinks. A footer line records kind, scope, trust tier, state, revision, and freshness.

**HTML** (`renderWikiPageHtml`): human-browsable with minimal inline styling and no framework dependency. Wraps in `<article>`, escapes all values, converts the body markdown to HTML with a small built-in converter (headings, bold, italic, code, lists, `[[wikilink]]` links), and renders claims, questions, relationships, and backlinks as unordered lists. The web console can wrap this in its own layout.

The bridge re-exports these as `renderMarkdown` and `renderHtml`.

## Revision snapshots

`packages/wiki-engine/src/wiki-revisions.ts` records a full-content snapshot on every create, update, and delete. `recordWikiPageRevision` strips the `embedding` field from the snapshot (large, not meaningful for content history) and inserts into `wiki_revisions`.

Recording is best-effort by default: a failure is logged via `createSubsystemLogger("wiki:revisions")` but never thrown, since revision history is an audit feature that must not block the page write it is recording. When `opts.strict` is true (set when a session is passed), failures propagate so transactional writes roll back.

`listWikiPageRevisions` returns revision metadata newest-first, excluding the snapshot body to keep listings cheap. When governance context is provided, it first checks `getWikiPageGoverned` — if the requester cannot read the page, it returns an empty array. `getWikiPageRevision` fetches one full snapshot and additionally filters the snapshot through `filterPagesByGovernance` to enforce permissions on historical content.

The module uses only type-only imports from `wiki-bridge.ts` to avoid an import cycle, since the bridge calls into it.

## Transclusion

`packages/wiki-engine/src/wiki-transclusion.ts` resolves `{{page:slug}}` and `{{page:slug#Section}}` markers inline at render time. Unlike a relationship link (a pointer a reader follows), a transclusion is resolved in place — when the source page changes, every page that transcludes it shows the update automatically.

`extractTransclusionTargets(body)` scans the body with the regex `/\{\{page:([^}#]+)(?:#([^}]+))?\}\}/g` and returns the unique set of target slugs. This is called in `normalizeInput` and stored on the `transcludes[]` field, mirroring `backlinks[]` as an auto-computed edge list.

`resolveTransclusions(handle, body, ctx, opts)` replaces markers with the referenced page's content:

- Each referenced page is fetched through `getWikiPageGoverned` with the same `GovernanceContext` as the page doing the transcluding. A marker referencing a page the caller cannot read resolves to an inline HTML-comment notice, never the restricted content.
- Section extraction (`#Section`) finds the `##`-level heading by case-insensitive name and returns its content up to the next `##` heading.
- Recursion resolves a transcluded page's own transclusions, up to `MAX_TRANSCLUSION_DEPTH = 5`.
- Circular references are tracked via a `visited` set keyed by `slug#section` and degrade to `<!-- circular transclusion: slug -->`.
- Unresolvable markers degrade to `<!-- transclusion not found or not accessible: slug -->` rather than throwing, so one broken transclusion never breaks the whole render.

The resolver builds output by cursor position rather than `string.replace`, because the same `{{page:slug}}` marker can appear more than once and `replace` only touches the first occurrence.

## How it works

```mermaid
sequenceDiagram
    participant API
    participant Bridge as wiki-bridge
    participant Norm as normalizeInput
    participant Gate as Pipeline gate
    participant Backlinks
    participant Revisions
    participant Pages as wiki_pages

    API->>Bridge: createWikiPage(input)
    Bridge->>Norm: normalize fields
    Norm-->>Bridge: WikiPage doc
    Bridge->>Pages: insertOne
    Bridge->>Backlinks: recomputeBacklinksAfterChange
    Bridge->>Gate: runWritePipelineGate per claim
    Gate->>Gate: contradiction detection then dedup
    Bridge->>Revisions: recordWikiPageRevision(create)
    Bridge-->>API: WikiPageView
```

## Integration points

- `apps/api/src/routes/v1.ts` maps page CRUD routes to these functions.
- [Search and governance](packages--wiki-engine--search-and-governance) reads the same `wiki_pages` collection through search indexes.
- [Maintenance and integrity](packages--wiki-engine--maintenance-and-integrity) calls `createWikiPage` and `updateWikiPage` during regeneration and promotion.
- [OKF and connectors](packages--wiki-engine--okf-and-connectors) calls `createWikiPage`, `updateWikiPage`, and `getWikiPage` during bundle import and export.
- [Delivery intents](packages--wiki-engine--delivery-intents) records a mutation intent during wiki promotion.

## Entry points for modification

- Change page normalization in `normalizeInput` in `packages/wiki-engine/src/wiki-bridge.ts` — keep the conditional spread pattern for optional fields.
- Change rendering output in `packages/wiki-engine/src/wiki-renderer.ts` — keep the markdown and HTML paths in sync.
- Change revision behavior in `packages/wiki-engine/src/wiki-revisions.ts` — preserve the best-effort default and strict-under-session contract.
- Change transclusion syntax or depth in `packages/wiki-engine/src/wiki-transclusion.ts` — keep governance enforcement on every lookup.

## Key source files

| File | Purpose |
| --- | --- |
| `packages/wiki-engine/src/wiki-bridge.ts` | Page CRUD, `normalizeInput`, `toView`, governance-aware reads, error classes |
| `packages/wiki-engine/src/wiki-renderer.ts` | Markdown and HTML rendering with built-in markdown-to-HTML converter |
| `packages/wiki-engine/src/wiki-revisions.ts` | `recordWikiPageRevision`, `listWikiPageRevisions`, `getWikiPageRevision` |
| `packages/wiki-engine/src/wiki-transclusion.ts` | `extractTransclusionTargets`, `resolveTransclusions`, section extraction |
