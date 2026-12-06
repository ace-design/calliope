# ADR-0011: Releases start from a human's tag and stop at the stores' testing tracks

- **Status:** Proposed
- **Date:** 2026-12-06
- **Deciders:** Sébastien Mosser

## Context

Releasing must be automated ([ADR-0003](0003-github-actions-for-ci-cd.md) chose GitHub
Actions and left the process open). What is fixed already:

- the branching model: work goes into `dev`; a release is one pull request from
  `release/X.Y.Z` into `main`; the tag is pushed by a person; `main` is then merged back
  into `dev`. This ADR adds a hotfix route to it;
- a release that cannot justify its claims does not ship
  ([ADR-0008](0008-jpipe-justifications-for-the-claims-calliope-makes.md));
- reviewed content is bundled in the app and drafts never reach a user
  ([ADR-0009](0009-curated-activity-catalogue-the-model-selects.md),
  [ADR-0010](0010-clinical-and-language-review-recorded-against-content-hashes.md));
- the journal database and the backup file must survive every update
  ([ADR-0005](0005-encrypted-sqlite-database-on-the-device.md),
  [ADR-0006](0006-encrypted-backup-file-owned-by-the-person.md));
- the repository is public, and the team has never published a mobile app.

Two facts about app stores shape the rest. A published version cannot be taken back: the
only remedy for a bad release is a newer one, after store review. And people update when
they please, so several versions are always in use.

## Decision drivers

1. No release without the evidence its claims require.
2. Nothing typed by hand that a machine can derive: versions, build numbers, signatures.
3. A person decides to release, and a person decides to publish.
4. Signing material is out of reach of anything but a release.
5. An update never damages a journal.
6. A process that students can follow from a page, and that fails with a clear message.

## Options considered

### A. Manual releases from a developer's machine

Simple to start. Signing keys sit on laptops, each release depends on one person's setup
and memory, and no gate is enforced.

### B. Continuous deployment: every merge to `main` is published

Fully automatic. It removes the human decision to publish, which is wanted for this
audience, and conflicts with a tag pushed by a person.

### C. A tag starts the pipeline, which delivers to the testing tracks; a person promotes

The pipeline does everything that can be verified and repeated. People keep two
decisions: to release, by pushing the tag, and to publish, by promoting the tested build
in the stores.

### D. Release candidates before each version

Tags such as `1.2.0-rc.1` are tested, then the final version is rebuilt and tagged. The
build that was tested is then not the build that ships, and it adds a naming scheme. With
option C a version that fails testing is simply not promoted.

## Decision

We adopt option C.

### 1. Version numbers

- The app's version is `X.Y.Z`, set once on the release branch, where the CHANGELOG
  section is dated. The tag is `vX.Y.Z`, on the merge commit on `main`.
- The build number that stores require is produced by the pipeline and only increases.
  Nobody types it.
- The catalogue and the crisis content have their own versions (ADR-0009). Each app
  release records which it contains.
- There are no release candidates. A version that fails its testing is not promoted, and
  the fix ships under the next number. Version numbers are cheap.

### 2. Three kinds of build

| Build | Made from | Goes to | May contain drafts? |
| --- | --- | --- | --- |
| Development | A developer's machine, any branch | That developer's device | Yes, marked on screen as unreviewed |
| Internal | Each merge into `dev` | Team members only, through the stores' internal tracks | Yes, marked on screen as unreviewed |
| Release | A `vX.Y.Z` tag on `main` | The stores' testing tracks, then production by promotion | No. Drafts are not in the bundle |

Draft content can be loaded only by a build flag that release builds do not have, and
the release run checks that no draft is in the bundle. This lets the team work on
suggestions before reviewers are found, without any path from a draft to a user.

### 3. What the pipeline does when the tag is pushed

1. **Checks the tag:** it is on `main`, it matches the version in the code, and the
   CHANGELOG has a dated section for it.
2. **Runs the tests,** including the upgrade tests of rule 6.
3. **Runs the justifications in strict mode.** A failure stops here and names the
   failing leg.
4. **Builds** the Android and iOS apps from the tagged commit, with pinned tool
   versions.
5. **Signs** them.
6. **Uploads** to TestFlight and to a Play testing track.
7. **Publishes a GitHub release:** the CHANGELOG section, the justification report and
   diagrams, and the manifest of the content shipped.

A failure at any step leaves nothing published. The run can be started again on the same
tag once the cause is fixed outside the code; a fix in the code is a new version.

### 4. What people do

| Step | Who |
| --- | --- |
| Decide to release; cut `release/X.Y.Z`; set the version; date the CHANGELOG | A maintainer |
| Decide that a fix is a hotfix | The architect |
| Review and merge the release pull request into `main` | A human reviewer |
| Push the tag | A maintainer. Never an AI assistant |
| Test the build from the testing track against the release checklist | Team members |
| Write the store's "what's new" text, in each language | The team |
| Confirm that the stores' privacy declarations still match what the app does | The architect |
| Promote to production, gradually | The architect |
| Merge `main` back into `dev` | A maintainer |

### 5. Signing and secrets

- Signing keys and store credentials exist only in a protected GitHub environment that
  release and internal workflows can use, and only from `main`, `dev` and release tags.
  Workflows triggered by pull requests cannot reach them.
- The release environment requires the architect's approval before it runs.
- Only maintainers can push `v*` tags.
- For Android, the store holds the app signing key and the pipeline holds an upload key,
  which can be replaced if it leaks.
- No signing key is kept on a personal machine once the pipeline works.
- Actions are pinned to exact versions.

### 6. An update never damages a journal

Before a release, the tests show that:

- a database created by each version ever promoted to production opens and migrates;
- a backup file written by each of those versions restores.

The synthetic databases and backup files of every production version are kept for this
purpose.

### 7. Production is reached gradually

Promotion uses the stores' staged rollout. A problem found during rollout pauses it. The
versions already installed stay installed; the remedy is the next version.

### 8. Hotfixes

A hotfix is a release cut from `main` instead of `dev`, for a fix that cannot wait for
what `dev` currently holds.

- **When:** a defect in a published version that harms people, loses or exposes data, or
  blocks the use of the journal; or the withdrawal of content whose approval a reviewer
  has withdrawn (ADR-0010). The architect decides. Anything else waits for a normal
  release.
- **Branch:** `hotfix/X.Y.Z`, cut from the tag of the published version on `main`, where
  `X.Y.Z` is the next patch number. It contains the fix, its tests, the version and the
  dated CHANGELOG entry, and nothing else.
- **Path:** one pull request into `main`, reviewed and merged by a person, then a tag
  pushed by a person. From the tag onwards it is an ordinary release: rule 3 applies in
  full.
- **No gate is skipped.** The quality gate, the upgrade tests and the justifications run
  as for any release. A hotfix is faster because it is small, not because it is checked
  less.
- **Afterwards,** `main` is merged back into `dev` at once, so that the fix is not lost
  at the next release.
- **Content in a hotfix** follows the same review rules. Removing an item needs no new
  approval; changing or adding one does.

When `dev` holds nothing that is not ready, a normal release is preferred: it is the path
the team practises.

### 9. The backend

The backend's platform is not decided. Two rules bind it already: it is deployed before
the app version that needs it, and it keeps serving the app versions still in use. It
may refuse cloud features to a version too old to be safe; it can never prevent anyone
from writing or reading their journal.

### 10. The CHANGELOG

A `CHANGELOG.md` in the Keep a Changelog format, with an `Unreleased` section, is created
with the first application code and updated with each change that a user would notice.

## Consequences

- **Positive:** the clinical gate, the upgrade tests and the signing are enforced by the
  same run. Nobody can skip one.
- **Positive:** the build that was tested is the build that ships.
- **Positive:** each release is public with its evidence: what changed, what it
  contains, and what its claims rest on.
- **Positive:** the team can develop and test AI features on draft content before a
  reviewer is found.
- **Negative:** the pipeline holds credentials that can publish an app. Its protection
  rules are as critical as the code, and a public repository invites attempts.
- **Negative:** the first signed build is known to be laborious on iOS. Plan days for it.
- **Positive:** an urgent fix does not have to carry unfinished work from `dev`.
- **Negative:** there are two ways into `main`. The hotfix route is used rarely, so it
  is the one most likely to be done wrong: a forgotten merge back into `dev` brings the
  defect back at the next release, and that merge can conflict with work in progress.
- **Negative:** "urgent" is a judgement. If hotfixes become frequent, they are a way
  around the normal release, and the cause is elsewhere.
- **Negative:** store review sits between a tag and its users, for hours or days. An
  urgent fix, including withdrawing an activity, cannot be faster than that.
- **Negative:** internal builds contain draft content. A team member's phone showing an
  unreviewed suggestion is acceptable; lending that phone, or adding outsiders to the
  internal track, is not.
- **Negative:** keeping fixtures for every production version makes the test suite grow
  with each release.
- **Negative:** the stores know the email addresses of beta testers. The app still
  collects none ([ADR-0007](0007-no-account-and-a-pseudonymous-credential-for-cloud-features.md)),
  and the team does not link them to anything.
- **Follow-up:**
  - who owns the Apple and Google developer accounts. An organisation account is
    preferable to a personal one, and takes time to obtain;
  - the stores' rules for a first publication and for testing programmes, to be read
    before planning the beta;
  - the upload tooling, chosen when the first signed build is made;
  - the release checklist for testers;
  - how beta testers are invited without the team keeping a list that links them to
    invitation codes;
  - the backend's own deployment process, with the backend ADR.

## Validation

A rehearsal before the beta: a version `0.1.0` goes through the whole path to the testing
tracks, with a deliberately failing justification first, to see the release stop. The
second version is then released by a student following this page alone. A hotfix
`0.1.1` is rehearsed too, including the merge back into `dev`.

Revisit if releases are delayed by the process more than by the work, if hotfixes become
routine, or if the team wants testers to receive
builds more often than versions are cut.
