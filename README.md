# Between Lines Studio: GitHub Configuration

Shared GitHub configuration and workflow documentation for Between Lines Studio repositories.

**Quick links:** [Workflows](#shared-workflows) | [Repository structure](#repository-structure) | [Contributing](#contributing)

## Shared Workflows

| Workflow | Description | Documentation |
| --- | --- | --- |
| Assign PR Reviewer | Assigns pull request authors and requests reviewers based on the author. | [View documentation](docs/workflows/assign-reviewer-author.md) |

> **Note:** GitHub only recognizes reusable workflows directly in `.github/workflows/`. The current workflow is nested under `.github/.github/workflows/` and must be moved before other repositories can call it.

## Repository Structure

| Location | Purpose |
| --- | --- |
| `.github/.github/workflows/` | Current workflow implementation. |
| `docs/workflows/` | Workflow documentation. |
| `profile/` | Public organization profile. |
| `assets/` | Images used by the profile. |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidelines.
