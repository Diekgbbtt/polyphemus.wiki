# Polyphemus PowerPoint pre-production review

Review date: 2026-09-19 (Europe/Rome)

## Scope and source-of-truth decision

This review preserves the 13-slide structure and order in `PowerPoint-Storyboard.md`. It does not modify the storyboard, application code, or create a PowerPoint file.

The review used the requested precedence:

1. the storyboard defines the presentation structure;
2. the Wiki explains intended architecture;
3. the checked-out source determines current implementation;
4. disagreements are recorded rather than silently reconciled.

The complete storyboard and all pages it references were read. The review also read `Engineering-Validation.md`, `WIKI_INDEX.md`, and the empty reserved `Evaluation-Harness.md`, because evaluation topics are required preflight topics even though the storyboard has no evaluation slide.

### Baseline warning

The Wiki and source repository are not on the same baseline:

- Wiki baseline: `dev@416ac6b`, inspected 2026-09-18 (`WIKI_INDEX.md:3`).
- Source repository in this workspace: branch `feat/browser-evidence-spa-debugging`, `HEAD 935be0ffcd8a`, with local changes present.
- `416ac6b` is not an ancestor of the checked-out `HEAD`; the histories have diverged.
- The checked-out branch contains a substantial browser-evidence, JavaScript-analysis, debugger, archive, and hunting-browser-tool implementation that the Wiki/storyboard baseline does not describe.

Accordingly, “current implementation” below means the exact workspace inspected on 2026-09-19, not the Wiki's `dev` snapshot. A production deck needs one frozen code commit before paths, status badges, screenshots, or result captions are finalized.

### Status vocabulary

- **Ready** — the storyboard message and required content are supported by the checked-out source; only normal visual production remains.
- **Minor correction** — slide order and narrative can remain, but one or more labels, arrows, qualifications, or module paths must be corrected.
- **Blocked** — a production claim depends on a baseline choice, absent evidence, or information not present in the workspace.
- **Implemented / Partial / Design-only / Historical evidence** — implementation/evidence maturity, distinct from slide production readiness.

## Cross-cutting findings

### Architecture that is implemented

- The base Compose topology has five services: `agent`, `postgres`, `neo4j`, `kali`, and `lightrag` (`docker-compose.yml:20-213`). The optional overlay adds `ingestion` and `n8n` (`docker-compose.ingestion.yml:12-87`).
- The FastAPI application mounts project-management, browser-evidence/debug, ingestion, and LightRAG routers (`src/polymerhus/app/main.py:10-25`). Startup creates a single `RuntimeManager`, then registers `recon`, `analysis`, and `hunting` (`app/main.py:43-82`).
- The agent container co-locates LiteLLM on loopback port 4000 and the agent API on port 8080; LiteLLM uses the separate `polymerhus_gateway` database (`app/gateway_entrypoint.py:1-22, 55-66, 136-151`; `docker-compose.yml:153-202`).
- L0 and L1 are co-resident in one Neo4j Community database but use disjoint labels and separate writers (`db/neo4j/schema.py:7-34`; `db/neo4j/l1_schema.py:1-52`). Hunting stores hypotheses and experiment state separately in per-project filesystem stores.
- Exploitation/post-exploitation is not implemented; `src/polymerhus/attack/exploit/` is a placeholder boundary.

### Material Wiki/code discrepancies

1. **Baseline divergence:** the Wiki describes `dev@416ac6b`; this workspace is a different branch and commit with local changes.
2. **Browser evidence is missing from the storyboard:** the current branch adds an evidence archive, browser/debug API, workflow execution, JavaScript resource analysis, and hunting-pod browser tools (`recon/browser/`, `recon/evidence/`, `recon/js_analysis/`, `project_management/browser_api.py`, `attack/hunting/pod/browser_tools.py`).
3. **Recon-to-Analysis is conditional:** the queued Analysis feed is created only when `settings.recon.streaming_analysis` is true. `with_analysis=True` alone does not start Analysis when streaming is disabled (`recon/control/pipeline.py:422-448`).
4. **Hunting feedback loop is incomplete:** orchestrator→hunter→pod delivery is implemented, but pod→hunter live delivery is currently a feed/stub; it does not run a verdict-consumption workflow or trigger further dispatch (`attack/hunting/surfer.py:24-34`).
5. **FaultSource is partial:** deterministic predicate filtering and candidate materialization are implemented, but the production default applicability match is pass-through when no matcher is injected (`attack/hunting/fault_source.py:18-27, 282-316, 423-469`).
6. **Skills catalogue overstates runtime use:** 12 repository `SKILL.md` files exist (1 recon, 7 analysis, 4 hunting), but `skills/hunting/lightrag-query/SKILL.md` has no runtime loader reference. Current pod prompts explicitly say they use code-native prompts with no `SKILL.md` mount (`attack/hunting/pod/prompts.py:19-21`). The Steel crawler also has two separately loaded embedded prompt assets, `steel_crawl_skill.md` and `workflow_skill.md`.
7. **LightRAG contracts are conflated:** the generic `KnowledgeQuery → MethodologyBundle` service, the `/lightrag/query` `QuerySpecV1 → QueryPipelineResultV1` API, and the hunting `KbQuerySpec/QuerySpecV1 → AnswerBundleV1` tool are distinct. The hunting path does not consume the generic `KnowledgeQuery` contract.
8. **LightRAG write-up overlay is not deployed by base Compose:** code supports a separate write-up retriever, but neither Compose file declares a `lightrag-writeups` service.
9. **L0 curator validation is narrower than the Wiki implies:** `AssetDelta.type` and observation anchors are allowlisted, but `Edge.node_type` and `Edge.rel` are free strings interpolated by `build_asset_cypher()` (`recon/domain/types.py:6-10`; `recon/domain/curator.py:119-159`). Do not claim that every L0 relationship type is curator-allowlisted.
10. **Evaluation inventory is stale:** the Wiki says 324 test files / 3,936 collected tests. The current `polyphemus/tests/` directory has 357 `test_*.py` files; the repo-root command `.venv/bin/python -m pytest --collect-only -q -p no:cacheprovider` found 4,432 tests on 2026-09-19 before one collection error (`ModuleNotFoundError: litellm` in `tests/test_gateway_reasoning_passthrough.py`). No test execution result follows from collection.

## Slide validation

### Slide 1 — Polyphemus

| Validation field | Review |
|---|---|
| Slide number and title | **1 — Polyphemus** |
| Intended message | Introduce Polyphemus as an evidence-oriented web-vulnerability discovery system with the conceptual progression Observe → Model → Hunt → Verify. |
| Required content | Title; four-stage ribbon; one-sentence promise; explicit separation from post-exploitation and from a monolithic “one agent does everything” interpretation. |
| Corresponding Wiki pages | `Home.md:1-25`; `System-Overview.md:3-14`; `PowerPoint-Storyboard.md:5-13`. |
| Corresponding source files or modules | `src/polymerhus/recon/`; `src/polymerhus/analysis/`; `src/polymerhus/attack/hunting/`; placeholder only at `src/polymerhus/attack/exploit/`. |
| Verified inputs and outputs | Input: operator-created project, target/settings, optional operator knowledge. Outputs across stages: L0 observations, L1 derived model, `HuntConfig`, `TestImplementationSpec`, experiment logs, and `PodExport`. |
| Implementation status | **Minor correction.** Recon, Analysis, and phase-1 Hunting are implemented. Exploitation is not. Stages are operator-launched and Analysis is setting-dependent, so “autonomous” must be qualified as bounded/operator-initiated autonomy. |
| Diagrams or visuals required | Existing four-stage ribbon is appropriate. Use blue for L0 observations, purple for L1 interpretation, orange for hunting artifacts. |
| Unresolved questions | Which frozen source baseline is the deck describing: Wiki `dev@416ac6b` or the checked-out browser-evidence branch? |
| Claims that cannot be verified | Fully autonomous end-to-end operation without operator launches/settings; any capability-to-impact or post-exploitation behavior. |

### Slide 2 — Problem / Goal

| Validation field | Review |
|---|---|
| Slide number and title | **2 — Problem / Goal** |
| Intended message | Explain why observed facts, analyst judgments, adversarial hypotheses, and experimental evidence must remain epistemically distinct. |
| Required content | Four cards; Target → L0 → L1 → hunting artifact family → verdict evidence; boundary lines and ownership labels. |
| Corresponding Wiki pages | `System-Overview.md:7-14`; `Hunting-Artifact.md:3-12`; `PowerPoint-Storyboard.md:15-23`. |
| Corresponding source files or modules | `recon/domain/types.py:23-57`; `recon/domain/curator.py:119-215`; `analysis/l1_types.py:39-190`; `attack/hunting/hunt_orchestrator.py:295-329`; `attack/hunting/pod/types.py:54-187`. |
| Verified inputs and outputs | `AssetDelta`/`Observation` → Neo4j L0; typed L1 deltas plus provenance → Neo4j L1; L1/fault context → `HuntConfig`; hunter output → `TestImplementationSpec`; pod output → binary verdict plus evidence envelope. |
| Implementation status | **Ready.** The separation is directly represented in separate schemas, writers, and stores. |
| Diagrams or visuals required | Four adjacent cards with explicit owner under each: Recon, Analysis, Hunting authoring, Hunting pod. |
| Unresolved questions | None for the conceptual message. |
| Claims that cannot be verified | None if the slide avoids equating a hypothesis with a confirmed finding and avoids product-quality claims. |

### Slide 3 — System Overview

| Validation field | Review |
|---|---|
| Slide number and title | **3 — System Overview** |
| Intended message | Present the end-to-end discovery backbone and the supporting state/methodology/telemetry planes. |
| Required content | Operator/API → Recon → L0 → Analysis → L1 → Hunting → evidence → human review; LightRAG as methodology input; PostgreSQL/checkpoints and Langfuse as supporting planes; no product-evaluation stage shown as implemented. |
| Corresponding Wiki pages | `System-Overview.md:16-68`; `Home.md:5-25`; `PowerPoint-Storyboard.md:25-33`. |
| Corresponding source files or modules | `app/main.py:21-82`; `recon/control/pipeline.py:351-448, 725-820`; `analysis/feed.py:79-432`; `analysis/lifecycle.py:88-160`; `attack/hunting/runtime.py:537-830`; `lightrag/tool.py:56-181`. |
| Verified inputs and outputs | API schedules bounded module runs. Recon writes L0 and may emit FIFO chunks. Analysis writes L1. Hunting reads L1 plus methodology and writes filesystem artifacts/exports. Human review exists as a consumer concept, not a dedicated implemented review application. |
| Implementation status | **Minor correction.** The backbone is correct, but Analysis must be labelled “streamed when enabled / separately launchable.” Hunting is launched separately. Exploit and product evaluation are not implemented. |
| Diagrams or visuals required | Backbone plus three supporting planes. If the current branch is selected, add a small browser-evidence/archive support plane without changing the main flow. |
| Unresolved questions | Whether browser-evidence/debug capabilities belong in the main overview or only in Slides 4, 6, and 8. |
| Claims that cannot be verified | A complete-pipeline vulnerability-discovery score; an implemented product-evaluation stage; automatic Analysis for every Recon launch. |

### Slide 4 — System Topology

| Validation field | Review |
|---|---|
| Slide number and title | **4 — System Topology** |
| Intended message | Show deployment placement, protocols, major contracts, and storage/service boundaries. |
| Required content | Swimlanes for Client, agent container, core Docker network, optional ingestion, and external systems; protocol-labelled arrows; Consumes → Component(path) → Produces cards. |
| Corresponding Wiki pages | `System-Topology.md:3-48, 76-137`; `Architecture-Cross-Reference.md:5-34`; `PowerPoint-Storyboard.md:35-43`. |
| Corresponding source files or modules | `docker-compose.yml:20-213`; `docker-compose.ingestion.yml:12-87`; `app/gateway_entrypoint.py:1-22, 55-66, 136-151`; `frontend/src/api/client.ts:1-21`; `app/main.py:21-25`; `project_management/browser_api.py:269-475`. |
| Verified inputs and outputs | Frontend performs only three GET patterns. FastAPI accepts lifecycle and query requests and schedules runtime work. Services communicate via PostgreSQL/SQL, Neo4j Bolt, Kali MCP/HTTP, LightRAG HTTP, provider HTTP, Steel CDP, and Langfuse telemetry. Browser evidence/debug routes return sanitized projections and bounded session operations. |
| Implementation status | **Minor correction, baseline-dependent.** The original swimlanes remain valid. On the checked-out branch, browser evidence/archive/debug is a material agent-internal/API surface absent from the storyboard. LiteLLM is a co-located process, not a separate Compose card. Optional ingestion is both a separate overlay service and a router mounted in the agent app. |
| Diagrams or visuals required | Deployment swimlanes; five base Compose services; internal agent box split into API 8080, LiteLLM 4000, runtime worker, modules, and browser evidence/archive when using the current branch. |
| Unresolved questions | Freeze the code baseline. Decide whether to depict the new browser evidence archive as a persistent store and the debug API as an operator surface. |
| Claims that cannot be verified | A live two-corpus LightRAG deployment with a `lightrag-writeups` service; current external Steel or Langfuse availability. |

### Slide 5 — Agent Zoom

| Validation field | Review |
|---|---|
| Slide number and title | **5 — Agent Zoom**. “Zoom” is a presentation label; there is no product class/module named `ZoomAgent`. |
| Intended message | Explain that the agent container is a control/runtime host for bounded roles, not one monolithic autonomous agent. |
| Required content | API thread/process; one `RuntimeManager` worker loop; module registries/gates; one-shot/session actors; skills; typed tools; checkpoints/compaction; provider negotiation; lifecycle/result flow. |
| Corresponding Wiki pages | `Agent-Architecture.md:3-60, 62-81`; `PowerPoint-Storyboard.md:45-53`. |
| Corresponding source files or modules | `app/runtime.py:1-33, 121-214, 265-475`; `app/main.py:43-111`; `app/llm/`; `app/observability/langfuse_tracing.py`; `attack/hunting/surfer.py:43-51`. |
| Verified inputs and outputs | Input: scheduled coroutine plus module/run/session identity. Gate admission → actor/session and typed tools → checkpointed state/traces → terminal/degraded result in module lifecycle. |
| Implementation status | **Ready.** One worker loop, shared executor, module gates, per-session hunting control, role/provider configuration, checkpointers, and optional telemetry are implemented. |
| Diagrams or visuals required | Central `RuntimeManager`; module spokes; inner LLM/session/tool ring; explicit in-memory vs PostgreSQL state boundaries. |
| Unresolved questions | None, provided the title is not interpreted as a named “Zoom Agent” subsystem. |
| Claims that cannot be verified | That every role shares one common planning algorithm; source explicitly uses bounded-context-specific state machines. |

### Slide 6 — Recon Zoom

| Validation field | Review |
|---|---|
| Slide number and title | **6 — Recon Zoom** |
| Intended message | Recon is a dependency-ordered evidence pipeline with deterministic orchestration/parsing and a sole L0 write seam, plus bounded agentic exceptions. |
| Required content | Phase DAG; graph selection/batching; job agent; pod; Kali and browser crawl; parser; scope/noise gate; triager; curator; L0 and optional Analysis chunk. |
| Corresponding Wiki pages | `Recon.md:3-66`; `PowerPoint-Storyboard.md:55-63`; `Attack-Surface-Data-Model-L1.md:32-35, 55-77`. |
| Corresponding source files or modules | `recon/control/jobs.py:389-443`; `recon/control/pipeline.py:351-448, 492-820`; `recon/domain/pod.py:1-9, 378-780`; `recon/domain/types.py:23-187`; `recon/domain/curator.py:25-41, 119-334`; current-branch additions under `recon/browser/`, `recon/evidence/`, `recon/js_analysis/`, and `recon/crawl/workflow.py`. |
| Verified inputs and outputs | Target/settings and selected L0 assets → tool/browser execution → `ExecResult` plus safe evidence references → parsed `AssetDelta`/`Observation` → curated L0 plus `PodExport`; when streaming Analysis is enabled, curated records become an `L0Chunk`. Production `PHASES` contains 11 ordered phase groups and excludes `amass`, `paramspider`, and `gau`. |
| Implementation status | **Minor correction.** The core slide is correct. On the current branch, the “small Steel side branch” understates the browser evidence archive, resource inventory, workflow exploration, JS scan/manifests, and debug surface. Analysis output is conditional on `streaming_analysis`. Curator is the only L0 write seam, but edge label/type allowlisting is not complete. |
| Diagrams or visuals required | Keep the main pipeline. If current branch is authoritative, replace the small Steel branch with a bounded Browser/Steel → evidence archive/resource inventory → JS analysis side lane returning safe refs to the pod. |
| Unresolved questions | Whether the current browser-evidence branch is the release target. If not, retain the simpler Wiki diagram. |
| Claims that cannot be verified | Fresh live Steel coverage; that every edge type emitted by L0 parsing is curator-allowlisted; unconditional Recon→Analysis delivery. |

### Slide 7 — Analysis Zoom

| Validation field | Review |
|---|---|
| Slide number and title | **7 — Analysis Zoom** |
| Intended message | Analysis is the controlled L0→L1 interpretation hinge: models propose typed changes and deterministic code owns graph mutation. |
| Required content | Feed; supervisor; assigner; mechanism typist; data modeller; shared auditor/curator rail; commits between roles; repair/anatomy/curation/sweep loop. |
| Corresponding Wiki pages | `Analysis.md:3-60`; `Attack-Surface-Data-Model-L1.md:55-77`; `PowerPoint-Storyboard.md:65-73`. |
| Corresponding source files or modules | `analysis/feed.py:79-432`; `analysis/lifecycle.py:88-160`; `analysis/supervisor.py:486-635`; `analysis/assigner.py`; `analysis/mechanism_typist.py`; `analysis/data_modeller.py`; `analysis/l1_curator.py`. |
| Verified inputs and outputs | `L0Chunk` payload → chunk-major `assigner → mechanism_typist → data_modeller`; each role returns typed deltas; curator returns receipts and writes Neo4j L1. Later roles re-read committed graph state. Exceptions degrade a step rather than inventing facts. |
| Implementation status | **Ready.** The three-role schedule and sole-writer pattern are implemented. The FIFO is process-memory state, unbounded by queue length, and not restart-recoverable; PostgreSQL holds lifecycle state, not queued chunks. |
| Diagrams or visuals required | Three proposer cards above one auditor/curator rail; visible commit/re-read arrows; in-memory FIFO icon; repair loop. |
| Unresolved questions | None for the slide's core message. Speaker notes should say the feed is enabled by settings and lost on restart. |
| Claims that cannot be verified | Durable/restart-replayable Analysis queue; universal success of all collaborators when a run status is complete/degraded. |

### Slide 8 — Hunting Zoom

| Validation field | Review |
|---|---|
| Slide number and title | **8 — Hunting Zoom** |
| Intended message | Hunting is a durable pipeline from an applicable fault/unit candidate to an executed, evidence-preserving experiment. |
| Required content | FaultSource; orchestrator; `HuntConfig`; produced/consumed mover; hunter; `TestImplementationSpec`; pod; persisted export; refusal/retry behavior. |
| Corresponding Wiki pages | `Hunting.md:3-54`; `Hunting-Artifact.md:46-72`; `PowerPoint-Storyboard.md:75-83`. |
| Corresponding source files or modules | `attack/hunting/fault_source.py:205-316, 423-469`; `attack/hunting/runtime.py:537-830`; `attack/hunting/mover.py:1-46, 174-217, 392-535`; `attack/hunting/surfer.py:1-47`; `attack/hunting/hunt_orchestrator.py:295-329`; `attack/hunting/pod/types.py:22-187`; current-branch `attack/hunting/pod/browser_tools.py`. |
| Verified inputs and outputs | L1 unit projection plus fault KB → candidate pairs → ratified `HuntConfig` → admitted hunter session → `TestImplementationSpec` → admitted pod session → variants, logs, binary `PodExport`, and durable evidence. Refused dispatch remains in `produced/`; admitted work is renamed to `consumed/`; session identity prevents duplicate live dispatch. |
| Implementation status | **Minor correction.** Orchestrator→hunter→pod wiring is implemented. Deterministic FaultSource filtering is implemented; the default LLM match half is pass-through. Pod→hunter verdict delivery is a durable export plus live feed stub, not an implemented verdict-consumption/replanning loop. Current branch optionally binds browser/debug tools to executing pods. |
| Diagrams or visuals required | Lifecycle loop with separate produced/consumed inboxes; label the return arrow “persisted `PodExport` + live feed” rather than “feedback loop”; add browser evidence tools only if current branch is selected. |
| Unresolved questions | Should the presentation describe only phase-1 hunting or a planned adaptive verdict loop? The latter is not implemented. |
| Claims that cannot be verified | Implemented LLM applicability matching in the default FaultSource route; implemented pod-verdict-driven hunter re-evaluation; exploitation after a successful verdict. |

### Slide 9 — Skills Architecture

| Validation field | Review |
|---|---|
| Slide number and title | **9 — Skills Architecture** |
| Intended message | Markdown skills provide procedural prompt content; Python tools provide executable capabilities; schemas constrain machine contracts. |
| Required content | `skill_for`; root confinement; front-matter stripping; process cache and fallback; actual loaded skill catalogue; embedded crawler prompt assets; typed tools and output schemas. |
| Corresponding Wiki pages | `Skills.md:3-46`; `Agent-Architecture.md:54-60`; `PowerPoint-Storyboard.md:85-93`. |
| Corresponding source files or modules | `recon/domain/skills.py:1-50`; all `skills/**/SKILL.md`; `analysis/{assigner,bootstrap,curation,mechanism_typist,data_modeller,anatomy}.py`; `attack/hunting/{llm,hunting_agent}.py`; `recon/crawl/crawl_agentic.py:124-139, 292-294`; `attack/hunting/pod/prompts.py:19-21`. |
| Verified inputs and outputs | `skill_for(name, fallback)` reads `skills/<name>/SKILL.md`, strips front matter, caches text, and degrades to fallback. Prompt builders place text into model context. Typed Python tools execute and return coded/structured results. |
| Implementation status | **Minor correction required.** Twelve `SKILL.md` files exist, but only 11 have a verified runtime `skill_for` consumer: 1 recon, 7 analysis, and 3 hunting. `skills/hunting/lightrag-query/SKILL.md` exists but is not loaded. Steel uses two separate file-loaded prompt assets outside `skill_for`. `analysis/curation.py` still attempts the missing legacy `analysis/analyser` path before its current skill. |
| Diagrams or visuals required | Keep skill/tool split. Use two labels: “runtime-loaded via `skill_for`” and “embedded/file-loaded prompt assets.” Do not place the unused LightRAG skill in the active path. |
| Unresolved questions | Is `skills/hunting/lightrag-query/SKILL.md` intended to be wired before deck production, or should it be labelled dormant? Do not assume future wiring. |
| Claims that cannot be verified | “Four hunting skills are active”; dynamic plugin registration; hot reload; pod prompt use of `SKILL.md`. |

### Slide 10 — Data Model: Attack Surface L1

| Validation field | Review |
|---|---|
| Slide number and title | **10 — Data Model: Attack Surface L1** |
| Intended message | Explain what is observed about a target (L0) versus what is inferred about its services, systems, and data (L1). |
| Required content | L0 and L1 bands; exact labels and identities; `AGGREGATES`, `SURFACES_AT`, `PRODUCES`, `CONSUMES`, typed Service→System and DataItem relationships; provenance/judgment envelope. |
| Corresponding Wiki pages | `Attack-Surface-Data-Model-L1.md:3-77`; `Analysis.md:54-60`; `PowerPoint-Storyboard.md:95-103`. |
| Corresponding source files or modules | `db/neo4j/schema.py:7-34`; `db/neo4j/l1_schema.py:1-52`; `analysis/l1_types.py:39-190`; `analysis/l1_curator.py:66-133, 203-652`; `recon/domain/curator.py:162-215`. |
| Verified inputs and outputs | Observations anchor L0 assets via `HAS_OBSERVATION`. `L1Service(project_id,business_function_slug)` and `L1System(project_id,kind,discriminator)` are `L1TestableUnit`s; `L1DataItem(project_id,item_key)` is semantic data. Cross-layer targets are matched, not created by the L1 writer. |
| Implementation status | **Ready.** The model, constraints, identities, allowlists, provenance, and sole-writer semantics are implemented. Use exact `L1*` labels to avoid confusion with the L0 network `Service`. |
| Diagrams or visuals required | Two graph bands with solid cross-layer evidence edges; explicit legend that both bands share one physical Neo4j database. Show only a representative subset of L0 labels, labelled “examples,” unless every label is included. |
| Unresolved questions | None for the current schema. |
| Claims that cannot be verified | Separate physical L0 and L1 databases; a reified judgment-node model; arbitrary dynamic L1 relationship types. |

### Slide 11 — Data Abstraction: Hunting Artifact

| Validation field | Review |
|---|---|
| Slide number and title | **11 — Data Abstraction: Hunting Artifact** |
| Intended message | Show the typed, auditable lineage from target context to experiment outcome; make clear that no singular `HuntingArtifact` class exists. |
| Required content | L1/L0 evidence → `HuntConfig` → `TestImplementationSpec` → `VariantSpec` and experiment log → raw/KB observations and interpretations → `PodExport`; producers, consumers, and stores. |
| Corresponding Wiki pages | `Hunting-Artifact.md:3-76`; `Design-Decisions.md:15-17, 28`; `PowerPoint-Storyboard.md:105-113`. |
| Corresponding source files or modules | `attack/hunting/hunt_orchestrator.py:295-329`; `hunter_state.py:57-105`; `pod/types.py:54-187`; `pod/context.py:76-205`; `hunt_store.py`; `hunter_memory.py`; `pod/pod_memory.py`. |
| Verified inputs and outputs | Config identifies unit/fault and carries surface context. Spec carries target identity, symptoms, pattern, assumptions, payload space, rationale, guidance, parent, and provenance. Experiment log persists variants, raw observations, KB observations, interpretations, executed-signature ledger, and on the current branch browser events. `PodExport` embeds variants, raw observations, interpretations, validation, terminal reason, and error. |
| Implementation status | **Minor correction.** The artifact family is implemented. `KbObservation` is persisted in the experiment log but is not a field in `PodExport`; browser events are also persisted separately in the current branch. `SpecItem.experiment_ref` links stores. There is no uniform versioned aggregate schema. |
| Diagrams or visuals required | Progressive stack with store boundaries. Draw `KbObservation` and browser events into the experiment-log box, not directly inside `PodExport`. Keep the “No singular `HuntingArtifact` class” callout. |
| Unresolved questions | Whether the final deck baseline includes browser experiment events; whether a traceable real artifact set will be supplied for an example. |
| Claims that cannot be verified | A single versioned `HuntingArtifact` object; that every experiment-log record is embedded in `PodExport`; implemented consumption by a product-evaluation harness. |

### Slide 12 — LightRAG / Knowledge Layer

| Validation field | Review |
|---|---|
| Slide number and title | **12 — LightRAG / Knowledge Layer** |
| Intended message | Reusable methodology is ingested, retrieved, generated/validated, and combined with target evidence without becoming target truth. |
| Required content | Ingestion lane; LightRAG graph/vector/KV store; query/generation/validation lane; hunting integration; explicit methodology-vs-target-truth boundary; failure/fallback behavior. |
| Corresponding Wiki pages | `LightRAG-Knowledge-Layer.md:3-54`; `Design-Decisions.md:17, 29`; `PowerPoint-Storyboard.md:115-123`. |
| Corresponding source files or modules | `src/polymerhus/ingestion/routes.py:7-53`; `ingestion/contracts.py:7-83`; `ingestion/service.py:130-290, 322-436`; `lightrag/api.py:1-40`; `lightrag/pipeline.py:65-301`; `lightrag/service.py:9-57`; `lightrag/tool.py:56-181, 221-242`; `lightrag/retriever.py:20-86`; `lightrag/ontology.py:5-30`; hunting adapters in `hunter_tools.py:623-724` and `pod/tools.py:159-258`. |
| Verified inputs and outputs | Ingestion accepts file/URL, hashes/deduplicates, normalizes, uploads, audits, and records source/job state. Generic service: `KnowledgeQuery → MethodologyBundle` with optional PostgreSQL persistence. API: `QuerySpecV1 → QueryPipelineResultV1`. Hunting: `KbQuerySpec/QuerySpecV1 → validated AnswerBundleV1 or deterministic degraded bundle`, with pod `KbObservation` persistence. |
| Implementation status | **Minor correction required.** Core ingestion and query code is implemented. The slide must not present `KnowledgeQuery` as the hunter/pod wire contract. `/lightrag/query` is mounted but its source docstring still calls it a simulation-side seam. The write-up overlay is supported in code but lacks a Compose service. |
| Diagrams or visuals required | Two lanes meeting at LightRAG storage; three small contract labels at the query boundary; dashed methodology arrow into Hunting; no arrow from L0/L1 into ingestion. |
| Unresolved questions | Is the generic `KnowledgeQuery` service a production consumer path or only a reusable API seam? Will the write-up overlay be deployed for the release baseline? |
| Claims that cannot be verified | Automatic ingestion of target facts; LightRAG as a vulnerability oracle; a deployed `lightrag-writeups` service; current health or freshness of the indexed store. |

### Slide 13 — End-to-End View

| Validation field | Review |
|---|---|
| Slide number and title | **13 — End-to-End View** |
| Intended message | Reconnect the architecture into one traceable chain with explicit contract, owner, persistence boundary, and consumer at every transition. |
| Required content | Recon → L0/Observation → Analysis/L1 → `HuntConfig` → `TestImplementationSpec` → experiment log/`PodExport` → human review; supporting LightRAG, PostgreSQL, Neo4j, filesystem, and telemetry planes. |
| Corresponding Wiki pages | `Architecture-Cross-Reference.md:5-55`; `Design-Decisions.md:5-33`; `PowerPoint-Storyboard.md:125-133`. |
| Corresponding source files or modules | Cross-cutting: `app/main.py`; `recon/control/pipeline.py`; `recon/domain/curator.py`; `analysis/supervisor.py`; `analysis/l1_curator.py`; `attack/hunting/runtime.py`; hunting stores/pod memory; `lightrag/tool.py`; `db/postgres/init.sql`; current-branch browser evidence modules. |
| Verified inputs and outputs | Each primary handoff has a concrete typed representation and writer/consumer. Persistence is not uniform: L0/L1 in Neo4j, lifecycle/checkpoints/bundles in PostgreSQL, hunting artifacts and browser evidence in filesystem-backed stores, methodology in LightRAG storage, telemetry externally. |
| Implementation status | **Minor correction, baseline-dependent.** The ownership narrative is correct. On the current branch, safe browser-evidence references and browser experiment events are additional persisted artifacts. Pod→hunter outcome consumption remains incomplete. Product evaluation remains future work. |
| Diagrams or visuals required | Reuse Slide 3 backbone; annotate owner and store per arrow; use solid arrows for owned data and dashed arrows for methodology/telemetry. If current branch is used, add browser evidence/archive as a support store feeding Recon and optionally the pod. |
| Unresolved questions | Frozen source baseline; whether human review has a named operational workflow; whether an evaluation appendix slide will follow. |
| Claims that cannot be verified | That every transition is durably replayable; that human review is an implemented dedicated UI; that complete-pipeline evaluation consumes `PodExport` today. |

## Evaluation system and historical evidence

The storyboard has no evaluation/results slide. The following evidence therefore must not be silently folded into an architecture badge or implied by the word “Verify.”

### Implemented engineering-validation surfaces

| Surface | Verified implementation | Available output/evidence | Limitation |
|---|---|---|---|
| Unit/contract/integration/e2e tests | 357 `test_*.py` files under `polyphemus/tests/` | Repo-root 2026-09-19 collection (`.venv/bin/python -m pytest --collect-only -q -p no:cacheprovider`): 4,432 tests discovered, then one `litellm` import error | Collection is not execution; no current green count |
| Analysis evaluation matrix | `analysis/evaluation.py:92-244, 372-492`; default shell runner is five arms × three repeats | Metrics include service/model integrity, assignment coverage, distributions, and confidence-bar sweeps | No result JSONL artifact is present; no winning arm/result can be stated |
| LightRAG answer evaluator | `lightrag/evaluation.py:32-194`; four golden scenarios | Deterministic type/name coverage, forbidden claims, citation/grounding, gaps, composite | No saved evaluator-output artifact is present |
| WSTG retrieval benchmark | `lightrag/benchmark_wstg.py:354-418`; 8 cases / 35 expected IDs | Metric implementation and test-case fixture | No current result artifact/history database is present |
| WSTG + write-up generation benchmark | `lightrag/data/lightrag/benchmarks/wstg_writeup_generation_benchmark_live.json` | Historical 2026-08-04 snapshot: 8/8 expected executions, constant parameters, zero recorded errors | Proves recorded completion/no recorded retrieval or formatter errors, not answer correctness or current service health |
| Hunting full-machine workflow test | `tests/e2e/test_hunting_orchestrator_full_machine_eval.py`; helper stack | Assertion expects 22 L1 units on one named source project | Conditional orchestrator workflow check, not multi-target vulnerability evaluation; no persisted run output found; helper contains stale no-dispatch prose |
| Browser-evidence benchmark | `experiments/browser_evidence/` and committed 2026-09-15 results | Kali/jsluice fixture: legacy 6/10 recall, static 7/10, injected-CDP variants 10/10; equal budgets; explicit partial flags | Deterministic/injected fixture evidence only; live Steel was **NOT RUN**; adaptive policy is scripted over injected actions; no universal superiority claim |

### Product evaluation status

- `docs/design/eval-harness-design.md` is design-only.
- `polyphemus.wiki/Evaluation-Harness.md` is empty/reserved.
- The repository-required `tests/e2e/fixtures/eval-targets.yaml` is absent.
- No WebExploitBench/target-machine runner or ground-truth oracle is implemented.
- No current benchmark target count, difficulty coverage, vulnerability-identification rate, pass@1/pass@3, false-positive rate, or cross-target aggregate exists.
- Therefore, no whole-system performance percentage or green evaluation badge can be produced.

### Historical results that may be cited only with date and scope

- `STATE.md:62`: 2,960 unit-tier tests passed on 2026-09-07, with six Docker-down stack failures and one LightRAG flaky noted. This was not rerun here.
- `STATE.md:302-313`: one 2026-07-17 L1 live retest produced 17 DataItems, 26 `SURFACES_AT`, 34 data flows, 17 data relationships, 8/8 assertions, and zero duplicate services. One target/run only.
- `STATE.md:277-283`: one exhaustive run found 58/182 assigned endpoints classified as noise (31%; broader classifier about 38%). This is a negative, model/run-specific finding.
- `docs/design/lightrag/preprocessing_pipeline.md:861-894`: historical 2026-08-03 9/9 ontology-query record and 2,893,542 context bytes, but the named generated artifacts are absent from the current tree.
- LightRAG graph counts are not one current number: `preprocessing_pipeline.md:912-950` reports 2,873 entities / 2,379 relations for a 2026-07-28 store, while `attack-engineer-lightrag-tuning-log-2026-08-01.md:112-125` reports 3,977 / 2,925 for another audit. Neither is a current rebuild result.
- `docs/research/browser-evidence-benchmark-results-kali-jsluice.md:3-41`: current-branch fixture evidence committed 2026-09-15. Live Steel explicitly not run.

## Pre-production conclusion

The 13-slide architecture narrative is coherent and mostly source-supported. Four slides are ready as written; nine need bounded corrections that do not require changing slide order. The only global production blocker is the absence of an authoritative clean source baseline. Product-performance claims have an additional hard blocker: no implemented product evaluation harness or current cross-target result exists.

## Production disposition

### 1. Slides ready for production

- **Slide 2 — Problem / Goal**
- **Slide 5 — Agent Zoom**
- **Slide 7 — Analysis Zoom**
- **Slide 10 — Data Model: Attack Surface L1**

These slides are source-supported as structured. Normal footer/path cleanup and visual redrawing still apply.

### 2. Slides requiring minor corrections

- **Slide 1:** qualify “autonomous” as bounded/operator-initiated; do not imply exploitation.
- **Slide 3:** label Analysis as setting-dependent/separately launchable; optionally add browser evidence as a support plane.
- **Slide 4:** add or explicitly exclude current-branch browser evidence/debug/archive; show co-located LiteLLM accurately.
- **Slide 6:** make Recon→Analysis conditional; expand the Steel side branch if the browser-evidence branch is authoritative; avoid claiming complete relationship allowlisting.
- **Slide 8:** distinguish deterministic selection from the unimplemented default LLM match; replace “feedback loop” with durable export/live feed stub; add optional browser tools only for the current branch.
- **Slide 9:** change “four hunting skills” to “three verified runtime-loaded hunting skills plus one dormant file”; show the two embedded crawler prompt assets separately.
- **Slide 11:** place KB observations and browser events in the experiment-log boundary, not in `PodExport`.
- **Slide 12:** separate `KnowledgeQuery`, API `QuerySpecV1`, and hunting tool contracts; do not imply the write-up overlay is deployed.
- **Slide 13:** add browser-evidence artifacts if applicable; do not imply pod-verdict replanning or product-evaluation consumption.

### 3. Blocking information that must be provided

1. **Authoritative release baseline:** choose a clean commit/branch. The current Wiki baseline and checked-out source history diverge, and the current worktree is not clean.
2. **Evaluation intent:** decide whether the deck is architecture-only or must communicate evaluation/results. If results are required, the storyboard needs a dedicated slide or appendix and a clear “engineering validation vs product evaluation” distinction.
3. **Product-performance evidence:** if the deck must state discovery rate, target count, difficulty coverage, pass@k, or false-positive rate, provide an implemented harness, target catalogue, ground truth, run artifacts, commit, environment, and dates. None are available now.
4. **Browser-evidence scope:** confirm whether the checked-out browser-evidence/debug implementation is part of the product version being presented. This changes Slides 3, 4, 6, 8, 11, and 13.
5. **Running example:** provide a real traceable fixture/artifact set if a running example is desired. The storyboard intentionally supplies none.

The absence of product-performance evidence does not block an architecture-only deck, provided it explicitly states that product evaluation is not implemented and avoids performance claims.

### 4. Recommended storyboard changes (do not apply automatically)

1. **Add a “Validation” appendix slide after Slide 13, or split Slide 13 into architecture closure plus validation.** Reason: the user-required evaluation system and historical evidence are absent from the 13-slide narrative; adding a clearly labelled appendix prevents architecture validation from being mistaken for product performance.
2. **Add a baseline caption to every slide footer:** `Source baseline: <commit>; Wiki baseline: <commit>; reviewed <date>`. Reason: the present Wiki/source divergence materially changes Recon, topology, Hunting tools, and result counts.
3. **Slide 1:** change “autonomous” to “operator-initiated, bounded autonomous discovery,” or add that qualification in the subtitle/speaker notes. Reason: modules are launched through the control plane, Hunting is separate, and Analysis is setting-dependent.
4. **Slide 3:** label the Recon→Analysis arrow “streamed when enabled,” and add “Exploit/post-exploit: not implemented” outside the backbone. Reason: this is the actual control contract.
5. **Slides 4 and 6:** if the current branch is the baseline, add the browser evidence archive/resource inventory and debug API as a side/support plane rather than rewriting the main narrative. Reason: these are implemented, material interfaces but do not change the core Observe→Model→Hunt story.
6. **Slide 8:** relabel the return arrow from pod to hunter as “persisted `PodExport` + live feed (verdict workflow pending).” Reason: delivery exists, but verdict-driven re-evaluation/replanning does not.
7. **Slide 9:** replace the numeric catalogue statement with “11 verified runtime-loaded `SKILL.md` files; 1 dormant hunting skill file; 2 crawler prompt assets loaded separately.” Reason: it matches the checked-out source and avoids presenting file presence as runtime use.
8. **Slide 11:** draw the experiment log as a sibling persistence layer between spec/variants and export. Put `KbObservation` and browser events there. Reason: those records persist but are not fields in `PodExport`.
9. **Slide 12:** show three contract labels: generic service (`KnowledgeQuery → MethodologyBundle`), mounted API (`QuerySpecV1 → QueryPipelineResultV1`), and hunting tool (`KbQuerySpec/QuerySpecV1 → AnswerBundleV1`). Reason: the current storyboard conflates them.
10. **Historical-evidence wording:** use only dated, scoped captions such as “Historical component evidence, not product performance.” Do not show 2,960, 3,936, 2,873/2,379, 9/9, 8/8, or browser recall figures without their date, fixture/environment, and limitation. Reason: the counts come from different snapshots and some named artifacts are absent.
