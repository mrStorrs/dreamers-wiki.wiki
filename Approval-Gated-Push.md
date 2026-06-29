# Approval Gated Push

The push tool is intentionally strict.

## Without Approval

When `approved` is false, the result is `approval-required`. No commit is created, no push is attempted, and state is not advanced.

## With Approval

When `approved` is true, the tool writes `meta/state.json` and `Meta.md`, stages wiki changes, commits them, and pushes the wiki branch.

## Push Failure

If the push fails, metadata is restored to its previous state and the local edits remain available for inspection. The response reports `push-failed` with recovery guidance.
