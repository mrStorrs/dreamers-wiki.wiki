# Architecture

The implementation keeps the MCP server provider-neutral. The server handles Git, workspace, state, planning, and wiki mutation mechanics. Harnesses such as Codex or Copilot decide how to draft page content from the structured plan.

| Topic | Details |
|---|---|
| `src/server.ts` | Creates the MCP server and registers the tool surface. |
| `src/tools.ts` | Defines handlers for status, context, planning, local edits, diff review, and approval-gated push. |
| `src/workspace.ts` | Resolves local and explicit targets, verifies GitHub auth, clones/fetches workspaces, and rejects dirty wiki workspaces. |
| `src/context.ts` | Reads commit ranges, changed files, diffs, selected source files, existing wiki pages, metadata files, and related pages. |
| `src/state.ts` | Loads and writes visible wiki state in `meta/state.json` and `Meta.md`. |
| `src/wiki-edits.ts` | Writes local page edits, marks stale pages, returns review diffs, and performs approved push with metadata updates. |
| `src/command-runner.ts` | Runs Git and GitHub CLI commands with consistent error handling. |

## Boundary

The server does not call an LLM provider. It returns structured context and plans; the caller drafts content and sends approved page content back for local application.
