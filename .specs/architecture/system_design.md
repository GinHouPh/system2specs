---
tier: 2
role: architecture-blueprint
depends-on: foundation/brief.md · domain/capabilities.md · domain/user_stories.md · domain/domain_rules.md · domain/nfr.md · foundation/risks.md · foundation/research.md
feeds-into: architecture/module_map.md · architecture/data_model.md · architecture/security_model.md · implementation/backend_guide.md · implementation/infrastructure.md
owner: AI-generated in P4 · human-approved at Gate G2
authoring-guide: guides/architecture.md
updated: YYYY-MM-DD
---

# System design

> AI instruction: This file defines the system's shape and is the architectural contract. Do not introduce components, patterns or integrations that are not described here without first appending an ADR to `state/decisions_log.md`.
> **Plan mode:** write this file following `guides/architecture.md`. Every row of the Coverage table must end as `done` or `n/a` with a reason. A required (●) row for the project's profile may not stay `todo` at Gate G2 (`specs.sh check --strict`).
> **Build mode:** read only the sections your task's `Spec refs` name. Do not read the guide.

---

## Coverage

Status values: `todo` · `done` · `n/a` (give the reason in the last column). "Where" is a heading anchor in this file (`#slug`) or `path#slug` relative to `.specs/`. Profile columns: ● required · ○ optional · – not expected.

<!-- coverage:start -->
| ID | Component | L | S | D | Status | Where / reason |
|---|---|:-:|:-:|:-:|---|---|
| ARCH-01 | Architecture overview | ● | ● | ● | todo | #architecture-overview |
| ARCH-02 | Architectural style | ● | ● | ● | todo | #architectural-style |
| ARCH-03 | System context | ● | ● | ● | todo | #system-context |
| ARCH-04 | Containers | ○ | ● | ● | todo | #containers |
| ARCH-05 | Components | – | ○ | ● | todo | #components |
| ARCH-06 | Module / package map | ○ | ● | ● | todo | architecture/module_map.md#modules |
| ARCH-07 | Layers | ○ | ● | ● | todo | #layers |
| ARCH-08 | Domain map (DDD) | – | ○ | ● | todo | #domain-map |
| ARCH-09 | Dependency rules | ○ | ● | ● | todo | architecture/module_map.md#dependency-rules |
| ARCH-10 | Technology stack | ● | ● | ● | todo | #technology-stack |
| ARCH-11 | Architecture decision records | ● | ● | ● | todo | state/decisions_log.md#architecture-decisions-log-adr |
| ARCH-12 | Architecture principles | ○ | ● | ● | todo | #architecture-principles |
| ARCH-13 | Quality attribute scenarios | ○ | ● | ● | todo | #quality-attribute-scenarios |
| ARCH-14 | Trade-off analysis | ○ | ● | ● | todo | #trade-off-analysis |
| ARCH-15 | Build vs buy | ○ | ● | ● | todo | #build-vs-buy |
| ARCH-16 | Integration architecture | ○ | ● | ● | todo | #integration-architecture |
| ARCH-17 | Event architecture | – | ○ | ○ | todo | #event-architecture |
| ARCH-18 | Multi-tenancy | – | ○ | ○ | todo | #multi-tenancy |
| ARCH-19 | Scalability | ○ | ● | ● | todo | #scalability |
| ARCH-20 | Resilience | ○ | ● | ● | todo | #resilience |
| ARCH-21 | Caching | – | ○ | ● | todo | #caching |
| ARCH-22 | Concurrency and threading | – | ○ | ● | todo | #concurrency-and-threading |
| ARCH-23 | Offline and sync | – | ○ | ○ | todo | #offline-and-sync |
| ARCH-24 | Extensibility / plugins | – | ○ | ○ | todo | #extensibility |
| ARCH-25 | Technical debt register | ○ | ● | ● | todo | state/known_issues.md#tech-debt |
| ARCH-26 | Architecture fitness functions | ○ | ● | ● | todo | architecture/module_map.md#architecture-fitness-functions |
<!-- coverage:end -->

---

## Architecture overview

[Two sentences: what the system does. Then the main parts and how they relate, the style in one line, and the three most important decisions, each with its ADR.]

## Architectural style

**Pattern:** [Monolith / modular monolith / services / serverless / event-driven / hybrid]
**Communication:** [REST / GraphQL / gRPC / events]
**Rendering:** [SPA / SSR / SSG / native / none]
**Why this style:** [Tie to team size, NFR IDs and risks.]
**Rejected:** [Best alternative and why not.]
**Change if:** [Condition that would make us revisit.]  ADR: [ADR-NNN]  Reversibility: [reversible | costly | irreversible]

## System context

```mermaid
flowchart LR
  user([Role]) -->|does what| sys[[System]]
  sys -->|data or request| ext[(External system)]
```

| Actor / system | Direction | What crosses the boundary |
|---|---|---|
| | | |

## Containers

```mermaid
flowchart TB
  web[Web app] -->|HTTPS| api[API]
  api --> db[(Database)]
```

| Container | Technology | Responsibility | Scales by | State it holds |
|---|---|---|---|---|
| | | | | |

## Components

### [Container]: [Component]
- **Owns:** [data and logic it exclusively controls]
- **Does not own:** [explicit exclusions]
- **Communicates with:** [other components and how]
- **Scales by:** [horizontal / vertical / stateless]

## Layers

| Layer | Belongs here | Does not belong here | May depend on |
|---|---|---|---|
| Presentation | | | Application |
| Application | | | Domain |
| Domain | | | — |
| Infrastructure | | | Domain (via interfaces) |

## Domain map

| Bounded context | Ubiquitous language (key terms) | Aggregates and invariants | Owns entities | Relationship to others |
|---|---|---|---|---|
| | | | | |

## Technology stack

| Layer | Choice | Fixed by human or proposed | Version policy | Why | Rejected alternative | ADR |
|---|---|---|---|---|---|---|
| | | | | | | |

## Architecture principles

| # | Principle | Why | Rules out |
|---|---|---|---|
| P1 | | | |

## Quality attribute scenarios

| NFR ID | Scenario (source → stimulus → environment → response → measure) | Satisfied by | Proven by test |
|---|---|---|---|
| | | | |

## Trade-off analysis

**Decision:** [name]   **ADR:** [ADR-NNN]

| Criterion (weight) | Option A | Option B | Option C |
|---|---|---|---|
| | | | |

**Result:** [choice]   **Would change if:** [sensitivity]

## Build vs buy

| Capability | Build / adopt / reference only | Candidate and license | Maintenance health | Cost and lock-in | Exit path |
|---|---|---|---|---|---|
| | | | | | |

## Integration architecture

| System | Direction | Protocol | Auth | Data | Rate limits | Failure behavior (open or closed, retry, fallback) | Test double | Contract |
|---|---|---|---|---|---|---|---|---|
| | | | | | | | | `contracts/api_contracts.md` → Integrations |

## Event architecture

| Event | Producer | Consumers | Payload schema | Guarantee and ordering | Idempotency key | Dead-letter handling |
|---|---|---|---|---|---|---|
| | | | | | | |

## Multi-tenancy

**Isolation model:** [shared schema / schema per tenant / database per tenant]
**Tenant identity in a request:** [how it is established and propagated]
**Noisy-neighbor controls:** [limits]
**Per-tenant backup and deletion:** [approach]
**Isolation test:** [test that proves no cross-tenant access]

## Scalability

| Container | Expected load and growth | First bottleneck | Scales by | Change needed at 10× | Trigger metric |
|---|---|---|---|---|---|
| | | | | | |

## Resilience

| Dependency / failure | Timeout | Retry (backoff, limit) | Circuit breaker | Fallback or degraded mode | User sees | Recovery target |
|---|---|---|---|---|---|---|
| | | | | | | |

## Caching

| Data | Layer (client / CDN / app / DB) | Key | Expiry and invalidation | Consistency risk | On miss or outage |
|---|---|---|---|---|---|
| | | | | | |

## Concurrency and threading

**Model:** [event loop / thread pool / worker processes]
**Shared state rules:** [...]
**Contested writes:** [locking or optimistic concurrency, per entity]
**Transaction boundaries and ordering:** [...]

## Offline and sync

| Works offline | Local storage | Queued writes | Sync protocol | Conflict rule | User sees |
|---|---|---|---|---|---|
| | | | | | |

## Extensibility

| Extension point | Interface and version | Sandbox and permissions | Discovery and loading | Compatibility promise |
|---|---|---|---|---|
| | | | | |

---

## Supporting design (keep what applies)

### Key patterns

| Pattern | Applied to | Reason |
|---|---|---|
| [e.g. Repository] | [Data access] | |
| [e.g. Queue + worker] | [Async jobs] | |

### Core data flow

> Walk the most important user action end to end.

```
1. User submits [action] in [client]
2. Client sends [method] to [endpoint]
3. API validates auth (security_model.md)
4. [Service] checks domain rules (DR-NNN)
5. [Service] writes to [table] through the repository
6. [Optional event → worker]
7. Response: [shape]
8. Client updates its state
```

### Async jobs

| Job | Trigger | Worker | Retry strategy |
|---|---|---|---|
| | | | |

### Cross-cutting design

| Concern | Approach |
|---|---|
| Configuration and secrets | |
| Error handling and idempotency | |
| Logging, metrics, tracing | per `implementation/infrastructure.md` |
| Internationalization and time zones | |
| Feature flags | |
| Audit trail | |

### Services and platforms (if applicable)

Service boundaries, deployment topology, mobile, desktop or embedded platform notes.

### AI / ML and agent components (if the product has them)

Model selection and routing, prompt and evaluation strategy, guardrails, cost and latency budget, data used, human-in-the-loop points, fallback when the model is unavailable.
