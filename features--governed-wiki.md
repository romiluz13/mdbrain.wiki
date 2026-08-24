# Governed wiki

Active contributors: Rom Iluz

## Purpose

The governed wiki turns source material and durable memories into scoped, searchable pages for humans and agents. Governance is native to the query layer: scope filtering, trust-tier enforcement, and role or department permissions are applied inside `packages/wiki-engine/src/wiki-governance.ts` on every read path, not bolted on at the API edge. Search, get-by-slug, get-by-id, graph traversal, and OKF export all pass through the same governance filters.

See the [wiki engine package](packages--wiki-engine) for module-level details, the [API](api) for the route contract, and the [security model](security) for principal authentication and authorization.

## Key abstractions

| Abstraction | Source | Role |
| --- | --- | --- |
| `GovernanceContext` | `packages/wiki-engine/src/wiki-governance.ts` | Requester identity: scope, scopeRef, trust tier, roles, departments, subject ID, groups |
| `TrustTier` | `packages/wiki-engine/src/wiki-governance.ts` | `restricted`, `standard`, or `admin` — determines cross-scope visibility |
| `PrivacyTier` | `packages/wiki-engine/src/wiki-governance.ts` | `public`, `internal`, `confidential`, or `restricted` — page-level access class |
| `WikiPageInput` | `packages/wiki-engine/src/wiki-bridge.ts` | Caller-supplied page content and governance attributes |
| `WikiPage` | `packages/wiki-engine/src/wiki-bridge.ts` | Stored page with lifecycle, backlink, transclusion, and search fields |
| `WikiClaimInput` | `packages/wiki-engine/src/wiki-bridge.ts` | Evidence-bearing factual assertion with provenance |
| `Contradiction` | `packages/wiki-engine/src/wiki-contradictions.ts` | Conflict between at least two claims and its resolution state |
| `WikiBacklink` | `packages/wiki-engine/src/wiki-backlinks.ts` | Derived incoming relationship edge |

## Scope filtering

Every wiki page carries a `scope` and `scopeRef` pair. The schema in `packages/wiki-engine/src/wiki-schema.ts` accepts six scope values: `session`, `user`, `agent`, `workspace`, `tenant`, and `global`. The `scopeRef` is the resolved concrete namespace for that scope, such as a tenant ID or user ID. The compound unique index on `{ slug, scope, scopeRef }` lets the same slug exist in different scopes.

`buildScopeFilter` in `packages/wiki-engine/src/wiki-governance.ts` produces a MongoDB filter requiring an exact match on both fields. No cross-scope reads are possible unless the requester is an admin. This filter is the first operand in `buildGovernanceFilter`, which combines scope and permissions into a single `$and` that every governed read applies.

## Trust tiers and permissions

`TrustTier` has three levels. A `restricted` requester can read only their own scope. A `standard` requester reads their own scope plus public and internal pages from other scopes. An `admin` bypasses page permission filtering but still cannot read outside their scope and scopeRef.

`canPropagateCrossScope` encodes the propagation matrix: restricted readers never see cross-scope pages, admin readers always can, and standard readers see cross-scope pages only when the writer is also standard or admin and the page privacy tier is public or internal.

`buildPermissionsFilter` constructs an `$or` of visibility conditions. A page is visible when it has no permissions block, no privacy tier set, a public or internal privacy tier, or an explicit match on the requester's subject ID, groups, roles, or departments. Admins get an empty filter, which passes everything through the scope gate.

The `permissions` object on a page, defined in `packages/wiki-engine/src/wiki-schema.ts`, supports `allowedSubjects`, `allowedGroups`, `allowedRoles`, `allowedDepartments`, and `privacyTier`. These are the fine-grained access controls layered on top of scope and trust tier.

## Contradiction detection before dedup

```mermaid
sequenceDiagram
    participant Caller
    participant Bridge as Wiki bridge
    participant Gate as Write pipeline gate
    participant DB as MongoDB

    Caller->>Bridge: Create or update page with claims
    Bridge->>Gate: Run write pipeline gate per claim
    Gate->>Gate: Step 1: Detect cross-page contradictions
    Gate->>DB: Record contradictions on affected pages
    Gate->>Gate: Step 2: Check same-page near-duplicate
    Gate-->>Bridge: Contradictions recorded, dedup may reject
    Bridge->>DB: Write page, bump revision, recompute backlinks
    Bridge->>DB: Record revision snapshot
```

`runWritePipelineGate` in `packages/wiki-engine/src/wiki-contradictions.ts` runs contradiction detection first, then dedup. This ordering is deliberate: a synchronous near-duplicate gate that rejects before contradiction detection would silently drop contradictory writes before the detector sees them. The contradiction pass examines claims on pages connected through the source page's `relationships`, ignores superseded claims, and records a conflict when the text has at least 0.3 word-level Jaccard overlap and exactly one side contains a recognized negation marker from a fixed list. Contradictions are recorded but never reject the write.

Only after that pass does `checkNearDuplicate` reject a same-page near-duplicate at 0.8 or greater text overlap. The heuristic uses word-level Jaccard similarity, not embeddings, so it stays fast. `wiki_lint` combines governed page listing with unresolved contradiction records surfaced by `listUnresolvedContradictions`.

Contradiction resolution states are `unresolved`, `newest_wins`, `authority_wins`, and `human_escalation`. The `resolveContradiction` function updates the resolution, resolver, timestamp, and optional note.

## Supersession audit trail

Claims carry lifecycle statuses: `active`, `superseded`, `contradicted`, or `disputed`. Old claims remain in the page as audit evidence rather than being overwritten. The `supersedesClaimId` field links a new claim to the one it replaces, and `sourceMemId` preserves the original structured-memory ID a claim was migrated from.

Page-level deletion defaults to soft delete. `deleteWikiPage` in `packages/wiki-engine/src/wiki-bridge.ts` changes the page state to `superseded`, closes `validTo`, bumps the revision, and records a revision snapshot. Hard deletion is available only with an explicit `{ hard: true }` option. Page listings and searches exclude superseded pages by default through a `{ $ne: "superseded" }` filter in `listWikiPages` and `buildPrefilter`.

`countSupersededClaims` in `packages/wiki-engine/src/wiki-governance.ts` aggregates the number of superseded claims in a scope, providing audit and maintenance metrics.

## Backlink computation

`packages/wiki-engine/src/wiki-backlinks.ts` derives incoming `backlinks` from outgoing `relationships`. If page A has a relationship targeting page B, then B gains a backlink to A. Backlinks are recomputed incrementally on every page write, not through a full recompute:

- `recomputeBacklinksAfterChange` identifies the affected slug set: the changed page, its old relationship targets, and its new relationship targets.
- `recomputeBacklinksFor` finds all pages in the same scope whose `relationships.targetPageSlug` matches the target slug, excludes self-backlinks and superseded source pages, and writes the `backlinks` array to the target page.
- On deletion, `recomputeBacklinksForReferencingPages` cleans stale backlinks from pages that referenced the deleted page.

`recomputeAllBacklinks` is available for initial backfill or repair but is not part of the incremental write path.

## Governance is native to the query layer

The governance functions are applied inside the engine, not by the API or application code. `getWikiPageGoverned`, `getWikiPageByIdGoverned`, and `graphTraversalGoverned` all call `buildGovernanceFilter` before touching MongoDB. `filterPagesByGovernance` filters in-memory result arrays for OKF export and post-search permission checks. `getWikiPage` and `listWikiPages` in `packages/wiki-engine/src/wiki-bridge.ts` merge governance filters into their query predicates when a `GovernanceContext` is supplied.

This means no read path can bypass governance by calling the engine directly. The API in `apps/api/src/routes/v1.ts` constructs the `GovernanceContext` from the authenticated principal and passes it through. A caller cannot use revision history, export, graph traversal, or transclusion as a side channel to read a page that the live-page operation would hide.

## Integration points

- `apps/api/src/routes/v1.ts` exposes create, list, get, patch, soft or hard delete, search, lint, revision history, and OKF import and export routes.
- `packages/client/src/client.ts` provides wiki search, get, apply, lint, delete, import, and export methods. `wikiApply` tries create first and patches after a duplicate-slug response.
- `apps/mcp/src/server.ts` exposes wiki search, get, apply, lint, and OKF interchange to MCP clients. See [Agent integrations](features--agent-integrations).
- [Hybrid retrieval](features--hybrid-retrieval) explains how governed pages are ranked. [Context delivery](features--context-delivery) explains optional promotion from a confirmed memory write.

## Entry points for modification

Change page fields and validation together in `packages/wiki-engine/src/wiki-schema.ts` and `packages/wiki-engine/src/wiki-bridge.ts`. Change visibility rules in `packages/wiki-engine/src/wiki-governance.ts`, then audit every read path and the API principal mapping in `apps/api/src/routes/v1.ts`. Change contradiction or dedup heuristics in `packages/wiki-engine/src/wiki-contradictions.ts`. Change backlink logic in `packages/wiki-engine/src/wiki-backlinks.ts`. For a public contract change, also update `apps/api/src/openapi-spec.ts`, `packages/client/src/client.ts`, and `apps/mcp/src/server.ts`.

## Key source files

| File | Purpose |
| --- | --- |
| `packages/wiki-engine/src/wiki-schema.ts` | MongoDB validators, page fields, lifecycle enums, indexes, and search index definitions |
| `packages/wiki-engine/src/wiki-bridge.ts` | Page CRUD, claim processing, revision hooks, and rendering |
| `packages/wiki-engine/src/wiki-governance.ts` | Scope, trust-tier, and permission enforcement on every read path |
| `packages/wiki-engine/src/wiki-contradictions.ts` | Contradiction detection, deduplication, lint data, and resolution |
| `packages/wiki-engine/src/wiki-backlinks.ts` | Incremental and full backlink recomputation |
| `packages/wiki-engine/src/wiki-revisions.ts` | Revision snapshots and governed history reads |
| `packages/wiki-engine/src/wiki-transclusion.ts` | Transclusion parsing and governed recursive resolution |
| `apps/api/src/principal.ts` | Principal policy parsing and request authorization |
| `apps/api/src/routes/v1.ts` | Public wiki routes and transactional mutation orchestration |
