## Dependency audit alerts

Notes for the `resolve-audit-alerts` skill: fixing `pnpm audit` alerts with lockfile updates and scoped overrides.

### Conventions
- Commit message and PR title: `security: Fix pnpm audit alerts`, or something more specific for a single change, e.g. `security: Update semver (GHSA-rfgr-cjwv-66j6)`.
- PR: assign it to yourself, with no reviewers or labels. CODEOWNERS requests reviews.

### Checks CI runs
- CI runs only the repository check, no build. Run `pnpm run build` yourself before committing.
