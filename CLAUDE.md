# CLAUDE.md

Guidance for Claude Code in this repository. The repository's full agent rules
live in AGENTS.md (product authority, architecture, performance, tests, PRs) and
are imported here; this file adds what each session would otherwise have to
rediscover or ask.

@AGENTS.md

## Repository at a glance

- REA (`rea-agents` on npm): a local-only reverse-engineering CLI and MCP
  server. TypeScript, ESM (`"type": "module"`), built with `tsc` plus rolldown,
  orchestrated by Turborepo.
- This checkout is the fork `Raufkhanp/reverse-engineering`; upstream is
  `morluto/rea`. Push and open PRs against the fork unless told otherwise.
- `src/` holds providers (`ghidra/`, `ida/`, `hopper/`, `frida/`, `rizin/`, …),
  shared workflows (`application/`), contracts (`contracts/`, `domain/`), wiring
  (`composition/`), and the CLI/MCP adapters (`cli/`, `server/`). Unit tests sit
  beside sources as `*.test.ts`; `tests/` holds boundary, acceptance,
  conformance and process-global suites.
- `third_party/` submodules are not initialised by default and are not needed
  for typecheck, lint, build or source tests.

## Toolchain

- Pinned: Node 24 (`.nvmrc` 24.22.1) and npm 11 (`packageManager`). Node 22.23.4+
  is also accepted by `engines`, and `.npmrc` sets `engine-strict=true`.
- In the Claude Code cloud container the default `node` (and
  `/usr/local/bin/node`, which AGENTS.md suggests for Cursor Cloud) is Node 22
  with npm 10. Use Node 24 by prefixing commands with
  `PATH=/opt/node24/bin:$PATH` (or `source use-node-24`).
- Fresh container: `node_modules/` is absent. Run `npm ci` first (about 20 s).
  Most scripts run `deps:check`, which fails with "Run `npm ci`" when the
  install is stale.

## Build and test commands (verified)

```bash
npm ci                                  # install locked deps
npm run check:fast                      # cached typecheck + lint (~15 s); the pre-push hook
npm run test:local -- src/config.test.ts  # source tests, no build (~1 s per file)
npm run test:focused -- tests/acceptance/applications/runtime.test.ts  # exact files + required artifacts
npm run test:changed                    # tests affected since merge base with origin/main
npm run build:cached                    # runtime + packaged skill into dist/ and skills/ (~15 s)
npm run lint:fix && npm run format      # oxlint --fix, then oxfmt
npm run verify:test-discovery           # after adding or moving test files
npm run docs:check                      # after changing generated docs or catalogs
npm run check:pr                        # full local gate; slow, use for broad changes only
```

- `npm test` builds artifacts first and runs the whole vitest suite; prefer the
  focused commands above.
- `verify:*` scripts drive real providers (Ghidra, Hopper, IDA, Frida, browsers,
  devices). Most are unavailable here (Java and gdb exist; Ghidra, IDA, Hopper,
  rizin and Frida do not). Do not report them as run; state the coverage gap.
- `npm run test:python` needs `python3` (3.13 available).

## Code style

- oxfmt formats everything (80 columns, imports not sorted); oxlint lints with
  repo-specific `rea/*` rules in `.oxlintrc.json`. Warn thresholds: 500 lines
  per file, 100 lines per function, complexity 20, max depth 4, max 4 params.
- Module import boundaries are enforced by `verify:module-boundaries` (part of
  `npm run lint`): dependencies flow inward, domain → providers → application →
  CLI/MCP.
- Model expected failures with the tagged error algebra and `Result`; parse
  unknown input at the owning boundary (see AGENTS.md).
- Husky hooks: pre-commit runs lint-staged (oxlint --fix + oxfmt on staged
  files); pre-push runs `npm run check:fast`. Do not bypass them.

## Generated files: never commit

`dist/`, `skills/`, `docs/public/product-catalog.json`,
`docs/verification/managed-conformance-*.json`, `.cache/`, `node_modules/`.
Edit the packaged skill in `.agents/skills/reverse-engineer-anything/` and the
source contracts, then regenerate. `npm run build:cached` leaves the working
tree clean.

## Commits and PRs

- Conventional Commits with a scope, as in history:
  `fix(environment): validate JSON pointer array indexes`. Breaking changes use
  `!` or a `BREAKING CHANGE:` footer. The PR title becomes the squash commit and
  changelog entry.
- Fill `.github/pull_request_template.md`. Leave the **Author readiness**
  checkboxes unchecked for the human owner; never attest to human review.
- Report only checks that actually ran, and list real-provider coverage that
  was not exercised.

## Repo skills

`.agents/skills/` holds project skills worth reading when relevant:
`rea-tool-design` (MCP tool changes), `rea-analysis-optimization`
(performance work), `rea-ci-tests-audit` (CI and test pruning),
`rea-changelog-update` (changelog edits).
