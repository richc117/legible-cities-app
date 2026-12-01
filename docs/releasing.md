# Releasing

How a version of the app goes from `main` to the Releases page. The
maintainer cuts the final release. The coordinating assistant session may
cut release candidates once the freeze below is green (ADR-064). The release job in `.github/workflows/build.yml` drafts
a Release from a tag and never publishes one (ADR-041); how it does that,
and what it refuses, is in `docs/ARCHITECTURE.md` under the release job.
This page is what a person or the coordinating session does around it.

## The freeze

A candidate is cut only when all of this is true, and a session that cannot
make an item true does not cut it:

- Every pull request the release carries is merged, and `main` is green.
- No open issue labelled `flaky` names a spec the gate relies on, unless the maintainer has accepted it in
  writing on that issue (issue 553).
- A rehearsal of the acceptance run is green on both systems from a
  `build.yml` run (no requirement until `acceptance.yml` accepts a run id,
  issue 688).
- `node scripts/release.mjs notes vX.Y.Z-rc.N <scratch file>` is clean.
- The changelog section is current, Known issues included.
- `gh workflow run vendor.yml --ref main` has run.

After the freeze, only changes to the gate's own tests, workflows and
documents land before the release. Anything that changes what the installers
carry makes a new candidate.

**A candidate is held for a dependency's security fix only when the fix is
exploited in the wild or is shown to reach the app** (the maintainer's
rule, 30 Nov 2026; held means not cut, or cut again with the fix). Any
other fix goes into the next release. "Cannot be ruled out" is said
plainly, and is not "shown to reach". Reading a release for this means
reading what it carries and not only its own notes: Electron's notes give
a Chromium update as one line, and Chrome's own post for the builds in
between lists what it fixes.

The rule was decided for a component the vulnerability watch does not
cover (`SECURITY.md` lists them, Chromium among them). It changes nothing
for one the watch does cover: the fix budget in `SECURITY.md` still says
how soon a fix is due, and the gate's page still fails on an id listed as
not shown fixed that is not held as out of the app's reach ("The gate").
Whether the rule should reach those as well has not been decided.

The case it was decided on: Electron 45.5.0 came after rc.5, with Chromium
156.0.8078.109 and 79 of Chromium's security fixes, none reported
exploited in the wild and none shown to reach the app. The next candidate
does not wait for it, and 1.0.1 is planned for within a week of 1.0, with
the Electron that is current then (issue 780). Its lane is built ahead of
time and is not pushed until that candidate's tag build has finished.

## Cutting a candidate

A candidate is a tag `vX.Y.Z-rc.N` on a commit of `main`, where `X.Y.Z` is
`package.json`'s version. Before it is tagged, one pull request brings
these up to date:

- **The changelog.** `CHANGELOG.md` has a `## [X.Y.Z]` section, undated for
  a candidate. It says what changed under Keep a Changelog's headings
  (Added, Changed, Deprecated, Removed, Fixed, Security), written for a
  person who uses the app and not as a list of pull requests, and has a
  `### Known issues`, which may say "None.". What is under `## [Unreleased]`
  moves into it. The release job fills the notes' "What changed", "Known
  issues" and "Security" from this section, and drafts nothing for a tag
  whose version has none (`scripts/release.mjs notes`). Links in it are
  inline, `[text](address)`, with no images and no reference-style links.
- **The status text**, which says which version is current:
  - `README.md`, the install paragraph that names the first release and
    the paragraph that opens "Status:";
  - `CONTRIBUTING.md`, "Where things stand", the sentence that names the
    released version;
  - `docs/install.md`, "Check who built it", which says which releases have
    an attestation ("Releases after 0.1.0 have one"), and "Updating from an
    earlier release", which names the version being updated from;
  - `SECURITY.md`, "Supported versions", and the sentence on attestations
    under "What is in scope";
  - `.github/release-notes.md`, "Updating", which names the version being
    updated from.
- **No open flaky test on the gate.** No open issue labelled `flaky` names a
  spec the gate relies on, unless the maintainer has accepted it in writing
  on that issue (issue 553).

`bin/candidate tag <N>` does what follows, and refuses on the first thing
that is not so: it reads `package.json`'s version, checks the tag is free,
that `main` is green on the commit it tags, that no open `flaky` issue
names a file under `tests/acceptance/` (unless each is named in
`--flaky-accepted <N,...>`, the written acceptance on the issue being the
person's part), and the notes; it dispatches the vendor workflow, waits,
then tags and pushes the tag alone. It can only make a `-rc.` tag; a final
is cut by hand as below. `--dry-run` prints the steps.

Once that has merged, check the notes on the commit to be tagged, for a
candidate and for a final alike. The release job writes them only after
packaging, an hour into its run, and a refusal then means moving a tag
already pushed; this refuses exactly as the job would, in a second:

```
node scripts/release.mjs notes vX.Y.Z-rc.N <scratch file>
```

(`vX.Y.Z` for a final). Then dispatch the vendor workflow on `main` (`gh
workflow run vendor.yml --ref main`), so the tag's run finds its caches warm
(`docs/ARCHITECTURE.md` says why), and tag that commit and push the tag
alone:

```
git tag vX.Y.Z-rc.N <commit on main>
git push origin vX.Y.Z-rc.N
```

The tag's `build` run drafts a Release marked as a pre-release. The app in
it reports the tag's version, `X.Y.Z-rc.N`, under Settings › Versions and
in Copy diagnostics, as the notes' banner says; an installer built from
`main` or a branch reports `X.Y.Z+<sha7>`, the commit it was built from
(issue 558).

**The Mac build is signed only while `MAC_SIGNING` is on** (ADR-062). While
that repository variable is off or unset, a tag's Mac installers are ad
hoc, as they always were: the run asks nobody for anything, its two
`notarize` jobs are skipped, and the candidate can be cut before there is
a certificate at all. With it on, which `docs/repository-settings.md` says
what must exist before, the tag's run is a signing run, and it **waits for
the maintainer's approval twice**, on the run's page ("Review
deployments"):

1. for the two Mac packaging jobs, which enter `release-signing` to sign.
   The Windows job does not wait;
2. once all three packaging jobs are green, for the two `notarize` jobs,
   which enter `release-notarize`, send each signed image to Apple's
   notary and staple it.

So a candidate's Mac jobs sit waiting until each is approved, and nothing
is drafted until both approvals are given and the notary has answered,
which is usually a matter of minutes; the job gives it an hour. A run
nobody approves drafts nothing. To cut a candidate without Apple, turn the
variable off first: the tag then builds ad hoc, and the gate records it as
that ("The gate").

**The final release** is a tag `vX.Y.Z`, cut the same way once a candidate
has passed the gate. Its pull request also dates the section, `## [X.Y.Z] -
YYYY-MM-DD` with the day it is published, gives it a `### Security`, which
says "None." if the release fixes no publicly known vulnerability (the
notes then say "No publicly known vulnerability is fixed in this
release."), and adds the section's link at the foot of the changelog,
`[X.Y.Z]: https://github.com/richc117/legible-cities-app/compare/v<previous>...vX.Y.Z`,
with `[Unreleased]` moved to compare from `vX.Y.Z`. The release job refuses
a final tag whose section is undated or has no Security. These may go into
the last candidate's pull request, since a candidate's notes accept a dated
section, so that the final is tagged on the very commit the gate passed.

## The gate

A version is released only after a candidate of it has passed the release
gate. ADR-063 decided what the gate is and why: machines where they can
measure, the assistant's review of what they keep, and one person's
sitting for what neither can judge. Each part is recorded on the gate
issue, one per version.

**The gate is not passed without each part named here having landed and
run on the final candidate. The one stand-in it accepts is the sitting's
walk by ear of the VoiceOver rows that changed since 0.1.0, where the
scripted VoiceOver run was not recorded.** Until a part's issue has
landed, the record says that part is not automated.

- **The automated run**, `.github/workflows/acceptance.yml`, dispatched with
  the candidate's tag. Its token cannot see a draft, so the candidate is
  published as a pre-release first (below). It runs
  [`docs/acceptance.md`](acceptance.md) on a macOS and a Windows runner,
  and must be green on both: steps 1 to 21, the update over 0.1.0 (step
  22, issue 690), and the visual evidence with its machine assertions
  (issue 689). Before a system's record goes on the gate issue, run
  `node tests/acceptance/record-cli.mjs candidate <record.md>` over it.
  It exits with a sentence and a failure on a rehearsal's record, or on
  anything that is not an acceptance record, and nothing runs it for you:
  a record goes on only once it has passed.
  The run's step 2 tells which Mac build it was given by the disk image,
  which only a signing run signs, and records it either way as "not
  automated", since a runner's download is never quarantined and macOS
  asks nothing:
  - **a signed image** is held to the Developer ID checks
    (`scripts/verify-mac-signing.mjs`), and the step fails on any of them.
    Passing, the record says "the disk image is signed with the Developer
    ID, notarised and stapled, and Gatekeeper's assessment accepts the
    image, the app inside it and the copy as Notarized Developer ID";
  - **an ad-hoc image** is recorded as before, "its ad-hoc signature
    verifies", and for a build made since ADR-062 the record adds "The disk
    image has no signature of its own, so this tag was built ad hoc, with
    signing off (the MAC_SIGNING variable)." The run also warns if signing
    is on for the repository by then, in case that candidate was meant to
    be signed. A rehearsal's record says instead "The disk image has no
    signature of its own: build run <id> was not a signing run.", and
    never warns. The step fails if the app inside an unsigned image is not
    itself signed ad hoc: that is neither build this repository makes.
- **The scripted VoiceOver run** on the macOS runner (issue 691), its
  cells worded as [`docs/accessibility.md`](accessibility.md#results-by-screen)'s
  reader legend says. What it hears is not a pass. If it is not recorded
  for the final candidate, the sitting walks by ear instead the VoiceOver
  rows the record marks as changed or new since 0.1.0: those reading "not
  yet run: a person's" and those walked only "as it stood at 0.1.0".
- **The assistant's visual review**: every image the automated run kept,
  read under [the reviewer's protocol](acceptance.md#the-reviewers-protocol).
  The evidence the reviewer reads carries no machine check's result; those
  are in the run's record, read only after the verdicts. Its verdicts,
  `looks right`, `looks wrong` or `cannot tell` and never `pass`, go into
  the run's record, in the results template's table for them, and the gate
  issue links that record. Two control pairs sit among the rows unmarked;
  which they were is in a key, a separate artefact the reviewer is not
  given until every verdict is written. With no review there is no stand-in.
- **The sitting**, [`docs/acceptance-sitting.md`](acceptance-sitting.md):
  one person, about 45 minutes, on the final candidate, on a Mac, recorded
  in an issue of its own and ending in the go or no-go on the gate issue.
- **Windows** is a beta, and while it is one it is accepted on its
  automated results alone: no person run, no SmartScreen check and no
  Narrator walk.

**A rehearsal** comes before the tag: `gh workflow run acceptance.yml
--ref main -f run=<build run id>` runs the same two jobs over a
`build.yml` run's own installers, the update over 0.1.0 and the scripted
VoiceOver run included. With no Release there is no `SHA256SUMS.txt` to
match and no attestation to verify, so its records say "not verified (a
rehearsal; no attestation)" and never yes. Its record and summaries say
REHEARSAL, its artefacts are named `rehearsal-<name>`, and it never
counts as the candidate's run of any part of the gate: the `candidate`
check made before a record goes on the gate issue, above, refuses its
record. A rehearsal is held to the Developer ID checks only when its build
run was a dispatch with `sign`, both approvals given; a push build's
rehearsal is ad hoc, and step 2 records it so.

**After the release**, the stranger's timed run,
[`docs/acceptance-stranger.md`](acceptance-stranger.md), is feedback on
the released version. It does not hold the release, and what it finds goes
into the next one.

The gate issue's page, each part with its result and a link, is written by
`node scripts/gate-report.mjs --tag vX.Y.Z-rc.N --build <build run id>
--acceptance <acceptance run id> [--sitting <issue>] [--review <issue or
link>] [--out <file>]` (issue 693). It copies what the runs and their
records say, reads "not recorded" for a part with none, lists every row
still not automated, and lists as a failure any job that is not a success,
any result the checklist does not count as a pass or as not automated, and
any step or system missing from the records. A failure's notes are only
mentioned, never taken for its issue; a part with no record is named under
"Not recorded", never counted as a pass. It refuses a rehearsal's run,
a run of the wrong workflow or another tag, and a build that is not the
tag's push or did not draft a release. It does not read the visual review's
verdicts from an issue: `--review` links them.

The page also says what the vulnerability watch is silent about, from the
tag's own `vendor/vuln-not-shown-fixed.json`: where the watch returns
nothing for a pinned version because the advisories end before it, the
page says so in those words, and lists the ids that version is not shown
to fix (`SECURITY.md`, "Silence about a newer release is not a fix"). An
id held there as anything but out of the app's reach, or a list the page
cannot read, is a failure; an id whose version the list says nothing about
is named under "Not recorded"; a tag with no such file is said to have
none. The sentence is dated by the day the list says OSV was asked: the
page copies the list and asks OSV nothing itself.

A failure is an issue of its own, as the checklist says. One that needs a
change is fixed on `main`, and the fix goes out as the next candidate.

## Publishing

1. The tag's `build` run is green in every job, `release (draft)`, `attest
   (provenance)` and `verify (attestations)` among them. Nothing is
   published before the attestations are made and verified. Read which Mac
   build the draft holds from the two `notarize` jobs: green, each after
   its approval, and the Mac installers are signed with the Developer ID,
   notarised and stapled; skipped, which is not a failure, and
   `MAC_SIGNING` was off, so they are ad hoc. A signing run got here only
   through the maintainer's two approvals, for packaging and then for
   notarising ("Cutting a candidate"); a final is signed only if the
   variable was on when its tag was pushed.
2. Read the draft's notes. A candidate's open with its banner. "What
   changed", "Known issues" and, for a final, "Security" say what
   `CHANGELOG.md` says; the components table names the pins. A draft's
   notes may be edited before it is published, and a rerun of the job keeps
   them; a mistake in the changelog itself is fixed there too, in a pull
   request.
3. Publish it by hand on GitHub (a candidate may be published by the
   coordinating session, ADR-064; a final only by the maintainer): a candidate as a pre-release, a final as
   the latest release.

`bin/candidate publish <N>` does steps 1 and 3 for a candidate: it checks
the tag's `build` run concluded in success on the tag's commit with every
job green and the Release is still a draft, publishes it as a pre-release
(never the latest) and dispatches the acceptance run. It does not read the
draft's notes for you (step 2): whoever runs it reads them first.

## A release that has to be pulled

A published Release is never deleted, and its assets are never replaced.
`SHA256SUMS.txt` and the attestations name those exact files, and a
released version's contents must not change (Semantic Versioning 2.0.0,
item 3). A bad release is superseded instead:

1. **Publish a patch release**, the next patch version, `X.Y.(Z+1)`, that
   fixes or reverts the fault, cut, gated and published as above. Its
   changelog section says what was wrong with the version it replaces.
2. **Open the bad Release's notes with a banner**, edited on GitHub:
   `> **Do not install this version.** <why>. Install <next> instead.`,
   with a link to the patch, followed by what a person who installed it
   should do.
3. **Untick "Set as the latest release"** on the bad Release, if publishing
   the patch as the latest has not already moved it.
4. **Mark it `[YANKED]` in the changelog**, in the patch's pull request:
   `## [X.Y.Z] - YYYY-MM-DD [YANKED]`.

`SECURITY.md` already says that only the latest release receives fixes.
