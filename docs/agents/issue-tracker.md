# Issue tracker: birka

Issues for this repo live in the local `birka` tracker, Project `weft`
(bound to this directory). GitHub Issues are not used.

## Conventions

Before any tracker operation, run `birka adapter` and follow its
instructions: commands, `--json` usage, publishing, fetching tickets,
wayfinding, triage and error handling. It is the source of truth and
matches the installed birka version.

Quick reference:
- Current Project: `birka project current --json`
- Read: `birka view <n> --json`
- List: `birka list --json` (`--label`, `--state`, `--no-label`)
- Create: `birka create --title '...' --body-file - --json`
- Edit labels: `birka edit <n> --add-label X --remove-label Y --json`

**PRs as a request surface: no.**

## When a skill says "publish to the issue tracker"

Create a birka Issue (see `birka adapter`).

## When a skill says "fetch the relevant ticket"

`birka view <n> --json`.
