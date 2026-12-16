# SanjhaFera | Interfaces
Phase 4 · Revision 1.2 · Contract authority · Base /api/v1 · JSON over same-origin HTTPS

## Common contract

UUID identifiers. RFC 3339 instants with offset, returned UTC. World supplies display zone. Integer paise, gross grams, space units, metres and seconds. Use decimal strings for 64-bit quantities outside JavaScript safe integer range. Reject unknown fields and implicit unit conversions. Server resolves user and world from session. No client-supplied role grants authority.

Each response includes data, version, serverTime and correlationId. Lists accept cursor and limit 1–100, default 25, return nextCursor or null. GET is side-effect free. POST creates return 201, decisions and updates 200, queued work 202 with jobId and poll path. Every authenticated mutation requires CSRF and Idempotency-Key UUID. Existing records require If-Match with last version. Check same-key replay before stale version after verifying access. Same user, operation, key and canonical payload returns prior response. Changed payload returns 409. Unique domain constraints remain after retry retention. No automatic retry of changed terms.

Errors contain code, message, fieldErrors, retryable, currentVersion if authorized and correlationId. 400 malformed, 401 session, 403 forbidden, 404 hidden or missing, 409 state/resource conflict or reused key, 410 expired, 412 stale version, 422 invalid facts, 429 throttled, 503 temporary unavailable. An infeasible plan is a valid result with reasons. A pending network response remains uncertain until refresh or safe retry.

### Reusable shapes

Fields required unless ?. Lists in brackets. Each record returns id and lifecycle state where applicable. Database names map to camelCase. Do not serialize raw database rows.

- RequestFacts = originId, destinationId, requesterId, payerId, releaserId, recipientId, contactId, profileId, grossG, spaceUnits, package (count, tareG, stacking), handling (loadSeconds, unloadSeconds, duties, access), share, ready, prefFrom, prefTo, latest, due, decide, onboardSeconds?, ceilingPaise?. Draft permits omissions. Readback includes revision digest, actor and confirmation time.
- Supply = vehicleId, operatorId, baseId, starts, ends, minimumPaise, duties, expenses, commitments[{starts, ends, originId, destinationId, contributionPaise?, kind}]. Fixed commitments block calendars. Opportunities affect economics only.
- Evidence = method, actorId, observedAt, reference, acknowledged. Verify acting identity from session or authorized assisted process. Records of delivery are insufficient for agreement.
- PlanView = id, asOf, method, searchStatus, coverage, alternatives[{candidateId, pickupWindows, finish, chargePaise?, comparisonQuality, shiftedSeconds, reasons}], violations[{code, stopId?, actual?, limit?}], elapsedMs, exhausted. Status GLOBAL_OPTIMAL, POOL_OPTIMAL, PROVEN_INFEASIBLE, FEASIBLE, INFEASIBLE_IN_POOL, SEARCH_INCOMPLETE, INVALID or ERROR. Include pool completeness, raw status, bound, termination reason, candidate counts, generator version, memory, phase timings and proof scope separately. UNKNOWN is never evidence of infeasibility.
- OfferView = id, family, version, state, expires, digest, applicableObligations, cancellationTerms, contact, changeSummary, participantTerms, pendingRoles. Requester and payer see the lot calculation and timing. Payer also sees own ceiling, comparison quality and timing. Driver sees complete ordered duties, pay by leg, expenses, finish and alternatives. Other parties see only applicable commitments.
- BookingView = id, state, offerId, assignedLots, permittedStops, duties, acceptedTerms, incidents, nextActions. LotView = originalId, state, revision, originalDeadline, currentDeadline, actualQuantity, condition, holder, outcome, disputeState, paymentState. Filter by relationship.
- ReceiptView = bookingId, lotId, version, currency INR, components[{kind, aggregateBasis, ownBasis, amountPaise, reason}], fundingCategories, ceilingPaise?, comparison, finalPaise, paymentState, disputeState.
- Outcome = originalKey, category, actual, flags. RunView = scenarioHash, policy, method, seed, source, status, budgetMs, elapsedMs, environment, outcomes, metrics, violations, eventsCursor.

## Endpoints

S denotes requester or authorized delegate, P applicable principal, D assigned operator or owner within scope, C assigned coordinator, R relevant recipient or releaser, E evaluator. System commands run through the same guards. A role alone never grants access to arbitrary IDs. Tables inherit the common validation, error, idempotency and transaction contract. Every write appends audit evidence.

| Method and route | Actor, input and precondition | Output and effect | FR |
|---|---|---|---|
| POST /sessions | Demo user login and password, rate limited, origin checked | Rotate session cookie and CSRF, return allowed roles. Login uses fresh nonce | 48 |
| GET /me, DELETE /sessions/current | Signed in, no body | Own scopes or revoke session, repeated deletion harmless | 48 |
| POST /delegations | Principal, agentId, shipmentId?, actions, until, evidence within own rights | Scoped grant ID | 03,48 |
| POST /delegations/{id}/revoke | Principal, reason, active grant | End authority and review pending decisions | 48 |
| POST /shipments | S, clientRequestId and partial RequestFacts | Draft and missing fields | 01–03,05 |
| GET /shipments, GET /shipments/{id} | S, P, assigned C or R | Visible LotViews, allowed revision and outcome | 06,28,36 |
| POST /shipments/{id}/revisions | S, RequestFacts, reason, editable or pending change | Draft or pending revision. Supersede obsolete proposals, retain active contract | 06,27 |
| POST /shipments/{id}/verify | S, digest, readback and release evidence, complete valid facts | Verified revision and requested state or pending revision | 01–03,48 |
| POST /shipments/{id}/withdraw | S, reason, open request or commitment | Cancel or incident ID if dependencies or custody remain | 06,35–41 |
| POST /vehicles | Owner, code, payloadG, spaceUnits, capabilities, positive limits | Vehicle ID | 04,08–09 |
| POST /availability | D, Supply, authorized vehicle and operator | Availability ID and fixed reservations | 04,11 |
| GET /availability | D or C, from and to | Permitted schedules and conflicts | 04,11 |
| POST /availability/{id}/change | D, revised Supply or withdrawal, reason | Revalidate outstanding work and open incident if needed | 04,11,35 |
| POST /quotes | Authorized provider or C, revisionId, kind, amountPaise?, source, visible, until?, basis, evidence | Verified, estimated or unavailable comparison. Reject unsupported verification | 07,21 |
| POST /funds | Funding principal, amountPaise, conditions, validUntil, evidence | Fund ID, no draw yet | 20,22 |
| POST /plans | C, requestIds, policy, returnEnabled, visible verified demand | Queue current snapshot for planning | 07–17 |
| GET /jobs/{id} | Initiator or assigned C or owning E | QUEUED, RUNNING, DONE, ABORTED, TIMED_OUT or ERROR with PlanView or run reference | 07–17,50 |
| POST /offers | C, candidateId, snapshotHash, fundIds, replacesId?, current VALID plan | Issue immutable priced OfferView, notify parties | 13–28 |
| GET /offers, GET /offers/{id} | P or C | Private OfferView with authoritative expiry | 18–28 |
| POST /offers/{id}/replies | P, obligationId, digest, decision ACCEPT or DECLINE, evidence, unexpired applicable terms | Updated OfferView and bookingId? after atomic confirmation | 22–28,38–39 |
| GET /bookings, GET /bookings/{id} | P, D, R or C | Permitted BookingView | 23,29,35 |
| POST /bookings/{id}/progress | D, event START, MOVE, DELAY or FINISH, placeId, actualAt, movement?, expectedFinish?, reason? | Duty update, actual travel and alerts or incident | 15–17,32,35 |
| POST /bookings/{id}/handoffs | D, R or scoped assisted actor, journeyId, lotId, kind PICKUP, TRANSFER or DELIVERY, placeId, grossG, condition, actualAt, priorId?, giverEvidence, receiverEvidence | Verified custody event and LotView. Reject unauthorized excess or mismatched holder | 29–31,40 |
| POST /bookings/{id}/incidents | Affected P, D, R or C, kind, observedAt, placeId?, evidence | Incident ID, dependency alerts and search job | 32,35–41 |
| GET /incidents/{id} | Affected participant or C | Redacted impacts, attempts, uncovered costs and custody | 35–41 |
| POST /incidents/{id}/replan | C, affectedIds, verifiedLocation?, updatedEvidence | Queue recovery after checking holder and deadline. Reuse offer endpoints | 36–40 |
| POST /incidents/{id}/disposition | C, lotId, outcome, reason, evidence | Resolve only verified disposition. Unknown custody stays open | 40–41 |
| GET /shipments/{id}/receipt | Requester, payer or corresponding authorized delegate | ReceiptView after issue | 18–21,33 |
| POST /bookings/{id}/payments | Payer or payee, lotId, reference, amountPaise, evidence after handoff | Simulated acknowledgement once or pending evidence | 33 |
| POST /shipments/{id}/disputes | Affected P or R, evidence, amountPaise? | Open dispute ID without automatic repricing | 30–34 |
| POST /disputes/{id}/resolution | C, agreementEvidence or referral | Resolution or outstanding referral | 33–34 |
| GET /notifications, POST /notifications/{id}/ack | Addressee, cursor or evidence | Own delivery history or acknowledged message only | 28,32 |
| GET /corridor | Signed-in participant | Public location codes, map geometry and profiles without private lots | 01,09 |
| POST /scenarios | E, scenario JSON per OPTIMIZATION_DESIGN, parentId? | New frozen version and hash | 43–47 |
| GET /scenarios/{id} | E | Editable copy of authorized fictional fixture | 43–47 |
| POST /runs | E, scenarioId, policies, methods, seeds, willingness, returns, budgetMs | Queued isolated trial IDs and job ID | 43–47,50 |
| GET /runs/{id}, GET /runs/{id}/events | E, cursor? | RunView or ordered replay events with source labels | 43–47,50 |
| POST /assistant | Signed-in user, text, locale, permitted contextId? | Draft fields, questions or grounded explanation. No domain mutation | 01–03,19,49 |

Use seeded fictional accounts for participants, including recipients. An assisted recipient without an account may use a recorded confirmation through an explicitly assigned coordinator with separate evidence. Server-generated events use a service identity limited to expiry, dispatch, recovery search, receipt issue, notifications and verified simulation commands. No public force-confirm endpoint.

## Additional contract rules

The following operations inherit authorization, correlation, idempotency, CSRF, version guards and errors above. They specify future interfaces only.

| Operation | Input and authority | Result and guard | FR |
|---|---|---|---|
| POST /offers/{id}/holds | C, digest and explicit owner and fund authorizations | Atomic provisional group or 409. Return holdId, state and expires. No implied acceptance | 11,20,26 |
| POST /offers/{id}/revoke | P, obligationId, digest and reason before confirmation | Record revocation, supersede affected offer and release holds. After confirmation use disruption review | 06,24–27 |
| POST /jobs/{id}/cancel | Owner or E in own environment, reason | Abort queued or running work and revoke lease. Completed result stays immutable | 50 |
| POST /incidents/{id}/assignments | C, impactId, bookingId, lotId and driverId matching automatic assignment, retrieve idempotently or reject mismatch | RecoveryAssignment and pending transfer if collected. No change of custodian | 38–41 |
| POST /bookings/{id}/settlement-events | Relevant payer or payee with agreement evidence, legId, kind, amountPaise, reference, originalReference when adjusting | Simulated receipt, payable, payout, refund or reversal journal reference after reconciliation. No real money movement | 20,33,39 |
| GET /bookings/{id}/settlement | Party to corresponding balance | Only own allocated, acknowledged, refunded, outstanding and disputed paise with references | 33 |

Payment acknowledgements and settlement receipts use one posting command and reference namespace. Amount conflicts return 409. OfferView adds hold state and financial validity interval. BookingView separates journey, custody and settlement states. LotView adds last confirmed place, observedAt and transfer status. Supply includes declared duty limits and breaks. RequestFacts includes receiving windows, cargo unit basis and cutoff event. Movement includes originId, destinationId, starts, ends, metres and carried lot IDs. Handoff records authority and rejection evidence. Recipient absence or rejection is an incident, never an accepted delivery. RunView includes the manifest and cohort counts in OPTIMIZATION_DESIGN. Invalid strategy and method pairs return 422.

## Internal contracts

| Call | Input → result | Failure |
|---|---|---|
| snapshot | world, clock, scoped IDs → immutable visible facts and hash | Stale or incomplete facts |
| matrix.lookup | version, ordered pair, time → metres, seconds, buffers | Unknown edge blocks route |
| plan | snapshot, method, policy, deadline, seed → PlanView and raw candidate blocks | Timeout or invalid status |
| validate | snapshot and raw blocks → segment timeline and violations | Fail closed |
| price | verified segments, eligible quotes, policy, funding → ledger and gap | Missing basis or ceiling breach |
| decide | actor, obligation, exact terms, reply → offer and optional booking | Conflict rollback |
| impact | incident and active graph → affected lots, retained commitments and alerts | Unknown holder blocks transfer |
| notify | outbox key, private message → sent, acknowledged or unreachable | Bounded retry |
| replay | version, policy, method and seed → event stream and outcomes | Aborted run retained |

Pure queries are repeatable. Stateful internal calls inherit command keys and clock from the caller. Never allow a browser to set the operational clock or supply solver totals.

## Navigation and generative AI

Home shows actionable deadlines. Shipper follows request → read-back → comparisons → offer → booking → receipt. Driver follows availability → itinerary and economics → decisions → stop list → incidents. Recipient sees own handoff. Coordinator sees assigned deadlines, alerts and replacements. Evaluator edits synthetic inputs, starts comparisons and inspects timeline, schematic map, outcomes and failure witnesses. Poll active resources every two seconds with backoff and refresh on reconnect. Keep proposed, partially agreed, confirmed, revised, expired, failed and unserved labels explicit. Display server time and uncertain replies. No offline acceptance queue past expiry.

Ollama accepts redacted text plus authorized facts and returns schema-constrained intent, candidate fields, missing fields and evidence IDs. Allowed intents are draft, clarify, explain and help. Validate units, dates and facts. Require user read-back. Render all monetary values, times, status and reasons from server evidence IDs. Reject unknown references or unsupported assertions. Model has no tools, database access or write token. Disable on overload, invalid output or four-second timeout. Preserve structured forms and deterministic explanations in every case.

## Binding command details

Use JSON integers within safe range and canonical decimal strings beyond. Hash canonical sorted UTF-8 JSON with SHA-256 after schema normalization, UTC instants and explicit units. Bind idempotency to principal, effective grant, operation, target and full body. Reauthorize before replay. Return 409 RETRY_RETIRED for a tombstone and refresh state. Same clientRequestId and identical creation returns existing shipment, conflicting facts return 409. If-Match targets the path entity, or candidate version for offer issue. Collections carry per-item versions. Concurrent valid decisions on stale versions refresh with 412 and require unchanged terms before resubmission. Every mutation also checks referenced revisions. Login nonce comes from GET /sessions/nonce, single use, short-lived and origin-bound.

- RequestFacts adds receiving[{starts,ends}], cutoffEvent, unitBasis{spaceCode,gramsPerPackage,tareIncluded}, shiftPermission{allowed,from,to}. Missing exploration permission means fixed. Verify count times gross grams per package against grossG for uniform packages, otherwise require explicit measured gross and tare basis. Recompute space from verified profile. GET shipment returns normalized draft and digest before verification. POST /shipments/{id}/coordinators by requester records coordinatorId, actions, until and evidence, DELETE /shipments/{id}/coordinators/{grantId} revokes. Case access alone never signs. Seed assisted intake authority separately.
- PlanView returns snapshotHash and version per candidate. Candidate is a complete dependent group. Offer creation adds replacements[{assignmentId,responseCutoff,agreementId}] when applicable. Reply digest is the obligation projection digest including offer identity and expiry. Reject changed projection 409 TERMS_CHANGED, expired 410 EXPIRED, inadequate funding 409 FUNDING_GAP. Offer and receipt include per-segment potPaise, ownWeight, totalWeight, floorPaise, residualPaise, rule, bookedGrossG, reason, alternatives and adjustments for each authorized lot. Never expose peer identifiers. Include disruption contact and last feasible dispatch.
- POST /evidence requests {kind,targetId,facts,validUntil} from a party to the action, returns evidenceId, required roles and server digest. GET /evidence/{id} shows permitted facts. POST /evidence/{id}/attest takes digest, role and acknowledgement from the corresponding authenticated principal or specifically delegated actor. Server derives actor and time. Confirmations reference attestation IDs. Never accept caller-written peer identity. Match facts, role, scope, time, prior holder and target under lock. Separate acknowledgements for handoffs, release, funding, agreed adjustments and payments. Missing evidence stays pending, conflicting evidence returns 409 EVIDENCE_MISMATCH. Consume at effect. An assisted recipient needs recorded independent confirmation through a specifically authorized coordinator.
- Progress requires journeyId. Add INTERRUPT and RESUME with incidentId and clearance evidence for resume. RETURN handoff uses same two-sided checks. Distinguish reported actualAt from server receipt. Validate movement against last place, time and custody. POST /shipments/{id}/close by assigned C with disposition evidence returns CLOSED only after acknowledged delivery and known disposition. POST /incidents/{id}/clear by C requires clearance evidence and retained feasible obligations. Disposition cannot fabricate a handoff.
- Payments and settlement-events require evidenceId and legId. Allowed participant actions are RECEIPT, PAYOUT, REFUND and REVERSAL against agreed balances. Only internal earning command creates payables. Return 202 with evidenceId and evidence poll path for pending counterpart acknowledgement, no journal. Resubmit completed evidence with fresh key. Same effect across either route returns existing posting. Disagreeing terms return 409. GET /jobs resolves evaluation_job only for its evaluator in evaluation profiles. Scenario and run writes use evaluation retry and audit records.

## Planning and recovery input

Use stable original keys in replay and map to local UUIDs at the adapter. Policies A1 through A5 follow OPTIMIZATION_DESIGN. A2 uses the declared proxy. Native A1 uses simple dispatch. A3 through A5 default to CP-SAT in interactive planning. The benchmark also accepts GREEDY_POOL for fixed-time A3 only. Contract errors include 422 INVALID_PAIR, 409 STALE_SNAPSHOT and 503 CONTENDED. Return private plan reasons only for assigned requests. A recovery plan requires incidentId, relevant assignment IDs and fresh cutoff evidence before issue. Evidence facts use the corresponding normalized command fields excluding the evidence references themselves. Coordinator authority for a newly created assisted case derives from the authenticated requester's scoped grant. No case grant creates a payer delegation.
