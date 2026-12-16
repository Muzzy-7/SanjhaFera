# SanjhaFera | Phase 6 engineering roadmap

**Ready for team review.** The decision requested is approval to start T01 only. No code, installations, migrations, deployments or runtime results belong to this phase.

## Readiness and constraints

The folder contains the historical GAVS_sol.pdf, governing problem_explanantion.pdf section 5.3, PROBLEM_STATEMENT.md, SOLUTION_EVALUATION.md, PRD.md v1.0, the seven corrected design files listed in PHASE_7_KICKOFF.md, ARCHITECTURE_REVIEW.md and README.md. The two PDFs were read via their saved text copies. No required title was missing. No earlier draft or separate research file was present in this folder. The supplied team approval supersedes older pending labels. Revision 1.2 closes F01-F14 at design level. F15 remains field validation. No unresolved design blocker prevents preparation.

Plan for one integrator using Codex with optional separate contributors by specialty. Headcount, skill mix, hours, deadline, actual hardware and spend are unconfirmed. Points express relative review and build effort (2 small, 3 medium, 5 complex), never days. Re-estimate after M1 from completed work and remaining availability. Prioritize the journey when short staffed. Keep every mandatory gate and report schedule risk before promising a date. Reserve a clean machine rehearsal before judging.

Target the approved 64-bit SSD laptop with 16 GB RAM, four Docker cores, no GPU requirement. No paid endpoint, public host or live integration is necessary. Use a connected staging host for packaging and a disconnected local demo. Human comprehension, local prices and willingness remain unmeasured. See ARCHITECTURE_REVIEW sections 16-18.

## Milestones

Predecessors apply to milestone sign-off. Independent cards can start earlier according to their own edges. Each range is inclusive. All member checks and the named final task must pass. Every gate leaves a working increment on the integration branch.

| Gate and effort | Prior | Delivery and integration | Primary requirements | Exit demonstration and risk |
|---|---|---|---|---|
| M1 T01-09 / 31 | None | Lock repository, isolate profiles, connect typed web shell to scoped sessions | FR-48, NFR-02,04,07-09 | T09 proves login/logout and denial. Watch cookie and contract drift |
| M2 T10-18 / 27 | M1 | Connect fictional day and actual supply to assisted and direct demand | FR-01-05,48, BR-01 | T18 proves verified inputs survive reload. Guard time and unit mistakes |
| M3 T19-27 / 34 | M2 | Integrate fixed alternatives, validator, pricing, bounded CP-SAT and explanation | FR-07-11,18-21,50, BR-02,03,05,06 | T27 compares tiny oracle and AC-04. Truncation can hide service |
| M4 T28-36 / 33 | M3 | Join evidence, funding, notifications, consent, custody and settlement | FR-23-26,28,29,31,33,48, BR-08,09 | T36 demonstrates AC-01,08,09,15. Reject stale agreement and duplicate payment |
| M5 T37-43 / 23 | M4 | Integrate revisions, returns, voluntary comparisons and funded credits | FR-06,12-17,22,27, BR-03,04,07 | T43 proves AC-02,03,06,07. Waiting can erase the claimed saving |
| M6 T44-49 / 24 | M5 | Connect disruption to replan, revised consent, transfer and dispute | FR-30,32,35-41, BR-09,10 | T49 proves AC-05,10-13. Never lose a holder or downstream obligation |
| M7 T50-57 / 30 | M6 | Run shared commands under SimPy and compare policies and algorithms in the console | FR-43-47,50, NFR-10 | T57 proves AC-14. Reject unfair pools and unsupported precision |
| M8 T58-63 / 22 | M7 | Integrate optional local help, harden, package and rehearse | All mandatory rows, NFR-01-12, AC-01-15 | T63 reproduces full demo offline. Missing assets or evidence block claims |

## Task graph and execution

PROGRESS.md gives the complete incoming adjacency list derived from TASKS.md. Work down these topological waves, left to right for one contributor. With more contributors split a row across available owners and isolated worktrees. Advance individual branches as soon as their predecessors merge. Never share the compute slot, writable database, wiring or lockfiles. Serialize same-owner tasks if that role has one person.

| Wave | Eligible after earlier waves |
|---|---|
| 1 | T01 |
| 2 | T02 |
| 3 | T03, T04 |
| 4 | T05, T06, T11 |
| 5 | T07, T12 |
| 6 | T08, T10, T20, T21 |
| 7 | T09, T15, T19, T22 |
| 8 | T13, T14, T23, T24, T28 |
| 9 | T16, T17, T50 |
| 10 | T18 |
| 11 | T25 |
| 12 | T26, T29 |
| 13 | T27, T30 |
| 14 | T31, T51, T52 |
| 15 | T32, T33 |
| 16 | T34 |
| 17 | T35 |
| 18 | T36 |
| 19 | T37, T38, T58 |
| 20 | T39, T44 |
| 21 | T40, T47 |
| 22 | T41 |
| 23 | T42 |
| 24 | T43 |
| 25 | T45, T53 |
| 26 | T46 |
| 27 | T48 |
| 28 | T49 |
| 29 | T54, T59 |
| 30 | T55 |
| 31 | T56 |
| 32 | T57 |
| 33 | T60, T61 |
| 34 | T62 |
| 35 | T63 |

One longest weighted chain is T01, T02, T03, T05, T07, T08, T09, T13, T16, T18, T25, T29, T30, T31, T33, T34, T35, T36, T38, T39, T40, T41, T42, T43, T45, T46, T48, T49, T54, T55, T56, T57, T60, T62, T63. Its 131 points are a dependency estimate under unconstrained staffing. Serial effort totals 224 points. Review queues and shared hardware can extend the path.

T03 freezes ports before client and server diverge. Migrations follow T05, T07, T10, T19. Use T11-12 to unblock the independent checker and price work. T50-53 can progress alongside operations. Join at T54 after T49. T58 can run after the first journey. T60 and T61 use separate environments and take turns on the reference host.

## Rehearsal sequence

1. At M4 sign in as separate synthetic principals. Submit and verify two fixed farms, inspect the split, obtain all replies, collect, acknowledge delivery and reconstruct the receipt. Repeat with only a business load. This is the earliest complete journey.
2. Add Ravi, compare 07:25 to the feasible INR 1,200 wait, refuse a change and show contribution falling from +300 to -50. Change capacity to 800 kg. Let judges inspect the rejection.
3. Cancel before pickup, show successful replacement, then the INR 250 gap and no vehicle. Interrupt after pickup and refuse transfer before completing one lot. Display original deadlines and holder history.
4. Replay A1-A5 with returns on/off and one-hour willingness at 0/25/50/75/100 percent. Show coverage before costs. Compare greedy, CP-SAT and QUBO classical annealing on a representable common A3 pool. Display larger failures too. Keep timing separate from policy outcomes.
5. Repeat on restored local images without network, live tiles or model. Use manual read-back, stop list and simulated channels. Do not claim offline participant acceptance. Keep the last verified package available if the judging network fails.

## Readiness audit

Forward dependency check found 63 unique cards, one entry, 35 waves, no cycle and all 62 earlier tasks feeding T63. The TASKS matrix checks 47 mandatory FRs. T63 reruns every row and all NFRs. Phase 5 probes route to T35-36 (F01), T44-49 (F02,08), T28/34/60 (F03-05), T20/27 (F06), T50-57 (F07,11,14), T40 (F09), T13/33/41 (F10), T07/24/61 (F12) and T12/62 (F13).

Keep FR-34,42,49 optional. Exclude field rollout, real payments, guaranteed standby, live channels and selection-only ideas such as a bandit or credit ledger. Record performance misses, unsupported solves, untested speakers and failed recovery explicitly. No runtime acceptance or team approval is implied.
