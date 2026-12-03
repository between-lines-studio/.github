# `branch-name-validation`

The reusable [`branch-name-validation.yml`](../../.github/workflows/branch-name-validation.yml) workflow checks the current branch name against a caller-provided Bash extended regular expression. It reports an error and fails the check when the name does not match.

## Calling the workflow

Create a caller workflow in the consuming repository. Trigger it on `pull_request` to validate the source branch and provide a check before merge. A caller may also use `push` for feedback after a branch is pushed, but that event cannot prevent the push; use a local pre-push hook when validation must happen before pushing.

```yaml
name: PR Branch Name Validation

on:
  pull_request:
    types: [opened, synchronize, reopened, ready_for_review]

permissions: {}

jobs:
  validate-branch-name:
    name: Validate Branch Name
    uses: between-lines-studio/.github/.github/workflows/branch-name-validation.yml@main
    with:
      branch_name_pattern: '^(main|develop|release/[0-9]+\.[0-9]+\.[0-9]+|(feature|bugfix|hotfix|refactor|perf|docs|test|chore|ci|art|level|ui|audio)/[A-Z][A-Z0-9]*-[0-9]+(-[A-Z][A-Z0-9]*-[0-9]+)*-[a-z0-9]+(-[a-z0-9]+){2,4}/[a-z0-9]+(-[a-z0-9]+)*)$'
      expected_format: '<type>/<JIRA-KEY>[-<JIRA-KEY>...]-<3-to-5-word-description>/<author>, or main, develop, release/<major>.<minor>.<patch>'
```

For `pull_request` events, the workflow checks the source branch (`github.head_ref`). If the caller also includes a `push` event, it checks the pushed branch (`github.ref_name`), but a failed check is reported only after the push has completed. The caller controls the event triggers and supplies both required inputs.

## Inputs

| Input | Type | Required | Description |
| --- | --- | --- | --- |
| `branch_name_pattern` | string | Yes | Bash extended regular expression matching valid branch names. Anchor the expression with `^` and `$` so it matches the complete branch name. |
| `expected_format` | string | Yes | Human-readable format printed when the branch name is invalid. |

The reusable workflow does not check out repository content or use a token, so it requires no `GITHUB_TOKEN` permissions. Configure its status check as required in the consuming repository's ruleset if invalid names should block pull request merges. GitHub Actions reports a failed check but does not prevent a developer from pushing a branch.
