# Current Status

**Snapshot Date:** `2026-12-09`  
**Latest Release:** [`v0.4.0`](https://github.com/Atongers/ScoutLens/releases/tag/v0.4.0) (`Phases 0–5` shipped)  
**Next Planned Milestone:** `v0.5.0` (`Phase 6 — AI Scouting Assistant`)

---

## 1. Shipped Capabilities (`v0.1.0` – `v0.4.0`)

| Version | Date | Scope | Key Deliverables |
| :--- | :--- | :--- | :--- |
| [`v0.1.0`](https://github.com/Atongers/ScoutLens/releases/tag/v0.1.0) | 2026-11-29 | Phases 0–2 (MVP) | La Liga (`league_id=140`) `2025` & `2026` search/profile, SQLite cache + offline fixtures, per-90 & mid-rank peer percentiles, `0` vs `None` + sample tiers, 4 headless `mplsoccer` charts (`pizza`, `radar`, `trend`, `bars`), React 19 + TypeScript UI |
| [`v0.1.1`](https://github.com/Atongers/ScoutLens/releases/tag/v0.1.1) | 2026-12-01 | Documentation & Governance | Core technical docs (`METHODOLOGY.md`, `data-source.md`, `architecture.md`), `CODE_OF_CONDUCT.md`, streamlined Markdown issue & PR templates |
| [`v0.2.0`](https://github.com/Atongers/ScoutLens/releases/tag/v0.2.0) | 2026-12-04 | Phase 3 (Scouting Logic) | Rule-based Hidden Gem Score v0.1 (`v0.1-no-market`), proportional missing-component re-normalization, `±5%` weight sensitivity checks, `/hidden-gem` endpoint, interactive Hidden Gem UI card |
| [`v0.3.0`](https://github.com/Atongers/ScoutLens/releases/tag/v0.3.0) | 2026-12-06 | Phase 4 (ML Exploration) | `scikit-learn` feature matrix (`StandardScaler` / `RobustScaler`, `0`-minute exclusion), Cosine/KNN similar players, K-Means role archetypes with Silhouette & Davies-Bouldin validation + 2D PCA, `/similar` & `/cluster` endpoints, `SimilarPlayersPanel` UI, `docs/model-card-v0.3.md`, `SECURITY.md` |
| [`v0.4.0`](https://github.com/Atongers/ScoutLens/releases/tag/v0.4.0) | 2026-12-09 | Phase 5 (Engineering & Reliability) | Multi-job GitHub Actions CI & Ruff lint, structured JSON/text secret-redacting logging, `X-Request-ID` tracing, dynamic app version (`0.4.0`), `/api/health` cache/freshness observability, per-IP `429` rate limit & security headers, retry/backoff + season TTL + stale-cache fallback, `CacheRepositoryProtocol` (SQLite WAL & optional PostgreSQL), Docker/Compose, and `docs/deployment.md` |

---

## 2. Active FastAPI Endpoints

- `GET /api/health` — Service readiness, active data mode (`fixture` / `live` / `auto`), dynamic `version` (`0.4.0`), and nested `observability` metadata (`storage_backend`, `cache_hits`, `cache_misses`, `stale_hits`, `latest_ingestion_at`, `seasons_freshness`)
- `GET /api/competitions` — Supported competitions (`La Liga`, `league_id=140`) and available seasons
- `GET /api/seasons` — Season metadata and cached player-stint counts
- `GET /api/players/search` — Search players by `q`, `league_id`, `season`, and `position`
- `GET /api/players/{player_id}` — Full player profile, raw/per-90/percentiles, `ReliabilityMetadata` (including `is_stale`), embedded `hidden_gem`, and chart URLs
- `GET /api/players/{player_id}/hidden-gem` — Detailed Hidden Gem Score v0.1 breakdown and `±5%` sensitivity analysis
- `GET /api/players/{player_id}/similar` — Intra-cohort Cosine/KNN similar players with shared traits, differences, and small-sample caveats
- `GET /api/players/{player_id}/cluster` — K-Means role archetype cluster assignment, validation scores, and 2D PCA coordinates
- `GET /api/players/{player_id}/charts/{chart_type}` — Headless PNG charts (`pizza`, `radar`, `trend`, `bars`)

---

## 3. Recently Completed Milestone: `v0.4.0` (Phase 5 — Engineering & Reliability)

All 7 issues in [Milestone `#4` (`v0.4.0`)](https://github.com/Atongers/ScoutLens/milestone/4) are **completed and closed** via release PR [`#44`](https://github.com/Atongers/ScoutLens/pull/44):

| Issue | Title | PR |
| :--- | :--- | :--- |
| [#30](https://github.com/Atongers/ScoutLens/issues/30) | Set up GitHub Actions CI & code quality pipeline | [#38](https://github.com/Atongers/ScoutLens/pull/38) |
| [#31](https://github.com/Atongers/ScoutLens/issues/31) | Add structured logging, request tracing middleware, and observability metrics to `/api/health` | [#42](https://github.com/Atongers/ScoutLens/pull/42) |
| [#32](https://github.com/Atongers/ScoutLens/issues/32) | Add public API rate limiting middleware & security headers to FastAPI | [#37](https://github.com/Atongers/ScoutLens/pull/37) |
| [#33](https://github.com/Atongers/ScoutLens/issues/33) | Harden API-Football ingestion with retry/backoff, cache TTL, and stale-cache fallback | [#40](https://github.com/Atongers/ScoutLens/pull/40) |
| [#34](https://github.com/Atongers/ScoutLens/issues/34) | Introduce Storage Repository abstraction and optional PostgreSQL adapter (SQLite default) | [#41](https://github.com/Atongers/ScoutLens/pull/41) |
| [#35](https://github.com/Atongers/ScoutLens/issues/35) | Containerize backend and frontend with multi-stage Dockerfiles and `docker-compose.yml` | [#39](https://github.com/Atongers/ScoutLens/pull/39) |
| [#36](https://github.com/Atongers/ScoutLens/issues/36) | Add Phase 5 reliability test suite, deployment guide, and updated engineering docs | [#43](https://github.com/Atongers/ScoutLens/pull/43) |

---

## 4. Known Scope Boundaries & Limitations

- **Default Coverage:** Offline fixtures and default configuration focus on **La Liga (`league_id=140`)** across seasons `2025` (`2025/26`) and `2026` (`2026/27`).
- **No Guessed Market Valuation:** Hidden Gem Score v0.1 (`v0.1-no-market`) intentionally excludes market value until dated, comparable market data is integrated.
- **Small-Sample & Cohort Sensitivity:** Players under `900` minutes (`very_small_sample`, `small_sample`) and small peer cohorts (`< 15` players, or `Goalkeeper` cohorts with `n < 4`) trigger explicit warnings or `available = False` states in ML clustering/similarity. See [`docs/model-card-v0.3.md`](https://github.com/Atongers/ScoutLens/blob/main/docs/model-card-v0.3.md).
- **API-Football Free-Tier Quotas:** Live mode (`SCOUTLENS_DATA_MODE=live`) enforces `search >= 4` characters and depends on your API-Football plan limits; `fixture` and cached modes eliminate repeated API calls.
