# Skills

A Polyphemus skill is a Markdown instruction body used as part of an LLM role’s system context. It is not an executable plugin and does not register code or tools. Executable capabilities remain Python tool classes/functions; the skill teaches a role how to reason and use those capabilities.

## Discovery and invocation

```mermaid
flowchart LR
    F["skills/category/name/SKILL.md"] --> LD["skill_for(name, fallback)"]
    LD -->|strip YAML front matter| C["process cache"]
    C --> RP["role prompt builder"]
    RP --> AG["one-shot or session agent"]
    TOOLS["typed Python tools"] --> AG
    AG --> OUT["typed proposal / tool calls"]
    MISS["missing or unreadable file"] --> FB["caller fallback"]
    FB --> C
```

The shared loader is `src/polymerhus/recon/domain/skills.py::skill_for`. It resolves only below repository-root `skills/`, strips front matter, caches the body, and falls back without crashing when a mount/file is missing. In containers, skills are mounted or baked at the corresponding root. There is no dynamic entry-point registry or hot reload beyond the test seam `clear_cache()`.

## Catalogue

| Skill | Module | Purpose | Input context | Output influence | Used by |
|---|---|---|---|---|---|
| Recon observation writing | `skills/recon/triager/writing-observations` | Convert tool findings into precise evidence statements | parsed deltas/tool output | triager observations | `recon.domain.pod` |
| Analysis assigner | `skills/analysis/assigner` | Map L0 assets to business functions conservatively | chunk + inventory | Service/AGGREGATES proposals | `analysis.assigner` |
| Bootstrapper | `skills/analysis/bootstrapper` | Derive initial service skeleton from operator knowledge | operator KB | bootstrap proposals | `analysis.bootstrap` |
| Curation | `skills/analysis/curation` | Reconcile stale/unassigned graph material | graph inventory | repair proposals | `analysis.curation` |
| Data plane | `skills/analysis/data-plane` | Identify semantic data and flows | aggregations + L0 evidence | DataItems/flows/relations | `analysis.data_modeller` |
| Technical system | `skills/analysis/technical-system` | Classify mechanisms around services | assigned surfaces | Systems/system edges | `analysis.mechanism_typist` |
| Webpage profile anatomy | `skills/analysis/anatomy/webpage-profile` | Separate navigation and rendering models | browser/HTTP signals | anatomy classifications/probes | `analysis.anatomy` |
| Authorization pyramid | `skills/analysis/anatomy/authorization-pyramid` | Reverse-engineer authorization structure | selected auth context/signals | classifications, observations, edges | `analysis.anatomy` |
| Hunt orchestrator | `skills/hunting/hunt-orchestrator` | Reason over fault/unit pairs and author configs | candidates, graph projection, memory | `HuntConfig` and notes | `attack.hunting.llm` |
| Orchestrator rematch | `skills/hunting/hunt-orchestrator-rematch` | Revisit a pair after feedback | prior verdict/evidence | match verdict | `attack.hunting.llm` |
| Hunting agent | `skills/hunting/hunting-agent` | Ground hypotheses and specify tests | config, graph, KB, tools | `TestImplementationSpec` | `attack.hunting.hunting_agent` |
| LightRAG query | `skills/hunting/lightrag-query` | Frame methodology retrieval correctly | fault/target context | structured KB query behaviour | mounted by hunting LightRAG tool path |

The Steel crawler also has a specialised prompt at `src/polymerhus/recon/crawl/steel_crawl_skill.md`; it is not discovered by `skill_for` and is therefore a separate embedded skill asset.

## Lifecycle and errors

Skills are loaded when prompt builders initialise, reused from process memory, and have no separate persistence lifecycle. A missing skill logs a warning and uses the caller’s fallback. Typed output schemas and tool argument models—not the skill text—enforce machine contracts.

## Known documentation mismatch

`skills/README.md` describes a recon-centred/proposed resolver state. The resolver is now implemented and used across recon, analysis, and hunting. The actual catalogue above is derived from `find skills -name SKILL.md` plus every `skill_for(...)` call. `analysis/curation.py` still attempts the removed `analysis/analyser` skill with an empty fallback before appending the current curation skill; the missing legacy file is handled safely.

## Traceability

`src/polymerhus/recon/domain/skills.py`, all `skills/**/SKILL.md`, `src/polymerhus/recon/domain/pod.py`, `src/polymerhus/analysis/{assigner,bootstrap,curation,mechanism_typist,data_modeller,anatomy}.py`, `src/polymerhus/attack/hunting/{llm,hunting_agent}.py`.
