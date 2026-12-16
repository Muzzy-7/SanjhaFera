# SanjhaFera engineering tasks

Each card includes the common contract below. PROGRESS.md owns current status and assignments. ROADMAP.md owns milestone gates. IDs are engineering work items. Numbers after effort are relative points, not hours.

## Reading a card

Read PRD.md sections 8-10 for the listed IDs and applicable BRs, section 11 for failure responses and section 14 for ACs. Use sections 6 and 12-13 for fixtures and comparisons. Read the matching named rows in the following section groups including final corrections. The PRD pass condition of each mapped row is an additional required assertion at its verification task.

- **A** ARCHITECTURE.md / Runtime and repository design, Enforceable runtime boundaries, Integration boundaries after independent review
- **B** DATABASE.md / Schema notation, Integrity and access paths, Atomic operations, Writer protocol, Additional relations and Lifecycle linkage
- **D** DOMAIN_DESIGN.md / Transition contract, Financial contract, Independent lifecycles and incident policy, Decision clocks and dependent work, Money and evidence rules, Concurrent proposals
- **I** API_SPEC.md / Common contract, Endpoints, Additional contract rules, Internal contracts, Navigation and generative AI, Binding command details, Planning and recovery input
- **O** OPTIMIZATION_DESIGN.md / Decision problem through Reproducible policy definitions, especially Selection and comparison safeguards
- **S** SECURITY_AND_TESTING.md / Controls, Failure and restoration, Test architecture, Non-functional checks and both final review check sections

Input includes merged predecessor outputs. Output means build or verify the named objective with the supplied input. Pass only if the specified result is observable, the negative path behaves as stated and DEVELOPMENT_WORKFLOW.md checks pass. Except for T01, each task owns its tests/TNN directory in addition to its listed paths. Paths starting app, domain, planning, evaluation or infra are under backend/. Web feature paths are under web/src/. Root and toolchain are the exclusive lists in PHASE_7_KICKOFF.md and DEVELOPMENT_WORKFLOW.md. T05 additionally owns backend/alembic.ini. T09 owns proxy wiring. T03 owns the contracts script. The integrator registers isolated feature exports at the next consuming integration task under an exclusive wiring lock. Include that registration in the consuming task's tests.

Exclude every other path, contract change, optional extension and unrelated cleanup. Never edit a shared entry point concurrently. Reserve listed paths including parents and descendants against other writers. Use isolated worktrees and test databases. Each card links its status by ID in PROGRESS.md.

## Mandatory coverage

| PRD row | Implementation | Independent verification |
|---|---|---|
| FR-01 | T05, T10, T13, T16 | T18 and T63 |
| FR-02 | T11, T13, T16 | T18 and T63 |
| FR-03 | T13, T16, T58 | T18, T36 and T63 |
| FR-04 | T05, T10, T14, T17 | T18 and T63 |
| FR-05 | T13, T16, T22 | T18, T36 and T63 |
| FR-06 | T37, T42 | T43 and T63 |
| FR-07 | T22, T23, T25, T26, T39 | T27, T43 and T63 |
| FR-08 | T20, T22 | T27 and T63 |
| FR-09 | T20, T22 | T27 and T63 |
| FR-10 | T11, T20, T22 | T27 and T63 |
| FR-11 | T11, T14, T17, T20, T22, T23 | T27 and T63 |
| FR-12 | T39, T41, T42 | T43 and T63 |
| FR-13 | T39, T41, T42 | T43 and T63 |
| FR-14 | T39, T40, T41 | T43 and T63 |
| FR-15 | T20, T38, T41 | T43 and T63 |
| FR-16 | T38, T41, T42 | T43 and T63 |
| FR-17 | T22, T38, T41 | T43 and T63 |
| FR-18 | T21, T40 | T27, T43 and T63 |
| FR-19 | T21, T26, T29, T32, T58 | T27, T36 and T63 |
| FR-20 | T10, T19, T21, T23, T25, T28, T31, T34, T40 | T27, T36, T43 and T63 |
| FR-21 | T14, T21, T25, T26 | T27 and T63 |
| FR-22 | T28, T40, T41, T42 | T43 and T63 |
| FR-23 | T29, T32 | T36 and T63 |
| FR-24 | T28, T29, T31, T32 | T36 and T63 |
| FR-25 | T29, T31, T32 | T36 and T63 |
| FR-26 | T10, T19, T31 | T36 and T63 |
| FR-27 | T31, T37, T41, T42, T46 | T43, T49 and T63 |
| FR-28 | T24, T29, T30, T31, T32 | T36 and T63 |
| FR-29 | T10, T19, T28, T33, T35 | T36, T49 and T63 |
| FR-30 | T33, T37, T44, T47, T48 | T49 and T63 |
| FR-31 | T28, T33, T35, T47 | T36, T49 and T63 |
| FR-32 | T30, T33, T37, T44, T48 | T49 and T63 |
| FR-33 | T19, T34, T35, T47 | T36, T49 and T63 |
| FR-35 | T10, T44, T45, T48 | T49 and T63 |
| FR-36 | T44, T45, T48 | T49 and T63 |
| FR-37 | T45 | T49 and T63 |
| FR-38 | T45, T46, T48 | T49 and T63 |
| FR-39 | T45, T46, T48 | T49 and T63 |
| FR-40 | T46, T48 | T49 and T63 |
| FR-41 | T44, T45, T46, T48 | T49 and T63 |
| FR-43 | T10, T12, T50, T51, T52, T53, T54, T55, T56 | T57 and T63 |
| FR-44 | T51, T53, T54, T55, T56 | T57 and T63 |
| FR-45 | T54, T55, T56 | T57 and T63 |
| FR-46 | T50, T51, T54, T55, T56 | T57 and T63 |
| FR-47 | T12, T15, T50, T54, T55, T56 | T57 and T63 |
| FR-48 | T03, T05, T08, T13, T16, T29, T32, T58 | T09, T18, T36 and T63 |
| FR-50 | T23, T24, T25, T26, T52, T53, T54, T55, T56 | T27, T57 and T63 |

All NFRs are checked again by T63. FR-34, FR-42 and FR-49 remain desirable only.

### T01 - Establish the repository boundary

**M1 / Platform / 2 points**  
Requires None  
NFR-08 / A  
Write scope `root`

- Given Approved root inventory.
- Create exactly the kickoff manifest and ownership map.
- Isolate profiles and clocks. Only committed state is authoritative.
- Reject dirty collisions or nested Git.
- **Pass when verified** - Compare before and after hashes, tracked paths and ignore probes against kickoff.

### T02 - Lock development tools

**M1 / Platform / 3 points**  
Requires T01  
NFR-04 / A S  
Write scope `toolchain`

- Given Empty package roots.
- Resolve stack and check commands with reproducible locks and CI.
- Isolate profiles and clocks. Only committed state is authoritative. Deny unverified access and retain redacted failure evidence.
- Fail on lock drift or unavailable platform wheel.
- **Pass when verified** - Clean install twice, run type, lint, format and smoke checks with versions.

### T03 - Freeze wire and port types

**M1 / API / 5 points**  
Requires T02  
NFR-08, FR-48 / I B  
Write scope `app/contracts`, `contracts`

- Given Every endpoint and binding amendment.
- Publish strict Pydantic schemas, typed command ports, generated OpenAPI and TS fixtures.
- Scope by current grant. Enforce versions and idempotent retries for mutations. Use the world gate for operational writes. Preserve immutable evidence and paired resources.
- Reject unknown fields, unsafe numbers and invalid policy pairs.
- **Pass when verified** - Regenerate cleanly, validate positive and negative examples per endpoint including evidence and close.

### T04 - Isolate three database identities

**M1 / Platform / 3 points**  
Requires T02  
NFR-07, NFR-08 / A B S  
Write scope `deploy`

- Given Private Compose deployment.
- Provision LIVE default and two opt-in profiles with btree_gist and distinct secrets.
- Isolate profiles and clocks. Only committed state is authoritative. Use the world gate for operational writes. Preserve immutable evidence and paired resources. Deny unverified access and retain redacted failure evidence.
- Refuse mismatched origin or role.
- **Pass when verified** - Connect as each role and prove cross-connect denied in disposable deployment.

### T05 - Migrate world and supply

**M1 / Data / 5 points**  
Requires T03, T04  
FR-01, FR-04, FR-48, NFR-06 / B  
Write scope `migrations`

- Given Reviewed field dictionary.
- Add world, identity, grants, places, edges, profiles, availability, fixed work and version snapshots.
- Use the world gate for operational writes. Preserve immutable evidence and paired resources.
- Reject cross-world keys and invalid intervals.
- **Pass when verified** - Upgrade blank database and probe composite references and ranges.

### T06 - Build accessible session shell

**M1 / Web / 2 points**  
Requires T03  
NFR-02, NFR-09 / I A  
Write scope `web/shell`

- Given Generated fixtures.
- Show server clock, deadlines, text states and typed client.
- Scope by current grant. Enforce versions and idempotent retries for mutations. Isolate profiles and clocks. Only committed state is authoritative.
- Back off on loss and refresh on reconnect without inferring success.
- **Pass when verified** - Keyboard walk and fake-clock poll every two seconds then disconnect.

### T07 - Serialize operational writes

**M1 / Data / 5 points**  
Requires T05  
NFR-04, NFR-06, NFR-11 / B I  
Write scope `infra/writer`, `migrations`

- Given World gate and request envelope.
- Add retry, audit and outbox storage plus transaction runner.
- Use the world gate for operational writes. Preserve immutable evidence and paired resources. Scope by current grant. Enforce versions and idempotent retries for mutations.
- Retry from BEGIN twice within budget then 503, conflicting payload 409.
- **Pass when verified** - Race identical keys, force deadlock and rollback, verify one effect and retained tombstone.

### T08 - Enforce identity and delegation

**M1 / API / 3 points**  
Requires T07  
FR-48, NFR-07, NFR-08 / S I B  
Write scope `app/access`, `infra/sessions`

- Given Account and case grants.
- Implement sessions, me, logout, delegation and revoke with current scope checks.
- Deny unverified access and retain redacted failure evidence. Scope by current grant. Enforce versions and idempotent retries for mutations. Use the world gate for operational writes. Preserve immutable evidence and paired resources.
- Deny CSRF, expired grant and cross-case access.
- **Pass when verified** - Throttle login, rotate token and revoke during retry, verify denial.

### T09 - Verify signed-in shell

**M1 / Quality / 3 points**  
Requires T06, T08  
FR-48, NFR-02, NFR-08 / A I S  
Write scope `app/main`, `web/main`

- Given Disposable scoped accounts.
- Wire shell and API readiness behind local proxy.
- Isolate profiles and clocks. Only committed state is authoritative. Scope by current grant. Enforce versions and idempotent retries for mutations. Deny unverified access and retain redacted failure evidence.
- Block unavailable schema or wrong profile.
- **Pass when verified** - Browser login, scoped me and logout, replay cookie must fail.

### T10 - Complete linked storage

**M2 / Data / 5 points**  
Requires T07  
FR-01, FR-04, FR-20, FR-26, FR-29, FR-35, FR-43 / B  
Write scope `migrations`

- Given Base revision and frozen types.
- Migrate demand, duties, offers, execution, money and evaluation relations including additions and lifecycle links.
- Use the world gate for operational writes. Preserve immutable evidence and paired resources.
- Reject dangling predecessors and mutable evidence.
- **Pass when verified** - Compare every relation to schema, upgrade populated base and restore snapshot.

### T11 - Normalize corridor time

**M2 / Domain / 3 points**  
Requires T03  
FR-02, FR-10, FR-11 / A O  
Write scope `domain/time`

- Given Service dates and edge bands.
- Expand openings and intervals to UTC with versioned travel lookup.
- Isolate profiles and clocks. Only committed state is authoritative. Check complete histories independently. Preserve all originals and report search limits.
- Reject ambiguous offset, missing duration and implicit overnight dates.
- **Pass when verified** - Check boundary crossing, closure, DST gap and explicit wait.

### T12 - Publish fictional input packages

**M2 / Evaluation / 3 points**  
Requires T11  
FR-43, FR-47, NFR-10 / O S  
Write scope `data`

- Given PRD sections 6 and 12.
- Version reference day, tiny common case and failure variants with stable keys and source labels.
- Check complete histories independently. Preserve all originals and report search limits. Deny unverified access and retain redacted failure evidence.
- Reject absent units or external references.
- **Pass when verified** - Validate hashes and counts, include business only, later reveal and no return.

### T13 - Verify immutable demand

**M2 / Domain / 3 points**  
Requires T09, T10, T11  
FR-01, FR-02, FR-03, FR-05, FR-48 / D I  
Write scope `domain/intake`, `app/shipments`

- Given Scoped actor and five time fields.
- Implement draft, list, detail, read-back, verification and case creation and coordinator assignment both directions.
- Preserve original identity, exact terms, matched authority and balanced paise. Scope by current grant. Enforce versions and idempotent retries for mutations.
- Keep incomplete or unverified records out of matching.
- **Pass when verified** - Omit space, reverse times and submit through limited FPO, verify allowed read-back.

### T14 - Expose supply and quotes

**M2 / Domain / 3 points**  
Requires T09, T10, T11  
FR-04, FR-11, FR-21 / I O  
Write scope `domain/fleet`, `app/supply`

- Given Profiles, commitments and edges.
- Implement corridor, vehicles, availability read/create and comparable quotes.
- Scope by current grant. Enforce versions and idempotent retries for mutations. Check complete histories independently. Preserve all originals and report search limits.
- Reject duty overlap and unavailable quote claims.
- **Pass when verified** - Insert fixed job and verify exclusion through approach and finish.

### T15 - Import explicit datasets

**M2 / Data / 3 points**  
Requires T10, T12  
FR-47, NFR-10 / B A  
Write scope `infra/seed`

- Given Validated package and empty target.
- Create fresh IDs, accounts and balances per selected environment.
- Use the world gate for operational writes. Preserve immutable evidence and paired resources. Isolate profiles and clocks. Only committed state is authoritative.
- Refuse destructive reseed and hash drift.
- **Pass when verified** - Load twice into separate clean targets, compare stable keys and isolated balances.

### T16 - Guide assisted and direct submission

**M2 / Web / 3 points**  
Requires T13  
FR-01, FR-02, FR-03, FR-05, FR-48, NFR-01 / I D  
Write scope `web/requests`

- Given Demand API.
- Render editable draft, units, read-back and explicit verification.
- Scope by current grant. Enforce versions and idempotent retries for mutations. Preserve original identity, exact terms, matched authority and balanced paise.
- Highlight omissions and lost authority.
- **Pass when verified** - Submit farm and independent business, reload and verify revisions.

### T17 - Capture driver schedule

**M2 / Web / 2 points**  
Requires T14  
FR-04, FR-11 / I O  
Write scope `web/driving/supply`

- Given Supply endpoints.
- Show base, usable space, pay, shifts and existing duties.
- Scope by current grant. Enforce versions and idempotent retries for mutations. Check complete histories independently. Preserve all originals and report search limits.
- Explain conflicts without granting assignments.
- **Pass when verified** - Reload valid declaration and reject invalid interval.

### T18 - Verify visible demand

**M2 / Quality / 2 points**  
Requires T15, T16, T17  
FR-01, FR-02, FR-03, FR-04, FR-05, FR-48, NFR-01 / S I  
Write scope `tests/intake`

- Given Seeded browser sessions.
- Retain role traces and eligible snapshots.
- Deny unverified access and retain redacted failure evidence. Scope by current grant. Enforce versions and idempotent retries for mutations.
- Fail on draft leakage or implied payer rights.
- **Pass when verified** - Repeat direct and delegated entry, confirm standalone demand survives removal of farms.

### T19 - Enforce deferred integrity

**M3 / Data / 5 points**  
Requires T10  
FR-20, FR-26, FR-29, FR-33, NFR-06, NFR-12 / B  
Write scope `migrations`

- Given Linked tables.
- Add paired exclusion, assignment, immutable custody, sealed journal and reconciliation guards.
- Use the world gate for operational writes. Preserve immutable evidence and paired resources.
- Rollback incomplete pairs and unbalanced legs.
- **Pass when verified** - Direct SQL negative probes including late lines, fund overspend and overlapping operator.

### T20 - Reconstruct physical itineraries

**M3 / Domain / 5 points**  
Requires T11, T12  
FR-08, FR-09, FR-10, FR-11, FR-15 / O D  
Write scope `domain/validation`

- Given Raw stops, observations and versioned facts.
- Independently rebuild manifests, handoffs, access, travel, breaks, transitions and finish.
- Check complete histories independently. Preserve all originals and report search limits. Preserve original identity, exact terms, matched authority and balanced paise.
- Return binding witnesses on unknowns or infeasibility.
- **Pass when verified** - Mutate each security feasibility case plus three successive duties, reject all.

### T21 - Allocate common freight

**M3 / Domain / 3 points**  
Requires T12  
FR-18, FR-19, FR-20, FR-21, NFR-12 / D  
Write scope `domain/pricing/base`

- Given Segment facts and ceilings.
- Compute integer shares, extras, residual proof and balanced sources by leg.
- Preserve original identity, exact terms, matched authority and balanced paise.
- Reject zero-distance ambiguity, cap breach and shortfall.
- **Pass when verified** - Recreate BR-06 and shuffled unequal remainders, check exact total.

### T22 - Construct fixed alternatives

**M3 / Planning / 5 points**  
Requires T20, T21  
FR-05, FR-07, FR-08, FR-09, FR-10, FR-11, FR-17 / O  
Write scope `planning/blocks`

- Given Visible revisions and fixed obligations.
- Enumerate bounded dedicated, pooled, waiting and independent complete duties with empty finish.
- Check complete histories independently. Preserve all originals and report search limits.
- Record pruning and reject invalid connections.
- **Pass when verified** - Compare tiny stop orders and waits to hand enumeration, hide future arrivals.

### T23 - Select fixed A3 service

**M3 / Planning / 5 points**  
Requires T22  
FR-07, FR-11, FR-20, FR-50 / O  
Write scope `planning/cpsat`

- Given Verified blocks and source budgets.
- Implement feasible greedy fallback and staged OR-Tools selection, stable ties and checked incumbent.
- Check complete histories independently. Preserve all originals and report search limits.
- Expose incomplete proof, overflow or no service.
- **Pass when verified** - Compare tiny optimum and protected work, force limit and inspect status.

### T24 - Bound compute and leases

**M3 / Platform / 3 points**  
Requires T12, T19  
FR-28, FR-50, NFR-05 / A B S  
Write scope `infra/supervisor`

- Given Job tables and monotonic clock.
- Run isolated child with copied inputs, queue, poll and cancellation ports.
- Isolate profiles and clocks. Only committed state is authoritative. Use the world gate for operational writes. Preserve immutable evidence and paired resources. Deny unverified access and retain redacted failure evidence.
- Kill overdue worker and reject old generation.
- **Pass when verified** - Saturate queue, cancel, replace lease and attempt late publication.

### T25 - Serve validated plans

**M3 / API / 3 points**  
Requires T18, T23, T24  
FR-07, FR-20, FR-21, FR-50 / I O A  
Write scope `app/plans`

- Given Visible snapshot and worker.
- Wire plans, job status and cancel to A3, recheck route and independently recompute amounts.
- Scope by current grant. Enforce versions and idempotent retries for mutations. Check complete histories independently. Preserve all originals and report search limits. Isolate profiles and clocks. Only committed state is authoritative.
- Reject stale snapshot, invalid result and unassigned viewer.
- **Pass when verified** - Poll from browser fixture, change availability mid-job, verify no booking.

### T26 - Explain fixed options

**M3 / Web / 2 points**  
Requires T25  
FR-07, FR-19, FR-21, FR-50 / I D  
Write scope `web/offers/comparison`

- Given Private plan projection.
- Show availability, estimates, exact lot calculation and constraint witnesses.
- Scope by current grant. Enforce versions and idempotent retries for mutations. Preserve original identity, exact terms, matched authority and balanced paise.
- Label truncated or unavailable comparisons.
- **Pass when verified** - Switch capacity and inspect text reasons without peer identities.

### T27 - Audit fixed feasibility

**M3 / Quality / 3 points**  
Requires T26  
FR-07, FR-08, FR-09, FR-10, FR-11, FR-18, FR-19, FR-20, FR-21, FR-50, AC-04 / O S  
Write scope `tests/oracle`

- Given Tiny raw facts and visible browser outputs.
- Create independent exhaustive reference and arithmetic checker without production predicates.
- Check complete histories independently. Preserve all originals and report search limits. Deny unverified access and retain redacted failure evidence.
- Fail on false feasibility or overstated proof.
- **Pass when verified** - Compare tiny objective and paise, mutate weight, space and compatibility separately.

### T28 - Match independent attestations

**M4 / API / 3 points**  
Requires T19, T08  
FR-20, FR-22, FR-24, FR-29, FR-31, NFR-08 / I B D  
Write scope `app/evidence`

- Given Authenticated facts and prior holder.
- Open, poll and match evidence, register conditional funds.
- Scope by current grant. Enforce versions and idempotent retries for mutations. Use the world gate for operational writes. Preserve immutable evidence and paired resources. Preserve original identity, exact terms, matched authority and balanced paise.
- Pending on missing side, 409 on mismatch.
- **Pass when verified** - Reject spoofed peer and reused approval, require independent delegated confirmation.

### T29 - Issue versioned offers

**M4 / Domain / 3 points**  
Requires T25, T28  
FR-19, FR-23, FR-24, FR-25, FR-28, FR-48 / D I  
Write scope `domain/booking/terms`, `app/offers`

- Given Validated plan and grants.
- Build private obligations, list, detail, reply and revoke with one issued proposal per lot.
- Preserve original identity, exact terms, matched authority and balanced paise. Scope by current grant. Enforce versions and idempotent retries for mutations.
- Supersede atomically, expire at equality, preserve priority on refusal.
- **Pass when verified** - Change driver and verify old digest fails, partial replies never confirm.

### T30 - Deliver decisions and alerts

**M4 / API / 3 points**  
Requires T29  
FR-28, FR-32, NFR-09, NFR-11 / A S D  
Write scope `app/scheduler`, `infra/outbox`

- Given Due records and committed events.
- Drive expiry, unserved outcomes, notifications, contact attempts and acknowledgement.
- Isolate profiles and clocks. Only committed state is authoritative. Deny unverified access and retain redacted failure evidence. Preserve original identity, exact terms, matched authority and balanced paise.
- Catch up before readiness, distinguish missed cutoff and unreachable.
- **Pass when verified** - Crash after commit, replay 1/5/20 second retries bounded by cutoff, verify one outcome.

### T31 - Commit last valid reply

**M4 / Domain / 5 points**  
Requires T30, T27  
FR-20, FR-24, FR-25, FR-26, FR-27, FR-28, NFR-04, NFR-06 / D B I  
Write scope `domain/booking/commit`, `app/bookings`

- Given Current obligations and fresh locked facts.
- Revalidate all resources, duties, price and funding, atomically reserve and publish booking views.
- Preserve original identity, exact terms, matched authority and balanced paise. Use the world gate for operational writes. Preserve immutable evidence and paired resources. Scope by current grant. Enforce versions and idempotent retries for mutations.
- Roll back conflict, disable optional holds by default and enforce authorized group if enabled.
- **Pass when verified** - Race two final replies and expired hold, inspect both resource rows and draws.

### T32 - Collect role decisions

**M4 / Web / 3 points**  
Requires T31  
FR-19, FR-23, FR-24, FR-25, FR-28, FR-48, NFR-09 / I S  
Write scope `web/offers/decision`, `web/coordination/alerts`

- Given Offer, evidence and notification APIs.
- Present full duties, individual terms, contact fallback and explicit responses.
- Scope by current grant. Enforce versions and idempotent retries for mutations. Deny unverified access and retain redacted failure evidence.
- Show uncertain until refreshed, never replay changed terms.
- **Pass when verified** - Disconnect after acceptance, reconnect before and after expiry, refuse without penalty.

### T33 - Track physical lots

**M4 / Domain / 3 points**  
Requires T31  
FR-29, FR-30, FR-31, FR-32 / D I B  
Write scope `domain/execution`, `app/progress`

- Given Confirmed journey and matched evidence.
- Record progress, pickup, delivery, actual movements, shortages and close with disposition.
- Preserve original identity, exact terms, matched authority and balanced paise. Scope by current grant. Enforce versions and idempotent retries for mutations. Use the world gate for operational writes. Preserve immutable evidence and paired resources.
- Block excess and flag delay or missing acknowledgement for incident handling.
- **Pass when verified** - Attempt wrong journey, unilateral handoff and overfill, verify unchanged holder.

### T34 - Post earned balances once

**M4 / Domain / 5 points**  
Requires T33  
FR-20, FR-33, NFR-04, NFR-12 / D I B  
Write scope `domain/settlement`, `app/payments`

- Given Delivery and matched settlement evidence.
- Implement earnings, both payment routes, settlement read and immutable private receipts.
- Preserve original identity, exact terms, matched authority and balanced paise. Scope by current grant. Enforce versions and idempotent retries for mutations. Use the world gate for operational writes. Preserve immutable evidence and paired resources.
- Keep unmatched pending, block overdraft or duplicate posting.
- **Pass when verified** - Retry with new references, refund concurrently and reconstruct clearing totals.

### T35 - Complete browser handoff

**M4 / Web / 3 points**  
Requires T32, T34  
FR-29, FR-31, FR-33, NFR-07 / I D  
Write scope `web/receiving`, `web/driving/stops`, `web/requests/receipt`

- Given Progress and settlement APIs.
- Show stop list, two-sided evidence, delivery, individual receipt and payment state.
- Scope by current grant. Enforce versions and idempotent retries for mutations. Preserve original identity, exact terms, matched authority and balanced paise.
- Mark unresolved or pending and restrict balances.
- **Pass when verified** - Execute as driver, recipient, requester and distinct payer, compare disclosure.

### T36 - Prove first shipment

**M4 / Quality / 5 points**  
Requires T35  
FR-03, FR-05, FR-19, FR-20, FR-23, FR-24, FR-25, FR-26, FR-28, FR-29, FR-31, FR-33, FR-48, AC-01, AC-08, AC-09, AC-15, NFR-04, NFR-07 / S D  
Write scope `tests/journey`

- Given Real disposable services and two browsers.
- Archive fixed farm pool and standalone business traces from entry through receipt.
- Deny unverified access and retain redacted failure evidence. Preserve original identity, exact terms, matched authority and balanced paise.
- Block on unauthorized scope or duplicate commitment.
- **Pass when verified** - Execute listed cases including noon rejection, expiry and separate payer reconstruction.

### T37 - Reopen dependent terms

**M5 / Domain / 3 points**  
Requires T36  
FR-06, FR-27, FR-30, FR-32 / D I B  
Write scope `app/changes`

- Given Revision, withdrawal, fleet change or variance.
- Invalidate stale proposals and stage confirmed amendments alongside viable originals.
- Preserve original identity, exact terms, matched authority and balanced paise. Scope by current grant. Enforce versions and idempotent retries for mutations. Use the world gate for operational writes. Preserve immutable evidence and paired resources.
- Preserve original on refusal and flag impossible commitments.
- **Pass when verified** - Race withdrawal with final reply, recheck remaining space and record affected work.

### T38 - Price linked return choices

**M5 / Planning / 3 points**  
Requires T36  
FR-15, FR-16, FR-17 / D O  
Write scope `planning/returns`

- Given Known return, expense and next job.
- Compare linked, empty and independent duties with displaced contribution.
- Preserve original identity, exact terms, matched authority and balanced paise. Check complete histories independently. Preserve all originals and report search limits.
- Reject unreachable release or displaced commitment.
- **Pass when verified** - Reproduce +300 and -50 rupees, delay and no-return controls.

### T39 - Certify timing benefit

**M5 / Planning / 5 points**  
Requires T38  
FR-07, FR-12, FR-13, FR-14 / O D  
Write scope `planning/flex`

- Given Frozen fixed alternatives including waits.
- Extend pool only with authorized shifts, verify equivalent price and minimal necessary permission set.
- Check complete histories independently. Preserve all originals and report search limits. Preserve original identity, exact terms, matched authority and balanced paise.
- Suppress attribution on incomplete proof or unequal service.
- **Pass when verified** - Replay Ravi with waiting quote, missing permission and interchangeable shifts.

### T40 - Allocate funded credits

**M5 / Domain / 3 points**  
Requires T39  
FR-14, FR-18, FR-20, FR-22, NFR-12 / D B  
Write scope `domain/pricing/rewards`

- Given Certified comparison and payer balances.
- Compute capped joint award, split by distinct payer then lot, reserve unique use.
- Preserve original identity, exact terms, matched authority and balanced paise. Use the world gate for operational writes. Preserve immutable evidence and paired resources.
- Exclude shifting contributors, reject reuse and missing headroom.
- **Pass when verified** - Test two lots one payer, uneven paise, zero funding and competing claims.

### T41 - Bind revised plans

**M5 / API / 3 points**  
Requires T37, T40  
FR-12, FR-13, FR-14, FR-15, FR-16, FR-17, FR-22, FR-27 / I D O  
Write scope `app/plans`, `app/offers`, `domain/booking/commit`

- Given A4 and A5 options with return toggle.
- Expose exact change, expiry, incremental earnings and funding through acceptance.
- Scope by current grant. Enforce versions and idempotent retries for mutations. Preserve original identity, exact terms, matched authority and balanced paise. Check complete histories independently. Preserve all originals and report search limits.
- Reissue on changed terms, never escalate after refusal.
- **Pass when verified** - Decline shift then driver, confirm unaffected service and no phantom credit.

### T42 - Compare voluntary choices

**M5 / Web / 3 points**  
Requires T41  
FR-06, FR-12, FR-13, FR-16, FR-22, FR-27 / I D  
Write scope `web/requests`, `web/offers`, `web/driving`

- Given Revised projections.
- Expose edits, withdrawal, exact alternatives, pay per leg and decline.
- Scope by current grant. Enforce versions and idempotent retries for mutations. Preserve original identity, exact terms, matched authority and balanced paise.
- Keep viable original visible after refused change.
- **Pass when verified** - Keyboard review of changed driver, expiry, waiting and funded alternatives.

### T43 - Verify counterfactuals

**M5 / Quality / 3 points**  
Requires T42  
FR-06, FR-07, FR-12, FR-13, FR-14, FR-15, FR-16, FR-17, FR-18, FR-20, FR-22, FR-27, AC-02, AC-03, AC-06, AC-07, NFR-12 / S O D  
Write scope `tests/economics`

- Given Reference morning and limiting variants.
- Retain signed terms, comparisons and independent totals.
- Deny unverified access and retain redacted failure evidence. Check complete histories independently. Preserve all originals and report search limits. Preserve original identity, exact terms, matched authority and balanced paise.
- Fail on false savings or reused rewards.
- **Pass when verified** - Run listed ACs, compare waiting result to zero and each leg to funding.

### T44 - Trace disruption

**M6 / Domain / 3 points**  
Requires T37  
FR-30, FR-32, FR-35, FR-36, FR-41 / D B I  
Write scope `domain/recovery/impact`, `app/incidents`

- Given Withdrawal, overrun, interruption or no-show.
- Open incident, traverse dependent work, alert, preserve originals and block occupied resources.
- Preserve original identity, exact terms, matched authority and balanced paise. Use the world gate for operational writes. Preserve immutable evidence and paired resources. Scope by current grant. Enforce versions and idempotent retries for mutations.
- Escalate unknown location and protect unaffected duties.
- **Pass when verified** - Add ten minutes in transit, inspect both legs and actual lateness.

### T45 - Search replacements

**M6 / Planning / 5 points**  
Requires T44, T43  
FR-35, FR-36, FR-37, FR-38, FR-39, FR-41 / O D I  
Write scope `planning/recovery`, `app/replan`

- Given Impact set, old duties and fresh cutoffs.
- Rank available standby, replacements, separate lots and later offers by approved urgency.
- Check complete histories independently. Preserve all originals and report search limits. Preserve original identity, exact terms, matched authority and balanced paise. Scope by current grant. Enforce versions and idempotent retries for mutations.
- Expose gaps and per-original failure, preserve original scoring.
- **Pass when verified** - Try no vehicle, late consent and 1450 quote against 1200 without dealer funds.

### T46 - Exchange duties safely

**M6 / Domain / 5 points**  
Requires T45  
FR-27, FR-38, FR-39, FR-40, FR-41 / D I B  
Write scope `domain/recovery/transfer`, `app/disposition`, `domain/booking/commit`

- Given Accepted replacement and custody facts.
- Implement assignments, synchronized transfer, return, clearance, resume and disposition.
- Preserve original identity, exact terms, matched authority and balanced paise. Scope by current grant. Enforce versions and idempotent retries for mutations. Use the world gate for operational writes. Preserve immutable evidence and paired resources.
- Retain old holder and protection until matched transfer, escalate failed handoff.
- **Pass when verified** - Reject transfer after driver signs, then acknowledge one lot and inspect remaining return.

### T47 - Resolve contested work

**M6 / API / 3 points**  
Requires T44  
FR-30, FR-31, FR-33, NFR-11 / D B I  
Write scope `app/disputes`, `domain/settlement`

- Given Discrepancy or interrupted earnings.
- Open dispute and issue linked agreed adjustments with new receipts.
- Preserve original identity, exact terms, matched authority and balanced paise. Use the world gate for operational writes. Preserve immutable evidence and paired resources. Scope by current grant. Enforce versions and idempotent retries for mutations.
- Keep contested amounts unresolved absent agreement.
- **Pass when verified** - Short lot, refused excess, partial prior posting and attempted duplicate reversal.

### T48 - Run disruption desk

**M6 / Web / 3 points**  
Requires T46, T47  
FR-30, FR-32, FR-35, FR-36, FR-38, FR-39, FR-40, FR-41 / I D  
Write scope `web/coordination`, `web/receiving`, `web/driving`, `web/requests`

- Given Incidents and settlement views.
- Expose alerts, replan, replacement terms, holder, transfer and dispute controls.
- Scope by current grant. Enforce versions and idempotent retries for mutations. Preserve original identity, exact terms, matched authority and balanced paise.
- Display failure and unresolved status per original.
- **Pass when verified** - Walk successful, failed and interrupted branches across roles.

### T49 - Audit disruption branches

**M6 / Quality / 5 points**  
Requires T48  
FR-27, FR-29, FR-30, FR-31, FR-32, FR-33, FR-35, FR-36, FR-37, FR-38, FR-39, FR-40, FR-41, AC-05, AC-10, AC-11, AC-12, AC-13, NFR-11 / D S  
Write scope `tests/recovery`

- Given Morning and next-day cases.
- Trace original request through obligations, custody and outcome.
- Preserve original identity, exact terms, matched authority and balanced paise. Deny unverified access and retain redacted failure evidence.
- Fail on dropped impact or recreated demand.
- **Pass when verified** - Run listed cases plus transfer refusal, verify gap, elapsed time and actual deadline flags.

### T50 - Isolate event streams

**M7 / Evaluation / 3 points**  
Requires T15, T24  
FR-43, FR-46, FR-47, NFR-10 / O B I  
Write scope `evaluation/clock`, `app/scenarios`

- Given Versioned packages and evaluator identity.
- Implement scenario create/read, virtual clock, ordered reveals and keyed draws.
- Check complete histories independently. Preserve all originals and report search limits. Use the world gate for operational writes. Preserve immutable evidence and paired resources. Scope by current grant. Enforce versions and idempotent retries for mutations.
- Reject oversized content, hidden facts and writes to LIVE.
- **Pass when verified** - Re-key and perturb later arrivals, verify identical early snapshots.

### T51 - Implement native controls

**M7 / Planning / 3 points**  
Requires T27, T50  
FR-43, FR-44, FR-46 / O  
Write scope `evaluation/policies`

- Given Visible snapshots and response draws.
- Build A1, labelled A2 proxy and restart with contact effort.
- Check complete histories independently. Preserve all originals and report search limits.
- Retry timely alternatives on refusal without foreknowledge.
- **Pass when verified** - Compare receipt order, insertion ties and restart contacts by hand.

### T52 - Encode common choices

**M7 / Planning / 5 points**  
Requires T27  
FR-43, FR-50 / O  
Write scope `planning/qubo`

- Given Bounded complete options and conflicts.
- Build dimod objective, slack, penalties, precision guard and dwave-samplers decode.
- Check complete histories independently. Preserve all originals and report search limits.
- Record unsupported or invalid samples without substitution.
- **Pass when verified** - Enumerate tiny energy ordering, overflow and cumulative-duty counterexample.

### T53 - Compare identical snapshots

**M7 / Evaluation / 3 points**  
Requires T52, T51, T43  
FR-43, FR-44, FR-50 / O I  
Write scope `evaluation/trials`

- Given A3 pool and frozen solver versions.
- Add GREEDY_POOL, sequential CP-SAT and classical annealing with equal build charges.
- Check complete histories independently. Preserve all originals and report search limits. Scope by current grant. Enforce versions and idempotent retries for mutations.
- Reject illegal pairs and retain failed, timed or unsupported trials.
- **Pass when verified** - Assert identical pool hashes and budgets, compare tiny result to oracle.

### T54 - Drive full policies

**M7 / Evaluation / 5 points**  
Requires T49, T53  
FR-43, FR-44, FR-45, FR-46, FR-47, FR-50 / O B I  
Write scope `evaluation/replay`, `app/runs`

- Given SimPy events and shared commands.
- Implement run, job and event APIs, A1-A5 variants, response sweep, recovery and return controls.
- Check complete histories independently. Preserve all originals and report search limits. Use the world gate for operational writes. Preserve immutable evidence and paired resources. Scope by current grant. Enforce versions and idempotent retries for mutations.
- Revalidate after virtual latency, retain aborts and intervening events.
- **Pass when verified** - Replay refusal, sparse and bulky cases at five willingness settings, inspect eligibility.

### T55 - Score original cohorts

**M7 / Evaluation / 3 points**  
Requires T54  
FR-43, FR-44, FR-45, FR-46, FR-47, FR-50, NFR-10 / O  
Write scope `evaluation/metrics`

- Given Frozen streams and terminal events.
- Implement every PRD section 13 metric, matched attribution, source labels and manifests.
- Check complete histories independently. Preserve all originals and report search limits.
- Mark undefined or incomparable values unavailable, keep failed trials.
- **Pass when verified** - Hand-score partial delivery, unequal coverage, zero hours and empty kilometres.

### T56 - Expose evaluator console

**M7 / Web / 3 points**  
Requires T55  
FR-43, FR-44, FR-45, FR-46, FR-47, FR-50, NFR-02 / I O  
Write scope `web/replay`

- Given Scenario and result APIs.
- Edit inputs, plot labelled curves, timeline, stop loads, schematic and witnesses.
- Scope by current grant. Enforce versions and idempotent retries for mutations. Check complete histories independently. Preserve all originals and report search limits.
- Show missing values, limitations and budget exhaustion in text.
- **Pass when verified** - Change willingness and availability, inspect realized agreements and failed trial.

### T57 - Audit comparison integrity

**M7 / Quality / 5 points**  
Requires T56  
FR-43, FR-44, FR-45, FR-46, FR-47, FR-50, AC-14, NFR-10 / O S  
Write scope `tests/replay`

- Given Small common and stressed instances.
- Archive normalized traces, matched denominators and solver reports.
- Check complete histories independently. Preserve all originals and report search limits. Deny unverified access and retain redacted failure evidence.
- Block comparison claim without three valid common methods.
- **Pass when verified** - Check three fixed-work repeats, ten seeded trials and separate timed results.

### T58 - Constrain optional assistance

**M8 / API / 3 points**  
Requires T36  
FR-03, FR-19, FR-48, NFR-03, NFR-07 / I S  
Write scope `infra/ollama`, `app/assistant`, `web/help`

- Given Redacted text and authorized evidence.
- Implement four intents and deterministic manual equivalents behind disabled flag.
- Scope by current grant. Enforce versions and idempotent retries for mutations. Deny unverified access and retain redacted failure evidence.
- Clarify unsupported facts, disable on overload or four-second timeout.
- **Pass when verified** - Inject invented price, mixed units and revoked reference, verify zero mutations.

### T59 - Review comprehension

**M8 / Quality / 3 points**  
Requires T49, T58  
NFR-01, NFR-02, NFR-03, NFR-09 / S I  
Write scope `tests/usability`

- Given Participant screens and help.
- Record keyboard, non-colour, read-back and charge explanation observations.
- Deny unverified access and retain redacted failure evidence. Scope by current grant. Enforce versions and idempotent retries for mutations.
- Mark absent speakers or participants untested.
- **Pass when verified** - Separate arithmetic from first-use errors, assistance and representative explanation.

### T60 - Stress release safeguards

**M8 / Quality / 5 points**  
Requires T57, T58  
NFR-04, NFR-06, NFR-07, NFR-08, NFR-11, NFR-12 / S B  
Write scope `tests/integrity`

- Given All roles, environments and fixtures.
- Capture race counts, authorization denials, reconstructed journals and histories.
- Deny unverified access and retain redacted failure evidence. Use the world gate for operational writes. Preserve immutable evidence and paired resources.
- Block on any leakage, stale write or unexplained paise.
- **Pass when verified** - Execute security thresholds, grant races and evidence matrix across all 15 cases.

### T61 - Measure bounded host

**M8 / Platform / 3 points**  
Requires T57, T58  
NFR-05, NFR-10 / A S O  
Write scope `deploy`, `tests/performance`

- Given Locked release image and reference day.
- Serve built UI same origin and record cold, warm p95, memory and compute isolation.
- Isolate profiles and clocks. Only committed state is authoritative. Deny unverified access and retain redacted failure evidence. Check complete histories independently. Preserve all originals and report search limits.
- Report misses and kill stale workers without extending budget.
- **Pass when verified** - Run 20 changes, crash, restart and interrupt benchmark for interactive work.

### T62 - Rehearse disconnected restore

**M8 / Platform / 3 points**  
Requires T61, T60, T59  
NFR-09, NFR-11 / A S  
Write scope `deploy`, `docs/demo`

- Given Verified build, assets and fixture hashes.
- Package images, dependencies, schematic, checksums and backup procedure.
- Isolate profiles and clocks. Only committed state is authoritative. Deny unverified access and retain redacted failure evidence.
- Refuse bad digest, missing duration, credential reuse or seed overwrite.
- **Pass when verified** - Restore on clean matching host offline with pulls disabled and no model, repeat journey, failure and replay.

### T63 - Prove complete prototype

**M8 / Quality / 5 points**  
Requires T62  
NFR-01, NFR-02, NFR-03, NFR-04, NFR-05, NFR-06, NFR-07, NFR-08, NFR-09, NFR-10, NFR-11, NFR-12 / S A O D  
Write scope `tests/release`, `docs/demo`

- Given Fresh restored candidate and evidence bundle.
- Re-run all mandatory row tests, AC-01 through AC-15 and Phase 5 probes with positive and limiting outcomes.
- Deny unverified access and retain redacted failure evidence. Isolate profiles and clocks. Only committed state is authoritative. Check complete histories independently. Preserve all originals and report search limits. Preserve original identity, exact terms, matched authority and balanced paise.
- Block missing mandatory demo or correctness failure, label untested human checks and missed targets.
- **Pass when verified** - Compare expected and actual for each case, retain exceptions, hashes and repeat instructions for Phase 8.
