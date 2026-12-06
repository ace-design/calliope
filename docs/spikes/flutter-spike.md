# Flutter spike: plan

- **Status:** planned
- **Budget:** ten working days of effort in total, two people. Stop when it is spent.
- **Feeds:** [ADR-0002](../adr/0002-flutter-as-app-framework.md),
  [ADR-0005](../adr/0005-encrypted-sqlite-database-on-the-device.md),
  [ADR-0006](../adr/0006-encrypted-backup-file-owned-by-the-person.md), and the future
  ADRs on code quality tooling and on where inference runs.
- **Rules:** see [README.md](README.md). This code is thrown away.

## Purpose

ADR-0002 chose Flutter for a team with no mobile experience, on the condition that a
spike confirms it before application code is written. This is that spike. It also tells
us how long it takes a newcomer to become productive, which no document can.

## What is built

One throwaway app with four bare screens, no design, no architecture:

1. a text editor for one entry, and a list of entries;
2. a search box;
3. a "back up" and a "restore" button;
4. a button that sends an entry to a model on the phone and shows the raw answer.

## Prerequisites

- A Mac, for the iOS build.
- One iPhone and two Android phones, one of them several years old or low-end.
- An Apple developer account able to install on a device.
- A script that generates synthetic entries in English and French, plus a set of Arabic
  sample texts taken from a freely licensed source.

## Arabic in this spike

Nobody on the team reads Arabic. This spike therefore checks only what can be verified
mechanically: that the layout mirrors, that mixed-direction text is stored and displayed
without corruption, and that search matches. Whether writing in Arabic *feels* right
cannot be judged by us and is postponed until an Arabic speaker joins. A pass here means
"nothing found that rules Arabic out", not "Arabic works".

## Questions and criteria

Criteria are fixed before starting. "Judged by" names who decides when the criterion is
not a number.

### Q1. Does writing feel right?

Method: each team member writes three entries of at least 200 words on each platform, in
their own languages, using the keyboard and dictation. Repeat with the screen reader on
and with the largest system font. For right-to-left, switch the interface to Arabic and
paste sample text mixed with French and English.

| Criterion | Judged by |
| --- | --- |
| Autocorrect, suggestions, selection, copy and paste, and undo behave as in the platform's own notes app | Each writer, per platform |
| Dictation works in English and French | Each writer |
| Pasted text mixing Arabic with French or English is displayed in the right order, can be selected and edited, and is saved and reloaded unchanged | Observation, compared with the platform's notes app |
| Every screen mirrors when the interface is set to Arabic; nothing stays anchored to the left | Observation |
| A 5,000-word entry scrolls and edits without visible lag on the old Android phone | Observation |
| The editor is usable with VoiceOver and TalkBack, and at the largest font size | Each writer |

**Pass:** no writer reports a defect that would make them stop using the app. Every
defect found is listed, with whether a workaround exists.

### Q2. Does encrypted storage work as ADR-0005 assumes?

Method: an encrypted SQLite database with its key in the platform keystore, filled with
5,000 synthetic entries, with a full-text index.

| Criterion | Target |
| --- | --- |
| The database opens only with the key from the keystore | Yes, on both platforms |
| The database file copied off the device cannot be read | Yes |
| The database is absent from a device backup, or unusable when restored on another phone | Yes, on both platforms |
| Cold start to a visible list of entries, old Android phone | Under 2 seconds |
| Full-text search over 5,000 entries | Under 300 ms |
| Search finds words with and without accents in French | Yes |
| Search finds a word copied from an Arabic sample text, with and without its diacritics | Yes. Mechanical check only |
| A schema change migrates an existing encrypted database | Yes |
| A photo stored as a separately encrypted file opens, and is unreadable off the device | Yes |

**Pass:** all "yes" criteria met on both platforms. Timings are reported; missing a
timing target is a finding to weigh, not a failure of the option.

### Q3. Can the backup file of ADR-0006 work, and can it refresh on its own?

Method: write an encrypted file through the system's file picker to a local folder, to
iCloud Drive and to Google Drive. Restore it on the other platform.

| Criterion | Target |
| --- | --- |
| A backup written on Android restores on iPhone, and the reverse, with a photo | Yes |
| The file cannot be opened without the recovery code | Yes |
| A maintained Dart implementation of an existing, audited encrypted file format exists | Report which, or none |
| The recovery code can be saved to and read from the platform's password manager | Report per platform |
| The app can rewrite the file later without the person choosing the location again | Report per platform and destination |
| The app can rewrite it in the background, without being opened | Report per platform and destination |
| Time to back up 5,000 entries and 200 photos | Report |

**Pass:** the first two are met. The others are answers ADR-0006 asked for.

### Q4. Does a small model run on a phone?

Method: run one small language model on the device through an existing Flutter plugin,
and one model provided by the operating system if the phone has one. Ask it to return a
mood and three themes for a 150-word entry, as structured data. Quality is not judged
here; the [AI spike](ai-spike.md) does that.

| Criterion | Target |
| --- | --- |
| A plugin exists and works on both platforms without native code of our own | Report; note any native code written |
| Time to analyse one entry, recent phones | Under 10 seconds |
| Time to analyse one entry, old Android phone | Report, or "does not run" |
| Size added to the app, or size of the model download | Report |
| Memory used; whether the system kills the app | Report |
| Battery used by 20 analyses | Report |
| A small text classifier (not a language model) runs on the old phone | Under 1 second per entry |

**Pass:** a model runs on the two recent phones within the time target. The share of
phones that could run it is estimated from what was observed.

### Q5. Does the delivery tooling work for Dart?

Method: a GitHub Actions workflow on the spike directory.

| Criterion | Target |
| --- | --- |
| The workflow builds the Android app and the iOS app, unsigned, on hosted runners | Yes; report the duration of each |
| Formatting and static analysis run in the workflow | Yes |
| SonarQube analyses the Dart code and shows test coverage | Yes; report which edition, and whether it is free for a public repository |
| The quality gate can block a pull request | Yes |

**Pass:** both builds succeed and Dart is analysed. If SonarQube cannot do it, name the
alternative; ADR-0002 is not affected.

### Q6. How hard is it to start?

Each person keeps a short log: hours until the first screen ran on a phone, what blocked
them and for how long, which documentation helped.

**No criterion.** This sizes the onboarding of the next students.

## Not in scope

Interface design, state management, app structure, the backend, attestation, cloud AI,
notifications, health data. Each has its own decision later.

## What the result changes

| Outcome | Consequence |
| --- | --- |
| Q1 fails with no workaround | ADR-0002 is reopened; React Native and Kotlin Multiplatform are reconsidered |
| Q1: a right-to-left defect with no workaround | Same, since Arabic is planned; otherwise Arabic text entry is judged later, by Arabic speakers |
| Q2 fails on one platform | ADR-0005 is reopened; if no encrypted store works under Flutter, so is ADR-0002 |
| Q3: no refresh without the person acting | ADR-0006 stands with reminders; the case for a backup on our backend gets stronger and is recorded |
| Q4: no model runs acceptably | The on-device layer of ADR-0004 is the lexicon and, if it runs, the small classifier; AI analysis is cloud only |
| Q4: a model runs on recent phones only | Input to the ADR on where inference runs, with the share of phones covered |
| Q5: SonarQube lacks Dart support | Another tool is chosen in the code quality ADR |
