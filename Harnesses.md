# Harnesses

The v1 repo keeps Codex and Copilot as first-class harnesses.

## Codex

`.codex/skills/dreamers-wiki/SKILL.md` describes the Codex workflow. It tells Codex to build the server, use the MCP tools in order, draft content in the harness, review the diff, and push only after approval.

## Copilot

`.github/copilot-instructions.md` and `.github/instructions/dreamers-wiki.instructions.md` describe the same workflow for Copilot.

## Shared Rules

- Use the repo-local MCP server instead of reimplementing Git behavior.
- Show the diff before push.
- Never push without explicit approval.
- Never delete or rename stale pages without explicit selected-action approval.
- Do not install persistent harness assets into home directories without user approval.
