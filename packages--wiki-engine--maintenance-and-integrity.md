# Maintenance and integrity

Active contributors: Rom Iluz

## Purpose

`packages/wiki-engine/src/wiki-maintenance.ts` runs two self-maintenance strategies that regenerate and promote wiki pages from changed sources. `packages/wiki-engine/src/wiki-contradictions.ts` detects cross-page contradictions and rejects near-duplicate claims through a write pipeline gate. `packages/wiki-engine/src/wiki-backlinks.ts` recomputes the `backlinks[]` field incrementally on every page write.

## Directory layout

```text
packages/wiki-engine/src/
├── wiki-maintenance.ts      Git-diff and Dreamer 5-phase maintenance
├── wiki-contradictions.ts   Contradiction detection, dedup gate, pipeline gate
└── wiki-backlinks.ts        Backlink recomputation
```

## Key abstractions

| Abstraction | Source | Role |
| --- | --- | --- |
| `MaintenanceResult` | `packages/wiki-engine/src/wiki-maintenance.ts` | Counts of pages processed, regenerated, claims added/rejected, contradictions, errors |
| `LlmGenerateFn` | `packages/wiki-engine/src/wiki-maintenance.ts` | LLM callback for git-diff regeneration |
| `EventInput` | `packages/wiki-engine/src/wiki-maintenance.ts` | A new event/episode to promote via Dreamer |
| `ChangedSource` | `packages/wiki-engine/src/wiki-maintenance.ts` | A changed source file with path, content, and previous hash |
| `PipelineGateResult` | `packages/wiki-engine/src/wiki-contradictions.ts` | Contradictions detected, dedup result, and rejection flag |
| `Contradiction` | `packages/wiki-engine/src/wiki-contradictions.ts` | A recorded contradiction with claim IDs, resolution state |
| `DedupResult` | `packages/wiki-engine/src/wiki-contradictions.ts` | Near-duplicate check result with similarity score |
| `WikiBacklink` | `packages/wiki-engine/src/wiki-backlinks.ts` | A backlink entry: source slug, title, optional context |

## Git-diff maintenance

`computeMaintenanceHash(content)` produces a 16-character SHA-256 prefix as the content hash for a source file. This is stored on `frontmatter.maintenanceHash` and compared across runs.

`detectChangedSources(handle, currentSources, scope, scopeRef)` compares current content hashes against the stored `maintenanceHash` on wiki pages that track each source via `frontmatter.resource`. A source is changed when no page tracks it yet or the hash differs. Returns an array of `ChangedSource` objects with `path`, `content`, and `previousHash`.

`runGitDiffMaintenance(handle, changedSources, llmGenerate, opts)` processes each changed source:

1. Derives a slug from the source path via `sourceToSlug` (lowercased, sanitized, prefixed with `sources/`).
2. Fetches the existing wiki page (if any) for that slug.
3. Calls `llmGenerate` with the source file path, changed snippet, and current page state (title, summary, body, claims).
4. Generates claim IDs from the source path hash and claim index.
5. Upserts the page: if it exists, `updateWikiPage` preserves existing claims and appends accepted new ones; if not, `createWikiPage` creates it with `kind: "source"`.
6. Updates `lastMaintainedAt`, `lastMaintenanceSource: "git-diff"`, and `freshness: "fresh"`.

The pipeline gate (contradiction-before-dedup) runs inside `createWikiPage` and `updateWikiPage` — the maintenance module does not gate manually, avoiding double-gating and data loss.

## Dreamer 5-phase promotion

`runDreamerPromotion(handle, events, opts)` compiles events into wiki pages through five phases:

```mermaid
graph TD
    P1["Phase 1: Novelty scan"] --> P2["Phase 2: Similarity search"]
    P2 --> P3["Phase 3: Injection classification"]
    P3 --> P4["Phase 4: Entity + claim extraction"]
    P4 --> P5["Phase 5: Promotion"]
    P2 -->|"no mongot fallback"| HashSlug["Hash-based slug lookup"]
    P5 --> Gate["Pipeline gate inside create/update"]
```

| Phase | What happens |
| --- | --- |
| 1 — Novelty scan | Skip events with empty text |
| 2 — Similarity | `searchWikiPages` with the event text (first 500 chars), `minScore: 0.65`, `maxResults: 1`. Falls back to hash-based slug lookup when search is unavailable (no mongot) |
| 3 — Injection classification | Classify as `"update"` (existing page found) or `"new"` (no match) |
| 4 — Entity + claim extraction | Create a claim with `id: claim-dreamer-{event.id}`, `text: event.text`, `confidence: 0.7` |
| 5 — Promotion | `updateWikiPage` (if existing) with only the new claim, or `createWikiPage` (if new) with `kind: "entity"`. The pipeline gate runs inside both. Update `lastMaintainedAt` and `lastMaintenanceSource: "dreamer"` |

Both maintenance paths return a `MaintenanceResult` with counts and an `errors` array. Errors are caught per source or per event, so one failure does not abort the whole run.

## Contradiction detection

`packages/wiki-engine/src/wiki-contradictions.ts` detects contradictory claims across pages. The detection uses two heuristics:

**Negation detection** (`hasNegation`): checks for negation markers like `"not "`, `"never "`, `"no longer "`, `"discontinued"`, `"deprecated"`, `"removed"`, `"incorrect"`, `"false"`, `"wrong"`, `"contradicts"`, `"does not"`, `"doesn't"`, `"is not"`, `"isn't"`, `"are not"`, `"aren't"`, `"was not"`, `"wasn't"`.

**Text overlap** (`textOverlap`): word-level Jaccard similarity between two claim texts, filtering words shorter than 3 characters. Returns a 0-1 score.

`areContradictory(claimA, claimB)` returns true when text overlap is at least 0.3 and exactly one claim has a negation marker (opposite polarity).

`detectContradictions(handle, pageSlug, newClaim, scope, scopeRef, session)` fetches the source page's `relationships[]`, then for each related page checks each non-superseded claim against the new claim. Already-recorded contradictions (matching both claim IDs) are skipped. Returns contradictions to record on the target pages.

`recordContradictions` appends each contradiction to the target page's `contradictions[]` array. `listUnresolvedContradictions` aggregates pages with `contradictions.resolution: "unresolved"` for the `wiki_lint` command. `resolveContradiction` updates the resolution state (`unresolved`, `newest_wins`, `authority_wins`, `human_escalation`), `resolvedBy`, `resolvedAt`, and `note`.

## Near-duplicate checking

`checkNearDuplicate(newClaimText, existingClaims, opts)` checks whether a new claim is a near-duplicate of an existing claim on the same page. It computes `textOverlap` against each existing claim and returns a `DedupResult` with `isDuplicate: true` when similarity is at least 0.8. The `excludeClaimId` option skips a self-match when a claim is being resubmitted with the same ID.

## Write pipeline gate: contradiction before dedup

`runWritePipelineGate` is the critical pipeline-ordering function. It runs contradiction detection first, then dedup:

```mermaid
sequenceDiagram
    participant Write as Page write
    participant Gate as runWritePipelineGate
    participant Contra as detectContradictions
    participant Record as recordContradictions
    participant Dedup as checkNearDuplicate

    Write->>Gate: newClaim + existingClaims
    Gate->>Contra: detect cross-page contradictions
    Contra-->>Gate: contradictions[]
    Gate->>Record: record on affected pages
    Gate->>Dedup: check near-duplicate on same page
    Dedup-->>Gate: DedupResult
    Gate-->>Write: PipelineGateResult
    Note over Write: Contradictions always recorded; dedup may reject
```

This ordering prevents the arXiv:2606.24535 pipeline bug where a synchronous near-duplicate gate would reject contradictory writes before the contradiction detector could see them. Contradictions are always recorded; only dedup can reject a write (`rejected: true`). The bridge uses `gate.rejected` to decide whether to append a new claim.

## Backlink recomputation

`packages/wiki-engine/src/wiki-backlinks.ts` computes `backlinks[]` from `relationships[]`. If page A has a relationship targeting page B, then B has a backlink to A. Backlinks are updated incrementally, not by full recompute on every write.

`recomputeBacklinksFor(handle, targetSlug, scope, scopeRef, opts)` finds all non-superseded pages in the scope whose `relationships.targetPageSlug` matches the target, excludes self-backlinks, and sets the target page's `backlinks[]`. Returns `null` if the target page does not exist.

`recomputeBacklinksAfterChange(handle, changedSlug, scope, scopeRef, opts)` recomputes backlinks for all pages affected by a relationship change:

- The changed page itself (its incoming backlinks).
- All old relationship targets (lost a backlink from the changed page).
- All new relationship targets (gained a backlink from the changed page).
- On delete, all pages that referenced the deleted slug have their backlinks recomputed to remove the stale entry.

`recomputeAllBacklinks(handle, scope, scopeRef)` is a batch tool for initial backfill or repair — it iterates every page in the scope and calls `recomputeBacklinksFor` for each.

The bridge calls `recomputeBacklinksAfterChange` after every `createWikiPage`, `updateWikiPage`, and `deleteWikiPage`, passing the old and new relationship target lists so only affected pages are touched.

## Integration points

- `apps/api` routes maintenance commands to `runGitDiffMaintenance` and `runDreamerPromotion`.
- [Pages and history](packages--wiki-engine--pages-and-history) calls `runWritePipelineGate` inside `createWikiPage` and `updateWikiPage`, and calls `recomputeBacklinksAfterChange` after every write.
- [Search and governance](packages--wiki-engine--search-and-governance) provides `searchWikiPages` for the Dreamer similarity phase.
- [OKF and connectors](packages--wiki-engine--okf-and-connectors) connectors feed `runGitDiffMaintenance` with changed sources.
- [Delivery intents](packages--wiki-engine--delivery-intents) promotes memory events through `createWikiPage`, which runs the same pipeline gate.

## Entry points for modification

- Add a maintenance strategy in `packages/wiki-engine/src/wiki-maintenance.ts` — return a `MaintenanceResult` and route claims through `createWikiPage` or `updateWikiPage` so the pipeline gate runs.
- Change contradiction heuristics in `hasNegation`, `textOverlap`, or `areContradictory` in `packages/wiki-engine/src/wiki-contradictions.ts`.
- Change the dedup threshold (currently 0.8) or overlap threshold (currently 0.3) in `packages/wiki-engine/src/wiki-contradictions.ts`.
- Change backlink recomputation scope in `packages/wiki-engine/src/wiki-backlinks.ts` — keep the incremental path aligned with the bridge's old/new target lists.

## Key source files

| File | Purpose |
| --- | --- |
| `packages/wiki-engine/src/wiki-maintenance.ts` | `computeMaintenanceHash`, `detectChangedSources`, `runGitDiffMaintenance`, `runDreamerPromotion`, `LlmGenerateFn`, `EventInput` |
| `packages/wiki-engine/src/wiki-contradictions.ts` | `hasNegation`, `textOverlap`, `areContradictory`, `checkNearDuplicate`, `detectContradictions`, `recordContradictions`, `listUnresolvedContradictions`, `resolveContradiction`, `runWritePipelineGate` |
| `packages/wiki-engine/src/wiki-backlinks.ts` | `recomputeBacklinksFor`, `recomputeBacklinksAfterChange`, `recomputeAllBacklinks`, `WikiBacklink` |
