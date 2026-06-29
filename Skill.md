# Codex Skill

Repo-local Codex workflow for running dreamers-wiki against this repository.

## Key Points

- Builds the MCP server before use.
- Calls the MCP tools in workflow order instead of reimplementing Git or wiki behavior.
- Stops after diff review unless the user explicitly approves the wiki push.

## Source

Planned from commit range `9d6806b8843e8c9cd49f6e82f8cd460fe3d76520..81cacf9751c7636f273530fff31167f05a338958`.

Planner reason: Create documentation because .codex/skills/dreamers-wiki/SKILL.md changed without a matching wiki page.
