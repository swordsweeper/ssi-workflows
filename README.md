# ssi-workflows

Reusable GitHub workflows that run Swordsweeper's `ssi` skills in CI. A project
opts in by adding a short stub workflow that calls one of these, pinned to a
release tag. This repo holds YAML only: no secrets and no company knowledge.
The skills come from the private `swordsweeper/claude-settings` repo and each
project's `swordsweeper/<project>-claude` companion, checked out at run time
with the ssi GitHub App's token.

It's public because project repos live in client organizations, and GitHub
only lets another organization call a reusable workflow from a public repo.

## Workflows

### `review-pr.yml`

Runs `/ssi:review-pr --unattended` on a PR once its other checks finish.

- With `post: true` (the default), the review is posted as the App. The PR
  gets a `needs-human` label when it has a destructive migration or touches
  the project's `automation.sensitive_paths`. With the Jira secrets set, its
  ticket moves too.
- With `post: false`, nothing leaves the runner.
- Either way, the review is uploaded as the run's `review-pr-<number>` artifact.

| Input | Required | Meaning |
|---|---|---|
| `pr_number` | yes | The PR to review |
| `companion` | no | The project's companion repo name, e.g. `abs-portal-claude` |
| `jira_board_keys` | no | Board key prefixes to find the PR's ticket by, space separated, e.g. `RLY` |
| `post` | no | `false` to only preview. Default `true` |
| `claude_settings_ref` | no | The `claude-settings` ref to load `ssi` from. Default `master` |

| Secret | Required | Meaning |
|---|---|---|
| `CLAUDE_CODE_OAUTH_TOKEN` | yes | Claude Code's token. Usage bills to the account that created it |
| `SSI_APP_CLIENT_ID` | yes | The ssi GitHub App's client ID |
| `SSI_APP_PRIVATE_KEY` | yes | The ssi GitHub App's private key |
| `JIRA_EMAIL`, `JIRA_API_TOKEN` | no | The Jira account the ticket moves as. Without them the review still posts and the ticket stays put |

A project's stub, at `.github/workflows/ssi_review.yml`:

```yaml
name: SSI Review

on:
  pull_request:
    branches: [dev]
    types: [opened, ready_for_review, synchronize]

concurrency:
  group: ssi-review-${{ github.event.pull_request.number }}
  cancel-in-progress: true

permissions:
  contents: read

jobs:

  review:
    if: >-
      !github.event.pull_request.draft &&
      github.event.pull_request.head.repo.full_name == github.repository
    uses: swordsweeper/ssi-workflows/.github/workflows/review-pr.yml@v1
    with:
      pr_number: ${{ github.event.pull_request.number }}
      companion: <project>-claude
      jira_board_keys: <KEY>
    # Listed one by one: `secrets: inherit` doesn't reach another organization.
    secrets:
      CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
      SSI_APP_CLIENT_ID: ${{ secrets.SSI_APP_CLIENT_ID }}
      SSI_APP_PRIVATE_KEY: ${{ secrets.SSI_APP_PRIVATE_KEY }}
      JIRA_EMAIL: ${{ secrets.JIRA_EMAIL }}
      JIRA_API_TOKEN: ${{ secrets.JIRA_API_TOKEN }}
```

The project also needs:
- the ssi GitHub App installed on the project repo;
- the App installed on `claude-settings` and on the project's companion repo;
- its client organization's Actions policy, if it limits outside workflows, to
  allow `swordsweeper/ssi-workflows/.github/workflows/*`.

## Releasing

Every opted-in repo runs whatever its tag points at, with its own secrets, so
moving a tag is the release. Changes reach `master` through a reviewed PR
(CODEOWNERS). Then someone allowed by the tag ruleset moves `v1` to the new
commit. To try a change first, point one stub at the commit (`@<sha>`).
