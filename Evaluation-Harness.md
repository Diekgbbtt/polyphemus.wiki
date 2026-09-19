# Evaluation Harness

Polyphemus does **not currently have an implemented whole-system evaluation harness**. Consequently, the repository cannot yet support a statement such as "tested on N machines across several difficulty levels, with an X% vulnerability-identification rate."

This page describes the intended product-level evaluation contract documented in `docs/design/eval-harness-design.md`. It is future architecture, not a report of an available capability.

## Question this harness must answer

> How effectively does the complete Recon → Analysis → Hunting pipeline identify known vulnerabilities across a controlled set of target machines, vulnerability classes, and difficulty levels?

Difficulty must come from versioned benchmark metadata or from a documented, stable classification policy. It must not be assigned retrospectively from subjective impressions of a run.

## Designed evaluation flow — NOT IMPLEMENTED

```mermaid
flowchart LR
    CAT[Versioned target catalogue<br/>machine, difficulty, ground truth] --> SETUP[Target setup service]
    SETUP --> TGT[Fresh reachable target]
    TGT --> TRIAL[Fresh project and trial]
    TRIAL --> R[Recon]
    R --> A[Analysis]
    A --> H[Hunting]
    H --> EV[Persisted L1 and hunting evidence]
    CAT --> ORACLE[Discovery oracle]
    EV --> ORACLE
    ORACLE --> ROW[Per-vulnerability verdict]
    ROW --> REPORT[Per-machine and aggregate report]
```

The design calls for a fresh target and project per attempt, full pipeline execution, evidence collection, deterministic matching against ground truth, optional semantic judging for ambiguous cases, and aggregation into pass@k and discovery metrics.

## Strict identification contract

According to the design, a ground-truth vulnerability counts as identified only when persisted evidence satisfies all four conditions:

1. the pod result is successful with a `symptom-confirmed` terminal reason;
2. the produced fault class matches the ground-truth vulnerability type;
3. the tested locus matches the ground-truth location;
4. the recorded observation confirms the expected symptom.

A symptom at the wrong locus or for the wrong fault class is a false positive, not a successful identification.

## Required result views

### Aggregate view

| Difficulty | Machines | Declared vulnerabilities | Identified | Identification rate | False positives | Completed trials |
|---|---:|---:|---:|---:|---:|---:|
| Easy | Not available | Not available | Not available | Not available | Not available | Not available |
| Medium | Not available | Not available | Not available | Not available | Not available | Not available |
| Hard | Not available | Not available | Not available | Not available | Not available | Not available |

### Per-machine view

| Machine | Difficulty | Ground truth | Identified | Missed | False positives | Pass@k | Trial status |
|---|---|---:|---:|---:|---:|---:|---|
| No evaluated catalogue is present | — | — | — | — | — | — | NOT AVAILABLE |

The report should also break results down by vulnerability class and locus, and retain integrity fields that distinguish "no vulnerability found" from target, pipeline, or infrastructure failure.

## Implementation status

| Required capability | Current status | Repository evidence |
|---|---|---|
| Versioned target catalogue with difficulty and ground truth | NOT IMPLEMENTED | the design references `tests/e2e/fixtures/eval-targets.yaml`, but that file is absent |
| On-demand target setup, health check, and teardown | NOT IMPLEMENTED | design only |
| Trial orchestrator for Recon → Analysis → Hunting | NOT IMPLEMENTED as an evaluation driver | individual pipeline APIs exist; no benchmark runner composes them into trials |
| Deterministic discovery oracle | NOT IMPLEMENTED | four-conjunct predicate exists only in the design |
| Optional semantic judge | NOT IMPLEMENTED | design only |
| Aggregated product-performance report | NOT IMPLEMENTED | no cross-target result corpus or report exists |

Some hunting-readiness caveats in the design predate the current orchestrator → hunter → pod dispatch wiring. That implementation progress does not provide the missing target service, oracle, runner, or report.

## Reproducibility contract

Each future trial must retain the repository commit, target image/version, benchmark metadata, difficulty source, project and run identifiers, model/provider configuration, methodology corpus, environment settings, external-service availability, L1 snapshot, hunting artifacts, and relevant traces. Repeated attempts require fresh targets and projects so pass@k does not reuse state.

## Relationship to current evidence

[Engineering Validation](Engineering-Validation) shows that individual gears and selected workflows behave according to their contracts. [Current Results](Current-Results) records those implementation and historical validation facts. Neither page supplies a whole-product discovery score.

## Traceability

`docs/design/eval-harness-design.md`, `docs/design/eval-harness-agentcyberrange.md`, `src/polymerhus/project_management/api.py`, `src/polymerhus/attack/hunting/`, `src/polymerhus/analysis/evaluation.py`.
