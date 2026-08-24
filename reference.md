# Reference

Active contributors: Rom Iluz

These pages collect MDBrain's configuration, public data shapes, and direct dependencies. They describe the current repository rather than a proposed deployment.

## Reference pages

| Page | Use it to |
| --- | --- |
| [Configuration](reference--configuration) | Set API, wiki, Memongo, logging, embedding, and LLM environment variables. |
| [Data models](reference--data-models) | Understand wiki collections, memory lifecycle types, delivery and mutation intents, and client-facing types. |
| [Dependencies](reference--dependencies) | Trace workspace package edges, external libraries, infrastructure services, and development tooling. |

## Source map

| Subject | Authoritative source |
| --- | --- |
| Environment template | `.env.example` |
| Workspace and scripts | `package.json` and per-package `package.json` files |
| Wiki collection schemas | `packages/wiki-engine/src/wiki-schema.ts` |
| Memory contract types | `packages/memory-bridge/src/memory-contract-types.ts` |
| Client-facing types | `packages/client/src/types.ts` |
| API runtime | `apps/api/src/app.ts`, `apps/api/src/server.ts` |
| Local MongoDB | `docker/mongodb/` |

For system boundaries and request flow, see [architecture](overview--architecture). For the shortest local setup, see [getting started](overview--getting-started). For trust boundaries and security, see [security](security).
