# SanjhaFera | From a freight timetable to a confirmed journey

**Phase 5 · Architecture revision 1.2 · 16 December 2026**

A farmer needs a decision before hiring labour. A packing unit may need crates even when no farmer is shipping today. A tempo operator needs to know when the vehicle will be free and what the entire job pays. SanjhaFera checks whether those requirements can fit together, explains the price to each party and records what happens if the plan fails.

This folder contains a design for a live working prototype. No installation, running application, measured improvement or field trial is implied. Start with [ARCHITECTURE.md](ARCHITECTURE.md).

## What changed from the selection concept

| Original proposal | Updated prototype and reason |
|---|---|
| Common fixed departures | Deadlines and availability govern. A timetable can still help nearby loads meet |
| Farm-led outward trips and paired backhaul | Any eligible business can start a trip in either direction. A return must fit the driver's actual day |
| Weight-based split | Share agreed segment costs by the larger of weight and space fractions. Show extras, ceilings and funding to each payer |
| Reward for a timing shift | Test feasible waiting and ordinary sharing first. A funded experimental reward redistributes verified savings once |
| Driver refusal affects later offers | No refusal penalty. Every driver including a replacement chooses exact terms |
| Standby or next slot | Check funded standby, distinct lots and alternatives. If recovery fails, report each original outcome and retain custody evidence |
| Voice, messaging, UPI and learned incentives | Optional local LLM assists intake and explanation. Manual confirmation remains available. Simulated communication and payment evidence. Personalized incentives remain outside scope |
| Three-way benchmark and flexibility slider | Retained with controlled timing, paired runs, failure counts and explicit limits on optimality claims |

The selection submission and approved Phase 1–3 sources remain unchanged. Revision 1.2 retains the Phase 4 stack. Stronger isolation uses three logical databases on the same PostgreSQL server. No new service, paid provider or quantum hardware is required.

## One demonstration worth defending

Use the synthetic three-farm morning. With a 90-minute onboard limit, Ravi can join at 06.00 for a 07.25 unloading finish. Increase unloading by ten minutes and the plan must fail before booking. Remove the onboard restriction and offer a verified ₹1,200 unchanged-time waiting alternative against a ₹1,200 shifted trip. The attributable freight saving and reward both become zero.

Then cancel the driver. A ₹1,450 outward replacement leaves ₹250 uncovered. The dealer's separate ₹400 belongs to another delivery. If goods have already been collected, the current holder stays visible until a transfer is acknowledged. All figures are illustrative.

## Review and traceability

| Finding | Design change and authority | Verification |
|---|---|---|
| P0.1, P0.2 | [Optimization](OPTIMIZATION_DESIGN.md) defines JourneyV1, volume, duty, breaks, windows, search caps and proof scope | AC-02,04,05 and tiny oracle |
| P0.3, P0.5 | PRD ranking preserved. Separate resource cost, customer savings, contribution, transfers and net benefit | AC-02,06,07,14 |
| P0.4, P1.6 | [Domain](DOMAIN_DESIGN.md) separates allocation, settlement and opportunity evidence | AC-06,07,11 and journal tests |
| P0.6, P1.2 | [Database](DATABASE.md) protects independent resource holds, fund balances and confirmation | AC-09,10 and concurrent draw test |
| P0.7, P1.1 | Domain and database separate recovery, custody, execution and settlement | AC-10–13 |
| P1.3, P1.4 | Architecture defines four clocks. Database roles isolate LIVE, SIMULATION and BENCHMARK | Clock boundary and denied-connect tests |
| P1.5, P1.7 | [Security and testing](SECURITY_AND_TESTING.md) covers adversarial validation and audit reconstruction | NFR-03,06,11,12 |
| Review §§4–5 | Optimization defines meaningful comparisons and manifests. [API](API_SPEC.md) defines diagnostics, retries and worker cancellation | AC-09,14,15 |
| Review §§6–7 | Domain exception rules and proposed release checks | AC-03,05,08,10–13 |
| Review §§8–10 | Contract ownership below and [decisions](DECISIONS.md) record the second review | Cross-document review, see independent report |

## Authority for future implementation

The GAVS brief governs, followed by approved problem, solution and PRD. PRD row tests and integrated acceptance criteria remain authoritative. DOMAIN_DESIGN owns terminology, state transitions and financial formulas. OPTIMIZATION_DESIGN owns JourneyV1, search, validation and metrics. DATABASE owns entities and physical integrity. API_SPEC owns wire schemas and errors. ARCHITECTURE owns deployment and boundaries. SECURITY_AND_TESTING owns verification procedures. DECISIONS records rationale. Every future implementation task should reference its governing requirement, authoritative section and test. Resolve conflicts in the owning specification first. Generate TypeScript contracts from FastAPI OpenAPI and reject drift against the reviewed contract.

## Remaining limits and future extensions

**Required proof before making claims.** Measure planning time and memory on actual hardware. Compare search against the independent oracle. Run concurrency, financial, authorization, custody and disconnected-install tests. Validate the local model's comprehension with representative speakers. Demonstrate both successful and failed recovery. These checks remain open because this phase contains no executable product.

**Field questions.** Select an accessible corridor and verify roads, vehicle restrictions, handling, queues, credible alternative quotes, willingness to shift, return demand, driver costs and actual funding sources. No field evidence supports a universal tariff or savings percentage yet.

**Optional later extensions.** Larger search spaces may justify more advanced route generation and tighter bounds. Larger corridors may warrant fresh road-network data and licensed offline maps. Evaluate multilingual voice, real provider integrations and stronger identity verification only when scope, privacy and funding allow. Real settlement, liability decisions and guaranteed recovery require separate approval and operational arrangements. None is needed for the current design.

The preliminary second review is recorded in DECISIONS.md. See [ARCHITECTURE_REVIEW.md](ARCHITECTURE_REVIEW.md) for the Phase 5 verdict.

## Independent review limits

Revision 1.2 separates requester disclosure from payer authority, renewed agreement from custody, and simulated payment evidence from journal posting. A single writer per world simplifies correctness at the cost of concurrency. Complex duty histories can enlarge candidate pools. Large QUBO scores may be unsupported. Show those results and retain a small common comparison. Offline use means local services on a functioning host. A disconnected participant cannot confirm until the server verifies the reply. A missed deadline during outage stays missed. No field measurements, runtime tests or implementation approval follow from this review.
