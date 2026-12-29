# claude-workflows

Reusable GitHub Actions workflows that use Claude.

## Resolve merge conflicts

[`resolve-conflicts.yml`](.github/workflows/resolve-conflicts.yml) finds the open pull requests that conflict with the default branch, lets Claude merge that branch into each of them, pushes the merge commit and comments with what was done. A person still reviews and merges. Drafts and forks are skipped. When a decision is needed, nothing is pushed and the comment says why.

### Connect a repository

1. Install the [Claude GitHub App](https://github.com/apps/claude) and add the `CLAUDE_CODE_OAUTH_TOKEN` repository secret.
2. Add `.github/workflows/resolve-conflicts.yml`, with the default branch of the repository:

```yaml
name: Resolve merge conflicts

on:
  push:
    branches: [main]
  workflow_dispatch:
    inputs:
      pr:
        description: Pull request number (empty = every conflicting pull request)
        required: false

jobs:
  conflicts:
    permissions:
      contents: read
      actions: write
      pull-requests: write
      id-token: write
    uses: dmitriy-kostianetskiy/claude-workflows/.github/workflows/resolve-conflicts.yml@main
    with:
      pr: ${{ inputs.pr }}
    secrets:
      CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
```

3. Optionally add `.claude/merge-conflict-rules.md`: what Claude must leave to a person in this project.
4. If the repository has automatic Claude review, give the review action `allowed_bots: claude`, so that it also runs on the merge commits.

The calling file must be named `resolve-conflicts.yml`, or pass its name in the `caller` input.

### Limits

- A resolved merge can be logically wrong while every check passes. Read the merge commit before merging.
- Claude does not run tests during the resolution; the repository's CI runs on the pushed commit.
- Of the lockfiles, only `package-lock.json` is handled.
- A merge that GitHub treats as changing `.github/workflows/` cannot be pushed, because the Claude app has no `workflows` permission. The comment says so; merge the default branch into the pull request by hand.
