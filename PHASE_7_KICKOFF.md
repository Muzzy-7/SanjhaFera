# Phase 7 kickoff | T01 only

Wait for explicit team approval of Phase 6. Open the existing GAVS folder as the Codex workspace. Keep all originals at root. Load AGENTS.md on a fresh session. Review the first card and confirm PROGRESS.md still shows T01 ready.

## Required baseline

- GAVS_sol.pdf, problem_explanantion.pdf, PROBLEM_STATEMENT.md, SOLUTION_EVALUATION.md, PRD.md
- ARCHITECTURE.md, DOMAIN_DESIGN.md, DATABASE.md, API_SPEC.md, OPTIMIZATION_DESIGN.md, SECURITY_AND_TESTING.md, DECISIONS.md
- ARCHITECTURE_REVIEW.md, README.md
- ROADMAP.md, TASKS.md, AGENTS.md, DEVELOPMENT_WORKFLOW.md, PROGRESS.md, PHASE_7_KICKOFF.md

## Exact assignment to paste into Codex

> Execute SanjhaFera T01 only. Phase 6 has been approved. Read AGENTS.md, TASKS.md common rules and T01, PROGRESS.md, DEVELOPMENT_WORKFLOW.md and ARCHITECTURE.md runtime and repository sections. Follow this kickoff manifest exactly. Inventory hidden files, Git root and local instructions first. Hash the 20 required baseline files with SHA-256. If a baseline file is missing, the folder belongs to a different repository, or changes collide, stop and explain. If outside any repository initialize Git here with main as initial branch. Reuse an existing project repository without resetting it. Use task/t01-repository-boundary. Do not publish, commit, install, scaffold applications or run migrations. Create only the listed planning infrastructure and empty directory markers. Verify the path list, ignore rules and unchanged hashes. Report Git state, files, actual checks, exceptions and a proposed T01 tracker update. Stop before T02.

## Exact write list and verification

- Git metadata from the authorized initialization and branch creation only. For an empty history use an unborn task branch and leave the first reviewed baseline commit and main pointer to the integrator. No remote required.
- Root .gitignore per workflow and .editorconfig for UTF-8, LF, final newline, four spaces for Python and two for web sources. Preserve Markdown hard breaks.
- docs/OWNERSHIP.md mapping every planned root to its role and exclusive shared writers per workflow.
- One empty .gitkeep in each of web/src, backend/app, backend/domain, backend/planning, backend/evaluation, backend/infra, contracts, migrations, data, tests and deploy. No test code for T01. Verification is the inventory report.

Use Get-ChildItem -Force and Get-FileHash -Algorithm SHA256 on the named baseline before and after. Run git rev-parse --show-toplevel, git status --short --untracked-files=all, git diff --check and git diff --cached --check. On an unborn branch inspect each new file directly as diffs omit untracked content. Run git check-ignore -v --no-index .env backend/.venv/probe web/node_modules/probe web/dist/probe and verify all four match. Check .env.example, contracts/openapi.json and each marker individually with git check-ignore --no-index and expect exit 1. No probe files needed.

Pass only with the correct root and branch, unchanged baseline, exactly 14 new non-Git files on a fresh folder, valid ignores, no secrets and no application changes. Existing identical files count as preserved. The integrator reviews and records the baseline using an explicit file list, establishes main if needed, logs evidence and marks T01 completed. Only then promote T02 for separate assignment.
