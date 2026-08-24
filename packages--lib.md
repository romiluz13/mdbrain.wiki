# Lib

Active contributors: Rom Iluz

## Purpose

`@mdbrain/lib` is the shared utilities and types package consumed by the server-side packages (`@mdbrain/memory-bridge` and `@mdbrain/wiki-engine`). It has no runtime dependencies — only `typescript`, `vitest`, and `@types/node` as dev dependencies. The package groups twelve modules covering auth, concurrency, env parsing, error formatting, logging, MIME detection, path resolution, secret redaction, retry logic, secret normalization, SSRF protection, and shared type definitions.

## Directory layout

```
packages/lib/src/
  index.ts            Barrel export for all modules
  auth.ts             API key resolution and rotation
  concurrency.ts      Worker-pool task runner
  env.ts              Environment variable parsing
  errors.ts           Error formatting with redaction
  logger.ts           Subsystem logger with level filtering
  mime.ts             MIME type detection from file extension
  paths.ts            User path resolution and data directories
  redact.ts           Sensitive text redaction patterns
  retry.ts            Async retry with exponential backoff
  secrets.ts          Secret input normalization
  ssrf.ts             SSRF protection for outbound requests
  types.ts            MdbrainConfig and SecretInput types
  types.memory.ts     MemoryConfig and MongoDB config types
```

## Key abstractions

| Abstraction | File | Role |
|---|---|---|
| `resolveApiKeyForProvider` | `packages/lib/src/auth.ts` | Maps a provider name to an env-var API key |
| `ApiKeyRotation` | `packages/lib/src/auth.ts` | Round-robin key rotation for multiple keys |
| `runTasksWithConcurrency` | `packages/lib/src/concurrency.ts` | Worker pool with configurable concurrency and error modes |
| `resolveEnv` / `resolveEnvCascade` | `packages/lib/src/env.ts` | Env var lookup with fallback and cascade |
| `formatErrorMessage` / `formatUncaughtError` | `packages/lib/src/errors.ts` | Error-to-string with automatic redaction |
| `createSubsystemLogger` | `packages/lib/src/logger.ts` | Leveled logger with child loggers |
| `detectMime` | `packages/lib/src/mime.ts` | File extension to MIME type mapping |
| `redactSensitiveText` | `packages/lib/src/redact.ts` | Pattern-based secret redaction |
| `retryAsync` | `packages/lib/src/retry.ts` | Async retry with backoff, jitter, and conditional retry |
| `normalizeOptionalSecretInput` | `packages/lib/src/secrets.ts` | Resolve `SecretInput` (string or `{ secretRef }`) |
| `assertAllowedHostOrIp` | `packages/lib/src/ssrf.ts` | SSRF guard for hostnames and IPs |
| `assertPublicHostname` | `packages/lib/src/ssrf.ts` | DNS-rebinding-aware public hostname check |
| `MemoryConfig` | `packages/lib/src/types.memory.ts` | Memory backend and MongoDB configuration |
| `MdbrainConfig` | `packages/lib/src/types.ts` | Top-level MDBrain configuration |

## Module reference

### Auth

`packages/lib/src/auth.ts` maps provider names to environment variables. `PROVIDER_ENV_MAPPINGS` covers 13 providers (OpenAI, Anthropic, Google/Gemini, Voyage, Mistral, Groq, DeepSeek, Together, Fireworks, Perplexity, Cohere, xAI) with their canonical env-var names. When a provider is not in the mapping, `resolveApiKeyForProvider` falls back to `{PROVIDER}_API_KEY` and `MDBRAIN_{PROVIDER}_API_KEY`. `requireApiKey` throws a descriptive error if no key is found. `ApiKeyRotation` provides round-robin rotation for providers with multiple keys (configured via `{PROVIDER}_API_KEYS` as a comma-separated list). `parseGeminiAuth` extracts the API key, project ID, and location for Google Cloud Gemini.

### Concurrency

`packages/lib/src/concurrency.ts` exports `runTasksWithConcurrency`, a worker-pool runner. It accepts an array of async task factories and a concurrency limit, spinning up `min(limit, tasks.length)` workers that pull from a shared index. Two error modes are supported: `"continue"` (collect all results, capture the first error) and `"stop"` (short-circuit on first error). An `onTaskError` callback is invoked per failure. The function has two overloads: a params-object form and a positional `(tasks, concurrency)` form that throws on the first error.

### Env

`packages/lib/src/env.ts` provides `isTruthyEnvValue` (accepts `1`, `true`, `yes`, `on`) and `isFalsyEnvValue` (accepts `0`, `false`, `no`, `off`, empty) for boolean env-var parsing. `resolveEnv` reads a single key with an optional fallback, and `resolveEnvCascade` tries keys in order, returning the first non-empty value.

### Errors

`packages/lib/src/errors.ts` formats errors safely. `formatErrorMessage` handles `Error` instances, strings, primitives, and objects (falling back to `JSON.stringify` or `Object.prototype.toString`), and runs the result through `redactSensitiveText`. `formatUncaughtError` preserves the stack trace for `Error` instances (also redacted) and short-circuits for `INVALID_CONFIG` errors. `extractErrorCode` and `readErrorName` extract structured fields, and `isErrno` / `hasErrnoCode` check for Node.js `ErrnoException` shapes.

### Logger

`packages/lib/src/logger.ts` exports `createSubsystemLogger`, which produces a `SubsystemLogger` with seven levels (`trace`, `debug`, `info`, `warn`, `error`, `fatal`, `silent`). The minimum level is resolved from `MDBRAIN_LOG_LEVEL`, or `debug` when `MDBRAIN_DEBUG=1` or `DEBUG=1`, defaulting to `info`. Each log line is formatted as `HH:MM:SS.mmm [subsystem] level: message {meta}`. Error and fatal lines go to `console.error`, warn to `console.warn`, debug and trace to `console.debug`, and the rest to `console.log`. The `child(name)` method creates a nested logger with a `parent/child` subsystem name.

### MIME

`packages/lib/src/mime.ts` maps file extensions to MIME types via a 90-entry `MIME_MAP` covering text, code, image, audio, video, archive, and office formats. `detectMime` accepts either a file path string (synchronous return) or a `DetectMimeOptions` object (async return) with `filePath`, `headerMime`, and `buffer`. URL paths are handled via `new URL()`. `isTextMime` returns true for `text/*` types and a list of `application/*` types that are text-like (JSON, XML, YAML, TOML, SQL, GraphQL, NDJSON, LD+JSON, shell scripts). `isImageMime` and `isAudioMime` check the `image/` and `audio/` prefixes.

### Paths

`packages/lib/src/paths.ts` resolves user-relative paths. `resolveUserPath` expands `~` and `~/` to the home directory and resolves relative paths. `mdbrainDataDir` returns `~/.mdbrain`, `mdbrainAgentDir(agentId)` returns `~/.mdbrain/agents/{agentId}`, and `ensureTrailingSlash` appends a platform separator if missing.

### Redaction

`packages/lib/src/redact.ts` exports `redactSensitiveText`, which applies 18 regex patterns to scrub secrets from text. The patterns match:

- Key-value assignments (`KEY=...`, `TOKEN:...`, `SECRET=...`, `PASSWORD=...`)
- JSON fields (`apiKey`, `token`, `secret`, `password`, `accessToken`, `refreshToken`)
- CLI flags (`--api-key ...`, `--token ...`)
- `Authorization: Bearer` headers
- PEM private key blocks (redacted to header/footer with `***redacted***` body)
- Provider-specific token prefixes (`sk-`, `ghp_`, `github_pat_`, `xox[baprs]-`, `gsk_`, `AIza`, `pplx-`, `npm_`, Telegram bot tokens)
- MongoDB connection string passwords

`maskToken` preserves the first 6 and last 4 characters of tokens 18+ characters long, replacing the middle with `***`. Shorter tokens are fully masked. `redactSecrets` is an alias for `redactSensitiveText`, and `getDefaultRedactPatterns` returns the pattern sources for inspection.

### Retry

`packages/lib/src/retry.ts` exports `retryAsync`, which supports two calling conventions: a simple attempt count with fixed exponential backoff, or a full `RetryOptions` object with `attempts`, `minDelayMs`, `maxDelayMs`, `jitter`, `shouldRetry` predicate, `retryAfterMs` extractor (for honoring server-side `Retry-After` hints), and `onRetry` callback. The default config is 3 attempts, 300 ms minimum delay, 30,000 ms maximum delay, no jitter. `resolveRetryConfig` merges defaults with overrides, clamping values to safe ranges. Jitter is applied as a multiplicative offset within `[-jitter, +jitter]` of the base delay.

### Secrets

`packages/lib/src/secrets.ts` exports `normalizeOptionalSecretInput`, which resolves a `SecretInput` — either a plain string (sanitized by stripping newlines and trimming) or a `{ secretRef: string }` object that points to an environment variable. This lets configuration reference secrets by env-var name without embedding the value in config files.

### SSRF

`packages/lib/src/ssrf.ts` protects outbound requests against server-side request forgery. `assertAllowedHostOrIp` checks a hostname or IP against the policy: it blocks known metadata endpoints (`metadata.google.internal`), localhost variants, `.local` and `.internal` suffixes, and private IP ranges (RFC 1918, loopback, link-local, RFC 2544 benchmark range, IPv6 ULA `fc00::`/`fd00::` and link-local `fe80::`). An allowlist supports exact matches and `*.domain` wildcard patterns. `assertPublicHostname` extends the check by performing a DNS lookup and verifying that none of the resolved addresses are private — guarding against DNS rebinding. `SsrFBlockedError` is thrown on violation. The policy can opt in to private network access via `allowPrivateNetwork` or `dangerouslyAllowPrivateNetwork`.

### Types

`packages/lib/src/types.ts` defines `MdbrainConfig` (the top-level config with `memory`, `models`, and `agents` sections) and `SecretInput` (a string or `{ secretRef }` pointer). `packages/lib/src/types.memory.ts` defines the memory configuration surface: `MemoryConfig` with `backend`, `citations`, `sources` toggles, and a large `MemoryMongoDBConfig` covering connection pooling, deployment profiles, embedding mode, fusion method, recall profiles, quantization, change streams, KB chunking, episode synthesis, graph extraction, query rewriting, reranking, caching, and relevance telemetry. `MemoryScope` defines the six scope levels: `session`, `user`, `agent`, `workspace`, `tenant`, `global`.

The package exposes subpath exports `@mdbrain/lib/types` and `@mdbrain/lib/types/memory` for type-only imports, so packages can depend on just the types without pulling in the runtime utilities.

## How it fits together

```mermaid
graph TD
    subgraph Lib["@mdbrain/lib"]
        Auth[auth.ts]
        Conc[concurrency.ts]
        Env[env.ts]
        Err[errors.ts]
        Log[logger.ts]
        Mime[mime.ts]
        Paths[paths.ts]
        Redact[redact.ts]
        Retry[retry.ts]
        Sec[secrets.ts]
        Ssrf[ssrf.ts]
        Types[types.ts + types.memory.ts]
    end

    Bridge["@mdbrain/memory-bridge"] --> Auth
    Bridge --> Env
    Bridge --> Redact
    Bridge --> Retry
    Bridge --> Ssrf
    Bridge --> Types
    Wiki["@mdbrain/wiki-engine"] --> Log
    Wiki --> Conc
    Wiki --> Mime
    Wiki --> Paths
    Wiki --> Redact
    Wiki --> Types
```

## Integration points

- [Memory bridge](packages--memory-bridge) — consumes auth, env, redaction, retry, SSRF, and type modules
- [Governed wiki engine](wiki-engine/index.md) — consumes logger, concurrency, MIME, paths, redaction, and type modules
- [External dependency graph](reference--dependencies) — `@mdbrain/lib` as a leaf dependency
- [Trust boundaries](security) — SSRF protection and secret redaction roles

## Entry points for modification

- **Add a new provider**: add an entry to `PROVIDER_ENV_MAPPINGS` in `packages/lib/src/auth.ts`.
- **Add a new redaction pattern**: add a `RegExp` to `DEFAULT_REDACT_PATTERNS` in `packages/lib/src/redact.ts`.
- **Add a new MIME type**: add the extension-to-MIME mapping to `MIME_MAP` in `packages/lib/src/mime.ts`.
- **Add a new SSRF rule**: extend `BLOCKED_HOSTNAMES` or `PRIVATE_IPV4_RANGES` in `packages/lib/src/ssrf.ts`.
- **Add a new shared type**: define it in `packages/lib/src/types.ts` or `packages/lib/src/types.memory.ts`, export it from `packages/lib/src/index.ts`, and add a subpath export to `packages/lib/package.json` if it should be importable separately.

## Key source files

| File | Lines | Role |
|---|---|---|
| `packages/lib/src/auth.ts` | 95 | Provider API key resolution and rotation |
| `packages/lib/src/concurrency.ts` | 75 | Worker-pool task runner |
| `packages/lib/src/env.ts` | 30 | Boolean and string env parsing |
| `packages/lib/src/errors.ts` | 55 | Error formatting with redaction |
| `packages/lib/src/logger.ts` | 100 | Subsystem logger with seven levels |
| `packages/lib/src/mime.ts` | 165 | Extension-to-MIME mapping and type checks |
| `packages/lib/src/paths.ts` | 25 | Path resolution and data directories |
| `packages/lib/src/redact.ts` | 85 | 18-pattern sensitive text redaction |
| `packages/lib/src/retry.ts` | 110 | Async retry with backoff and jitter |
| `packages/lib/src/secrets.ts` | 22 | Secret input normalization |
| `packages/lib/src/ssrf.ts` | 120 | SSRF protection and DNS rebinding guard |
| `packages/lib/src/types.ts` | 30 | `MdbrainConfig` and `SecretInput` |
| `packages/lib/src/types.memory.ts` | 120 | `MemoryConfig` and `MemoryMongoDBConfig` |
| `packages/lib/src/index.ts` | 65 | Barrel export for all modules |
