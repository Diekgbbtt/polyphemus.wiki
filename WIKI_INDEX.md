# Polyphemus Wiki Index

Documentation baseline: local `dev` at commit `416ac6b` (`docs(hunting): single-source the HTTP-history tool contract (#196)`), inspected 2026-09-18. GitHub issue state was read on the same date. Historical metrics retain their own dates on [Current Results](Current-Results).

## Proposed hierarchy

```text
Home
├── 1. System Overview
├── 2. System Topology
├── 3. Agent Architecture
├── 4. Recon
├── 5. Analysis
├── 6. Hunting
├── 7. Skills
├── Data Model
│   ├── 8. Attack Surface Data Model — L1
│   ├── 9. Abstraction Layer — Hunting Artifact
│   └── 10. LightRAG / Knowledge Layer
├── Validation and Evaluation
│   ├── 11. Engineering Validation
│   ├── 12. Evaluation Harness — not implemented
│   └── 13. Current Evidence and Results
├── Architecture Cross-Reference
├── Design Decisions and Alternatives
└── PowerPoint Storyboard
```

## Pages and relationships

| Order | Wiki file | Purpose | Primary upstream | Primary downstream |
|---:|---|---|---|---|
| 0 | [Home](Home) | concise landing page | — | all pages |
| 1 | [System Overview](System-Overview) | end-to-end mental model | Home | topology and zoom pages |
| 2 | [System Topology](System-Topology) | deployable/logical component map | overview | every subsystem |
| 3 | [Agent Architecture](Agent-Architecture) | runtime, LLM, state, tools | topology | recon/analysis/hunting |
| 4 | [Recon](Recon) | collection and L0 evidence | agent/runtime | L0 and analysis |
| 5 | [Analysis](Analysis) | L0→L1 interpretation | recon | L1 and hunting |
| 6 | [Hunting](Hunting) | hypothesis/test/evidence lifecycle | L1, skills, LightRAG | artifacts/evaluation |
| 7 | [Skills](Skills) | prompt-skill architecture/catalogue | agent architecture | all reasoning roles |
| 8 | [Attack Surface Data Model — L1](Attack-Surface-Data-Model-L1) | L0/L1 graph model and provenance | recon/analysis | hunting/UI |
| 9 | [Hunting Artifact](Hunting-Artifact) | concrete artifact lineage | hunting, L1, LightRAG | downstream hunting stages; future evaluation harness |
| 10 | [LightRAG / Knowledge Layer](LightRAG-Knowledge-Layer) | ingestion/retrieval/validation | ingestion sources | hunting artifacts |
| 11 | [Engineering Validation](Engineering-Validation) | implemented component and integration checks | all modules | current evidence |
| 12 | [Evaluation Harness](Evaluation-Harness) | designed whole-system performance benchmark; not implemented | complete pipeline and benchmark ground truth | future product results |
| 13 | [Current Evidence and Results](Current-Results) | verified/partial/unverified engineering evidence; no product score | tests and committed evidence | planning/presentation |
| 14 | [Architecture Cross-Reference](Architecture-Cross-Reference) | onboarding contract matrix | all pages | code navigation |
| 15 | [Design Decisions](Design-Decisions) | rationale, alternatives, discrepancies | code/design docs | future ADR updates |
| 16 | [PowerPoint Storyboard](PowerPoint-Storyboard) | 16-slide architectural presentation plan | all architecture pages | future `.pptx` production |

## Narrative paths

- **New technical stakeholder:** Home → System Overview → System Topology → Current Results.
- **New developer:** System Topology → Architecture Cross-Reference → relevant subsystem → data model → Design Decisions.
- **Security/ML reviewer:** Recon → Analysis → Hunting → Hunting Artifact → Engineering Validation → Evaluation Harness.
- **Knowledge engineer:** LightRAG / Knowledge Layer → Skills → Hunting Artifact → Current Results.
- **Presentation author:** System Overview → zoom pages → data-model pages → Engineering Validation → Evaluation Harness → Current Results → [PowerPoint Storyboard](PowerPoint-Storyboard).

## Maintenance contract

Update the page that owns the changed contract first, then the cross-reference and storyboard cards that cite it. Results must always preserve date, environment, and verification level. When a design-only component lands, move it from NOT YET VERIFIED only after code and an appropriate test/evidence anchor exist.
