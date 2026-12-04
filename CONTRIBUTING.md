# Contributing to Qyre

This is the human-facing setup guide. If you're an AI coding agent working in this repo, start with
[`AGENTS.md`](AGENTS.md) instead - it routes into the full working contract (architecture, naming,
feature tracking, definition of done) that this file only summarizes.

## Prerequisites

- [Bun](https://bun.sh/) 1.4.5+ (version pinned in `package.json`'s `packageManager` field). Bun
  installs dependencies and runs the CLI, server, scripts, and tests; run scripts from the repo
  root so `bunfig.toml` applies. The `better-sqlite3` `^13` package includes portable native
  binaries for supported platforms, so no install-time compilation is needed.
- Type checks use TypeScript 7 (`tsc`). The `typescript` dependency aliases Microsoft's
  TypeScript 6 compatibility package for ESLint and declaration builds, which need its compiler API.
- [Docker](https://www.docker.com/) - needed for the Postgres/MySQL/MongoDB integration suites and
  for the pre-push gate (`bun run verify:pr` starts the compose stack); not for SQLite-only or
  UI-only work

## Setup

```bash
bun install
bunx playwright install chromium
bun run verify:pr   # starts/checks DBs; checks, build, smoke E2E, full E2E
```

**`bun run check` needs the test databases below**: the Postgres/MySQL/MongoDB adapter integration
suites run as part of `bun run test` and fail loudly if their `QYRE_TEST_*` env var is unset (SQLite
and pure unit tests need nothing external). The pre-push git hook runs the full `bun run verify:pr`
gate - it locates Docker, starts missing compose services, and runs checks plus smoke and full
E2E, so Docker must be available in the shell you push from.

## Running the local test stack

Copy `.env.example` to `.env` and start Postgres/MySQL/MongoDB with the committed
`docker-compose.yml` (matches `.github/workflows/ci.yml`'s service containers exactly, so this
reproduces what CI runs against):

```bash
cp .env.example .env
docker compose up -d
```

Root test/check commands load `.env` automatically without overriding values already exported by
CI or the current shell. `bun run verify:pr` also supplies the standard local URLs automatically:

```bash
bun run test              # unit + integration tests (Postgres/MySQL/MongoDB tests need the env vars)
bun run test:e2e           # smoke E2E, no database required
bun run test:e2e:full      # full E2E journey, needs Postgres/MySQL/MongoDB env vars
```

Integration tests fail loudly (not skip silently) if their database's env var is unset - see
`docs/RELIABILITY.md`.

## Running the app itself

`qyre <target>` (or `bun run dev` for the packages in watch mode) takes a database connection
string or a SQLite file path as its argument - it doesn't need any of the `QYRE_TEST_*` env vars
above, those are only for this repo's own test suite.

## Code style and architecture

- [`ARCHITECTURE.md`](ARCHITECTURE.md) - system map, layers, package boundaries.
- [`FRONTEND.md`](FRONTEND.md) - UI constraints and design rules.
- [`docs/NAMING.md`](docs/NAMING.md) - naming rules for packages, files, features.
- [`docs/CODE_ORGANIZATION.md`](docs/CODE_ORGANIZATION.md) - where things live inside a package.

Formatting and linting are enforced by `bun run check` (Prettier + ESLint) and a pre-commit hook
(Lefthook) - `bun run check` before opening a PR is the fastest way to catch anything CI would.

## Submitting a change

- Work on a branch, not directly on `main`.
- Keep PRs focused - one feature or fix per PR is easier to review than a bundle of unrelated
  changes.
- Run `bun run verify:pr` before committing. It verifies Docker, starts missing compose services, and
  runs checks plus smoke/full E2E.
- Push normally. Never use `--no-verify`; fix a failing pre-push gate instead of bypassing it.
- Open a draft PR, wait for both CI jobs, and record the PR/check evidence before marking the
  feature passing.
- Describe what changed and why in the PR description - the "why" matters more than the "what",
  since the diff already shows the what.

## Good first contributions

New engine drivers are the ideal first contribution: adapters are additive by design
(`packages/drivers/<engine>`), picked up by the same detection path with no engine-specific UI
branches, and the shared `@qyre/testing-conformance` suite tells you when yours behaves like the
existing four. Open a "New engine request" issue first so the scope is agreed before you build.

## Reporting issues

Open a GitHub issue using the matching template. For security vulnerabilities, do **not** open a
public issue - follow [`SECURITY.md`](SECURITY.md) to report privately.

## License

By contributing, you agree your contributions are licensed under the project's [MIT license](LICENSE).
