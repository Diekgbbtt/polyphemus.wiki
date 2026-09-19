# Current Evidence and Results

This page reports engineering-validation and historical component evidence. It is **not** a whole-system performance report. “Verified” here means the implementation/evidence exists in the `dev` snapshot inspected on 2026-09-18; it does not imply that every live test was rerun for this documentation change.

## Product-evaluation status

| Question | Current answer |
|---|---|
| How many benchmark target machines have been evaluated? | NOT AVAILABLE |
| Which difficulty levels were covered? | NOT AVAILABLE |
| What is the vulnerability-identification rate? | NOT AVAILABLE |
| What are pass@1/pass@3 and false-positive rates? | NOT AVAILABLE |

Those answers require the not-yet-implemented [Evaluation Harness](Evaluation-Harness). The evidence below establishes implementation and component behaviour, not overall vulnerability-discovery performance.

## VERIFIED from current repository evidence

| Area | Evidence | Status |
|---|---|---|
| Recon phase topology, parsers, curator, and L0 schema | production `PHASES`, parser catalogue, curator, schema, extensive tests | Implemented |
| Decoupled streaming Analysis and three-role schedule | `feed.py`, `lifecycle.py`, `supervisor.py::analyse_chunked` | Implemented |
| L1 Service/System/DataItem model and sole writer | `l1_types.py`, `l1_curator.py`, `db/neo4j/l1_schema.py` | Implemented |
| Hunting orchestrator→hunter→pod delivery | `runtime.py`, `surfer.py`, `mover.py`, produced/consumed stores | Implemented; supersedes older docs |
| Concrete hunting artifact schemas | `HuntConfig`, `TestImplementationSpec`, pod records/export | Implemented |
| LightRAG ingestion/query/evaluation code | `src/polymerhus/ingestion/`, `lightrag/`, tests | Implemented |
| Frontend boundary | projects, graph, and running-runs clients/views | Implemented read-only viewer |
| Test catalogue | 324 `test_*.py` files; collection discovered 3,936 test cases before one dependency error; 37 static `skip`/`skipif` decorator sites, 69 runtime `pytest.skip(...)` call sites, one static `xfail` | Present, not all executed now; sites are not equivalent to final skipped-test counts |

## PARTIALLY VERIFIED / historical recorded results

These results are committed evidence, but are environment-, model-, target-, or date-specific:

| Evidence | Recorded result | Qualification |
|---|---|---|
| `STATE.md`, 2026-09-07 | 2,960 unit-tier tests passed; six Docker-down stack failures plus one LightRAG flaky noted | Historical run, not reproduced during this documentation task |
| `STATE.md`, 2026-07-17 L1 live retest | 17 DataItems, 26 `SURFACES_AT`, 34 data flows, 17 data relationships; 8/8 assertions; zero duplicate services | One preserved target/run, not a general quality metric |
| `STATE.md`, 2026-07-17 exhaustive run | 58/182 assigned endpoints classified as noise (31%; broader classifier ≈38%) | Negative quality finding; model/run specific |
| `docs/design/lightrag/preprocessing_pipeline.md` | 119 processed documents; final graph 2,873 entities / 2,379 relations | Committed store/gate snapshot; rebuild required after corpus changes |
| Same LightRAG record | ontology query benchmark 9/9 complete, zero errors, 2,893,542 raw context bytes | Retrieval-volume/completeness evidence, not answer correctness alone |
| `lightrag/data/lightrag/benchmarks/wstg_writeup_generation_benchmark_live.json` | 8/8 expected executions, zero recorded errors across WSTG and WSTG+writeup | Live benchmark snapshot generated 2026-08-04 |
| Hunting state-machine e2e test (`test_hunting_orchestrator_full_machine_eval.py`) | asserts traversal over 22 L1 testable units on a named live source project | Conditional workflow check; despite its filename, it is not a benchmark across vulnerable machines or difficulty tiers |

## NOT YET VERIFIED

- The complete vulnerability-discovery pipeline has no implemented WebExploitBench runner/oracle or published cross-target result; its design is described on [Evaluation Harness](Evaluation-Harness) and in `docs/design/eval-harness-design.md`.
- No current rerun of the full pytest suite was established for this documentation snapshot. `pytest --collect-only -q` on 2026-09-18 discovered 3,936 cases, then exited with one collection error because `litellm` was not installed for `tests/test_gateway_reasoning_passthrough.py`; no new green count is claimed.
- Steel/CDP coverage remains credential- and service-dependent; no fresh live Steel crawl was run here.
- External LLM, Langfuse, LightRAG, Neo4j, PostgreSQL, and Kali live gates were not all exercised together for this documentation change.
- Exploitation/post-exploitation is not implemented.
- The conceptual `HuntingArtifact` is not a single versioned schema; consumers must bind to the concrete artifact family.

## Current risks and open work

Current GitHub issue evidence was read on 2026-09-18. Relevant open items include #185 (lazy-loaded SPA chunk discovery), #189/#236 (procedural skill authoring/runtime rendering), #190 (hunting workflow refactor), #196 (HTTP history umbrella), #220–#224 and #237–#238 (shared auth context and anti-bot/rate-limit behaviour), #235 (truthful observability delivery outcomes), and #239 (wire-plane/client-identity fidelity). Issue state is mutable; the codebase remains the authority for implemented behaviour.

## Interpretation rule

Do not aggregate these rows into a single “success percentage.” Contract correctness, graph quality, retrieval completeness, vulnerability discovery, and live infrastructure availability measure different things. Until the product evaluation harness exists, no machine-count, difficulty-stratified discovery rate, or overall Polyphemus performance score is available.

## Traceability

`STATE.md`, `tests/`, `docs/design/lightrag/preprocessing_pipeline.md`, `lightrag/data/lightrag/benchmarks/wstg_writeup_generation_benchmark_live.json`, `docs/design/eval-harness-design.md`, GitHub issues #185, #189, #190, #196, #220–#224, #235–#239.
