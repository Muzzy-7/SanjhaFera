# SanjhaFera | Planning and comparative experiments
Phase 4 · Revision 1.2 · Computational authority · Pricing is defined in DOMAIN_DESIGN.md

## Decision problem

At decision time t freeze visible request revisions, accessible quotes, known commitments, observed custody, available funding, travel and compatibility versions, and known resources. Separate physical readiness, preferred interval, latest pickup, final handoff cutoff and booking cutoff. A point preference has equal endpoints. A shift outside preference needs permission to explore and later explicit acceptance. Never infer consent from solver output.

Generate candidate duty blocks j with one operator, one vehicle, preparation, approach, ordered stops, optional return and required finish. Include independent trips, dedicated quotes, waiting, alternate stop orders, existing shared alternatives and available departures. A combined two-leg candidate owns both legs. Independent blocks finish at an agreed base so nonoverlap implies location continuity. For different endpoints add transition travel or reject the pair. Freeze confirmed duties. Replacement candidates explicitly identify replaced obligations. Bundles requiring joint funding or timing are indivisible choices.

For binary xⱼ choosing a complete independent option (one block or a prevalidated dependent bundle), aᵢⱼ indicates lot i carried. Served yᵢ = Σⱼ aᵢⱼ xⱼ ≤ 1. Protected obligations must remain covered exactly once or remain fixed outside search. For incompatible pairs enforce xⱼ + xₖ ≤ 1. For each funding source f enforce Σⱼ reserve(f,j)xⱼ ≤ available(f). Do not count already locked money twice. Separate lots may use different vehicles. Never split one lot without agreed revision.

**Lexicographic ranking.** Protect existing viable commitments. Maximize new on-time original count. For different equal-size sets prefer the lexicographically earliest sequence of decision deadline, delivery deadline and received time. Break exact urgency ties by stable request ID. For the same service minimize total all-in payer paise, then empty metres, then stable candidate order. Solve stages sequentially, fixing only proven optima. Unproven stages return a validated incumbent with limits disclosed. For recovery order affected lots by least remaining hard-deadline slack then original receipt before ordinary new demand.

## Canonical route and hard constraints

All methods emit JourneyV1. Required fields are schema version, snapshot hash, horizon, operator and vehicle revision IDs, preparation start, base, ordered legs, ordered stops, required finish and quote references. A stop contains place revision, action (PREPARE, PICKUP, DROP, TRANSFER_IN, TRANSFER_OUT, BREAK, WAIT or RETURN), lot revision IDs, arrival, service start, finish, incoming directed edge and travel band IDs. Each cargo action is ordered even at the same place. Record initial onboard lots and holder from actual custody. A recovery transfer supplies an explicit predecessor. A leg boundary never resets onboard mass.

For each stop k, a, s and f denote arrival, start and finish. For lot i, p and d are its pickup and delivery positions. In integer seconds require

$$
a_{k+1}=f_k+T_{k,k+1}(f_k)+b_k,\qquad
s_k\ge a_k+q_k,\qquad f_k=s_k+h_k.
$$

T uses the departure band or a versioned constant. Buffer b, queue q and handling h are nonnegative and counted once. Explicit waits model delayed departure. Reject absent, restricted or closed roads and unknown suitability. For each newly collected lot require

$$
p_i<d_i,\quad r_i\le s_{p_i}\le l_i,\quad
o_i\le s_{d_i},\quad f_{d_i}\le D_i,\quad
f_{d_i}-s_{p_i}\le H_i.
$$

Here r and l bound pickup, o is receiving opening, D the earlier of handoff cutoff and applicable closing, H the declared onboard limit when present. Intersect with location calendars and agreed windows. For a transfer retain the first pickup clock unless an explicit new cargo rule is verified. For each segment with onboard set L require

$$
\sum_{i\in L}w_i\le W_v,\qquad
\sum_{i\in L}u_i\le U_v,\qquad
C_{ijv}=1\quad(i,j\in L,\ i\ne j).
$$

Use transported mass w, payload W, effective occupied volume u and usable volume U in matching declared units. Use verified crate-to-volume factors where needed. Reject incompatible units. Check dimensions, stackability and subsequent-use separately. Require the complete block inside both calendars, including return travel. Enforce any declared maximum duty, maximum continuous driving and minimum qualifying break, including prior work. Only a qualifying explicit break resets continuous driving. No assumed statutory threshold. Missing required duty data blocks affected candidates. No reward relaxes a hard bound. Original preference outside the fixed comparison is negotiable only through consent. Economic contribution and waiting are reported diagnostics subject to required minima, never hidden objective weights.

## Constructing and checking a route

1. Filter by availability, operator qualifications declared for the work, access, duty requirements, sharing permission and verified cargo profile. Unknown permission blocks that combination. Exclude no original from evaluation.
2. Enumerate pickup-before-delivery sequences by depth-first insertion. Use earliest feasible finish bounds and capacity pruning. Include time anchors at window edges, release times, commitments and queue changes. Allow deliberate waits before collection to satisfy onboard limits. Use integer seconds with difference constraints for each fixed sequence. Branch on piecewise travel or queue intervals. Do not remove a later pickup merely because an earlier pickup is possible.
3. For successive stops require arrival = previous completion + directed travel + declared buffer. Service starts after arrival, access opening, required queue following arrival and release. Finish = start + handling. Include explicit waiting. Pickup starts inside the applicable interval. Final named event finishes by deadline. Finish minus collection start respects any onboard bound. Equality passes except decision expiry. Include approach and return to base before next commitment, with enough travel time to its location.
4. After each loading or unloading recompute gross grams including packaging and occupied space in declared common units. Both sums must fit independently. Enforce stacking, handling, cargo pair rules and subsequent-use restrictions even after unloading. Reject incompatible mixed loads, missing legs, inaccessible stops and unverified cleaning. No load counted delivered by mere arrival.
5. Calculate empty-return and loaded alternatives. Show extra retained pay less extra expenses less known displaced contribution. Display missing inputs. Never displace confirmed work. Exclude known losses from recommended beneficial add-ons. Test driver minimum and separate funding including any guaranteed shortfall. Call pricing before selection and again at confirmation.
6. Retain reason codes with stop, observed value and bound. Keep nondominated variants only where coverage, resources, timing flexibility, commitments, cost and future feasibility justify dominance. Stable ordering breaks ties. If enumeration is truncated, state that explicitly.

**Independent check.** Replay selected raw stop events from the original immutable inputs in a second implementation independent of generator state and solver penalties. Recompute time, onboard sets, resource calendars, transition travel, eligibility, protected assignments, quote validity, ceilings and funding across all blocks. Recompute component totals from ledger facts. Compare with supplied totals. Reject the entire incompatible selection. Return a witness such as UNLOAD_LATE, expected 07.30, actual 07.35. At acceptance rerun against current records under transaction locks. The validator cannot write a booking.

### Search policy and proof scope

Proposed interactive defaults per decision are depth up to six new lots per duty, up to 24 stop actions including waits and breaks, 5,000 distinct candidates and three seconds total generation. Never truncate existing duties to fit. Seed dedicated and waiting options first, then round-robin vehicle and lot-count branches for fixed and flexible cases, retaining identical fixed candidates in the flexible comparison. Deduplicate only identical ordered actions, times, resources, obligations and terms. Count explored prefixes, prunes by reason, unique valid blocks, omitted branches, uncovered IDs and stop cause. No guessed coverage percentage. If a candidate needed for comparison was dropped, report uncertainty.

On tiny fixtures (proposed up to three lots and two vehicles) independently enumerate assignments, permutations, allowed departures at every modeled second, permitted breaks and quote choices over a finite short horizon. Compare against production generation by normalized journey key and objective. Report candidate recall only against a completed oracle. Any skipped second, unproved pruning, depth bound excluding a branch, or unfinished stage prevents a global certificate. GLOBAL_OPTIMAL requires complete model coverage plus proven lexicographic optimum. POOL_OPTIMAL means the generated pool alone was solved exactly. PROVEN_INFEASIBLE requires completeness for the stated required cohort. Since serving nobody may be feasible, test full required coverage explicitly before claiming it impossible. INFEASIBLE_IN_POOL has the same restricted meaning. UNKNOWN maps to SEARCH_INCOMPLETE unless a validated incumbent supports FEASIBLE. Record raw status and bound separately. INVALID and ERROR never count as solutions.

## Pricing comparisons and search limits

Compute fixed-time results first, including feasible waiting. For each proposed change re-solve the unchanged case for the identical delivered cohort under the same information, driver options, return policy, fees and service quality. Hold other interventions fixed. Include the customer's added work and waiting in disclosures. Shift only for better coverage or measured positive cost or charge improvement. If only service improves, display newly served and no invented rupee saving. A verified quote can support a labelled comparison. An incomplete search cannot prove global marginal value. Withhold experimental bonuses when the best equivalent reference or necessity cannot be established. Compare a jointly necessary shift once. Never add reward transfers to the reduction.

For the PRD morning, pickup at 06.00 through unloading at 07.25 consumes 85 of 90 minutes. At 07.35 both the market and onboard bounds fail. Removing the onboard restriction and admitting a ₹1,200 waiting quote eliminates the timing saving. A ₹1,300 waiting quote leaves ₹100 assuming no cheaper equivalent.

**Interactive budget, provisional.** Target ten seconds end to end on the reference laptop. Reserve one second for snapshot and response, three for candidate construction including a feasible greedy incumbent, four for fixed and flexible selection, one for validation and one for fallback. Use a single monotonic deadline including queue time. Return the best independently valid alternative found or SEARCH_INCOMPLETE with a retry option. Never infer infeasibility from timeout. Only assert proven infeasibility within the declared complete model. A solver exception, invalid model or killed child records its own status. At cutoff notify even if planning has not finished.

### Attribution ledger for experiments

Freeze identical original demand, accessible quotes, fleet, commitments, network, travel bands, expense assumptions, horizon, visible facts, funding and return choices. For equivalent service let C be modeled operating resource cost excluding transfers. Flexibility value is min C(fixed) minus min C(flexible), each minimized separately for analysis over the same cohort. This diagnostic never replaces PRD booking ranking. Report selected-plan operating difference for the PRD dividend separately. A certified flexible superset cannot have a higher minimum. If observed minima reverse, flag search or input mismatch. Label incomplete results as differences between feasible incumbents only.

Report gross resource saving, payer reduction before and after credits, driver contribution change, reward transfers and net benefit separately. Net benefit deducts incremental real coordination, delay and displaced work costs only where measured and absent from C. Unknown material inputs make net benefit unavailable. Never add transfer payments to resource savings. An infeasible reference yields service gain and null savings. An unknown reference yields an unresolved comparison.

## Computational comparison

| Method | Decision policy | Limit |
|---|---|---|
| Simple dispatch | Process visible demand in arrival order, nearest feasible available driver by pickup distance, try next on refusal, stable ID ties | No global look-ahead |
| OR-Tools CP-SAT | Integer block selection with sequential objectives and source budgets | Optimality restricted to the generated search space |
| QUBO-based classical simulated annealing using a quantum-inspired formulation | Same candidate pool as CP-SAT, sample low-energy assignments and validate decoded plans | Classical heuristic with penalty and precision limitations |

For QUBO let vⱼ be a scalar score encoding the ranking via mixed-radix weights. Bound each lower objective over the finite pool and assign higher priorities a weight exceeding the entire possible lower swing. Encode urgency through descending binary ranks for sorted lots after count. Use exact integer scoring outside annealing.

E(x,s) = −Σ vⱼxⱼ + P Σ(conflicting pairs) xⱼxₖ + P Σ(required i)(1−Σ aᵢⱼxⱼ)² + P Σ(f)(Σ reserve(f,j)xⱼ + s_f − available_f)².

Include duplicate lots in conflicts. Encode nonnegative slack with bounded binary weights covering 0 through available paise. Choose P larger than Σ|vⱼ| before numerical scaling. Expand squares using x²=x. Check representable coefficient range. If precision or model size makes encoding inadequate, label the run restricted or unsupported and disclose omitted constraints. Physical sequence feasibility comes from prechecked candidates. Penalties cannot guarantee feasible samples. Record invalid draws, feasible fraction and best valid result. No hidden classical repairs or credit for fallback. No quantum hardware or advantage claim.

Trial budget defaults to ten wall seconds per method per decision including construction, encoding, decoding and validation. Run sequentially on the same host and thread allowance. Record actual elapsed time, memory where available, versions, seed, pool hash, bounds, status and violations. Give both optimization methods the same deterministic candidate list and charge its construction time to each. Simple dispatch receives the same raw facts. A separate selection-only comparison may reuse the frozen pool with preprocessing reported. Use exhaustive independent enumeration on tiny cases as an oracle.

## Scenario and replay contract

A scenario is immutable versioned JSON. Each edit forks a version. Required sections follow.

| Field | Contents |
|---|---|
| meta | ID, revision, Asia/Kolkata, local date, horizon, seed, source labels, schema version |
| corridor | Locations, directed metres and seconds, queue calendars, service times, buffers, access and suitability |
| actors | Fictional principals, delegations, payer and release roles, response times, sharing, shift and refusal policies |
| resources | Vehicles, shifts, base, operator, minimum compensation, expenses, other jobs, opportunities and funding |
| demand | Original IDs and complete request data from API_SPEC, quotes with availability and visibility times |
| events | Unique ID, effective time, reveal time, type, target, payload and source |
| experiment | Policy, method, return toggle, reward policy, willingness, trial budget, run count and seeds |

Reference day uses three villages, one mandi, dealer, packing unit, six farmers, four operators and two or three vehicle profiles. Include the morning fixture, later arrivals, business-only and no-return variants. Generate additional fictional lots by seeded sampling from declared distributions of locations, gross mass, crate profiles, times and delays. Reject contradictory submissions separately. Keep valid but difficult loads. Label all unmeasured rates synthetic.

SimPy owns virtual time. At each timestamp apply already due expiry and cutoff checks, then newly revealed withdrawals, disruptions and resource changes, handoffs, arrivals and quotes, replies, planning and notifications in that order. Stable event ID breaks ties within class. Apply newly generated same-time events causally after their parent. A reply at expiry loses. Start-of-tick conflicts invalidate stale replies. Keep future events in the runner alone. Snapshot only facts revealed by now. Preserve original effective time for delayed reports. Simulated response delays and dispatch deadlines use virtual time, compute budgets use wall time. Apply the same declared decision latency to each method and report actual runtime separately.

Precompute independent random draws keyed by seed, actor, original request, event kind and attempt. Never draw based on solver traversal order. Use the same disruption times and vehicle identities, logging when a disrupted resource is idle. Persist fixture hash, event stream, decisions and outcomes. Replay stored events exactly. For stochastic reruns default to ten paired seeds and report count, median, range and paired differences. Report any nondeterminism from time limits. No simulated choice establishes real adoption.

### Comparison matrix and evidence

M1 simple dispatch implements A1. A2 is human or proxy only. Compare A3, A4 and A5 with M2 CP-SAT and M3 QUBO-based classical simulated annealing using a quantum-inspired formulation. Hold method fixed for policy changes. For a three-method trial use a common fixed-time opportunity set and give M1 a labelled greedy selection variant scanning blocks containing the earliest pending lot by nearest eligible pickup then stable ID. Report separately from native A1. M2 and M3 consume precisely the same pool. Never attribute a change in permitted actions to solver performance.

Save dataset hash, scenario and policy versions, candidate generator version, matrix and rule revisions, objective order and encoded coefficients, seed, solver and library versions, hardware, process limits, phase timings, peak memory, best valid objective and bound, feasibility rates before rejection, funding failures, violations, served count, actual on-time rate and termination reason. Store raw repeated runs with the distribution. No hidden repair.

## Experimental controls and metrics

A1 is arrival dispatch. A2 is a capable phone coordinator or labelled proxy grouping by destination and deadline with capacity, waiting, returns and contact effort. A3 pools at original times. A4 permits voluntary shifts at ordinary prices. A5 adds funded rewards for equivalent opportunities. Cross relevant policies with return work enabled and disabled, identical cancellations, sparse demand, refusal and bulky loads. Keep business demand eligible when linkage is disabled. Compare restarting a phone search against coordinated recovery. Sweep one-hour willingness at 0, 25, 50, 75 and 100 percent using fixed per-actor draws. Report realized counts and actual agreements separately. Vary response assumptions independently. Keep algorithm comparisons separate from policy effects.

Freeze the eligible original cohort at scoring, including refusals, withdrawals, unquoted and incompatible demand. One row per original. Classify full on-time or full late by actual final handoff against original cutoff, then partial for positive incomplete delivery, otherwise cancelled, unserved including closed failures, or unresolved. Keep custody, disruption and refusal flags separately. Undefined denominators return null with reason.

| Result | Computation |
|---|---|
| Fulfilment | Full on-time / eligible originals with all category counts |
| Affordability | Total shipper charges / Σ(delivered kg / 100 × direct km). Also show per request, non-delivery fees and matched cohorts |
| Waiting | Pickup less readiness, confirmation less receipt, decision relative to cutoff and missing counts |
| Use | Σ(onboard kg × km) / Σ(payload × km), similarly space, each direction. Empty km / all km including approach and return |
| Driver | Retained freight less trip expenses, divided by working hours including preparation and waiting. Compare whole days, displaced jobs and individual distribution without double subtraction |
| Recovery | Replacement confirmation less disruption, on-time affected / all affected, uncovered cases, cost and payer |
| Flexibility | Equivalent fixed operating cost less flexible operating cost divided by final accepted absolute shift-hours from nearest original preference boundary. Count once, show discounts separately |
| Integrity and effort | Reconstructible bills / shared bills, comprehension where tested, cap and consent violations, uncovered funds, human minutes, runtime and exhausted budgets |

Report total eligible, ever accepted, rejected, expired, completed and failed distinct originals. Event flags may overlap. Only terminal categories sum to demand. Show charges per eligible request and charges attributable to completed deliveries per completed shipment. Show recovery success both as reconfirmed and as delivered on time over all affected originals. Show coverage before cost. For unequal service use matched deliveries only where costs can be isolated, else mark unavailable. Plot timeline, route loads, personal receipt, constraint witnesses and willingness curves with source labels. Never graph undefined values as zero.

## Selection and comparison safeguards

An option contains the entire set of duties needed to make its terms true. Materialize jointly priced or conditional duties together, including all replacement predecessor IDs, synchronized transfer stops and exact retained obligations. Reject duplicate original service inside an option. Count a transfer chain once. A selected option cannot share a replaced obligation, quote capacity, reward entitlement or original lot with another. For each scarce divisible source apply the budget inequality. Treat locked funds as unavailable except explicitly surrendered balances inside the same atomic exchange. No speculative income. Recompute each leg before and after removing a contingent return with only committed protection usable on its trigger.

Validate continuous duty across the operator's whole ordered day. Pairwise nonoverlap alone misses three 90-minute drives with no qualifying break and a 240-minute limit. When history, cleaning or location creates non-pairwise dependencies, enumerate whole connected resource schedules as options with mutual exclusion for competing schedules on that resource. Include fixed work in the check, excluding it from new service and cost. Otherwise require independently composable blocks. Never call an incomplete encoding exact. Reject arrival slack outside explicit wait or queue. Check stop identity, exactly one pickup or verified initial custody, ordered transfer continuity, exactly one final drop per served original, empty final manifest and every required finish. No retroactive dispatch.

Use separate flags for served and on-time. Compute count from original deadline-qualified new service only. Prioritize affected recoveries before ordinary demand, maximizing on-time recovered count then preferring smallest slack and receipt order. Freeze urgency per snapshot using the tightest remaining hard cutoff less earliest achievable event time from known location, with unknown cases escalated. Apply normal ranking thereafter. A revised late option needs separate authority and never earns on-time credit. CP-SAT fixes each proven stage, using ordered inclusion bits for urgency and final stable option ties. Check integer bounds before encoding. QUBO uses the same bits and bounds, including stable ties, only where representable. For bound B use binary weights 1,2,... through sum 2^k−1 with k=floor(log2(B+1)), plus positive residual B−(2^k−1). Omit zero weights. Require integer penalty violations of at least one before scaling and verify that scaling preserves ordering and penalty margins. Reject unsupported precision or size before sampling. Use tiny common fixtures for the full three-method comparison. Never silently reduce only one method's pool.

Freeze fixed comparison before alternatives. Include every feasible fixed candidate in flexible search. To fund a particular offer, compare its actual pre-credit all-in price with certified least equivalent fixed price for identical lots, commitments, quality, cost inclusions and return setting. Verify simultaneous availability. Establish a minimal enabling subset by retesting subsets of permissions against that improvement. Do not use one flexible winner's reduction on a dearer offer. Incomplete necessity or reference proof suppresses bonus. Diagnostic resource minima use identical service with operating costs only.

## Reproducible policy definitions

Native A1 makes one dedicated offer at a time per request in receipt order, nearest approach metres then stable driver ID, retry next timely feasible driver on refusal. Return-enabled mode may attach a compatible known return with renewed consent. A2 proxy sorts by receiving area, delivery cutoff then receipt, starts with nearest feasible operator and inserts compatible requests in that order by least added travel, then wait, then stable ID. Include waiting and compatible return insertion, log each contact and declared duration. Restart control preserves customer facts but starts a fresh sequential A1 contact search at disruption with the same contact costs, response draws and known resources. Coordinated recovery can contact in parallel. Report contact effort and elapsed time separately.

Use stable scenario keys for all tie breaks and draw keys, never randomized database IDs. Planning input excludes unrevealed events, future-derived hashes, responses and seeds revealing behavior. Apply results at declared virtual latency only after intervening events and revalidation. Compare full policy runs on common exogenous streams. Compare algorithms at identical frozen snapshots separately when earlier decisions diverge. For shared-pool timing generate once per snapshot and charge identical measured build time to each entrant including greedy. Reject results past the remaining budget. Track failed trials separately without dropping cohort rows. A5 reports matched offers and changed opportunities separately. Score positive incomplete delivery against frozen original freight quantity, reporting agreed revisions and gross transport mass separately. Use consistently declared delivered goods mass excluding tare for affordability. Record source and missingness for every denominator.
