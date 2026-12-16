# SanjhaFera agent instructions

Coordinate rural freight on one synthetic corridor. Test when voluntary timing flexibility makes a feasible shared journey cheaper. Preserve independent business freight in either direction, empty returns, driver choice, individual calculations and honest failure reporting.

## Authority

Use problem_explanantion.pdf section 5.3 for official boundaries, PROBLEM_STATEMENT.md and SOLUTION_EVALUATION.md for rationale and PRD.md for behaviour. Apply corrected revision 1.2. ARCHITECTURE.md governs boundaries, DOMAIN_DESIGN.md states and money, DATABASE.md persistence, API_SPEC.md interfaces, OPTIMIZATION_DESIGN.md planning and replay, SECURITY_AND_TESTING.md gates and DECISIONS.md trade-offs. Apply final amendments within each. ARCHITECTURE_REVIEW.md records corrections and conditions. README.md summarizes. GAVS_sol.pdf and previous drafts are historical. Never restore old restrictions on independent business or promises of standby.

TASKS.md defines scope, PROGRESS.md records status, DEVELOPMENT_WORKFLOW.md defines execution and ROADMAP.md sets gates. If binding sources conflict or critical facts are missing, stop the affected change, cite sections and propose a resolution. Never invent policy.

## Boundaries

Keep one modular monolith. React, TypeScript, Vite, Tailwind, TanStack Query, Recharts and Leaflet live in web/src. FastAPI and Pydantic in backend/app authorize and orchestrate typed ports. Pure backend/domain imports no UI, HTTP or persistence. backend/infra implements SQLAlchemy/PostgreSQL, clocks, sessions, routing, outbox, worker and optional local Ollama. backend/planning uses OR-Tools CP-SAT, dimod and dwave-samplers. backend/evaluation uses SimPy and the same commands. contracts holds generated interfaces and migrations holds Alembic history. Keep fixtures, tests, docs and Compose in data, tests, docs and deploy.

Use typed Python, strict TS, explicit units, meaningful names, small functions and consistent API errors. Comment reasons behind non-obvious choices. No stack changes, unjustified dependencies, unrelated cleanup, undocumented policy or deferred features. Respect exclusive ownership of shared files. Never overwrite unrelated changes.

## Invariants

- Separate readiness, preference, latest pickup, handoff and decision. Check each segment for mass and space, suitability, access, compatibility, loading, travel, queues, openings and handoff. Protect operator and vehicle across all duties, transitions, breaks and finish. Unknown critical facts block service.
- Freeze fixed alternatives including waiting first. Require permission to explore shifts and explicit consent to apply. Refusal carries no penalty. Reconstruct routes and amounts independently. Never book solver output directly or call timeout infeasibility.
- Use integer paise, segment capacity shares, largest remainders, verified ceilings and disclosed extras. Show requester and payer their own lot calculation. Reconcile sources and uses by leg and group. No implicit subsidy, double reward or duplicate posting. Require equivalent proof, necessary shifts and consenting funds for rewards.
- Only booking confirms. Bind each required principal to current disclosed terms, including every driver. Renew changed obligations. Equality expires replies. Recheck authority, clock, feasibility, funding and resources under lock. Sending, holding, receiving and model suggestions grant no consent.
- Follow DATABASE Writer protocol including SERIALIZABLE world gate, stable locks, bounded whole retries, paired reservations, evidence, journal sealing and transactional outbox. Keep search and external calls outside locks. Reauthorize before idempotent replay. Never trust client roles, counterpart identities or amounts.
- Reopen all affected work on disruption. Preserve original IDs, outcomes, deadlines and viable commitments. Bound new response clocks by dispatch. Replacement agreement cannot transfer custody. Require matched acknowledgements, protect occupied resources and escalate unknown disposition. Record failure honestly.
- Separate LIVE, SIMULATION and BENCHMARK credentials, clocks and data. Reveal only visible facts, preserve stable draw keys, retain refusals and failures. Compare equal pools with equal budgets. Keep synthetic results labelled.
- Deny by default. Enforce session, origin, CSRF, role, case and delegation scope. No committed secrets, real personal data or peer disclosures. Treat model text as untrusted. Validate spans, units and references. Only server evidence supplies prices, times and decisions. No tools or writes. Fall back to forms and deterministic explanations on failure.

## One assignment at a time

1. Read this file, assigned card, linked specs and tracker. Inspect branch, diff, untracked files, prerequisites and path ownership. Report collisions before editing.
2. Stay within scope. Preserve contracts and implement negative paths and tests. Never weaken checks or remove tests to pass.
3. Run relevant suites, format check, lint and types. Verify the acceptance evidence and entire diff including generated files. Report paths, commands, actual results, omissions, risks and proposed tracker update. Never fabricate success or mark incomplete work complete. Stop after the assigned task.
