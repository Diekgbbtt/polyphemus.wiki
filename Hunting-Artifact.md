# Abstraction Layer — Hunting Artifact

## Architectural abstraction

The Hunting Artifact is an architectural abstraction composed of a **lineage of typed artifacts**:

`HuntConfig` → `TestImplementationSpec` → `VariantSpec` + experiment log → `PodExport`.

## Why the abstraction exists

L0/L1 answer “what is known or inferred about the target.” Hunting needs a different vocabulary: “what fault is plausible here, what experiment would discriminate it, what happened, and why is that outcome credible?” Keeping those records outside Neo4j prevents tentative hypotheses and active-test outcomes from being confused with the stable attack-surface model.

```mermaid
flowchart LR
    AS[L1 unit + anchored L0 evidence] --> HC[HuntConfig]
    HC --> TS[TestImplementationSpec]
    M[LightRAG methodology] --> TS
    TS --> VS[VariantSpec lineage]
    VS --> RO[RawObservation + HTTP artifact refs]
    M --> KO[KbObservation]
    RO --> IN[Interpretation]
    KO --> IN
    IN --> PX[PodExport]
    PX --> DOWN[Hunter feedback and human review]
    PX -. future input .-> EH[Product evaluation harness<br/>NOT IMPLEMENTED]
```

## Schema family

| Artifact | Key fields | Produced by | Consumed by |
|---|---|---|---|
| `HuntConfig` | `hunt_id`, `unit_id`, `fault_class`, lifecycle `status`, vulnerability class, sub-fault IDs, prompt template, L0 surface context, defences, preconditions, prior insights | Hunt orchestrator | Hunter session |
| `TestImplementationSpec` | target URL/unit ID, verification symptoms, testing pattern, assumptions, payload-vector space, rationale, interpretation guidance, parent/provenance | Hunter | Executor pod |
| `VariantSpec` | ref, parent ref, declined attribute, derived spec | Pod variant stage | Pod runner/triager; future evaluation harness |
| `RawObservation` | probe/variant refs, request, HTTP status/headers/body or stdout/stderr/return code, duration, HTTP artifact refs | Exec tool | Triager; future evaluation harness |
| `KbObservation` | query, fault/technology context, symptoms, techniques, source | LightRAG tool recording | Pod reasoning; future evaluation harness |
| `Interpretation` | variant, classification, note | Pod triager | Pod termination and parent feedback |
| `PodExport` | binary verdict, terminal reason, iterations, clean flag, init validation, variants, raw observations, interpretations, error | Pod terminal node | Hunter/human review; future evaluation harness |

`SpecItem` in `hunter_state.py` adds cross-store references: `fault_key`, `spec_ref`, and `experiment_ref`. The experiment log’s executed ledger is also the deduplication record for probe attempts.

## Provenance and evidence

Provenance is carried at every handoff: configs identify unit/fault and contain anchored surface context; specs carry target identity and parent lineage; variants name parents and declined attributes; raw observations reference both variants and captured HTTP artifacts; exports embed the terminal evidence set. Large HTTP bodies remain in Kali history and are resolved by ID.

## Persistence and lifecycle

```mermaid
stateDiagram-v2
    [*] --> HypothesisedConfig
    HypothesisedConfig --> RatifiedConfig
    HypothesisedConfig --> DroppedConfig
    RatifiedConfig --> ConfigProduced
    ConfigProduced --> ConfigConsumed: hunter admitted
    ConfigConsumed --> SpecProduced: hunter specifies
    SpecProduced --> SpecConsumed: pod admitted
    SpecConsumed --> Experimenting
    Experimenting --> Exported: terminal reason
    Exported --> [*]
```

Produced/consumed directories are at-least-once inboxes with an at-most-once session identity. Admission precedes the move; crash recovery checks live session IDs before re-dispatch. Variant logs and pod exports are idempotently addressed by project/spec/order or run identity. PostgreSQL only tracks the overall hunting run status.

## Difference from attack-surface data

| Attack surface L0/L1 | Hunting artifact family |
|---|---|
| Shared target model | Per-project experimental working memory |
| Observations and analyst judgments | Hypotheses, tests, variants, outcomes |
| Neo4j, idempotent graph identities | YAML/filesystem produced/consumed protocol |
| Curators are sole writers | Orchestrator, hunter, and pod own distinct stores |
| Read broadly by analysis/UI/hunting | Consumed by the next hunting stage and human review; designed as input to the future evaluation harness |

## Traceability

`src/polymerhus/attack/hunting/hunt_orchestrator.py::HuntConfig`, `hunter_state.py::SpecItem`, `pod/types.py`, `hunt_store.py`, `hunter_memory.py`, `pod/pod_memory.py`, `surfer.py`, `mover.py`.
