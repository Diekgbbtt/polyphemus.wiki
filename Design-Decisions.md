# Design Decisions and Alternatives

This page records decisions observable in code and ratified design files. It does not infer rejected alternatives from folder names.

| Decision | Chosen design and reason | Alternative not selected / revisit condition | Evidence |
|---|---|---|---|
| Separate L0 facts from L1 judgments | Co-resident label namespaces with cross-layer evidence edges preserve epistemic status and allow cheap traversal | One flattened graph would blur observation and inference; separate Neo4j databases are unavailable in Community and would complicate traversal | `db/neo4j/l1_schema.py`, `docs/design/L1-MVP-plan.md` |
| Curator sole-writer model | LLM roles emit typed deltas; deterministic curators enforce identity, provenance, labels, and relationship allowlists | Direct model-authored Cypher is flexible but bypasses invariants and replay safety | `recon/domain/curator.py`, `analysis/l1_curator.py` |
| Native cross-layer edges | `AGGREGATES`/`SURFACES_AT` directly connect L1 to L0 and carry judgment metadata | Reified judgment nodes add indirection and identity complexity without a current query need | `l1_schema.py`, `l1_curator.py` |
| One runtime worker loop | Shared registries, gates, cancellation, checkpointer, and no internal RPC | Process-per-module improves isolation but needs distributed delivery and lifecycle ownership; revisit if workload/fault isolation exceeds in-process control | `app/runtime.py`, `docs/design/module-runtime-architecture.md` |
| Analysis decoupled from recon | Per-run FIFO lets recon finish independently and analysis drain progressively | Blocking recon until analysis finishes couples failure and latency; durable queue not chosen yet, so restart recovery is limited | `analysis/feed.py`, `analysis/lifecycle.py`, `docs/design/recon-analysis-decoupling.md` |
| Chunk-major specialised analysis | `assigner → mechanism_typist → data_modeller` lets later roles re-read committed graph facts | One broad analyst prompt caused responsibility interference and poor typed control | `analysis/supervisor.py`, role modules/skills |
| Deterministic recon default | Code owns phase DAG, parsers, gates, batching; LLMs are bounded; browser crawl is explicit | Fully agentic orchestration is harder to reproduce, scope, and evaluate | `recon/control/jobs.py`, `domain/pod.py`, `crawl/` |
| Remove noisy/broken jobs from scheduling | `gau`, `amass`, and `paramspider` are not production phases for documented compatibility/load/noise reasons | Keeping every available tool increases superficial coverage but degrades signal or reliability | comments in `recon/control/jobs.py` |
| Separate hunting memory from attack surface | Hypotheses and experiments use project-scoped files and produced/consumed handoffs | Writing hypotheses into L1 would conflate derived target model and transient test state | `hunt_store.py`, `hunter_memory.py`, `pod_memory.py` |
| Produced/consumed mover protocol | Admission plus rename provides retryable at-least-once delivery with session-ID deduplication | Fire-and-forget can lose work; database queue would add infrastructure and migration but may be justified for multi-process scale | `mover.py`, `surfer.py`, issue #169 |
| LightRAG stores methodology, not target truth | Retrieval enriches test design while L0/L1 stays authoritative | Indexing target facts into the methodology KB would weaken provenance and freshness boundaries | `lightrag/types.py`, hunting tool wiring, ingestion sources |
| Separate LiteLLM database | Gateway schema tooling owns `polymerhus_gateway` on the same PG instance | Sharing the application DB was observed to conflict/drop foreign tables | `db/postgres/init.sql`, `gateway_entrypoint.py` |
| Fail-open at optional boundaries | Skills, tracing, individual deltas, and KB calls degrade locally to preserve a run and evidence trail | Fail-fast gives simpler semantics but makes optional telemetry/one bad record abort discovery; required runtime admission still fails closed | loader/curators/tracing/mover code |
| Read-only frontend | UI presents project graph and live runs through REST | Direct DB access or mutation UI would bypass API contracts; control surfaces can be added only with explicit use cases | `frontend/src/api/client.ts`, `App.tsx` |

## Document/code discrepancies

1. **Hunting dispatch:** older design/eval text says pod dispatch is absent. Current `runtime.py`, `surfer.py`, and `mover.py` implement orchestrator→hunter→pod delivery. Code wins.
2. **Skill architecture:** `skills/README.md` still reads as recon-focused/proposed. `skill_for` is implemented and used by all three discovery stages.
3. **Paths:** older docs use `agent/...`; current code uses `src/polymerhus/...`. LightRAG remains top-level.
4. **Evaluation harness:** `docs/design/eval-harness-design.md` accurately labels itself design-only, but its hunting readiness caveats predate the dispatch wiring. The target service/oracle remain unimplemented.
5. **Hunting Artifact:** documentation may use the conceptual singular, but no concrete `HuntingArtifact` class exists; the schema family is authoritative.
6. **LightRAG HTTP route:** the opening docstring in `lightrag/api.py` calls the route a simulation-side seam whose final receiver does not exist. The router is now mounted by `src/polymerhus/app/main.py` at `/lightrag/query`; treat the stale docstring as historical intent, while the route and hunting tool remain two distinct current query seams.

## Decision hygiene

When documentation and code disagree, use this precedence for current behaviour: executable production path and schema → tests that exercise it → current Compose/config → ratified design decision → historical plan/STATE entry. Preserve the disagreement rather than silently rewriting history.
