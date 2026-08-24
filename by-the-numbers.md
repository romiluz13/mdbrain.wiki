# By the numbers

Data collected on 2026-08-24 from `origin/main` at commit `8a42635`. The working branch held the same tracked tree at collection time, so source statistics match the committed snapshot. Untracked files are not counted.

The repository contains 313 tracked files, excluding `bun.lock` and the generated `droid-wiki/` directory. Language counts below use Git blobs rather than the working directory, exclude build output, dependency directories, and binary assets, and include blank and comment lines in raw line totals. The active-source measurements later on this page further exclude tests, type declarations, configuration, and archived evidence.

## Size by language

The tracked text corpus contains 74,521 lines across 295 files with recognized text formats. TypeScript accounts for 67.8% of those lines. Checked-in documentation and contract snapshots remain in this census because they are tracked text; the active-source measurements later on this page separate implementation code from content and evidence.

```mermaid
---
config:
  xyChart:
    chartOrientation: horizontal
---
xychart-beta
    title "Tracked lines by language"
    x-axis ["TypeScript", "JSON", "Markdown", "CSS", "TSX", "Text", "MDX", "Shell"]
    y-axis "Lines" 0 --> 52000
    bar [50516, 8090, 5897, 3788, 2352, 1815, 1059, 472]
```

| Language or format | Files | Lines | Share |
| --- | ---: | ---: | ---: |
| TypeScript | 136 | 50,516 | 67.8% |
| JSON | 36 | 8,090 | 10.9% |
| Markdown | 62 | 5,897 | 7.9% |
| CSS | 4 | 3,788 | 5.1% |
| TSX | 14 | 2,352 | 3.2% |
| Plain text | 14 | 1,815 | 2.4% |
| MDX | 13 | 1,059 | 1.4% |
| Shell | 5 | 472 | 0.6% |
| YAML | 4 | 239 | 0.3% |
| JavaScript (mjs) | 2 | 197 | 0.3% |
| MongoDB configuration (conf) | 2 | 55 | 0.1% |
| JSONC | 3 | 41 | 0.1% |

The chart shows the eight largest languages by tracked lines. YAML, JavaScript, MongoDB configuration, and JSONC fall below the Shell bar and are reported only in the table.

## Source, test, and configuration inventory

The active tree separates into three source layers:

- **Implementation TypeScript** (excluding tests and `.d.ts` declarations): 85 files, 27,089 lines.
- **Test files**: 43 files, 14,375 lines. Tests cover unit, type, and end-to-end naming conventions.
- **TSX components**: 14 files, 2,352 lines, concentrated in `apps/web`.

Type declaration files are excluded from the implementation count so generated and hand-written ambient types do not inflate production volume. The 13 MDX product-documentation files under `apps/docs` add 1,059 content-source lines and are reported in the subsystem table as content rather than implementation code.

The workspace graph has 10 Bun workspaces: four private applications (`apps/api`, `apps/mcp`, `apps/web`, `apps/docs`) and six package workspaces (`packages/wiki-engine`, `packages/memory-bridge`, `packages/client`, `packages/tools`, `packages/lib`, `packages/mdbrain-memory`).

## Average file size by subsystem

Average size uses implementation source only, except that `apps/docs` uses its MDX content source. Tests appear separately so large test suites do not inflate the production average. Subsystems are ordered applications, packages, then scripts.

| Subsystem | Source files | Source lines | Average lines | Test files | Test lines |
| --- | ---: | ---: | ---: | ---: | ---: |
| `apps/api` | 10 | 6,587 | 658.7 | 4 | 4,136 |
| `apps/mcp` | 1 | 1,571 | 1,571.0 | 1 | 500 |
| `apps/web` | 24 | 7,194 | 299.8 | 7 | 328 |
| `apps/docs` | 13 | 1,059 | 81.5 | 0 | 0 |
| `packages/wiki-engine` | 18 | 7,005 | 389.2 | 16 | 5,937 |
| `packages/memory-bridge` | 9 | 2,585 | 287.2 | 9 | 2,081 |
| `packages/client` | 5 | 2,341 | 468.2 | 1 | 295 |
| `packages/tools` | 4 | 873 | 218.2 | 3 | 814 |
| `packages/lib` | 14 | 1,168 | 83.4 | 1 | 29 |
| `packages/mdbrain-memory` | 1 | 2 | 2.0 | 0 | 0 |
| `scripts` | 16 | 4,003 | 250.2 | 4 | 352 |

`apps/mcp` has the highest average because its implementation remains concentrated in a single server module. `apps/api` is the next most concentrated subsystem, led by routing and OpenAPI source. `packages/wiki-engine` carries the largest package implementation and the heaviest test load. `packages/mdbrain-memory` is a two-line re-export facade. See [Architecture](overview--architecture) for the component responsibilities behind these counts.

## Largest source files

This ranking covers implementation source, excluding tests, configuration, generated files, and archived evidence.

| Lines | Source file |
| ---: | --- |
| 2,502 | `apps/api/src/routes/v1.ts` |
| 2,337 | `apps/api/src/openapi-spec.ts` |
| 1,571 | `apps/mcp/src/server.ts` |
| 1,220 | `packages/wiki-engine/src/okf.ts` |
| 1,078 | `packages/client/src/client.ts` |
| 941 | `packages/wiki-engine/src/wiki-schema.ts` |
| 869 | `packages/client/src/types.ts` |
| 786 | `packages/wiki-engine/src/wiki-bridge.ts` |
| 726 | `scripts/memory-eval-core.ts` |
| 673 | `scripts/real-agent-smoke.ts` |

The two largest files are both in `apps/api`: the route catalog and the OpenAPI document. The MCP server, OKF engine, client, and wiki schema round out the files above 900 lines. These are the most useful starting points for the split work recorded in [Cleanup opportunities](cleanup-opportunities).

## Bot-attributed commits

This is a shallow clone with limited git history. The previous wiki generation (2026-08-23) reported **0 of 54 commits, or 0.0%**, as bot-attributed in the 90-day window ending 2026-08-23. A commit counts as bot-attributed when its author name or email contains `[bot]`, `bot`, `dependabot`, `renovate`, or `github-actions` (case-insensitive).

This is a lower bound, not a claim that automation produced no code. Squashed changes, commits attributed to a human account, and AI-assisted work through inline tools leave no git author marker and therefore stay outside the numerator.

## Code markers

A case-sensitive search for `TODO`, `FIXME`, and `HACK` across active TypeScript and JavaScript under `apps/`, `packages/`, and `scripts/` returns zero matches. There is no marker-cleanup backlog in active code. This does not prove that all cleanup work is complete; the concrete opportunities come from file size, test structure, and implemented connector behavior documented in [Cleanup opportunities](cleanup-opportunities).

## Activity metrics

Git-history-based activity metrics, churn hotspots, and commits per week require full clone depth and were not recomputed for this snapshot. They were last computed on 2026-08-23 in the prior wiki generation.

That prior generation reported 54 commits in the 90-day window ending 2026-08-23. Historical churn was dominated by the retired `packages/memory-engine` package, which was created and removed inside the same window. Among files still present on the snapshot, the main churn hotspots were the API test suite, the API router, and the MCP server. The high deletion count in the latest month came primarily from removing the copied memory engine during the Memongo HTTP boundary cutover. [Architecture](overview--architecture) explains the resulting service boundary and ownership split.
