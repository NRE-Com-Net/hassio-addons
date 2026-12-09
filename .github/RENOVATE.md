# Renovate: rules for dependency PRs

Applies to this repository. Read it before merging a Renovate PR; it applies
to people and AI agents alike. The configuration is
[`renovate.json`](renovate.json).

This file lives in `.github/` and not in `docs/`, because `docs/` is the
source of the public documentation site.

> [!NOTE]
> A merge to `main` that touches `requirements.txt`, `mkdocs.yml` or `docs/`
> rebuilds and publishes the documentation site
> ([`docs.yaml`](workflows/docs.yaml)). The app entries in this repository
> are not updated by Renovate: the repository updater writes them when an app
> repository publishes a stable release.

## Tiers

| Tier | Updates | Who merges | Condition |
| --- | --- | --- | --- |
| A | Python packages in `requirements.txt`, minor/patch (`zensical`) | Renovate | CI green, including the documentation build |
| B | GitHub Actions and reusable workflows, Python majors without manual steps | Claude or the owner | CI green, checklist below |
| C | breaking changes that need manual work, changes to the site configuration format, security-relevant default changes, anything unclear | the owner | Claude prepares the PR and asks |

The repository has no tests: CI only lints and builds the documentation site.
Majors are therefore merged only after the owner's go.

## Checklist for tier B

1. CI is green (`workflows` lint and `Documentation build`). The ruleset is
   disabled, so nothing blocks a red merge; check by hand.
2. The diff only touches the version that Renovate bumped. Anything else is a
   warning sign.
3. Read the release notes between the old and the new version: breaking
   changes, changed inputs of an action, security notes.
4. Squash-merge with the Renovate title.
5. In doubt: do not merge, ask the owner.

## Red CI

Find the cause and fix it on the Renovate branch. Never skip or disable a
check. Merge `main` into the branch on conflicts; never rewrite history.

## Known limits

- The `Protected` ruleset is disabled: no pull request or status check is
  required on `main`.
- Auto-merge is disabled in the repository settings; Renovate merges tier A
  itself once CI is green.
- `zensical` is still a 0.x release. Renovate treats 0.x minor bumps as
  minor updates and merges them on a green documentation build.
