# AGENTS.md

This file provides guidance to AI coding assistants when working with code in this repository.

## Project

Knot Calendar is a self-hosted calendar where every occurrence of a recurring event keeps its own checklist and record. Named after 结绳记事 (jié shéng jì shì), the ancient practice of tying knots to record events.

The project is in its initial setup phase — no application code exists yet. Update this file as the stack and architecture are established.

## Conventional commits

Commit messages follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

    <type>(<scope>): <description>

Types: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `ci`.

- Keep the description short and in the imperative mood ("add", not "added").
- Scope is optional; use it when the change is clearly scoped to one area (e.g. `feat(calendar): add recurring event support`).
- Breaking changes get a `!` after the type (`feat!:`) and a `BREAKING CHANGE:` footer.

## Branching strategy

This project uses GitHub Flow: `master` is always deployable, feature branches merge into it via pull requests, and releases are tags on `master`. There are no long-lived release branches.

Branch names follow the format `<type>/<issue-number>-<short-description>`, where type matches the conventional commit types. Example: `feat/12-recurring-event-checklist`. The bootstrap branch `chore/0-project-repo-setup` is an exception (no issue number).


## Issues

Anyone can open an issue. Use `.github/ISSUE_TEMPLATE/general.md`. Blank issues are disabled. Labels (`bug`, `enhancement`, `chore`, `refactor`, `test`, `documentation`) are applied manually. Labels are defined in `.github/labels.yml` and synced to GitHub via the `sync-labels` workflow on push to `master`.

For security vulnerabilities, do not open a public issue — use the private advisory form linked in the issue template chooser (GitHub Security tab).

## Pull requests

Restricted to collaborators. Use `.github/PULL_REQUEST_TEMPLATE.md`. Sections: summary, related issue (`Closes #`), testing checklist, additional notes, references.

## Branch rulesets

### `master`

- Pull request required before merging (0 approvals required; stale reviews dismissed on new push; all review threads must be resolved)
- Force pushes blocked
- Branch deletion blocked
- Only squash merge is allowed; merge commits and rebase merge are disabled
- Squash commit title uses the PR title; squash commit body uses the PR body — write PR titles as conventional commits
- Status checks will be added once CI is set up
- Branch is automatically deleted on GitHub after the PR is merged; delete the local branch too after merging (`git branch -d <branch>`)

## Commits and AI attribution

Knot Calendar follows the `Assisted-by` convention from Fedora's [AI-Assisted Contributions Policy](https://docs.fedoraproject.org/en-US/council/policy/ai-contribution-policy/).

- When an AI tool meaningfully contributed to a commit or pull request (code, tests, docs, design), add a trailer at the end of the commit message or PR description:

      Assisted-by: AGENT_NAME:MODEL_VERSION

  Example: `Assisted-by: Claude:claude-opus-5-5`
- Do not add `Co-Authored-By` for AI tools. The human committer is the author.
- Do not add `Signed-off-by` on behalf of a human. Only the human submitter can sign off.
- Do not add the trailer for trivial help (autocomplete, typo fixes, answering a question).
- The human committer reviews, understands and is responsible for every line in the commit.
