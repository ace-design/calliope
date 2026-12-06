# ADR-0003: GitHub Actions for CI/CD

- **Status:** Accepted
- **Date:** 2026-12-06
- **Deciders:** Sébastien Mosser

## Context

Integration, delivery and releasing must be automated. The repository is hosted on GitHub
and is public. The app targets Android and iOS, so the pipeline needs macOS machines for
the iOS build. The team is small and has no one to operate build infrastructure. The
pull-request workflow already relies on GitHub: checks on pull requests, a code quality
analysis, and reviews.

This ADR decides the platform only. What the pipeline does (stages, signing, store
delivery, versioning, release gates) is the subject of later ADRs.

## Decision drivers

1. Nothing to operate.
2. macOS runners for iOS builds, at a cost the project can bear.
3. Integration with pull requests, branch protection and secrets where the code lives.
4. Workflows that students can read and change, kept in the repository.

## Options considered

### GitHub Actions

Built into the hosting platform: workflows live in the repository, checks appear on pull
requests, secrets and environments with required approval are provided. Standard hosted
runners, macOS included, are free for public repositories. Large catalogue of actions,
with Flutter well covered. Weakness: mobile signing and store upload are not built in and
must be assembled from actions or a tool such as fastlane.

### A mobile-specific service (Codemagic, Bitrise)

Signing and store delivery are handled by the service, which shortens the setup for
people new to mobile. A second platform to learn, configure and pay for, with pull request
checks and secrets split between two places.

### Self-hosted runners

Full control and no per-minute cost. Someone must maintain a Mac, and self-hosted runners
on a public repository are a security risk, since pull requests can run code on them.

## Decision

We use GitHub Actions with GitHub-hosted runners for continuous integration, delivery and
releases.

## Consequences

- **Positive:** one platform for code, reviews, checks and releases; no infrastructure.
- **Positive:** the repository being public, hosted runners cost nothing, including macOS.
- **Negative:** signing and store delivery have to be built and documented by the team.
- **Negative:** the repository is public, so workflows must assume hostile pull requests:
  no secret is exposed to a workflow triggered from a fork, signing runs only from
  protected branches and tags, and third-party actions are pinned.
- **Follow-up:** an ADR for the release process (versioning, signing, store delivery,
  what a human still does); an ADR for code quality tooling; an ADR for the justification
  of release gates with jPipe.

## Validation

Revisit if iOS signing and delivery prove too costly to maintain by hand, in which case a
mobile-specific service can take over that stage alone, or if the repository becomes
private and macOS minutes become a significant cost.
