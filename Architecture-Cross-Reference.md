# Architecture Cross-Reference

This matrix is the quickest way to locate a responsibility, its contracts, and its state. “Called by” describes the production path, not every test seam.

| Component | Module / package | Consumes | Produces | Persistent state | Called by | Calls |
|---|---|---|---|---|---|---|
| API assembly | `src/polymerhus/app/main.py` | environment, HTTP | app, health, lifecycle | none directly | uvicorn/entrypoint | routers, runtime, store clients |
| Project control | `project_management/api.py`, `repository.py` | project/settings/run requests | status and graph JSON | PostgreSQL | frontend/operator | module lifecycles, graph read |
| Module runtime | `app/runtime.py` | coroutines/lifecycle verbs | registered sessions, gates | in-memory registries | API/startup | executor, module hooks |
| LLM substrate | `app/llm/` | role config, messages, skills, tools | typed turns/checkpoints | PostgreSQL checkpoint tables | recon/analysis/hunting agents | provider/LiteLLM, Langfuse |
| Recon planner | `recon/control/jobs.py`, `pipeline.py` | target, job subset, graph assets | ordered phases/jobs/chunks | PG run/job rows | recon lifecycle/API | job agent, analysis feed |
| Recon pod | `recon/domain/pod.py` | command, selected assets, auth | parsed/triaged deltas, export | none directly | job agent | Kali/Steel, parser, curator |
| L0 curator | `recon/domain/curator.py` | `AssetDelta`, `Observation` | L0 graph mutations | Neo4j L0 | recon pod | Neo4j client |
| HTTP history | Kali MCP + `kali_http_history.py`, `http_history_contract.py` | captured requests/responses, query refs | identifier-addressable artifacts | Kali volume | recon/hunting tools | mitmproxy/MCP |
| Analysis feed | `analysis/feed.py`, `lifecycle.py` | curated L0 chunks/end marker | independently drained run | in-memory FIFO + PG status | recon/API | supervisor |
| Analysis supervisor | `analysis/supervisor.py` | chunks, role schedule | proposal envelopes/receipts | checkpoints | analysis feed | assigner, typist, modeller, curator |
| Assigner | `analysis/assigner.py` | L0 inventory/chunk | Services, `AGGREGATES` | via L1 curator | supervisor | skill, LLM, graph read |
| Mechanism typist | `analysis/mechanism_typist.py` | services/aggregates | Systems, system edges | via L1 curator | supervisor | skill, LLM |
| Data modeller | `analysis/data_modeller.py` | services, L0 surfaces | DataItems, surface/flow/relations | via L1 curator | supervisor | skill, LLM |
| L1 curator | `analysis/l1_curator.py` | typed L1 deltas + provenance | validated MERGEs | Neo4j L1 | supervisor/anatomy/sweep | Neo4j client |
| Attack Surface | L0/L1 Neo4j schemas/readers | recon facts + analysis judgments | project graph/projections | Neo4j | UI, analysis, hunting | none |
| Fault source | `attack/hunting/fault_source.py` | L1 units, predicates, fault KB | applicable candidate pairs | none | hunting runtime | graph view, fault KB |
| Hunt orchestrator | `hunt_orchestrator.py`, `orchestrator_graph.py` | candidates, graph/memory | `HuntConfig`, notes | HuntStore filesystem | hunting runtime | LLM actor, tools |
| Hunting mover | `surfer.py`, `mover.py` | produced configs/specs, registry | admitted sessions, consumed moves, retries | filesystem markers + runtime registry | hunting runtime loop | RuntimeManager |
| Hunter | `hunter_graph.py`, `hunting_agent.py` | `HuntConfig`, graph, KB, history | `TestImplementationSpec`, notes | HunterMemoryStore | surfer | tools, LightRAG, pod inbox |
| Executor pod | `attack/hunting/pod/` | test spec, exec/KB tools | variants, evidence, `PodExport` | PodMemoryStore | surfer | Kali exec/history, LightRAG |
| Hunting Artifact | concrete schemas across hunting package | L1 context, methodology, observations | config/spec/log/export lineage | hunting filesystem | each hunting stage | next stage/human review; future evaluation harness |
| Skills | `skills/`, `recon/domain/skills.py` | Markdown + fallback | cached prompt body | repository/process cache | role prompt builders | filesystem only |
| Ingestion | `src/polymerhus/ingestion/` | file/URL | normalized source, upload/audit status | PG + filesystem + LightRAG | ingestion API/n8n | downloader, LightRAG |
| LightRAG | `lightrag/`, service container | methodology docs and structured query | retrieval context, validated bundles | graph/vector/KV + optional PG bundle | hunter/pod/API | LightRAG HTTP, query LLM |
| Frontend | `frontend/src/` | projects/graph/runs REST | browser views | browser-only | user | agent API |
| Observability | `app/observability/`, tracing helpers | run/turn/tool metadata | traces/generations | external Langfuse | all agent modules | Langfuse |
| Engineering validation | `analysis/evaluation.py`, `lightrag/evaluation.py`, `tests/` | component scenarios, selected artifacts, expected values | metrics/assertions/JSON | benchmark files and CI output | developer/CI | modules/live services |
| Product evaluation harness | design only: `docs/design/eval-harness-design.md` | target catalogue, ground truth, full-pipeline evidence | per-vulnerability verdicts, discovery metrics, pass@k | not available | future benchmark operator | **NOT IMPLEMENTED** |

## End-to-end data flow

```mermaid
flowchart LR
    I[Operator intent] --> CP[Control plane]
    CP --> R[Recon tools]
    R --> O[Observations]
    O --> L0[(L0 attack surface)]
    L0 --> A[Analysis proposals]
    A --> L1[(L1 services, systems, data)]
    L1 --> F[Fault selection]
    F --> C[HuntConfig]
    C --> S[TestImplementationSpec]
    K[LightRAG methodology] --> S
    S --> X[Executed variants]
    X --> E[Raw + interpreted evidence / PodExport]
    E --> V[Human evidence review]
    E -. future input .-> EH[Product evaluation harness<br/>NOT IMPLEMENTED]
    CP --> P[(Run state + checkpoints)]
```

## Repository naming note

Some older documents reference `agent/...`; the current package root is `src/polymerhus/...`. The top-level LightRAG adapter is still `lightrag/...`, while ingestion belongs to `src/polymerhus/ingestion/...`.
