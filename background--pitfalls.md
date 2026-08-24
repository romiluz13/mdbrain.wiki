# Pitfalls

The highest-risk MDBrain changes cross storage, authorization, or service boundaries. Preserve these invariants when changing the wiki, memory gateway, connectors, or search pipeline.

## Do not persist optional fields as `undefined`

MongoDB `$jsonSchema` validators reject an optional field when the field exists with the wrong BSON type. The scar comment in [`AGENTS.md`](../../AGENTS.md) records this lesson from 2026-07-12: "normalizeInput in wiki-bridge.ts must NOT set optional fields to undefined — use conditional spread (only when the value is truthy). Setting embedding: undefined when the schema says bsonType: 'array' causes 'Document failed validation' on every insert."

In [`normalizeInput()`](../../packages/wiki-engine/src/wiki-bridge.ts), optional values are added with conditional spreads rather than assigning `undefined`:

```typescript
...(input.entityId ? { entityId: input.entityId } : {}),
...(input.okfConceptId ? { okfConceptId: input.okfConceptId } : {}),
...(input.okfBundleId ? { okfBundleId: input.okfBundleId } : {}),
...(input.sourceAgent ? { sourceAgent: input.sourceAgent } : {}),
```

The same pattern applies to nested claim, question, and relationship objects inside `normalizeInput`: each optional field is set only when it has a value, using `if (c.writerAgent) claim.writerAgent = c.writerAgent` guards. Omitting a field is valid when no value exists. Persisting it as `undefined` can fail every insert because the schema accepts a specific BSON type, not the representation of an undefined-valued field. This applies to all optional schema fields, not only embeddings.

## Do not run search stages without Atlas Search

`$vectorSearch`, `$search`, `$rankFusion`, and `$rerank` require Atlas Search (`mongot`). Plain MongoDB Community does not support these stages. MDBrain uses Atlas Local Preview via [`docker/mongodb/docker-compose.preview.yml`](../../docker/mongodb/docker-compose.preview.yml), which bundles `mongod` and `mongot` in a single container (`mongodb/mongodb-atlas-local:preview`). The multi-container stack at [`docker/mongodb/docker-compose.mongodb.yml`](../../docker/mongodb/docker-compose.mongodb.yml) provides three tiers: standalone (no transactions, `$text` only), replicaset (transactions, `$text` only), and fullstack (transactions, `$vectorSearch`, `$search`, auto-embeddings). Only the fullstack and preview tiers include `mongot`.

Auto-embeddings require an Atlas Model API key with an `al-` prefix, not a direct Voyage `pa-` key. The preview compose file notes this in its comments: "Direct Voyage keys (pa-...) will NOT work — mongot routes through ai.mongodb.com."

[`packages/wiki-engine/src/wiki-search.ts`](../../packages/wiki-engine/src/wiki-search.ts) returns an empty list when Atlas search indexes are unavailable and keeps seed results when graph expansion fails. Callers therefore cannot infer from `[]` alone that no matching page exists. Other current search edges: `minScore` is accepted but not applied to final results; application-side reranking replaces scores by array position rather than reliably reordering by result identity; native `$rerank` failure falls back to the non-reranked pipeline.

## Do not weaken the Memongo contract boundary

MDBrain accepts only the pinned Memongo version and OpenAPI digest in [`packages/memory-bridge/src/memongo-runtime.ts`](../../packages/memory-bridge/src/memongo-runtime.ts). The client in [`packages/memory-bridge/src/memongo-http-client.ts`](../../packages/memory-bridge/src/memongo-http-client.ts) fetches `/openapi.json`, canonicalizes the JSON, computes its SHA-256, and compares it against `MEMONGO_CONTRACT_SHA256` before sending any traffic. If the version or digest does not match, the client throws `INCOMPATIBLE_CONTRACT`.

Contract drift is the risk this guards against: a Memongo deployment that reports version `2.0.1` but has changed its response shapes, paths, or semantics. The validators in [`packages/memory-bridge/src/memongo-gateway-contract.ts`](../../packages/memory-bridge/src/memongo-gateway-contract.ts) provide a second layer of defense by checking each response's structure before it enters MDBrain.

Do not:

- import Memongo packages or source;
- read Memongo collections directly;
- restore `packages/memory-engine` as a fallback;
- share database credentials or schema initialization;
- expose a generic authenticated proxy;
- send control-plane credentials through tenant operations;
- silently downgrade a dependency failure to an empty success.

Contract upgrades require a new captured contract under `docs/contracts/memongo/`, a new digest, updated validators, fixtures, and readiness evidence.

## Do not reconstruct existing claims

Unrelated page edits must preserve each claim's evidence, writer, derivation chain, supersession link, source memory ID, and validity interval. Treat the existing claim object as the source of truth and append accepted claims or change only fields named by the operation. Rebuilding claims from a smaller input shape can silently erase provenance while leaving the page apparently valid. The `updateWikiPage` path in [`packages/wiki-engine/src/wiki-bridge.ts`](../../packages/wiki-engine/src/wiki-bridge.ts) preserves existing claims and appends accepted new ones through the pipeline gate.

## Do not move deduplication before contradiction detection

The write gate in [`packages/wiki-engine/src/wiki-contradictions.ts`](../../packages/wiki-engine/src/wiki-contradictions.ts) detects and records cross-page contradictions before checking same-page near-duplicates. Similar wording can still carry opposite polarity. A deduplication-first pipeline can reject the incoming claim before the contradiction becomes visible. Keep tests that assert this ordering whenever claim matching changes. See [Design decisions](background--design-decisions) for the rationale.

## Do not authorize only the first read

Scope and permission checks must cover direct lookup, search, revisions, transclusion, graph expansion, contradiction records, lint, and export. Apply governance before retrieval and again after an operation introduces additional pages. [`packages/wiki-engine/src/wiki-governance.ts`](../../packages/wiki-engine/src/wiki-governance.ts) enforces scope and permission filters on every read path, not just the API edge.

An `admin` trust tier bypasses page permission predicates in the current governance module, but it does not remove exact `scope` and `scopeRef` filtering. Do not treat trust tier as global scope authority. Request bodies are not an authority source. Roles, departments, groups, trust tier, capabilities, and allowed scopes come from [`ApiPrincipal`](../../apps/api/src/principal.ts). Request parameters may only select within those grants.

## Do not retry ambiguous writes as ordinary requests

Memongo write retries are safe only where the operation policy and idempotency key make them safe. A timeout or network failure after dispatch can leave the intent in `outcome-unknown`. Use the delivery intent state machine in [`packages/wiki-engine/src/memory-delivery.ts`](../../packages/wiki-engine/src/memory-delivery.ts). Reconcile with the same operation identity, payload fingerprint, scope, and idempotency key. Never invent a new key for a retry, infer success from a timeout, or promote wiki content before a confirmed receipt.

## Do not bypass the wiki transaction owner

[`WikiStore`](../../packages/wiki-engine/src/wiki-store.ts) owns the client and transaction boundary. API mutations use [`apps/api/src/wiki-store-runtime.ts`](../../apps/api/src/wiki-store-runtime.ts) to pass one session through the page write, revision, audit intent, and promotion state. The MongoDB transaction cannot include the remote Memongo HTTP request. Record intent before dispatch and commit the result in a later transaction. Production needs a replica set or compatible MongoDB deployment; a ping alone does not prove transaction readiness.

## Do not run git-diff maintenance on shallow clones

Git-diff maintenance in [`packages/wiki-engine/src/wiki-maintenance.ts`](../../packages/wiki-engine/src/wiki-maintenance.ts) detects changed source files by comparing content hashes (`maintenanceHash`) against the values stored on wiki pages. The caller supplies the list of changed sources, which in practice comes from a `git diff` between commits. A shallow clone (the default in many CI runners) lacks full commit history and cannot compute diffs between arbitrary commits. The CI workflow at [`.github/workflows/ci.yml`](../../.github/workflows/ci.yml) explicitly sets `fetch-depth: 0` to avoid this problem.

On a shallow clone, `git diff` between the checked-out commit and an earlier one returns nothing or errors, so `detectChangedSources()` receives an empty or partial changed-file list. Wiki pages that should be regenerated are skipped, and their `maintenanceHash` values go stale without triggering an update. The same limitation affects any wiki delta computation that relies on comparing two git revisions. If a maintenance or delta workflow runs in an environment that might use shallow clones, verify that full history is available before relying on the diff output.

## Do not trust lexical path checks alone

OKF and Obsidian exports turn slugs into paths. [`packages/wiki-engine/src/filesystem-containment.ts`](../../packages/wiki-engine/src/filesystem-containment.ts) rejects absolute paths, drive-qualified paths (like `C:\` on Windows), parent traversal (`..` segments), backslash separators, and symlink escapes. It validates all targets before writing any file, then proves real-path containment under the configured root using `fs.realpathSync`.

The checks are layered: `resolveRelativeFile` rejects drive-qualified, absolute, backslash-containing, and parent-traversing paths. `assertExistingPathContained` resolves the nearest existing ancestor through `realpathSync` and checks it falls within the root. `assertTargetIsNotSymlink` rejects symbolic links at the final target. After writing, `isWithinRoot` confirms the real path of the written file is still inside the root. Use this module rather than adding another path-joining implementation.

## Do not trust X-Forwarded-For for rate limiting by default

The rate limiter in [`apps/api/src/app.ts`](../../apps/api/src/app.ts) is a simple in-memory per-IP sliding window. By default it does not trust the `X-Forwarded-For` header, because a client can spoof that header to bypass per-IP limits. The default IP resolution uses `x-real-ip` or falls back to `"unknown"`.

Setting `MDBRAIN_API_TRUST_PROXY=true` changes this: the limiter then takes the first value from `X-Forwarded-For`, falling back to `x-real-ip`. This is intended for deployments behind a reverse proxy that overwrites the header with the true client IP. Enabling it without such a proxy lets any client set an arbitrary IP and evade the rate limit. The limiter is also single-instance and in-memory, so it does not coordinate across multiple API processes.

## Do not advertise connector shells as synchronization

The GitHub, Confluence, Notion, Slack, and CRM classes in [`packages/wiki-engine/src/wiki-connectors.ts`](../../packages/wiki-engine/src/wiki-connectors.ts) validate configuration and map some permissions, but discovery returns no live sources and ingestion writes no wiki pages. Obsidian discovers and exports files, but its `ingest()` method also does not create pages. Treat these adapters as read-first or preview seams. Production claims require source API access, durable cursors, replay behavior, ACL mapping, revocation, deletion, and governed wiki writes.

## Do not expose secrets through connector results

Connector credentials and Memongo keys belong in server-side configuration or a secret provider. Authentication results, logs, errors, public route responses, and delivery administration responses must contain only non-secret metadata. Keep tenant and control credentials separate. Reject credential-bearing URLs and preserve log redaction when changing transport code. See [Security](security) for the trust boundary model.

## Do not confuse content trust with authorization trust

OKF `generated`, `verified`, and related provenance fields describe the content. MDBrain `trustTier`, capabilities, subjects, groups, roles, departments, and privacy tiers determine access. Importing a document that claims human verification must not elevate its authorization.
