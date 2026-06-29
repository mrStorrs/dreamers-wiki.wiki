# dreamers-wiki

`dreamers-wiki` is a repo-local TypeScript MCP server for keeping a GitHub Wiki aligned with repository changes.

## Workflow

- Prepare clean project and wiki workspaces for either local repository mode or explicit `owner/repo` mode.
- Gather repository and wiki context from Git plus existing wiki pages.
- Plan page creation, updates, and stale-page candidates.
- Apply local wiki edits and review the Git diff.
- Push only after explicit approval.

## Main Pages

- [Workspace](Workspace) - target resolution, cloning, fetch, and dirty-workspace protection.
- [Context](Context) - repository/wiki context gathering and update planning.
- [Tools](Tools) - MCP tool surface used by harnesses.
- [Wiki Edits](Wiki-Edits) - local edit, diff review, metadata, and approval-gated push flow.
- [State](State) - visible `meta/state.json` and `Meta.md` metadata.
- [Examples](Examples), [Troubleshooting](Troubleshooting), and [Release Readiness](Release-Readiness) - user-facing docs and verification notes.

## Harnesses

- [Codex Skill](Skill)
- [Copilot Instructions](Copilot-Instructions)
- [Dreamers Wiki Harness Rules](Dreamers-Wiki.Instructions)

## Last Smoke Update

- Commit range: `968d4336dad67dd1582000fe4cd423b34b2f8b57..81cacf9751c7636f273530fff31167f05a338958`
- The update was generated through local diff review and pushed only after explicit approval.
