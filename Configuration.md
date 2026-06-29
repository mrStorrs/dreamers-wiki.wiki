# Configuration

## Default Configuration

Without a config file, `dreamers-wiki` uses:

- `workspaceRoot: .dreamers-wiki/workspaces`
- `githubHost: github.com`
- `commandTimeoutMs: 30000`

## Optional Config File

`dreamers-wiki.config.json` can override the workspace root and command timeout. `githubHost` remains restricted to `github.com` for v1.

## Ignored Workspaces

`.dreamers-wiki/`, `dist/`, `node_modules/`, and local Dreamers artifacts are ignored by Git.
