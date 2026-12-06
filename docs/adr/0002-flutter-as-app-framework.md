# ADR-0002: Flutter as the app framework

- **Status:** Proposed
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

**Assumption to confirm:** the team's existing experience. Familiarity with Dart, Kotlin,
Swift or TypeScript would shift the weights below.

## Decision drivers

1. One code base for both platforms, with a small team.
2. Reliable access to platform security features (keystore, biometrics, encrypted storage).
3. A text-editing experience that feels right: this is a writing app.
4. A path to on-device AI, should that be chosen.
5. Maturity of the ecosystem and expected longevity.

## Options considered

### Flutter (Dart)

One code base, compiled to native code, with its own rendering engine, so the interface is
identical on both platforms. Mature packages exist for encrypted SQLite, secure storage,
biometrics and local notifications. Hot reload gives a short feedback loop.

Weaknesses: the interface is drawn by Flutter, not by platform widgets, so text input,
selection, accessibility and platform conventions need deliberate testing, and text entry
is the core of the app. Anything without a package requires a platform channel written in
Kotlin and Swift. On-device AI runtimes are native libraries, so that path goes through
plugins or FFI and depends on their quality. Dart is used almost nowhere else.

### React Native (TypeScript)

One code base, rendering real platform widgets, so text input behaves natively. Very large
ecosystem and a widely known language. Weaknesses: quality varies more across third-party
native modules, upgrades have historically been costly, and the same bridge work is needed
for on-device AI.

### Kotlin Multiplatform, with shared or native UI

Share the domain, storage and AI logic in Kotlin; write the interface either once with
Compose Multiplatform or twice with Jetpack Compose and SwiftUI. Best access to platform
APIs, and native interfaces are an option where they matter. Weaknesses: with native UI
the interface is written twice; with shared UI the iOS side is younger than Flutter's.
More build complexity.

### Two native apps (Kotlin and Swift)

Best platform fidelity and direct access to everything, including on-device AI. Everything
is written and tested twice, which a small team cannot sustain at this stage.

## Decision

Proposed: build Calliope with Flutter. It is the option that best serves a small team
shipping both platforms, and nothing in the known requirements rules it out. The two risks
specific to this product, text-editing quality and on-device AI, are checked by a spike
before the ADR is accepted.

## Consequences

- **Positive:** one code base, one interface, one set of tests for both platforms.
- **Positive:** the architecture can be layered so that domain and data code do not depend
  on Flutter widgets.
- **Negative:** platform-specific features (HealthKit, Health Connect, on-device models,
  widgets, watch apps) need plugins or native code in Kotlin and Swift.
- **Negative:** accessibility and platform feel must be tested on purpose; they do not come
  for free.
- **Follow-up:** an ADR for state management and app structure; an ADR for the local
  database and its encryption.

## Validation

Before acceptance, a throwaway spike on one Android and one iOS device answers:

1. Does long-form text entry feel right (autocorrect, dictation, selection, screen
   readers, large fonts)?
2. Does an encrypted database with keys in the platform keystore work on both platforms?
3. If on-device AI is still a candidate: can a small model run through a plugin with
   acceptable latency and battery use?

Revisit the decision if the spike fails on point 1 or 2, or if on-device AI becomes a hard
requirement and point 3 fails.
