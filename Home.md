# dreamers-wiki

`dreamers-wiki` is a repo-local TypeScript MCP server for keeping a GitHub Wiki aligned with repository changes. It prepares clean workspaces, gathers repository and wiki context, plans page work, applies local edits, returns a Git diff for review, and pushes only after explicit approval.

## Start Here

- [Getting Started](Getting-Started) - install, build, and run the repo-local workflow.
- [Workflow Overview](Workflow-Overview) - end-to-end sequence from repository context to approved wiki push.
- [MCP Tool Reference](MCP-Tool-Reference) - what each tool does and when harnesses call it.
- [Architecture](Architecture) - how the TypeScript modules fit together.
- [Maintainer Runbook](Maintainer-Runbook) - validation, smoke testing, and release habits.

## Core Guarantees

- GitHub.com only for v1.
- Local repository mode and explicit `owner/repo` mode are both supported.
- Wiki state is visible in `meta/state.json` and `Meta.md`.
- Local edits and `git diff` review happen before any wiki push.
- No wiki push happens without explicit approval.
- Stale pages are marked by default; delete and rename actions require explicit approval.

## Current v1 Status

- Validation suite passes locally: install, lint, typecheck, tests, and build.
- The live GitHub Wiki was rebuilt from a clean clone during the full smoke pass.
- Current feature commit documented by this pass: `e3857eed7066ce05036700bdc981ed664e0a5813`.
