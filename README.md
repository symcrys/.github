# symcrys project standard

How the repositories of the `symcrys` organisation are set up and run, and the default files they
share. This repository is public.

## What GitHub takes over, and what it does not

A repository without its own file uses the one of this repository for: issue forms, the pull request
template and `SECURITY.md`. For issue forms this is all or nothing: a single form or `config.yml` in a
repository's own `.github/ISSUE_TEMPLATE` switches off all default forms. Everything else is per repository: `AGENTS.md`, `CLAUDE.md`,
`PRODUCT.md`, `DESIGN.md`, `REVIEW.md`, `docs/verification.md`, `LICENSE`, workflows and settings.
Start them from [`repo-template/`](repo-template).

| Path | What |
|---|---|
| `.github/` | default issue forms and pull request template |
| `profile/README.md` | the text on the front page of the organisation on GitHub |
| `SECURITY.md` | default security policy |
| `DESIGN.md`, `design/` | the design language of the family and the app icons |
| `repo-template/` | files to start a repository with; fill in the `<…>` |
| `rulesets/` | rulesets for `main`, to import into a repository |

## Setting up a repository

1. Public; a project repository has a `LICENSE` (MIT).
2. Copy `repo-template/` and fill in the `<…>`.
3. Add the workflows (CI; CodeQL for code), so that the required checks can run.
4. Settings → Rules → Rulesets → New ruleset → Import a ruleset: `rulesets/app.json` for a repository
   with CI, `rulesets/docs.json` without. Then set the required checks to **every** job of the CI and
   of CodeQL; `app.json` assumes one CI job `test` and CodeQL for Actions and JavaScript/TypeScript.
5. Settings → Advanced Security: private vulnerability reporting, secret scanning with push
   protection, Dependabot alerts.
6. Labels `bug`, `enhancement`, `idea`, `epic`, `content`. A form sets a label only if the repository
   has it.

## Enforced and agreed

| Enforced by GitHub (ruleset on `main`) | Agreed, not enforced |
|---|---|
| Changes only through pull requests | Merging, releases, tags and publishing only on the maintainer's OK |
| Required checks green (`app.json`) | Independent review before every merge |
| No force push, no deletion of `main` | Language, dependency consent, one item per pull request |

No approval is required by the ruleset: pull requests of agent sessions run under the maintainer's
account, and an author cannot approve their own pull request.

## Where information lives

One place each; elsewhere only a link.

| What | Where |
|---|---|
| Open work, ideas, bugs, questions | issues |
| Larger work | an `epic` issue with phases and acceptance criteria |
| Reasons for decisions | the issue or pull request |
| Lasting rules | `AGENTS.md`; detailed rules in `GUIDE.md` when `AGENTS.md` gets too long |
| What the product is for, for whom | `PRODUCT.md` |
| Look and interaction | `DESIGN.md` (family) and the repository's `DESIGN.md` |
| What a review looks for | `REVIEW.md` |
| How a change is verified | `docs/verification.md` |
| Security policy and assumptions | `SECURITY.md` |
| What the project is, how to build it | `README.md` |
| Changes per version | `CHANGELOG.md` |

No TODO, STATUS or BACKLOG files. Documents state what holds, not how it came about.
