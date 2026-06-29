# Local Edits And Diff Review

Local edits are the core review boundary.

## Edit Application

`dreamers_wiki_apply_edits` writes caller-provided page content into the local wiki workspace. It can create pages, update pages, and process approved stale actions.

## Diff Review

`dreamers_wiki_review_diff` returns both a concise status summary and a full Git diff. The user should inspect this before any push.

## Path Safety

The edit layer rejects absolute paths and parent-directory traversal. Wiki paths must resolve inside the wiki workspace.
