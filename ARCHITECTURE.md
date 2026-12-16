# SanjhaFera | System architecture
Phase 4 · Revision 1.2 · 16 December 2026 · Phase 5 reviewed design · GAVS 5.3

A farmer needs an answer before hiring labour. A driver needs the whole itinerary and payment before committing. A rural business can start a trip even if there is no farm demand. The application must make those decisions under changing information and explain each outcome.

**Architecture decision.** A simulation-enabled, transactionally consistent modular monolith with a shared freight domain, interchangeable optimization engines, independent feasibility verification, a versioned financial ledger, consent-driven booking and custody-aware disruption recovery. Use a single PostgreSQL server with three isolated databases. A bounded local child process handles CPU-intensive planning. The interactive demo and the simulator call the same application commands with separate data and clocks. Only the booking module can confirm work.

## Reading guide and authority

The official problem_explanantion.pdf governs transparency and driver choice. PROBLEM_STATEMENT.md defines the problem, SOLUTION_EVALUATION.md the operating principles and PRD.md v1.0 the behaviour. The team's Phase 4 instruction supersedes older approval labels. GAVS_sol.pdf supplies historical context. The previous evaluation draft cannot impose mandatory standby or prevent independent business jobs.

| Authoritative specification | Owns |
|---|---|
| [DOMAIN_DESIGN.md](DOMAIN_DESIGN.md) | State, consent, money and nine journeys |
| [OPTIMIZATION_DESIGN.md](OPTIMIZATION_DESIGN.md) | Search, validation, replay and metrics |
| [DATABASE.md](DATABASE.md) | Storage, constraints and atomic changes |
| [API_SPEC.md](API_SPEC.md) | Wire formats, views, internal boundaries and assistant |
| [SECURITY_AND_TESTING.md](SECURITY_AND_TESTING.md) | Controls, recovery and verification |
| [DECISIONS.md](DECISIONS.md) | Trade-offs, assumptions, sources and unresolved questions |

## System context

```mermaid
flowchart TD
    S["Shippers and payers"] --> W["Participant web app"]
    D["Drivers and recipients"] --> W
    F["Authorised FPO"] --> W
    E["Evaluator"] --> R["Scenario console"]
    W --> A["SanjhaFera"]
    R --> A
    A --> P[("PostgreSQL")]
    A --> M["Local communication and payment simulator"]
    A -. "Optional" .-> L["Local language model"]
```

## Components and trust boundaries

```mermaid
flowchart TD
    U["React views"] --> H["FastAPI and access policy"]
    H --> C["Application commands"]
    R["SimPy event adapter"] --> C
    C --> P["Planner process"]
    P --> S["Candidate generator and solver"]
    C --> V["Independent itinerary check"]
    C --> F["Pricing and reconciliation"]
    C --> B["Agreement and booking"]
    B --> V
    B --> F
    C --> X["Custody and recovery"]
    X --> P
    B --> T["Transaction and outbox"]
    X --> T
    T --> DB[("PostgreSQL")]
```

Calls inside the backend are typed Python interfaces. Arrows describe calls, not deployment units. HTTP and simulation adapters translate intent into application commands. Commands authorize, load a versioned snapshot and call pure domain functions. Infrastructure implements repository, clock, routing, provider and solver interfaces. Domain modules import no web, database or UI code. A solver receives copied values, never credentials. The application persists all changes through the transaction boundary, including those omitted from the diagram.

| Owner | Inputs → outputs and dependencies | Failure and authority boundary |
|---|---|---|
| Access | Session, delegation, case → permitted projection via identity store | Deny unknown scope. Cannot infer payer consent |
| Intake | Confirmed read-back and facts → immutable request revision via access | Incomplete stays draft. Cannot allocate vehicles |
| Fleet and corridor | Duties, shifts, access and matrix version → usable resources | Missing essential edge blocks route. Availability grants no assignment |
| Planning | Visible snapshot → ranked alternatives via search adapters | Return bounded result and rejected reasons. Cannot book |
| Validation | Raw stops and independent facts → timed segments or violations | Reject unknown critical facts. Never trusts solver totals |
| Pricing | Verified segments, quotes and commitments → paise ledger | Explain gaps. No automatic subsidy |
| Booking | Versioned terms and decisions → single commitment via validation, pricing and transaction | Expire, conflict or rollback. No implied acceptance |
| Execution | Lot readings and acknowledgements → custody, discrepancy, settlement | Preserve unresolved cases. Receipt never infers payment |
| Recovery | Incident and dependency graph → protected work and revised proposals via planning | Escalate custody or report failure. Never erase original outcome |
| Communications | Committed outbox → delivery evidence through simulated provider | Retry safely. Delivery never signs terms |
| Evaluation | Versioned scenario → timed commands and scored results via isolated run | Retain invalid runs. No operational writes |
| Assistant | Redacted input and allowed facts → draft or explanation | Fall back to forms. Cannot invoke writes |

## Runtime and repository design

One future repository. These paths define ownership only.

| Proposed path | Contents |
|---|---|
| web/src | React, TypeScript, Vite, Tailwind, TanStack Query, Recharts and Leaflet. Feature folders for requests, offers, driving, receiving, coordination and replay |
| backend/app | FastAPI adapters, Pydantic contracts, access checks, command handlers and dependency wiring |
| backend/domain | Intake, fleet, journeys, validation, pricing, booking, execution and recovery. Each module exposes a public interface |
| backend/planning | Candidate generation, OR-Tools CP-SAT, simple dispatch, dimod and dwave-samplers |
| backend/evaluation | SimPy clock, behavioural policies, metrics and replay |
| backend/infra | SQLAlchemy, PostgreSQL, local routing, sessions, outbox, Ollama adapter and process supervisor |
| contracts, migrations | Generated OpenAPI and TypeScript types, Alembic history. API_SPEC governs changes |
| data, tests, docs, deploy | Versioned fictional scenarios and maps, unit through browser suites, specifications and local Compose definitions |

Local development uses Vite proxying the API. Demo uses prebuilt static assets served by FastAPI on the same origin. Docker Compose starts PostgreSQL on a private volume and one application image run under separate environment identities, each with a single scheduler, a supervised compute child and a durable job table. Optional Ollama runs locally. No mandatory external service. Preload dependencies, fictional fixtures, local schematic or licensed map assets and any model before travel. No live tile calls. Route geometry is illustrative. Segment data decides feasibility.

Startup order is database readiness, reviewed schema version, application readiness, explicit demo dataset selection. Never seed over existing data. The scheduler processes due expiries, alerts, jobs and outbox deliveries at least once per second while healthy. On restart catch up before accepting actions. Every command independently checks the clock. Single host compute slot prioritizes interactive work between benchmark trials. A busy trial can be interrupted and marked aborted for a full rerun. No silent budget extension.

Development, disposable test and demo each use distinct credentials, data and origins, with separate volumes per deployment. Loopback is default. For multi-device judging use a trusted HTTPS endpoint on a private network. Optional hosted deployment uses the same application image and private PostgreSQL with TLS. No public hosting dependency. For one laptop enable computing in only one Compose profile at a time, keeping other views read-only for planning. Drain or abort active trials before switching. Never share credentials between profiles.

Configuration includes APP_ENV, PUBLIC_ORIGIN, DATABASE_URL, SESSION_SECRET, CORRIDOR_VERSION, PLANNING_BUDGET_MS, SCENARIO_ROOT, LLM_ENABLED, OLLAMA_URL and MODEL_ID. Database credentials and session keys are server secrets. Browser configuration contains only public origin and display flags.

## Enforceable runtime boundaries

LIVE is interactive demonstration data with simulated payment acknowledgement. SIMULATION is editable replay. BENCHMARK is frozen comparison data. Use the same image and schema in separate processes with distinct credentials and origins. Only LIVE starts by default. Start other profiles as needed. PostgreSQL privileges and world constraints are specified in DATABASE.md. Never let a header, role switch or model select a database. Exchanging a fictional fixture means validating and copying an immutable input package with new local IDs and fresh fund balances. No cross-database writes or shared runtime credentials.

**Clocks.** Store real instants in UTC. Interpret corridor hours using an IANA zone (default Asia/Kolkata) and explicit local service dates. Require an end date for overnight intervals. Reject nonexistent local times and require a matching offset for ambiguous times. Expand openings, breaks, closures and travel bands to UTC intervals over the full horizon. A service must fit the applicable opening. Snapshot which transition and matrix versions were used. LIVE uses database wall time after locks. SIMULATION and BENCHMARK use their own persisted virtual clocks. A monotonic process clock alone measures compute duration. Record wall time separately for audit. Pausing replay cannot extend compute limits.

**Offline package.** On a connected staging machine resolve and lock dependencies for the target CPU and OS. Export Compose images including PostgreSQL with btree_gist, built web assets, Python wheels and frontend lockfiles with hashes, local fixture versions and optional licensed model weights. Include Docker prerequisites, size manifest and checksum list. On a clean matching offline machine verify hashes, import images and start with pulling disabled. Verify readiness, seed a disposable environment, run the disconnected test in SECURITY_AND_TESTING.md and restore its clean fixture. Matrices supply directed distances, travel times and buffer inputs. Geometry never supplies feasibility. Bundle licensed tiles and attribution separately or use a labelled coordinate schematic and textual stop list. Voice, model and provider failures fall back to manual forms, assisted read-back and recorded contact attempts.

## Traceability and preliminary review

Inclusive ranges assign primary responsibility. The PRD row tests remain binding alongside the integrated cases. S marks desirable items.

| FR | Owner and rule | AC |
|---|---|---|
| 01–03, 05–06, 48, 49 S | Intake and access · BR-01,08 | 01,03,08,15 |
| 04, 08–11 | Fleet and validation · BR-01,02 | 04,05,09 |
| 07, 12–14 | Planning · BR-03,07 | 01–03,06 |
| 15–17 | Planning and economics · BR-04 | 07,08 |
| 18–22 | Pricing · BR-05–07 | 06,11,15 |
| 23–28 | Booking and expiry · BR-08,10 | 03,09,10 |
| 29–33, 34 S | Execution · BR-02,09,10 | 05,12,13,15 |
| 35–41, 42 S | Recovery · BR-04,08–10 | 10–13 |
| 43–47, 50 | Evaluation · PRD §§12–13 | 14 |

SECURITY_AND_TESTING covers NFR-01 through NFR-12 and AC-01 through AC-15. Cross-checks at design time found three boundaries requiring explicit treatment. A timing gain needs a comparable reference. Changed drivers invalidate affected acceptance. A failed transfer cannot close an unresolved lot. The companion designs enforce all three. No runtime, field, usability or independent audit result is claimed.

## Integration boundaries after independent review

A deployment owns one PostgreSQL volume with three logical databases. A disposable test deployment has its own volume. Only a profile's application process holds its credentials. Run control and evaluator sessions are database-local outside a run world. Bind worker results to run, lease generation and visible input hash. SimPy advances only evaluation clocks. LIVE scheduler uses database time. Clock changes cannot grant extra compute.

The application coordinates candidate generation, validation, pricing, selection and independent replay. Share the pricing policy across methods. The independent checker reconstructs its arithmetic from inputs. No validator-to-booking callback or synchronous solver under a booking lock. Recovery calls the same commands. Only the transaction publishes an outcome via the outbox. UI, model, maps and metric code have no decision authority. Optional holds stay disabled by default. See ARCHITECTURE_REVIEW.md for evidence and remaining limits.
