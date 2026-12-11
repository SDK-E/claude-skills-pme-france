# Contributing

Thanks for helping. Issues and pull requests are welcome.

## What makes a good skill here

- It solves a task French small businesses actually have, and it is written in French.
- Every rule, threshold, date or amount it states comes from an **official source** (Légifrance, service-public.gouv.fr, impots.gouv.fr, CNIL, EUR-Lex…), named in the skill.
- It reads public data or helps write documents. It never sends, files or signs anything for the user.
- It tells the user when a tool is missing or a source says nothing, instead of guessing.

Skills that state legal or tax rules are reviewed by a maintainer against the sources before release, and are re-checked when the law changes.

## Setup

Node.js 24 or later (latest LTS recommended), [uv](https://docs.astral.sh/uv/) and [Claude Code](https://code.claude.com).

```bash
npm ci
npm run check   # format, SKILL.md validation (Agent Skills reference library), plugin validation
```

## Adding a skill

1. Create `plugins/pme-france/skills/<name>/SKILL.md`. The folder name and the `name` field must match (lowercase letters, digits and single hyphens).
2. Write a `description` that says what the skill does and when to use it, with the words users will type. Keep the body under 500 lines and move long reference material to `references/`.
3. Add the skill to the table in `README.md` and a line under **Unreleased** in `CHANGELOG.md`.
4. Try it on a real request in Claude or Claude Code, and say how in the pull request.

## Pull requests

- Keep each pull request to one change.
- Use clear commit messages in the imperative mood, for example "Add a département filter to veille-marches-publics".

## Releases

Maintainers bump the version in `package.json` and `plugins/pme-france/.claude-plugin/plugin.json`, move the **Unreleased** notes in `CHANGELOG.md` under the new version, then publish a GitHub release with a new `vX.Y.Z` tag. Publishing the release runs the release workflow, which validates everything and attaches one `.zip` per skill, ready to upload in Claude.

By contributing, you agree that your contributions are licensed under the MIT licence.
