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
  gets a `needs-human` label when it has a destructive migration, or touches
  `.github/workflows/` or the project's `automation.sensitive_paths`. With the
  Jira secrets set, its ticket moves too. If the title and branch name more
  than one ticket, none of them moves.
- With `post: false`, it's a preview: the review, labels and ticket move are
  all held back.
- The bot doesn't approve unless the stub sets `allow_approve: true`. A clean
  review posts as a comment.
- It waits up to 30 minutes for the PR's other checks, then reviews anyway.
- A PR with merge conflicts isn't reviewed until they're resolved: GitHub
  doesn't run `pull_request` workflows on one.
- Either way, the review is uploaded as the run's `review-pr-<number>` artifact.
- The review runs without the web tools (`WebFetch`, `WebSearch`), because the
  Jira login is in its environment.

| Input | Required | Meaning |
|---|---|---|
| `pr_number` | yes | The PR to review |
| `companion` | no | The project's companion repo name, e.g. `abs-portal-claude` |
| `jira_board_keys` | no | Board key prefixes to find the PR's ticket by, space separated, e.g. `RLY` |
| `post` | no | `false` to only preview. Default `true` |
| `allow_approve` | no | `true` to let the bot approve a clean PR. Default `false` |
| `claude_settings_ref` | no | The `claude-settings` ref to load `ssi` from. Default `master` |

| Secret | Required | Meaning |
|---|---|---|
| `CLAUDE_CODE_OAUTH_TOKEN` | yes | Claude Code's token. Usage bills to the account that created it |
| `SSI_APP_CLIENT_ID` | yes | The ssi GitHub App's client ID |
| `SSI_APP_PRIVATE_KEY` | yes | The ssi GitHub App's private key |
| `JIRA_EMAIL`, `JIRA_API_TOKEN` | no | The Jira account the ticket moves as. Without them the review still posts, without checking the PR against its ticket, and the ticket stays put |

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
- the ssi GitHub App installed on the project repo, with at least: contents,
  checks, commit statuses and actions read; pull requests and issues write. The
  workflow asks for exactly these, so a missing one fails the run, and anything
  more the App has isn't passed to the review;
- the App installed on `claude-settings` and on the project's companion repo;
- its client organization's Actions policy, if it limits outside workflows, to
  allow `swordsweeper/ssi-workflows/.github/workflows/*`.

## Releasing

Every opted-in repo runs whatever its tag points at, with its own secrets, so
moving a tag is the release. Changes reach `master` through a reviewed PR
(CODEOWNERS). Then someone allowed by the tag ruleset moves `v1` to the new
commit. To try a change first, point one stub at the commit (`@<sha>`).

The tag covers the workflow and the actions it uses, which are pinned to
commits. It doesn't cover the skills: those load from `claude-settings`'s
`master` by default, so a merge there reaches every opted-in repo on its next
run. A stub can hold them still with `claude_settings_ref`.
