# Command Runner

Wraps child process execution for Git and GitHub CLI calls.

## Key Points

- Captures stdout, stderr, exit code, timeout, and spawn failures in a consistent result shape.
- Raises `CommandRunnerError` when a command fails so workspace and push layers can return useful recovery messages.
- Keeps shell execution explicit by passing command arguments as arrays.

## Source

Planned from commit range `9d6806b8843e8c9cd49f6e82f8cd460fe3d76520..81cacf9751c7636f273530fff31167f05a338958`.

Planner reason: Create documentation because src/command-runner.ts changed without a matching wiki page.
