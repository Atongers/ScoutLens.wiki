# Contributing & Workflow

ScoutLens welcomes public contributions! Before writing code, review [`CONTRIBUTING.md`](https://github.com/Atongers/ScoutLens/blob/main/CONTRIBUTING.md) and the guardrails below.

---

## 1. Finding & Claiming an Issue

1. Browse open issues (including [`help wanted`](https://github.com/Atongers/ScoutLens/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22)) in the issue tracker.
2. **Comment on the issue** before starting work so maintainers can assign it and prevent duplicate PRs.
3. For new bugs or feature ideas outside existing issues, open an issue using the [repository templates](https://github.com/Atongers/ScoutLens/tree/main/.github/ISSUE_TEMPLATE) first.

---

## 2. Offline-First Local Development

You do **not** need a live API-Football key to build or test ScoutLens:

- Run with `SCOUTLENS_DATA_MODE=fixture` (reads curated JSON data in `backend/fixtures/` for La Liga `2025` & `2026`).
- All unit, API, ML, and E2E tests **must pass completely offline** using temporary or in-memory SQLite databases with zero network calls or API quota usage.

---

## 3. Non-Negotiable Analytics & Engineering Rules

- **Clean-Room Analytics:** Core per-90 formulas, mid-rank percentiles, validation, and Hidden Gem scoring must be original in-repo Python/Pandas/NumPy implementations (`mplsoccer` is strictly for chart rendering).
- **Strict `0` vs `None` Semantics:** Observed zeros (`0`, `0.0`) remain `0`. Unreported stats remain `None` (rendered as `—` in the UI). Never use `fillna(0)` or `value or 0` on player stats.
- **Unique Grain:** Store and deduplicate player season rows strictly at `(player_id, team_id, league_id, season)` so mid-season club transfers remain distinct stints.
- **0-Minute Safety:** Never drop `0`-minute players during ingestion or search; emit `None` for per-90/percentiles when `minutes <= 0` or `None`, and classify every record into `zero_minutes`, `very_small_sample`, `small_sample`, or `sufficient`.
- **Headless `mplsoccer` Safety:** Force `Agg` backend, lock chart rendering with `threading.Lock()`, render to `io.BytesIO()`, always close figures in `finally`, and never fetch remote fonts at runtime.
- **Secret & Artifact Hygiene:** Never commit `.env`, API keys (`API_KEY`, `API_FOOTBALL_KEY`, `x-apisports-key`), `DATABASE_URL` credentials, SQLite files (`*.db`, `*.sqlite*`, `backend/data/`), `.venv/`, `node_modules/`, or `frontend/dist/`.

---

## 4. Required Verification Commands & CI

Every PR runs GitHub Actions CI ([`.github/workflows/ci.yml`](https://github.com/Atongers/ScoutLens/blob/main/.github/workflows/ci.yml)) across `backend-checks`, `frontend-checks`, and `e2e-checks`. Run these locally before opening a PR:

```powershell
# Ruff lint check
.\backend\.venv\Scripts\ruff.exe check --config backend/pyproject.toml backend/app backend/tests tests/e2e

# Backend unit, API, and ML tests (offline)
$env:SCOUTLENS_DATA_MODE = "fixture"
.\backend\.venv\Scripts\python.exe -m pytest backend/tests -v

# Full E2E verification suite from repo root (offline)
.\backend\.venv\Scripts\python.exe -m pytest tests/e2e -v

# Frontend strict typecheck & production build
cd frontend
npx tsc --noEmit
npm run build
```

---

## 5. Branch & Pull Request Rules (`Protect main`)

The `main` branch is protected by a GitHub Repository Ruleset ([Ruleset `#28862173`](https://github.com/Atongers/ScoutLens/rules/28862173)):

- Direct force pushes and branch deletion on `main` are blocked.
- Public contributors must work on a dedicated feature branch (from an up-to-date fork or branch) and open a **Pull Request** targeting `main`.
- Pull requests require maintainer review approval (`required_approving_review_count: 1`), fresh review on new pushes, and resolution of all review threads before merging.
- Fill out the [Pull Request Template](https://github.com/Atongers/ScoutLens/blob/main/.github/PULL_REQUEST_TEMPLATE.md) and link the issue being closed (e.g., `Closes #30`).
