# AGENTS.md

This file provides guidance to agents when working in this repository.

## Stack

Single-package TypeScript plugin for **opencode v2** that hosts the **Agent
Host Protocol (AHP) 1.1.0** in-process (`@microsoft/agent-host-protocol`,
strict-pinned — the installed dist is the wire ground truth). House pattern
(shared with llama-sync): **no build step** — `package.json` `exports` point
at `./src/index.ts` and opencode (Bun runtime) loads the TS source directly;
pure, dependency-injected modules (`host.ts`, `bridge.ts`, `transport.ts`)
unit-tested with Vitest without an opencode runtime.
`docs/design.md` is the canonical design doc — the source of truth for
*why* the code is shaped the way it is (future work: `docs/futures.md`;
testing: `docs/testing.md`).

## Commands

- **Toolchain (Node 26 + pnpm)**: managed via [`mise.toml`](mise.toml) —
  first-time setup: `mise trust && mise install && mise run setup`. CI uses
  `jdx/mise-action` to consume the same config.
- **Bumping the pnpm version**: the pnpm version is read from the
  `packageManager` field in `package.json` (via
  `idiomatic_version_file_enable_tools` in `mise.toml`) — after bumping that
  field, just run `mise install` to fetch and install the new version. Shims
  resolve the declared version on every invocation, so no reactivation,
  reshim, or other mise config change is needed; CI picks it up automatically.
- **Typecheck**: `pnpm typecheck` (`tsc --noEmit` over source and tests).
- **Tests**: `pnpm test` (Vitest, `vitest run` — all suites in
  `src/test/`). There is no build step and no E2E suite in CI; live
  verification is done manually against the LAN test server via
  `scripts/ahp-client.mjs` (handshake/probe) and
  `scripts/ahp-turn-lifecycle.mjs` (full turn lifecycle).
- **Publishing**: CI only — the trusted-publisher workflow
  (`.github/workflows/release.yml`) runs on a daily schedule
  (09:00 America/Denver) and on manual trigger; a release guard skips the
  run when nothing has merged since the last release tag. It publishes
  `<major>.<minor>.<n>` — `<n>` one past the highest patch already
  published under that base on npm, so failed and skipped runs leave no
  gaps — and creates a tagged GitHub release (`v<version>`) with a short
  install pointer + the commits since the previous release.
  `prepublishOnly` runs typecheck + tests as a guard. Do not run
  `npm publish` from a shell (interactive 2FA blocks it; the user's
  terminal is the only other path).

## Critical Patterns

- **No build step — ever**: the package ships TS source; do not add a
  `dist/`, bundler, or build script. Edits to `src/` are picked up by
  opencode on location reload (local-path plugin installs load
  `./src/index.ts` directly).
- **Pure modules + DI (house pattern)**: every module that is unit-tested is
  a pure function/class with its dependencies (session access, timers,
  logging, sockets) injected — tests never touch the opencode runtime, the
  network, or the filesystem (see `src/test/transport.test.ts` for the
  current idiom).
- **R2 — the opencode server must stay up**: the plugin never throws out of
  `setup(ctx)`; every failure path (bad options, token failure, listener
  failure) logs and degrades gracefully with AHP off while opencode itself
  keeps serving. Follow this on any new failure mode.
- **Token always enforced**: the AHP listener refuses to start without a
  token, and a non-loopback bind requires one (R4). Never add a
  no-token dev mode.
- **ESM imports require `.js` extensions**: all internal imports use the
  explicit `.js` suffix (TS source references `.js` not `.ts`).
- **Code comments are self-contained**: source comments must not
  reference the docs (no `design §N`, no doc file names) — a comment has to make sense at the point of use.
  If a comment needs the docs to be understood, the
  explanation belongs in the comment.
- **AHP wire contract**: protocol behavior is defined by AHP 1.1.0 — when in
  doubt about a method/field, check `node_modules/@microsoft/agent-host-protocol`
  dist and the extracted VS Code AHP client sources (the local path is
  recorded in `docs/local.md` if present), and record the result in the
  affected `docs/design.md` section as current-state prose. The host's
  `serverInfo.version` is read from `package.json` at runtime
  (`pluginVersion()` in `src/index.ts`).
- **opencode v2 is per-location**: plugins load per location (a location
  boots on first use and is idle-evicted after 60 min by default). A
  plugin cannot stop the idle sweep — its published events carry no
  envelope `location`, so `LocationActivity` ignores them (design §15.3) —
  so an AHP location requires
  `experimental.location_idle_timeout: false` in its config.
- **Typecheck gotcha**: when piping `tsc` output (e.g. through `head`), use
  `set -o pipefail` first — otherwise the pipe masks `tsc`'s exit code and a
  broken build looks clean.

## Agent Rules

### Git

- **The user does all git commits and pushes manually.** Agents must never
  run `git commit`, `git push`, `git tag`, `git rebase`, or any other
  history-mutating git command. Prepare the working tree (stage nothing
  required — just make the changes), then tell the user exactly what to
  commit and push. Releases ride on the workflow's daily schedule (or a
  manual trigger), not on the push itself, so "ready to release" =
  "working tree complete, user pushes".
- `npm publish` is user-run only as well (interactive 2FA); CI is the normal
  publish path.

### Environment boundaries

- **Never touch the user's daily opencode service** — the
  `opencode serve --service` instance (its port and config location are
  recorded in `docs/local.md` if present) is the user's running service.
- The **LAN test server** (port 4098, AHP 8767, everything under
  `tmp/ahp-server/` at the repo root — isolated XDG homes plus the
  scaffolded `test-project/` location whose `.opencode/opencode.jsonc`
  pins this checkout) is brought up by `node scripts/ahp-server.mjs`
  (testing.md §3.1) and may be reloaded (`POST /api/location/reload`) or
  restarted (`--restart`) for testing.
- Scratch state goes under the gitignored `tmp/` directory at the repo
  root, never in tracked directories.

### Local environment (git-ignored)

- `docs/local.md` is an optional, git-ignored file holding this
  machine's local dev environment specifics (the README's Development
  section documents what belongs there). If it exists, read it before
  any work that touches live servers, machine-specific values, or local
  reference checkouts, and keep it current when such facts change.
  Record stable layout and purpose (paths, roles, conventions), not
  volatile state (a checkout's current branch or fetched tags, live
  values that change with use) — volatile state goes stale fast and
  misleads readers who trust it over checking the live system. Never
  commit it.

### Architecture constraints

- **Plugin interface only**: solutions must live inside the existing opencode
  plugin `setup(ctx)` interface — no separate processes (a sidecar `opencode
  acp` was explicitly rejected), no upstream opencode changes, no standalone
  bin (futures §5).
- **Transport is token-authenticated `ws://` (local LAN) or native `wss://`
  (TLS-terminated, same listener) for off-LAN** (D3); anything beyond native
  TLS (tunnels, proxies) is operational, not architectural.
- **AHP stays strict-pinned at 1.1.0.**

### Documentation updates

- **Docs are not notepads.** Every doc has one purpose (below); all doc
  changes MUST preserve it, land in the doc whose purpose covers the
  content, and be written in its register. House style is prose: no
  checkboxes, no strikethrough.
- **No observation/verification dates.** A fact learned from debugging,
  live verification, or upstream research is stated in the present
  tense with no date attached — in docs and in source-code comments
  alike. The date is immaterial to the fact; a dated "(verified
  <date>)" note is discovery-log phrasing, not current-state prose.
  A date that is itself the fact (e.g. an upstream release's
  published date) is different and stays.
- **Machine-specific facts live only in `docs/local.md`.** Personal
  and dev-environment details — hostnames, ports, deployment flags,
  absolute paths on a machine (`/home/...`), personal account names,
  what is currently loaded or configured on a live service, local
  reference checkouts — never appear in any committed file (docs,
  README, AGENTS.md, source). Committed text names *roles*, not
  *instances*: the daily opencode service, the LAN test server, the
  development machine — with the concrete values pointed at
  `docs/local.md` if present. Public project facts (the repository
  path in install commands, the npm package name, a model family used
  as a behavioral example) are not machine-specific and stay in place.
  If a learned fact is machine-specific, record it in `docs/local.md`
  rather than dropping it.
- [`docs/design.md`](docs/design.md) — the **current** design: use cases,
  architecture, lifecycle, protocol surface, error/recovery/persistence,
  and *why* the code is shaped that way. Behavior, architecture, and
  wire-contract changes MUST update it; new topics get a new §. It states
  what is true **now**, in present tense: fold learnings from debugging or
  live verification into the relevant section as current-state prose.
  Dated "findings" labels, discovery-log phrasing, and completed
  checklists do not belong there.
- [`docs/futures.md`](docs/futures.md) — **potential work only**: work
  candidates, gaps, upstream requests. Durable facts (e.g. how a client
  behaves today) belong in design.md; futures items cross-reference them.
- [`docs/testing.md`](docs/testing.md) — **how to verify**: unit/static/
  live suites, the test server, the scripts. Open verification checklists
  live here and are deleted wholesale when done, never ticked off.
- User-facing behavior (install, config, options) MUST update
  [`README.md`](README.md) and/or `options.example.jsonc`.

### Test execution

- After ANY code change, run `pnpm typecheck` and `pnpm test` before marking
  the task complete. Tests MUST pass — debug and fix root causes, never
  complete a task with failing tests.
- Changes that alter live behavior (transport, host) should be
  verified against the LAN test server with `scripts/ahp-turn-lifecycle.mjs` before
  asking the user to publish.

### API validation

- All third-party library/framework/SDK usage MUST be validated using the
  **context7 MCP** tool before implementation. Never assume API signatures —
  verify against up-to-date documentation.
