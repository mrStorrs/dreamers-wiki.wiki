# Workspace Preparation

Resolves local and explicit `owner/repo` targets and prepares clean project/wiki workspaces.

## Key Points

- Uses the authenticated `gh` CLI and local Git credentials.
- Supports local repository mode and explicit GitHub repository mode.
- Stops before mutation when the cached wiki workspace has uncommitted changes.

## Source

Planned from commit range `9d6806b8843e8c9cd49f6e82f8cd460fe3d76520..81cacf9751c7636f273530fff31167f05a338958`.

Planner reason: Create documentation because src/workspace.ts changed without a matching wiki page.
