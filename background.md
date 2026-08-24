# Background

Active contributors: Rom Iluz

MDBrain is a governed company wiki backed by MongoDB and paired with Memongo for long-term agent memory. Wiki pages are the durable, browsable product artifact; Memongo supplies memory ingestion, lifecycle, and retrieval through a versioned HTTP service.

## A young project with rapid evolution

MDBrain started on 2026-07-08 with a single import commit (`3695cfe`) that brought 365 files and 133,325 lines of Memongo source into a new repository. In the six weeks that followed, the project gained a governed wiki engine, OKF interchange, hybrid search, contradiction detection, self-maintenance, connectors, a web console, and a Memongo HTTP boundary that replaced the copied memory engine entirely. By 2026-08-23 the tree had moved from 365 files to 313, with tracked TypeScript and JavaScript files falling from 256 to 152 even as new wiki and delivery code was added.

That compression is visible in the commit history. Three repo-wide renames hit 234, 231, and 238 files in the first week alone. The largest single rewrite, the Memongo HTTP cutover on 2026-08-19, changed 403 files with 34,852 insertions and 113,081 deletions. The project's young age and rapid evolution mean that early design assumptions sometimes changed within days of being written down. For the commit-by-commit sequence, see [Timeline and history](lore).

## How the product took shape

The July 2026 design moved the repository from a memory-first framework toward an LLM-maintained wiki. Its three-layer model separated raw evidence and graph data, synthesized `wiki_pages`, and the schemas and policies that govern those pages. Claims, evidence, contradictions, questions, relationships, backlinks, revisions, and maintenance metadata became first-class wiki data rather than incidental retrieval output.

That first design still assumed a local copied memory engine. The August 2026 architecture review found that the copy had diverged from Memongo in correctness, durability, retrieval, and operations. The accepted replacement kept MDBrain's wiki and product work while moving memory operations behind authenticated HTTP. The source cutover landed in commit `09ca531` on August 19, 2026.

The current boundary is:

```text
Applications, agents, and operators
                 |
                 v
          MDBrain API
          /           \
         v             v
MDBrain wiki store   Memory bridge
         |             |
         v             v
  wiki MongoDB      Memongo HTTP
                       |
                       v
                memory MongoDB
```

MDBrain and Memongo may use one physical MongoDB cluster in local or OSS deployments, but they use separate logical databases and credentials. They never share collection ownership or schema initialization.

## Why the wiki is separate from memory

Wiki and memory have different responsibilities and lifecycles.

- Memongo owns events, structured and procedural memory, episodes, graph data, knowledge-base chunks, memory jobs, and retrieval state.
- MDBrain owns wiki pages, revisions, governance, connectors, OKF interchange, delivery intents, promotion policy, and user-facing product surfaces.
- The boundary lets Memongo improve independently without forcing MDBrain to copy source or synchronize an internal fork.
- Separate databases, credentials, migrations, backups, and release cadences limit failure and compromise scope.
- An unavailable Memongo dependency remains visible as a dependency failure or degraded result. MDBrain does not silently fall back to a stale local engine.

See [Design decisions](background--design-decisions) for the reasons behind this split and [Migration context](background--migration-context) for how the August 2026 cutover happened.

## Where to continue

- [Design decisions](background--design-decisions) explains ownership, MongoDB and Atlas, governance ordering, and durable delivery.
- [Migration context](background--migration-context) records the transition from the copied engine to the Memongo HTTP contract.
- [Pitfalls](background--pitfalls) lists invariants that are easy to break.
- [Architecture](overview--architecture) traces current runtime requests.
- [Wiki engine](packages--wiki-engine) documents the MDBrain-owned knowledge layer.
- [Memory bridge](packages--memory-bridge) documents the Memongo boundary.
- [Security](security) documents trust boundaries and authorization.
- [Coding patterns](how-to-contribute--patterns-and-conventions) documents conventions for contributing.
