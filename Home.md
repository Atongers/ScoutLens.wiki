# Welcome to the ScoutLens Wiki

**ScoutLens** is an open-source **Football Player Intelligence Platform** designed for transparent, evidence-first single-player scouting.

Every metric in ScoutLens is tied directly to its competition, season, club stint, minutes played, and position peer cohort—running **100% offline out of the box** via curated La Liga fixtures, with optional SQLite-cached API-Football v3 ingestion when configured.

> **Current Release:** [`v0.3.0`](https://github.com/Atongers/ScoutLens/releases/tag/v0.3.0) (Phase 4 — Similarity & Role Archetype Clustering)  
> **Active Milestone:** [`v0.4.0`](https://github.com/Atongers/ScoutLens/milestone/4) (Phase 5 — Engineering & Reliability, 7 open `help wanted` issues)

---

## Core Design Principles

1. **Single-Player Deep Dive** — Focused on evaluating one player thoroughly rather than acting as a generic match-score portal.
2. **Evidence-First & Transparent** — All per-90 values, mid-rank percentiles, Hidden Gem components, and ML similarity scores expose coverage, sample tiers, and explicit caveats.
3. **Clean-Room Analytics** — Core per-90 normalization, peer percentiles, validation, and Hidden Gem scoring are implemented in-repo using pure Python, Pandas, and NumPy (`mplsoccer` is strictly for rendering charts).
4. **Strict `0` vs `None` Semantics** — Observed zeros (`0` / `0.0`) are preserved as `0`; unreported stats stay `None` (rendered as `—` in the UI) and never distort peer denominators.
5. **Offline-First & Quota-Safe** — Runs without an API key using `SCOUTLENS_DATA_MODE=fixture` and persists raw API-Football snapshots + normalized player-season stints in SQLite at `(player_id, team_id, league_id, season)` grain.

---

## Wiki Directory

| Page | Purpose |
| :--- | :--- |
| [[Current Status\|Current-Status]] | Snapshot of shipped `v0.3.0` capabilities, active API endpoints, open `v0.4.0` issues (`#30`–`#36`), and known limitations |
| [[Roadmap]] | Phases 0–7 development plan, release mapping (`v0.1.0` through `v0.5.0+`), and explicit non-goals |
| [[Documentation Hub\|Documentation-Hub]] | Categorized index of canonical technical docs, methodology, model card, architecture, and governance files on `main` |
| [[Contributing & Workflow\|Contributing-and-Workflow]] | Contributor guide: claiming `help wanted` issues, offline test commands, clean-room guardrails, and PR rules on `main` |

---

## 2-Minute Offline Quickstart

No API key is required to run ScoutLens locally. See the full instructions in [`README.md`](https://github.com/Atongers/ScoutLens/blob/main/README.md#quick-start):

```powershell
# 1. Start FastAPI backend (offline fixture mode works automatically without API_KEY)
cd backend
python -m venv .venv
.venv\Scripts\Activate.ps1        # macOS/Linux: source .venv/bin/activate
pip install -e ".[dev]"
uvicorn app.main:app --reload --port 8000

# 2. In a second terminal, start React + Vite frontend
cd frontend
npm install
npm run dev
```

Open **`http://localhost:5173`** for the UI or **`http://localhost:8000/docs`** for interactive OpenAPI docs.
