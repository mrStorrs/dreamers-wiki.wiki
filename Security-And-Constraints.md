# Security And Constraints

## Security Rules

- Use the user's authenticated `gh` CLI and local Git credentials.
- Do not store GitHub tokens or add OAuth for v1.
- Do not log secrets, tokens, PII, or full request/response bodies.
- Reject unsafe wiki paths before writing files.
- Never push wiki changes without explicit approval.

## Product Constraints

- GitHub.com only for launch.
- Manual invocation only; no scheduled or CI automation for wiki updates.
- No specific LLM provider embedded in the MCP server.
- State is visible in wiki files, not hidden dotfiles.
- Delete and rename of stale pages require explicit approval.
