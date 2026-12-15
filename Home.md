# Welcome to the ScoutLens Wiki

**ScoutLens** is an open-source **Football Player Intelligence Platform** designed for transparent, evidence-first single-player scouting.

Every metric in ScoutLens is tied directly to its competition, season, club stint, minutes played, and position peer cohort—running **100% offline out of the box** via curated La Liga fixtures, with cache-first API-Football v3 ingestion (SQLite WAL by default or optional PostgreSQL), optional keyless `soccerdata` (`FBref` + `Understat`) ingestion, and automatic stale-cache fallback.

> **Current Release:** [`v0.4.1`](https://github.com/Atongers/ScoutLens/releases/tag/v0.4.1) (Optional `soccerdata` Ingestion, xG/npxG/xA & Docker Hardening)  
> **Next Planned Milestone:** `v0.5.0` (Phase 6 — AI Scouting Assistant)

---

## Core Design Principles

1. **Single-Player Deep Dive** — Focused on evaluating one player thoroughly rather than acting as a generic match-score portal.
2. **Evidence-First & Transparent** — All per-90 values, mid-rank percentiles, Hidden Gem components, and ML similarity scores expose coverage, sample tiers, and explicit caveats.
3. **Clean-Room Analytics** — Core per-90 normalization, peer percentiles, validation, and Hidden Gem scoring are implemented in-repo using pure Python, Pandas, and NumPy (`mplsoccer` is strictly for rendering charts).
4. **Strict `0` vs `None` Semantics** — Observed zeros (`0` / `0.0`) are preserved as `0`; unreported stats stay `None` (rendered as `—` in the UI) and never distort peer denominators.
5. **Offline-First & Production-Hardened** — Runs without an API key using `SCOUTLENS_DATA_MODE=fixture`, persists raw snapshots & `(player_id, team_id, league_id, season)` stints in SQLite WAL (or optional PostgreSQL), and enforces secret-redacting logging, `X-Request-ID` tracing, and sliding-window rate limits.

---

## Wiki Directory

| Page | Purpose |
| :--- | :--- |
| [[Current Status\|Current-Status]] | Snapshot of shipped `v0.4.1` capabilities, active API endpoints, completed Milestone `#5` (`#46`–`#50`), and known scope limits |
| [[Roadmap]] | Phases 0–7 development plan, release mapping (`v0.1.0` through `v0.5.0+`), and explicit non-goals |
| [[Documentation Hub\|Documentation-Hub]] | Categorized index of canonical technical docs, methodology, model card, architecture, deployment guide, and governance files on `main` |
| [[Contributing & Workflow\|Contributing-and-Workflow]] | Contributor guide: claiming issues, offline test & CI commands, clean-room guardrails, and PR rules on `main` |

---

## 2-Minute Offline Quickstart

No API key is required to run ScoutLens locally. See [`README.md`](https://github.com/Atongers/ScoutLens/blob/main/README.md#quick-start) or [`docs/deployment.md`](https://github.com/Atongers/ScoutLens/blob/main/docs/deployment.md) for Docker Compose & production setup:

```powershell
# Option A: Docker Compose (offline fixture mode on :8080 frontend / :8000 API)
Copy-Item .env.example .env
docker compose up --build -d

# Option B: Local Python + Vite
cd backend
python -m venv .venv
.venv\Scripts\Activate.ps1        # macOS/Linux: source .venv/bin/activate
pip install -e ".[dev]"
uvicorn app.main:app --reload --port 8000

# In a second terminal:
cd frontend
npm install
npm run dev
```

Open **`http://localhost:8080`** (Docker) or **`http://localhost:5173`** (Vite dev), or **`http://localhost:8000/docs`** for OpenAPI docs.
