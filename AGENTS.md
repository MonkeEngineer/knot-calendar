# AGENTS.md

This file provides guidance to AI coding assistants when working with code in this repository.

## Project

Knot Calendar is a self-hosted calendar where every occurrence of a recurring event keeps its own checklist and record. Named after 结绳记事 (jié shéng jì shì), the ancient practice of tying knots to record events.

The project is in its initial setup phase — no application code exists yet. Update this file as the stack and architecture are established.

## Branching strategy

This project uses GitHub Flow: `master` is always deployable, feature branches merge into it via pull requests, and releases are tags on `master`. There are no long-lived release branches.

## Commits and AI attribution

Knot Calendar follows the `Assisted-by` convention from Fedora's [AI-Assisted Contributions Policy](https://docs.fedoraproject.org/en-US/council/policy/ai-contribution-policy/).

- When an AI tool meaningfully contributed to a commit (code, tests, docs, design), add a trailer at the end of the commit message:

      Assisted-by: AGENT_NAME:MODEL_VERSION

  Example: `Assisted-by: Claude:claude-opus-5-5`
- Do not add `Co-Authored-By` for AI tools. The human committer is the author.
- Do not add `Signed-off-by` on behalf of a human. Only the human submitter can sign off.
- Do not add the trailer for trivial help (autocomplete, typo fixes, answering a question).
- The human committer reviews, understands and is responsible for every line in the commit.
