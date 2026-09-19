# LightRAG / Knowledge Layer

LightRAG supplies reusable web-security testing methodology. It deliberately does not replace L0/L1 and is not a target-fact or vulnerability oracle. Hunting combines retrieved methodology with target-specific graph evidence before deciding what to test.

## Ingestion and retrieval flow

```mermaid
flowchart LR
    SRC[Approved file or URL] --> API[Ingestion API]
    API --> ID[Source identity + hash + dedup]
    ID --> PREP[Download/parse/normalize Markdown + JSON]
    PREP --> UP[LightRAG upload and poll]
    UP --> AUD[Post-ingestion storage audit]
    AUD --> REG[(PostgreSQL source/job registry)]
    UP --> STORE[(LightRAG graph/vector/KV files)]
    HQ[Hunter/pod KnowledgeQuery] --> RET[LightRAG retrieve]
    STORE --> RET
    RET --> GEN[Answer generation]
    GEN --> VAL[Ontology/schema validation or deterministic fallback]
    VAL --> MB[MethodologyBundle / answer bundle]
    MB --> H[Hunting reasoning + recorded KB observation]
```

## What is indexed

The committed corpus and preprocessing pipeline focus on OWASP WSTG-derived methodology and approved design/write-up sources. The ontology in `lightrag/ontology.py` recognises `PreconditionEnvironment`, `TechnologyStack`, `DefensiveControl`, `VulnerabilityClass`, `AttackGoal`, `AttackerCapability`, `AttackTechnique`, `PayloadPattern`, `Artifact`, and `ObservableSignal`.

Ingestion is implemented by `src/polymerhus/ingestion/service.py` plus `source_identity.py`, `url_downloader.py`, `docprep_adapter.py`, `lightrag_adapter.py`, `audit.py`, `contracts.py`, and `routes.py`. It records source/job state and normalized paths in PostgreSQL while LightRAG owns graph/vector/KV storage under its volume.

## Two query contracts

The repository currently exposes two related but distinct paths:

1. **Query pipeline/API:** `lightrag/api.py` exposes `/lightrag/query`; `lightrag/pipeline.py` performs retrieval, answer generation, strict validation, and deterministic fallback around `QuerySpecV1`/`QueryPipelineResultV1`.
2. **Hunting tool:** `lightrag/tool.py::LightRagQueryTool` is mounted in hunter/pod toolboxes. It streams a query to the LightRAG `/query/data` endpoint, generates/validates an answer, and records observability. It can degrade to a coded/fallback response.

The generic service path `lightrag/service.py::retrieve_methodology` accepts `KnowledgeQuery`, uses `RoutedMethodologyRetriever`, and can persist a `MethodologyBundle` in PostgreSQL. Routing is base-corpus first with a conditional write-up overlay.

## Inputs and outputs

| Layer | Input | Output | Storage |
|---|---|---|---|
| Ingestion | file path or URL | normalized documents, LightRAG document ID, audit | filesystem + PostgreSQL + LightRAG |
| Retrieval | fault symptoms/context, constraints, top-k options | entities, relations, chunks/references | read from LightRAG |
| Generation/validation | retrieved context + structured query | validated answer/methodology bundle or fallback | optional PostgreSQL bundle |
| Hunting integration | target unit/fault context | techniques, symptoms, references recorded as `KbObservation` | pod experiment log |

## Relation to L1 and hunting artifacts

L1 contributes target-specific unit identity, technologies, defences, data, and L0 surface context. LightRAG contributes reusable methodology. The hunter uses both to author a `TestImplementationSpec`; the pod records the actual KB response next to the variant it influenced. No automatic LightRAG ingestion of target L0/L1 is implemented.

## Failure boundaries

Retrieval/generation/schema failures are observable and return a deterministic/fail-open result where configured. They must not be interpreted as evidence that a target lacks a vulnerability. Source activation is gated on ingestion completion and storage audit; failed or duplicate sources remain explicit in the registry.

## Traceability

`lightrag/{api,pipeline,tool,service,types,ontology,retriever}.py`, `src/polymerhus/ingestion/`, `docker-compose.yml`, `docker-compose.ingestion.yml`, `db/postgres/init.sql`, `docs/design/lightrag/preprocessing_pipeline.md`.
