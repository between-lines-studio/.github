# Assigning pull request authors and reviewers

The reusable [`assign-reviewer-author.yml`](../../.github/.github/workflows/assign-reviewer-author.yml) workflow assigns a pull request author as an assignee and requests reviewers based on the author's username. It can skip draft pull requests and pull requests with a configured label.

**On this page:** [Call the workflow](#calling-the-workflow) | [Configure it](#configuration) | [Selection behavior](#selection-and-skip-behavior)

## Calling the workflow

> **Before calling it:** GitHub only recognizes reusable workflows directly in `.github/workflows/`. This file is currently nested under `.github/.github/workflows/`, so move it to the supported location first.

Then call it from a workflow in the consuming repository. The caller must trigger on a pull request event and grant the required permissions:

```yaml
name: Assign pull request reviewers

on:
  pull_request:
    types: [opened, reopened, ready_for_review]

permissions:
  pull-requests: write
  issues: write

jobs:
  assign:
    uses: between-lines-studio/.github/.github/workflows/assign-reviewer-author.yml@main
    with:
      reviewer_count: 2
```

Add `ready_for_review` to the event types if draft pull requests should be processed when they become ready. Drafts are skipped by default.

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
