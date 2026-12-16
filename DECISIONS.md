# SanjhaFera | Architecture decision record
16 December 2026 · Phase 4 · Revision 1.2 · Phase 5 review revision

The team has enough prototype time, intermediate skills, Codex and other coding tools. A working live demonstration is required. LLM assistance is preferred. Design for a modern 16 GB laptop, no mandatory paid API and an offline demonstration. These are design assumptions, not measurements.

| Decision | Chosen approach and reason | Alternative and trade-off |
|---|---|---|
| 01 Deployment | Modular monolith, single PostgreSQL server with isolated databases, bounded compute child. One transaction can protect shared obligations. Typed interfaces isolate coding work | Microservices and brokers add synchronization and recovery work. Revisit only with measured concurrency pressure |
| 02 Application | Python 3.12 target, FastAPI, Pydantic, SQLAlchemy and Alembic. One language for rules and solvers. OpenAPI drives typed frontend | Separate Node backend requires duplicate contracts and process coordination. Python typing and dependency locks require discipline |
| 03 Browser | React, TypeScript, Vite, Tailwind, TanStack Query, Recharts and Leaflet. Familiar component ecosystem for multiple roles | Server templates reduce build tooling but complicate interactive replay. Polling chosen over preliminary SSE for reconnect simplicity at small scale |
| 04 Storage | PostgreSQL with btree_gist and range exclusions. Local Compose keeps demo independent | SQLite simplifies setup but would require different concurrency protections. Hosted database depends on connectivity |
| 05 Planning | Candidate enumeration plus CP-SAT with independent replay. Small cases allow exhaustive checks | Direct integrated routing model complicates nonlinear fare rules. Enumeration grows rapidly. Report truncation |
| 06 Benchmark | Local dimod and dwave-samplers simulated annealing over candidate selection | Hardware unnecessary. Penalty precision and feasible yield limit equivalence. Report adverse results |
| 07 Simulation | SimPy for time, NumPy for seeded draws, pandas for reporting only. Shared domain commands | Bespoke scheduler increases ordering risk. Mesa unnecessary without richer agent behaviour |
| 08 Routing | Versioned directed matrices and offline schematic, optional licensed corridor geometry | Live OSRM, PostGIS and map services add setup and data dependencies. Reconsider on corridor expansion |
| 09 LLM | Local Ollama with schema-constrained output. Initial candidate Qwen2.5 3B Instruct quantized, subject to resource and language tests. One request at a time | Remote APIs risk connectivity and costs. Larger local models compete with optimization. Fall back to forms |
| 10 Integrity | Server sessions, scoped delegation, immutable offers, transactional outbox and idempotent commands | Stateless tokens alone complicate immediate revocation. Full event sourcing adds reconstruction complexity |
| 11 Money | PRD booked-capacity pricing, experimental 10% cap and zero default cancellation charge | No personalized incentive, assumed subsidy, automatic fine or guaranteed standby |
| 12 Testing | pytest, Hypothesis, PostgreSQL integration, Vitest and Playwright cover separate failure modes | Mock-only tests miss locks, clock races and browser uncertainty |

## Assumptions requiring verification

- Real corridor, travel, loading, price, willingness, supplier evidence and one real independent business case remain field work. Synthetic inputs must stay labelled. Local coordination is a proxy until observed.
- No claimed savings, solver superiority, representative usability or deployment benchmark. The ten-second target and model memory fit require measurement. Resolve exact package versions together on the target OS and pin Python, npm, database, image and model digests after compatibility testing. No installed version is implied.
- A zero-fare floor, conservative bonus withholding on ambiguous marginal value, explicit recovery response deadline, interval return-to-base convention, retry limits and sample counts are proposed engineering defaults. Preserve PRD behaviour if revised.
- The demo's core workflow runs live. Movement, communication, payments and responses may be simulated and must be visibly distinguished. Voice and bilingual assistance remain desirable. No real messaging, live payment, production identity, automated liability or dispatch guarantee.
- The user authorized detailed Phase 4 work. Phase 4 was subsequently approved by the team. No implementation or field audit occurred.

## Official technical references

- [FastAPI and OpenAPI](https://fastapi.tiangolo.com/features/) for contract generation
- [PostgreSQL range constraints](https://www.postgresql.org/docs/current/rangetypes.html#RANGETYPES-CONSTRAINT) for reservation exclusion
- [Google OR-Tools CP-SAT](https://developers.google.com/optimization/cp/cp_solver) for integer modelling and statuses
- [D-Wave simulated annealing](https://docs.dwavequantum.com/en/latest/ocean/api_ref_samplers/generated/dwave.samplers.SimulatedAnnealingSampler.sample.html) for sampler controls
- [SimPy](https://simpy.readthedocs.io/en/latest/) for event-driven simulation
- [Ollama structured outputs](https://docs.ollama.com/capabilities/structured-outputs) for local schema-constrained responses

## Revision 1.2 decisions and second review

The project owner explicitly stated that Phases 1–3 were approved in the supplied Phase 4 brief. That instruction controls use of PRD v1.0 despite its older status section. It does not establish a separate signed approval or field validation. The owner subsequently authorized these corrections while retaining the original Phase 4 stack.

| Issue tested against the revised design | Resolution and remaining limit |
|---|---|
| Replacing PRD ranking with operating cost could change who is served | Preserve PRD ranking. Measure minimum operating cost separately on equivalent demand |
| A partial route pool can exaggerate a bonus | Label search scope. Require verified equivalent reference and necessary shift evidence. Suppress unverified bonus |
| A hold expires while the final responder waits | Reap under lock and reread current facts. No priority from an elapsed hold |
| A payer revokes after the last reply | Serialize on the offer. If already committed open an incident. No silent rewrite |
| A recovery driver signs but cannot collect goods | Separate assignment from actual custody. Last acknowledged holder remains recorded |
| Separate world IDs alone cannot protect live funds | Distinct database credentials with denied cross-connect. Retain per-run constraints |
| Replaying a receipt after refund could duplicate credit | Shared posting references and append-only linked adjustments under balance locks |
| A greedy pooling variant could distort native dispatch results | Separate A1 from the common-pool computational experiment |
| Installing offline dependencies could still leave a blank map | Require local schematic or licensed assets and a stop list in the disconnected test |

The search cap, provisional hold lifetime, sample sizes, memory envelope and p95 interpretation are adjustable engineering proposals. No new tariff, reward entitlement, guaranteed replacement, legal liability or service-level promise is introduced. This is a second design review within Phase 4. The independent design review follows below.

## Phase 5 decisions

The owner's Phase 5 brief confirms approval through architecture revision 1.1. Revision 1.2 preserves the stack. See ARCHITECTURE_REVIEW.md for the independent verdict awaiting owner review.

| Decision | Rationale and trade-off |
|---|---|
| 13 Shared shipper disclosure | Separate requester and payer both need the lot calculation. Restrict private balance access |
| 14 Recovery clock and transfer | Preserve original outcome and obtain a fresh bounded decision. Extra state protects actual custody |
| 15 World writer gate | Serialize small demo writes and retry whole transactions. Throughput is limited. Keep heavy work outside |
| 16 Evidence and posting identity | Separate authenticated attestations and server-derived economic keys prevent one caller supplying both sides or double earning |
| 17 Complete options | Bundle cross-duty conditions and history where necessary. Larger pools may truncate. Report restricted proof |
| 18 Evaluation identity | Separate control records from fictional run actors, stable input IDs from storage IDs, and snapshot comparisons from diverging policies |
| 19 Operational defaults | Bounded queue, explicit payload caps, sealed evidence and scheduled outcome records improve demo predictability. Measure before tuning |
