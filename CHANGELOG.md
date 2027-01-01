# Changelog

## Unreleased

## 0.3.11 — 2027-01-01

### Security

- Raise nested `hono` override to `^4.13.28` so production `npm audit`
  clears GHSA-fchq-xxfc-3c5m (Lambda Host-header path confusion) (#61)
- Bump `js-yaml` overrides to 4.3.3 / 3.15.3 (GHSA-2xrw-5p2q-h55j) (#61)
- Pin nested `glob` `^15.0.14`, `minimatch@9`/`@10` `^11.0.26`,
  `brace-expansion` 5.1.6, and `semver@6` 6.3.2 so the full audit
  clears the remaining test/lint advisories (#61)

## 0.3.10 — 2026-12-21

### Security

- Pin `cross-spawn` override to `^7.1.2` so production `npm audit`
  clears GHSA-ghv9-86vm-4v8m / GHSA-m6qr-m48x-3xhh / GHSA-w3gc-668g-rf8f
  (#57)
- Bump locked `semver` to 7.8.6 so production `npm audit` clears
  GHSA-rfgr-cjwv-66j6 (ReDoS in range parsing) (#58)
- Add weekly **Production Audit Fix** workflow: lockfile-only
  `npm audit fix --omit=dev` opens a PR when the production gate is
  red (no auto-merge; files an issue when a manual override is needed)
  (#58)

## 0.3.9 — 2026-11-16

### Security

- Raise nested `hono` override to `^4.13.16` (lockfile 4.13.17) so
  production `npm audit` clears the current moderate GHSA range
  (`<=4.13.15`) (#55)

## 0.3.8 — 2026-11-09

### Security

- Pin `@hono/node-server` to `^2.1.3` (lockfile 2.1.6) so production
  `npm audit` clears GHSA-rmxm-3fg6-px4f (serveStatic double-decode);
  raise Hono Override Watch safe floor to 2.1.3 (#53, tracks undo in #52)

## 0.3.7 — 2026-10-25

### Security

- Upgrade `zod` to v4 (^4.6.7): clears GHSA-mrhx-c7xc-m3w5 (memory exhaustion
  validating oversized collections); no fixed 3.x release (Vikunja #824)
- Bump indirect deps body-parser 2.4.0, fast-uri 4.2.3, hono, ip-address;
  `npm audit` is clean (Vikunja #824)

### Fixes

- Report the real package version in the MCP handshake (was hard-coded 0.3.0)
- Config defaults for logging and rate limits still apply under zod 4
  (`.prefault`); filter error messages map by zod issue code, not wording
- Launcher: follow nvm's default Node instead of a pinned v20 (Vikunja #819);
  keep smoke-check and build output off the MCP channel (Vikunja #823)

## 0.3.6 — 2026-10-09

### Fixes

- Count and render task relations for Vikunja's map-shaped `related_tasks`
  (was always "Found 0 relations") (#40; upstream democratize-technology#102;
  credit: mdbook / PR #37)

### Platform

- Bump `@modelcontextprotocol/sdk` to ^1.32.0 (clears production npm audit)
- Security Scan PR gate audits production deps (`--omit=dev`); full audit
  stays on the weekly schedule (dev-only handlebars/jest noise; handlebars
  4.7.10 blocked by `min-release-age=7` until ~2026-10-12)
- Publish from GitHub Actions via npm Trusted Publishing (OIDC); no long-lived
  `NPM_TOKEN` (Vikunja #755)

## 0.3.5 — 2026-10-05

### Platform

- Bump nested deps (`brace-expansion`, `braces`, `fast-uri`, `ip-address`,
  `markdown-it`, …) so weekly `npm audit` / Security Scan stays clean (#38)

## 0.3.4 — 2026-09-14

### Platform

- Bump `@modelcontextprotocol/sdk` to ^1.30.0 and drop the `@hono/node-server`
  override (Closes #15)
- Bump nested `hono` / `js-yaml` pins so weekly `npm audit` / Security Scan
  stays clean

## 0.3.3 — 2026-09-07

### Reliability

- Add `scripts/smoke-dist.sh` — post-build gate that starts the compiled server and
  asserts it answers a real MCP `initialize` (catches crash-on-import and stale
  `dist/`; Vikunja #682 / #715)
- Add `scripts/run-mcp.sh` — launcher auto-builds when `dist/` is missing or older
  than `src/`, smoke-tests before exec, rebuilds once on smoke failure

### Platform

- Pin MCP integration CI to Vikunja 2.5.0 (canary already green on `latest`)
- Describe the fork as Vikunja 2.5-ready (README, npm, MCP registry blurb)
- Bump nested deps (`browserslist`, `fast-uri`, `@humanfs/node`, `qs`, …) so
  weekly `npm audit` / Security Scan stays clean

### Docs

- README: document focused task tools, build smoke gate / `run-mcp.sh`,
  and shorten the old v0.2.0 architecture section

## 0.3.2 — 2026-08-11

### Fixes

- Serialize bulk create/update writes (default concurrency 1) and retry SQLite lock / 5xx errors (`VIKUNJA_BULK_WRITE_CONCURRENCY` to raise on Postgres)
- Assignees on create/assign use per-user APIs and verify persistence (Vikunja ignores the bulk assign body)
- Labels use additive `PUT` instead of the bulk labels route that cleared labels
- Task `percentDone` (0–100) on create / update / bulk
- Filtered task lists apply `done` / `filter` server-side before pagination (client-side fallback unchanged)

### Platform

- Bump nested dep overrides (`js-yaml`, audit pins) so npm audit stays clean
- README updated for fork highlights, team ops, and bulk concurrency

## 0.3.1 — 2026-07-26

### Fixes

- Pass task content through to Vikunja (no local content blocklist / false rejects)
- Include all list items in success responses (no silent drop when more than 10)
- Use `GET /tasks` for getAllTasks on Vikunja 2.x (node-vikunja still called `/tasks/all`)

### Platform

- Pin nested deps (`@hono/node-server`, `fast-uri`, `brace-expansion`) so npm audit stays clean
- Weekly Hono override watch: open an undo PR when the MCP SDK no longer needs the pin

## 0.3.0 — 2026-07-18

Republish after npm package delete + GitHub release cleanup. First clean release with working CI publish token (bypass 2FA, empty IP allowlist).

## 0.2.9 — 2026-07-17

Fix Release npm auth by overwriting setup-node userconfig (empty token line was winning).

## 0.2.8 — 2026-07-17

Fix Release workflow: write npm auth into setup-node's userconfig (not project `.npmrc`).

## 0.2.7 — 2026-07-17

Confirm Release workflow npm publish (scope + public access + refreshed `NPM_TOKEN`).

## 0.2.6 — 2026-07-17

Verify GitHub Release → npm publish with the corrected `NPM_TOKEN` secret (0.2.5 was published manually after the Action token failed).

## 0.2.5 — 2026-07-17

Republish via GitHub Release so the automated npm publish job completes successfully (0.2.4 is already on the registry; recreating that release could not overwrite it).

## 0.2.4 — 2026-07-17

Republish to fix broken npm package metadata (0.2.3 was not installable via `npm`/`npx` despite existing on the registry).

## 0.2.3 — 2026-07-17

First release of the **`@joyjit/vikunja-mcp`** soft fork (based on democratize-technology/vikunja-mcp).

### Fixes

- Stop HTML-encoding strings before Vikunja JSON API calls (titles/descriptions stay raw; HTML bodies work)
- Narrow SQL-keyword rejects that false-positived on ordinary titles like "Create…"
- `bulk-update` merges per task so unrelated fields are not wiped
- Task `update` honors `projectId` (move) and applies labels on create
- Project partial `update` preserves title and `parent_project_id` when omitted

### Platform

- Require Node.js 24+ (Active LTS)
- Dockerized MCP integration CI against Vikunja 2.3; weekly canary + Dependabot on the fork

### Notes

- Package renamed from `@democratize-technology/vikunja-mcp` → `@joyjit/vikunja-mcp`
- Upstream PRs remain open where applicable; prefer upstream once equivalent fixes ship there
