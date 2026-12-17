# Repository governance

The `main` branch is protected by required pull requests, required review thread resolution, and required status checks. Pull requests merge manually by squash after the required checks pass and all review threads are resolved.

## AI PR review and zero-label policy

CI does not use PR gate labels (`risk:*`, `reviewed-ok`, `human-approved`, or `hold` are retired). Instead:

- **Automated AI PR review (`.github/workflows/pr-review.yml`):** comment-only review on ready, same-repo, non-bot pull requests using a digest-pinned `pragent/pr-agent` image with `openrouter/deepseek/deepseek-v4.1-flash` (`OPENROUTER_KEY` secret). It checks nothing out from the PR, skips lockfile/minified/binary-only diffs, and skips cleanly if `OPENROUTER_KEY` is not yet configured.
- **Holds and verdicts:** use GitHub Draft PRs or a `HOLD:` line in the PR body/comment to hold a PR. Independent review verdicts use `GATE: PASS|FAIL|HOLD <full-sha>` comments.

## Merge behavior

The protected branch rejects deletion and force pushes, requires pull requests with unresolved review thread resolution enabled, and allows squash merges only. The required checks are `macos-test-build`, `windows-test-build`, `dependency-review`, `dependency-audit`, `codeql-analyze (javascript-typescript)`, and `codeql-analyze (python)`.
