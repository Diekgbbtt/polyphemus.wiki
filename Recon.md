# Recon

Recon turns a target seed into normalized, evidence-bearing L0 attack-surface facts. It is deterministic by default: the phase plan, input selection, parsers, scope gate, and writes are code. LLM reasoning is used for bounded configuration/triage, and Steel crawling is the explicit browser-agentic exception.

## Pipeline

```mermaid
flowchart LR
    T[Target + project settings] --> PLAN[Phase DAG / job subset validation]
    PLAN --> SEL[Graph-based input selection and batching]
    SEL --> JA[Job agent]
    JA --> POD[Recon pod]
    POD --> EXEC[Kali MCP tool or Steel crawler]
    EXEC --> RAW[Exec result + HTTP artifact refs]
    RAW --> PARSER[Tool-specific parser]
    PARSER --> GATE[Scope/noise gate]
    GATE --> TRIAGE[Triager + writing-observations skill]
    TRIAGE --> CUR[Curator sole writer]
    CUR --> L0[(Neo4j L0)]
    CUR --> EXP[PodExport]
    CUR --> CH[L0Chunk to analysis feed]
```

## Discovery and enumeration

The production `PHASES` in `src/polymerhus/recon/control/jobs.py` are:

1. `subfinder`, `whois`
2. `dnsx`, `puredns`, `subdomain_takeover`
3. `naabu`
4. `httpx`
5. host-only `httpx_services`
6. `katana`, `ffuf`, `steel_crawl`
7. `jsluice`
8. `httpx_reprofile`
9. `kiterunner`
10. `arjun`
11. `graphql-cop`

`amass` and `paramspider` retain job/parser definitions but are deliberately absent from production phases: the former is incompatible with the installed Amass CLI contract and the latter was withdrawn to reduce crawl load. `gau` is removed from scheduling because its archive harvest created excessive noise. These distinctions matter when reading the job registry.

## Component transformations

| Component | Input | Transformation | Output | Consumer |
|---|---|---|---|---|
| `control.jobs` | Requested subset | Validate dependency availability and construct phases | Ordered phase plan | pipeline |
| `control.pipeline` | Project, seed, settings | Execute barriers, persist job/run lifecycle, emit chunks | Job results, terminal marker | Analysis lifecycle, API |
| `control.batching` / `scope` | L0 assets | Derive consumption sets, deduplicate, pack pods | Pod inputs | job agent |
| `control.job_agent` | `JobSpec`, pod inputs | Optional configuration and fan-out | Pod calls/exports | pipeline |
| `domain.pod` | Command, auth, selected assets | Execute, parse, gate, triage | typed deltas/observations | curator |
| `domain.parsers` | Tool stdout/files | Tool-specific normalization | `AssetDelta` candidates | pod |
| `domain.noise_filter` | Candidate assets | Reject static/noisy/out-of-scope items | accepted deltas | curator |
| `domain.curator` | `AssetDelta`, `Observation` | Identity-preserving MERGE, timestamps, evidence anchors | L0 nodes/edges | Analysis, graph API |
| `crawl.*` | Base URLs/auth | Playwright over Steel CDP | browser-derived endpoints/evidence | parser/pod |

## Evidence, normalization, and storage

`AssetDelta` expresses a node or relationship candidate; `Observation` carries source job/tool and raw evidence metadata. `Curator` validates labels and anchor types, filters noise/scope, computes stable observation IDs, and MERGEs project-scoped assets with `first_seen`/`last_seen`. The evidence edge is `HAS_OBSERVATION`. HTTP request/response bodies remain in Kali’s durable history store and are linked by identifier rather than copied into every artifact (`domain/types.py`, `attack/hunting/http_history_contract.py`).

## Backward requests from analysis

Analysis/anatomy may request targeted recon through typed `AnalyserReconRequest` records carrying `correlation_id`, `requester_id`, and `origin`. This makes missing evidence an explicit round trip instead of allowing analysis to manufacture facts. The correlation columns live in `recon_jobs`.

## Failure semantics

Tool/parse/triage failures are recorded per job/pod and usually degrade locally. The curator treats individual deltas fail-open so one malformed item does not discard a whole pod. Phase barriers and job status still make absence distinguishable from a scheduled job’s failure. External Steel tests are skipped when credentials/connectivity are absent.

## Traceability

`src/polymerhus/recon/control/jobs.py`, `control/pipeline.py`, `control/job_agent.py`, `control/batching.py`, `domain/pod.py`, `domain/types.py`, `domain/curator.py`, `domain/noise_filter.py`, `domain/parsers/`, `crawl/`, `db/neo4j/schema.py`, `tests/recon/`.
