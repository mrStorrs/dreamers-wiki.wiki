# Wiki Edit And Push Flow

Applies local wiki edits, returns review diffs, and commits/pushes only after explicit approval.

## Key Points

- Requires an explicit wiki workspace path for mutating tools.
- Marks stale candidates by default and only deletes or renames when the selected action is approved.
- Writes visible state during approved pushes and restores metadata if the push fails.

## Source

Planned from commit range `9d6806b8843e8c9cd49f6e82f8cd460fe3d76520..81cacf9751c7636f273530fff31167f05a338958`.

Planner reason: Create documentation because src/wiki-edits.ts changed without a matching wiki page.
