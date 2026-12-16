# SanjhaFera | Product requirements

**GAVS 5.3 · Applied AI Systems · Phase 3 · 15 December 2026**  
**Version 1.0 · For final team review**  
The product direction has been accepted for drafting. Final document approval is pending.

## 1. Executive summary

A farmer needs a decision before hiring labour. A packing unit needs its crates before work begins. A tempo owner needs to know when the vehicle will be free and what the entire job pays. SanjhaFera coordinates those decisions on one village cluster–mandi corridor.

Start with a workable plan at the requested times. Test whether a voluntary change improves it. Price the work, including any return delivery, and obtain agreement before promising collection. If the driver cancels, keep the original requests and seek feasible replacements. Explain any shortfall before asking anyone to pay more.

**The decisive demonstration** is a replay of the same market day. A judge can change one constraint and observe the resulting commitments, prices and delivery outcomes. Removing a restriction may reduce the value of flexibility to zero. A credible demonstration must show that result too.

## 2. Product vision and objectives

Enable farmers and rural businesses to arrange affordable, timely freight while willing transporters choose economically worthwhile work. The complete service would operate with local partners, actual quotations, accessible communication and verified handoffs. The prototype exercises these decisions under declared conditions on one corridor.

Protect confirmed obligations first. Among feasible new arrangements, prefer more on-time original requests, then lower total all-in shipper charges for equivalent coverage, then less empty travel. For equal service counts with different customers, favour earlier decision deadlines, then earlier delivery deadlines, then earlier request receipt. Compare cost savings only for equivalent deliveries. This ordering is a prototype policy for review. It cannot override consent, an agreed ceiling or a hard constraint.

Primary outcome is on-time fulfilment across all eligible demand. Secondary outcomes include affordability, waiting, vehicle use, driver contribution per hour and recovery. No field improvement is assumed.

## 3. Source documents and governing constraints

| Key | Source | Authority |
|---|---|---|
| G | problem_explanantion.pdf, p. 1, GAVS 5.3 | Governs scope, affected groups, field questions and benchmark guidance. Every shared shipper sees how their charge was set. Every transporter chooses the work. |
| P | PROBLEM_STATEMENT.md, revision 1.1, §§1–12 | Approved problem, operating economics, evidence requirements and measures. Team confirmation supersedes the older pending label. |
| S | SOLUTION_EVALUATION.md, approved 15 December 2026, §§3–14 | Governs independent business requests, voluntary changes, two-way feasibility, funding, recovery and experiments. |
| O | GAVS_sol.pdf, pp. 1–2 | Original selection commitments retained where consistent with G, P and S. |
| H | solution_Evaluation_previous_draft.md | Historical only. No compulsory standby, assumed platform subsidy or ban on standalone business trips. |

G prevails in a conflict. S refines O. Scheduled departures are optional coordination opportunities. No departure schedule, reward, refusal penalty or universal freight tariff is imposed by the brief. The three-way comparison is a team commitment. Quantum hardware is optional.

## 4. Target users and responsibilities

| Participant and objective | Provides and does | Receives and decides |
|---|---|---|
| Farmer seeking timely market delivery | Confirms lot, packaging, access, time limits, buyer and labour decision deadline. Hands over identified goods. | Reviews fare, alternatives, timing and changes. Chooses whether to share, shift, accept or withdraw. |
| Informal tempo or tractor operator seeking worthwhile work | Declares each vehicle, duties, availability, compensation, base and next commitment. Reports collection, delay, custody and delivery. | Reviews complete stops, time, pay by leg and expected finish. Accepts or declines each job and replacement. |
| Dealer, supplier or trader dispatching freight | Confirms release time, cargo, loading support, destination and payer. Releases goods. | Chooses shared, return or independent carriage and approves changed terms. |
| Small factory or rural unit needing materials or dispatch | Can initiate either direction. Identifies supplier, receiving hours, operational deadline and freight payer. | Receives a commitment or timely failure, approves terms if paying and acknowledges receipt if receiving. |
| FPO or authorised coordinator assisting participation | Reads back details, records whose authority applies, contacts participants and follows unresolved cases. | Sees only assigned cases and outstanding actions. Cannot manufacture consent or waive charges. |
| Buyer, mandi agent or other recipient | Supplies receiving constraints, confirms handoff time, quantity and condition. | Receives expected arrival and changes. May report discrepancies without a full account. |

One person may perform several roles. Identify one freight payer per shipment for this prototype. When requester, payer or release contact differ, verify authority, payer agreement and release feasibility separately. Name a disruption contact before confirmation.

## 5. End-to-end product workflow

1. **Request.** Confirm the read-back and decision deadline. Reject contradictory or incomplete information with a reason and a correction opportunity.
2. **Availability.** A willing operator declares vehicle, duties and constraints. Availability alone authorises no assignment.
3. **Original arrangement.** Consider known independent and shared alternatives, including waiting and alternative stop orders. Preserve existing commitments.
4. **Alternatives.** Test voluntary changes and return work separately and together. Recheck every affected stop and participant.
5. **Offer.** Show each participant their terms, expiry, accountable contact and cancellation conditions. Record replies against those exact terms.
6. **Commitment.** Recheck availability, feasibility, funding and agreements. Confirm the whole dependent group together. Notify each participant of the result by their decision deadline.
7. **Execution.** Identify each lot, confirm custody and quantity, communicate delays and acknowledge each delivery. Treat return freight as its own shipment.
8. **Recovery.** On disruption preserve current custody and commitments, seek alternatives and obtain fresh agreement where needed. Report failure promptly if no option remains.
9. **Closure.** Record actual outcomes, payment status, disputed amounts, final empty movement and individual receipts. Preserve missed commitments after closure.

**Shipment lifecycle.** Draft → requested → proposed → awaiting agreement → confirmed → collected → delivered → closed. A refusal or expired proposal returns still-eligible demand to requested. A disrupted commitment enters recovery required with its custody history intact. Recovery can restore an agreed journey or end with an explicit failure. A voluntary withdrawal is cancelled. A request without an acceptable arrangement by its decision cutoff is unserved. A collected lot cannot be closed as unserved while custody remains unresolved. Record incomplete delivery, actual disposition and any open dispute independently of journey completion.

## 6. User journeys

### One illustrative market morning

The evening before market day, Ravi submits directly. An FPO assists Kumar and reads back his request. Lakshmi confirms separately. All three require a decision by 9 PM and completed unloading by 7:30 AM. Each has 300 kg of tomatoes. A 1,000 kg tempo has sufficient usable crate space. The mandi is 25 km away. These are synthetic inputs.

Ravi prefers 5 AM, can accept 6 AM and has a declared 90-minute collection-to-unloading limit. Kumar and Lakshmi are ready from 6 AM and already accept sequential pickups through 6:20 AM. A 5 AM collection followed by waiting until the shared run would exceed Ravi’s limit. A dedicated early vehicle could unload by 6:30 AM. Verify these alternatives concurrently before claiming savings.

| Time | Participant outcome |
|---|---|
| Before 9 PM | Each farmer accepts a specific charge and window. The driver accepts the whole itinerary. The dealer and packing unit confirm release and receiving conditions. |
| 5:30 AM | Driver begins preparation. Count approach time and distance. |
| 6:00, 6:10 and 6:20 AM | Collect Ravi, Kumar and Lakshmi in order. Ten minutes per stop include handling and local movement. |
| 6:30–7:25 AM | Depart, travel 40 minutes and complete 15 minutes of unloading. Buyer acknowledges three separate lots. Ravi spends 85 minutes in transit and unloading. |
| 7:25–7:45 AM | Reach the dealer and collect 500 kg of empty reusable crates after release at 7:30 AM. Check usable space even for empty crates. |
| 8:40–9:00 AM | Packing unit acknowledges delivery by 8:40 AM before its 9 AM deadline. Driver returns to base by 9 AM. Count the last empty segment. |

Only five minutes remain before market cutoff. An additional ten minutes of expected unloading invalidates the plan before confirmation. If the delay occurs in transit, report the risk immediately and record actual lateness.

### Independent business journey

On a day without farm demand, a packing unit requests crates by noon. Its supplier confirms a 10 AM release. A willing operator can collect at 10:15 AM and finish at 11:30 AM. Confirm after the payer and operator agree. If the only vehicle can reach the unit at 12:15 PM, report no on-time option. A later delivery needs explicit revised terms and retains the original deadline for evaluation.

### Cancellation branch

At 5:30 AM the accepted driver withdraws. Alert all three farms and the dealer. A replacement 20 minutes away needs to depart by 5:40 AM to reach Ravi by 6 AM even before uncertainty. The driver asks ₹1,450 and refuses the return. The coordinator seeks alternatives in parallel. The ₹250 gap requires funded protection or revised agreement. The dealer’s separate ₹400 cannot cover it. Section 11 specifies the failure outcome.

## 7. Prototype scope

| Priority | Capabilities and rationale |
|---|---|
| MUST HAVE | Direct and assisted intake, independent business freight, vehicle availability and eligibility. Without these the demonstration omits real participants. |
| MUST HAVE | Fixed-time pooling, optional changes, physical and deadline checks, transparent funded pricing, two-way economics, explicit acceptance and expiry. These decisions establish the product claim. |
| MUST HAVE | Lot handoffs, disruption handling, revised consent, receipts and unserved outcomes. These expose the consequences of shared commitments. |
| MUST HAVE | Editable scenarios, comparative replay, three-way benchmark and flexibility experiment. Judges must be able to change inputs and inspect failures. |
| SHOULD HAVE | Bilingual and voice-assisted confirmation, corridor visualisation, funded standby, detailed reweigh review, missed-message drill and additional cargo profiles. They strengthen realism. Basic assisted read-back, quantity checks and response protection remain mandatory. |
| COULD HAVE | Extra corridors, languages, recurring preferences, historical summaries and additional fairness comparisons after the core cases pass. |
| OUT OF SCOPE | See §15. Concentrate effort on decisions that change shipment outcomes. |

## 8. Functional requirements

M means mandatory. S means desirable if time permits. Each row specifies affected users, required behaviour with constraints, and an observable acceptance test. Section 9 applies to all offers, including replacements.

### Intake and supply

| ID | Priority · User | Behaviour and constraint | Pass condition |
|---|---|---|---|
| FR-01 | M · Shipper | Capture origin, destination, contacts, payer, goods, quantity, packaging, space, handling, access and willingness to share. | Missing destination or space information prevents matching and identifies the omission. |
| FR-02 | M · Shipper | Record five timing decisions separately under BR-01. | Ready after latest pickup is rejected. A valid preference does not become a delivery deadline. |
| FR-03 | M · Shipper, FPO | Read back and verify the submitted request, including units and location. | An unverified assisted request remains a draft. |
| FR-04 | M · Transporter | Declare base, vehicle suitability, payload, usable space, availability, duties, expected pay and other jobs. | An unavailable vehicle is excluded while another eligible vehicle remains available. |
| FR-05 | M · Business | Allow independent requests in either direction. | A funded business-only job can be confirmed without farmer demand. |
| FR-06 | M · Shipper | Allow edits or withdrawal and reassess dependent offers. | A changed quantity invalidates obsolete terms and preserves original history. |

### Coordination

| ID | Priority · User | Behaviour and constraint | Pass condition |
|---|---|---|---|
| FR-07 | M · Shippers | Establish feasible requested-time arrangements before attributing gains to shifts. | Two compatible neighbours share without moving either requested window. |
| FR-08 | M · Driver | Check weight and usable space on every segment. | A 900 kg group fails on an 800 kg vehicle even if the final segment is empty. |
| FR-09 | M · All | Enforce cargo suitability, stacking, compatibility and physical access. | Unknown compatibility or a blocked pickup excludes that combination. |
| FR-10 | M · Shipper | Account for travel, queues, handling, waiting and the required handoff. | A 7:10 arrival with 7:35 unloading fails a 7:30 unloading deadline. |
| FR-11 | M · Driver | Protect both vehicle and operator availability through the required finish. | One driver cannot simultaneously confirm two vehicles for overlapping jobs. |
| FR-12 | M · Shipper | Compare a proposed change with viable alternatives including waiting. | An unchanged ₹1,200 shared plan yields zero freight saving against a ₹1,200 shifted plan. |
| FR-13 | M · Shipper | Offer exact revised pickup, price, deadline and expiry. | Declining preserves original eligibility and priority. |
| FR-14 | M · All | Price jointly required changes once and secure all affected agreements. | Two essential shifts cannot each claim the entire joint saving. |

### Return work and money

| ID | Priority · User | Behaviour and constraint | Pass condition |
|---|---|---|---|
| FR-15 | M · Dealer, driver | Check release, prior unloading, travel, delivery and next work. | A 1 PM release cannot fit before a 10 AM commitment requiring the driver elsewhere. |
| FR-16 | M · Driver | Explain added pay, expense, time and known displaced contribution. | ₹400 extra less ₹100 expense and ₹350 forgone yields −₹50. |
| FR-17 | M · All | Support an empty return and protect independently viable outward work. | Removing the return removes its income and retains a funded outward journey. |
| FR-18 | M · Payer | Allocate freight using BR-06 and disclosed cost components. | Recalculation reproduces each charge to the paise. |
| FR-19 | M · Payer | Explain common charge, own basis, extras, adjustments and final amount. | An equal ₹400 share less ₹60 shows ₹340 and the reason. |
| FR-20 | M · All | Reconcile committed sources and uses before confirmation. | An uncovered ₹250 prevents confirmation. |
| FR-21 | M · Shipper | Distinguish available quotes, estimates, ceilings and unavailable comparisons. | A missing solo option produces no invented saving. |
| FR-22 | M · All | Name and verify each reward or subsidy source. | A declined funding contribution cannot remain in the confirmed offer. |

### Agreement and confirmation

| ID | Priority · User | Behaviour and constraint | Pass condition |
|---|---|---|---|
| FR-23 | M · Driver | Disclose stops, cargo, duties, finish, pay per leg and cancellation terms. | Refusal creates no booking and does not demote future offers. |
| FR-24 | M · Shipper | Obtain explicit agreement to applicable terms before expiry. | Silence and late responses cannot confirm a proposal. |
| FR-25 | M · All | Separate proposals, partial agreement and confirmation. | One missing essential acceptance blocks the dependent group. |
| FR-26 | M · All | Recheck eligibility, funding and availability at confirmation. | A competing commitment prevents double-booking. |
| FR-27 | M · All | Require affected parties to accept changed terms. | A revised fare cannot inherit the old agreement. |
| FR-28 | M · Shipper | Issue confirmation or a reasoned outcome by the decision deadline. | An unresolved proposal expires by that deadline and records notification status. |

### Execution and recovery

| ID | Priority · User | Behaviour and constraint | Pass condition |
|---|---|---|---|
| FR-29 | M · Shipper, driver | Record each collected lot, quantity, condition, time and custody. | Three farm lots remain independently traceable after loading. |
| FR-30 | M · Driver | Recheck quantity changes against all remaining commitments. | Extra crates that would displace booked cargo are excluded. |
| FR-31 | M · Recipient | Acknowledge actual time, quantity, condition and discrepancy. | Receiving 290 of 300 kg records a 10 kg shortage. |
| FR-32 | M · All | Notify affected parties of a credible delay promptly. | A known threatened cutoff produces an alert before closure. |
| FR-33 | M · Payer | Issue an individual receipt with accepted adjustments and payment status. | A delivery acknowledgement alone never marks payment received. |
| FR-34 | S · Coordinator | Support reweigh evidence and review. | Conflicting weights remain disputed until parties record a resolution. |
| FR-35 | M · All | Identify every dependent shipment after cancellation or no-show. | Three farms and the return customer appear in the impact review. |
| FR-36 | M · Shipper | Keep shipment identity, original deadlines and terms in recovery. | No customer re-enters a request or becomes a second evaluation case. |
| FR-37 | M · All | Evaluate available standby, replacements, separate lots and later feasible options. | A replacement missing a hard cutoff is excluded from on-time proposals. |
| FR-38 | M · Driver | Obtain voluntary acceptance from each replacement. | A replacement refusal cannot create an assignment. |
| FR-39 | M · Shipper | Disclose revised terms, added cost and funding. | Higher charges require explicit agreement and respect applicable ceilings. |
| FR-40 | M · All | Locate collected cargo and establish custody before transfer. | A breakdown midway starts recovery from the actual location. |
| FR-41 | M · All | Record recovery failures and actual deadline outcomes. | Successful late delivery remains late against the original deadline. |
| FR-42 | S · Coordinator | Distinguish standby reservation, activation, compensation and release. | A standby vehicle outside the dispatch cutoff is unavailable for that recovery. |

### Evaluation and access

| ID | Priority · User | Behaviour and constraint | Pass condition |
|---|---|---|---|
| FR-43 | M · Evaluator | Replay equivalent demand under the approved comparisons. | No method sees a shipment before its arrival. |
| FR-44 | M · Evaluator | Isolate pooling, shifts, rewards and return work. | Each comparison can change one intervention while holding the others fixed. |
| FR-45 | M · Evaluator | Vary willingness to shift by one hour. | Zero willingness produces zero shifted hours and an undefined dividend. |
| FR-46 | M · Evaluator | Preserve all original eligible requests and refusal history. | Outcome counts reconcile to the original cohort even after retries. |
| FR-47 | M · Evaluator | Label synthetic, estimated and observed inputs and outputs. | A synthetic run is identifiable as such in every result summary. |
| FR-48 | M · Participant | Permit assisted confirmation within recorded authority. | An FPO can submit on behalf of a farmer but cannot accept an unauthorised price. |
| FR-49 | S · Participant | Support equivalent bilingual intake and confirmation. | Equivalent requests preserve location, units, quantity and time limits. |
| FR-50 | M · Evaluator | Report elapsed time, violations, service and budget exhaustion. | A fast invalid result is recorded as invalid and cannot win on speed. |

## 9. Business rules and constraints

### BR-01 · Time and readiness

Use one declared local date and time zone. A request specifies earliest physical readiness, preferred collection instant or window, latest acceptable pickup, required final handoff deadline and latest booking decision. The preference must lie between readiness and latest pickup. Decision must precede collection. Pickup means start of collection. Deadline means completion of the named event, normally completed unloading. Equality at a limit passes. Expiry itself is excluded from the reply window.

Record any stricter time-on-board limit separately, starting at pickup. Include handling, queues, access, travel, unloading and declared uncertainty allowances. Unknown essential times require clarification. A pickup outside the preferred window requires explicit agreement even if within the outer limits. A new collection point requires consent and disclosure of additional work or expense.

### BR-02 · Capacity and compatibility

Use consistent declared units. After every stop, total loaded weight and total required usable space must each fit. Include packaging in transported weight, declare tare assumptions and reserve space for stacking and handling restrictions. Check access, permitted combinations and suitability for subsequent cargo after unloading. Unverified suitability blocks that combination. A partial shipment cannot count as full delivery. The prototype may separate different lots across vehicles but keeps each booked lot intact unless a revised quantity is explicitly agreed.

### BR-03 · Original plan and flexibility

Respect fixed times and existing agreements. Consider accessible dedicated service, existing shared quotes, feasible waiting, alternate stop orders and available departures using only simultaneous information. Record the best feasible comparison found and its limitations. Claim optimality only when established. No missing quote becomes a saving.

Offer a shift only if it improves feasible coverage or produces a measured cost or charge improvement after added work. Show any extra waiting. If the change newly enables service without an equivalent priced reference, describe the service gain and leave monetary saving unavailable. Declining preserves the request, never guarantees the previous vehicle and never changes future priority. Do not escalate a reward following refusal.

### BR-04 · Independent return economics

The driver sees the empty-return alternative, expected finish, operating expenses and known displaced work. Incremental value equals extra retained pay minus extra trip expenses minus contribution forgone. Show unknowns explicitly. Do not propose a known loss as a beneficial return. Reassess after terms change. Protect commitments against the driver's stated minimum compensation and availability.

Count approach, positioning, waiting, unloading and the drive back to base. A later return offer needs fresh driver and relevant customer consent. If the outward plan depends on return income, require committed protection covering its loss before confirmation. Default to independently funded legs. A return withdrawal cannot silently increase outward charges.

### BR-05 · Quote boundaries

Compare like-for-like cargo, date, service, loading and vehicle conditions. Show available solo and existing shared options separately from estimates. A quote is not a reservation. For the prototype, enforce the lower of an agreed payer ceiling and any verified applicable solo ceiling when present. Do not invent a ceiling where neither exists. Revise or reject an unfunded split. An available better shared alternative must remain visible.

### BR-06 · Shared price calculation

Identify the agreed freight charge for each leg, including any quoted empty positioning. Exclude separately attributed items from common charges. Use agreed segment amounts where supplied. Otherwise allocate the leg’s common charge across loaded segments in proportion to travel distance. This spreads included empty positioning across carried work. If all loaded distances are zero, require an explicit charge allocation before quoting. Never charge the same expense twice.

For each loaded segment, calculate each onboard lot’s weight divided by payload and its occupied space divided by usable space. Use the larger fraction as its capacity measure. Divide the common segment charge in proportion to those measures among onboard lots only. Add individual handling and detours once to the responsible payer. Disclose any shared service fees and allocate them on their stated basis. A component without an agreed basis blocks confirmation.

Round each allocated component down to whole paise, distribute residual paise by largest fractional remainder, then earliest request receipt and stable request reference for ties. Apply the same rule to reward contributions and credits. Respect ceilings after rounding.

**Check.** For a 1,000 kg vehicle with 10 usable space units, loads of (300 kg, 3), (200 kg, 4) and (300 kg, 3) have measures 0.30, 0.40 and 0.30. One common ₹1,000 segment costs them ₹300, ₹400 and ₹300. Each physical total must still fit independently.

### BR-07 · Rewards and financial integrity

Ordinary shared pricing is the default. In the funded experiment, the maximum reward pool is 10% of the positive reduction in equivalent all-in customer charges before rewards, rounded down to paise. This is a provisional test condition. No verified equivalent reference, no monetary reward. Treat jointly required shifts as one change. Divide credits equally among necessary shifting payers. Contributors are other benefiting payers who consent, each capped at their ordinary saving and any tighter agreed ceiling. Use proportional contributions based on available headroom. Reduce the pool to available committed funding. If all funding is declined, an ordinary offer remains possible with explicit acceptance. Never pay for a declaration alone.

For each dependent booking, total final payer charges plus committed external funding must equal driver compensation plus other agreed costs. Reconcile leg-specific funds separately. No assumed subsidy. Any external contribution needs an identified source, amount and applicable conditions.

| Illustrative Phase 2 offer | Unchanged arrangement | Ordinary charge | Agreed adjustment | Final charge |
|---|---:|---:|---:|---:|
| Ravi | ₹900 | ₹400 | −₹60 | ₹340 |
| Kumar | ₹500 | ₹400 | +₹30 | ₹430 |
| Lakshmi | ₹500 | ₹400 | +₹30 | ₹430 |
| **Total** | **₹1,900** | **₹1,200** | **₹0** | **₹1,200** |

The ₹60 example is a separately agreed illustration. The 10% test with full funding uses ₹70, yielding ₹330, ₹435 and ₹435. Both sum to ₹1,200. Neither reward increases the ₹700 reduction. If an unchanged waiting option costs ₹1,300, the reduction is only ₹100 and the test cap is ₹10. A ₹1,200 waiting option makes both zero. Freight charge reductions are distinct from operating cost savings.

### BR-08 · Acceptance, expiry and changes

Each proposal identifies its response deadline, no later than the earliest dependent decision deadline or last feasible dispatch. A response must arrive before expiry. No reply, delivery failure or availability declaration constitutes consent. Verify the payer, requesting party or authorised representative, release arrangements and driver. Acceptance of an expired or superseded offer is invalid.

Changes to pay, price, duties, cargo, collection point, route affecting work, timing, recipient commitment or transporter require renewed agreement from affected parties. Retain unaffected terms. Keep an existing viable booking until an accepted replacement takes effect or disruption makes it impossible. No simultaneous conflicting confirmations. An independently viable subgroup can receive a new offer after refusal.

### BR-09 · Collection, settlement and disputes

Verify each lot before accepting custody. For the prototype, the accepted fare reserves booked capacity. A smaller actual lot does not automatically change the price unless the accepted terms include quantity-based repricing. Disclose this before acceptance. Reject excess beyond booked capacity unless feasibility and changed terms are accepted. Record the original quantity and actual shortage separately.

Use simulated payment acknowledgement after handoff. No automatic debit, cancellation fine, replacement charge or payout for incomplete work. Apply only previously disclosed, accepted compensation terms. Default cancellation charge is zero. Show any uncovered cost and unresolved liability. A disputed sum stays open until the parties agree or it is referred for external resolution. A custody acknowledgement does not prove initial readiness.

### BR-10 · Disruption and decision deadlines

Treat a reported withdrawal, inability to meet a commitment or missed agreed latest arrival without contact as a disruption. Do not wait for a missed pickup if delay is already known. Contact affected parties and check feasible options concurrently. Prioritise the least remaining time to a hard deadline, then original request order. Recheck both legs, funding and consent. Stop offering an option after its latest feasible dispatch. Mark the original outcome against its original deadline even after a revised agreement. Record communication attempts and distinguish sent, acknowledged and unreachable.

## 10. Non-functional requirements

All are mandatory prototype checks. Performance and usability targets are provisional evaluation conditions.

| ID · Concern | Expected behaviour and verification |
|---|---|
| NFR-01 · Usability | A first-time shipper can submit and confirm a representative request using ordinary terms or authorised assistance. Observe task completion, errors and help needed. Report untested if no representative participant is available. |
| NFR-02 · Accessibility | Provide readable equivalents for critical audio, colour and icon cues. Verify offer, refusal, expiry and failure remain understandable without those cues. |
| NFR-03 · Explainability | An independent reviewer can reconstruct each charge and identify the binding reason for a rejected case. Test a user’s explanation separately from arithmetic correctness. |
| NFR-04 · Reliability | Repeat interrupted confirmation or payment acknowledgement. Exactly one commitment or acknowledgement survives. |
| NFR-05 · Performance | Aim for a usable routine planning response within 10 seconds on the §12 reference day. This keeps live judge changes practical. Record environment, repeated timings and misses. Separate benchmark runs from interactive responses. |
| NFR-06 · Integrity | Attempt simultaneous conflicting approvals. At most one incompatible commitment can be confirmed. |
| NFR-07 · Privacy | A payer sees their own calculation and aggregate basis without unrelated identities, phone numbers or private terms. Inspect another payer’s permitted view. |
| NFR-08 · Security | Attempt unauthorised changes to another participant’s price, custody or acceptance. Reject the action and preserve the original record. |
| NFR-09 · Low connectivity | Interrupt a response. Show uncertain or pending delivery until verified, allow safe retry before expiry and support authorised contact fallback. Never assume success. |
| NFR-10 · Reproducibility | Replay identical conditions. Reproduce deterministic results or report controlled variation for repeated stochastic runs. |
| NFR-11 · Accountability | Reconstruct who accepted which terms, when they changed, who held the goods and how the disruption ended. |
| NFR-12 · Financial accuracy | Independently verify component totals, residual paise, ceilings and funding across original and replacement offers. |

## 11. Failure scenarios and expected behaviour

| Event | Required outcome |
|---|---|
| Thin demand, unknown cargo suitability or impossible access | Explain the binding constraint. Seek a suitable vehicle, agreed collection point or independent quote. Record unserved by cutoff if none works. |
| Refusal, silence or missed message | Try permitted alternatives or coordinator contact. No penalty or inferred consent. Expire invalid offers. |
| Shipper withdraws or goods are late | Preserve unaffected commitments. Seek substitute freight or reprice with consent. Identify uncovered cost before proceeding. |
| Excess quantity, shortage or damaged goods | Record actual condition and custody. Protect reserved space, record accepted quantity and leave disputes visible. |
| Driver cancels before pickup | Seek standby where funded, another willing operator or separate carriage for distinct lots. Check actual dispatch time and reprice. |
| ₹1,450 replacement against ₹1,200 | Show ₹250 uncovered. An equal increase would put each neighbour above ₹500. Disclose the comparison and enforce any accepted ceilings. No replacement until feasible and funded. |
| Breakdown after collection | Establish location, holder and condition. Agree on a feasible transfer and acknowledge both custody changes. If none exists, escalate to the named contact and keep the case open until disposition is known. |
| Return customer withdraws | Recalculate the original journey without that income. Apply only agreed protection. Seek another return or record empty travel. |
| Queue grows after departure | Notify participants, record revised expectations and actual outcome. A 7:35 finish remains late against 7:30. |
| Partial recovery or no feasible replacement | Record each lot separately. Tell uncovered customers promptly and preserve failed outcomes even if other lots succeed. |
| Payment or quantity disagreement | Retain accepted evidence and disputed balance. No automatic reassignment of liability. |

## 12. Data and simulation requirements

Use a synthetic reference day with three villages, one mandi, one nearby dealer, one packing unit, six farmers, four transporters and two or three vehicle profiles. Include the §6 morning, other demand arriving later, an independent business case and a no-return variant. The sizes keep a live replay inspectable. They do not limit future service.

- **Must genuinely operate:** editable demand and availability, feasibility decisions, alternatives, pricing, reconciliation, consent, expiry, custody, recovery, receipts and comparable evaluation. Changing an input must change the decision where the applicable rule requires it.
- **May be simulated:** clock, movement, travel and queue times, communication delivery, payment acknowledgement, participant replies and disruptions. A message being sent and a person agreeing are separate events.
- **May be synthetic:** participants, dates, capacities, access, crate profiles, distances, costs, bids, local alternatives and behaviour. Label each scenario and report. Use fictional contacts.
- **Required for replay:** original request set, arrival and decision times, accessible quotes, handling assumptions, constraints, availability, known commitments, operating expenses, cancellation times, response assumptions, reward policy, evaluation budget and sources. Preserve all changes and outcomes.
- **Evidence discipline:** distinguish observed, quoted, estimated, simulated and unavailable values. Use matched conditions across comparisons. Hide future requests and disruptions until they occur. Repeat variable runs with recorded conditions and report variation and run count. Do not assign zero to an unknown cost.

## 13. Success metrics and baseline comparisons

### Comparison design

| Comparison | Controlled question |
|---|---|
| A1 · Arrival order | Offer each request to the nearest feasible available driver by pickup travel distance, trying the next after refusal. Track failures. |
| A2 · Local coordination | Give a capable coordinator the same contacts, request arrivals, deadlines and capacity. Allow phone pooling, waiting and return search. Report effort. Label a simulated proxy and keep observed local results separate. |
| A3 · Fixed-time pooling | What changes when compatible requests share at their requested times, including feasible waiting? |
| A4 · Voluntary changes | Hold ordinary pricing rules fixed. What improves when customers accept an alternative pickup? |
| A5 · Funded rewards | Compare equivalent shift opportunities with and without BR-07 rewards. Measure additional accepted changes and completed deliveries. |

Repeat relevant comparisons with and without return work and with identical disruption times. Compare recovery with the customer restarting a phone search under equivalent conditions. Include sparse demand, bulky loads, refusal and late cancellation. Use willingness levels of 0%, 25%, 50%, 75% and 100% for a one-hour change. Report realised counts for small cohorts and distinguish willingness from actual acceptance. Vary behavioural assumptions separately. A scripted increase in acceptance proves no behavioural effect.

Independently compare simple dispatch, classical CP-SAT and quantum-inspired QUBO with simulated annealing. Apply the same information timing, applicable constraints, time budget and independent feasibility checks. Report runtime, budget exhaustion, valid service, violations and failures even when simple dispatch wins. No invalid outcome qualifies as a successful plan.

### Measurement rules

Freeze eligible demand before scoring. Include all original valid in-scope requests as they arrive, even incompatible, refused, withdrawn, unquoted or unmatched cases. Separately report invalid submissions with reasons. Count a shipment once irrespective of proposals, recovery or transfers. At evaluation close classify each as full on-time, full late, partial, cancelled, unserved or still unresolved. Use actual delivered quantity first, then cancellation or unserved status for undelivered closed cases. Keep refusal and recovery as separate event flags. A driver cancellation alone does not cancel the shipment.

| Outcome | Measure |
|---|---|
| On-time fulfilment | Complete handoffs by original deadline divided by all eligible original requests. Report outcome counts and coverage alongside cost. |
| Affordability | Total shipper charges divided by delivered quintal-km. Use delivered kg divided by 100 times direct origin-to-destination km. Report charges per request, non-delivery fees and comparable delivered cohorts separately. |
| Waiting and certainty | Actual pickup minus readiness, request to confirmation time and decision relative to the labour or business cutoff. Report missing pickups separately. |
| Utilisation | Sum of onboard kg × segment km divided by sum of payload capacity × segment km. Repeat for space. Report each direction separately including empty segments. |
| Empty movement | Empty km and empty km divided by total vehicle km, including approach, repositioning and final return to base. |
| Transporter economics | Freight retained minus trip-specific expenses, before fixed ownership costs. Divide by working hours including preparation, travel, loading and waiting. Report individual and fleet-day totals, displaced jobs and any separate delivery avoided. |
| Return value | Compare the same driver’s day with and without return work. Do not subtract displaced earnings twice. A freed vehicle earns nothing unless other work occurs. |
| Recovery | Time to replacement confirmation, affected lots delivered on time divided by all affected originals, failed cases, extra cost and payer. Report unrecovered cases separately from time averages. |
| Flexibility dividend | Fixed-time operating cost minus flexible operating cost for equivalent deliveries, divided by accepted absolute shift-hours relative to original preferences. Measure from the nearest preferred window boundary. Count each final agreed shift once. Report discounts separately. |
| Transparency and choice | Reconstructible shared bills divided by shared bills, participant explanations where tested, cap breaches, unapproved assignments and unfunded obligations. |
| Human and planning effort | Coordinator minutes, elapsed planning time, services completed, invalid plans and exhausted budgets under matched conditions. |

Any zero denominator is undefined. For unequal service, show coverage differences first and use a matched subset for like-for-like savings. Never claim improvements by omitting difficult cases.

**Driver check from S §10.** ₹1,200 less ₹700 over three hours gives ₹500 contribution or ₹166.67/hour. ₹1,600 less ₹800 over 3.5 hours gives ₹800 or ₹228.57/hour. The added ₹300 becomes a ₹50 disadvantage if another job worth ₹350 is displaced. These illustrative figures establish neither profit nor adoption.

## 14. Acceptance criteria

All mandatory row tests in §§8 and 10 apply. Execute the following integrated cases and retain inputs, expected result, actual result and exceptions. These are specifications for future verification. No pass is claimed.

| ID | Test | Required observable outcome |
|---|---|---|
| AC-01 | Two fixed-time farms and an assisted request | Two compatible shipments share, read-back is verified and no shift is credited. |
| AC-02 | Replay §6 with and without Ravi’s limit | Original case can achieve 7:25. With a feasible ₹1,200 waiting quote, attributable freight saving falls to zero. |
| AC-03 | Decline Ravi’s shift, then refuse a driver offer | Preserve neighbours’ feasible option and Ravi’s original request. Neither refusal reduces priority. |
| AC-04 | Change capacity to 800 kg, then test bulky or incompatible cargo separately | Reject each invalid combination for the correct reason. |
| AC-05 | Add ten minutes before confirmation, then during transit | First plan rejected. Second run reports threatened and actual late delivery. |
| AC-06 | Replay ₹1,200 pricing, funded reward, no funding and uneven paise | Reproduce BR-06 and BR-07 totals, identify who pays and prevent an unfunded bonus. |
| AC-07 | Test profitable, displaced, delayed and absent return work | Show ₹300 incremental contribution, then −₹50, timing conflict and empty return respectively. |
| AC-08 | Remove all farm demand | Confirm a viable standalone business request. Reject a noon commitment with 12:15 completion. |
| AC-09 | Expire a reply, interrupt confirmation and attempt concurrent bookings | No inferred acceptance, duplicate charge or conflicting commitment. |
| AC-10 | Cancel before pickup with a willing, timely, fully funded replacement | Reconfirm changed terms, update all affected parties and measure recovery time. |
| AC-11 | Use the ₹1,450 replacement, then remove all feasible vehicles | Expose ₹250 gap, protect dealer funds and report individual failures without duplicate demand. |
| AC-12 | Break down after collection and transfer one lot | Track location, custody, recipient outcomes and remaining return obligation. |
| AC-13 | Withdraw a payer, add excess crates and dispute a shortage | Recheck economics and space, reject unauthorised extras and preserve unresolved balances. |
| AC-14 | Run A1–A5, the three-way benchmark and willingness sweep | Match input conditions, retain failures, report runtime and show undefined dividend at zero hours. |
| AC-15 | Review receipts and permissions across roles | Reproduce personal charges without disclosing unrelated private details. Reject unauthorised changes. |

**Correctness gate.** Zero confirmed assignments without required consent, known hard-constraint breaches at confirmation, unexplained charges, unfunded commitments, unauthorised changes, duplicate commitments, omitted eligible requests or synthetic results presented as field observations.

**Demonstration gate.** Show all mandatory behaviours, including both successful and unsuccessful recovery. For each claimed benefit present a credible positive case and a limiting case. Report neutral or adverse comparisons. Any missing demonstration remains unverified.

**Field gate.** Agree locally on worthwhile savings, delay tolerance and minimum earnings before judging a pilot. No percentage saving, adoption rate, guaranteed recovery or commercial return is a prototype acceptance threshold.

## 15. Out-of-scope capabilities

Exclude nationwide operations, live continuous tracking, production payments and identity verification, guaranteed capacity or recovery, universal standby, platform-funded shortfalls without commitment, automated liability or insurance decisions, bidding markets, priority credits, personal incentive learning, cancellation prediction and blockchain settlement. No deployment, commercial validation or claim of reduced spoilage is implied.

## 16. Assumptions, dependencies and unresolved decisions

| Item | Prototype position | Evidence or decision still needed |
|---|---|---|
| Corridor and demand | One synthetic cluster and mandi with independent business demand. | Name a reachable cluster, crops, vehicle types, supplier and actual rural-unit request. Keep incompatible demand. |
| Local logistics | Declared timings, handling, access and suitability. | Reconstruct successful and failed trips. Verify farm access, packaging, labour, queue and receiving times. |
| Quotes and fairness | BR-05 to BR-07 govern the demonstration. | Compare actual part-load, full-trip and existing pooled quotes. Ask who should cover detours, withdrawal and quantity changes. |
| Funding | Assume no implicit subsidy. Test zero and non-zero coordination costs. | Obtain coordination, weighing, standby, activation and cancellation costs and identify actual payers. |
| Participation | Scripted responses only where clearly labelled. | Observe responses to specific offers, comprehension, coordinator effort and driver alternatives across a full working day. |
| Prototype defaults for review | Priority ordering in §2, distance-based segment allocation, paise rounding, booked-capacity fare, zero default cancellation charge and 10% experimental cap. | Final team review covers these choices. None is a field-validated tariff or contractual guarantee. |

The field study must answer all six GAVS questions. Record vehicle search and waiting time, fill on both legs, cancellation outcomes, willingness to share and preferred cost split, return-job discovery, and comparable part-load versus full-trip prices. Include the value of buyer certainty, credit or immediate payment when comparing trader collection. Record observed behaviour separately from interview estimates.

## 17. Requirements traceability

Ranges are inclusive. Section 3 defines source keys. Section 14 provides the integrated checks.

| Governing need | Source | Functional requirements | Verification |
|---|---|---|---|
| Timely freight for farms and rural businesses | G, P §§1–5, S §§7–8 | FR-01–07, FR-10, FR-28 | AC-01, AC-05, AC-08 |
| Physical and scheduling feasibility | P §7, S §8 | FR-08–11, FR-26, FR-30 | AC-04, AC-05, AC-09, AC-13 |
| Additional value of voluntary shifts | O pp. 1–2, S §§9–10 | FR-12–14, FR-44–45 | AC-02, AC-03, AC-06, AC-14 |
| Empty distance, driver choice and earnings | G, P §6, S §10 | FR-15–17, FR-23, FR-38 | AC-03, AC-07, AC-10 |
| Transparent bills and funded commitments | G, P §7, S §10 | FR-18–22, FR-33, FR-39 | AC-06, AC-11, AC-15 |
| Consent and continuity of commitments | G, S §§3, 8, 11 | FR-23–28 | AC-03, AC-09, AC-10 |
| Handoffs, discrepancies and recovery | G, P §4, S §§8, 11 | FR-29–42 | AC-05, AC-10–13 |
| Inclusive, authorised participation | O p. 1, S §§8, 12 | FR-03, FR-48–49 | AC-01, AC-15, FR-49 language test |
| Comparative evidence and honest reporting | G, P §§9–11, S §13, O p. 2 | FR-43–47, FR-50 | AC-14 and §13 |
| Usability, access, integrity and privacy | G boundaries, P §7, S §§8, 11 | NFR-01–04, NFR-06–09, NFR-11–12 | §10, AC-06, AC-09, AC-15 |
| Performance and repeatability | P §11, S §13 | NFR-05, NFR-10 | §10, AC-14 |

## 18. Approval status

| Decision | Status |
|---|---|
| Phase 1 problem and Phase 2 solution | Team-approved |
| Consolidated product definition | Accepted as the basis for this document |
| PRD version 1.0, including §16 defaults | **Awaiting final team review and approval** |
| Prototype verification and field validation | Pending. No results claimed. |
| Phase 3 completion | Requires explicit approval of this document |
| Phase 4 | Not authorised |
