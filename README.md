# symcrys project standard

How the repositories of the `symcrys` organisation are set up and run, and the default files they
share. This repository is public.

## What GitHub takes over, and what it does not

A repository without its own file uses the one of this repository for: issue forms, the pull request
template and `SECURITY.md`. Everything else is per repository: `AGENTS.md`, `CLAUDE.md`,
`PRODUCT.md`, `DESIGN.md`, `REVIEW.md`, `docs/verification.md`, `LICENSE`, workflows and settings.
Start them from [`repo-template/`](repo-template).

| Path | What |
|---|---|
| `.github/` | default issue forms and pull request template |
| `SECURITY.md` | default security policy |
| `DESIGN.md`, `design/` | the design language of the family and the app icons |
| `repo-template/` | files to start a repository with; fill in the `<…>` |
| `rulesets/` | rulesets for `main`, to import into a repository |

## Setting up a repository

1. Public, with a `LICENSE` (MIT).
2. Copy `repo-template/` and fill in the `<…>`.
3. Settings → Rules → Rulesets → New ruleset → Import a ruleset: `rulesets/app.json` for a repository
   with CI and CodeQL, `rulesets/docs.json` otherwise. The names of the required checks in `app.json`
   are the job names of the workflows; adjust them if they differ.
4. Settings → Advanced Security: private vulnerability reporting, secret scanning with push
   protection, Dependabot alerts.
5. Labels `bug`, `enhancement`, `idea`, `epic`, `content`. A form sets a label only if the repository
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
