# Engineering Validation

This page documents how Polyphemus verifies that its individual components and integration seams behave as designed. It answers **"do the system's gears work?"**, not **"how well does Polyphemus discover vulnerabilities across a representative set of target machines?"**

The implemented validation surfaces comprise unit contracts, integration tests against stores and services, end-to-end workflow checks, and component-specific quality measurements for Analysis and LightRAG. The separate [Evaluation Harness](Evaluation-Harness) required to measure whole-system vulnerability-discovery performance is designed but not implemented.

## Validation architecture

```mermaid
flowchart LR
    SC[Scenario / fixture / matrix cell] --> EX[Module or selected-workflow execution]
    EX --> AR[Graph, run rows, traces, artifacts]
    GT[Expected schema / facts / golden terms] --> EV[Deterministic evaluator or pytest assertions]
    AR --> EV
    EV --> MET[Metrics / pass-fail / benchmark JSON]
    MET --> REG[Regression review]
    LIVE[External service gates] -. skip when unavailable .-> EX
```

## Implemented validation surfaces

| Surface | Implementation | What it evaluates | Result form |
|---|---|---|---|
| Unit/contract suite | `tests/` (324 `test_*.py` files) | schemas, pure decisions, lifecycle, parsers, curators, agents/tools | pytest assertions |
| Analysis matrix | `analysis/evaluation.py`, `eval_cli.py`, `tools/eval_bootstrapper.sh` | bootstrapper/assigner configuration variants | result rows, aggregate metrics, comparisons |
| L1 live assertions | `tests/analysis/`, `tests/integration/`, selected `tests/e2e/` | identity, provenance, graph writes, streaming, convergence | deterministic assertions over Neo4j/PG |
| LightRAG schema metrics | `lightrag/evaluation.py` | expected ontology names/types, citation discipline, grounding, forbidden claims, gaps | `EvaluationResultV1` and composite |
| LightRAG retrieval/generation | benchmark scripts and committed JSON under `lightrag/data/lightrag/benchmarks/` | WSTG retrieval coverage and answer generation | JSON executions/summary |
| Hunting state-machine workflow check | `tests/e2e/test_hunting_orchestrator_full_machine_eval.py` and helpers | real L1 selection, phase traversal, config lifecycle, notes, traces | live-stack assertions |

## Analysis metrics

`analysis/evaluation.py` defines scenario/configuration matrices and compares expected versus produced model content. Its metrics include precision/recall-style assignment coverage and configuration aggregates; exact fields should be read from the module’s result models. Runs are reproducible when fixtures, model/provider configuration, and graph seed are held constant, but live LLM outputs remain stochastic.

## LightRAG metrics and gates

The evaluator checks schema validity, expected entity-type/name coverage, forbidden-claim violations, fabricated references, citation discipline, grounded-explanation rate, expected no-hypothesis behaviour, knowledge-gap count, and a weighted composite. Preprocessing additionally documents staged graph and query gates. Live benchmark JSON records the exact query and retrieval parameters.

## Test tiers and external gates

Many tests are hermetic. Live tests explicitly use `skipif` for PostgreSQL, Neo4j, running Compose services, Steel credentials, SwissAI/provider access, or gateway availability. One methodology HTTP contract is intentionally `xfail`. A skip means “not executed in this environment,” never “passed.”

Despite its filename, `test_hunting_orchestrator_full_machine_eval.py` validates the Hunting state-machine workflow over a named live L1 project. It is not an evaluation over multiple vulnerable target machines or difficulty tiers.

## Reproducibility and limitations

Reproducibility requires recording commit, Compose images, environment/model role settings, project/settings fixture, seed corpus, and external-service availability. Live tiers are conditional, and historical validation results are not evidence of today's environment unless rerun.

These checks must not be aggregated into a product-performance claim. Passing contracts, producing a valid graph, or completing a LightRAG benchmark does not establish a vulnerability-discovery rate over target machines or difficulty levels.

## Boundary with product evaluation

| Question | Answered here? | Where it belongs |
|---|---|---|
| Does a parser, state transition, persistence adapter, or API contract behave correctly? | Yes | Engineering Validation |
| Do selected services interoperate in a live environment? | Yes, when their external gates are available | Engineering Validation |
| How many target machines were evaluated? | No | [Evaluation Harness](Evaluation-Harness) |
| What percentage of known vulnerabilities was identified? | No | [Evaluation Harness](Evaluation-Harness) |
| How does performance vary by target difficulty or vulnerability class? | No | [Evaluation Harness](Evaluation-Harness) |

## Traceability

`pyproject.toml`, `tests/`, `src/polymerhus/analysis/evaluation.py`, `lightrag/evaluation.py`, `lightrag/benchmark_*.py`, `lightrag/data/lightrag/benchmarks/`, `docs/design/testing-strategy.md`.
