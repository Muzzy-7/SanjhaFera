# SanjhaFera repository ownership

Keep the approved specifications, PDFs and planning files at the repository root.
Use [TASKS.md](../TASKS.md) for write scope and [PROGRESS.md](../PROGRESS.md)
for reservations. Reserve parent and descendant paths against concurrent edits.
Each task owner writes only the paths on their card.

| Path | Responsibility |
| --- | --- |
| Repository root | Approved baseline, planning, editor and ignore rules. The integrator controls progress and shared configuration. |
| web/src | React views, maps and charts. Feature owners export isolated views. The integrator owns entry points. |
| backend/app | FastAPI, Pydantic, authorization and command orchestration. The integrator owns app/main and dependency wiring. |
| backend/domain | Pure business rules, validation, pricing and lifecycles without HTTP or storage dependencies. |
| backend/planning | Candidate generation, dispatch and solver selection. Plans require independent validation. |
| backend/evaluation | SimPy replay, policies and metrics through the same application commands. |
| backend/infra | PostgreSQL adapters, clocks, sessions, routing, outbox, workers and optional local model adapter. |
| contracts | Generated OpenAPI and TypeScript interfaces. The integrator publishes after affected consumers review changes and regenerated examples. |
| migrations | Only the data owner sequences Alembic history through T05, T07, T10 and T19. Keep one head and preserve applied revisions. |
| data | Reviewed, versioned fictional scenarios and map inputs. |
| tests | Each task after T01 owns its tests/TNN suite and any additional paths listed on its card. |
| docs | Engineering notes and ownership guidance. |
| deploy | Local Compose definitions and deployment configuration. |

Under [DEVELOPMENT_WORKFLOW.md](../DEVELOPMENT_WORKFLOW.md), the integrator
controls CI, lockfiles, configuration and shared scripts. Register feature exports
only during the consuming task's exclusive wiring window. T02 owns initial
tooling, T03 the contracts script, T05 Alembic configuration and T09 proxy wiring.

## Runtime boundaries

Follow [ARCHITECTURE.md](../ARCHITECTURE.md). Isolate LIVE, SIMULATION and
BENCHMARK by process, credentials, origin and database. LIVE uses database wall
time. Each evaluation profile uses its own persisted virtual clock. Keep separate
volumes for development, disposable tests and demo. Only committed state is
authoritative. A solver result or UI action alone cannot confirm a booking.
