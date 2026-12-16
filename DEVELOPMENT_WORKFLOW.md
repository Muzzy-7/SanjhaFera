# Development workflow

## Bootstrap after approval

Use PHASE_7_KICKOFF.md for T01. Keep approved documents and the six planning files at root, engineering notes in docs/. AGENTS.md maps source roots. T02 owns backend/pyproject.toml, backend/requirements.lock, web/package.json, web/package-lock.json, web/tsconfig.json, web/vite.config.ts, web/eslint.config.js, web/.prettierrc, .env.example, .github/workflows/ci.yml and tests/T02 smoke checks. These tooling choices are proposed conventions. Resolve compatible versions on the target system, pin Python and Node in CI and document them in the T02 evidence. Use a hashed Python lock for runtime and dev dependencies and npm ci. Add no production services.

Ignore .env and .env.* except .env.example, virtual environments, node_modules, dist, coverage, Python caches, test reports, local databases, dumps, secrets, model weights, runtime logs, local volumes and offline archives. Track reviewed locks, migrations, fictional fixtures and generated contracts. Keep screenshots and evidence redacted.

Copy .env.example locally once per profile without overwriting an existing file. Include APP_ENV, PUBLIC_ORIGIN, DATABASE_URL, SESSION_SECRET, CORRIDOR_VERSION, PLANNING_BUDGET_MS, SCENARIO_ROOT, LLM_ENABLED, OLLAMA_URL and MODEL_ID. Inject unique real secrets locally. Only public display settings reach the browser. Disable model by default. Loopback for local development, trusted private HTTPS for multiple devices.

## Proposed command contract

These commands describe future interfaces. Run from root in PowerShell once the owning task exists. T02 supplies check scripts, Ruff, mypy, pytest, Hypothesis, Vitest, Testing Library and Playwright tooling. T03 supplies the contract exporter and generated TypeScript step. T04 owns deploy/compose.yml and db. T05 owns backend/alembic.ini and migration setup. T09 supplies API factory and Vite proxy. T15 supplies explicit seed CLI. T61 supplies the built app service. Never run these as Phase 6 checks.

```powershell
python -m venv backend/.venv
$python = (Resolve-Path backend/.venv/Scripts/python.exe).Path
& $python -m pip install --require-hashes -r backend/requirements.lock
npm --prefix web ci
$env:VIRTUAL_ENV = (Resolve-Path backend/.venv).Path
$env:Path = "$env:VIRTUAL_ENV\Scripts;$env:Path"
& $python -m ruff format --check backend tests
& $python -m ruff check backend tests
& $python -m mypy backend
& $python -m pytest tests
npm --prefix web run format:check
npm --prefix web run lint
npm --prefix web run typecheck
npm --prefix web run test
npm --prefix web run contracts
git diff --exit-code -- contracts
```

The contracts script must call the local exporter and generator with the selected venv and fail for new untracked outputs as well. T02 uses tooling smoke fixtures until actual suites exist. Add each later script under integrator review at its owning task. Never silence a missing required suite.

```powershell
docker compose -p sfdev -f deploy/compose.yml --env-file .env.dev up -d --wait db
Push-Location backend
# Load the selected process environment securely before invoking these tools.
& ./.venv/Scripts/python.exe -m alembic -c alembic.ini upgrade head
& ./.venv/Scripts/python.exe -m infra.seed --scenario reference-day --require-empty
& ./.venv/Scripts/python.exe -m uvicorn app.main:app --host 127.0.0.1
Pop-Location
```

In a second shell run npm --prefix web run dev. Against a disposable stack run npm --prefix web run e2e. For demo use docker compose -p sfdemo -f deploy/compose.yml --env-file .env.demo up -d --pull never --wait after image import, database preparation and dataset selection. Default LIVE. Enable simulation or benchmark explicitly using separate profile processes and origins. Drain active compute before switching. Keep one scheduler per active profile, catch up before serving and enforce one host compute slot.

## Integration and ownership

- One short task/tNN-slug branch from reviewed main per assignment. With committed history use git worktree add -b task/t13-verified-demand ../sf-t13 main. Reserve paths in PROGRESS.md first. Give each checkout its own secrets, ports, Compose project and disposable volume. Share only reviewed fixture hashes.
- The integrator owns progress, CI, locks, configuration, app/main, web entry points and contract publication. Feature owners export isolated handlers and views. At the consuming task the integrator grants a single wiring window to register them, including scripts or readiness hooks. No simultaneous writes. Contracts change only after affected consumers review a specification-backed diff and all regenerated examples. Stop for material ambiguity.
- Data owner alone sequences T05, T07, T10 and T19. Keep one Alembic head. Validate empty and previous data upgrades, constraints and restored snapshot in an isolated deployment. Never edit applied history. Each deployment has a private volume and three isolated databases. Migrate each under its own selected identity. Verify database name and origin before writing. Never seed over data.
- Use commits such as feat(intake) T13 verify assisted requests. PR includes scope, requirements, risks, generation or migration impact, commands with results, fixture versions, evidence and rollback. A reviewer other than the author where available checks the complete merge diff. Require a domain review for money, consent and custody, data review for transactions and QA review at gates. Solo work uses a separate review pass with independent fixtures and human merge decision.
- Resolve conflicts on the task branch against current main. Preserve other work and regenerate derived files. Stop for owner resolution on semantic conflict. Keep incomplete work in draft with blocker and next action. Merge only reviewed green changes, then update the tracker and rerun the affected vertical journey. Revert a bad merge with a reviewed revert commit, reopen affected tasks and restore the last verified image with compatible data. Use a forward repair or validated isolated restore for migrations. Never reset shared history or destroy unrelated data.

## Verification and definition of done

Run each card's checks on its branch. CI repeats applicable checks from a clean checkout on every PR and main. Pin fixtures and use an isolated real PostgreSQL service. Never point CI at the demo. Track skips separately.

| Change | Required evidence |
|---|---|
| T01 or documentation | Inventory, hashes, scoped diff, valid references and ignore checks |
| Domain and planning | pytest examples, Hypothesis boundaries, independent oracle and invalid route witnesses, exact paise and state transitions where affected |
| API and persistence | OpenAPI and TS drift checks, scoped success and denial, replay, migration probes and independent synchronized connections |
| UI and journeys | Vitest and Testing Library for pending, error and keyboard states, Playwright role sessions against real services at gates |
| Replay and release | Frozen inputs, normalized traces, budgets, method status, timing, memory, redacted audit and restoration logs |

Use SECURITY_AND_TESTING.md thresholds in full. T60 runs 100 synchronized races per resource class and ten retries per accepted key. Require zero invalid confirmations, unauthorized effects, missing originals or unexplained paise. T61 records cold timing and 20 warm changes against p95 of 10 seconds, 2 GiB child and 4 GiB container targets. Record hardware and every miss. Keep performance conditional. T62 verifies checksums, images, PostgreSQL extension, wheels, frontend assets, local route distance and duration, optional model and textual fallback on a matching disconnected machine.

For each task retain commit, environment, inputs, versions, expected and actual outcomes, exceptions and command exit results. A failed mandatory check blocks completion. Record untested human claims separately under PRD section 10. T63 audits all PRD row assertions, all 15 cases and the Phase 5 checks again. Submit the evidence bundle and open limitations for Phase 8. No agent self-certifies a merge.
