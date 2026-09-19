# Hunting

Hunting converts a derived attack-surface model into fault hypotheses, executable test specifications, and evidence-backed outcomes. It reads L1 and its L0 anchors but preserves hunting state in separate stores so experimental reasoning cannot silently rewrite the attack-surface model.

## Hunting lifecycle

```mermaid
flowchart LR
    L1[(L1 testable units)] --> FS[FaultSource predicates + match]
    FKB[Static fault-kb.yaml] --> FS
    FS --> O[Orchestrator]
    O -->|hypothesise → ratify → note| HC[HuntConfig in produced/]
    HC --> M[Inbox surfer + mover]
    M --> H[Hunter session]
    H -->|ground → hypothesise → evaluate → specify| TS[TestImplementationSpec in produced/]
    LR[LightRAG methodology] --> H
    TS --> M
    M --> P[Test-executor pod]
    P -->|runner / exec / triager loop| PX[PodExport + experiment logs]
    PX --> H
    HC -. rename .-> HCC[consumed/]
    TS -. rename .-> TSC[consumed/]
```

## Stages

1. **Selection:** `fault_source.py` reads fault definitions and the read-only unit projection. Deterministic predicates prune inapplicable `(unit, fault)` pairs; candidate materialisation is wired into the production path when callers do not supply overrides.
2. **Orchestration:** `hunt_orchestrator.py` and `orchestrator_graph.py` process faults and matched units through `hypothesise → ratify → note`, producing one or more `HuntConfig` records and durable research notes.
3. **Delivery:** `surfer.py` scans produced config/spec families. `mover.py` admits sessions through the runtime gate and renames records to `consumed/` only after admission. Refused work remains retryable.
4. **Hunter:** `hunter_graph.py`/`hunting_agent.py` ground the config, query graph/store/knowledge tools, refine hypotheses, and write a `TestImplementationSpec`.
5. **Pod:** `pod/graph.py` and `pod/pod.py` validate the specification, mint variants, execute probe chains, preserve raw observations, and let a triager decide whether to continue or terminate.
6. **Outcome:** `PodExport` has a binary verdict plus a six-value terminal reason, validation record, variants, raw observations, and interpretations. It is persisted by the pod and delivered live to its parent when the session remains available.

## Inputs, tools, and outputs

| Component | Consumes | Produces | Important dependencies |
|---|---|---|---|
| FaultSource | L1 unit IDs, graph properties, fault KB | candidate pairs and selection summary | `fault_kb.py`, `predicate.py`, `unit_projection.py` |
| Orchestrator | candidate pairs, graph view, prior notes/configs | ratified/dropped `HuntConfig`, notes | orchestrator actor, HuntStore |
| Surfer/mover | produced configs/specs, runtime registry | admitted sessions, consumed markers, retry set | RuntimeManager, dispatch gate |
| Hunter | `HuntConfig`, surface context, previous evidence | `TestImplementationSpec`, hunter notes | graph view, HuntStore, LightRAG, exec |
| Pod | test spec, tools, KB methodology | variants, observations, interpretations, `PodExport` | Kali exec/history, LightRAG, PodMemoryStore |

## Artifact persistence

`HuntStore`, `HunterMemoryStore`, and `PodMemoryStore` use a fixed per-project filesystem seam (`src/polymerhus/attack/hunting/hunt_store.py`, `hunter_memory.py`, `pod/pod_memory.py`). Configs and specs use produced/consumed families; moving rather than copying is the durable delivery marker. Pod memory keeps variant YAML, per-order experiment logs, notes, summaries, and exports. PostgreSQL stores the coarse `hunting_runs` lifecycle, not the artifact bodies.

## Error and termination model

The module enforces one live hunting run per project because its produced/consumed directories are single-owner. A run terminates only after the orchestrator settles, dispatchable produced work is drained, hunters leave their graph phase, and pods settle. Refused dispatches retry; collaborator failures are logged and normally produce a failed/degraded terminal state rather than escaping through the API. Pod terminal reasons are `symptom-confirmed`, `space-exhausted`, `technical-infeasibility`, `specific-defence-prevention`, `no-symptom-evidence`, or `budget-timeout`.

## Current boundary and discrepancy

Production wiring for orchestrator→hunter→pod exists in `runtime.py`, `surfer.py`, and `mover.py` (issues #169–#175 are closed). Older text in `attack/hunting/CONTEXT.md`, `docs/design/eval-harness-design.md`, and the orchestrator-only e2e harness still says downstream dispatch is absent. Those statements describe an earlier increment and are superseded by the runtime implementation. Exploitation after discovery remains unimplemented.

## Traceability

`src/polymerhus/attack/hunting/runtime.py`, `surfer.py`, `mover.py`, `fault_source.py`, `hunt_orchestrator.py`, `orchestrator_graph.py`, `hunter_graph.py`, `hunting_agent.py`, `pod/`, `data/fault-kb.yaml`, `tests/attack/`, `tests/e2e/`.
