# Workspace Management

Workspace preparation is responsible for making Git operations predictable before wiki edits begin.

## Local Mode

Local mode uses the current project checkout as the project workspace and prepares a separate wiki checkout under `.dreamers-wiki/workspaces/<owner>/<repo>/wiki`.

## Explicit Mode

Explicit `owner/repo` mode clones or fetches both project and wiki workspaces under the ignored workspace root.

## Safety Checks

- Require authenticated `gh` for `github.com`.
- Reject non-GitHub.com remotes for v1.
- Reject invalid `owner/repo` targets.
- Stop if the cached wiki workspace has uncommitted changes.
- Reject cached workspaces whose `origin` does not match the expected remote.

## Common Failure Codes

`GH_AUTH_REQUIRED`, `UNSUPPORTED_REMOTE`, `INVALID_TARGET`, `PROJECT_UNAVAILABLE`, `WIKI_UNAVAILABLE`, `WORKSPACE_REMOTE_MISMATCH`, and `WIKI_WORKSPACE_DIRTY`.
