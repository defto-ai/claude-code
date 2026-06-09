# AGENTS.md

Guidance for AI agents working in this repository.

## Cursor Cloud specific instructions

### Product overview

Single-process **Claude Code CLI** monorepo (Bun + TypeScript + React/Ink TUI). There is no Docker Compose or multi-service backend. See `CLAUDE.md` and `README.md` for architecture and commands.

### Running the CLI

- **Dev mode** (injects `MACRO.*` defines — required for direct `cli.tsx` usage): `bun run dev`
- **Do not** run `bun run src/entrypoints/cli.tsx` directly without dev defines; `--version` will fail with `MACRO is not defined`.
- Correct version check: `bun run dev -- --version` → expect `2.1.888 (Claude Code)`
- **Built artifact**: `bun run build` then `bun dist/cli.js` (or `node dist/cli.js`)
- **Pipe / AI mode** requires API credentials via `/login` (Custom Platform) or `~/.claude/settings.json` `env` block — not needed for lint/test/build.

### Lint, test, build

| Command | Notes |
|---------|-------|
| `bun run lint` | Biome; decompiled code has many pre-existing warnings/errors (expected) |
| `bun test` | ~2031 tests; **1 known failure** in `tests/integration/cli-arguments.test.ts` (hardcoded absolute `require()` path from upstream decompilation) |
| `bun test src/` | Unit tests only — 1998 pass, 0 fail |
| `bun run build` | Outputs `dist/cli.js` + ~450 chunks |
| `bun run health` | Full lint + test + build + knip (slow; lint may fail) |

### Non-interactive subcommands (good for smoke tests)

- `bun run dev -- --help`
- `bun run dev -- mcp list`
- `bun run dev -- doctor` — may hang in headless/cloud terminals (Ink TUI); prefer `--help` / `mcp list` for smoke checks

### Feature flags

Enable via `FEATURE_<NAME>=1` env var. Dev mode defaults: `BUDDY`, `TRANSCRIPT_CLASSIFIER`, `BRIDGE_MODE`, `AGENT_TRIGGERS_REMOTE` (see `scripts/dev.ts`).

### Ripgrep

`bun install` postinstall downloads ripgrep to `src/utils/vendor/ripgrep/`. First install may log a harmless `dist/download-ripgrep.js` not-found before the TypeScript fallback runs.
