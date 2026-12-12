# Contributing to Flui Cloud

Thank you for considering a contribution to a project under the
[`flui-cloud`](https://github.com/flui-cloud) organization. This document
covers the conventions shared by every repository in the org. Individual
repositories may publish their own `CONTRIBUTING.md` with extra rules
(for example, [`flui-spec`](https://github.com/flui-cloud/flui-spec)
documents the manifest RFC process); when present, those rules take
precedence over the generic ones below.

## Quick start

```bash
git clone https://github.com/flui-cloud/<repo>.git
cd <repo>
# follow the install / build / test instructions in the repo README
```

If anything in the repo README is unclear or out of date, please open
an issue — fixing onboarding friction is a high-value contribution.

## Branching and pull requests

- Cut feature branches from `main`. Keep them focused on a single change.
- Open the pull request against `main`.
- One PR, one logical change. Multiple unrelated fixes belong in
  separate PRs — easier to review, easier to revert.
- Rebase on top of `main` before requesting review if the branch has
  drifted significantly.

## Commit messages

Write the **why** in the body, not the **what** (the diff already shows
the what). Optional [Conventional Commits](https://www.conventionalcommits.org/)
prefixes (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`) are
encouraged for repos that publish releases from commit history but are
not strictly required.

## Pull request checklist

Before requesting review:

- [ ] Tests pass locally.
- [ ] Lint / type-check pass locally.
- [ ] New behaviour has tests; bug fixes have a regression test.
- [ ] Public APIs that change have a `CHANGELOG.md` entry, when the repo
      maintains one.
- [ ] Documentation reflects the change (README, docs/, code comments
      that explain non-obvious *why*).

## Quality bar

Some repositories in this organization run static analysis (typically
**SonarCloud**) on pull requests. When enabled, the project's quality
gate must pass before a PR can be merged. Specific thresholds — coverage,
duplication, allowed code smells — are configured per repository and
visible from the SonarCloud badge in the repo's README. Repositories
without a badge do not run SonarCloud; only the test suite and lint must
pass.

## Code of conduct

By participating you agree to follow our
[Code of Conduct](CODE_OF_CONDUCT.md), based on
[Contributor Covenant 2.1](https://www.contributor-covenant.org/version/2/1/code_of_conduct/).

## Security

Please do **not** report security vulnerabilities through public GitHub
issues. Follow the process in [`SECURITY.md`](SECURITY.md).

## Licensing of contributions

Each repository declares its own license at the root (`LICENSE` file).
By submitting a pull request you agree that your contribution is
licensed under the same license as the repository it targets.

[`flui-core`](https://github.com/flui-cloud/flui-core) and
[`flui-dashboard`](https://github.com/flui-cloud/flui-dashboard) also ask
you to sign the [Flui Individual Contributor License Agreement](CLA.md)
once. CLA assistant asks for it on your first pull request; the pull request
can be merged after you sign. You keep the copyright in your contribution;
the agreement lets the maintainer offer Flui under other terms as well, and
commits every version with your contribution to stay available under an
open-source license. The other repositories do not ask for a CLA or a DCO
sign-off.

## Getting help

- Open a GitHub Discussion in the relevant repository for design
  questions or open-ended help.
- Open a GitHub Issue for bugs or concrete feature requests.
- Avoid email-based questions when a public thread would benefit
  others — community knowledge compounds.
