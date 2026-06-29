# Planning Model

Planning is deliberately structured rather than provider-specific. The MCP server identifies likely wiki work; the harness turns that into useful prose.

## Inputs

- Commit metadata.
- Changed file paths and statuses.
- Diff summaries and selected current file contents.
- Existing wiki page summaries.
- Metadata files and related pages.

## Outputs

- `pagesToCreate` for source topics without matching wiki pages.
- `pagesToUpdate` for changed topics that already have pages.
- `stalePageCandidates` for wiki pages tied to removed source topics.
- The commit range that the plan covers.

## Harness Responsibility

The harness must convert the structured plan into well-written documentation. It should group related changes into useful pages when that is better than a literal file-to-page mapping.
