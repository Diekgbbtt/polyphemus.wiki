# Attack Surface Data Model — L1

Polyphemus stores two co-resident but logically disjoint graph layers. L0 is observed infrastructure/application surface; L1 is the analyst’s derived model. Neo4j Community provides one physical database, so labels (`Domain`, `Endpoint`, … versus `L1Service`, `L1System`, `L1DataItem`) enforce the namespace boundary.

## Graph model

```mermaid
flowchart LR
    D[Domain] --> SD[Subdomain]
    SD --> IP[IP]
    IP --> P[Port]
    P --> LSVC[L0 Service]
    SD --> BU[BaseURL]
    BU --> EP[Endpoint]
    EP --> PAR[Parameter]
    BU --> HDR[Header]
    BU --> TECH[Technology]
    OBS[Observation] --- D
    OBS --- EP
    OBS --- BU

    S[L1Service / L1TestableUnit] -->|AGGREGATES| EP
    S -->|AGGREGATES| BU
    S -->|EXPOSED_VIA etc.| SYS[L1System / L1TestableUnit]
    SYS -->|EVIDENCED_BY| TECH
    DI[L1DataItem] -->|SURFACES_AT| PAR
    DI -->|SURFACES_AT| HDR
    S -->|PRODUCES / CONSUMES| DI
    DI -->|DERIVED_FROM / REFLECTED_IN / EQUALS_HASH_OF / COPY_OF / CONCATENATION_OF / SUBSET_OF| DI2[L1DataItem]
```

## L0 entities

`db/neo4j/schema.py` defines project-scoped identity constraints for `Domain`, `Subdomain`, `IP`, `Port`, `Service`, `DNSRecord`, `BaseURL`, `Endpoint`, `Parameter`, `Header`, `Certificate`, `Technology`, `Secret`, `Traceroute`, `ExternalDomain`, and unique `Observation.id`. Exact composite keys are label-specific (for example Endpoint includes path/method/base URL identity; Port includes protocol/address context). Use the schema file—not display names—as the key authority.

## L1 entities and identifiers

| Entity | Labels | Identity | Role |
|---|---|---|---|
| Service | `L1Service`, `L1TestableUnit` | `(project_id, business_function_slug)` | A business function that owns/aggregates observed surface |
| System | `L1System`, `L1TestableUnit`, plus kind | `(project_id, kind, discriminator)` | A technical mechanism such as REST API, WAF, auth mechanism, or presentation system |
| Data item | `L1DataItem` | `(project_id, item_key)` | Semantic information produced, consumed, transformed, or exposed |

Allowed system kinds in the writer include `WAF`, `CDN`, `ReverseProxy`, `APIGateway`, `RESTApi`, `GraphQLApi`, `IdentificationSystem`, `IntegrationSystem`, `AuthenticationMechanism`, `AuthorizationSystem`, `WebPresentation`, and `Sitemap`. Singleton systems use the real discriminator string `__singleton__`.

## Relationships

- `AGGREGATES`: Service→L0 node; N:M membership with a full judgment envelope.
- `EVIDENCED_BY`: System→L0 evidence; used when reconciliation re-kinds a mis-typed Service and converts its former `AGGREGATES` anchors.
- `SURFACES_AT`: DataItem→L0 `Parameter`, `Header`, or `Secret`.
- `PRODUCES` / `CONSUMES`: Service→DataItem. `CONSUMES` can carry a trust assumption and rationale.
- Data-item relationships: fixed uppercase types derived from `derived_from`, `reflected_in`, `equals_hash_of`, `copy_of`, `concatenation_of`, and `subset_of`.
- Service→System: allowlisted semantic types including `EXPOSED_VIA`, `AUTHENTICATED_BY`, `AUTHORIZED_BY`, `FRONTED_BY`, `PROTECTED_BY`, `ROUTED_BY`, `SHAPES_DATA_OF`, `ON_REQUEST_PATH`, and `DEPENDS_ON`.

## Evidence and provenance

L0 `Observation` IDs are stable hashes and assets track `first_seen`/`last_seen`. Every `AGGREGATES` assignment carries a `JudgmentEnvelope`: confidence, status, evidence references, provenance, and timestamp. Other L1 nodes and cross-layer/semantic edges carry `Provenance`, including the producing job and optional model/prompt identity. Native edges retain observed anchors without reifying every judgment as a node.

## Transformation and lifecycle

```mermaid
stateDiagram-v2
    [*] --> RawToolOutput
    RawToolOutput --> ParsedCandidate
    ParsedCandidate --> CuratedL0: scope/noise/identity gate
    CuratedL0 --> L1Proposal: specialised analysis role
    L1Proposal --> Withheld: insufficient evidence
    L1Proposal --> CuratedL1: L1Curator validates + MERGEs
    CuratedL1 --> Enriched: later chunks/anatomy/sweeps
    Enriched --> Reconciled: re-home/stale-owner curation
```

Raw recon never becomes L1 by directory convention alone. The assigner, mechanism typist, and data modeller explicitly propose typed deltas; the sole writer validates relationship types, identities, anchors, and provenance. Repeated evidence enriches existing identities through idempotent MERGE semantics.

## Persistence and access

Schemas are initialised by `db/neo4j/init_schema.py` and `db/neo4j/l1_schema.py` during application startup. Writes are centralised in `recon/domain/curator.py` and `analysis/l1_curator.py`. Reads for API, analysis, and hunting use `recon/domain/graph_read.py`, `analysis/l1_read.py`, `l1_inventory.py`, and hunting’s `unit_projection.py`/`graph_view_tool.py`.

## Traceability

`db/neo4j/schema.py`, `db/neo4j/l1_schema.py`, `src/polymerhus/recon/domain/curator.py`, `src/polymerhus/analysis/l1_types.py`, `l1_curator.py`, `l1_read.py`, `docs/design/l1-domain-model-catalogue.md`.
