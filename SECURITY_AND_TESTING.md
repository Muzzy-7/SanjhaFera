# SanjhaFera | Security, recovery and verification
Phase 4 · Revision 1.2 · Verification specification · All checks pending implementation

## Controls

Use fictional identities. Provision individual demo accounts with Argon2id hashes, random opaque server sessions stored by token hash and rotated on login. Use Secure, HttpOnly, SameSite cookies on HTTPS, CSRF tokens, strict origin allowlist and login throttling. Local HTTP exception only on isolated loopback. Proposed limits are 30 minutes idle, eight hours absolute, five failed login attempts per account per minute. Revoke on logout or scope change. Deny by default. Scope every query by world, resource relationship, role and delegation action. Evaluators have no live write rights. An FPO with submit rights cannot sign for a payer. Check grants again at use.

Validate lengths, enums, ranges, display units, JSON schemas, file sizes and event counts. Parameterize queries. Escape untrusted text. Disable arbitrary HTML, model tools, dynamic provider URLs and external scenario references. Treat model output as untrusted. Keep secrets in environment injection outside Git, distinct per environment. No private contact data in prompts, analytics, browser logs or unauthenticated maps. Encrypt stored contacts if introduced using a separately managed key. No production PII in this prototype.

Use structured logs with correlation, actor pseudonym, version, action, duration, status and reason. Never log secrets, session cookies or raw prompts. Record immutable decision evidence separately. Proposed demo retention is seven days for diagnostic logs, 24 hours for retry responses and through review for synthetic run evidence. Expire sessions independently. Keep audit and disputed records together until authorized dataset retirement. No production retention policy assumed.

## Failure and restoration

| Failure | Required behaviour |
|---|---|
| Connection lost after commit | Reuse command key, refresh authoritative state and show uncertain until verified |
| Outbox failure | Retry after 1, 5 and 20 seconds bounded by cutoff, escalate promptly to assigned contact. Track sent, acknowledged and unreachable separately |
| Database unavailable | Reject writes, show unavailable, never confirm from cache |
| Worker death | Reclaim expired lease, invalidate stale snapshot, retry once if deadline remains. Record abandoned trial separately |
| Solver failure | Use only validated fallback for interactive work. Preserve benchmark failure |
| Model, map or provider offline | Structured form, textual itinerary and local simulated channels remain usable |
| Delay or withdrawal | Alert immediately, evaluate both legs, seek distinct lots or timely standby and replacements. Expose remaining gap |
| Post-collection breakdown | Verify holder, location and condition. Record agreed transfer from actual location. Escalate unresolved custody |
| Restart | Load persistent state, process missed cutoffs and unresolved alerts, reconcile reservations and deduplicate pending effects |

Before judging export a consistent PostgreSQL backup and matching immutable fixtures, configuration versions and hashes. Restore to a new isolated volume with delivery disabled. Check schema, cohort counts, ledger balance, active intervals, custody chain, session invalidation and pending alerts before switching. Never overwrite the only working volume. Reconcile any post-backup actions with participants before resuming commitments. A snapshot alone cannot recover later writes.

## Test architecture

pytest for domain and optimization examples. Hypothesis for generated capacity, deadline, allocation and transition invariants. Test PostgreSQL on a real disposable database with independent concurrent connections. Validate OpenAPI responses and TypeScript types against fixtures. Vitest and Testing Library cover pending and inaccessible states. Playwright drives distinct participant sessions. Compare tiny cases against an independent exhaustive oracle, including deliberately corrupted solver output. Inject clock offsets, repeated events, worker termination and network interruption. Keep raw inputs, versions, expected and actual output, exceptions and timings per test. Every mandatory PRD functional row is also its own acceptance assertion.

| AC | Fixture and decisive assertion | Layer |
|---|---|---|
| 01 | Assisted read-back and two fixed neighbours, no shift credit | API and browser |
| 02 | Ravi 85 minutes, ₹1,200 feasible unchanged quote removes saving | Oracle and pricing |
| 03 | Farmer and driver decline, ordinary priority and neighbour option survive | State |
| 04 | 800 kg limit, bulky crates, blocked access and unknown compatibility each fail distinctly | Property |
| 05 | Ten extra minutes rejects before commit and alerts after departure, 07.35 stays late | Replay |
| 06 | Test ordinary, ₹70 funded, zero funding, uneven paise, joint reward and ceiling | Ledger properties |
| 07 | Return +₹300, −₹50, delayed and absent variants preserve outward commitments | Unit and replay |
| 08 | Business-only 11.30 succeeds, 12.15 fails noon deadline | Browser |
| 09 | Reply exactly at expiry, stale edit, lost response, simultaneous last approvals for same operator on different vehicles and vice versa | Concurrent DB and API |
| 10 | Willing funded replacement requires all affected decisions and notifications | Browser |
| 11 | ₹250 gap, no dealer diversion, no vehicles and partial coverage count original lots once | Integration |
| 12 | Midway transfer requires matching holder, two acknowledgements and tracked return obligation | State and DB |
| 13 | Payer withdrawal, excess crates, 290 of 300 kg and disputed balance | API and DB |
| 14 | A1–A5, three methods, willingness sweep, masked future events, invalid and exhausted results, undefined zero-hour ratio | Replay |
| 15 | Cross-role ID substitution denied, aggregate bill reconstructible, model cannot expose peer information | API and browser |

## Non-functional checks

| NFR | Owner and evidence |
|---|---|
| 01 | UI. Observe representative first-time submission and assistance. Report untested if unavailable |
| 02 | UI. Complete refusal, failure and expiry with sound, colour and icons removed |
| 03 | Pricing and validation. Independent receipt reconstruction, rejection witness and user comprehension separately |
| 04 | Booking. Drop connection on commit and payment. Exactly one durable effect |
| 05 | Planning. Record host, cold and warm runs, median, p95 and misses against ten seconds over 20 reference runs. Repeat with assistant loaded |
| 06 | Database. Barrier-synchronized conflicting approvals yield at most one active reservation |
| 07 | Access. Inspect all payer projections and notifications for peer details |
| 08 | Access. Forge identities, grants, terms, custody and assistant instructions. Preserve original records |
| 09 | UI and communications. Disconnect before expiry, retry before and after, verify pending and fallback |
| 10 | Replay. Compare normalized event hashes and report variation across timed and stochastic trials |
| 11 | Audit. Reconstruct term revisions, decisions, withdrawal, transfer and final outcome |
| 12 | Finance. Recompute component and funding totals with independent rational arithmetic |

Correctness requires zero unauthorized or unfunded confirmations, known constraint breaches, unexplained charges, duplicate commitments, omitted original demand or mislabelled evidence. Demonstrate both positive and limiting cases. Report any missed target. No field impact follows from a passing synthetic run.

## Proposed release checks for revision 1.2

These engineering targets refine the PRD for verification. No pass or measured hardware result is asserted. Reference profile is a 64-bit laptop with 16 GB RAM, four CPU cores available to Docker, SSD and no required GPU. Record actual CPU model, OS, power mode, container limits and model loaded. Use PRD §12 with three villages, one mandi, dealer, packing unit, six farmers, four operators and three vehicle profiles. Report mismatched hardware separately.

| Check | Proposed threshold and failure response |
|---|---|
| NFR-05 latency | Routine planning p95 ≤ 10 seconds over 20 warm changes. Separately report cold run and every miss. Stop search before response deadline and disclose partial status |
| Compute isolation | One compute slot across demo profiles on a host. Set child memory budget 2 GiB and compute container limit 4 GiB. Abort on limit, reject late output by lease ID and restart. Disable optional model under contention |
| Timeout and cancellation | Supervisor requests stop, terminates unresponsive child within one second, records TIMED_OUT or ABORTED. Keep termination outside user response path. Never accept stale results |
| NFR-04,06 | 100 synchronized races per operator, vehicle, lot and fund. Zero conflicts committed. Replay each accepted key ten times with exactly one effect. Block release on divergence |
| NFR-12 | Zero paise difference per leg, booking and posted journal. Test concurrent ₹70 draws against ₹100, partial consumption, expiry, refund and duplicate reversal. Roll back imbalance |
| Feasibility | Zero invalid confirmations. Mutate a valid route independently for excess mass, volume, incompatibility, reversed precedence, missing unloading, overrun, skipped break, road closure, double reservation and driver conflict. Require rejection witness for each |
| Recovery | Every affected original has outcome or explicit unresolved status. Zero holder changes on booking alone. Require linked transfer or escalation before closure |
| NFR-10 | Identical normalized deterministic traces on three fixed-work repeats. Report distributions for ten seeded stochastic trials and timed runs separately. Flag mismatch |
| NFR-07,08 | Zero unauthorized operations across role and environment matrix. Attempt simulated write to LIVE, cross-funded draw, benchmark reset and replay token reuse. Database must deny direct connections outside role |
| NFR-09 offline | On disconnected machine complete intake, booking, receipt, cancellation, failure and replay without model or tiles. Missing package blocks offline sign-off |
| NFR-11 | Reconstruct every accepted revision, decision, reservation, financial movement and lot transfer in all 15 fixtures. Missing evidence blocks release |

Use independently written validator checks and tiny-instance oracle without generator pruning or shared constraint predicates. Share only raw schemas, versioned data and units. Test interruption after commit before outbox delivery, expired holds during lock contention, partial withdrawal, unreachable recipient, overnight market closure, invalid local time, reward expiry, reversal race and transfer rejection. Include correlation ID, job ID, snapshot hash, solver status, model version and termination cause in diagnostics. Redact personal facts.

## Independent review checks

Deny access across cases even inside one world. Seed explicit coordinator scopes. Reauthorize retries, polling, notifications, downloads and assistant references against current membership. Invalidate pending authority on revocation under the writer gate. No role can attest as both unrelated parties. Limit concurrent planning to one active job per caller and a bounded queue of eight per profile. Reject excess with 429. Cap scenario JSON at 2 MiB and 10,000 events and assistant input at 4,000 characters as adjustable demo limits. Do not render raw model responses. Bind extracted values to quoted source spans and approved location codes. Ambiguous units, mixed languages, impossible dates or absent evidence require clarification. Keep model local, optional and disconnected from commands.

| Design probe | Required evidence |
|---|---|
| Requester differs from payer | Both reconstruct the lot price including residual paise. Neither sees other lots' contacts |
| Edit, revocation, cancellation, expiry or withdrawal races final acceptance | Preserve the winning order, incident after confirmation where applicable, no stale confirmation or leaked holds |
| Competing acknowledgements via two routes and new references | Single posting per matched evidence, no excessive refunds or late journal lines |
| Recovery next morning, transfer fails | New response cutoff, preserved original deadline, existing holder and reserved resources protected |
| Three consecutive short duties, independently valid | Reject cumulative excess without qualifying break in all methods |
| Delayed worker after lease replacement, scheduler restart | Only current generation publishes. Preserve actual timing of missed deadlines |
| Re-key same scenario, change hidden future demand | Same visible choices and tie order before reveal under fixed work |
| Text suggests a changed unit or invented price | Clarification or authoritative template, no acceptance or mutation |

Reference checks for the design include [PostgreSQL transaction isolation](https://www.postgresql.org/docs/current/transaction-iso.html) and [OWASP authorization guidance](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html). These checks remain specifications.
