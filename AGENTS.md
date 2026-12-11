# AGENTS.md

Guidance for AI coding agents working in this repository.

## Project

Project name: Boilerplates CLI

A Python CLI for managing infrastructure boilerplates, template libraries, template rendering, and validation. Built with Typer and Jinja2.

## Scope and precedence

- This file applies to the repository tree rooted at the directory containing this `AGENTS.md` file.
- More deeply nested `AGENTS.md` files may add or override instructions for their subtrees.
- Before GitHub-facing work such as issues, branches, PRs, merges, tags, or releases, read this file and the relevant docs listed below.
- For release-related work, always read `RELEASE.md` first.

## Fork

- This repository (`rpbush/boilerplates`) is a fork of upstream `ChristianLempa/boilerplates` and tracks its default branch. All history so far is upstream's.
- Do not restructure, rename, or reformat upstream files. Keep local changes minimal and isolated so syncing with upstream stays conflict-free.
- Contributions meant for the project go upstream as PRs. Issues, releases, tags, and version bumps described in `CONTRIBUTING.md` and `RELEASE.md` belong to upstream; do not create them from this fork.

## Repository map

- Source: `cli/` - main CLI application and core runtime code.
- Tests: `tests/` - automated tests, fixtures, and test utilities.
- Contribution guide: `CONTRIBUTING.md` - setup, validation, GitHub workflow, and command overview.
- Docs: `docs/` - developer documentation and architecture notes.
- Release process: `RELEASE.md` - release PR, version, changelog, tag, and publish workflow.
- Scripts: `scripts/` - installer and helper scripts.
- GitHub automation: `.github/` - workflows, issue/PR templates, and repository scripts.
- Legacy library: `library/` - backward-compatibility template content for versions older than `0.2.0`; not the canonical modern template library.

## Documentation

Project documentation lives in `docs/`.

Agents should read the relevant docs before making changes and update docs when behavior, configuration, or workflows change.

### Documentation map

- `docs/architecture.md` - repository layout, module system, and core runtime components
- `docs/templates.md` - template format, variables, rendering, and validation behavior
- `docs/libraries.md` - library configuration and canonical external template library guidance
- `docs/display.md` - DisplayManager and CLI output rules

## Validation

Default checks before finishing code changes:

```bash
ruff check --fix .
ruff format .
python3 -m pytest
```

See `CONTRIBUTING.md` for setup and workflow details.

## Project conventions

- Follow existing project structure, naming, and patterns before introducing new ones.
- Keep changes focused on the requested task; avoid unrelated refactors or broad rewrites.
- When adding or changing behavior, update relevant docs and tests where practical.
- Do not commit secrets, tokens, private keys, or environment-specific credentials.
- Use custom exceptions from `cli/core/exceptions.py` for user-facing errors where applicable.
- Use `DisplayManager` for user-facing command output; never print directly from command, module, config, repository, validation, or template-rendering code. See `docs/display.md`.
- Do not treat `library/` as the canonical source for current template work. For `0.2.0+`, active templates live in the separate `boilerplates-library` repository. See `docs/libraries.md`.
- When answering which template kinds are supported, prefer registered modules in `cli/modules/` over legacy library contents.

## Offloading work to a local-model CLI agent (maintainer's workstation only)

On the maintainer's main workstation, `opencode` is set up with two
self-hosted models (a Qwen4 model on a home server and a smaller local Qwen
model), so a session there can hand small jobs to a separate CLI agent instead
of spending its own context and vendor usage on them. Both models are
self-hosted, so work given to them stays on the maintainer's own
infrastructure. This applies on that workstation only; anywhere else, check
what is installed first.

- **What to offload:** light admin work, simple coding tasks, online lookups
  and other small, self-contained jobs. Give the agent one clear task and the
  paths it needs. You stay responsible for the result: read it and check it
  before you rely on it. Commits and pushes stay with you.
- **How to start one:** `o4 "<task>"` runs one job on the server model,
  `o9 "<task>"` runs one job on the local model, and `oc` is the same wrapper
  for anything else. Always go through these wrappers: they supply the
  credentials. The agent works in the directory it is started in. Put
  `OPENCODE_ENABLE_EXA=1` in front of the command when the task needs web
  search; the search queries are the one part that goes to an external
  service, so keep private data out of a task that has it turned on.
- **Exit watcher, required.** Whoever starts a CLI agent (opencode or any
  other) must hold a watcher that notifies that same session, inside its own
  terminal interface, when the agent exits. Use your harness's own mechanism:
  in Claude Code, start the agent with Bash `run_in_background` (the session
  is notified when it exits) or watch it with Monitor; in other CLIs, their
  equivalent tracked background task. If yours has none, run the agent in the
  foreground within the tool's time limit, so that the call returning is the
  notice. A log file, a marker file, mail or any other place nobody is
  watching is not a watcher, and neither is a detached process (`nohup`, `&`,
  `setsid`, a detached tmux) that reports nothing back to your session. The
  agent's output may go to a file; the exit notice may not. If the agent has
  exited and no notification appeared in your session, the wrong watcher is
  configured: fix it before you start another agent. Start agents
  non-interactively (`o4`, `o9`, `oc run`), not in the interactive `oc`
  screen.
