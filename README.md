# .github

Community health files for [Human Who Codes](https://humanwhocodes.com)

## Renovate automerge

Extend `github>humanwhocodes/.github:renovate-automerge` in a repository's
Renovate configuration to automerge npm dev dependency updates, npm runtime
minor and patch updates, and GitHub Actions updates. Other updates, including
runtime majors and lockfile maintenance, are not automerged by this preset.
Existing update exclusions and release-age settings still apply.

Renovate merges PRs after their status checks pass; repositories without checks
or with unmet branch protection and review requirements remain blocked. For a
grouped PR, every update must be eligible. Do not override automerge through
later package rules or group settings unless the resulting policy is intended.
