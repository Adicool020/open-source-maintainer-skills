---
name: pull-request-review
description: "Review changes for correctness, safety, and maintainability."
---

# Pull Request Review

Review changes for correctness, safety, and maintainability.

## Workflow

1. Read the diff fully before commenting; skimmed reviews miss the risky line.
2. Check tests exist for new behavior and fail without the change.
3. Watch for secrets, debug code, and unrelated formatting churn in the diff.
4. Prefer small pull requests; ask to split changes that mix refactor and feature.
5. Approve explicitly when satisfied so authors are not left guessing.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never merge code you have not read, and never publish credentials, tokens, or private user data in issues, releases, or changelogs.
- Document what was actually done, with dates and versions, so results stay reproducible.
