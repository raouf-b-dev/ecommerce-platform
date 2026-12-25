# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- CodeQL code scanning for the Node gate scripts and the workflows, on pushes and PRs into `master` and `develop` and weekly. Findings show under Security > Code scanning; no required check depends on it.

### Changed

- npm 11 works for local development. `devEngines.packageManager` still names the npm that CI installs (12.2.1), but it no longer rejects another npm, and `engines.npm` is `>=11.0.0`. Node.js 24 stays the floor.

## [0.4.0] - 2026-11-03

App pin refresh and observability image updates. Pins ecommerce-store-api 0.14.0, ecommerce-admin-dashboard 0.9.0 and ecommerce-store-web 0.8.0.

### Changed

- Pin ecommerce-store-api 0.14.0 (API and `ecommerce-store-api-seed` images), ecommerce-admin-dashboard 0.9.0 and ecommerce-store-web 0.8.0 (`versions.json`, `.env.example`, README version matrix).
- Platform version `0.4.0`.
- Bump Prometheus to v3.15.1 and Grafana to 13.3.0 in `compose.yaml` ([#20](https://github.com/raouf-b-dev/ecommerce-platform/pull/20), [#22](https://github.com/raouf-b-dev/ecommerce-platform/pull/22)).
- Bump `docker/login-action` to 4.7.0 in CI workflows ([#21](https://github.com/raouf-b-dev/ecommerce-platform/pull/21)).

### Upgrade notes

- Operators pulling the new API image must follow the ecommerce-store-api [0.14.0 upgrade notes](https://github.com/raouf-b-dev/ecommerce-store-api/releases/tag/v0.14.0) (canonical `totalAmount` field, refund-payment queue drain before deploy, refund and not-found error codes, and granting `cancel_own_orders` to custom roles).
- Pull new images and apply database migrations: run `npm run d:update` (or `docker compose pull` and `docker compose up -d --wait`). The `migrate` service applies API migrations automatically.

[Compare v0.3.0...v0.4.0](https://github.com/raouf-b-dev/ecommerce-platform/compare/v0.3.0...v0.4.0)

## [0.3.0] - 2026-10-29

Node 26 / npm 12 toolchain, the API read-only hosted-demo model, and pin refresh. Pins ecommerce-store-api 0.13.0, ecommerce-admin-dashboard 0.8.0 and ecommerce-store-web 0.7.0.

### Added

- `.nvmrc` (Node 26, Active LTS) as the single source of truth for the Node major, plus `.npmrc` with `engine-strict=true`.
- Weekly `.github/workflows/node-lts-watch.yml` (`scripts/gates/node-lts-watch.mjs`): fails on an end-of-life `.nvmrc` major in any of the four repos and opens or updates one `node-lts` issue for Maintenance LTS, end of life within 90 days, or drift. Policy in `docs/README.md`.
- `package.json` `devEngines.runtime` (`node >=26.0.0`, `onFail: error`): npm 12 ignores root `engines.node` even with `engine-strict`, so this restores the Node guard; `npm run check:pins` keeps it equal to `engines.node`.
- npm 12.2.1 pinned in `package.json` `devEngines.packageManager` (`onFail: error`); `setup-platform` installs it after `actions/setup-node`; `npm run check:pins` fails if a workflow or doc hard-codes a different npm version.
- Hosted `DEMO_READ_ONLY` and `DEMO_VIEWER_*` pass-through in `.env.example` and `overrides/compose.hosted-api.yaml`; HOSTED-DEMO / SECURITY / README split local writable credentials from hosted viewer-only public admin (storefront: register; private Super Admin via API `ADMIN_EMAIL` / `ADMIN_PASSWORD`, off the README).

### Changed

- Pin ecommerce-store-api 0.13.0 (API and `ecommerce-store-api-seed` images), ecommerce-admin-dashboard 0.8.0 and ecommerce-store-web 0.7.0 (`versions.json`, `.env.example`, README version matrix).
- Platform version `0.3.0`.
- Hosted demo model follows API 0.13.0: with `DEMO_READ_ONLY=true` the read-only viewer (`ADMIN_READONLY`) is the only seeded account (no writable operators, no demo customer, cart, orders, or payments); visitors register on the storefront. `DEMO_VIEWER_*` is the only public hosted-demo login and the only `DEMO_*` account `overrides/compose.hosted-api.yaml` passes through; `DEMO_SUPERADMIN_*`, `DEMO_ADMIN_*` and `DEMO_CUSTOMER_*` are for local seeding only and were removed from `.env.example` and the overlay (local Compose uses the API image defaults in the README). HOSTED-DEMO, SECURITY and README describe the viewer limits (no password change or logout-all, masked customer contact data) and that the API logs no customer personal data, credentials, or tokens.
- Node 24 -> Node 26: `setup-platform` and `demo-reset.yml` use `node-version-file: .nvmrc`; `engines` is `node >=26.0.0`, `npm >=11.6.0`; `npm run check:pins` also checks `.nvmrc` against `engines.node`.
- `setup-platform` and `demo-reset.yml` drop `cache: npm`, and all three `setup-node` steps (including `node-lts-watch.yml`) set `package-manager-cache: false`: setup-node otherwise auto-enables the npm cache from `devEngines.packageManager` and queries it with the bundled npm 11, which devEngines rejects. CI therefore runs `npm ci` with no npm cache.
- CI `Observability Smoke` also runs on pull requests that touch `compose.yaml`, `config/observability/`, `.github/workflows/ci.yml` or `.github/actions/setup-platform/` (new `Detect Changes` job, which fails if its `git diff` fails), so Dependabot bumps of postgres, prometheus and grafana are smoke-tested; `CI Status Check` now needs both jobs and requires the smoke only when it was due to run (skipped is OK otherwise).
- `npm run check:pins` Node pin check moved to `checkNodePins` in `scripts/lib/versions.mjs` with unit tests for the `.nvmrc` / `engines.node` / `devEngines.runtime` mismatch paths; a missing `engines.node` is now reported as missing.

### Fixed

- `node-lts-watch`: a Node major whose end-of-life date is today now fails as end of life instead of warning "(0 days)".

### Documentation

- README: replace the placeholder Live demo URLs and hosted sign-in with "Hosted demo: coming soon" and point to the local `docker compose up` path; docs no longer imply a hosted demo is live.

### Upgrade notes

- From 0.2.0 (API 0.12.0): copy the new `.env.example` hosted keys if needed (the `DEMO_SUPERADMIN_*`, `DEMO_ADMIN_*` and `DEMO_CUSTOMER_*` lines can be removed from `.env`), then `npm run d:update` (or `docker compose pull` and `up -d --wait`). The `migrate` service applies the API 0.13.0 migrations (including the products category foreign-key rename and the `change_own_credentials` grant to existing custom roles).
- API 0.13.0 uses bullmq 6. A fresh install, or any local stack reset with `npm run d:reset`, can skip this. An existing deployment whose persistent Redis still holds bullmq 5 repeatable jobs must stop the old API, run the legacy-repeatables cleanup from the API bullmq 5 release, and only then start 0.13.0 (see the API [0.13.0 CHANGELOG](https://github.com/raouf-b-dev/ecommerce-store-api/blob/master/CHANGELOG.md) and `docs/infrastructure/REDIS.md` in the API repo).
- Migration 1787400000012 grants `change_own_credentials` to existing custom API roles; custom roles created after the upgrade must be granted `change_own_credentials` to keep change-password and logout-all. No migration grants `view_customer_pii`: every custom role, existing or new, must be granted `view_customer_pii` to see customer name, email and shipping address and to filter by them.

## [0.2.0] - 2026-10-19

Hybrid hosted-demo support, demo-reset Action, and CI hardening. Pins ecommerce-store-api 0.12.0, ecommerce-admin-dashboard 0.7.0 and ecommerce-store-web 0.6.0.

### Added

- `docs/HOSTED-DEMO.md` operator guide for the hybrid hosted demo: API + Postgres + Redis Stack on a VM behind Cloudflare Tunnel; admin on Cloudflare Pages; storefront on Vercel.
- `overrides/compose.hosted-api.yaml` API-tier overlay (no admin/web on the VM; Postgres/Redis compose-internal).
- API host publish bound to `127.0.0.1` in `compose.yaml` (local + Tunnel-friendly; not `0.0.0.0`).
- `.github/workflows/demo-reset.yml` scheduled / manual reset via `scripts/gates/demo-reset.mjs`; job skipped (no runner) while variable `DEMO_API_BASE_URL` is `disabled` or not an https origin; script no-ops without `DEMO_RESET_TOKEN`.
- `.github/actionlint.yaml` listing known repository Variables for actionlint.
- CI `dependency-review` on pull requests (same idea as ecommerce-store-api; wired into `CI Status Check`).
- `.secrets.example` plus `npm run env:init:secrets` to stage gitignored `.secrets` (generates `DEMO_RESET_TOKEN`) before uploading to GitHub.
- README Live demo placeholders and hosted env placeholders in `.env.example` (`PUBLIC_BASE_URL`, `CORS_ALLOWED_ORIGINS`, `AUTH_COOKIE_SAMESITE`, `DEMO_RESET_*`).

### Changed

- `SECURITY.md` distinguishes local Compose (public demo passwords; do not expose laptop ports) from hosted (private infrastructure secrets; tunnel to API only).
- Pin ecommerce-store-api to 0.12.0 (hosted reset + SameSite cookie support).
- Platform version `0.2.0`.

### Upgrade notes

- Refresh pins: copy new `.env.example` keys if needed, then `npm run d:update` (or `docker compose pull` and `up -d --wait`).
- Local full Compose is unchanged for contributors. Optional hosted API-tier: [docs/HOSTED-DEMO.md](docs/HOSTED-DEMO.md).
- Keep GitHub Actions variable `DEMO_API_BASE_URL=disabled` until the hosted API is live; then set it to the https origin and add secret `DEMO_RESET_TOKEN` (stage with `npm run env:init:secrets`).

## [0.1.0] - 2026-10-18

First tagged compose platform release. Pins ecommerce-store-api 0.11.3, ecommerce-admin-dashboard 0.7.0 and ecommerce-store-web 0.6.0.

### Added

- `compose.yaml` that starts Postgres, Redis Stack, the API, the admin dashboard and the storefront with `docker compose up -d --wait`, ordered by health checks.
- One-shot services: `jwt-keygen` (demo signing key in a volume), `migrate` (API migrations) and `seed` (demo catalog, users and orders, idempotent).
- `observability` profile with Prometheus and Grafana, provisioned with the API dashboards for the pinned API version.
- `.env.example` with every variable documented and versions pinned. Missing variables stop Compose with an error.
- Admin, storefront, and seed prefer GHCR pulls; seed falls back to building the API Dockerfile `seed` stage from the pinned tag when the seed image is missing.
- Lightweight npm gates: `setup`, `env:init` / `env:init:force`, `verify`, `check:agent`, `smoke`, `doctor`, `pr`, `check:pins`, `check:compose`, `check:resolved` (Makefile mirrors).
- Compose shortcuts: `npm run d:up`, `d:down`, `d:reset`, `d:up:obs`, `d:logs` (service filter via `npm run d:logs -- api`), `d:status`, `d:update`, `d:urls`, `d:open`, and related (via `scripts/compose/compose-cmd.mjs`).
- `versions.json` as the pin source of truth with `sync-pins` / `bump`.
- CI workflow with parallel jobs (Lint, Pin Sync, Compose Checks, Script Tests, Smoke Test) under a required `CI Status Check` aggregator; optional observability smoke on `workflow_dispatch`; shared `setup-platform` action.
- `Makefile` shortcuts (`setup`, `up`, `down`, `reset`, `logs`, `update`, `status`, `urls`, `open`, `verify`, `doctor`, `smoke`, `pr`, `bump`, `sync-pins`) with the same commands documented for PowerShell.
- Dependabot for GitHub Actions, infrastructure images in `compose.yaml`, and npm (PRs target `master`).
- `docs/DESIGN.md`, `config/observability/`, and `overrides/` for first-comer and contributor DX.
- Scripts laid out by job: `scripts/{compose,dx,gates,pins,lib}` (see `scripts/README.md`).

### Changed

- Default `API_NODE_ENV` is `staging` so mock checkout works on API 0.11.x.
- Storefront uses `API_INTERNAL_BASE_URL=http://api:3000`; removed the `web-network` socat sidecar.
- CI Validate monolith split into parallel jobs; branch ruleset requires only `CI Status Check`.
