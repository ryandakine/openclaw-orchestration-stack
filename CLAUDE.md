# OpenClaw Orchestration Stack — AI Assistant Guide

## Project Overview

OpenClaw is a local-first AI development workflow orchestration system. It coordinates work across multi-language repos through a four-layer pipeline:

OpenClaw (conductor/brain) → n8n (workflow queue + audit log) → DevClaw (executor) → Symphony (PR manager + mandatory code reviewer)

The stack also contains an embedded sportsbook arbitrage scanner (src/arbitrage/) as a separate, independent pipeline.

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Language | Python 3.11, Node.js (n8n), JavaScript (dashboard) |
| API Framework | FastAPI + Uvicorn |
| Databases | PostgreSQL (asyncpg) + SQLite (aiosqlite) |
| Auth | JWT (python-jose) + Argon2 (passlib) |
| GitHub integration | PyGitHub |
| Scheduler | APScheduler |
| Validation | Pydantic v2 |
| Metrics | prometheus-client |
| Config | YAML |
| Orchestration UI | n8n (Docker) |
| HTTP | httpx (async) |
| Package manager | Poetry |

## Repository Structure

```
openclaw/             Orchestrator — conductor.py, router.py, intent.py, emitter.py, audit.py, api.py
devclaw-runner/       Executor — clones repos, runs tests/linters, commits, pushes
symphony-bridge/      PR manager + mandatory reviewer agent
n8n-workflows/        Workflow JSON definitions
shared/               Shared data models, schemas, utilities
src/
  runner.py           Arbitrage pipeline orchestrator
  arbitrage/          calculator.py, matcher.py, filters.py, models.py, database.py
  utils/              Config, logger
pilot/                Pilot/demo workflows
k8s/                  Kubernetes manifests
docker/               Docker compose configs
systemd/              systemd service units
tests/
  unit/
  integration/
  e2e/
```

## Key Commands

```bash
cp .env.example .env
poetry install
python main.py                    # Start orchestration stack
python run_arb_scanner.py         # Standalone arbitrage scanner
python run_full_code_review.py    # Trigger full code review pipeline
./dashboard.sh                    # http://localhost:3456
pytest tests/ -v
```

## Task State Machine

```
queued → executing → review_queued → approved → merged (success)
                                   → review_failed → blocked (human required)
                                                   → remediation_queued → executing
                  → failed (terminal)
```

Always use transition methods — never set task state directly.

## Architecture Patterns

### Layer Boundaries
- OpenClaw emits task events to n8n; reads results from n8n
- n8n queues work and routes to DevClaw; routes results to Symphony
- DevClaw receives task specs, executes, returns results to n8n
- Symphony reviews PRs, approves or rejects, notifies n8n

Never add direct cross-layer calls that bypass n8n. The queue is the single source of truth.

### Per-Repo Config
Each managed repo needs a .openclaw/review.yaml file defining its language profile, linting rules, and test commands. Create this file when onboarding a new repo.

### Arbitrage Pipeline (Independent)
src/arbitrage/ is completely separate from the orchestration pipeline. Shares the Poetry environment but runs independently. Do not entangle it with the orchestration state machine.

## Environment Variables

| Variable | Description |
|----------|-------------|
| GITHUB_TOKEN | GitHub personal access token (repo + PR permissions) |
| POSTGRES_URL | PostgreSQL connection string |
| N8N_URL | n8n webhook base URL |
| N8N_API_KEY | n8n API key |
| JWT_SECRET | Auth secret for internal API |
| PROMETHEUS_PORT | Metrics scrape port (default: 9090) |
| SPORTSBOOK_API_KEY | Sportsbook data API key (arbitrage scanner) |

## Testing

```bash
pytest tests/unit/          # Fast, run during development
pytest tests/integration/   # Requires Postgres + n8n
pytest tests/e2e/           # Full stack required
```

## Important Constraints

- n8n is the message bus — never add synchronous direct calls between layers.
- Symphony review is mandatory before merge — do not add code paths that bypass it.
- Audit log is immutable — task history must never be deleted or modified.
- Use Poetry for all dependencies — do not create requirements.txt files.
- Prometheus metrics must be maintained for all long-running service operations.
- Arbitrage scanner and orchestration stack must remain architecturally independent.
