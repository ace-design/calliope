# ADR-0013: Localisation: languages, countries and text direction are separate

- **Status:** Proposed
- **Date:** 2026-12-06
- **Deciders:** Sébastien Mosser

## Context

Calliope ships first in Canada, in English and French. More countries and languages
follow soon, Arabic among the first, including for people in Canada. Nobody on the team
reads Arabic today.

"Language" hides several things that vary independently in this product:

- **the language of the interface,** which the person chooses;
- **the language of an entry,** which can differ from it and can change within a
  paragraph;
- **the country,** which determines the crisis resources, the law that applies, and
  where the app is offered;
- **the direction of text,** left-to-right or right-to-left, which belongs to a piece of
  text and not to the phone;
- **regional formats:** dates, numbers, the first day of the week.

Two kinds of text exist, with different owners. Ordinary interface text (buttons,
titles, settings) is written by the team. Text that guides or protects someone
(activities, the crisis response, the lexicons) is reviewed content, governed by
[ADR-0009](0009-curated-activity-catalogue-the-model-selects.md) and
[ADR-0010](0010-clinical-and-language-review-recorded-against-content-hashes.md).

A language carries safety weight here. Offering the interface in a language in which the
app cannot recognise a crisis or show the response would promise more than it delivers
([ADR-0004](0004-layered-safety-gate-and-designed-crisis-response.md)).

## Decision drivers

1. No language is offered in which the safety mechanism does not work.
2. Adding a language or a country is a known list of work, not a rewrite.
3. English and French are equal: neither is a degraded copy of the other.
4. Right-to-left costs nothing extra when Arabic arrives.
5. Translations are reviewed like code, by someone who speaks the language.
6. Standard tools, since the team is new to Flutter.

## Options considered

### A. Flutter's official localisation, with message files in the repository

Messages live in one file per language, in the standard format of the Flutter toolchain.
Typed accessors are generated, so a missing message is a compile error. Plurals and
variants use the ICU message syntax, which handles languages with several plural forms
such as Arabic. Documented by the Flutter project itself.

### B. A third-party localisation package

Several exist with more convenient syntax or with loading at run time. Each is one more
dependency maintained by a few people, and one more thing for newcomers to learn that
the official documentation does not cover.

### C. A translation platform as the source of truth

Messages are edited in a hosted service and pulled at build time. Valuable with many
languages and outside translators. For two languages and a small team it moves text out
of pull requests, where review happens, into a second system.

### D. English first, other languages later

The cheapest start. Hard-coded text, layouts that assume a direction and concatenated
sentences are costly to remove afterwards, and it contradicts the decision to launch in
both languages.

## Decision

We adopt option A, with the rules below.

### 1. Three settings, never derived from one another

| Setting | Chosen by | Initial value | Drives |
| --- | --- | --- | --- |
| Interface language | The person, in the app | The phone's language if enabled, otherwise asked at first launch | Interface text, activities, the crisis response, the reason given with a suggestion |
| Country | The person, in the app | The phone's region if enabled, otherwise asked | Crisis resources. Location is never used |
| Language of an entry | Detected per entry, on the device | | Which analysis applies, and whether AI features are available for that entry |

Regional formats follow the phone's own settings.

### 2. A language is enabled in two steps

| Level | What must exist in that language | What the person gets |
| --- | --- | --- |
| **Journal** | Interface text; the crisis response, reviewed; the detection lexicon, reviewed; a language owner | The interface in that language, the journal, and the safety floor |
| **AI** | Everything above; the catalogue, reviewed; the gate's evaluation passed (ADR-0004); the output check validated | Analysis and suggestions |

- A language is not offered for the interface below the journal level.
- AI features require the AI level for both the entry's language and the interface
  language, since the entry is analysed in one and the reason is written in the other.
- An entry in a language that is not enabled, or that mixes languages when mixed entries
  have not passed evaluation, gets the journal and "Get help now", and no AI output.
- The lexicons of every enabled language run on every entry, whatever language was
  detected. Detection decides what is switched on, never what protection is switched off.

### 3. A country is enabled when

Its crisis resources have been verified and dated; the law that applies there has been
looked at; at least one of its languages is enabled; and the app is offered in its store.
Someone whose country is not enabled sees a general message to contact local emergency
services, and can choose another country.

### 4. Every language has an owner

A language owner is a named person who speaks it natively and reviews every change to
its interface text. A language without an owner is not enabled, and no text is written
in it, with or without AI assistance. This is the current state of Arabic.

AI may draft a translation. The owner reviews it before it is merged.

### 5. English and French are at parity

A release does not offer a feature, a screen or a piece of content in one and not in
the other. The pipeline fails when a message exists in one enabled language and not in
another, or when their placeholders differ. There is no silent fallback to English.

Both are written for Canada first. A regional variant is added when a country needs
different words, not before.

### 6. How interface text is written

- No text that a person reads is written in the code. Every message has a key and a
  description that tells a translator where it appears and what it is for.
- A sentence is one message. Sentences are never assembled from fragments, since word
  order differs between languages.
- Plurals, and wording that varies with a value, use the message syntax, not conditions
  in code.
- Dates, times and numbers are formatted by the localisation library, never by hand.
- The English file is the template. English is also the language of the code, its
  comments, the ADRs and the commit messages.

### 7. Direction

- Layouts are written in terms of start and end, never left and right. An analyser rule
  rejects the left and right forms.
- The direction of an entry's text comes from the text itself, paragraph by paragraph,
  not from the interface language: an entry in Arabic is laid out right-to-left inside a
  French interface.
- Text is displayed with the system's fonts, which cover every script the phone
  supports.
- Icons that imply a direction are mirrored; those that do not are left alone.

### 8. Testing without speaking the language

Two artificial languages are generated from the English file and are available in
development and internal builds only:

- a **stretched** one, with accented and lengthened text, which exposes truncation,
  hard-coded text and concatenation;
- a **mirrored** one, right-to-left, which exposes layouts that assume a direction.

Screens are captured in both by automated tests. This verifies that the app is ready for
a right-to-left language. It does not verify that Arabic reads well, which only Arabic
speakers can do.

### 9. Reviewed content is localised by its own rules

Activities, crisis content and lexicons are not interface messages. They live with the
content, each language has its own hash, and a native speaker's review record is
required (ADR-0009, ADR-0010). The same person may be the language owner.

### 10. Store pages

The store description and the "what's new" text exist in every enabled language, are
written by the team and reviewed by the language owner, and say nothing about wellbeing
that the app's reviewed content does not support.

## Consequences

- **Positive:** adding a language is a checklist with two levels, each with a visible
  result.
- **Positive:** nobody can be offered an interface in a language in which the crisis
  response does not exist.
- **Positive:** Arabic can be prepared mechanically now, and enabled when people who
  speak it have joined.
- **Positive:** missing translations are caught by the compiler and the pipeline, not by
  a user.
- **Negative:** the bar for a new interface language is high. A volunteer's translation
  of the buttons is not enough; the crisis response and the lexicon need clinical and
  native review first.
- **Negative:** parity means a feature waits for its French or its English. With one
  language owner away, releases stall.
- **Negative:** people who write in a language that is not enabled, or who mix
  languages, get fewer features, and the app has to explain why without sounding like a
  reproach.
- **Negative:** detecting the language of a short or mixed entry is unreliable. The
  rule that every lexicon always runs limits the consequence for safety, not for
  features.
- **Negative:** every message needs a description, and every layout the directional
  form. This is slower at first for people new to Flutter.
- **Negative:** the artificial languages catch layout faults, and give false comfort
  about wording, tone and culture.
- **Follow-up:**
  - name the language owners for English and French;
  - recruit Arabic-speaking contributors, at least two, and a reviewer;
  - the wording shown when AI features are unavailable for an entry;
  - legal requirements on language where the app is offered, in particular Quebec's, as
    part of the regulatory work;
  - a translation platform, to be reconsidered when a third language or outside
    translators arrive;
  - calendars other than the Gregorian one.

## Validation

The Flutter spike checks mirroring and mixed-direction text mechanically. The AI spike
reports results per language and for mixed entries, which decides what rule 2 allows at
launch. Before the first release, a team member uses the whole app in French only, and
another in the mirrored language, and reports every English or misplaced element.

Revisit when the third language is added, which will show whether the two levels and
the owner rule are workable, or too heavy.
