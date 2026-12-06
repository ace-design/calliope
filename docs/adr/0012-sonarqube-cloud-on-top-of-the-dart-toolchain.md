# ADR-0012: SonarQube Cloud as the quality gate, on top of Dart's own tools

- **Status:** Proposed
- **Date:** 2026-12-06
- **Deciders:** Sébastien Mosser

## Context

Readability is a quality attribute of the project. The team is a handful of students who
are new to mobile development and to Dart, who change every year, and who review code
largely written with an AI assistant. A reviewer in that position needs help: a machine
that catches what a tired or inexperienced reader misses, and that says the same thing to
everyone.

What must be covered:

- the app, in Dart ([ADR-0002](0002-flutter-as-app-framework.md));
- the justification steps, in Python
  ([ADR-0008](0008-jpipe-justifications-for-the-claims-calliope-makes.md));
- a backend, in a language not chosen yet;
- small amounts of Kotlin and Swift, where a plugin is missing.

The pipeline runs on GitHub Actions and the repository is public
([ADR-0003](0003-github-actions-for-ci-cd.md)). SonarQube is the candidate the architect
had in mind, and is already part of the architect's pull-request practice on other
projects.

Checked on 2026-12-06 in Sonar's documentation and announcements: SonarQube Cloud
analyses Dart and imports Flutter test coverage in LCOV format; the self-hosted
SonarQube Server does so from its paid Developer edition; the free Community Build does
not. Not checked: that SonarQube Cloud remains free for a public repository, which the
Flutter spike confirms.

## Decision drivers

1. Feedback a newcomer can act on, on the pull request, before a person reviews.
2. The same bar for code written by a person and by an AI assistant.
3. Judged on what a change adds, not on the whole code base's history.
4. One place for every language in the repository.
5. Nothing to host, at no cost.
6. Fast checks that run on a laptop before pushing.

## Options considered

### A. Dart's own tools alone

The formatter, the analyser with a strict set of lints, and the tests with a coverage
threshold, all run in the pipeline. Free, fast, standard, and identical on a laptop. They
cover Dart only, keep no history, and say little about duplication, complexity or
security-sensitive code.

### B. SonarQube Cloud, on top of Dart's own tools

Dart's tools as in A, plus a hosted analysis that comments on the pull request, applies
one quality gate to new code in every language, and keeps the history. No server to run.
The code is sent to a third party, which matters little for a public repository. Its
Dart rules are more recent than those for older languages.

### C. A self-hosted SonarQube Server

Same analysis under our control. Dart requires a paid edition, and someone must run and
update the server. Nothing in the project calls for it.

### D. Other hosted services

Coverage-only services give a number and a threshold, not an analysis. Dart-specific
metric tools go deeper on Dart and leave Python and the backend aside. Either would be a
second or third dashboard.

## Decision

We adopt option B: two layers, with a clear division between them.

### 1. The fast layer: Dart's own tools

- The official formatter. Formatting is never discussed in review.
- The official analyser, with a strict lint set chosen with the first code and changed
  only through a pull request.
- The tests, producing a coverage report.

These run on a laptop in seconds, and are the first jobs of the pipeline. A pull request
that fails them is not analysed further.

### 2. The gate: SonarQube Cloud

- Every pull request is analysed, and the result is shown on it.
- The quality gate is Sonar's default for new code: no new bug or vulnerability, every
  new security-sensitive spot reviewed, coverage and duplication thresholds on the lines
  the change adds. We start with the default and adjust it only with evidence.
- The gate judges new code. Existing code is not a reason to block a change, and not an
  excuse for one.
- `dev` and `main` are analysed after each merge, which gives the history.

### 3. A pull request is merged when

| Check | Enforced by |
| --- | --- |
| Formatting, analysis and tests pass | Required jobs |
| The quality gate passes | Required check |
| Justification models are well formed and agree with their steps (ADR-0008) | Required jobs |
| A person has reviewed and approved | Branch protection |

An automated review may be requested as well. It advises; a person decides and merges.

### 4. A finding is fixed or explained

A finding that is not fixed is suppressed in the code, on the line concerned, with the
reason written next to it. A suppression without a reason is rejected in review. Rules
are not switched off for the whole project to make a finding disappear; if a rule is
wrong for this project, changing it is a pull request of its own.

### 5. Code written with an AI assistant

It passes the same checks, is reviewed by a person who must be able to explain it, and
gets no exemption. Code that the reviewer cannot follow is sent back, whatever the gate
says.

### 6. What is analysed and what is not

| Analysed | Not analysed |
| --- | --- |
| The app | `spikes/`: experiments are exempt by decision |
| The justification steps | Generated code, which is excluded by pattern and never edited by hand |
| The backend, when it exists | Content files, which are validated against their schema instead |
| Native code we write | |

### 7. Tests that carry a claim

Some tests are the evidence for a claim Calliope makes: that no AI output is shown
during a crisis, that nothing leaves the device without consent, that deletion removes
derived data. These are named in the justification steps, so removing or skipping one
fails the justification, whatever the coverage figure says. Coverage measures quantity;
this protects the tests that matter.

### 8. Beside the gate

- Dependency updates and vulnerability alerts are handled by GitHub's own tooling for
  each ecosystem in the repository.
- Secret scanning with push protection is enabled: the repository is public, and a
  leaked signing key or API key is the most damaging mistake available.
- Accessibility, right-to-left layout and the quality of the text are not measured by
  any of this. They are checked by people, with the release checklist.

## Consequences

- **Positive:** a student gets specific feedback within minutes, on their own change,
  before taking a reviewer's time.
- **Positive:** one bar and one dashboard for Dart, Python and the backend.
- **Positive:** nothing to host, and the project's quality history is public, like its
  code.
- **Positive:** it matches the pull-request practice the architect already follows.
- **Negative:** a dependency on a commercial service and on the terms of its free plan.
  If either changes, the fast layer still stands on its own.
- **Negative:** a pull request opened from a fork cannot reach the analysis token, so
  the gate does not run on it. Team members work on branches of the repository; an
  outside contribution is re-submitted from one by a maintainer.
- **Negative:** a gate invites gaming: tests written to reach a number, suppressions
  written to pass. Rules 4 and 7 and human review are the counterweight.
- **Negative:** the default thresholds may be wrong for a young code base. They will
  need one revision after the first months.
- **Negative:** two layers can disagree, and a newcomer must learn which tool said what.
- **Negative:** the release justification reads the gate's result from an external
  service, which must be reachable when a release runs.
- **Follow-up:** the lint set and the coverage setup, with the first code; the exclusion
  patterns; the branch protection rules; the release checklist for what tools do not
  measure.

## Validation

Question 5 of the [Flutter spike](../spikes/flutter-spike.md) confirms that SonarQube
Cloud analyses the Dart code and shows its coverage from GitHub Actions, at no cost for
this repository, and that the gate can block a pull request. If it cannot, option A is
adopted with a coverage threshold enforced in the pipeline, and this ADR is superseded.

Revisit after the first three months of code: whether the findings were useful or noise,
how many suppressions exist and why, and whether the thresholds need to move.
