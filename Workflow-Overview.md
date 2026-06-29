# Workflow Overview

The workflow is intentionally local-first. It should feel like editing a normal Git checkout, not like an automated publishing job.

## Sequence

- Check MCP readiness with `dreamers_wiki_status`.
- Prepare or resolve clean project and wiki workspaces.
- Read visible wiki state and select the commit range.
- Gather repository context: commits, changed files, diffs, and selected file contents.
- Gather wiki context: existing pages, metadata files, and related pages.
- Plan pages to create, pages to update, and stale page candidates.
- Draft Markdown content in the harness.
- Apply local wiki edits to an explicit wiki workspace path.
- Review summary plus `git diff`.
- Push only after the user explicitly approves the reviewed diff.

## No-Approval Behavior

If approval is absent, local wiki edits remain in the wiki workspace. The workflow returns `approval-required`, does not commit, does not push, and does not advance state.
