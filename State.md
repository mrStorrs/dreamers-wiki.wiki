# Visible Wiki State

Reads and writes durable wiki state in `meta/state.json` and `Meta.md`.

## Key Points

- Tracks repository id, last processed commit, last successful run timestamp, and MCP version.
- Rejects malformed JSON and invalid commit values.
- Avoids hidden wiki dotfiles for durable state.

## Source

Planned from commit range `9d6806b8843e8c9cd49f6e82f8cd460fe3d76520..81cacf9751c7636f273530fff31167f05a338958`.

Planner reason: Create documentation because src/state.ts changed without a matching wiki page.
