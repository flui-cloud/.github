# Flui Cloud — Quality Policy (internal)

> **This file is for internal reference. Do not commit it to the public
> `flui-cloud/.github` repo.** Move it to a private repo, a Notion page,
> or wherever org-internal documentation lives. The public-facing version
> of this information lives in each repo's `CONTRIBUTING.md`.

## Why this exists

Every time a new repository is created under `flui-cloud`, the same
questions come back: SonarCloud yes or no? Which quality gate? Which
status checks block merge on `main`? This document is the cheat-sheet
that resolves them in one place.

## Three repository profiles

| Profile | When to use | Sonar | Quality gate | Coverage requirement |
|---|---|---|---|---|
| **Library** | Anything published to npm or referenced as a public artifact (current: `flui-spec`) | **Yes** | Custom: *Flui Strict* | New code ≥ 90% |
| **Application** | Server / dashboard / orchestrator code (current: `flui.api`, `flui.dashboard` once public) | **Yes** | *Sonar Way* (default) | New code ≥ 80%, **no overall threshold** |
| **Template / boilerplate** | Repos meant to be cloned by users (current: 10 `flui-template-*` repos) | **No** | n/a | n/a |

The Application profile intentionally has no overall coverage threshold.
It avoids the legacy-debt trap on existing code while still surfacing
regressions and new code without tests.

## Per-repository assignment

Update this table whenever a new repo joins the org or changes profile.

| Repository | Visibility | Profile | Notes |
|---|---|---|---|
| `flui-cloud/flui-spec` | public | Library | First and reference application of the policy. |
| `flui-cloud/flui-core` | public | Application | AGPL-3.0, custom Flui Strict-style gate would be too painful given existing surface. |
| `flui-cloud/flui-dashboard` | public | Application | Same as `flui-core`. |
| `flui-cloud/flui-template-*` (×13) | public | Template | Examples for users; no Sonar noise. Test suite + lint in CI is enough. |
| `flui-cloud/.github` | public | Template | Documentation only, no code. |

## SonarCloud setup checklist (per repo)

When promoting a repo to Library or Application:

1. On <https://sonarcloud.io>, import the repo into the `flui-cloud`
   organization. Project key follows the convention
   `flui-cloud_<repo-name>`.
2. Disable **Automatic Analysis** in *Administration → Analysis Method*
   (we ship coverage from CI, automatic analysis cannot read it).
3. Generate a project token. Store it as a **GitHub Actions secret**
   named `SONAR_TOKEN` at the repository level (or organization level
   if shared across repos).
4. Add the SonarCloud workflow (copy from `flui-spec/.github/workflows/sonarcloud.yml`).
5. In SonarCloud, attach the appropriate quality gate:
   - Library → *Flui Strict* (custom, defined once on the org).
   - Application → *Sonar way* (default, no action needed).
6. On GitHub, edit the branch protection rule for `main`:
   - *Require status checks to pass before merging* → ON.
   - Add `SonarCloud Code Analysis` to the required checks.
   - Add the repo's `CI` workflow as a required check.
   - *Require a pull request before merging* → ON, 1 approval.

## Quality gate definitions

### Sonar Way (default, used by Application profile)

Gate runs on **new code only** (no overall thresholds). Default rules:

- Coverage on new code ≥ 80%.
- Duplications on new code ≤ 3%.
- Maintainability rating on new code = A.
- Reliability rating on new code = A.
- Security rating on new code = A.
- Security hotspots reviewed = 100%.

### Flui Strict (custom, used by Library profile)

Same as Sonar Way plus:

- Coverage on new code ≥ **90%** (raised from 80%).

Defined once on the SonarCloud org under
*Quality Gates → Flui Strict*. Apply it to a project from
*Project → Administration → Quality Gate*.

## Things we explicitly did **not** standardise

- **Conventional Commits** — encouraged, not required.
- **CLA / DCO** — only `flui-core` and `flui-dashboard` ask for the
  [CLA](CLA.md), through CLA assistant. Everywhere else the license terms
  of each repo govern contributions to that repo.
- **Coverage threshold for the Application profile's overall code** —
  intentionally absent. Pre-existing untested code does not block
  development; only new code is held to a bar.

## Review cadence

Re-read this file every time a new repo is created, and at least once
per quarter to catch drift between the table above and reality.
