---
name: dependency-updates-oss
description: "Keep dependencies current without breaking users."
---

# Dependency Updates for OSS

Keep dependencies current without breaking users.

## Workflow

1. Automate update proposals but review changelogs before merging majors.
2. Pin versions in lockfiles for applications; use ranges carefully in libraries.
3. Watch security advisories for your direct and transitive dependencies.
4. Drop unmaintained dependencies before they become the project's risk.
5. Test on the oldest supported runtime, not only the newest.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never merge code you have not read, and never publish credentials, tokens, or private user data in issues, releases, or changelogs.
- Document what was actually done, with dates and versions, so results stay reproducible.
