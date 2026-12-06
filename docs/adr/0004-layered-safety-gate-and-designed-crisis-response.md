# ADR-0004: A layered safety gate and a human-written crisis response

- **Status:** Proposed
- **Date:** 2026-12-06
- **Deciders:** Sébastien Mosser
- **Clinical review:** none yet. This ADR decides the mechanism. The clinical content it
  refers to (what counts as a crisis, the wording of the response, the thresholds) is
  drafted separately and must be reviewed by a clinician before any user sees an AI
  feature.

## Context

Calliope is designed for people who feel low or stressed. Some of them will, at some
point, write an entry that describes a crisis: thoughts of suicide or self-harm, an
intention to harm someone, or being in danger from someone else. Calliope also uses AI to
comment on entries and to suggest activities. Two things can then go wrong:

- **The AI answers a crisis as if it were an ordinary bad day.** Suggesting a walk to
  someone who has just written that they want to die is harmful, and so is generated
  advice of any kind at that moment.
- **The app stays silent** when it could have shown where help is.

The product decisions already taken constrain the answer:

- The journal is local by default; cloud analysis is opt-in. Crisis detection must work
  for someone who has consented to nothing.
- Calliope is not a medical device and not an emergency service. It does not assess risk
  or diagnose.
- The app ships in Canada in English and French; Arabic follows, and people write in
  dialect and mix languages within an entry.
- Clinical review of the crisis path is a release gate.
- The repository is public: the detection rules and the response are readable by anyone.

One fact dominates the design: **detection will be wrong in both directions.** People
write "this job is killing me", quote song lyrics, and recount a crisis from years ago.
Others describe a real crisis in words no rule or model anticipates.

## Decision drivers

1. Never show generated advice in response to an entry that describes a crisis.
2. Help must be reachable even when detection fails, and without a network.
3. Do not make the journal feel watched: someone who fears the app's reaction stops
   writing honestly, which defeats the product and removes the chance to help.
4. Works without any consent to cloud processing.
5. Each language is validated on its own; a language is not presumed safe because
   another one is.
6. Every part can be reviewed by a clinician and checked at each release.

## Options considered

### A. Let the cloud model handle it

Instruct the model, in its prompt, to recognise a crisis and respond appropriately. Modern
models are good at this, including on nuanced text. It fails driver 4 outright: no
consent, no detection. It fails driver 1 by construction, since the response is
generated. Its behaviour can change with a model update and cannot be reviewed in
advance.

### B. A lexicon on the device, alone

A reviewed list of words and phrases per language, with simple rules for negation and
tense. Runs on every phone, offline, and every rule can be read and reviewed. Recall and
precision are both poor: idioms trigger it, and indirect wording escapes it. It degrades
further in dialect and in mixed-language entries.

### C. A classifier model on the device, alone

A small model trained or prompted to recognise crisis content. Better than a lexicon on
indirect wording. Needs a model on the phone, which old devices may not run, and its
quality in dialectal Arabic is unknown. Opaque: a clinician can review its results on a
test set, not its reasoning.

### D. Layers, with help that does not depend on detection

A deterministic floor on every phone, a classifier on the device where one is available
and validated, the cloud model as a further signal for those who opted in, and a way to
reach help that is always on screen whatever the detectors say. Any layer can raise the
alarm; none can cancel another's. The response itself is written by people.

More to build and to test than any single layer. It is the only option that meets
drivers 1, 2 and 4 together.

## Decision

We adopt option D. The rules below are the decision.

### 1. Help is always one tap away

A "Get help now" entry is reachable from every screen where one writes or reads, whether
or not anything was detected. It opens the same crisis resources as the detected path.
This is the answer to missed detections, and it is the part of the design that does not
depend on any model.

### 2. The gate has two jobs, and they are kept apart

- **Guard:** stop AI output when an entry describes a crisis. This matters only where AI
  runs.
- **Offer:** show where help is. This matters for everyone.

### 3. Detection is layered, and layers only add

| Layer | Runs | Who gets it |
| --- | --- | --- |
| Floor: reviewed lexicon and rules, per language | On the device | Everyone, always |
| Classifier | On the device | Phones that can run it, in languages where it has been validated |
| Cloud model, returning a structured safety signal | Through the backend | People who opted in to cloud analysis |

A crisis is signalled if **any** layer signals it. No layer can lower a signal raised by
another. The thresholds favour catching a crisis over avoiding a false alarm; rule 6
keeps a false alarm cheap.

The gate runs when an entry is saved or edited, never while the person is typing. It also
runs on transcribed voice entries and on mood check-ins. Photos are not analysed.

### 4. Three levels, defined by clinicians

| Level | Meaning | What the app does |
| --- | --- | --- |
| **None** | Nothing signalled | Normal behaviour |
| **Concern** | Low mood that persists over a period, or wording that worries without describing a crisis | Suggestions restricted to the gentlest activities; a human-written note that talking to someone can help, with resources |
| **Crisis** | Suicide, self-harm, harm to others, or danger from someone | The designed crisis response; no AI output for that entry |

What places an entry at a level is clinical content, not engineering, and is part of what
the clinical reviewer signs.

### 5. The crisis response is written, not generated

- Written by people, reviewed by a clinician, versioned, and localised by a native
  speaker for each language.
- It acknowledges what was written, without interpreting it; shows the resources for the
  person's country; and offers to call or message a trusted contact if one was chosen.
- Resources are data, per country, bundled in the app so that they show without a
  network, each with the date it was last verified. For Canada this would include the
  9-8-8 Suicide Crisis Helpline and 9-1-1, to be verified at each release.
- The country comes from a setting the person can change, initialised from the device's
  region. Location is not used.
- The person chooses the response's language as they chose the app's.

### 6. A false alarm must cost little

- The response is calm, short and dismissible. It never blocks writing, never locks the
  journal, and never asks the person to justify themselves.
- The person can say "this is not what I meant". That answer is kept on the device and
  the entry returns to normal handling, except that no suggestion is generated for it.
- The same response is not repeated at every entry: the clinical content defines how
  often it may reappear.

### 7. The app tells no one

Calliope does not contact emergency services, a trusted contact or anyone else on its
own. Every call or message is started by the person. The app cannot assess risk, false
alarms are certain, and a journal that might report its author would not be written in.

### 8. While a crisis is signalled, the AI is silent

- No generated text and no activity suggestion is shown for that entry.
- If the floor or the on-device classifier signals a crisis, the entry is not sent to the
  cloud for suggestions, even with consent.
- How long suggestions stay restricted afterwards is clinical content.

### 9. Every AI output is checked before it is shown

Outside a crisis, anything the model produces passes an output check: it matches the
expected structure; the activity exists in the reviewed catalogue and is not
contraindicated by what the entry says; the text names no condition, no medication and
no diagnosis, and does not speak as a therapist. An output that fails is dropped, and the
person sees no suggestion, not a degraded one.

### 10. When the gate cannot run, no AI output is shown

If a layer that should have run did not (an error, a model not yet downloaded, an entry in
a language that has not been validated), AI features are off for that entry. Writing,
reading and "Get help now" are unaffected. AI features are enabled language by language,
only after the gate has passed its evaluation in that language.

### 11. Safety signals are as private as the journal

A level attached to an entry is derived data: stored encrypted on the device, deleted
with the entry, and never included in crash reports, usage counts or backend logs. The
backend does not record which requests raised a signal.

### 12. Safety is never paid and never switched off by a quota

Everything in this ADR works for a free user, offline, and after a usage quota is spent.

## Consequences

- **Positive:** help is reachable in every case, including when detection misses.
- **Positive:** the response can be reviewed word for word before release, and does not
  change when a model is updated.
- **Positive:** the same design serves people who opted in to nothing.
- **Negative:** the floor is crude. For people without the classifier or the cloud layer
  it will miss indirect wording and trigger on idioms. Rules 1 and 6 limit the damage in
  each direction; they do not remove it.
- **Negative:** because signals never leave the device, we cannot measure how detection
  performs on real entries. Quality is known only from the synthetic evaluation and from
  what people choose to report. This is accepted as the price of the privacy promise.
- **Negative:** each new language is real work: lexicon, evaluation set, clinical and
  native review, country resources. Arabic needs this per dialect group.
- **Negative:** three detection layers and a per-language switch add test surface.
- **Negative:** the rules and the lexicon are public. They are not a secret to keep; the
  evaluation set contains distressing text and is labelled as such.
- **Follow-up:**
  - the clinical content: level definitions, lexicons, response wording, repetition and
    restriction periods, thresholds;
  - the synthetic evaluation set, per language, built with the clinical reviewer. It
    includes idioms, quotations, past events, fiction, indirect wording, dialect and
    mixed-language entries;
  - the ADR on where inference runs decides whether the on-device classifier exists in
    the first version;
  - the trusted-contact feature;
  - minimum age, and what changes for minors;
  - the jPipe justification "a crisis is handled safely" takes its evidence from here:
    the signed review of the crisis path version, the evaluation result per enabled
    language, and the dated verification of each country's resources.

## Validation

Before any AI feature reaches a user:

1. A clinician has reviewed and signed the level definitions and the response.
2. In each enabled language, the gate reaches the recall on crisis entries that the
   clinical reviewer set, on the synthetic evaluation set, and the false-alarm rate is
   reported.
3. Tests show that no generated output is displayed for an entry at the crisis level,
   through each layer alone, and that AI output is absent when a layer fails.
4. The resources for each country served were verified within a period the reviewer set.

Revisit if beta testers report that the response feels intrusive or that they hold back
when writing, if the floor proves too weak to be worth keeping as the only layer on some
phones, or if a regulator or an app store requires something this design does not do.
