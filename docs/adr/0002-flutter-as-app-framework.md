# ADR-0002: Flutter as the app framework

- **Status:** Accepted
- **Date:** 2026-12-06
- **Deciders:** Sébastien Mosser

## Context

Calliope targets Android and iPhone from the start. The team is small, so maintaining two
native code bases is a real cost. The app is mostly text entry, lists, timelines and
charts, which is not demanding graphically. It does have demanding non-visual needs:

- an encrypted local database, since the journal lives on the device;
- access to the platform's secure key storage and biometrics;
- local notifications for reminders;
- possibly microphone, photos, and health data (HealthKit, Health Connect);
- possibly on-device AI inference, which is not decided yet (see the ADR backlog).

The team is an architect and a handful of students. Nobody has mobile experience, in any
of the candidate languages, and the students change over time. Much of the code is
written with an AI coding assistant and reviewed by the team, so what matters is how well
the team can read and review the code, more than how fast it could write it.

The app ships in English and French, and Arabic follows soon: right-to-left layout and
mixed-direction text are requirements, not options.

## Decision drivers

1. One code base and one language for both platforms: a small team with no mobile
   experience cannot learn two.
2. Readable, reviewable code, with static analysis that can gate pull requests.
3. Reliable access to platform security features (keystore, biometrics, encrypted storage).
4. A text-editing experience that feels right, in left-to-right and right-to-left
   scripts: this is a writing app.
5. A path to on-device AI: the safety floor runs on the device in every case.
6. Maturity of the ecosystem and expected longevity.

## Options considered

### Flutter (Dart)

One code base, compiled to native code, with its own rendering engine, so the interface is
identical on both platforms. Mature packages exist for encrypted SQLite, secure storage,
biometrics and local notifications. Hot reload gives a short feedback loop.

Dart is statically typed with sound null safety, has one official formatter and one
official analyser, and reads easily for students who know Java or TypeScript. Layout is
direction-aware, so right-to-left comes at little cost if screens never hard-code left
and right. Since nobody on the team knows any mobile stack, there is no existing skill
that another option would reuse.

Weaknesses: the interface is drawn by Flutter, not by platform widgets, so text input,
selection, accessibility and platform conventions need deliberate testing, and text entry
is the core of the app. Anything without a package requires a platform channel written in
Kotlin and Swift. On-device AI runtimes are native libraries, so that path goes through
plugins or FFI and depends on their quality. Dart is used almost nowhere else.

### React Native (TypeScript)

One code base, rendering real platform widgets, so text input behaves natively. Very large
ecosystem and a widely known language. Weaknesses: quality varies more across third-party
native modules, upgrades have historically been costly, and the same bridge work is needed
for on-device AI. Its main advantage, reusing web skills, does not apply to this team.

### Kotlin Multiplatform, with shared or native UI

Share the domain, storage and AI logic in Kotlin; write the interface either once with
Compose Multiplatform or twice with Jetpack Compose and SwiftUI. Best access to platform
APIs, and native interfaces are an option where they matter. Weaknesses: with native UI
the interface is written twice; with shared UI the iOS side is younger than Flutter's.
More build complexity, and two interface toolkits to learn if the interface is native,
which is the wrong direction for a team new to mobile.

### Two native apps (Kotlin and Swift)

Best platform fidelity and direct access to everything, including on-device AI. Everything
is written and tested twice, which a small team cannot sustain at this stage.

## Decision

We build Calliope with Flutter. It gives a team with no mobile experience one
language, one toolchain and one code base to learn and to review, and nothing in the known
requirements rules it out. The two risks specific to this product, text-editing quality
and on-device AI, are checked by a spike before application code is written.

## Consequences

- **Positive:** one code base, one interface, one set of tests for both platforms.
- **Positive:** the architecture can be layered so that domain and data code do not depend
  on Flutter widgets.
- **Negative:** platform-specific features (HealthKit, Health Connect, on-device models,
  widgets, watch apps) need plugins or native code in Kotlin and Swift.
- **Negative:** accessibility and platform feel must be tested on purpose; they do not come
  for free.
- **Negative:** Dart is new to every student who joins; plan for onboarding time.
- **Negative:** iOS builds need a Mac and an Apple developer account, whatever the
  framework.
- **Follow-up:** an ADR for state management and app structure; an ADR for the local
  database and its encryption; an ADR for code quality tooling.

## Validation

Before application code is written, a throwaway spike on one Android and one iOS device answers:

1. Does long-form text entry feel right (autocorrect, dictation, selection, screen
   readers, large fonts), in English, in French, and in Arabic mixed with either?
2. Does an encrypted database with keys in the platform keystore work on both platforms?
3. Can a small model run on the device through a plugin with acceptable latency and
   battery use? The safety floor needs at least this.
4. Does the chosen code quality platform analyse Dart and import its test coverage in the
   edition we would use?

Revisit the decision if the spike fails on point 1, 2 or 3. A failure on point 4 changes
the tooling, not the framework.
