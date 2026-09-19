# Analysis

Analysis is the epistemic boundary between observed L0 facts and derived L1 judgments. It receives curated recon chunks, re-reads the graph, asks specialised proposer roles for typed deltas, and commits only through `L1Curator`.

## Pipeline

```mermaid
flowchart TD
    KB[Operator knowledge] --> BOOT[Bootstrapper]
    BOOT --> SKEL[L1 service skeleton]
    RC[Recon curator] --> FIFO[Per-recon-run FIFO]
    FIFO --> SUP[Analysis supervisor]
    L0[(Neo4j L0)] --> SUP
    SUP --> ASS[Assigner]
    ASS --> AUD[Auditor wrapper]
    AUD --> CUR[L1 Curator]
    CUR --> TYP[Mechanism typist]
    TYP --> AUD2[Auditor wrapper]
    AUD2 --> CUR
    CUR --> DM[Data modeller]
    DM --> AUD3[Auditor wrapper]
    AUD3 --> CUR
    CUR --> L1[(Neo4j L1)]
    L1 --> CURE[Curation / anatomy / re-home / sweep]
    CURE --> CUR
```

For each analysis chunk, `analyse_chunked` schedules the roles in chunk-major order: `assigner → mechanism_typist → data_modeller`. Every proposer returns an `L1DeltaBatch`; the wrapper converts exceptions into degraded envelopes; the curator writes and emits a `StepReceipt`. The graph itself is the accumulator—there is deliberately no in-memory proposal accumulator.

## Inputs and transformations

- **Bootstrap:** `analysis/bootstrap.py` turns operator-supplied application knowledge into an initial L1 service model. It is separate from observation-driven analysis.
- **Chunking/feed:** `chunking.py`, `l0_stream.py`, `feed.py`, and `streaming.py` carry curated L0 changes from recon without coupling run completion.
- **Assignment:** `assigner.py` maps L0 assets to business-function services using evidence and may withhold weak assignments.
- **Mechanism typing:** `mechanism_typist.py` derives technical `L1System` nodes and typed `Service→System` edges from assigned surfaces.
- **Data modelling:** `data_modeller.py` derives semantic data items, surface anchors, flows, and inter-item relationships.
- **Curation/anatomy/sweep:** `curation.py`, `anatomy.py`, and `sweep.py` repair stale ownership, obtain targeted evidence, classify presentation/authorization anatomy, and converge the model.

## Supervisor contract

| Module | Responsibility | Consumes | Produces | Dependencies |
|---|---|---|---|---|
| `analysis.lifecycle` | Independent run lifecycle and terminal status | project/recon run IDs | `analysis_runs` row, managed consumer | RuntimeManager, PG |
| `analysis.feed` | Per-run FIFO and end marker | `L0Chunk` | ordered chunks and feed stats | in-memory queue |
| `analysis.supervisor` | Build/run the role schedule | chunks, role bodies | envelopes and receipts | LangGraph, checkpointer |
| `analysis.assigner` | L0-to-Service membership judgment | L0 inventory and chunk | services/`AGGREGATES` deltas | skill, LLM, graph reads |
| `analysis.mechanism_typist` | Type technical mechanisms | services and anchored L0 | systems/system edges | skill, LLM |
| `analysis.data_modeller` | Model data plane | services, aggregations, L0 evidence | data items, surfaces, flows, relationships | skill, LLM |
| `analysis.l1_curator` | Sole writer and invariant enforcement | `L1DeltaBatch`, provenance | idempotent L1 graph mutations | Neo4j |
| `analysis.l1_read` / `inventory` | Read projections for roles/hunting | project-scoped L1/L0 | inventories/index cards | Neo4j |
| `analysis.anatomy` | Resolve presentation/authorization structure | signals and targeted probes | classifications, observations, edges | skills, recon interface B |
| `analysis.sweep` | End-of-phase reconciliation | stale/unowned assets | repair proposals | graph reads, LLM |

## Relationship to attack surface and hunting

L1 is not a copy of L0. `AGGREGATES` and `SURFACES_AT` preserve explicit anchors back to observed nodes, while every judgment carries confidence/status/evidence/provenance. Hunting reads `L1TestableUnit` projections and connected L0 surface context; it does not mutate the graph.

## Persistence and lifecycle

Analysis status and stats live in PostgreSQL `analysis_runs`. L1 lives in Neo4j. LLM sessions use the pooled PostgreSQL checkpointer. The analysis FIFO is in-memory: terminal drains retire it; a graceful stop preserves it for same-process resume; a restart cannot reconstruct it and startup reconciliation marks orphaned rows interrupted.

## Traceability

`src/polymerhus/analysis/CONTEXT.md`, `supervisor.py`, `lifecycle.py`, `feed.py`, `assigner.py`, `mechanism_typist.py`, `data_modeller.py`, `l1_types.py`, `l1_curator.py`, `anatomy.py`, `sweep.py`, `tests/analysis/`.
