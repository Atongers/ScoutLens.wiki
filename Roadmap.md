# Development Roadmap

ScoutLens follows a progressive complexity roadmap—building validated data pipelines and transparent descriptive analytics before adding ML similarity, production reliability, and optional AI narrative tooling.

---

## Phase Overview (Phases 0–7)

| Phase | Focus | Release | Status | Summary |
| :--- | :--- | :--- | :--- | :--- |
| **Phase 0** | Discovery & Concept | `v0.1.0` | Completed | Competition scope (`La Liga`), position groups, data dictionary, API-Football endpoint mapping |
| **Phase 1** | Data MVP | `v0.1.0` | Completed | `ApiFootballClient` + `LocalFixtureProvider`, raw JSON snapshots, SQLite `(player_id, team_id, league_id, season)` storage, validation |
| **Phase 2** | Analytics MVP & UI | `v0.1.0` / `v0.1.1` | Completed | Per-90 math, mid-rank peer percentiles, sample-size guardrails, 4 `mplsoccer` charts, React dashboard, core technical docs |
| **Phase 3** | Scouting Logic | `v0.2.0` | Completed | Transparent rule-based Hidden Gem Score v0.1 (`v0.1-no-market`), weight sensitivity checks, UI panel |
| **Phase 4** | ML Exploration | `v0.3.0` | Completed | `scikit-learn` scaling pipeline, Cosine/KNN peer similarity, K-Means role archetypes + PCA 2D projection, Model Card |
| **Phase 5** | Engineering & Reliability | `v0.4.0` / `v0.4.1` | Completed | GitHub Actions CI, structured logging & `/api/health` observability, rate limiting, retry/TTL/stale fallback, Storage abstraction + optional PostgreSQL, Docker/Compose, plus optional `soccerdata` ingestion, CLI fixture sync & optional `xG`/`npxG`/`xA` (`v0.4.1`) |
| **Phase 6** | AI Scouting Assistant | `v0.5.0` *(planned)* | Planned | Structured-input LLM narrative layer with internal provenance/citations and strict anti-hallucination guardrails (no fabricated numbers) |
| **Phase 7** | Evaluation & Portfolio | Continuous | Ongoing | Usability & face-validity reviews, regression suites, benchmark reports, and documentation upkeep across every release |

---

## Shipped Milestone: `v0.4.1` (Optional `soccerdata` Ingestion, `xG`/`npxG`/`xA` & Docker Hardening)

Completed and closed under [Milestone `#5`](https://github.com/Atongers/ScoutLens/milestone/5) (`#46`–`#50`, plus fixture audit `#45` and Docker hardening `#56`):

1. **Optional `[soccerdata]` Extra & Provider Scaffold** ([#46](https://github.com/Atongers/ScoutLens/issues/46)) — Optional `soccerdata>=1.8.0` dependency group, `SCOUTLENS_DATA_MODE=soccerdata` & `SCOUTLENS_SOCCERDATA_*` config, lazy `OptionalDependencyError` error handling, and `SoccerDataProvider`.
2. **FBref & Understat Adapter Mapper** ([#47](https://github.com/Atongers/ScoutLens/issues/47)) — Pure-Python/Pandas mapper across 7 FBref tables + Understat `None`-only supplement/fallback, deterministic 32-bit cross-season IDs, transfer grain preservation, and `0` vs `None` integrity.
3. **Cache-First TTL & Stale Fallback Wiring** ([#48](https://github.com/Atongers/ScoutLens/issues/48)) — Lazy demand-driven caching, differentiated season TTLs, Cloudflare stale-cache fallback, HTTP `503` missing-extra responses, and idempotent `raw_snapshots` `CHECK` constraint migrations.
4. **Offline CLI Fixture Sync & Hermetic Tests** ([#49](https://github.com/Atongers/ScoutLens/issues/49)) — `python -m app.ingestion.sync_fixtures` with validation gate, offline E2E verification (`tests/e2e/test_v041_soccerdata.py`), and updated docs.
5. **Non-Breaking Expected Metrics (`xG`, `npxG`, `xA`)** ([#50](https://github.com/Atongers/ScoutLens/issues/50)) — Nullable schema columns with idempotent `ALTER TABLE` upgrades, clean-room per-90 rates & peer percentiles (`in_wheel=False`), and UI field labels without penalizing API-Football completeness.

---

## Shipped Milestone: `v0.4.0` (Phase 5 — Engineering & Reliability)

Completed and closed under [Milestone `#4`](https://github.com/Atongers/ScoutLens/milestone/4) (`#30`–`#36`):

1. **Automated CI & Linting** ([#30](https://github.com/Atongers/ScoutLens/issues/30)) — Offline `pytest` (backend & E2E), `ruff`, `tsc --noEmit`, and Vite production build in GitHub Actions.
2. **Observability & Tracing** ([#31](https://github.com/Atongers/ScoutLens/issues/31)) — Structured JSON/text logs with secret redaction, `X-Request-ID` tracing, dynamic app version (`0.4.0`), and cache/freshness telemetry on `/api/health`.
3. **Public API Hardening** ([#32](https://github.com/Atongers/ScoutLens/issues/32)) — Configurable per-IP rate limiting (`429` + `Retry-After`) and baseline security headers.
4. **Ingestion Resilience** ([#33](https://github.com/Atongers/ScoutLens/issues/33)) — Bounded exponential backoff + jitter retries, season-aware cache TTLs, and stale-cache fallback (`reliability.is_stale`).
5. **Storage Abstraction** ([#34](https://github.com/Atongers/ScoutLens/issues/34)) — `CacheRepositoryProtocol` keeping SQLite WAL as zero-config default while adding an optional `PostgreSQL` backend (`[postgres]` extra).
6. **Containerization** ([#35](https://github.com/Atongers/ScoutLens/issues/35)) — Non-root `backend/Dockerfile`, Nginx `frontend/Dockerfile`, and `docker-compose.yml` defaulting to offline `fixture` mode with an optional `postgres` profile.
7. **Reliability E2E & Deployment Docs** ([#36](https://github.com/Atongers/ScoutLens/issues/36)) — `tests/e2e/test_v040_reliability.py`, `docs/deployment.md`, and synchronized repository docs.

---

## Next Planned Milestone: `v0.5.0` (Phase 6 — AI Narrative Layer)

With Phase 5 reliability and CI gates in place:
- Introduce an optional LLM-powered scouting summary endpoint strictly grounded in computed JSON analytics (`per_90`, `percentiles`, `hidden_gem`, `similar`, `cluster`).
- Require structured input/output schemas, explicit provenance citations, and zero fabricated metrics (invoked on-demand only to preserve low runtime cost).

---

## Explicit Out-of-Scope / Non-Goals

ScoutLens intentionally excludes:
- Live match centers, score tickers, fantasy football optimizers, or betting/odds prediction tools.
- Video tracking, computer vision pipelines, or tracking-based pitch heatmaps unavailable in standard stats feeds.
- Automated transfer recommendations or unverified market-value predictions without valid, dated market datasets.
- Deterministic claims about a player's character, psychology, or guaranteed future performance.
