# SanjhaFera | Independent architecture review

16 December 2026 · GAVS 5.3 · Phase 5 · Reviewed baseline 1.1 → corrected design 1.2

## 1. Executive decision

**CONDITIONALLY APPROVED for engineering planning, subject to owner approval.** The two official boundaries now span request, offer, confirmation, replacement and receipt. The strongest challenge to the original design was a rural unit asking for freight while another party pays. The old receipt endpoint could deny the unit its own explanation. A second decisive failure was applying yesterday's booking cutoff to this morning's replacement.

The review closes the design defects below. No critical or high finding remains open at design level. Practical search quality, participant comprehension and concurrency behaviour remain unverified. None of this authorizes Phase 6.

## 2. Scope and method

Read both PDFs in submission then brief order, followed by discovery, solution, PRD, seven architecture specifications and README. Reconstructed the actors and decisions before tracing each mandatory row against commands, persistent evidence and negative cases. Evaluated interleavings, arithmetic, resource histories and matched experiments on paper. Rechecked the changed contracts in a separate consistency pass. No application, benchmark run, migration or participant test was available or executed.

## 3. Authority and coverage

The folder held 13 source files. The two PDFs were read from their matching saved copies (same names and lengths). No listed governing document was inaccessible. No additional research files, separate diagrams or implementation were present. PRD §3 names an absent historical previous draft. It has no governing effect. Embedded diagrams abbreviate relationships, including plan → duty → leg.

1. problem_explanantion.pdf p.1 governs. GAVS_sol.pdf pp.1–2 records earlier promises. Quantum hardware is optional. The team retains a three-method comparison.
2. PROBLEM_STATEMENT.md 1.1, SOLUTION_EVALUATION.md approved 15 December and PRD.md 1.0 govern intent. The owner's explicit phase approvals supersede stale pending and “Phase 4 not authorised” labels. No field approval is inferred.
3. The eight files in §15 were the current architecture set. Their revised owning sections govern technical behaviour. The README's earlier P0/P1 labels describe historical review work. This report uses independent IDs.

The approved solution permits independent business trips, optional departures, no refusal penalties and no fixed load minimum. The PRD replaces the submission's implied universal solo option, learned incentives, guaranteed channels and weight-only split with verified comparisons, bounded experiments and assisted confirmation.

## 4. Reconstruction

SanjhaFera finds timely shared or independent carriage on one fictional village cluster–mandi corridor. Its distinguishing question is whether a voluntary change adds value after ordinary pooling and waiting are already available. The return is evaluated against the operator's whole day.

React and TypeScript use Vite, Tailwind, TanStack Query, Recharts and Leaflet. FastAPI and Pydantic expose a Python 3.12 modular monolith with SQLAlchemy, Alembic and PostgreSQL. Compose isolates LIVE, SIMULATION and BENCHMARK databases on one server. A supervised child generates duties and selects them via simple dispatch, OR-Tools CP-SAT or dimod/dwave-samplers classical annealing. SimPy replays events with NumPy draws and pandas reporting. Local matrices, prebuilt assets and simulated messages and payments support disconnected judging. Ollama is optional.

**One original lot.** Ravi verifies 300 kg, readiness, preferred 05:00, latest 06:00, prior-evening decision and 07:30 unloading. Intake freezes the original. Compare dedicated service and waiting with a permitted 06:00 pickup. Three 300 kg lots fit a 1,000 kg vehicle only if space and suitability pass too. With explicitly trunk-only common pricing, ₹1,200 gives ₹400 each. A verified ₹1,900 fixed alternative and fully accepted ₹70 transfer give ₹330/435/435. Each shipper gets the breakdown. Driver sees complete duties and pay. Booking checks every obligation, calendar, limit and fund atomically. Collection starts the 90-minute clock. Acknowledged 07:25 unloading uses 85 minutes. The dealer's crates travel separately on the agreed return. Record the final empty movement, disposition, earned balances, simulated acknowledgement and receipt separately.

**Cancellation branch.** At 05:30 identify the three farms and dealer. Notify and search concurrently. With 20 minutes of approach alone the replacement must commit before 05:40 for 06:00 pickup. Preparation shortens that window. Require a fresh cutoff, driver and affected approvals. ₹1,450 leaves ₹250 uncovered. Do not use dealer money. Split distinct lots if independently viable, otherwise report each failure. For collected freight begin at verified custody and require actual dual transfer. Never duplicate the original.

## 5. Independent traceability

Every number in the first column denotes an FR unless marked otherwise. Each individual PRD §8 row test remains binding. The last column gives an observable cross-check beyond merely naming a module. All rows below have a design mechanism after correction. The optional FR-34, 42 and 49 are excluded from the 47 mandatory rows.

| Requirement | Owner and durable facts | Interface and rule | Decisive check |
|---|---|---|---|
| GAVS price, 18–19 | Pricing, component, obligation, receipt | offers and receipt, BR-05–07 | AC-15 separate requester reproduces residual paise |
| GAVS choice, 23,38 | Booking, obligation and reply | replies, BR-08 | AC-03/10 replacement refusal leaves no assignment |
| 01–03,48 | Intake and access, draft, revision_details, delegation | shipments, verify, delegations, BR-01/08 | AC-01/15 omit space or attempt payer action with submit grant |
| 04,11 | Fleet, availability, commitment, reservation | vehicles, availability, BR-02/04 | AC-09 one operator with two vehicles |
| 05–06 | Intake, shipment and pending revision | revisions, withdraw, BR-08/10 | AC-08/13 unit alone succeeds, edit voids stale terms |
| 07,12 | Planning, plan comparison and quote | plans, jobs, BR-03 | AC-01/02 unchanged waiting removes saving |
| 08–10 | Validator, profile, edge, stop, plan_lot | PlanView violations, BR-01/02 | AC-04/05 bulky, blocked and late fail differently |
| 13–14 | Planning and pricing, offer and reward_use | offers and replies, BR-03/07 | AC-03/06 decline keeps priority, joint delta used once |
| 15–17 | Economics, duty, movement, opportunity | plans, driver terms, BR-04 | AC-07 release conflict, negative and absent returns |
| 20–22 | Finance, fund, draw, quote, funding_event | funds, quotes, offers, BR-05–07 | AC-06/11 unknown quote stays absent, declined funding blocks |
| 24–27 | Booking, reply, assignment, reservation | replies and revoke, BR-08 | AC-09/10 missing signer, changed terms or lost race cannot bind |
| 28,32 | Scheduler, outbox, delivery_attempt | progress, notifications, BR-08/10 | AC-05/09 warn before closure and record unreachable cutoff |
| 29–31 | Execution, cargo_lot, handoff, attestation | evidence, handoffs, BR-02/09 | AC-12/13 three lots, reject excess, record 10 kg short |
| 33 | Finance, settlement, receipt and journal | payments, settlement, receipt, BR-09 | AC-15 delivery alone leaves balance open |
| 35–37 | Recovery, impact, attempt, replacement | incidents, replan, BR-10 | AC-10/11 preserve four originals and check separate options |
| 39–41 | Recovery, assignment, handoff, outcome | offers, disposition, BR-04/08–10 | AC-11/12 unfunded gap, transfer failure, original lateness |
| 43–45 | Evaluation, scenario, run, event | scenarios and runs, PRD §§12–13 | AC-14 paired toggles and five willingness levels |
| 46–47,50 | Evaluation, outcome, metric, manifest | run events and jobs, PRD §13 | AC-14 reconcile cohort, source, budget and invalid trials |

| NFR | Owner, evidence and interface | Mandatory check |
|---|---|---|
| 01–02 | UI, draft, read-back and OfferView | Observe first submission and refusal without audio, colour or icons. Mark unobserved usability untested |
| 03,12 | Pricing and validation, receipt, components, PlanView | Rebuild each paise and failed bound independently. Test comprehension separately |
| 04,06 | Booking, retry, reservations, posting_key, replies and payments | Drop response, then race independent connections. One durable effect |
| 05 | Planner, job timings and jobs view | PRD §12 day, cold and 20 warm runs, p95 target 10 s, report misses |
| 07–08 | Access, sessions, case_access and projected reads/writes | Cross-case access denied, same-lot requester sees no private payer limits |
| 09 | Communications, outbox and reply refresh | Interrupted reply stays uncertain until verified, fallback respects expiry |
| 10 | Evaluation, versioned scenario, event and run manifest | Compare normalized fixed-work traces and stochastic distributions |
| 11 | Audit, reply, handoff and impact via booking and incident views | Reconstruct changes, holder and final disposition |

PRD §§7,11–14 also require editable fixtures, actual decision logic, failure visibility, success and limiting demonstrations. The scenario, domain and verification contracts cover AC-01 through AC-15. PRD §16 field questions remain research obligations. Synthetic fixtures cannot answer them.

## 6. Structure and strengths

One transactional booking owner fits tightly coupled acceptance, funds and capacity. The solver can only propose. Separate validation is deliberate duplication for independent checking. Domain code has no infrastructure dependencies. Recovery uses commands without a planning-to-booking cycle. An outbox allows slow communication outside locks. The main operational costs are profile isolation, offline packaging and bounded search. Keep optional holds and local inference outside the critical path. No additional service or AI component is justified.

## 7. Findings register

A = ARCHITECTURE, D = DOMAIN_DESIGN, O = OPTIMIZATION_DESIGN, B = DATABASE, I = API_SPEC, S = SECURITY_AND_TESTING, R = README. Locations refer to 1.1. “Closed” means corrected in the listed design files only. DECISIONS records cross-cutting changes.

| ID and severity | Source and evidence | Consequence | Resolution and files | Requirements and status |
|---|---|---|---|---|
| F01 CRITICAL | I endpoints restrict receipt to payer. Requesting unit and payer differ | Shared shipper may never see calculation | Give both private lot projection including residual proof, D/I/S | GAVS, 18–19,33, closed |
| F02 HIGH | D Consent uses earliest original decision even after recovery clock resets | 21:00 yesterday expires 05:30 remedy | Separate first and replacement cutoffs and scope predecessors, D/B/I/S | 27–28,35–41, closed |
| F03 HIGH | I Evidence lets a single caller supply both records without independent matching protocol | Unsupported custody or payment evidence risk | Bind separate scoped attestations to immutable facts, I/B/S | 29–31,33,40,48, closed |
| F04 HIGH | B atomic operations start with shipment for edits but family for replies. Shared locks underspecified | Opposing orders and stale grant or funding decisions | One writer gate, final recheck and whole retry, B/D/S | 06,11,20,26, NFR-06, closed |
| F05 HIGH | B journal and payment have separate unique references. Balanced duplicate earning can still balance | Repeated liability or receipt | Shared economic key, sealed journal, earning and refund bounds, D/B/I | 20,33,39, closed |
| F06 HIGH | O decision problem combines individually valid blocks without complete history encoding | Cumulative duty violations can invalidate a selected optimum | Enumerate connected schedules when pair checks fail, O/S | 08–11,26,50, closed |
| F07 HIGH | B job needs world and party, I runs requires evaluator job for many worlds | Evaluation cannot own batch before run actors exist | Separate evaluation job, audit, retry and lease generation, A/B/I | 43–47,50, closed |
| F08 HIGH | D recovery requires transfer but I assignment is a later command | Accepted work may lack pending transfer linkage | Atomic assignment, retain holder and protect duty until verified, D/B/I | 35–41, closed |
| F09 MEDIUM | D award rule groups payers but rounding is by request. Two lots can belong to one payer | Unequal joint credits and ambiguous cap | Payer-first allocation and lot apportionment, D/B/O | 14,18,22, closed |
| F10 MEDIUM | I lacks permissions for shift exploration, actual journey identity and closure | Agent could infer permission or update wrong duty | Explicit fields, transitions and records, I/B/D | 02,12–13,29–32, closed |
| F11 MEDIUM | O stable ID tie conflicts with fresh database IDs. A2 and restart proxy unspecified | Identical inputs can change winners arbitrarily | Stable scenario keys, explicit proxies and paired snapshot controls, O/S | 43–46,50, closed |
| F12 MEDIUM | I retries after retention and S worker lease replacement lack durable identities | Delayed replay or obsolete result risk | Tombstones, client ID, fenced generation, B/I/S | NFR-04,09, closed |
| F13 LOW | A offline package says distance only while O needs duration | Offline route data may be incomplete | Define directed timing and volume boundaries, A | 10, NFR-09, closed |
| F14 MEDIUM | O mixed-radix precision and runtime depend on actual pool | A large comparison may be unsupported | Bound encoding and disclose restricted scope, O/R | 50, open measurement risk |
| F15 FUTURE ENHANCEMENT | R field limits. Fictional fixtures lack observed response evidence | No adoption inference | Retain synthetic labels, later field calibration, R | PRD §16, deferred |

F03–05 and F12 describe missing guarantees and plausible failures, not observed incidents. F14 is an unmeasured constraint. F15 is outside prototype proof.

## 8. Optimization and finance

Coverage must be lexicographic. Serving two originals for ₹1,100 outranks one for ₹300. For equal counts use the urgency order before price. Replacing a served customer invalidates a direct savings comparison. Test full service explicitly since an empty selection may satisfy every upper bound. A solver optimum over 5,000 retained options cannot establish global optimality when other branches were dropped.

- Three 90-minute drives each fit and every pair fits 240 minutes. The full 270 fails. Whole-history options and independent replay are both required. Two bookings touching at 08:00 across locations 15 minutes apart also fail despite disjoint half-open ranges.
- Three 300 kg lots fit by mass but space 4 + 4 + 3 exceeds 10. No price can change the answer. A 07:10 arrival plus 25 minutes unloading misses 07:30. Reject missing compatibility, cleaning or travel data.
- 05:00 pickup through 07:15 consumes 135 minutes. Remove the 90-minute bound and check the ₹1,200 waiting option. The award cap falls from ₹70 to zero. A ₹1,300 reference leaves ₹10. A ₹1,200 winner cannot justify a ₹70 credit on a different ₹1,800 offer against ₹1,900. Its cap is ₹10. No incomplete reference earns an experimental credit.
- For 30/40/30 percent effective capacity, ₹1,000 gives ₹300/400/300. Equal division of 10,000 paise gives 3,334/3,333/3,333. If the first ceiling is 3,333, reject or revise. Never round away the extra paise. Headrooms of ₹20 and ₹15 fund only ₹35 of a ₹70 cap. With one eligible recipient the final charges can be ₹365/420/415. Sum ₹1,200.
- A ₹60 illustration redistributes ₹700 of total savings without enlarging it. Adding ₹90 coordination to ₹1,200 requires ₹1,290 in sources. A paid return of ₹400 less ₹100 cost and ₹350 forgone gives −₹50. A driver may decline. Counting the lost job again in full-day totals understates earnings.
- The replacement gap is **25,000 paise (₹250)**. A ₹430 neighbour charged even ₹83.33 extra exceeds a ₹500 ceiling. Default cancellation fee is zero. A promised protected return requires committed cover. An ₹800 simulated receipt against ₹1,200 earned leaves ₹400 outstanding, with payout still separate.

QUBO conflict, exact coverage and slack penalties work on integral encoded options only when their smallest violation outweighs every attainable objective improvement. For capacity 5, weights 1,2,2 represent 0–5. An infeasible sample never books. A high binary urgency rank can erase a one-paise tie after floating conversion. Reject unsupported scores. Report raw samples, validated yield and common pool scope, including when CP-SAT or simple dispatch wins.

## 9. Persistence, concurrency and interfaces

| Race or fault | Database protection | Application protection and observable result |
|---|---|---|
| Two offers share vehicle, driver or lot | Gate, active exclusions and unique active assignment | Validate transitions and approach. Second cannot confirm conflicting work |
| Two ₹70 draws on ₹100 | Gate, fund locks, unique draw and events | Recompute available ₹30 after first, reject second unchanged |
| Final reply vs edit, unavailability or withdrawal | Same gate and transaction | Earlier edit invalidates. Earlier commit requires incident or pending revision |
| Reply waits past expiry or revocation | Locked version and decision record | Re-read relevant time and grants. No inherited stale reply |
| Lost commit response, duplicate create or payment | Unique retry, client ID and posting key | Reauthorize replay, reject changed payload or retired key |
| Crash after assignments before outbox | Atomic commit or rollback | No early notification. Retry delivery by event identity |
| Replacement during occupied duty | Active exclusions, assignment swap and locked lot | Retain actual holder. A failed transfer leaves a live incident |
| Illegal closure, backdated handoff or over-refund | FK, sealed evidence, prior links and balance lock | Domain checks state, chronology, legitimate sides and remaining balance |

A unique reference alone cannot enforce consent or funding. The authorized application writer remains trusted. The transaction and outbox make business state and intent durable together. Delivery by a hard deadline cannot be guaranteed through an outage. Record misses. Prevent late worker results from publishing after cancellation. Errors distinguish expiry, stale version, conflict, invalid facts and transient contention.

## 10. Security, AI and integrations

Highest impact risks are false authority, cross-case exposure and economic mutation. Authenticate the actor independently of payload, authorize each projection and retry, suppress peer data and retain evidence. A submit-only delegate cannot sign payment or custody. A coordinator recording assistance still needs scope and independent confirmation. Audit is append-only for runtime roles. A privileged database owner remains trusted.

A phrase with conflicting crate counts or an ambiguous local time stays a question. Even schema-valid invented values require source checks and human read-back. Render finance and status from authorized facts only. No arbitrary URLs, tools, raw HTML or model writes. Keep throttles, request limits, CSRF, secret isolation, query parameters and redacted diagnostics. Local Ollama, optional maps and simulated communications avoid mandatory paid credentials. Forms, local stop lists and coordinator contact survive optional failures. Database loss stops authoritative writes. Restore into isolation and reconcile later actions before resuming.

## 11. Evaluation integrity

Do not confuse selection, policy and adoption. Compare M1 greedy common pool, M2 and M3 on the same revealed snapshot and budget, charging generation to all. Separately replay native A1, capable A2 and A3–A5 with paired draws. Keep later arrivals and disruptions hidden. Retain every original once. Log inactive cancellation targets, contact delays and unresolved cases. Compare return linkage on and off without deleting business demand. Compare recovery with a fresh phone search at the same instant.

A method serving one 100 kg load 10 km for ₹100 reports ₹10 per quintal-km. Another serving two such loads for ₹300 reports ₹15. The first serves only half the demand. It cannot claim a like-for-like ₹5 saving. Use direct distance, isolate matched costs or report unavailable, and report actual outcomes ahead of cost. A 50% willingness setting with six farmers does not guarantee three agreements. Report actual counts, zero-hour dividend as undefined, paired variation and failures. Reward uptake scripted into agents is an assumption. No result is field evidence.

## 12. Adversarial walkthroughs

Predictions from the pre-review design. “Aligned” means the specified response matches the expected behaviour on paper. No scenario was run.

| Scenario | Required response | Revision 1.1 prediction and disposition |
|---|---|---|
| No compatible neighbours | Try dedicated service or unserved | Aligned, no forced sharing |
| Insufficient demand | No invented minimum or subsidy | Aligned, preserve viable small jobs |
| Zero flexibility | Fixed pooling only, undefined dividend | Metric aligned, exploration permission missing. F10 |
| No return | Empty journey and independent business demand | Aligned, retain full kilometres |
| All vehicles occupied | No overlapping assignment | Aligned for spans, cumulative history strengthened F06 |
| Incompatible or unknown cargo | Reject combination | Aligned, including subsequent suitability |
| Incorrect quantity | Recheck actual gross and space before loading | Excess rejection aligned, explicit unit evidence F10 |
| Strict deadline | Reject late unloading, alert if already moving | Aligned, record original outcome |
| Driver refusal | Retry without demotion | Aligned, no booking |
| Last-minute cancellation | Alert both legs and reopen bounded consent | Original cutoff could prevent recovery. F02 |
| No feasible replacement | Report uncovered lots and escalate held goods | Aligned, linkage strengthened F08 |
| Unfunded match | Block issue or confirmation | Aligned, recheck protected funds |
| Conflicting acceptances | At most one incompatible winner | Exclusions help, writer ordering incomplete. F04 |
| Incorrect LLM extraction | Clarify, read back, no write | Aligned, source-span checks strengthened |
| External API outage | Manual and local fallback | Aligned, offline matrix description corrected F13 |
| Timeout | Valid incumbent or incomplete search | Aligned, stale child fencing F12 |
| Expired or stale offer | Reject, retain evidence | Aligned, final lock timing F04 |
| Poor connectivity | Pending until confirmed, safe retry | Short retry aligned, aged create gap F12 |
| Simple baseline wins | Show win, failures and elapsed time | Aligned, common snapshots strengthened F11 |
| Requester differs from payer | Both see calculation | Payer-only receipt gap F01 |
| Three consecutive short drives | Reject excess cumulative time | Independent check possible, selection incomplete F06 |
| One caller supplies two acknowledgements | Require authenticated parties | Matching protocol incomplete F03 |
| Same earning twice with different references | One economic posting | Separate namespaces insufficient F05 |
| Post-pickup transfer refused | Last holder retained | Custody aligned, assignment creation gap F08 |
| Evaluator starts several runs | One owned batch across isolated worlds | Operational job cannot represent parent F07 |
| One payer has two shifting lots | Credit distinct payer once | Tie allocation incomplete F09 |
| Precision destroys score ordering | Unsupported result with reason | Existing safeguard retained, F14 open measurement |

## 13. Agent readiness

An agent can now locate governing rules, immutable inputs, authorities, error outcomes, economic units and required tests by owning document. The decision-critical choices are explicit. Do not invent a tariff, unlock new privileges, substitute a solver fallback into a benchmark, reinterpret an unavailable quote as zero, or let replay grant consent in LIVE. Exact dependency pins, UI copy, scenario values, generated types and observed model quality remain unverified engineering details. Freeze the 1.2 set together for any later planning. No engineering tasks are authorized here.

## 14. Corrections and second consistency pass

Re-traced requester → projected offer → receipt, withdrawal → fresh deadline → reservation swap → custody, and evaluator → batch → isolated run → outcome. Checked the same controls on the refusal paths. The second pass distinguished original decision from post-pickup dispatch, made partial agreement optional for a single obligation, added one-current-proposal semantics, linked fixed jobs to availability and constrained benchmark pair selection. Rechecked the ten-minute delay, funded and zero rewards, replacement gap and no-return branch. No remaining blocking design contradiction identified. Documentary agreement cannot establish runtime correctness.

## 15. Documents updated

| File | Change |
|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | Process ownership, clocks, deployment and offline inputs |
| [DOMAIN_DESIGN.md](DOMAIN_DESIGN.md) | Disclosure, cutoffs, amendments, transfer, credits and earnings |
| [OPTIMIZATION_DESIGN.md](OPTIMIZATION_DESIGN.md) | Complete schedules, timing, scoring, reference proof and controls |
| [DATABASE.md](DATABASE.md) | Gate, missing relations, lease, evidence and posting identity |
| [API_SPEC.md](API_SPEC.md) | Scoped projections, attestations, recovery and lifecycle commands |
| [SECURITY_AND_TESTING.md](SECURITY_AND_TESTING.md) | Failure probes, model limits and authorization checks |
| [DECISIONS.md](DECISIONS.md) | Decisions 13–19 and corrected approval context |
| [README.md](README.md) | Review entry point and limitations |

Both PDFs and the three approved earlier-phase Markdown sources remain unchanged.

## 16. Outstanding conditions and limits

- Keep performance and solver quality claims conditional on measured reference runs. A bounded search can miss better or even feasible service. A single writer can increase latency.
- Present the full three-way comparison only on representable common instances. Report unsupported larger cases and timeouts alongside valid results. The mandatory comparison still requires demonstration.
- Treat all AC and NFR checks as pending, particularly payment replay, permission isolation, custody, offline restoration and human comprehension. A passing synthetic demonstration cannot establish willingness or commercial viability.

## 17. Future enhancements

Field-calibrated routes and handling, additional language coverage and improved search bounds are useful after validation. Real payments, operational liability, live channels and guaranteed standby remain outside this review. No stack change or paid integration is required.

## 18. Final readiness verdict

**CONDITIONALLY APPROVED.** The corrected architecture is sufficiently specified for engineering planning once the owner approves this verdict. The conditions in §16 limit claims and demonstration sign-off. They do not require a redesign before planning. Phase 5 remains open for owner review. Phase 6 has not begun.

