# Migration context

MDBrain moved from a copied local memory engine to a strict Memongo HTTP boundary in August 2026. The migration preserved the wiki and product shell while deleting the source fork that had begun to diverge from Memongo. This page records what happened and why; it is historical context, not a migration guide.

## Before the migration

The July 8 wiki design made `wiki_pages` the product center but kept a local `@mdbrain/memory-engine` inside the monorepo. The bridge constructed a local memory manager, the wiki engine duck-typed that manager to obtain a MongoDB handle, and the API obtained wiki storage through the bridge. At its peak, `packages/memory-engine/` contained 200 tracked files with 113,081 lines that were ultimately deleted.

This coupling created three ownership problems:

1. MDBrain and Memongo both contained memory-engine code that could evolve differently. By August 13, the local `@mdbrain/memory-engine@1.1.0` lagged Memongo's `@memongo/memory-engine@2.0.1` in tenant isolation, search scoring, durable job leases, idempotent writes, and transactions.
2. Starting the memory manager could initialize wiki schema as a side effect, blurring the boundary between the two products' database lifecycles.
3. Applications could not distinguish wiki storage failures from memory dependency failures cleanly.

The copied engine also lagged newer Memongo durability, job execution, retrieval, configuration, and operational work. Repeated source copying would have preserved the divergence rather than removed it. The last date on which `packages/memory-engine/` was advanced on `origin/main` was 2026-07-30, so its removal in August replaced active code, not an abandoned shell.

## Decision sequence

### August 13: service boundary selected

The first investigation considered consuming Memongo packages. The user rejected that direction and required separate products and repositories. The resulting handoff established authenticated HTTP as the only memory boundary and ruled out source imports, collection sharing, dual writes, and a local fallback.

That planning run stopped safely after its review retry cap. Its unresolved evidence details were not treated as approval to implement. See [`docs/handoff/2026-08-13-mdbrain-memongo-service-boundary-handoff.md`](../../docs/handoff/2026-08-13-mdbrain-memongo-service-boundary-handoff.md).

### August 14 to 16: refactor approved and specified

The August 14 handoff approved an in-place refactor rather than a greenfield repository. The narrow choice favored the existing repository because its wiki engine, API, MCP server, client, tools, and web console were substantial working product code.

The accepted August 16 specification fixed the first supported upstream baseline at Memongo API `2.0.1` and audited commit `2398cf13902aa2f66deb6c38a28579c90746da8b`. Compatibility required both the semantic version and the canonical OpenAPI digest. The migration plan chose a clean-slate cutover based on the recorded absence of production users and data. That historical assumption was a deletion gate, not a reusable permission to discard data in another environment.

The captured contract lives at [`docs/contracts/memongo/2.0.1/`](../../docs/contracts/memongo/2.0.1/), which contains `openapi.json` (the full OpenAPI document) and `capture.json` (the capture metadata). This is the artifact that [`packages/memory-bridge/src/memongo-runtime.ts`](../../packages/memory-bridge/src/memongo-runtime.ts) pins against.

Sources:

- [`docs/handoff/2026-08-14-mdbrain-refactor-over-memongo-http.md`](../../docs/handoff/2026-08-14-mdbrain-refactor-over-memongo-http.md)
- [`docs/specs/2026-08-16-mdbrain-refactor-over-memongo-http.md`](../../docs/specs/2026-08-16-mdbrain-refactor-over-memongo-http.md)

### August 19: source cutover landed

Commit `09ca531` (`refactor(memory): move runtime behind Memongo HTTP (#32)`) landed the governed HTTP cutover. It removed `packages/memory-engine` (200 tracked files, 113,081 deletions), added the typed Memongo client and gateway, gave the wiki its own store, added principal and capability handling, introduced durable delivery records, reconciled product surfaces, and hardened readiness and release checks. The expansion of `packages/memory-bridge/` from 10 files to 22 and the addition of the captured contract under `docs/contracts/memongo/2.0.1/` were part of the same commit.

This repository now treats the migration as completed source architecture, not as an active dual-running phase.

## What replaced the local engine

The replacement is an HTTP gateway that pins the Memongo contract and validates every response before it enters MDBrain. Three files form the core of the new boundary:

- [`packages/memory-bridge/src/memongo-runtime.ts`](../../packages/memory-bridge/src/memongo-runtime.ts) pins the contract version (`2.0.1`) and SHA-256 digest, resolves runtime configuration from environment variables, and exposes a singleton gateway. The readiness check (`checkMemongoReadiness`) verifies the contract, tenant retrieval, configured control lanes, and wiki transactions before traffic.
- [`packages/memory-bridge/src/memongo-http-client.ts`](../../packages/memory-bridge/src/memongo-http-client.ts) owns transport security, deadlines, credentials, the OpenAPI compatibility check, idempotency metadata, and sanitized failure classification. Each failure is typed with a code (`VALIDATION`, `UNAUTHENTICATED`, `FORBIDDEN`, `RATE_LIMITED`, `UPSTREAM_UNAVAILABLE`, `DEADLINE_EXCEEDED`, `OUTCOME_UNKNOWN`, `INCOMPATIBLE_CONTRACT`, `MALFORMED_RESPONSE`), a retryable flag, and a write outcome (`not-applied`, `applied`, `unknown`).
- [`packages/memory-bridge/src/memongo-gateway-contract.ts`](../../packages/memory-bridge/src/memongo-gateway-contract.ts) defines the 24 retained operations and validates each response shape with type guards before it is adapted and returned.

[`packages/memory-bridge/src/memongo-operation-policy.ts`](../../packages/memory-bridge/src/memongo-operation-policy.ts) centralizes the policy for each operation: HTTP method, path, kind (read, write, or control-read), credential lane (tenant or control), idempotency mode (none, header, or per-item), and retry class (never, same-key, or transient). Write operations like `add` and `writeEvent` use header-based idempotency with same-key retry. Batch writes (`writeEvents`) use per-item idempotency. Control-read operations like `status`, `embeddingProbe`, and `vectorProbe` use a separate control-plane credential.

[`packages/memory-bridge/src/mdbrain-bridge.ts`](../../packages/memory-bridge/src/mdbrain-bridge.ts) preserves the MDBrain-facing facade. It exports `mdbrainBridgeCheckReadiness()` and `mdbrainBridgeShutdown()` and defines stable types like `MdbrainBridgeActiveSlate` and `MdbrainBridgeDiscoveryProjection` that the API and product surfaces depend on. The facade calls through to the singleton `MemongoMemoryGateway` rather than constructing a local engine. Fetch has no persistent MDBrain-owned connection lifecycle to close, so shutdown is a no-op.

## Why the migration happened

The primary motivation was separation of ownership. Keeping a copied memory engine inside MDBrain meant two codebases could diverge, and keeping them aligned required repeated source copying that preserved the divergence rather than removing it. Moving memory behind an HTTP boundary with a pinned contract let Memongo evolve its retrieval, durability, migrations, and operations independently while MDBrain focused on the wiki and product surfaces.

The boundary also removed the problem of an in-repo memory database. The local engine could initialize wiki schema as a side effect of starting, and application code could not cleanly distinguish wiki storage failures from memory dependency failures. After the migration, each product initializes only its own database, and Memongo failures are explicit and typed rather than blurred by local coupling.

A clean-slate cutover was chosen because there were no production users or data to preserve at the time. That assumption is historical and should not be treated as a license to discard data in other environments.

## What was retained

The migration preserved the product shell and the wiki. Specifically:

- **API orchestration**: `apps/api/` retained its Hono server, v1 router, CORS, authentication, rate limiting, and error redaction. The API routes memory operations to the bridge and wiki operations to the engine, but the routing structure survived.
- **Delivery reconciler**: The durable delivery state machine in [`packages/wiki-engine/src/memory-delivery.ts`](../../packages/wiki-engine/src/memory-delivery.ts) and its runtime coordinator in `apps/api/src/memory-delivery-runtime.ts` were added as part of the migration. They record delivery intents before dispatch, reconcile with the original idempotency key, and promote wiki content only from confirmed receipts.
- **Wiki ownership**: `packages/wiki-engine/` retained its schema, CRUD, search, governance, contradiction detection, maintenance, connectors, and OKF interchange. The wiki gained its own store (`WikiStore`) and schema initializer, so it no longer depends on a memory manager for its MongoDB handle.
- **Product surfaces**: The MCP server, web console, client SDK, and tools package all survived the migration. Their interfaces were reconciled against the new bridge facade rather than rebuilt.

The convenience package [`packages/mdbrain-memory/src/index.ts`](../../packages/mdbrain-memory/src/index.ts) re-exports the remote client and bridge surfaces. It does not restore direct engine access.

## Before and after

| Concern | Before | After |
| --- | --- | --- |
| Memory runtime | Copied `packages/memory-engine` inside MDBrain (200 files) | Independently deployed Memongo |
| Memory integration | Local manager and package calls | Versioned authenticated HTTP |
| Wiki database handle | Derived from the memory manager | Owned by `WikiStore` |
| Schema lifecycle | Memory startup could initialize wiki schema | Each product initializes only its own database |
| Failure behavior | Local coupling could obscure dependency boundaries | Memongo failures are explicit and typed |
| Compatibility | Source-level drift | Version plus OpenAPI SHA-256 digest |
| Retry safety | Mixed local call semantics | Per-operation policy and idempotency metadata |
| Promotion | Could be coupled to an in-process write | Confirmed receipt followed by transactional wiki promotion |
| Fallback | Copied engine remained available | No local memory-engine fallback |

## Rules for future migration work

- Treat old documents that recommend Memongo package coupling as superseded.
- Reconfirm data ownership before any destructive migration; the 2026 clean-slate assumption is historical.
- Upgrade the Memongo contract by capturing and reviewing a new OpenAPI artifact under `docs/contracts/memongo/`, not by changing only the version string.
- Keep MDBrain and Memongo backups and restores independent. Reconcile cross-product references through receipts rather than shared database snapshots.
- Do not reintroduce a copied engine for rollback. Roll back to a known-good HTTP-gateway release while leaving Memongo data intact.
- Historical references to `packages/memory-engine` explain the migration; current production code must not depend on that path.

See [Design decisions](background--design-decisions) for the enduring architecture and [Pitfalls](background--pitfalls) for the invariants that protect it. See [Timeline and history](lore) for the commit-by-commit sequence.
