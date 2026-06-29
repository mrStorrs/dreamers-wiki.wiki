# Testing And Fixtures

The default automated suite avoids live GitHub dependencies.

## Test Areas

| Topic | Details |
|---|---|
| Command runner | Command success, failure, timeout, and spawn errors. |
| Config | Defaults, JSON parse errors, and schema validation. |
| Workspace | Local/explicit targets, auth failures, missing repos, dirty wiki workspaces, and remote mismatches. |
| State | Visible state parsing, validation, first-run ranges, normal ranges, and metadata writes. |
| Context | Repository context, wiki context, planning, related pages, and stale candidates. |
| Wiki edits | Create/update, diff review, stale actions, no-approval, approved local push, and push failure recovery. |
| Server tools | Tool registration, handler validation, structured JSON responses, and no-approval push behavior. |
| Harness scaffolding | Codex/Copilot files, approval gates, stale safeguards, and home-directory hygiene. |
| Docs release | README modes, examples, troubleshooting, release readiness, and fixture references. |

## Release Fixtures

Release-readiness scenarios cover first-run state, normal commit ranges, dirty wiki workspaces, missing wiki repositories, stale page candidates, and push failures.
