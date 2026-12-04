# `pr-assignment`

The reusable [`pr-assignment.yml`](../../.github/workflows/pr-assignment.yml) workflow assigns a pull request author as an assignee and requests reviewers based on the author's username. It can skip draft pull requests and pull requests with a configured label.

**On this page:** [Call the workflow](#calling-the-workflow) | [Configure it](#configuration) | [Selection behavior](#selection-and-skip-behavior)

## Calling the workflow

Call it from a workflow in the consuming repository. Trigger the caller on `pull_request` (not `pull_request_target`) and invoke the reusable workflow from a job. This workflow only reads pull request metadata and calls the GitHub API; it does not check out or run pull request code, so it does not need the elevated base-repository context provided by `pull_request_target`.

Grant the caller's `GITHUB_TOKEN` the permissions required to assign the author and request reviewers:

```yaml
name: PR Assignment

on:
  pull_request:
    types: [opened, reopened, ready_for_review]

permissions:
  pull-requests: write
  issues: write

jobs:
  assign-pr:
    name: Assign Pull Request
    uses: between-lines-studio/.github/.github/workflows/pr-assignment.yml@main
```

Add `ready_for_review` to the event types if draft pull requests should be processed when they become ready. Drafts are skipped by default.

By default, GitHub provides a read-only `GITHUB_TOKEN` for workflows triggered by pull requests from forks, so the assignment and reviewer-request operations cannot write for those pull requests. The write behavior therefore applies to pull requests from branches in the same repository unless the repository or organization explicitly allows write tokens for fork workflows.

## Configuration

The workflow accepts these `workflow_call` inputs:

| Input | Type | Default | Description |
| --- | --- | --- | --- |
| `reviewer_map` | string | `""` | JSON object mapping PR author usernames to arrays of reviewer usernames. Overrides the `REVIEWER_MAP` repository variable. |
| `unavailable` | string | `""` | Comma-separated usernames to skip. Overrides `REVIEWER_UNAVAILABLE`. |
| `fallback_reviewers` | string | `""` | Comma-separated reviewers used when no mapped reviewer is eligible. Overrides `REVIEWER_FALLBACK`. |
| `reviewer_count` | number | `0` | Maximum reviewers to request. `0` requests all eligible reviewers. |
| `skip_label` | string | `no-auto-assign` | Label that causes the workflow to skip the pull request. Matching is case-insensitive. |
| `assign_author` | boolean | `true` | Whether to assign the PR author, except for bot authors. |
| `skip_drafts` | boolean | `true` | Whether to skip draft pull requests. |

For shared settings, add repository variables under **Settings → Secrets and variables → Actions → Variables**:

| Variable | Example value | Purpose |
| --- | --- | --- |
| `REVIEWER_MAP` | `{"alice":["bob","carol"],"bob":["alice"]}` | Maps PR authors to reviewer lists. |
| `REVIEWER_UNAVAILABLE` | `bob,carol` | Users to skip when selecting reviewers. |
| `REVIEWER_FALLBACK` | `alice,bob` | Reviewers to try if no mapped reviewers are eligible. |

Non-empty inputs override their matching variables. If neither is set, the built-in reviewer map is used; unavailable and fallback lists are empty.

## Selection and skip behavior

The workflow skips drafts when `skip_drafts` is enabled and skips pull requests with the configured label. Otherwise it:

1. Assigns the author if enabled, unless the author is a bot or is already assigned.
2. Selects reviewers mapped to the author, excluding the author, unavailable users, and reviewers already requested.
3. Uses the fallback list if no mapped reviewers remain eligible.
4. Requests up to `reviewer_count` eligible reviewers, or all of them when the count is `0`.

**Errors:** Invalid reviewer-map JSON or a failed reviewer request fails the workflow. If author assignment fails, the workflow logs a warning and continues to reviewer selection.
