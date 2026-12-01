# Repository settings

Some of this project's hygiene lives in files that can be reviewed
(`.gitleaks.toml`, `.pre-commit-config.yaml`, `.github/`); the rest lives in
settings on the hosting side, where nothing in the repository can assert it.
This page is the second half, written down so it is applied deliberately and
can be audited later. See ADR-015 for why.

Everything below is free for a public repository.

## Code security

- [x] **Secret scanning** on (checked 25 Oct 2026). It watches what has
      already been pushed, which is the case the local hooks cannot cover.
- [x] **Push protection** on (checked 25 Oct 2026). It rejects a push
      containing a recognised secret before it lands, so a bypassed hook is
      still stopped.
- [x] **Private vulnerability reporting** on (checked 25 Oct 2026).
      `SECURITY.md` and the issue chooser both send people there; with it off,
      those links go nowhere.
- [x] **Dependabot alerts** on, and **Dependabot security updates** on
      (checked 25 Oct 2026). `.github/dependabot.yml` handles version updates.

## Actions

- [x] Workflow permissions: **read repository contents** (checked 25 Oct 2026).
      A job that needs more asks for it in its own `permissions:` block.
- [x] Do not allow GitHub Actions to create or approve pull requests
      (checked 25 Oct 2026).
- [x] **Approval for running workflows from outside collaborators:
      "Require approval for first-time contributors"** (Settings, Actions,
      General, "Fork pull request workflows from outside collaborators"; the
      API calls it `first_time_contributors`) (checked 24 Oct 2026). The
      repository is open to outside contributors, and a workflow from a
      stranger's fork would otherwise run on the maintainer's runners
      unreviewed. With this setting a first pull request from a fork has its
      checks wait until the maintainer presses "Approve and run", and
      that stops once the person has had a pull request **merged** (approving
      one does not do it). The weaker choice,
      first-time contributors who are new to GitHub only, lets most strangers
      through unreviewed; the stronger one, all outside collaborators, makes
      every return visit wait. `CONTRIBUTING.md` tells contributors to expect the wait.

## Branch protection on `main`

Applied 2026-09-07, when A0-09 landed the `ci` check. The two `e2e` checks
are required from the merge that split the layers (issue 500), and the
setting is changed within the hour of that merge (task T011 of spec 038).
Direct commits to `main` ended with the commit that ticked these boxes; see
`CONTRIBUTING.md`.

- [x] Require a pull request before merging.
- [x] Require status checks to pass, seven of them: `gitleaks`,
      `preflight`, the three `ci (<os>)` jobs (`ci (ubuntu-22.04)`,
      `ci (macos-15)`, `ci (windows-latest)`) and the two `e2e (<os>)` jobs
      (`e2e (macos-15)`, `e2e (windows-latest)`). `ci` is the fast layer
      (style, types, unit tests, a build) and `e2e` the end-to-end suite
      over the real application; a pull request whose every changed path is
      documentation still gets an `e2e` result, which passes at once
      without running the suite (`scripts/ci-decide.mjs`). No job has a
      `paths:` filter, because a required check that never starts blocks the
      merge. Ubuntu has no `e2e` leg. The list is
      `specs/038-test-pyramid/contracts/ci-layers.md`'s; a change to the
      jobs' names in `ci.yml` is a change here and to the setting, in the
      same hour.
      The `e2e-quarantine (<os>)` jobs, which run the end-to-end tests
      tagged `@quarantine` and are set `continue-on-error`, are **not**
      required checks and are never added to this list: a required check
      that cannot fail would prove nothing, and one that could would block
      every merge on a test already known to be flaky (`CONTRIBUTING.md`,
      "Flaky tests").
- [x] Require branches to be up to date before merging.
- [x] Block force pushes.
- [x] Block deletions.

## Release tags

Applied 2026-09-13, before the first release: a tag ruleset named
**Release tags** on `refs/tags/v*`, active. A pushed `v*` tag drafts a
GitHub Release (ADR-041), so who can make one matters more than the
workflow's own checks, which stop mistakes and not someone with push
access.

- [x] Restrict creations, updates and deletions of matching tags.
- [x] Block force pushes.
- [x] Bypass list: the **Repository admin** role, always. The maintainer
      pushes release tags by hand, and the coordinating session those of a
      candidate (ADR-064); nothing in a workflow creates, moves or
      deletes one, so the Actions token needs no bypass.

## Signing the Mac build: two environments and a variable

The environments and their secrets were made on 30 Nov 2026, and the
variable was turned on the same day, last. Each box is ticked, with its
date, when it is done. ADR-062 says why the Mac's signing material is kept
in environments and not in the repository's own secrets, and why in two.
`build.yml` reaches each from one job, and only in signing mode:
`package`, for the Mac targets, joins `release-signing` and is handed the
certificate; `notarize` joins `release-notarize` and is handed the
notary's key, on a runner that runs no npm code. A job cannot be handed a
secret of an environment it is not in, so neither job can reach the
other's half.

The order below is the order to do it in: the two environments, the
certificate's two secrets in one, the notary's three in the other, and the
variable **last**. The Team ID, which changes nothing by itself, may be
written at any time before the variable. A job that names an environment
GitHub does not have makes it, with no rule and no reviewer, which is what
turning the variable on early would do.

### The `release-signing` environment

Holds the Developer ID certificate and nothing else. Only the `package`
job joins it.

- [x] An environment named **release-signing** (Settings, Environments).
      Created 30 Nov 2026.
- [x] **Deployment branches and tags: selected**, with two rules: the tag
      pattern `v*` and the branch `main`. A run from any other ref is
      refused the environment, whatever its workflow file says. Set 30 Nov
      2026, with exactly these two.
- [x] **Required reviewers**: the maintainer. "Prevent self-review" stays
      off, since the maintainer is the one who pushes the tag and the only
      reviewer. Set 30 Nov 2026.
- [x] **Whether administrators may bypass the rules** ("Allow
      administrators to bypass configured protection rules"): **off**, set
      30 Nov 2026; no reason was given with it. Its effect: the rules bind
      an administrator too, so no run is handed the certificate without
      the required reviewer's approval.
- [x] **Two environment secrets**, each set from a file so that no value
      is typed or shown: `MAC_CERT_P12_BASE64` (the Developer ID
      Application certificate, exported as a .p12 and base64-encoded) and
      `MAC_CERT_PASSWORD` (the .p12's password). Both present, read back
      by name on 30 Nov 2026. The maintainer set them; how they were
      entered is not recorded here, and their values are first tested by a
      signing run.
- [x] **None of the notary's three secrets here** (checked 30 Nov 2026:
      the environment holds those two names and no other). To be checked
      again when this page is re-read.

### The `release-notarize` environment

Holds the notary's key and nothing else. Only the `notarize` job joins it.

- [x] An environment named **release-notarize** (Settings, Environments).
      Created 30 Nov 2026.
- [x] **Deployment branches and tags: selected**, with the same two rules:
      the tag pattern `v*` and the branch `main`. Set 30 Nov 2026, with
      exactly these two.
- [x] **Required reviewers**: the maintainer, with "Prevent self-review"
      off, as above. Set 30 Nov 2026.
- [x] **Whether administrators may bypass the rules**: **off**, set 30 Nov
      2026; no reason was given with it. Its effect, as above: no run is
      handed the notary's key without the required reviewer's approval.
- [x] **Three environment secrets**, each set from a file: `NOTARY_KEY_P8`
      (the App Store Connect API key, the .p8 file's text), `NOTARY_KEY_ID`
      and `NOTARY_ISSUER_ID`. All three present, read back by name on
      30 Nov 2026. The maintainer set them; how they were entered is not
      recorded here, and their values are first tested by a signing run.
- [x] **Neither of the certificate's two secrets here** (checked 30 Nov
      2026: the environment holds those three names and no other). To be
      checked again when this page is re-read.

### For both, and the switch

- [x] **No repository secret of any of the five names** (Settings, Secrets
      and variables, Actions, Repository secrets). A repository secret is
      handed to any job that names it, on any branch, with no rule and no
      reviewer in front of it, and to both jobs here, which is what the
      two environments are for. Checked 30 Nov 2026: the repository has no
      secret of its own at all. To be checked again when this page is
      re-read.
- [x] **No variable named `MAC_SIGNING` in either environment** (each
      environment's own "Environment variables"). An environment's
      variable shadows the repository's for a job that has joined it, so
      one there would give the steps inside a signing job another answer
      than the one that decided whether the job signs. The switch is the
      repository's variable alone. Checked 30 Nov 2026: neither
      environment has any variable. To be checked again when this page is
      re-read.
- [x] The Team ID written into `electron-builder.release.yml` in place of
      `TEAMID_TBD`, by a pull request (`8CK7MMV5W9`, written 30 Nov 2026,
      issue 686). It is public, and it is not a setting, but nothing signs
      without it.
- [x] **The repository variable `MAC_SIGNING`** (Settings, Secrets and
      variables, Actions, Variables), set to `on`, **last**: only once
      every box above is ticked. While it is unset, or anything but `on`,
      a `v*` tag builds ad hoc as it always did and a dispatch that ticks
      `sign` is refused. Once it is on, a signing run waits for the
      maintainer's approval twice, once for each environment
      (`docs/releasing.md`). Setting it back to anything else is how a
      release is cut without Apple. Set to `on` by the maintainer on
      30 Nov 2026 (07:25 UTC on 1 Dec), after the Team ID had reached
      `main` (pull request 778), and read back the same evening: the
      repository's one variable, with none in either environment. No build
      had been signed with it when this was ticked. A change of it is
      recorded here, with its date.

## Discussions

- [x] **Discussions** off (checked 29 Oct 2026). ADR-030 keeps one board, and
      a sole maintainer would be watching a second place. `SUPPORT.md` sends
      people to issues instead.

## Labels and milestones

The issue templates and `.github/dependabot.yml` apply labels, which have to
exist first or the label is silently dropped, so a template names only a label
the board holds (a defect is `bug`; there is no `type:bug`). `CONTRIBUTING.md`
("Labels, milestones and issue codes") lists the labels, and its "Where
things stand" points at the milestones; read the board itself for the live
set.

## Merging

The repository's squash setting uses the commit messages (GitHub's own
default), which adds a `Co-authored-by:` trailer with each other author's
commit address. A merge is therefore made with a squash message written by
hand and read with `bin/preflight --message-file` first, and any personal
address in a trailer is removed or rewritten to a no-reply address before
confirming: `preflight` reads the whole history on every push and force pushes
are blocked, so one that lands cannot be taken out. The message also keeps
each contributor's `Signed-off-by:` lines as they were written (ADR-058): a
squash that dropped them would leave `main` with a contribution and no record
of the certificate it came under. Do not use "Update
branch", which merges `main` into the branch; rebase it.

## Checking it later

Settings drift, and a repository that was set up correctly is not the same
as one that still is. Re-read this page when a phase closes, and prove the
scanners still work the way ADR-015 describes: commit a fake key on a
throwaway branch, watch the hook refuse it, then push the branch with the
hook bypassed and watch push protection refuse it. Delete the branch.
