# Screenstage Agent Integration Status

This note records what is already implemented for agent-friendly use and what still belongs on the roadmap. It is intentionally not required reading for normal CLI usage; start with [for-agents.md](./for-agents.md) and [cli-contract.md](./cli-contract.md) for the supported integration surface.

## Current Position

Screenstage is a browser demo capture engine with two supported workflows:

- `run` for scripted, repeatable captures
- `record` for human-driven studio captures that still produce structured artifacts

The CLI is already usable from agent-assisted development loops where a local app, static page, or deployed URL needs to become a polished product demo video.

## Implemented

- Machine-readable `--json` mode for `run` and `record`
- Stable exit-code categories documented in [cli-contract.md](./cli-contract.md)
- Manifest-based artifact discovery for videos, posters, contact sheets, recordings, markers, and generated demo files
- Config overrides for output directories, headless/visible browser mode, and capture output shape
- A portable skill under [skills/screenstage/](../skills/screenstage/) with config and troubleshooting references
- Dedicated docs for authoring, configuration, CLI contract, and agent use

## Still Worth Improving

- Add more copyable agent examples that inspect `manifest.json` after a run
- Add intent-oriented presets such as `launch-demo`, `feature-walkthrough`, or `docs-snippet`
- Improve post-run summaries so humans and agents immediately see the final video, manifest, warnings, and likely next action
- Consider a narrow JavaScript API after the CLI contract has more real-world use
- Consider MCP only if cross-editor agent integration becomes a concrete goal

## Design Guidance

Keep the CLI contract as the foundation. Skills, scripts, and future integrations should wrap the CLI and manifest rather than depending on ad hoc stdout parsing or internal module structure.

When adding agent-facing features, prefer:

- explicit flags over implicit prompts
- stable JSON fields over prose-only output
- actionable errors over generic failures
- examples that work against localhost and static HTML without extra services

## Readiness Bar

Screenstage is agent-ready when these statements stay true:

- an agent can discover the right command from docs or skill metadata quickly
- an agent can run a capture without getting stuck in interactive prompts
- an agent can classify common failures from exit code plus JSON output
- an agent can find the final video and supporting artifacts from the manifest alone
- a developer can embed the core flow without shell-specific adapters
