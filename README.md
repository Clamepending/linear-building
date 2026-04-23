# Linear Building

Repo-first BuildingHub package for Linear.

Let agents triage issues, inspect project state, and prepare Linear updates through an MCP or helper command.

This package mirrors the reviewed BuildingHub manifest for `linear`. Installing the building contributes setup guidance, Agent Town placement metadata, and agent-facing capability notes only. It does not grant credentials, run service actions, or install executable code from this repository.

## What It Connects

- Requires a Linear MCP, OAuth connector, or API token configured where the agent runs. BuildingHub only records the setup path.
- Tool surface: `linear`
- Tool surface: `LINEAR_API_KEY`
- Endpoint: `Linear API docs`
- Endpoint: `Linear MCP`
- Capability: `linear`
- Capability: `LINEAR_API_KEY`

## Setup Expectations

1. Connect Linear: Authorize the MCP or provide an API key to the agent environment.
2. Set team boundaries: Document which Linear teams, projects, and update actions are allowed.
3. Install the building: Add Linear to Agent Town once access has been reviewed.

## Safety Notes

- Keep secrets, tokens, private keys, account IDs, local-only data, transcripts, screenshots, and private user content out of this package repository and the BuildingHub catalog.
- Treat this repository as declarative metadata. Executable helpers belong in separately reviewed integrations.
- Secret setup variables are named only for review: `Linear access`.

## Source Files

- `buildinghub/building.json` is the source manifest submitted to BuildingHub.
- `assets/thumbnail.svg` is the catalog thumbnail.
- `docs/review-notes.md` records the review checklist for this version.

## Official Links

- [Linear docs](https://developers.linear.app/docs)

