# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

AGENTS.md (imported above) holds the binding rules: scope, pentest safeguards, what may leave the machine, the CLI/UI contract and the checks required before shipping. This file adds day-to-day commands and how the pieces fit together.

## Commands

Bun only; the version is pinned in `.bun-version` (release builds with `--target`/`--all-targets` refuse any other).

```sh
bun install --frozen-lockfile
bun run dev                      # UI with hot reload on :5173, API on :6969
bun run start scan /path         # run the CLI from source
bun run typecheck                # tsc --noEmit; there is no separate linter
bun run test                     # bun test with the 30s timeout some tests need
bun run check                    # typecheck + tests + production build
bun run test:package             # tests the packed package and the dashboard lifecycle

# One file, or one test by name
bun test --timeout 30000 tests/server.test.ts
bun test --timeout 30000 tests/server.test.ts -t "origin"
```

`bun run dev` uses the real `~/.openhack` workspace: set `OPENHACK_HOME` to a scratch directory to avoid touching it, and `OPENHACK_DEV_API_PORT=6970` if an installed dashboard holds port 6969. `http://localhost:5173/?demo=onboarding#/` replays onboarding (development only; finishing it starts a real scan).

Pentest engine (Python 3.11+), from `src/harnesses/pentest/engine`:

```sh
python3 -m venv .venv && .venv/bin/pip install -e ".[test]"
PYTHONPATH=src .venv/bin/python -m pytest
PYTHONPATH=src .venv/bin/python -m pytest tests/test_guardrails.py -k "<name>"
```

The GitHub workflows do not run these Python tests, so run them locally after any engine change.

## Architecture

**`LocalWorkspace` (`src/core/workspace.ts`) is the hub.** The CLI (`src/cli/run.ts`) and the loopback API (`src/server/index.ts`) are thin layers over it. It owns running scans, settings and credentials, and constructs `LocalPentests`, `LocalChats` and the optional account. Its constructor options (`clientFactory`, `listModels`, `pentests`, `account`) are the seams tests use to inject fakes.

**Contracts.** `src/shared/` holds the zod schemas and types used by both the server and `web/`. A new API field or route usually touches the shared schema, the workspace, `src/server/index.ts` (including the `DashboardWorkspace`/`DashboardPentests` `Pick` types) and `web/src/api.ts`. The server's `errorStatus` derives HTTP status codes by matching error message text, so rewording a thrown error can change its status. Mutating requests need the `X-OpenHack-Client: dashboard` header and a JSON content type (`src/server/security.ts`).

**Providers.** Every provider implements `AgentClient` (defined in `src/harnesses/code-scanning/openai.ts`), chosen in `createClient` (`src/providers/index.ts`). Codex and Claude Code are driven by spawning the vendor CLI with its own tools disabled; OpenHack keeps control of the tool loop. Custom endpoints are referenced as `custom:<id>`.

**Code scan** (`scanner.ts`) is a checkpointed task queue, not a linear script:

- `planner` maps the project, then `research` tasks cover every source segment. Each candidate gets an `advocate` and a `validator`, then a `judge`; a validated finding gets a `proof` task. Duplicates are consolidated last.
- Unreviewed segments spawn focused recovery tasks. Work left over makes the scan `partial`, never `complete`.
- Finding IDs are fingerprints of file, CWE and evidence, which is how triage carries across scans. Changing `fingerprint` orphans saved triage.
- Resume requires an identical source hash, and persisted task assignments are not replanned. Keep `types.ts` schemas able to read older saved reports.

**Pentest** crosses a language and container boundary:

- `pentests.ts` (engagements, runs, triage) → `runner.ts` (writes the engagement file, starts the runner container) → Python `ph4.pentest`, which drives separate agent and egress-proxy containers through the Docker socket.
- The engine reports back as JSON lines on stdout. An engagement field or event therefore has to change on both sides: `HarnessEngagement` in `runner.ts` with `engine/src/ph4/engagement.py`, and engine events with `activity.ts` and `src/shared/pentest.ts`.
- Engine stages: recon, testing (one agent in `loop.py`, or with `workers` > 1 several on a shared graph: `swarm.py`, `graph.py`), review, independent replay (`validate.py`), then a proof of concept the harness itself runs twice, once as a control (`poc.py`). Model calls use the Responses API; `chat_compat.py` adapts endpoints that only offer Chat Completions.
- Images are tagged by a hash of their inputs (`images.ts`), so any edit under `engine/src` gives a new runner image. Images are pulled only by a digest in `engine/image-digests.json`; without one they are built locally.

**Storage.** Everything lives under `~/.openhack` (or `OPENHACK_HOME`/`--home`). Use the helpers in `src/core/files.ts` (`atomicJson`, `readRegular`, `privateDirectory`, `processLock`) rather than raw `fs`: they provide atomic writes, owner-only permissions, symlink checks and cross-process locking.

**Web** is a client-rendered React app with hash routes; filters live in the hash's query string (`web/src/url-state.ts`). Shared controls are in `web/src/components/controls`.

**Packaging.** `scripts/build.ts` builds `dist/web`, `dist/cli.js` and `dist/pentest-engine`. Standalone builds replace `src/server/embedded.ts` and `src/harnesses/pentest/embedded-engine.ts` with generated modules, so those two files are intentionally empty stubs in source; moving them breaks the build's path filters.

**Versions.** The installer's default version is hard-coded in `install.sh` and repeated in `README.md` and `tests/installer.test.ts`, separately from `package.json`.
