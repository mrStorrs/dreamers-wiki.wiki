# Troubleshooting

## `GH_AUTH_REQUIRED`

Run:

```bash
gh auth login --hostname github.com
gh auth status --hostname github.com
```

## `WIKI_UNAVAILABLE`

Confirm the GitHub Wiki exists and has at least one page. GitHub may not expose `.wiki.git` until the first page is saved through the web UI.

## `WIKI_WORKSPACE_DIRTY`

Inspect the cached wiki workspace with `git status`. Commit, stash, or discard those changes outside the workflow before retrying.

## Invalid State

Open `meta/state.json`, fix malformed JSON or invalid commit SHAs, and keep `Meta.md` aligned for human review.

## Push Failure

Fix credentials, branch/remote availability, or network issues. Re-review the local diff and rerun approval only after the final diff is acceptable.
