# System Overview

## Purpose and scope

Polyphemus discovers web-application attack surface and tests evidence-grounded vulnerability hypotheses. It currently implements vulnerability discovery and evidence-backed verification: the test-executor pod may issue active probes and confirm symptoms. The `src/polymerhus/attack/exploit/` package is a designed-but-not-built architectural placeholder; capability-to-impact chaining and post-exploitation are not implemented.

The architecture preserves four different kinds of knowledge:

| Kind | Owner | Representation |
|---|---|---|
| Observed target facts | Recon | L0 graph nodes, relationships, and `Observation` evidence |
| Derived target model | Analysis | L1 `Service`, `System`, `DataItem`, and typed relationships |
| Testing intent | Hunting | `HuntConfig` and `TestImplementationSpec` |
| Experimental evidence | Hunting pod | variants, raw/KB observations, interpretations, `PodExport` |

## Main execution flow

```mermaid
flowchart TD
    P[Create project + settings] --> B[Bootstrap L1 from operator knowledge]
    P --> RR[Start recon run]
    RR --> DAG[Dependency-ordered recon phases]
    DAG --> KP[Kali MCP tools and optional Steel crawl]
    KP --> RC[Parser, triager, curator]
    RC --> L0[(Neo4j L0 + observations)]
    RC --> Q[Per-run in-memory analysis feed]
    Q --> AS[Analysis supervisor]
    L0 --> AS
    AS --> L1C[L1 sole-writer curator]
    L1C --> L1[(Neo4j L1)]
    L1 --> FS[FaultSource selection]
    FS --> HO[Hunt orchestrator]
    HO --> HC[HuntConfig]
    HC --> HA[Hunting agent]
    HA --> TS[TestImplementationSpec]
    TS --> POD[Test-executor pod]
    KB[Fault KB + LightRAG methodology] --> HO
    KB --> HA
    KB --> POD
    POD --> PE[PodExport + experiment trail]
    PE --> EV[Human evidence review]
```

Analysis is decoupled from recon: recon pushes curated chunks and an end marker, while an independently registered analysis run drains the FIFO. Hunting is launched separately and reads the resulting L1 projection. See `src/polymerhus/analysis/feed.py`, `src/polymerhus/analysis/lifecycle.py`, and `src/polymerhus/attack/hunting/runtime.py`.

## Major subsystems

- **Control plane:** FastAPI routes, project use cases, the module runtime, lifecycle gates, LLM sessions/checkpoints, and health checks (`src/polymerhus/app/`, `src/polymerhus/project_management/`).
- **Recon:** phased tool orchestration, pods, parsers, browser crawl, evidence normalization, and L0 curation (`src/polymerhus/recon/`).
- **Analysis:** bootstrap, chunk scheduling, proposers, curation, anatomy, sweeps, and L1 reads/writes (`src/polymerhus/analysis/`).
- **Hunting:** fault selection, orchestration, hunter sessions, pod execution, durable handoffs, and memory (`src/polymerhus/attack/hunting/`).
- **Knowledge:** document ingestion, LightRAG retrieval/generation, ontology validation, and methodology bundles (`src/polymerhus/ingestion/`, `lightrag/`).
- **Presentation:** a read-only React project, graph, and running-runs viewer (`frontend/src/`).

## External systems and services

The default Compose topology contains PostgreSQL/pgvector, Neo4j, Kali MCP plus mitmproxy history, the agent API, and LightRAG. Optional ingestion Compose adds the ingestion API and n8n. External capabilities are LLM providers, Steel cloud browser/CDP, and Langfuse. Their absence is handled differently: required stores fail health/startup checks; Steel and Langfuse are optional/fail-open at their call sites; LLM roles require a valid configured provider.

## Persistent state

- **Neo4j:** L0 observations and L1 interpretations in one physical database, separated by label namespaces.
- **PostgreSQL:** projects/settings, recon/analysis/hunting lifecycle, ingestion source/job registry, methodology bundles, and checkpoint tables. The schema also contains `ingest_runs` and pgvector `doc_chunks`; current production code does not write those tables (only schema/smoke/round-trip tests reference them). LiteLLM uses a separate `polymerhus_gateway` database on the same server.
- **Filesystem/volumes:** LightRAG graph/vector/KV files, normalized ingestion outputs, Kali HTTP history, and per-project hunting produced/consumed records and experiment logs.
- **Langfuse:** optional external telemetry; it is not authoritative state.

## Main outputs

The primary machine-readable outputs are the L0/L1 graph, run/job status rows, hunting artifacts and experiment evidence, and methodology bundles. The frontend exposes graph and run views. Existing validation code turns selected component outputs into comparison metrics and test assertions; no implemented harness currently aggregates complete pipeline runs into a cross-target vulnerability-discovery score.

## Traceability

`src/polymerhus/app/main.py`, `src/polymerhus/project_management/api.py`, `src/polymerhus/recon/control/pipeline.py`, `src/polymerhus/analysis/supervisor.py`, `src/polymerhus/analysis/lifecycle.py`, `src/polymerhus/attack/hunting/runtime.py`, `docker-compose.yml`, `docker-compose.ingestion.yml`, `db/postgres/init.sql`.
