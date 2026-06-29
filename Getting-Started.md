# Getting Started

## Prerequisites

- Node.js 18 or newer.
- The authenticated GitHub CLI: `gh auth status --hostname github.com` must pass.
- Local Git credentials that can fetch and push the repository wiki when approved.
- A GitHub Wiki that has at least one page so GitHub exposes `.wiki.git`.

## Install And Build

```bash
npm install
npm run build
```

The local MCP server entry point is `dist/index.js`. The package bin is `dreamers-wiki-mcp`.

## Local Repository Mode

Use local mode when the harness is already running inside the project repository. Build the MCP server, prepare the wiki workspace, gather repository/wiki context, review the generated diff, and push only after approval.

## Explicit Owner/Repo Mode

Use explicit mode when the harness targets a repository by name. Pass the target as `owner/repo`; the workflow prepares project and wiki workspaces under the ignored `.dreamers-wiki/workspaces/` tree.

## First Run Notes

On first run there may be no `meta/state.json`. In that case the selected commit range starts from the empty tree or another explicit base, then the approved push writes visible state for future runs.
