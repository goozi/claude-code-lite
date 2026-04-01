## Summary

What does this PR change?

## Why

Why should this change exist?

## Scope

Which layer does this touch?

- app
- runtime
- tools
- permissions
- storage
- docs
- packaging

## Validation

What did you run locally?

- [ ] `bun run build`
- [ ] `bun run typecheck`
- [ ] `node ./bin/claude-code-lite.js --help`

If relevant:

- [ ] `node ./bin/claude-code-lite.js sessions`
- [ ] `node ./bin/claude-code-lite.js inspect latest`
- [ ] `node ./bin/claude-code-lite.js export-session latest --format markdown --output /tmp/session.md`
- [ ] `bun run build:exe`

## Notes

Anything reviewers should pay attention to:

- runtime behavior changes
- provider compatibility
- permission model changes
- transcript/session format changes
