# Agent Architecture

“Agent” has two meanings in this repository. The **agent container** hosts the API and all module runtimes. Inside it, **LLM agents/roles** perform bounded reasoning tasks for recon, analysis, and hunting. There is no single global autonomous agent that owns the whole pipeline.

## Component diagram

```mermaid
flowchart TB
    HTTP[FastAPI routes] --> RM[RuntimeManager]
    RM --> REG[Module registries and gates]
    REG --> RE[Recon sessions]
    REG --> AN[Analysis sessions]
    REG --> HU[Hunting sessions]
    RE --> ACT[One-shot/session actors]
    AN --> ACT
    HU --> ACT
    ACT --> SK[SKILL.md prompt bodies]
    ACT --> TL[Typed tools]
    ACT --> CP[Checkpointer + compaction]
    ACT --> NEG[Provider capability negotiation]
    NEG --> GW[LiteLLM/provider]
    ACT -. spans .-> LF[Langfuse]
```

## Runtime and execution model

`RuntimeManager` owns one background worker event loop. Each module has a task registry and lifecycle state; hunting additionally exposes per-session hold/resume/cancel and a dispatch-width gate. Blocking work goes to a shared thread executor. Startup in `app/main.py` registers recon, analysis, and hunting hooks, initialises schemas and the pooled checkpoint saver, reconciles stale runs, and starts a reaper.

```mermaid
sequenceDiagram
    participant C as Client/API thread
    participant R as RuntimeManager worker loop
    participant M as Module lifecycle
    participant A as LLM actor/session
    participant T as Tool or store
    participant P as PostgreSQL/checkpointer
    C->>R: schedule(module, coroutine, run/session id)
    R->>M: admission through module gate
    M->>A: create or resume bounded turn
    A->>P: load checkpoint / compact context
    A->>T: typed tool call
    T-->>A: observation or coded error
    A->>P: persist checkpoint
    A-->>M: typed result / degraded result
    M-->>C: status available through REST
```

State exists at several scopes: PostgreSQL run rows, LangGraph checkpoints, in-memory runtime registries and analysis FIFOs, actor mailboxes, and hunting filesystem memories. On startup, orphaned live rows are reconciled to terminal/interrupted states; in-memory queues are not reconstructed.

## Planning and reasoning loops

There is no shared “plan” algorithm. Each bounded context owns a state machine appropriate to its contract: recon job agents configure and triage one tool job; Analysis’s supervisor consumes a fixed role schedule and lets each proposer reason once per dispatch; the hunt orchestrator walks `hypothesise → ratify → note`; the hunter moves through grounding/hypothesis/evaluation/specification; and the executor pod alternates runner tool use with triager interpretation until a terminal reason is reached. Session actors and checkpoints provide continuity, while deterministic graph nodes own transitions and termination.

## Tools and skills

Tools are executable capabilities with typed contracts: Kali MCP execution/history, graph views, hunt stores, notes, LightRAG query, and pod exec. Shell/network commands are sent through the Kali MCP or the pod’s exec tool; the LLM never receives a direct database-write tool. Skills are Markdown instruction bodies loaded into system prompts. Skills never execute on their own. See [Skills](Skills).

## Error handling

The dominant policy is boundary-local degradation: proposer exceptions become `degraded` receipts; missing skills use fallbacks; telemetry failures do not fail discovery; mover refusals remain in `produced/` for retry. Required lifecycle admission and missing runtime surfaces fail closed. This is intentional but means “completed” must be distinguished from “all collaborators succeeded.”

## Major modules

| Module | Responsibility | Consumes | Produces | Dependencies |
|---|---|---|---|---|
| `app.main` | Application assembly, startup/shutdown, health | Environment/config | Running FastAPI app | PG, Neo4j, Kali, runtime |
| `app.runtime` | Worker loop, registries, gates, lifecycle | Module coroutines | Scheduled/settled sessions | asyncio, shared executor |
| `app.llm.roles` / `config` | Role-to-model/capability configuration | Environment/provider profiles | Resolved role settings | Provider/LiteLLM |
| `app.llm.session` / `actor` | Stateful turns and mailbox actors | Messages, tools, checkpoints | Typed turns and resumed sessions | LangGraph/LangChain |
| `app.llm.checkpoints` | Pooled saver and module/run indexes | Graph state | Durable checkpoints and flush results | PostgreSQL |
| `app.llm.compaction` | Bound long conversations | Message history | Summaries and bounded tails | Summariser role |
| `app.llm.capabilities` | Select native schema/tool strategy | Model/provider facts | Negotiated invocation mode | Provider profile/probe |
| `app.observability.langfuse_tracing` | Best-effort traces/generations | Run/session metadata | Langfuse telemetry | Langfuse SDK |
| `recon.control.job_agent` | Configure/execute one recon job | Job spec and graph inputs | Pod results | Kali, pod graph |
| `analysis.supervisor` | Route typed proposer schedule | Analysis chunks | L1 write receipts | proposer roles, curator |
| `attack.hunting.actors` | Orchestrator/hunter actors | Configs, inbox messages | Tool calls and typed artifacts | sessions, stores, skills |
| `attack.hunting.pod.graph` | Bounded runner/triager loop | Test spec | `PodExport` | exec, KB, pod memory |

## Design implications

The single worker loop avoids internal RPC and keeps cross-module control in one place, while gates prevent one module from monopolising work. Separate processes would improve fault isolation, but would require distributed registries, queues, checkpoint ownership, and a delivery protocol across every current in-process seam. See [Design Decisions](Design-Decisions).

## Traceability

`src/polymerhus/app/main.py`, `src/polymerhus/app/runtime.py`, `src/polymerhus/app/llm/`, `src/polymerhus/app/observability/langfuse_tracing.py`, `docs/design/module-runtime-architecture.md`, `docs/design/agent-context-architecture.md`.
