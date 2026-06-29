# MCP Tool Reference

## Tool Surface

| Topic | Details |
|---|---|
| `dreamers_wiki_status` | Reports local server readiness without GitHub or wiki mutation. |
| `dreamers_wiki_repository_context` | Gathers commits, changed files, diffs, and selected file contents for a project path and commit range. |
| `dreamers_wiki_wiki_context` | Summarizes existing wiki pages, metadata files, and related pages for changed files. |
| `dreamers_wiki_plan_updates` | Creates structured `pagesToCreate`, `pagesToUpdate`, and `stalePageCandidates` from repository/wiki context. |
| `dreamers_wiki_apply_edits` | Applies caller-provided page content and approved stale actions to the local wiki workspace only. |
| `dreamers_wiki_review_diff` | Returns local wiki `git status` summary and a Git diff for user review. |
| `dreamers_wiki_push` | Commits, writes visible metadata, and pushes only when `approved: true`. |

## Mutating Tool Rule

Mutating tools require an explicit `wikiPath`. The server should never guess a writable wiki checkout for edit, diff, or push operations.
