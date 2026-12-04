# Session handoff

Current-only handoff. Shipped history belongs in specs, Git/PRs, and short-lived `FEATURES.json`
entries. Validated by `scripts/check-handoff.mjs` and the harness size budget.

## Current state

- Date: 2026-12-04.
- Queue: F173, F174, F175 passing; F170 queued (historical 0.4.5 release follow-up). No active plan.
- Qyre 0.5.0 is published on npm and GitHub. It requires Bun 1.4.5+; README has upgrade notes.

## Completed

- F173 moved package management and runtime to Bun 1.4.5 (PR #200).
- F174 made the Postgres pool-error tests terminate the adapter's own connection (PR #201).
- F175 released 0.5.0 (release PR #202, tag v0.5.0). All ten npm latest tags are 0.5.0; a fresh
  `bun add qyre@0.5.0` runs the CLI, ships the web UI, and loads better-sqlite3 on Bun.

## In progress

- No active implementation. F170 remains queued for the historical 0.4.5 release record.

## Known issues / blockers

- npm Trusted Publishing needs registration for `ensp1re/qyre`, workflow `release.yml`, for each
  public package. The 0.4.6 and 0.5.0 workflows failed authentication; local publication worked
  with a token in the gitignored project `.npmrc`.
- npm processes new versions asynchronously: `latest` and tarballs can take several minutes to appear.
- A separate Postgres fixture race (`tuple concurrently deleted` in `beforeAll` when postgres and
  conformance suites run in parallel) can still fail a check run.
- `scripts/verify-npm-package.mjs` gets 401 from `/api/health` (needs a session token) on Bun and
  Node, and leaves its server running on failure.
- Use Bun 1.4.5+ from the repo root for install, scripts, tests, and the CLI. Type checks use TypeScript 7;
  lint/declaration tools use Microsoft's TypeScript 6 compatibility API via the `typescript` alias.
- Playwright 1.64.1 and Chromium work from the default browser cache.
- Web consumes UI/server/driver `dist/`; rebuild dependencies after changes. CLI bundles web assets
  at build time. SQLite 13 needs no rebuild on supported platforms.
- Docker may require `/Applications/Docker.app/Contents/Resources/bin/docker` on macOS.
- Previously deferred UI scope remains: column resize/reorder/frozen columns, toolbar regrouping,
  drag-to-select multi-cell copy/paste, and JSON syntax highlighting.

## Next steps

- Register npm trusted publishers before the next automated release.
- Fix the Postgres fixture race and `scripts/verify-npm-package.mjs`.
- Resume F170 release-record follow-up, then the pending UI/UX audit.
