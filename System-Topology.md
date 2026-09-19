# System Topology

## Deployment topology

```mermaid
flowchart TB
    subgraph Client
      FE[React frontend]
      CLI[REST client / operator]
    end
    subgraph AgentContainer[agent container]
      API[FastAPI API thread]
      RT[RuntimeManager worker loop]
      MOD[Recon / Analysis / Hunting modules]
      LLM[LLM roles + sessions]
    end
    subgraph CoreDocker[core Docker network]
      PG[(PostgreSQL + pgvector)]
      N4[(Neo4j)]
      KALI[Kali MCP + mitmproxy]
      LR[LightRAG service]
    end
    subgraph OptionalIngestion[optional ingestion profile]
      ING[Ingestion API]
      N8N[n8n]
    end
    subgraph External
      PROVIDER[LLM provider]
      STEEL[Steel browser/CDP]
      LANGFUSE[Langfuse]
    end

    FE --> API
    CLI --> API
    API --> RT --> MOD
    MOD --> PG
    MOD --> N4
    MOD --> KALI
    LLM --> PROVIDER
    MOD --> LR
    ING --> PG
    ING --> LR
    N8N --> ING
    MOD -. browser .-> STEEL
    MOD -. telemetry .-> LANGFUSE
```

`docker-compose.yml` is the authoritative core topology. `docker-compose.ingestion.yml` adds ingestion and n8n. `src/polymerhus/app/gateway_entrypoint.py` can start a co-located LiteLLM proxy on port 4000 before the agent API on port 8080.

## Logical topology

```mermaid
flowchart LR
    UI[User / frontend] --> PM[Project Management API]
    PM --> RCTRL[Recon control]
    RCTRL --> RPOD[Recon pods]
    RPOD --> TOOLS[Kali tools / Steel]
    TOOLS --> PARSE[Parsers + triager]
    PARSE --> CUR[L0 Curator]
    CUR --> L0[(L0 graph)]
    CUR --> FEED[Analysis feed]
    FEED --> AN[Analysis supervisor]
    L0 --> AN
    AN --> L1CUR[L1 Curator]
    L1CUR --> L1[(L1 graph)]
    PM --> HRT[Hunting runtime]
    L1 --> HRT
    HRT --> HS[Produced/consumed stores]
    HS --> HAG[Hunter]
    HAG --> POD[Executor pod]
    LR[LightRAG] --> HAG
    POD --> ART[Experiment evidence]
    PM --> PG[(Run state / checkpoints)]
```

## Repository map by architectural role

| Path | Architectural role |
|---|---|
| `src/polymerhus/app/` | API assembly, runtime, clients, LLM/session substrate, observability |
| `src/polymerhus/project_management/` | project/settings/run use cases and REST boundary |
| `src/polymerhus/recon/` | reconnaissance control, domain, parsers, and browser crawl |
| `src/polymerhus/analysis/` | streaming L0→L1 analysis and graph curation |
| `src/polymerhus/attack/hunting/` | fault selection, orchestration, hunter/pod execution, memories |
| `src/polymerhus/attack/exploit/` | empty/deferred exploitation boundary; no current subsystem |
| `src/polymerhus/ingestion/` | file/URL knowledge ingestion and audit |
| `lightrag/` | query/retrieval/generation/evaluation adapters plus committed store/benchmarks |
| `skills/` | runtime Markdown prompt skills |
| `db/` | PostgreSQL and Neo4j bootstrap schemas |
| `frontend/` | read-only React/Vite UI |
| `kali/` | tool/MCP and HTTP-capture container build/runtime assets |
| `gateway/` | LiteLLM gateway configuration and dependency image inputs |
| `tests/` | unit, integration, e2e, LightRAG, and hunting fixtures/harnesses |
| `docs/` | design records, plans, testing and operations documentation |

## Component contracts

| Component | Repository module | Responsibility | Consumes | Produces | Calls / stores |
|---|---|---|---|---|---|
| API/control plane | `src/polymerhus/app/main.py`, `project_management/api.py` | Validate operator intent and expose lifecycle/read surfaces | HTTP requests, settings | HTTP responses, scheduled work | RuntimeManager, PostgreSQL, graph reader |
| Runtime manager | `src/polymerhus/app/runtime.py` | One worker loop, module registries, gates, cancellation, hold/resume | Coroutines and lifecycle commands | Registered run/session outcomes | Shared executor, module hooks |
| LLM substrate | `src/polymerhus/app/llm/` | Role config, structured-output negotiation, sessions, compaction, checkpoints | Prompts, skills, messages | Typed model output and traces | Provider/LiteLLM, PostgreSQL checkpoints |
| Recon control | `src/polymerhus/recon/control/` | Build phase plan, select inputs, launch jobs/pods | Target/settings and prior L0 assets | Pod exports, analysis chunks, run status | Kali MCP, Steel, PG, L0 curator |
| Recon domain | `src/polymerhus/recon/domain/` | Parse, gate, triage, normalize, curate | Tool output and HTTP artifacts | `AssetDelta`, `Observation`, `PodExport` | Neo4j L0 |
| Analysis | `src/polymerhus/analysis/` | Interpret L0 into L1 judgments | Analysis chunks, L0 graph, operator KB | L1 deltas, receipts, run stats | L1 curator, Neo4j, checkpoints |
| Hunting | `src/polymerhus/attack/hunting/` | Select faults, plan tests, run experiments | L1 projection, fault KB, methodology | Configs, specs, logs, pod exports | Filesystem stores, Kali, LightRAG, PG lifecycle |
| LightRAG adapter | `lightrag/` | Retrieve and validate reusable methodology | Structured `KnowledgeQuery`/`QuerySpecV1` | `MethodologyBundle`/validated answer | LightRAG HTTP API, provider, PG bundles |
| Ingestion | `src/polymerhus/ingestion/` | Normalize, deduplicate, upload and audit knowledge sources | Files/URLs | Source/job records and indexed documents | PostgreSQL, LightRAG, filesystem |
| Frontend | `frontend/src/` | Read-only projects, graph, and running runs | REST JSON | Browser visualization | Agent API only |
| Engineering validation | `src/polymerhus/analysis/evaluation.py`, `lightrag/evaluation.py`, `tests/` | Compare component variants and assert contracts/live gates | Fixtures, scenarios, selected artifacts | Metrics, assertions, benchmark JSON | Unit/integration/e2e environments |
| Product evaluation harness | design only: `docs/design/eval-harness-design.md` | Measure end-to-end vulnerability discovery across controlled targets | Target catalogue, ground truth, complete pipeline evidence | Per-vulnerability verdicts and aggregate performance report | **NOT IMPLEMENTED** |

## Boundary details

- Frontend calls only `GET /projects`, `GET /projects/{id}/graph`, and `GET /runs?status=running` through `frontend/src/api/client.ts`; it does not access databases directly.
- All module work is scheduled onto the runtime worker loop; the API thread marshals work rather than running long agent loops itself.
- Recon’s `Curator` is the sole L0 writer; `L1Curator` is the sole L1 writer. LLM roles propose typed deltas but do not write Cypher directly.
- LightRAG stores methodology. Target-specific truth remains in Neo4j and hunting evidence stores.

## API surface

The agent API exposes project creation/listing, settings, graph and running-run reads; bootstrap; recon/analysis/hunting launch, stop, and status; singular hunting orchestrator/hunter/pod launch; per-hunting-session pause/resume/stop; module pause/resume/drain; ingestion submission/status under `/v1/ingestions`; and the structured LightRAG query under `/lightrag/query`. The route decorators in `src/polymerhus/project_management/api.py`, `src/polymerhus/ingestion/routes.py`, and `lightrag/api.py` are the authoritative HTTP catalogue. The frontend consumes only the read subset described above.

## Storage ownership

| Store | Owned data | Main consumers |
|---|---|---|
| PostgreSQL application DB | Active: `projects`, `settings`, recon/analysis/hunting run rows, `methodology_bundles`, `ingestion_sources`, `ingestion_jobs`, checkpoints. Schema-only in current production path: `ingest_runs`, pgvector `doc_chunks` | API, runtime lifecycles, ingestion, LLM sessions; schema/tests for the latter two |
| PostgreSQL `polymerhus_gateway` DB | LiteLLM-managed provider/model/key schema | co-located gateway only |
| Neo4j | project-scoped L0 and L1 graph | Recon curator, Analysis, graph API, Hunting read views |
| LightRAG volume | GraphML plus vector/KV/document-status files | LightRAG service and ingestion audit |
| Hunting data tree | orchestration configs/notes, hunter specs/notes, pod variants/logs/exports | orchestrator, surfer/mover, hunter, pod, human review; future evaluation harness |
| Kali HTTP-history volume | captured request/response artifacts | recon context and hunting replay/evidence |

## Configuration and ports

Core configuration is environment-driven in `src/polymerhus/app/config.py`, `src/polymerhus/app/llm/roles.py`, `src/polymerhus/app/llm/providers.py`, and `src/polymerhus/recon/config.py`. Default service ports are agent 8080, LightRAG 9621, Kali MCP 8000, PostgreSQL 5432, Neo4j HTTP 7474/Bolt 7687; optional ingestion uses 8081 and n8n 5678. Secrets are passed through environment variables and are not architectural outputs.

## Traceability

`docker-compose.yml`, `docker-compose.ingestion.yml`, `Dockerfile`, `src/polymerhus/app/gateway_entrypoint.py`, `src/polymerhus/app/main.py`, `frontend/src/api/client.ts`, `docs/design/system-topology.md`.
