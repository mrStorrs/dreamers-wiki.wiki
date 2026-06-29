# State And Commit Ranges

The wiki stores state visibly so humans can inspect what the tool believes it has processed.

## Files

- `meta/state.json` is machine-readable state.
- `Meta.md` is the human-readable companion page.

## State Fields

| Topic | Details |
|---|---|
| `repository` | The `owner/repo` identifier processed by the run. |
| `lastProcessedCommit` | The commit SHA advanced after an approved push succeeds. |
| `lastRunAt` | The timestamp for the successful run. |
| `mcpVersion` | The dreamers-wiki package version used for the push. |

## Commit Range Selection

Commits since `lastProcessedCommit` guide planning. When state is missing, the first run can use a null base or another explicit base supplied by the caller.
