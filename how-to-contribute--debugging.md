# Debugging

Active contributors: Rom Iluz

Start with the narrowest observable boundary. Separate process health from dependency readiness, then inspect the dependency named by the failed check. Structured logging and redaction are built into `packages/lib`, so you can raise the log level without exposing secrets.

## Logging

### Levels

`packages/lib/src/logger.ts` defines seven log levels ordered by priority:

| Level | Priority | Console target |
| --- | --- | --- |
| `trace` | 0 | `console.debug` |
| `debug` | 1 | `console.debug` |
| `info` | 2 | `console.log` |
| `warn` | 3 | `console.warn` |
| `error` | 4 | `console.error` |
| `fatal` | 5 | `console.error` |
| `silent` | 6 | (suppressed) |

The minimum level is resolved at each call from `process.env.MDBRAIN_LOG_LEVEL`. If that variable is unset, `MDBRAIN_DEBUG=1` or `DEBUG=1` sets the floor to `debug`. The default is `info`.

### Structured output

Each log line is formatted as:

```text
HH:MM:SS.mmm [subsystem] level: message {meta}
```

`createSubsystemLogger(subsystem)` returns a `SubsystemLogger` with `trace`, `debug`, `info`, `warn`, `error`, `fatal`, and `raw` methods. The `meta` argument is serialized to JSON and appended to the line. The `child(name)` method creates a nested logger with a `parent/child` subsystem prefix, so you can trace a request through subsystems without losing context.

### Environment debugging

Set `MDBRAIN_LOG_LEVEL` to increase verbosity:

```bash
MDBRAIN_LOG_LEVEL=debug bun run --cwd apps/api dev
```

The `.env.example` file documents `MDBRAIN_LOG_LEVEL` with accepted values `debug | info | warn | error` and a default of `info`. For deep tracing, use `trace`. For production noise reduction, use `warn` or `error`. The logger reads the environment on every call, so you do not need to restart after exporting the variable in the same process group.

### Error formatting and redaction

`packages/lib/src/errors.ts` and `packages/lib/src/redact.ts` run before error messages reach logs or API responses:

- `formatErrorMessage` converts any value to a string and applies `redactSensitiveText`.
- `formatUncaughtError` includes the stack for `Error` instances (after redaction) and handles `INVALID_CONFIG` codes without the stack.
- `redactSensitiveText` masks API keys, bearer tokens, PEM private keys, MongoDB connection-string passwords, and known provider key prefixes (`sk-`, `ghp_`, `xox`, `AIza`, `npm_`, and others). Tokens are masked to `prefix***suffix`; short tokens become `***`.

Do not bypass redaction when logging raw errors. Route unexpected values through `formatErrorMessage` or `formatUncaughtError` so secrets do not leak into logs.

## Common errors

### MemongoHttpError

`MemongoHttpError` is defined in `packages/memory-bridge/src/memongo-http-client.ts`. It is thrown when a scoped tenant request or control request fails after retries and redirects. The error carries the HTTP status, the operation name, and a dependency tag (`contract`, `retrieval`, `control`, `embedding`, or `vector`) that the API readiness probe uses to identify which Memongo lane is down.

### WikiDuplicateSlugError

`WikiDuplicateSlugError` is defined in `packages/wiki-engine/src/wiki-bridge.ts`. It is thrown when `createWikiPage` or `updateWikiPage` encounters a slug that already exists. The error is mapped to an HTTP 409 conflict in the wiki routes. If you see this during a migration or import, check for duplicate slug inputs before retrying.

### Contract incompatibility

`packages/memory-bridge/src/memongo-http-client.ts` fetches the OpenAPI spec before the first scoped request and compares the advertised version and canonical digest against the pinned values. If either does not match, the client rejects the contract and no tenant traffic flows. This is a fail-closed design: do not bypass the check to restore traffic. Either restore the pinned Memongo version or perform the contract capture and compatibility review described below.

### MongoDB validation errors

MongoDB `$jsonSchema` validators reject JavaScript `undefined` when a field has a concrete BSON type. If you see a `Document failed validation` error on a wiki page insert, check that optional fields are absent rather than set to `undefined`. The pattern in `packages/wiki-engine/src/wiki-bridge.ts` uses conditional spreads:

```ts
const document = {
	requiredField,
	...(optionalValue ? { optionalField: optionalValue } : {}),
}
```

`AGENTS.md` records this constraint. Preserve the conditional-spread pattern when extending page documents.

## Troubleshooting runbook

### Distinguish health from readiness

The API exposes two different probes:

```bash
curl -fsS "$MDBRAIN_API_URL/health"
curl -fsS "$MDBRAIN_API_URL/ready"
```

`/health` only confirms that `apps/api` is serving requests. `/ready` verifies the Memongo contract and required readiness lanes, pings the wiki database, and executes a wiki transaction. A failed `/ready` response returns HTTP 503 with `DEPENDENCY_NOT_READY` and identifies `memongo`, a more specific `memongo.contract`, `memongo.retrieval`, `memongo.control`, `memongo.embedding`, or `memongo.vector` dependency, or `wiki`.

Readiness probes are coalesced and cached for one second in `apps/api/src/app.ts`. Wait longer than one second before using a new response to confirm a configuration change.

### Verify the Memongo contract

`packages/memory-bridge/src/memongo-runtime.ts` requires `MEMONGO_API_URL` and `MEMONGO_API_KEY`. If `MEMONGO_READINESS_CONTROL_LANES` includes `control`, `embedding`, or `vector`, it also requires `MEMONGO_CONTROL_API_KEY`. Lane names must be unique.

Check these conditions in order:

1. Confirm that the endpoint responds at `/health`, `/ready`, and `/openapi.json`.
2. Use HTTPS for non-loopback endpoints. Plain HTTP is accepted only for loopback development when `MEMONGO_ALLOW_INSECURE_LOCAL=1`.
3. Keep credentials out of `MEMONGO_API_URL`; pass them through the key variables.
4. Compare the advertised OpenAPI version and canonical digest with `MEMONGO_CONTRACT_VERSION` and `MEMONGO_CONTRACT_SHA256` in `packages/memory-bridge/src/memongo-runtime.ts`.
5. Inspect `packages/memory-bridge/src/memongo-http-client.test.ts` when changing status mapping, retries, redirects, or malformed-response handling.

`bun run contract:capture` runs `scripts/capture-memongo-contract.ts` against `MEMONGO_API_URL`. It reads Memongo's health, readiness, and OpenAPI endpoints, writes versioned evidence under `docs/contracts/memongo/`, and refuses to overwrite existing evidence. Run it only as part of an intentional contract capture and compatibility review.

### Verify the MongoDB connection

The wiki requires `MDBRAIN_WIKI_MONGODB_URI`. `MDBRAIN_WIKI_DATABASE` defaults to `mdbrain_wiki`, and `MDBRAIN_WIKI_COLLECTION_PREFIX` defaults to `mdbrain_`. `.env.example` shows the variables expected by the API.

The readiness path in `apps/api/src/wiki-store-runtime.ts` does more than ping MongoDB: it starts a transaction and reads from the wiki pages collection. A standalone `mongod` can answer a ping but still fail with an error such as:

```text
Transaction numbers are only allowed on a replica set member or mongos
```

Use a replica set or sharded cluster. For local development:

```bash
# CRUD, governance, revisions, and transactions without Atlas Search
docker compose -f docker/docker-compose.minimal.yml up -d

# Atlas Search, vector search, and auto-embeddings
docker compose -f docker/mongodb/docker-compose.preview.yml up -d
```

The standalone tier in `docker/mongodb/docker-compose.mongodb.yml` does not support transactions and is not sufficient for integrated wiki mutation tests.

### Verify Atlas Search requirements

`packages/wiki-engine/src/wiki-schema.ts` creates ordinary MongoDB indexes separately from the `wiki_pages_vector` and `wiki_pages_text` search indexes. Search-index management requires `mongot`, available through Atlas or the Atlas Local preview stack. On plain Community Server without `mongot`, schema initialization logs that search-index management is unavailable and continues.

This graceful initialization does not make hybrid search available. `packages/wiki-engine/src/wiki-search.ts` returns an empty result when the search aggregation cannot use its indexes. If search unexpectedly returns no results:

1. Confirm that the deployment includes `mongot`, not only `mongod`.
2. Inspect the MongoDB startup and `mongot` logs.
3. Confirm that both `wiki_pages_vector` and `wiki_pages_text` exist for the configured collection prefix.
4. For auto-embedding, use a MongoDB Atlas Model API key with an `al-` prefix. A direct Voyage `pa-` key is not accepted by the local `mongot` path.
5. Start Atlas Local preview with `VOYAGE_API_KEY` already set; it enables auto-embedding at container startup.

Native `$rerank` is optional. If the server rejects that stage, `packages/wiki-engine/src/wiki-search.ts` retries without reranking. A failure after that retry returns no search results, so inspect the underlying search-index availability rather than treating an empty array as proof that no page matches.

### Debug web build and deployment failures

Use the package-local commands to isolate the web application:

```bash
bun run --cwd apps/web check-types
bun run --cwd apps/web build
bun run --cwd apps/web test
bun run --cwd apps/web test:e2e
```

Browser tests expect port 3040. If Playwright cannot start its server, check for an existing process on `http://127.0.0.1:3040` and run the package build separately to distinguish a Next.js compilation failure from a browser-test failure.

## Failure lookup

| Symptom | Check | Next action |
| --- | --- | --- |
| `/health` passes and `/ready` returns 503 | The `dependencies` field in the response | Follow the Memongo or wiki section above. |
| `INCOMPATIBLE_CONTRACT` | Memongo `/openapi.json` version and canonical digest | Restore the pinned service version or perform the contract review and capture workflow. |
| `MemongoHttpError` with a dependency tag | The named lane (`contract`, `retrieval`, `control`, `embedding`, `vector`) | Verify the corresponding Memongo endpoint and credentials. |
| `WikiDuplicateSlugError` | Duplicate slug in the create or update input | Remove or rename the duplicate before retrying. |
| `Document failed validation` on wiki insert | Optional fields set to `undefined` instead of absent | Use conditional spreads; see [Patterns and conventions](how-to-contribute--patterns-and-conventions). |
| Wiki ping works but readiness fails | Transaction support on the configured MongoDB topology | Use a replica set or sharded cluster. |
| Wiki search returns an empty result for known content | `mongot`, search indexes, and the Atlas model key | Restore the full search stack and allow indexes to initialize. |
| Vitest passes but web interaction is broken | `apps/web/e2e/showcase.e2e.ts` | Run `bun run --cwd apps/web test:e2e` on desktop and mobile projects. |
| Secrets appear in logs | Error messages not routed through `redactSensitiveText` | Use `formatErrorMessage` or `formatUncaughtError` from `packages/lib/src/errors.ts`. |

See the [API application](apps--api), [web application](apps--web), and [Context delivery](features--context-delivery) for the boundaries behind these checks. For environment variables, see [Configuration](reference--configuration). For trust boundaries, see [Security](security).
