# Maintainer Runbook

## Normal Development Validation

```bash
npm run lint
npm run typecheck
npm test
npm run build
```

## Real Wiki Smoke

- Use a clean ignored wiki workspace.
- Generate or draft useful project-level wiki pages rather than mirroring every changed file.
- Run local diff review and inspect page names before push.
- Push only after explicit approval.
- Verify the remote wiki HEAD and visible metadata after push.

## Release Notes

Update `docs/release-readiness.md` and `test-benchmarks.md` when validation or smoke status changes.
