# Evaluation System

Polyphemus does not have one monolithic evaluator. It has four evidence tiers: unit contracts, integration tests against stores/services, end-to-end walkthroughs, and domain-specific evaluation harnesses for Analysis and LightRAG. A full vulnerability-discovery benchmark against WebExploitBench is designed but not implemented.

## Evaluation architecture

```mermaid
flowchart LR
    SC[Scenario / fixture / matrix cell] --> EX[Module or full-stack execution]
    EX --> AR[Graph, run rows, traces, artifacts]
    GT[Expected schema / facts / golden terms] --> EV[Deterministic evaluator or pytest assertions]
    AR --> EV
    EV --> MET[Metrics / pass-fail / benchmark JSON]
    MET --> REG[Regression review]
    LIVE[External service gates] -. skip when unavailable .-> EX
```

## Implemented evaluation surfaces

| Surface | Implementation | What it evaluates | Result form |
|---|---|---|---|
| Unit/contract suite | `tests/` (324 `test_*.py` files) | schemas, pure decisions, lifecycle, parsers, curators, agents/tools | pytest assertions |
| Analysis matrix | `analysis/evaluation.py`, `eval_cli.py`, `tools/eval_bootstrapper.sh` | bootstrapper/assigner configuration variants | result rows, aggregate metrics, comparisons |
| L1 live assertions | `tests/analysis/`, `tests/integration/`, selected `tests/e2e/` | identity, provenance, graph writes, streaming, convergence | deterministic assertions over Neo4j/PG |
| LightRAG schema metrics | `lightrag/evaluation.py` | expected ontology names/types, citation discipline, grounding, forbidden claims, gaps | `EvaluationResultV1` and composite |
| LightRAG retrieval/generation | benchmark scripts and committed JSON under `lightrag/data/lightrag/benchmarks/` | WSTG retrieval coverage and answer generation | JSON executions/summary |
| Hunting state-machine eval | `tests/e2e/test_hunting_orchestrator_full_machine_eval.py` and helpers | real L1 selection, phase traversal, config lifecycle, notes, traces | live-stack assertions |

## Analysis metrics

`analysis/evaluation.py` defines scenario/configuration matrices and compares expected versus produced model content. Its metrics include precision/recall-style assignment coverage and configuration aggregates; exact fields should be read from the module’s result models. Runs are reproducible when fixtures, model/provider configuration, and graph seed are held constant, but live LLM outputs remain stochastic.

## LightRAG metrics and gates

The evaluator checks schema validity, expected entity-type/name coverage, forbidden-claim violations, fabricated references, citation discipline, grounded-explanation rate, expected no-hypothesis behaviour, knowledge-gap count, and a weighted composite. Preprocessing additionally documents staged graph and query gates. Live benchmark JSON records the exact query and retrieval parameters.

## Test tiers and external gates

Many tests are hermetic. Live tests explicitly use `skipif` for PostgreSQL, Neo4j, running Compose services, Steel credentials, SwissAI/provider access, or gateway availability. One methodology HTTP contract is intentionally `xfail`. A skip means “not executed in this environment,” never “passed.”

## Designed, not implemented

`docs/design/eval-harness-design.md` is explicitly marked **design contract, not implementation**. It proposes:

- WebExploitBench target setup through a web API;
- fresh project/target per trial;
- recon→analysis→hunting execution;
- a strict four-conjunct discovery oracle: successful/symptom-confirmed verdict, fault-class match, locus match, and matching symptom evidence;
- optional semantic judging and pass@k reporting.

No production target setup service, complete deterministic discovery oracle, or judge agent exists in this branch. Older sections in that design also predate the now-wired hunting dispatch.

The design document also cites `tests/e2e/fixtures/eval-targets.yaml`, but that file is absent from the inspected `dev` tree. Existing e2e fixtures cover pod specifications and mock knowledge, not the proposed target catalogue. Treat the cited target fixture as **UNVERIFIED / not present**.

## Reproducibility and limitations

Reproducibility requires recording commit, Compose images, environment/model role settings, project/settings fixture, target instance, seed corpus, and external-service availability. Filesystem hunting artifacts and Langfuse traces must be retained alongside database snapshots. The suite’s breadth is strong at contract level, but live tiers are conditional and historical benchmark results are not evidence of today’s environment unless rerun.

## Traceability

`pyproject.toml`, `tests/`, `src/polymerhus/analysis/evaluation.py`, `lightrag/evaluation.py`, `lightrag/benchmark_*.py`, `lightrag/data/lightrag/benchmarks/`, `docs/design/eval-harness-design.md`, `docs/design/testing-strategy.md`.
