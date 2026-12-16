# SanjhaFera | PostgreSQL specification
Phase 4 · Revision 1.2 · Physical design only · No migrations executed

## Relationships

```mermaid
erDiagram
    PARTY ||--o{ SHIPMENT : requests
    SHIPMENT ||--|{ REVISION : preserves
    PLAN ||--|{ PLAN_LOT : carries
    REVISION ||--o{ PLAN_LOT : identifies
    PLAN ||--|{ LEG : contains
    LEG ||--|{ STOP : orders
    PLAN ||--o{ OFFER : prices
    OFFER ||--|{ OBLIGATION : requires
    OBLIGATION ||--o| REPLY : receives
    OFFER ||--o| BOOKING : confirms
    BOOKING ||--|{ RESERVATION : protects
    BOOKING ||--o{ HANDOFF : records
    SHIPMENT ||--o{ HANDOFF : traces
    INCIDENT ||--|{ IMPACT : affects
    SHIPMENT ||--o{ IMPACT : retains
    SCENARIO ||--o{ RUN : drives
    RUN ||--o{ OUTCOME : scores
```

## Schema notation

Each row names one table. All tables include id UUID primary key, created_at timestamptz, version bigint default 1 positive. Mutable rows use optimistic version checks. Except world itself, every operational table also has world UUID referencing world.id, UNIQUE(world,id). Every @target is a UUID foreign key with matching world where applicable. Foreign keys restrict deletion. Evaluation records reference database-local run IDs. Only ? permits null. Unmarked fields are text. T timestamptz, I integer, N bigint, B boolean, J jsonb validated against versioned contracts, D date. U denotes additional unique keys scoped by world where applicable. Instant timestamps in UTC, display with world zone. Integer paise, gross grams, space units, metres and seconds. Use numeric intermediates for products. JSON is immutable evidence or validated configuration. Do not query JSON to enforce uniqueness.

### Identity, geography and supply

| Table | Columns and keys |
|---|---|
| world | kind LIVE, SIMULATION or BENCHMARK, zone, clock:T, corridor_version, run:@run? U(run) |
| party | display_name, contact_ciphertext?, roles:J, active:B |
| account | party:@party, login, password_hash, disabled:B U(login) |
| session | account:@account, token_hash, expires:T, revoked:T? U(token_hash) |
| delegation | principal:@party, agent:@party, shipment:@shipment?, actions:J, valid_from:T, until:T, revoked:T?, evidence:J |
| place | code, name, latitude:numeric(9,6)?, longitude:numeric(9,6)?, restrictions:J U(code) |
| edge | origin:@place, destination:@place, matrix_version, metres:N, seconds:I, buffers:J U(origin,destination,matrix_version) |
| profile | code, revision:I, packaging:J, stacking:J, compatible:J, subsequent_use:J U(code,revision) |
| vehicle | owner:@party, code, payload:N, space:N, capabilities:J U(code) |
| availability | operator:@party, vehicle:@vehicle, base:@place, starts:T, ends:T, minimum:N, duties:J, expenses:J, state |
| commitment | operator:@party?, vehicle:@vehicle?, starts:T, ends:T, origin:@place, destination:@place, contribution:N?, kind, state |

### Demand and planning

| Table | Columns and keys |
|---|---|
| shipment | requester:@party, received:T, state, original:@revision?, current:@revision?, pending:@revision?, disposition? |
| revision | shipment:@shipment, seq:I, payer:@party, releaser:@party, recipient:@party, contact:@party, origin:@place, destination:@place, profile:@profile, gross:N, space:N, package:J, handling:J, share:B, ready:T, pref_from:T, pref_to:T, latest:T, due:T, decide:T, onboard:I?, ceiling:N?, readback:J, release:J U(shipment,seq) |
| quote | revision:@revision, kind, source, amount:N?, visible:T, until:T?, comparable:B, basis:J |
| job | kind, state, snapshot:J, input_hash, budget_ms:I, lease_until:T?, owner:@party, result:J?, error? |
| plan | job:@job, method, state, comparison:@plan?, snapshot_hash, assumptions:J, objective:J, check_result:J, search_status |
| duty | plan:@plan, availability:@availability, starts:T, ends:T, pay:N, costs:J, displaced:N? |
| leg | duty:@duty, seq:I, direction, common:N, pay:N, allocation:J U(duty,seq) |
| stop | leg:@leg, seq:I, place:@place, arrive:T, start_at:T, finish:T, kind, incoming_metres:N, incoming_seconds:N U(leg,seq) |
| plan_lot | plan:@plan, revision:@revision, pickup:@stop, dropoff:@stop, shifted_seconds:I, measure:J U(plan,revision) |
| movement | duty:@duty, seq:I, origin:@place, destination:@place, starts:T, ends:T, metres:N, onboard:J, direction U(duty,seq) |

### Agreement and financial records

| Table | Columns and keys |
|---|---|
| offer | plan:@plan, family:uuid, seq:I, previous:@offer?, expires:T, state, terms:J, digest, replaces:@booking? U(family,seq) |
| obligation | offer:@offer, principal:@party, role, scope_key, digest, disclosed:J, prior:@obligation? U(offer,principal,role,scope_key) |
| reply | obligation:@obligation, actor:@party, delegation:@delegation?, decision, received:T, digest, evidence:J U(obligation) |
| fund | provider:@party, limit_paise:N, conditions:J, valid_until:T, evidence:J |
| component | offer:@offer, leg:@leg, revision:@revision?, stop:@stop?, payer:@party?, beneficiary:@party?, fund:@fund?, kind, amount:N, basis:J, allocation_key U(offer,allocation_key) |
| booking | offer:@offer, confirmed:T, state, ended:T? U(offer) |
| draw | fund:@fund, offer:@offer, booking:@booking?, leg:@leg, amount:N, expires:T, state U(fund,offer,leg) |
| assignment | booking:@booking, shipment:@shipment, revision:@revision, active:B U(booking,shipment) |
| reservation | offer:@offer?, expires:T?, state, booking:@booking?, commitment:@commitment?, operator:@party?, vehicle:@vehicle?, span:tstzrange, active:B |
| receipt | assignment:@assignment, seq:I, calculation:J, final_paise:N, issued:T U(assignment,seq) |
| payment | assignment:@assignment, reference, amount:N, state, evidence:J U(reference) |
| dispute | shipment:@shipment, payment:@payment?, opened_by:@party, amount:N?, evidence:J, state, resolution:J? |

### Execution and platform

| Table | Columns and keys |
|---|---|
| handoff | booking:@booking, shipment:@shipment, seq:I, kind, place:@place, giver:@party, receiver:@party, gross:N, condition, actual:T, discrepancy:J, evidence:J, prior:@handoff? U(shipment,seq) |
| incident | booking:@booking, reporter:@party, kind, reported:T, place:@place?, evidence:J, state |
| impact | incident:@incident, shipment:@shipment, slack_seconds:I, holder:@party?, state, disposition:J? U(incident,shipment) |
| attempt | incident:@incident, job:@job, offer:@offer?, result, reason?, added_paise:N?, payer:@party?, at:T |
| outbox | party:@party, event_key, channel, payload:J, due:T, state, attempts:I, next_try:T?, ack_at:T? U(party,event_key,channel) |
| audit | actor:@party?, subject_type, subject_id:uuid, action, occurred:T, correlation:uuid, before_hash?, after_hash?, evidence:J |
| retry | actor:@party, operation, key, request_hash, http_status:I, response:J, until:T U(actor,operation,key) |

### Evaluation, outside operational world

| Table | Columns and keys |
|---|---|
| evaluator | login, password_hash, disabled:B U(login) |
| scenario | family:uuid, seq:I, author:@evaluator, day:D, source, schema_version:I, config:J, hash U(family,seq) |
| run | scenario:@scenario, method, policy, seed:N, environment:J, conditions:J, state, elapsed_ms:N?, status:J  |
| event | run:@run, seq:N, reveal:T, effective:T, kind, target, payload:J, source U(run,seq) |
| outcome | run:@run, original_key, category, actual:J, flags:J U(run,original_key) |
| metric | run:@run, name, cohort, numerator:numeric?, denominator:numeric?, value:numeric?, reason?, source U(run,name,cohort) |

### Revision 1.1 financial and custody records

| Table | Columns and keys |
|---|---|
| availability_snapshot | availability:@availability, captured:T, source_version:N, facts:J, hash U(availability,source_version) |
| config_version | kind, code, seq:I, values:J, hash U(kind,code,seq) |
| journey | booking:@booking, duty:@duty, state, actual_start:T?, actual_end:T? U(booking,duty) |
| cargo_lot | shipment:@shipment U(shipment), holder:@party, place:@place, observed:T, condition, state, last_handoff:@handoff? |
| recovery_assignment | impact:@impact, booking:@booking, driver:@party, lot:@cargo_lot, state, transfer:@handoff? U(impact,booking,lot) |
| funding_event | draw:@draw, seq:I, kind, amount:N, occurred:T, prior:@funding_event?, reference U(reference) U(draw,seq) |
| settlement | booking:@booking, leg:@leg, state, currency U(booking,leg) |
| journal | settlement:@settlement, kind, reference, reversal_of:@journal?, evidence:J, occurred:T U(reference) |
| journal_line | journal:@journal, seq:I, account, party:@party?, assignment:@assignment?, side, amount:N U(journal,seq) |
| opportunity | operator:@party, service_day:D, job_key, evidence_class, contribution:N?, basis:J U(operator,service_day,job_key) |

Each job snapshot pins immutable config_version references for locations, travel, vehicle, cargo and policy via a job_config join (job:@job, config:@config_version U(job,config)). Lock and compare current revisions at confirmation. One lot per original. CollectionRecord, DeliveryRecord and CustodyTransfer are filtered handoff types. CustodyIncident is an incident with impact rows. Insert transfer and update holder under the lot lock only if evidence matches the prior holder. An accepted recovery assignment alone cannot change holder. Preserve last confirmed place and observation time even if current location becomes unknown.

Require currency INR, journal sides DEBIT or CREDIT and positive paise. A deferred constraint trigger requires at least two lines and equal totals in each journal at commit. Unique non-null reversal_of for full corrections. Lock settlement, source journal and payment before adjustments. Bound cumulative refunds by acknowledged amount less prior refunds. Reconcile all parties to agreed terms and post evidence with audit in one transaction. Reject update or delete on journals, lines, handoffs, funding events and audit for runtime roles.

### Isolation and temporary reservations

Use separate LIVE, SIMULATION and BENCHMARK databases, with distinct non-owner roles. Revoke PUBLIC database CONNECT, grant each role its own database only. No cross-database extensions, role inheritance or shared reset credential. Enforce database-specific constant world.kind check. LIVE requires null run, other worlds require a local run. Evaluation-only tables are inaccessible in LIVE. Provision database-local evaluator identities and sessions before creating scenarios, independently of run worlds. Evaluation session table uses evaluator:@evaluator, token_hash U(token_hash), expires:T and revoked:T?. After run creation seed fictional actors within its world. Reset may retire one inactive evaluation run only. Retain immutable evidence. An administrative restore targets a fresh isolated database.

Reservation owner is exactly one of offer (PROVISIONAL, expiry required), booking (CONFIRMED) or fixed commitment (CONFIRMED). RELEASED and EXPIRED are inactive. Under the same resource locks expire overdue rows before checking conflicts, including on scheduler failure. Both active kinds participate in the exclusion constraints. Promote by swapping owner and state in the final transaction. Lock every relevant operator and vehicle, including adjacent transitions and existing fixed commitments.

Lock fund rows in stable order for hold, confirmation, consumption, release and reversal. Available = authorized limit less outstanding holds less net consumed. Require positive amounts and nonnegative balances after every event. A consumption decreases held and increases consumed equally. Release or expire only unused amounts. Reversals link to a prior consumption and cannot exceed its remaining value. Expired authorization cannot be reused. Provisional draws have no booking until promoted. At confirmation require funding valid through its required earning event or secured irrevocably. Never expire protected confirmed funding before its conditions resolve. Append event and outbox atomically. Use unique references on retries. Expiry workers and final responders take identical locks.

## Integrity and access paths

- Defer circular shipment pointers until transaction end. Permit no original only during draft or cancellation before verification. Store incomplete facts in a separate draft table with shipment:@shipment U(shipment), payload:J and owner:@party. Enforce pointer ownership by composite key (shipment,id) on revision. Original remains immutable after verification.
- Check positive capacity, gross request, space, budget and onboard bounds. Quantities observed, distances, expenses, fares and durations ≥ 0. Signed components only for specified adjustments. Check ready ≤ pref_from ≤ pref_to ≤ latest ≤ due, decide < due and original decision cutoff strictly before each offered initial pickup. For recovery compare fresh cutoff to new dispatch, never to past pickup. Check arrival ≤ start ≤ finish, every duty start < end. Lifecycle text checks follow DOMAIN_DESIGN. Other finite states follow API_SPEC. References across duty, leg, lot and offer must share the plan.
- Partial unique active assignment per (world,shipment). Each reservation has exactly one owner reference and exactly one resource. Require nonempty finite half-open [start,end) spans. With btree_gist install separate partial GiST exclusions for active rows on world equality, resource equality and span overlap for operator and vehicle. Materialize declared fixed jobs in the same reservation table. Separate rows for both resources. Check travel between adjacent commitments in application.
- Index every referencing FK with world prefix for scoped tables. Add shipment(state,received), revision(decide,due), availability(starts,ends), offer(state,expires), obligation(principal,offer), outbox(state,next_try), job(state,lease_until), audit(subject_type,subject_id,occurred), event(run,reveal,seq), handoff(shipment,actual) and impact(incident,state). Use partial indexes for live queues.
- Append-only revisions, replies, receipts, ledger lines, evidence and audit. Booking owns assignments and reservations. Pricing owns components and draws. Fleet owns fixed commitments. Execution owns custody and payments. Evaluation alone writes run records. Prevent ordinary service roles from modifying frozen evidence. Protect the original cohort outside solver access.

### Enumerations and additional constraints

Availability uses AVAILABLE, WITHDRAWN, with RESERVED and ACTIVE derived from reservations. Commitment kind FIXED or OPPORTUNITY, state DECLARED or RELEASED. Draw state HELD, CONSUMED, RELEASED, EXPIRED or REVERSED with partial balances derived from events. Dispute OPEN, REFERRED or RESOLVED. Incident and impact OPEN, SEARCHING, RECOVERED, FAILED or ESCALATED. Outbox PENDING, SENT, ACKNOWLEDGED or UNREACHABLE. Run and job share queue states including TIMED_OUT. Outcome categories ON_TIME, LATE, PARTIAL, CANCELLED, UNSERVED or UNRESOLVED. Audit service actions require an identified service in evidence when actor is absent.

Store stop-level loading and unloading via plan_lot references. Duty and leg are mandatory parents of stops, so PLAN to LEG in the diagram is transitive. Restrict each plan to one revision per original by validating the joined shipment set. Commitment requires at least one resource. Permit multiple partial acknowledgements with distinct unique references, bounded by the outstanding balance under lock. Preserve dispute history independently.

## Atomic operations

1. After acquiring the writer gate intake locks shipment, creates revision and invalidates affected open offers in one transaction. Issue stores immutable plan, ledger, obligations and notification together. Search never holds database locks.
2. Under the writer gate on reply claim retry key, lock offer family, then affected shipments, operators, vehicles and funding rows in stable ID order. Use the exclusive writer protocol below. Check world, current versions, delegated authority and database wall clock after waiting. Record one reply. If complete, rerun validation, check funding totals under locks, recheck expiry immediately before transition, swap superseded reservations, write assignments, draws, confirmation, audit and outbox atomically. Use serializable isolation for finalization. Retry serialization failures at most twice with a fresh clock. Conflicts return 409 and leave no partial booking.
3. Disruption locks dependent group, appends impact, preserves actual custody and writes alert and search job before commit. Recovery finalization uses the same booking operation. Handoffs lock shipment and match prior holder. Payment acknowledgement locks assignment and unique reference. Duplicate retries return stored response.
4. Database enforces uniqueness, range conflicts, structural checks and foreign keys. Domain validation enforces compatibility, consent completeness, funding sums, authority, actual stop order and legitimate transitions. Audit sensitive rejection attempts separately after rollback. Never deliver external notifications inside the transaction.

Retention and recovery follow SECURITY_AND_TESTING.md.

## Writer protocol

At prototype scale, serialize operational mutations per world. Begin SERIALIZABLE and first increment world.version returning its row as an exclusive gate. If-Match uses entity versions. All writers including expiry, grants, fleet, fixed work, funding, incidents and configuration follow this convention. Retry serialization failure or deadlock from BEGIN with a fresh snapshot at most twice within deadline. Exhausted contention returns 503, business conflicts 409. Within gate lock retry, family, shipment, operator, vehicle, fund, lot, settlement and journal in that order, stable IDs per class. Recheck grant, clock, versions, dependent replies and validity at final transition. Only successful commit makes it effective. Due expiry or rejection audit survives separately when a command rolls back. Never run search or network calls inside.

Derive reservation.active exactly from PROVISIONAL or CONFIRMED. Deferred checks require both matching resource rows per duty or hold and all declared resources for fixed work. Skip overlapping revision holds and exchange directly at acceptance. Disable replaced rows before successors in the same transaction. Enforce assignment revision belongs to shipment and plan, handoff to assigned lot, leg and components to offer plan. Freeze terms and components even when state changes.

## Additional relations

Same notation and world rules. Last three relations are evaluation-only outside run worlds.

| Relation | Fields and constraints |
|---|---|
| case_access | shipment:@shipment, coordinator:@party, actions:J, until:T, revoked:T?, evidence:J. Seed or requester grant |
| revision_details | revision:@revision U(revision), receiving:J, cutoff_event, unit_basis:J, shift_permission:J, confirmation:J. Immutable |
| replacement | offer:@offer, assignment:@assignment, cutoff:T, agreement:J U(offer,assignment). Include every predecessor, replaces identifies primary |
| evidence_request | kind, target:uuid, digest, facts:J, valid_until:T, state OPEN, USED or VOID. Check typed membership on command |
| attestation | request:@evidence_request, principal:@party, role, actor:@party, delegation:@delegation?, evidence:J, at:T U(request,principal,role) |
| actual_movement | journey:@journey, seq:I, origin:@place, destination:@place, starts:T, ends:T, metres:N, onboard:J U(journey,seq). Keep movement for plans |
| posting_key | reference U(reference), digest, payment:@payment?, journal:@journal?, obligation_key U(obligation_key). Unique non-null journal and payment. Derive obligation key from earned component or matched instalment evidence independently of client reference |
| reward_use | comparison_hash U(comparison_hash), booking:@booking, basis:J. Carry unchanged entitlement by reference on replacement |
| delivery_attempt | outbox:@outbox, seq:I, at:T, result, evidence:J U(outbox,seq) |
| evaluation_job | evaluator:@evaluator, state, lease_generation:N, lease_until:T?, deadline:T, manifest:J, result:J?. Add parent:@evaluation_job to run |
| evaluation_retry | evaluator:@evaluator, operation, key, request_hash, response:J?, status:I U(evaluator,operation,key) |
| evaluation_audit | evaluator:@evaluator?, service?, action, target:uuid, occurred:T, evidence:J |

Add lease_generation:N and deadline:T to job, last_seen:T to both session types. Complete only current RUNNING generation before deadline by conditional update. Serialize evaluation commands on evaluator then parent job then run before any world gate. Scope changes and logout use corresponding locks. Retry response may be nulled after retention, keep key and digest tombstone through dataset retirement. Add client_request_id:uuid to shipment U(requester,client_request_id).

Journal insertion and line changes both require deferred balance and component reconciliation. Seal posted journals at commit against later inserts. Consume matched evidence once with posting_key. Attestations, actual movements, communication attempts and evaluation audit are append-only. Immutable offer terms retain role projections, cutoffs and predecessor scope.

## Lifecycle linkage

Store required availability, duty, stage and commitment revisions in job.snapshot. Add source_availability:@availability? to commitment for atomic replacement of declared fixed jobs. Store journey-specific observations in actual_movement and immutable audit events. Record deadline, notification status, effective terms and claim evidence in impact disposition and audit. The latest issued receipt is a projection over posted events. Never alter prior versions. Link each retry and evidence request to the server-selected world. Keep the confirmed original revision immutable even after closing.
