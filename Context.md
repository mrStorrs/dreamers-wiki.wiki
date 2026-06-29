# Repository And Wiki Context

Builds the planning input from commit ranges, changed files, selected source files, existing wiki pages, and related pages.

## Key Points

- Reads commit metadata and name-status diffs for the requested range.
- Summarizes current wiki Markdown pages and visible metadata files.
- Creates structured page create/update/stale-candidate plans without embedding a model provider.

## Source

Planned from commit range `9d6806b8843e8c9cd49f6e82f8cd460fe3d76520..81cacf9751c7636f273530fff31167f05a338958`.

Planner reason: Create documentation because src/context.ts changed without a matching wiki page.
