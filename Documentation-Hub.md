# Documentation Hub

Canonical technical documentation lives directly inside the [`main`](https://github.com/Atongers/ScoutLens/tree/main) repository so docs stay versioned alongside code and tests. Use this page as a quick index.

---

## Project Overview & History

- **[`README.md`](https://github.com/Atongers/ScoutLens/blob/main/README.md)** — Project motivation, feature overview (`v0.1.0`–`v0.4.1`), sample chart previews, Docker Compose & local quickstart, data modes, and REST API summary.
- **[`CHANGELOG.md`](https://github.com/Atongers/ScoutLens/blob/main/CHANGELOG.md)** — Keep a Changelog release history covering `v0.1.0`, `v0.1.1`, `v0.2.0`, `v0.3.0`, `v0.4.0`, and `v0.4.1`.
- **[`LICENSE`](https://github.com/Atongers/ScoutLens/blob/main/LICENSE)** — MIT License terms.

---

## Analytics & Machine Learning Specifications

- **[`docs/METHODOLOGY.md`](https://github.com/Atongers/ScoutLens/blob/main/docs/METHODOLOGY.md)** — Exact mathematical definitions for per-90 rates, `0` vs `None` handling, sample-size tiers, mid-rank peer percentiles (`lower_is_better` inversion), Hidden Gem Score v0.1 (`v0.1-no-market`) formulas/weights/sensitivity, and Phase 4 ML similarity & clustering methodology.
- **[`docs/model-card-v0.3.md`](https://github.com/Atongers/ScoutLens/blob/main/docs/model-card-v0.3.md)** — Model Card for Phase 4 ML components (`NearestNeighbors` cosine similarity, `KMeans` + `PCA`, Silhouette / Davies-Bouldin validation, known biases, and small-cohort guardrails).
- **[`docs/data-source.md`](https://github.com/Atongers/ScoutLens/blob/main/docs/data-source.md)** — API-Football v3 adapter behavior, optional `[soccerdata]` (`FBref` + `Understat`) ingestion & CLI fixture sync, offline fixture mode, normalization quirks, grain uniqueness, and full data dictionary (including optional `xg`, `npxg`, `xa`).

---

## Architecture, Deployment & Configuration

- **[`docs/architecture.md`](https://github.com/Atongers/ScoutLens/blob/main/docs/architecture.md)** — End-to-end data flow, pure-ASGI middleware & observability pipeline, strict backend module boundaries, `CacheRepositoryProtocol` (SQLite WAL & optional PostgreSQL), retry/TTL ingestion resilience, and headless `mplsoccer` rendering.
- **[`docs/deployment.md`](https://github.com/Atongers/ScoutLens/blob/main/docs/deployment.md)** — Docker Compose quickstart (`fixture`, `live`/`auto`, and optional `[soccerdata]` modes via `SCOUTLENS_DOCKER_EXTRAS`), optional `--profile postgres` setup, rate-limit/TTL/logging tuning, Nginx proxy (`120s` timeout) & CORS configuration, secret hygiene, and low-cost hosting targets (Render, Fly.io, VPS).
- **[`.env.example`](https://github.com/Atongers/ScoutLens/blob/main/.env.example)** — Non-secret environment variable template (`SCOUTLENS_DATA_MODE`, `API_KEY` placeholder, `DATABASE_URL`, `SCOUTLENS_DOCKER_EXTRAS`, `SCOUTLENS_SOCCERDATA_*`, rate-limit, retry/TTL, and logging settings).

---

## Governance, Community & Security

- **[`CONTRIBUTING.md`](https://github.com/Atongers/ScoutLens/blob/main/CONTRIBUTING.md)** — Local setup, clean-room analytics standards, grain & null rules, Ruff/pytest/CI expectations, and PR checklist.
- **[`CODE_OF_CONDUCT.md`](https://github.com/Atongers/ScoutLens/blob/main/CODE_OF_CONDUCT.md)** — Contributor Covenant v2.1 community standards.
- **[`SECURITY.md`](https://github.com/Atongers/ScoutLens/blob/main/SECURITY.md)** — Responsible vulnerability disclosure process, secret handling rules, and supported versions.
- **[GitHub Issue Templates](https://github.com/Atongers/ScoutLens/tree/main/.github/ISSUE_TEMPLATE)** & **[Pull Request Template](https://github.com/Atongers/ScoutLens/blob/main/.github/PULL_REQUEST_TEMPLATE.md)** — Templates for reporting bugs, proposing features, and submitting PRs.
