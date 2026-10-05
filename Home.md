# Polyphemus

Polyphemus is an autonomous web-application vulnerability-discovery system. It separates facts collected from a target, analyst interpretations, adversarial hypotheses, and experimental evidence instead of asking one undifferentiated agent to own the entire chain.

The current implementation is organised around three discovery stages:

1. **Recon** executes a dependency-ordered fleet of tools and writes observed attack-surface facts to Layer 0 (L0) in Neo4j.
2. **Analysis** incrementally turns L0 facts into evidence-backed Layer 1 (L1) services, systems, data items, flows, and relationships.
3. **Hunting** selects applicable fault classes over L1 testable units, produces test specifications, executes bounded experiments, and preserves their evidence.

FastAPI and a shared module runtime provide the control plane. PostgreSQL stores projects, settings, run state, ingestion records, methodology bundles, and LangGraph checkpoints. Neo4j stores the co-resident L0 and L1 graphs. LightRAG supplies reusable security-testing methodology; it is not the source of target facts.

```mermaid
flowchart LR
    U[Operator / REST client] --> API[FastAPI control plane]
    API --> R[Recon]
    R -->|observations| L0[(Neo4j L0)]
    L0 --> A[Analysis]
    A -->|judgments + provenance| L1[(Neo4j L1)]
    L1 --> H[Hunting]
    K[LightRAG methodology] --> H
    H --> E[Hunt configs, test specs, experiment logs, pod exports]
    E --> V[Operator / evidence review]
    API --> PG[(PostgreSQL)]
    API -. traces .-> LF[Langfuse]
```

## Read next

- [System Overview](System-Overview) — purpose and end-to-end flow.
- [System Topology](System-Topology) — deployment and component relationships.
- [Agent Architecture](Agent-Architecture), [Recon](Recon), [Analysis](Analysis), and [Hunting](Hunting) — subsystem zooms.
- [Skills](Skills) — prompt skills and their runtime loader.
- [Attack Surface Data Model — L1](Attack-Surface-Data-Model-L1), [Hunting Artifact](Hunting-Artifact), and [LightRAG / Knowledge Layer](LightRAG-Knowledge-Layer) — knowledge and evidence.
- [Engineering Validation](Engineering-Validation) — how components and integration seams are checked.
- [Architecture Cross-Reference](Architecture-Cross-Reference) — the onboarding matrix.
- [Design Decisions](Design-Decisions) — choices, alternatives, and current discrepancies.
- [PowerPoint Storyboard](PowerPoint-Storyboard) — the 13-slide visual narrative derived from this Wiki.
- [Download the updated PowerPoint](https://raw.githubusercontent.com/wiki/Diekgbbtt/polyphemus/presentation/Polyphemus-Eval-Overview.pptx) — 18-slide deck, with styled agent-context and operator-dependency slides and the proposed ground-truth / hunting kill-chain comparison.

## Primary repository anchors

`src/polymerhus/app/main.py`, `src/polymerhus/app/runtime.py`, `src/polymerhus/recon/`, `src/polymerhus/analysis/`, `src/polymerhus/attack/hunting/`, `lightrag/`, `src/polymerhus/ingestion/`, `db/`, `frontend/`, `docker-compose.yml`.
