# SanjhaFera | Solution evaluation

**GAVS 5.3 · Applied AI Systems · Phase 2 · 15 December 2026**  
**Team decision — Approved.** SanjhaFera will coordinate rural freight around delivery deadlines. Scheduled departures are one way to bring compatible loads together. Field validation remains open.

## 1. Executive summary

A farmer needs to know whether a vehicle will arrive in time, what the trip will cost and what happens if the driver cancels. A tempo owner needs to know whether the whole journey is worth accepting. A dealer or small factory may have goods moving in the opposite direction.

SanjhaFera brings those decisions together. It first finds the best available arrangement at the requested times. If changing a pickup would create additional savings, it offers the affected customers a specific time and price. It also looks for paid work on the return journey. Each shipper can explain their bill, and the driver chooses the work.

**The test of success** is whether more shipments reach their destinations on time at an affordable cost while willing drivers earn enough for their time. A fuller vehicle is useful only when it serves those outcomes.

**Judge’s verdict — proceed to define the product, with a narrower claim.** The proposal is credible as a way to find and recover feasible journeys. Its strongest claim still needs proof. A flexible booking earns credit only for the improvement over the best practical plan that keeps existing pickup times. A bonus earns credit only for the extra participation it produces beyond ordinary shared pricing.

## 2. Original proposed solution

The selection submission, `GAVS_sol.pdf` (pp. 1–2), proposed a village-to-mandi freight timetable. Farmers would request transport by voice, phone or through a Farmer Producer Organisation (FPO). After confirming the request, SanjhaFera would combine compatible loads and compare the cost with and without a pickup change. A farmer could accept a cheaper time or decline.

The service would attach dealer or factory deliveries to the return leg and show drivers a roster of two-way journeys with earnings. Weight-based shares, a solo-price ceiling, discounts and future priority credits would reward cooperation. Pickup and delivery confirmations, receipts and a search for standby or later vehicles would support completion and recovery.

The submission also proposed learning which incentives to offer, predicting cancellations and simulating one corridor to compare dispatch methods. Its central question was how much additional value a voluntary change in pickup time could create.

## 3. Alignment with the official problem statement

The governing brief is `problem_explanantion.pdf`, GAVS 5.3, p. 1. The team-approved `PROBLEM_STATEMENT.md`, revision 1.1, defines the working scope.

| GAVS concern | How SanjhaFera responds |
|---|---|
| Small loads incur high charges | Combine compatible shipments and compare each quote with realistic local alternatives. |
| Produce waits and rural units lack materials | Work back from market entry, unloading or production deadlines. Include unserved requests in results. |
| Vehicles return empty | Seek paid work in the opposite direction and calculate the effect on driver earnings and time. |
| Cancellation forces customers to start over | Retain the shipment details and coordinate replacement offers across affected customers. |
| Informal operators must participate willingly | Work with known drivers, FPOs and dealers. Show duties, timing and pay before acceptance. |

**Two mandatory boundaries apply throughout.** Every shared-trip shipper sees how their own price was determined. Every transporter, including a replacement, freely accepts or declines the work. Neither refusal nor declining a timing change reduces future access to offers.

## 4. Critical evaluation of the original solution

The strongest idea is comparing arrangements before asking anyone to change plans. That comparison can reveal a journey that would otherwise require two vehicles. It can also reveal when a change is pointless because the same people could already share.

Three weaknesses could undermine the whole service. A fixed departure can miss the auction even when the farmer accepts the pickup. A discount can leave a gap between customer payments and driver compensation. A paid return can displace a better job. The refined approach checks delivery feasibility, funding and the driver's alternative before confirmation.

Pooling also concentrates risk. One cancellation can disrupt several farms and a return customer at once. The service must help recover those shipments and report any missed commitments honestly.

### What would make a judge reject this idea?

| Challenge | What would settle it |
|---|---|
| “Why can’t an FPO do this with a phone group?” | Give a local coordinator the same requests, deadlines and driver contacts. Compare on-time outcomes, total charges and coordinator minutes. If the phone group matches them for less effort, use it and narrow the service to any remaining gap. |
| “Who creates the first match when nobody has signed up?” | Start with a recurring market day where a willing FPO or trader already knows shippers and drivers. Seek one supplier with recurring village deliveries. If independent requests rarely overlap even there, a larger contact list alone will not rescue the model. |
| “Why would a driver help you eliminate a paid trip?” | Compare the full day for all affected drivers, including the one whose job disappears. Count a freed vehicle as earning nothing unless replacement work exists. Report the distribution of gains and losses. |
| “Is the AI doing anything useful?” | Test whether planning jointly beats a coordinator who groups by destination and deadline, checks capacity and calls drivers. If they tie, prefer the simpler method. Test voice assistance separately on confirmed quantities, locations and deadlines. |

## 5. Existing alternatives and their limitations

A trusted driver who combines neighbouring loads by phone is the strongest local comparison. An FPO may already coordinate volumes. A trader collecting at the farm may also provide credit, immediate payment or a certain buyer. A lower freight quote alone may give a farmer little reason to switch.

[Trukky](https://www.trukky.com/loni-transport-services) advertises part-load and full-load booking. [TrucksUp](https://trucksup.com/benefits-of-online-truck-booking/) describes finding return loads on preferred routes. [e-NAM](https://enam.gov.in/eNAM-Logistics-Providers) lists logistics providers that connect agricultural users with fleet owners. This corrects the original submission's claim about e-NAM.

These public descriptions establish advertised capabilities. Local coverage, prices and reliability remain unknown. SanjhaFera earns a place only where coordinating timing, both directions or recovery improves on what participants can already arrange.

## 6. Significant weaknesses and assumptions

The service depends on enough compatible demand, realistic travel and unloading estimates, reachable participants and willing vehicle owners. Actual volumes can differ from bookings. A discount may be worth less than rescheduling labour. A dealer's goods may be ready too late. One shared journey can also displace paid work for another driver.

The economics of coordination, standby time, cancellations and disputed quantities remain open. No platform subsidy, guaranteed replacement, universal tariff or measured adoption rate is assumed. The earlier Phase 2 draft is historical reference material.

## 7. Recommended refined solution

**SanjhaFera is a rural freight coordination service.** Farmers, dealers and small businesses can each initiate a shipment. The service finds a willing vehicle, checks which shipments can travel together, offers worthwhile timing changes and searches for compatible work on the way back.

Start with one village cluster and its mandi or nearby commercial area. Early morning may concentrate produce demand. Other journeys follow the needs of buyers, suppliers and rural units. A business can start a journey even when no farmer is travelling that day.

A planned departure helps neighbours coordinate. A confirmed journey means the route works, the payments cover the agreed work and the required participants have accepted. Customers must know when they will receive a decision so they can arrange labour or seek alternatives.

## 8. Complete end-to-end operating mechanism

### From request to commitment

1. **Understand the shipment.** The shipper describes the goods, quantity, crates or dimensions, pickup access, destination and handling needs. Separate when the goods will be ready, when pickup is preferred, the latest acceptable pickup and the final delivery deadline. Read the details back by voice, phone, message or through an FPO representative.
2. **Find a journey at the requested times.** Check willing vehicle availability, usable space, payload, stacking and cargo compatibility. Follow the proposed stops in order, allowing for loading, travel, unloading and queues. Confirm relevant market cutoffs with the buyer or mandi contact. Offer farm collection where practical and agree on any alternative collection point.
3. **Look for a better arrangement.** Compare the existing plan with a small timing change. Include the extra stop and waiting costs. Offer a specific price, pickup window and delivery commitment only when the change helps. A refusal preserves the original request. A solo estimate does not reserve a vehicle.
4. **Consider the return while planning the outward trip.** Check when the vehicle will be free, when the supplier can release the goods, where the delivery ends and what the driver would otherwise do. A later return offer needs fresh consent. Protect the original deliveries.
5. **Agree on the complete job.** Show the driver stops, cargo, loading duties, time, payment by leg and expected finish. Show each shipper their price calculation and confirmation deadline. Confirm only after the people concerned agree and the money reconciles. If a return payment is essential to viability, its loss must be covered by an agreed, funded arrangement before relying on it.

### From collection to completion

6. **Collect and identify each shipment.** Agree on the quantity and condition, keep lots distinguishable and resolve discrepancies before accepting extra goods. Communicate delays early.
7. **Complete both directions.** Acknowledge each handoff with the recipient, including quantity and any shortage or damage. After unloading, collect the accepted return goods, deliver them and account for any remaining empty travel back to the driver's base.
8. **Settle and explain.** Confirm payment using the agreed method. Each receipt shows the shared charge, allocation basis, own share, adjustments and final amount. Identify any estimate and any outside funding. Keep other customers' personal details private.

### One morning on the corridor

All times, distances, prices and quantities in this example and section 10 are hypothetical. Assume three nearby farms, a mandi 25 km away, compatible crates and a suitable 1,000 kg tempo. Each farm has 300 kg of tomatoes. All must finish unloading by 7:30 AM.

For this example assume produce can safely wait at the farm until 6 AM, but Ravi requires unloading within 90 minutes of collection because the tempo lacks the farm’s covered storage. This illustrative condition must be checked locally. The previous evening, Ravi requests 5 AM and can accept pickup by 6 AM. Kumar and Lakshmi prefer collection around 6 AM and accept sequential stops through 6:20 AM. They can already share. Ravi receives an offer to join them at 6 AM for ₹340. The other two agree to ₹430 each. The driver accepts the complete job before the farmers' labour-booking deadline.

| Time | Journey |
|---|---|
| 6:00–6:30 AM | The driver collects Ravi's crates first, then Kumar's and Lakshmi's. Each stop allows ten minutes for collection and local movement. |
| 6:30–7:10 AM | The tempo carries 900 kg to the mandi. |
| 7:10–7:25 AM | The buyer receives the three lots. Only five minutes remain before the deadline. |
| 7:25–7:45 AM | The driver reaches a nearby dealer and collects 500 kg of empty reusable crates. |
| 7:45–8:40 AM | The driver travels to a rural packing unit and hands over the crates before its 9 AM deadline. |
| By 9 AM | The driver returns to base. The last stretch counts as empty travel. |

The five-minute margin makes this a fragile plan. If local queues regularly exceed the allowance, arrange earlier collections with consent or reject the combination. A plausible timetable alone cannot establish reliability.

### Try to break the journey

**Why not collect Ravi at 5 AM and wait?** With the other farms ready at 6 AM, even leaving their area at 6:20 AM gives a 7:15 AM unloading finish. That is 135 minutes after collection and violates the assumed 90-minute limit. At 6 AM collection, the proposed 7:25 AM finish takes 85 minutes. Assume a dedicated 5 AM trip can unload by 6:30 AM and the market accepts early deliveries.

Remove that limit and price the waiting option again. If the same driver will collect at 5 AM, wait and complete the shared trip for ₹1,200, the shift saves **₹0** in freight. If waiting costs ₹1,300 in total, the shift saves **₹100**. Only when the ₹1,900 alternative really is the cheapest feasible unchanged-time plan can the full ₹700 be attributed to flexibility. Require comparable, concurrently available quotes and check other stop orders first.

**What if unloading takes ten minutes longer?** The 7:35 AM finish misses both the market cutoff and Ravi’s assumed limit. If that delay is credible, reject this plan unless a revised journey can absorb it. Moving Ravi alone ten minutes earlier can worsen his time on board. Recheck every constraint after each change, including the return customer’s deadline.

## 9. Core innovation and differentiation

**What becomes possible if one customer can move pickup slightly, and who benefits?** SanjhaFera answers that question against a feasible existing arrangement. It can share the gain with the person who makes the change possible. It then applies the same reasoning to a return delivery from the driver's perspective.

Ordinary pooling remains useful when everyone has fixed times. An explicit reward is optional when sharing already offers a compelling saving. The added value of flexibility must be demonstrated separately from pooling and return work. No claim of market exclusivity is made.

## 10. Stakeholder value and economic logic

### What the farmers pay

Assume Ravi has an available ₹900 individual quote. Kumar and Lakshmi already have a ₹1,000 shared quote. The combined three-stop quote is ₹1,200 including agreed handling. Equal loads and similar service justify equal starting shares in this example.

| Farmer | Existing arrangement | Base share | Agreed adjustment | Final charge | Saving |
|---|---:|---:|---:|---:|---:|
| Ravi | ₹900 | ₹400 | −₹60 | ₹340 | ₹560 |
| Kumar | ₹500 | ₹400 | +₹30 | ₹430 | ₹70 |
| Lakshmi | ₹500 | ₹400 | +₹30 | ₹430 | ₹70 |
| **Total** | **₹1,900** | **₹1,200** | **₹0** | **₹1,200** | **₹700** |

Kumar and Lakshmi each agree to contribute ₹30 toward Ravi's reward because they still save ₹70 each. The driver receives ₹1,200. The ₹60 redistributes part of the ₹700 reduction in customer charges. Counting it as additional savings would double-count the benefit. The change in actual operating costs requires separate evidence.

For different cargo, use occupied capacity and identifiable extra handling or detours to explain the split. Compare with credible solo and existing shared options. If a promised ceiling leaves a funding gap, revise the proposal or decline it. Farmers should also consider labour changes, waiting and likely sale proceeds.

### Does Ravi need the ₹60 reward?

At ₹400 each, Ravi already saves ₹500 and the others save ₹100 each. If Ravi accepts that arrangement, the bonus creates no extra match. If the personal cost of changing his plans is ₹530, he loses ₹30 at the ordinary split and gains ₹30 with the reward. Above ₹560 even the rewarded offer leaves him worse off. These are hypothetical decision points, not observed preferences.

**Recommended interpretation of the approved incentive.** Use the ordinary shared split as the reference. Evaluate a published, consistently applied reward for a change that enables additional sharing. Compare acceptance with and without the reward on equivalent offers. Do not pay for simply declaring an inconvenient preferred time, escalate the reward after a refusal or promise separate bonuses against the same saving. When several people must move, price the group change once and obtain all affected parties’ consent. If strategic timing claims or disputes outweigh additional matches, retire the bonus and keep voluntary timing choices.

### What the return adds

Assume the dealer's alternative costs ₹700. The dealer pays ₹400 and saves ₹300. The packing unit receives its crates before work begins. The driver incurs ₹100 extra expense and gives up no other job.

| Driver outcome | Empty return | Paid return |
|---|---:|---:|
| Freight receipts | ₹1,200 | ₹1,600 |
| Trip-specific expenses | ₹700 | ₹800 |
| Contribution before fixed ownership costs | ₹500 | ₹800 |
| Working time, including preparation from 5:30 AM | 3 hours | 3.5 hours |
| Contribution per working hour | ₹166.67 | ₹228.57 |

The driver gains ₹300 before fixed costs. If the return displaces another job worth ₹350 in contribution, accepting it leaves the driver ₹50 worse off. Declining is rational even though the vehicle will travel empty.

The example excludes service fees and assumes all freight payments go to the driver. Coordination, paid standby and recovery costs need an identified payer before any commercial promise. FPOs and mandi contacts may benefit from fewer separate arrangements, but their time also has a cost.

### Can the service afford to coordinate this trip?

The example passes every rupee to the driver. It leaves **₹0 for coordination**. Suppose calls and weighing support cost ₹90 and one in ten journeys needs ₹300 of extra recovery spending. The assumed average funding need is ₹120 per journey. An illustrative ₹40 charge per farmer leaves savings of ₹520, ₹30 and ₹30. If Ravi also bears the ₹530 inconvenience above, he now loses ₹10 and the match may collapse. A ₹210 total fee shared equally eliminates both neighbours’ savings entirely.

These are stress tests, not an adopted tariff or cancellation rate. Obtain a real coordination quote and test all-in prices before claiming viability. An FPO contribution counts only if it agrees to fund the work. Average recovery cost also does not guarantee cash to pay for a replacement on the day.

## 11. Important failure scenarios and limitations

| Situation | Response |
|---|---|
| Ravi declines or has no flexibility | Keep Kumar and Lakshmi's feasible shared option. Continue seeking Ravi's original time without reducing his priority. |
| Demand is thin or cargo does not fit | Check spare capacity, another acceptable departure or a dedicated quote. Report no match by the decision deadline if none works. |
| Dealer is ready at 1 PM and the driver has a 10 AM commitment | Seek another willing driver. Preserve the viable outbound journey. If a return customer withdraws, apply only agreed protection and disclose any uncovered gap. |
| Driver cancels before collection | Contact feasible replacements, including paid standby where available. Consider splitting shipments by urgency. Recheck deadlines, price and consent for both legs. Report failures promptly. |
| Vehicle breaks down after collection | Establish where the goods are, who holds them and their condition. Arrange an agreed transfer if possible. Update recipients and reassess the return booking. |
| A farmer withdraws or the actual load differs | Seek compatible replacement freight or revise the arrangement. Require agreement for extra charges or quantities. Apply only previously agreed compensation. Record any unmet commitment. |
| A message is missed or a quantity is disputed | Try a call or local coordinator. Confirm receipt of changes. Recheck quantity and handoff evidence before resolving disputed charges. |

A replacement that misses a deadline is still a missed delivery. Count each affected original request once, even if several recovery attempts were made.

### Cancellation drill — what is actually protected?

Suppose the driver cancels at 5:30 AM. A replacement asks ₹1,450 for the same outward work and declines the return. The existing outward charges leave **₹250 uncovered**. The dealer’s ₹400 payment belongs to a delivery that still needs a driver. It cannot be spent twice. If the extra ₹250 were divided equally, each neighbour would owe about ₹513.33, above their former ₹500 alternative.

First check whether a willing replacement can reach Ravi by 6 AM and still finish on time. A vehicle 20 minutes away must leave by 5:40 AM at the latest, even before allowing for uncertainty. Alert customers immediately and seek alternatives in parallel. Use agreed protection only if funded. Otherwise obtain explicit agreement on a feasible revised price, split the loads or report failure. Seek separate coverage for the dealer. Record replacement time, added cost, who paid and each original deadline outcome.

**The promise is coordinated recovery.** A firm guarantee of the same fare or arrival time would require separately funded protection. Prior to confirmation, identify who will contact participants and what happens to agreed payments if a shipment cannot be completed. A pickup acknowledgement alone cannot prove when goods first became ready.

## 12. Changes from the original solution and their rationale

| Decision | Reason |
|---|---|
| Organise around deadlines and use common departures where useful | Protect auction and production deadlines while retaining the benefit of concentrated demand. |
| Allow independent business shipments in both directions | Rural units have their own time-critical needs and can initiate viable trips. |
| Keep voluntary shifts and fund rewards explicitly | Isolate their value and prevent unexplained shortfalls. |
| Explain prices using capacity and extra service where relevant | Weight alone can misrepresent bulky loads or additional stops. |
| Remove refusal penalties and defer priority credits | Protect voluntary choice and avoid displacing urgent shipments. |
| Plan both legs together while testing each commitment | A speculative return or a long wait can undermine the whole trip. |
| Use targeted standby and active recovery | Universal backup reservations can consume scarce vehicles and require compensation. |
| Keep accessible booking and confirmation. Defer learned discounts and cancellation predictions | Confirming accurate details has immediate value. Personalised decisions need evidence and fairness checks. |

## 13. Outstanding validation requirements

**Field evidence.** Name one accessible cluster and mandi, one or two crops and local vehicle types. Reconstruct completed and failed trips with farmers and drivers. Record search time, fill on both legs, comparable part-load and full-trip prices, actual sharing rules, cancellation outcomes and how drivers found return work. Include one real small-unit request and its supplier's readiness even if it cannot be served.

Verify road access, loading help, market queues, confirmation deadlines and how people respond to a concrete change in time and price. Distinguish stated willingness from actual acceptance. Compare driver earnings across the working day, including displaced work. Identify who pays for coordination, standby and shortfalls.

**Demonstration.** Replay the same requests against nearest available willing driver in arrival order, observed local practice, fixed-time pooling and voluntary shifts. Test each relevant arrangement with and without return demand. Keep future requests hidden until they arrive. Include zero flexibility, thin demand, bulky cargo, refusal and late cancellation.

Retain the submitted comparison of simple dispatch, classical CP-SAT and quantum-inspired QUBO with simulated annealing. Give each the same information, time budget and feasibility rules. Report violations, runtime and service outcomes even if the simplest method wins. Quantum hardware is optional.

Measure on-time deliveries over all eligible requests, unserved loads, waiting and recovery time, charges per shipment and delivered quintal-kilometre using direct distance, utilisation by direction, empty kilometres and driver contribution per hour. Vary willingness to shift by one hour. Divide the difference in total operating cost between fixed-time and flexible pooling by accepted shift-hours for equivalent service, reporting customer discounts separately. With zero shifted hours the ratio is undefined.

**Protect the comparison.** Hold the original request set fixed. Count refusals, unmatched shipments and failed recoveries, even when the service declines to quote. Report unavailable alternatives as unavailable. Never convert a missing quote into an invented saving. Compare like-for-like deliveries and report coverage alongside cost. Track empty distance on every segment, including the trip to the first farm and the final drive home.

| Claim | Decisive comparison |
|---|---|
| Coordination helps | Local practice versus coordinated fixed-time sharing, including human effort |
| Timing helps | Best fixed-time plan including feasible waiting versus voluntary shifts at ordinary prices |
| A reward helps | Same shift opportunities with and without a funded incentive, measuring extra completed journeys |
| Return work helps | Same driver’s day with and without the job, including displaced work and any separate delivery avoided |
| Recovery helps | Same cancellation time and available vehicles, comparing customer phone search with coordinated recovery |

When behaviour is simulated, vary acceptance assumptions independently. Programming simulated customers to accept rewards more often cannot establish that real customers will. A corridor passes only if the observed improvement matters to participants after fees and delay costs, with no forced assignments, unexplained bills or unfunded commitments.

**Evidence that would change the decision.** If trusted local arrangements perform equally well for less, narrow the service to a demonstrated gap. If shifts add no value, retain fixed-time coordination without incentives. If return work is scarce, remove assumed return income. If viable prices or deadlines cannot be achieved, reconsider the corridor. Agree locally on worthwhile savings, delay and earnings before judging results.

## 14. Final recommendation and approval status

**The team approved Option B, rural freight coordination, on 15 December 2026.** This document supersedes the earlier Phase 2 draft. The approved direction retains voluntary timing changes, transparent cost sharing, two-way planning, independent business demand and active cancellation recovery. Scheduled departures support the service where demand warrants them.

**Phase 2 review conclusion.** Proceed to product definition with the approved direction. The judge’s challenges and sensitivity examples are evaluation guidance. They establish no new tariff, guarantee or cargo rule. Approval covers the product direction and operating principles. The illustrative figures, local demand, willingness to participate, commercial sustainability and recovery performance remain unverified. No simulation or pilot results are claimed.
