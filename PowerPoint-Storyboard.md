# Polyphemus — PowerPoint Storyboard

Audience: technical stakeholders who need architectural understanding, not code-level implementation detail. Target: 16 slides, approximately 25–35 minutes. Visual language: observed facts in blue, derived knowledge in purple, hunting artifacts in orange, persistent stores as cylinders, external services with dashed borders. Every slide should carry a small footer with the referenced repository paths and Wiki page.

## Slide 1 — Polyphemus

- **Objective / key message:** introduce Polyphemus as an autonomous, evidence-oriented web vulnerability-discovery system.
- **Visual layout:** full-width title; one thin four-stage ribbon below.
- **Components:** Observe → Model → Hunt → Verify.
- **Arrows/data flow:** left-to-right only.
- **Short text:** “From attack-surface observations to evidence-backed vulnerability hypotheses.”
- **Repository modules:** `src/polymerhus/recon`, `analysis`, `attack/hunting`.
- **Wiki:** [Home](Home), [System Overview](System-Overview).

## Slide 2 — Problem / Goal

- **Objective / key message:** broad collection is not the same as reliable vulnerability discovery; Polyphemus preserves epistemic boundaries.
- **Visual layout:** four adjacent cards with a boundary line between each.
- **Components:** Observed facts; analyst interpretation; adversarial hypothesis; experiment evidence.
- **Arrows/data flow:** Target → L0 → L1 → Hunting artifacts → verdict evidence.
- **Short text:** “Do not let a plausible interpretation masquerade as an observation—or a hypothesis masquerade as a finding.”
- **Repository modules:** `recon/domain/curator.py`, `analysis/l1_curator.py`, `attack/hunting/pod/types.py`.
- **Wiki:** [System Overview](System-Overview), [Hunting Artifact](Hunting-Artifact).

## Slide 3 — System Overview

- **Objective / key message:** make the whole system understandable in 30 seconds.
- **Visual layout:** one horizontal backbone; supporting planes above/below.
- **Components:** Operator/API; Recon; L0; Analysis; L1; Hunting; artifacts; human review. Supporting: LightRAG, PostgreSQL/checkpoints, Langfuse.
- **Arrows/data flow:** Operator → Recon → L0 → Analysis → L1 → Hunting → evidence → review; LightRAG feeds hunting. Do not depict a product evaluation stage as implemented.
- **Short text:** “Target truth stays in L0/L1. Methodology comes from LightRAG. Experimental truth stays in hunting evidence.”
- **Repository modules:** `app/main.py`, `recon/`, `analysis/`, `attack/hunting/`, `lightrag/`.
- **Wiki:** [System Overview](System-Overview).

## Slide 4 — System Topology

- **Objective / key message:** show what runs where and the contract of each major component.
- **Visual layout:** deployment swimlanes: Client, Agent container, Core Docker network, Optional ingestion, External.
- **Components:** React; FastAPI/runtime; Recon/Analysis/Hunting; PostgreSQL; Neo4j; Kali MCP/mitmproxy; LightRAG; ingestion/n8n; LLM provider; Steel; Langfuse.
- **Arrows/data flow:** REST, scheduling, Bolt/SQL, MCP, LightRAG HTTP, CDP, telemetry; label protocols.
- **Short text:** each component card uses “Consumes → component (`module/path`) → Produces”.
- **Repository modules:** `docker-compose.yml`, `docker-compose.ingestion.yml`, `frontend/src/api/client.ts`, `app/gateway_entrypoint.py`.
- **Wiki:** [System Topology](System-Topology), [Architecture Cross-Reference](Architecture-Cross-Reference).

## Slide 5 — Agent Zoom

- **Objective / key message:** the “agent” is a runtime hosting specialised reasoning roles, not one monolith.
- **Visual layout:** central RuntimeManager with three module spokes; LLM substrate as an inner ring.
- **Components:** API thread, worker loop, module registries/gates, one-shot/session actors, skills, typed tools, checkpoints/compaction, provider negotiation.
- **Arrows/data flow:** API schedules → gate admits → actor loads state/skill → tools/provider → checkpoint/result.
- **Short text:** “One control plane; many bounded agents; explicit state and lifecycle.”
- **Repository modules:** `app/runtime.py`, `app/llm/`, `app/observability/`.
- **Wiki:** [Agent Architecture](Agent-Architecture).

## Slide 6 — Recon Zoom

- **Objective / key message:** recon is a dependency-ordered evidence pipeline with a sole writer.
- **Visual layout:** pipeline with a small side branch for Steel browser crawl.
- **Components:** phase DAG; graph selection/batching; job agent; pod; Kali tools/Steel; parser; scope/noise gate; triager; curator; L0/analysis chunk.
- **Arrows/data flow:** target/settings → tool output + HTTP refs → typed deltas → observations → Neo4j L0 + feed.
- **Short text:** “Deterministic control and parsing; bounded LLM triage; browser-agentic exception.”
- **Repository modules:** `recon/control/jobs.py`, `pipeline.py`, `domain/pod.py`, `domain/curator.py`, `crawl/`.
- **Wiki:** [Recon](Recon).

## Slide 7 — Analysis Zoom

- **Objective / key message:** analysis is the controlled L0→L1 interpretation hinge.
- **Visual layout:** three sequential proposer cards above a shared auditor/curator rail.
- **Components:** feed; supervisor; assigner; mechanism typist; data modeller; L1 curator; anatomy/curation/sweep.
- **Arrows/data flow:** chunk → assigner → commit → typist re-read → commit → modeller re-read → commit; repair loop at end.
- **Short text:** “Models propose typed deltas; deterministic code owns graph mutation.”
- **Repository modules:** `analysis/feed.py`, `supervisor.py`, proposer modules, `l1_curator.py`.
- **Wiki:** [Analysis](Analysis), [Attack Surface L1](Attack-Surface-Data-Model-L1).

## Slide 8 — Hunting Zoom

- **Objective / key message:** hunting is a durable pipeline from applicable fault to executed experiment.
- **Visual layout:** lifecycle loop with produced/consumed inboxes between stages.
- **Components:** FaultSource; orchestrator; HuntConfig; surfer/mover; hunter; TestImplementationSpec; pod; PodExport.
- **Arrows/data flow:** L1+fault KB → candidates → config → hunter → spec → pod → evidence/feedback; retry arrow for refused admission.
- **Short text:** “At-least-once handoff; session-identity deduplication; evidence-preserving termination.”
- **Repository modules:** `attack/hunting/{runtime,fault_source,hunt_orchestrator,surfer,mover,hunting_agent}.py`, `pod/`.
- **Wiki:** [Hunting](Hunting).

## Slide 9 — Skills Architecture

- **Objective / key message:** skills supply procedural instructions; Python tools supply capabilities and contracts.
- **Visual layout:** toolbox visual: Markdown skill cards on the left, typed tool cards on the right, role in the centre.
- **Components:** `skill_for`; cache/fallback; recon skill; seven analysis skills; four hunting skills; tools.
- **Arrows/data flow:** `SKILL.md` → loader → system prompt; tool schema → executable capability; both → agent output.
- **Short text:** “Skills teach. Tools act. Schemas enforce.”
- **Repository modules:** `skills/`, `recon/domain/skills.py`, role prompt builders.
- **Wiki:** [Skills](Skills).

## Slide 10 — Data Model: Attack Surface L1

- **Objective / key message:** visually answer “What does Polyphemus know about a target?”
- **Visual layout:** two graph bands: L0 observed nodes below; L1 semantic nodes above.
- **Components:** L0 Domain/BaseURL/Endpoint/Parameter/Header/Technology/Observation; L1 Service/System/DataItem; AGGREGATES, SURFACES_AT, PRODUCES/CONSUMES, system/data edges.
- **Arrows/data flow:** observations anchor L0; judgment envelopes bridge to L1.
- **Short text:** “L0 = observed surface. L1 = evidence-backed service/system/data model.”
- **Repository modules:** `db/neo4j/{schema,l1_schema}.py`, `analysis/l1_types.py`, `l1_curator.py`.
- **Wiki:** [Attack Surface Data Model — L1](Attack-Surface-Data-Model-L1).

## Slide 11 — Data Abstraction: Hunting Artifact

- **Objective / key message:** show how target knowledge becomes an auditable experiment lineage.
- **Visual layout:** progressive stack with concrete schema names; add a callout “No singular `HuntingArtifact` class”.
- **Components:** L1 unit/L0 evidence; HuntConfig; TestImplementationSpec; VariantSpec; Raw/Kb Observation; Interpretation; PodExport.
- **Arrows/data flow:** each artifact references its parent/evidence; HTTP payloads link by artifact ID.
- **Short text:** “A family of typed handoffs, not one opaque blob.”
- **Repository modules:** `hunt_orchestrator.py`, `hunter_state.py`, `pod/types.py`, memory stores.
- **Wiki:** [Hunting Artifact](Hunting-Artifact).

## Slide 12 — LightRAG / Knowledge Layer

- **Objective / key message:** methodology is ingested, retrieved, validated, and combined with target evidence without becoming target truth.
- **Visual layout:** two lanes: ingestion on top, query on bottom, meeting at LightRAG storage.
- **Components:** file/URL; normalization/dedup; upload/audit; graph/vector/KV; KnowledgeQuery; retrieval; generation; validation/fallback; KbObservation.
- **Arrows/data flow:** sources → index; hunter/pod query → bundle → spec/probe reasoning.
- **Short text:** “Reusable methodology in; grounded testing guidance out.”
- **Repository modules:** `src/polymerhus/ingestion/`, `lightrag/{tool,pipeline,service,ontology}.py`.
- **Wiki:** [LightRAG / Knowledge Layer](LightRAG-Knowledge-Layer).

## Slide 13 — Engineering Validation vs Product Evaluation

- **Objective / key message:** Polyphemus validates its components, but does not yet measure whole-system vulnerability-discovery performance across target machines.
- **Visual layout:** split screen. Left, green/implemented engineering-validation pyramid. Right, outlined/planned product-evaluation pipeline labelled `NOT IMPLEMENTED`.
- **Components:** left: unit, integration, conditional e2e, Analysis and LightRAG checks. Right: target catalogue + difficulty, fresh trial, Recon → Analysis → Hunting, evidence oracle, aggregate report.
- **Arrows/data flow:** left: fixture → component/workflow → assertion. Right: machine + ground truth → complete execution → oracle → per-machine and aggregate metrics.
- **Short text:** “We know whether the gears work; we do not yet have a defensible cross-machine performance score.”
- **Repository modules:** implemented: `tests/`, `analysis/evaluation.py`, `lightrag/evaluation.py`; design only: `docs/design/eval-harness-design.md`.
- **Wiki:** [Engineering Validation](Engineering-Validation), [Evaluation Harness](Evaluation-Harness).

## Slide 14 — Current Evidence, Not a Product Score

- **Objective / key message:** distinguish engineering evidence and historical component snapshots from unavailable product-performance results.
- **Visual layout:** three columns with icons: VERIFIED, PARTIALLY VERIFIED, NOT YET VERIFIED.
- **Components:** implemented Recon/L1/full hunting wiring; 324 test files / 3,936 cases discovered before one dependency collection error; historical 2,960 unit run; L1 live counts; LightRAG 119/2,873/2,379 and 8/8 benchmark; explicit `NOT AVAILABLE` tiles for machine count, difficulty coverage, discovery rate, false positives, and pass@k.
- **Arrows/data flow:** none; use compact metric tiles with date/source footnotes.
- **Short text:** “Engineering confidence is not product-performance evidence.”
- **Repository modules:** `STATE.md`, `tests/`, committed benchmark JSON, eval design.
- **Wiki:** [Current Results](Current-Results), [Evaluation Harness](Evaluation-Harness).

## Slide 15 — Current Limitations / Open Work

- **Objective / key message:** make architectural risk and validation debt explicit.
- **Visual layout:** risk map with four clusters: discovery coverage, auth/anti-bot, observability, evaluation.
- **Components:** lazy SPA chunks (#185); auth store/context (#220–#224, #237–#238); HTTP fidelity/history (#196/#239); truthful telemetry (#235); skills evolution (#189/#236); missing WebExploitBench harness.
- **Arrows/data flow:** small dependency links from each risk to the affected stage.
- **Short text:** “Code paths exist; coverage, external dependencies, and benchmark closure define the next confidence frontier.”
- **Repository modules:** issue references, `docs/design/eval-harness-design.md`, conditional live tests.
- **Wiki:** [Current Results](Current-Results), [Design Decisions](Design-Decisions).

## Slide 16 — End-to-End View

- **Objective / key message:** reconnect every abstraction into one traceable evidence chain.
- **Visual layout:** reuse Slide 3 backbone, now annotated with each persisted artifact and owner.
- **Components:** implemented lane: Recon → Observation/L0 → Analysis/L1 → HuntConfig → TestImplementationSpec → experiment log/PodExport → human review. Future lane: target catalogue + ground truth → trial runner → oracle → product report, clearly labelled `NOT IMPLEMENTED`. LightRAG, PG, and Langfuse remain supporting planes.
- **Arrows/data flow:** solid arrows for data ownership; dashed arrows for methodology/telemetry; label stores.
- **Short text:** “Every transition has an owner, a typed contract, a persistence boundary, and a downstream consumer.”
- **Repository modules:** cross-reference matrix paths.
- **Wiki:** [Architecture Cross-Reference](Architecture-Cross-Reference), [Design Decisions](Design-Decisions).

## Deck production notes

- Use the Mermaid diagrams in the Wiki as diagram specifications; redraw them as native PowerPoint shapes for legibility and animation.
- Keep module paths in a consistent 10–12 pt footer rather than inside the main narrative.
- Results must retain status labels and evidence dates. Never turn a historical run or a skipped live gate into a current green badge.
- Use one running example only after a real, traceable fixture/artifact set is selected; this storyboard intentionally does not invent one.
