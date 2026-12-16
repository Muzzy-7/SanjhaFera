# SanjhaFera | Commitments, money and custody
Phase 4 · Revision 1.2 · Domain authority · Companion to ARCHITECTURE.md

A shipment identifies one original lot throughout its life. A journey occupies one operator and one vehicle from preparation through required finish. A leg groups related stops and charges. A segment connects consecutive stops. A booking commits the mutually dependent parts of an offered plan. Group together any lots sharing capacity, prices, funding or timing that cannot stand independently. A later addition to a booked vehicle is a revision.

## Transition contract

Each row requires current authority, expected version and correct clock. An invalid action leaves state unchanged and returns the reason. A separately recorded disruption or expiry survives a rejected action. Append actor, time, terms and notification attempts. State names in capitals are wire values.

| Object and transition | Trigger, permitted actor and guard | Effect or failure |
|---|---|---|
| Shipment DRAFT → REQUESTED | Requester or authorized delegate verifies complete read-back and release evidence | Freeze original revision and cutoff. Reject contradictions |
| REQUESTED → PROPOSED → AWAITING | Planner validates candidate, coordinator or system issues terms | Candidate alone reserves nothing. Incomplete pricing blocks issue |
| AWAITING or PROPOSED → REQUESTED | Refusal, supersession, edit or expiry while eligible | Invalidate dependent terms, preserve priority and seek alternatives |
| Uncommitted → CANCELLED or UNSERVED | Authorized withdrawal or system decision cutoff without agreement | Notify with reason. A driver refusal alone never cancels demand |
| Fleet AVAILABLE → RESERVED → ACTIVE → AVAILABLE | Atomic confirmation, operator starts, final duty ends | Derived per interval. Declared unavailability blocks new work. Conflict with existing work opens incident |
| Candidate GENERATED → VALID or REJECTED → archived evidence | Validator and finance check complete itinerary | Only VALID can support an offer. Stale input requires new candidate |
| Offer OPEN → optional PARTIAL → ACCEPTED → CONFIRMED | Each required participant explicitly accepts same effective terms before expiry | Final decision and confirmation share one transaction. ACCEPTED is transient. Roll back last decision on conflict |
| Offer OPEN or PARTIAL → DECLINED, EXPIRED or SUPERSEDED | Required refusal, clock reaching expiry or material revision | Stop all further decisions. Reissue viable subset separately |
| Decision PENDING → ACCEPT or DECLINE | Named principal or scoped delegate responds for a required role | One final reply per obligation. Later withdrawal is a separate event |
| AWAITING → CONFIRMED | Booking transaction succeeds | Bind revision, reserve resources and funds, notify each party |
| Booking CONFIRMED → ACTIVE → COMPLETE | Driver starts then finishes duties with terminal lot dispositions | Keep payment and dispute independent. Record empty movement |
| CONFIRMED → COLLECTED → DELIVERED → CLOSED | Driver and releaser agree pickup, recipient acknowledges handoff, coordinator verifies disposition | Keep actual quantity, shortages, condition and receipt. Partial delivery remains flagged |
| Booking CONFIRMED or ACTIVE → DISRUPTED | Operator, contact or scheduler reports withdrawal, credible impossibility or missed latest arrival without contact | Affected shipments enter RECOVERY. Keep viable work and occupied resources protected |
| RECOVERY → CONFIRMED (uncollected) or COLLECTED (after transfer) | Authorized replacement accepted and feasible | Atomically replace affected assignments. Loaded goods require acknowledged transfer |
| RECOVERY → FAILED or CANCELLED | Options exhausted or shipper withdraws, with known disposition | Record reason, original outcome and outstanding liabilities. Unknown custody stays RECOVERY |
| Booking → REPLACED or CANCELLED | Accepted substitute takes effect or entire work is impossible | Release only superseded commitments. Retain unaffected intervals and related audit |
| Payment PENDING → ACKNOWLEDGED or DISPUTED → RESOLVED | Authorized payer and payee evidence or dispute agreement | No debit. External referral stays visible until disposition |

A confirmed request edit creates a pending revision alongside the active one. Never overwrite the active booking during negotiation. A refusal of a revised offer preserves viable original terms. A missed decision yields UNSERVED for ordinary demand. After disruption use a new explicit recovery response deadline bounded by dispatch, preserving the original decision record. A late alternative requires separate revised consent and retains original lateness.

**Consent.** Collect requester authority, one payer per shipment, release confirmation, recipient commitments where applicable, each driver's agreement and each funding obligation. Bind each to a hash of the exact disclosed terms, role and principal. A new version needs fresh affected decisions for price, pay, time, duty, driver, location, cargo, itinerary affecting work, receipt commitment or cancellation terms. Carry forward only identical unaffected obligations with linked evidence and valid authority. A coordinator cannot supply unrelated consent. A new driver always signs. Use the decision clock rules below. Equality expires a response.

## Financial contract

Use integer paise throughout. For an allocation of A paise and integer weights w, divide A × w by the sum of weights using integer quotient and remainder. Scale capacity ratios to common integer weights using max(gross × usable space, occupied space × payload). Use arbitrary precision products and cross multiplication for comparisons. Never round a floating point currency value. For any allocation floor each exact share, then assign remaining paise by descending fractional remainder, earliest original receipt and stable shipment ID. Apply to absolute credits before restoring sign. Recheck all ceilings after rounding. No negative net fare under the prototype policy.

1. Establish contracted leg pay including agreed empty positioning. Separate attributed handling, detours and shared service fees from common freight. Record beneficiary and basis once. Driver expenses are used to estimate contribution and never charged again if already included.
2. Use agreed segment charges summing to common freight. Otherwise distribute common freight among loaded segments by distance. Zero total loaded distance requires explicit allocation. For onboard lot i let mᵢ = max(gross mass/payload, reserved space/usable space). Allocate each segment by mᵢ divided by the sum of onboard measures. Both physical totals must fit separately.
3. Add attributed items once, then agreed fees. Show verified solo, available pooled and estimated alternatives separately. Enforce the lesser applicable verified solo and agreed payer ceilings. Missing comparisons remain unavailable.
4. Ordinary split is default. For the experiment cap one joint reward at floor(positive equivalent pre-reward reduction / 10). Require verified comparable pricing and necessary shifts. Remove each shift permission and retest equivalent improvement. If necessity is ambiguous or search incomplete, withhold reward pending evidence. For interchangeable groups choose one verified minimal set with stable ID tie-break. Credit distinct necessary shifting payers equally.
5. Contributing non-shifters must consent. Their headroom is the minimum of ordinary saving, remaining applicable ceiling and authorized contribution, floored at zero. Allocate proportionally to headroom. Limit pool to committed headroom and to a size allowing equal credits without negative fares. Reissue changed terms after funding refusal. Never escalate after refusal or reuse a saving.
6. For each leg and dependent group require final charges plus committed external support = driver pay plus other agreed costs. Verify conditions and reserve funding once. A contingent guarantee protects lost return income only if sufficient and committed, and is drawn only on its stated trigger. Separate leg funds stay separate.
7. Receipt preserves version, common amount, aggregate denominator, own measures and segments, own extras, adjustments, source categories, final charge, comparison quality, booked-capacity basis, dispute and payment status. Never expose private peer terms. Record cancellation compensation only if previously accepted. Default zero. No automatic payout for incomplete work.

### Numerical checks in rupees

| Case | Expected calculation |
|---|---|
| Three lots on one ₹1,000 segment | Measures 0.30, 0.40, 0.30 give ₹300, ₹400, ₹300 |
| ₹100 split equally | ₹33.34, ₹33.33, ₹33.33 in tie order |
| Three equal shares, ₹1,900 comparable → ₹1,200 | ₹700 reduction. ₹70 fully funded reward yields ₹330 + ₹435 + ₹435 = ₹1,200. The earlier ₹60 illustration yields ₹340 + ₹430 + ₹430 |
| Waiting feasible at ₹1,300 or ₹1,200 | Caps become ₹10 or ₹0. No additional reward saving |
| ₹1,450 replacement | ₹250 uncovered against ₹1,200. Adding ₹83.33 or ₹83.34 to ₹430 exceeds a ₹500 agreed ceiling. Dealer's ₹400 remains unavailable |
| Paid return | ₹400 retained less ₹100 extra expense gives ₹300. Subtract ₹350 displaced contribution once for −₹50 |

An equal split assumes equal effective service or explicit segment amounts. Sequential farm pickups with charged local distance can produce unequal shares. For the PRD equal-share fixture assign all common freight to the shared trunk explicitly and disclose local pickup inclusion. This keeps the distance-based default intact.

## Independent lifecycles and incident policy

The following transitions are exhaustive within each sub-lifecycle. The detailed transition rules below are part of this contract. Unlisted transitions fail closed. Actor permissions and common version rules above apply. A signed commitment, the location of goods and the balance owed can change at different times.

| Record | Permitted action and transition | Failure or expiry |
|---|---|---|
| AvailabilitySnapshot | Fleet captures immutable declared windows and versions. Re-read before reservation | A snapshot holds nothing |
| Resource reservation | Booking may create PROVISIONAL for an explicitly authorized hold. Convert the complete group to CONFIRMED on final agreement or create CONFIRMED directly. Release on end or permitted cancellation | PROVISIONAL → EXPIRED at cutoff or RELEASED on withdrawal or revision. Never reserve only half a group |
| Journey | System creates PLANNED at confirmation. Driver starts IN_PROGRESS, reports INTERRUPTED, resumes after verified clearance or records FINISHED after required duties | PLANNED → CANCELLED if impossible. INTERRUPTED → TERMINATED only after safe disposition or documented transfer of remaining work |
| Funding | Provider authorizes available limit. Booking reserves HELD, then consumes all or part as CONSUMED on accepted earning condition. Release unused amount as RELEASED or EXPIRED | Reverse consumed amounts only with linked authorized REVERSAL. Derive remaining held balance from events |
| CargoLot | Releaser holds AT_ORIGIN. Verified collection creates IN_CUSTODY. Incident opens TRANSFER_PENDING with same holder. Dual acknowledgement returns IN_CUSTODY under new holder. Accepted handoff → RECEIVED, agreed return → RETURNED | Failed transfer retains existing holder. Loss or damage opens an incident. Only documented disposition permits RESOLVED |
| RecoveryAssignment | Coordinator proposes PROPOSED. New driver and affected parties agree → ACCEPTED. System records ACTIVE after required physical handoff, or immediately for uncollected work. Completion → DONE | Refusal, expiry or failed handoff → FAILED with cause and new search |
| Settlement | Finance opens OPEN on earned agreed terms. Evidence produces PARTIAL or SETTLED. Dispute → DISPUTED, agreed resolution recomputes balance | Refund or reversal reopens outstanding balance when needed. Referral alone never settles |

A hold is optional and disabled by default. When explicitly authorized by affected resource owners and funding principals, hold the complete offer group until the earliest of 60 seconds, offer expiry and fund expiry. Never extend automatically. On elapsed hold, release everything. A still-open offer can compete again without priority. A required quote or funding authorization expiry supersedes dependent terms. Previous confirmed allocations remain protected while a revision is pending.

### Allocation, settlement and economics

The pricing contract above governs promised allocation. Freeze its revision at acceptance. Actual settlement uses separate balanced append-only journals per booking, leg and currency. Post only earned, agreed obligations. Debit payer and sponsor receivables and credit driver, coordinator and other payables for matching amounts. A simulated incoming receipt debits clearing and credits receivable. A simulated payout debits payable and credits clearing. A refund requires an approved adjustment establishing the refund payable, then debit refund payable and credit clearing. Correct errors by exact opposite entries linked to the original and a replacement journal where needed. Never edit posted lines. Require matched evidence, remaining refundable balance and a unique reference. An acknowledgement alone creates no real transfer. The shipper receipt shows allocated, acknowledged, disputed, refunded and outstanding amounts separately.

For ₹1,200 driver pay and no other costs, posting ₹1,200 earned and ₹800 acknowledged leaves ₹400 receivable and ₹1,200 payable before payout. A ₹70 peer-funded reward changes who owes what, never the gross payable. A funding source with ₹100 remaining and competing ₹70 reservations can authorize only one full reservation. Never silently shrink a signed amount.

Driver economics are analytical. Tag evidence CONFIRMED (verified outcome), COMMITTED (binding alternative protected from displacement), ESTIMATED (declared estimate), HYPOTHETICAL (scenario) or UNKNOWN. Deduct each displaced alternative once per operator-day using a stable job ID. Use the best mutually feasible alternative set, never the sum of competing opportunities. When comparing complete day totals do not deduct a difference already reflected. No opportunity-cost ledger entries.

### Exception decisions

- Draft withdrawal ends the draft. Requested withdrawal cancels demand. Proposed or partially accepted withdrawal supersedes the whole dependent offer. Release temporary holds. Recompute route, minimum driver pay, funded split, capacity, ceilings and remaining consent before reissue. No fixed minimum load is assumed.
- After confirmation, preserve unaffected viable bookings. A withdrawal opens impact review. Keep applicable previously agreed compensation only. After pickup, withdrawal is a disposition request. Arrange agreed return, safe holding or transfer with evidence. After accepted delivery allow dispute or adjustment only. Closed records remain immutable.
- A declined or expired reward releases contingent funds. Offer ordinary pricing only through newly accepted terms. A driver's availability or interest never signs a journey.
- On closure, recipient absence, refusal, damage or unexpected queue, record time, condition, holder and location. Alert the disruption contact and recheck all deadlines and downstream work. Wait only when safe and feasible. Diversion, changed recipient, return or added expense requires agreement. Rejected goods remain with the last acknowledged holder. Record late or partial outcomes even after successful recovery.
- CollectionRecord and DeliveryRecord are typed handoffs. CustodyTransfer needs both current and next holder evidence, location, time, quantity and condition. CustodyIncident retains responsibility for safeguarding with the last acknowledged holder pending verified transfer. Replacement confirmation reserves future work only. Never infer legal liability. A business in either direction uses these same rules without any farmer prerequisite.

## Nine workflow traces

### 1 · Standard request

```mermaid
sequenceDiagram
    Shipper->>Intake: Submit and verify read-back
    Intake->>Planner: Visible confirmed requirements
    Planner->>Validator: Check original-time options
    Validator-->>Intake: Alternatives or binding constraint
    Intake-->>Shipper: Offer or outcome by cutoff
```

### 2 · Shared outbound

```mermaid
sequenceDiagram
    Planner->>Validator: Three lots and ordered stops
    Validator->>Pricing: Verified onboard segments
    Pricing->>Booking: Reconciled shares
    Booking->>Farmers: Private terms for each
    Farmers-->>Booking: Individual decisions
```

### 3 · Voluntary change

```mermaid
sequenceDiagram
    Planner->>Pricing: Compare waiting with shifted journey
    Pricing-->>Booking: Verified delta and funding
    Booking->>Farmer: Specific pickup and fare
    alt Declined
        Booking->>Planner: Preserve preference and priority
    else Agreed
        Booking->>Booking: Check remaining obligations
    end
```

### 4 · Return coordination

```mermaid
sequenceDiagram
    Dealer->>Planner: Release and delivery constraints
    Planner->>Driver: Empty versus loaded day
    Driver-->>Booking: Accept or decline complete duties
    Booking->>Planner: Protect viable outward work on refusal
```

### 5 · Independent business

```mermaid
sequenceDiagram
    Unit->>Intake: Crates by noon
    Supplier->>Intake: Release at 10 AM
    Intake->>Planner: No farm prerequisite
    Planner-->>Unit: Offer 11.30 finish or reject 12.15
```

### 6 · Confirmation

```mermaid
sequenceDiagram
    Driver->>Booking: Accept version and full duties
    Booking->>Database: Lock dependencies and reread
    Booking->>Validator: Recheck route, funds and decisions
    alt Valid and complete
        Booking->>Database: Commit reservations and outbox
    else Conflict
        Booking->>Database: Roll back and record conflict separately
    end
```

### 7 · Driver cancellation

```mermaid
sequenceDiagram
    Driver->>Recovery: Withdraw at 05.30
    par Alert
        Recovery->>Parties: Farms and dealer
    and Search
        Recovery->>Planner: Replan both legs from current location
    end
    Planner-->>Recovery: Check departure by 05.40 for 06.00 pickup
    Recovery->>Parties: Revised terms before dispatch
```

### 8 · No feasible replacement

```mermaid
sequenceDiagram
    Planner-->>Recovery: No timely funded alternative
    Recovery->>Parties: Explain each uncovered lot
    alt Cargo held
        Recovery->>Contact: Escalate until disposition known
    else Uncollected
        Recovery->>Records: Record failed commitment once
    end
```

### 9 · Comparative replay

```mermaid
sequenceDiagram
    Judge->>Runner: Freeze scenario and seed
    loop Each policy and method
        Runner->>Planner: Reveal only events due
        Planner->>Validator: Proposed routes
        Validator-->>Runner: Valid service or violations
        Runner->>Records: Save decisions and actual outcomes
    end
    Records-->>Judge: Matched comparisons and exceptions
```

## Decision clocks and dependent work

Every shared shipper (requester and freight payer, including separate principals) receives the same lot-level calculation before agreement and at receipt. Include the booked quantity, segment pot and basis, own numerator, aggregate denominator, floor, residual award and tie rule, extras, funding reason, adjustments, total and accessible alternatives. Hide personal limits of others, private contributor terms and peer IDs. Bind each required role to its disclosed projection and version. No booking on a delivery acknowledgement.

Use original decide for first commitment. For previously committed work only, record a fresh response cutoff agreed with each affected principal for recovery or amendment. Retain original decide for scoring. For a mixed group take the minimum applicable cutoff across lots, dispatch, relevant quote and required authorization validity. Reject issue at or after this instant. Latest dispatch includes preparation and approach. A missed revision preserves viable work. An exhausted recovery closes uncollected impacts individually or escalates held goods. Trigger the outcome and outbox at the decision boundary even if no plan exists. Record actual processing and delivery lateness separately.

Keep the active shipment state during amendment. A recovery proposal leaves RECOVERY intact through refusal and expiry. Final booking creates the accepted recovery assignment atomically. Move uncollected work to CONFIRMED immediately. For loaded work keep RECOVERY and old holder until transfer, then COLLECTED. Transfer failure invalidates the proposed movement and triggers renewed impact review. DISRUPTED can return to its previous live state after verified clearance for retained work. INTERRUPTED resumes IN_PROGRESS only on that clearance. A driver can start each journey separately. Booking becomes ACTIVE at first start and COMPLETE only after all retained journeys finish and dispositions are known. Coordinator closes delivered shipments on verified disposition with discrepancies preserved. A cancelled draft has no eligible original.

Reopen the dependency graph transitively across shared stops, funds, drivers and downstream work. For each proposed replacement identify exact old assignments and intervals surrendered. Preserve other reservations and agreed pay. If a shared duty changes, replace the entire affected duty with revalidated retained and new work together. Separate recoveries may commit independently only once obligations are separable. Never release a vehicle still occupied by goods. Record overruns as actual observations, block further dispatch and open incidents for conflicting planned work.

## Money and evidence rules

One allocation per distinct payer for joint credit and contribution. Sum verified equivalent baseline and ordinary prices for that payer on the affected leg. Exclude all shifting payers from contributors. Use only comparable positive savings and sum nonnegative lot headrooms after ceilings. A missing ceiling adds no bound. Cap the pool by the BR-07 cap, committed headroom and number of credit recipients times their smallest eligible ordinary balance. Apply largest remainder across payers using earliest participating request for ties, then across their own lots proportional to creditable balance or contribution headroom. Zero total weight implies zero transfer. No cross-leg reward. Reject a ceiling breach or an unexplained residual. Record a single comparison ID with the jointly changed set and forbid reuse across offers that can both commit.

Accepted leg terms specify earning trigger, amount and beneficiary per component. Default freight earns once at acknowledged complete leg delivery. Short lots within a recorded accepted capacity agreement retain the booked fare. Incomplete or disputed performance requires recorded agreed disposition before contested posting. Never infer a cancellation fee. Reconcile earned, previously posted and outstanding amounts before replacement. Payment evidence may progress PENDING to ACKNOWLEDGED only on matched sides. Disputes may open from either state, resolution needs agreement. Post at most the remaining due and pay out only against available clearing. A refund or reversal needs both affected sides' approval. Receipts are new immutable versions on every balance change.

## Concurrent proposals

Permit one current issued proposal per uncommitted lot. Supersede conflicting proposals atomically before issuing a different alternative. A refusal records only that offer and returns eligible demand to requested. Competing approvals for different lots may race for resources. Revalidate every dependent obligation, including retained grants and reachable dispatch, at commitment. For initial service the declared decision cutoff must strictly precede offered pickup. For a transfer or amendment compare the new cutoff against prospective dispatch, never against the original collection. A passed cutoff never revives by editing an ordinary request.
