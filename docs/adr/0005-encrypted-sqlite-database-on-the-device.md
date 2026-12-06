# ADR-0005: An encrypted SQLite database on the device

- **Status:** Accepted
- **Date:** 2026-12-06
- **Deciders:** Sébastien Mosser

## Context

The journal lives on the phone. The store holds entries, their photos and voice
recordings, mood check-ins, everything the app derives from them (moods, themes,
insights, safety signals), suggestions and their outcomes, and consent records. All of it
is as sensitive as the journal text.

The app must search entries in English, French and later Arabic, browse them by date,
delete an entry together with what was derived from it, and export everything in an open
format. The team is new to mobile development; most students know SQL.

### What we protect against

| Situation | Covered by this ADR? |
| --- | --- |
| The phone is lost or stolen while locked | Yes |
| Someone holds the unlocked phone | By the app lock, which is access control, not encryption |
| The journal ends up in a device backup or on another machine | Yes |
| Another app, or a file browser on a computer, reads the app's files | Yes |
| The phone is compromised by malware or rooted while the app is unlocked | No |
| The person is forced to unlock the app | No |

## Decision drivers

1. The journal is unreadable outside the app, on this device.
2. Search and queries keep working on encrypted data.
3. Deleting is reliable, derived data included.
4. As little cryptographic code of our own as possible.
5. A technology the team can learn, test and review.
6. A maintained ecosystem, on both platforms.

## Options considered

### A. Plain SQLite, relying on the operating system's file encryption

iOS and Android both encrypt app files with keys tied to the device lock. Nothing to
build, and search works. But the database is readable wherever the file travels: device
backups, a transfer to a new phone, a debugging tool. On a phone without a screen lock,
or a rooted one, the protection is weak. The decision "nothing leaves the phone unless
you turn it on" would rest on settings of the operating system that we do not control.

### B. SQLite with whole-database encryption

The database file is encrypted page by page by the SQLite library itself (SQLCipher, or
SQLite3 Multiple Ciphers). The key is random, generated on the device and held in the
platform keystore. The file is unreadable without that key, wherever it goes. Queries,
indexes and full-text search work unchanged, since encryption sits below them. Mature and
widely used, with maintained Flutter bindings and typed query layers on top.

### C. Encrypting each field in the application

Entry text is encrypted before it is written to a plain database. Full-text search and
most queries stop working, or need a second, plaintext index that defeats the purpose.
Dates, tags and structure stay visible. It puts the most cryptographic code in our hands.

### D. An object database (Isar, Hive, ObjectBox)

Simple to start with from Dart. Encryption support varies, relational queries and
integrity constraints are weaker, full-text search in several languages is less mature,
and the long-term maintenance of some of them has been uncertain. SQL skills do not
transfer.

## Decision

We store all journal data in one SQLite database encrypted as a whole (option B), on top
of the operating system's own file encryption.

1. **The key is random, 256 bits, generated on first launch,** and stored in the iOS
   Keychain or the Android Keystore, marked as bound to this device. It is never derived
   from a code the person chooses, never leaves the device, and is not included in
   device backups.
2. **The database is excluded from the operating system's backups** and device-to-device
   transfers. Without its key it would be useless there, and with it the journal would
   leave the phone without consent. Moving to a new phone goes through Calliope's own
   backup ([ADR-0006](0006-encrypted-backup-file-owned-by-the-person.md)).
3. **Photos and recordings are stored as separate files,** each encrypted with its own
   key, using authenticated encryption from a vetted library. Those keys are kept in the
   database. Deleting the entry deletes the file and its key.
4. **Derived data lives in the same database,** linked to its source entries by foreign
   keys, so that deleting an entry removes what was inferred from it.
5. **Search uses SQLite's full-text index,** inside the encrypted database.
6. **The app lock (biometrics or code) is separate from encryption.** It controls who
   sees the screen; it is not what protects the file.
7. **"Delete everything" destroys the key,** then the files. Without the key, any remnant
   on the storage is unreadable.
8. **Journal content exists in clear only in memory and in the encrypted store.** Not in
   logs, temporary files, notifications, the app switcher's preview, or crash reports.
9. **We write no cryptography.** Algorithms, modes and key storage come from the database
   library, the platform and one vetted library.

A typed query layer over SQLite gives compile-time checked queries and versioned schema
migrations. The specific packages are chosen in the Flutter spike of
[ADR-0002](0002-flutter-as-app-framework.md) and recorded in the ADR on app structure.

## Consequences

- **Positive:** the journal file is unreadable off the device, whatever the phone's
  settings, and search needs no compromise.
- **Positive:** one store, one transaction model, one place where deletion is enforced.
- **Positive:** SQL is known to the team, and the schema is reviewable.
- **Negative:** if the keystore entry is lost (some factory resets, restoring the app to
  another phone, rare platform faults), the database is unrecoverable. The backup of
  ADR-0006 is the only remedy, which makes that feature part of the first version.
- **Negative:** a native library to build and keep up to date on both platforms.
- **Negative:** schema migrations run on data we can never look at; they need tests on
  realistic synthetic databases for every past version.
- **Negative:** full-text search in Arabic, in dialect and without stemming, will be
  basic. To be measured.
- **Negative:** while the app is unlocked, content is in memory in clear. Accepted.
- **Follow-up:** the export format (open and readable, so unencrypted by nature, with a
  warning to the person); the encryption declaration the app stores require; hiding
  content in the app switcher; a test that no journal text reaches logs.

## Validation

The Flutter spike shows, on one Android and one iOS device: the database opens only with
the keystore key; the file copied off the device is unreadable; search works in English,
French and Arabic; opening and searching a journal of several thousand entries stays
fast. This ADR also supplies evidence for the jPipe claim "the journal is encrypted at
rest".

Revisit if the encrypted database proves unreliable on one platform, or if a stronger
threat model (protection on a compromised phone) becomes a requirement.
