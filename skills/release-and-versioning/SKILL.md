---
name: release-and-versioning
description: "Ship versions users can reason about."
---

# Releases and Versioning

Ship versions users can reason about.

## Workflow

1. Follow semantic versioning: breaking, feature, and fix releases mean different things.
2. Tag releases in git and publish notes with highlights and breaking changes.
3. Test the exact artifact users will download, not only the source tree.
4. Keep a changelog updated per release instead of reconstructing it later.
5. Announce security fixes clearly with affected versions and upgrade steps.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never merge code you have not read, and never publish credentials, tokens, or private user data in issues, releases, or changelogs.
- Document what was actually done, with dates and versions, so results stay reproducible.
