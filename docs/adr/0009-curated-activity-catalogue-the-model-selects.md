# ADR-0009: A curated activity catalogue; the model selects, it does not invent

- **Status:** Accepted
- **Date:** 2026-12-06
- **Deciders:** Sébastien Mosser
- **Clinical review:** none yet. This ADR decides how the catalogue is built, stored and
  used. Its content is drafted separately and is not shown to any user before a clinician
  has reviewed it.

## Context

Calliope proposes activities that may help someone feel better. It is designed for people
who feel low or stressed, so a bad suggestion is not a minor defect: telling someone with
an eating problem to skip a meal, or someone in conflict with their family to call home,
can hurt.

Decisions already taken frame this one:

- clinical review is a release gate, and the claim "the activities are reviewed" is
  justified at each release
  ([ADR-0008](0008-jpipe-justifications-for-the-claims-calliope-makes.md)), which requires
  a catalogue with a version and a content hash;
- while a crisis is signalled no suggestion is made, and at the "concern" level only the
  gentlest ones ([ADR-0004](0004-layered-safety-gate-and-designed-crisis-response.md));
- the app works offline and without consent to cloud processing;
- it ships in English and French, later in Arabic;
- content is written by the team, assisted by AI, and changes more often than code.

## Decision drivers

1. Every activity a person can be shown has been read and approved by a clinician.
2. An activity is never suggested where the entry rules it out.
3. Suggestions feel personal, not picked at random from a list.
4. The app can learn what helps each person, across versions.
5. Content can be reviewed, translated and changed by people who do not write code.
6. Usable without a model and without a network.

## Options considered

### A. The model writes the suggestion freely

Most personal and most varied, with no content to maintain. Nothing can be reviewed in
advance, the output changes with the model, and no claim can be made about what the app
may suggest. Incompatible with driver 1.

### B. A curated catalogue, and the model only picks an item

Everything shown was written and reviewed. Fully predictable. The suggestion arrives
without a reason tied to what the person wrote, which loses most of the value of reading
the journal.

### C. A curated catalogue; the model picks an item and writes the reason

The activity itself is fixed, reviewed text. The model chooses which one and writes one
or two sentences linking it to the entry. Only that reason is generated, and it is
checked before it is shown. Personal where it matters, reviewed where it must be.

### D. A catalogue licensed from an existing instrument or programme

Established lists of activities exist in the clinical literature. They bring authority,
and also licence terms, wording made for a clinical setting, and little control over
translation. Useful as a source for our authors, within what their licences allow.

## Decision

We adopt option C.

### 1. What the model may and may not do

- The model receives the entry, the catalogue's identifiers and descriptions, and returns
  **an activity identifier and a reason**. It never returns activity text.
- An identifier that is not in the shipped catalogue is rejected, and no suggestion is
  shown.
- The reason is the only generated text. It refers to what the entry says, invents
  nothing, and passes the output check of ADR-0004.
- The activity's own text is displayed as written, in the person's language, never
  rephrased by the model.

### 2. What an activity is

One activity is one record with:

| Field | Purpose |
| --- | --- |
| Identifier | Stable for ever, never reused. Outcomes are attached to it |
| Category | Movement, time outdoors, social contact, rest and sleep, creative activity, mindfulness and breathing, small accomplishments, kindness |
| Title and description, per language | What the person reads |
| Duration and effort | Used to favour small activities |
| What it needs | Indoors or outdoors, alone or with someone, equipment, cost |
| Gentle | Whether it may be suggested at the "concern" level |
| Contraindications | Situations in which it must not be suggested, as tags from a fixed list, with a note. Required: an activity with none says so explicitly |
| Basis | The published evidence its category rests on, as a reference |

An activity carries no "reviewed" flag. Whether it was reviewed is established by a
review record naming its content hash, not by what the file says about itself.

### 3. Contraindications are a shared vocabulary

The tags are a short fixed list defined with the clinical reviewer, for example an
injury or limited mobility, concerns about eating, a conflict with the person involved,
no money to spare, a bereavement. The analysis of an entry reports which of these
situations it sees, using the same list. The selection excludes every activity carrying
a matching tag **after** the model has answered, in code, so the exclusion does not
depend on the model following an instruction.

When the analysis is unsure, only activities that are gentle and carry no
contraindication are eligible.

### 4. Small, and for everyone

- The catalogue starts small, a few dozen activities, each one reviewed. Breadth comes
  later.
- Most activities take a few minutes and little energy.
- Every category has at least one activity that costs nothing, needs no equipment, and
  is possible with limited mobility.
- Wording promises nothing: an activity "may help", it does not "work".
- Activities are written for the cultures of the people served, not translated word for
  word. A native speaker reviews each language.

### 5. Stored as data, in the repository

- The catalogue lives in `content/catalogue/`, one text file per activity, in a format
  that non-developers can read and that shows clear differences in a pull request.
- A schema defines the fields. The pipeline validates every file against it.
- Drafts live in `content/catalogue-drafts/` and are never shipped. Moving a file into the
  catalogue is the act that makes it subject to the release gate.
- Each activity has a content hash, computed over its fields in a fixed order, and one
  hash per language for its translated text. The catalogue as a whole has a version and
  a manifest listing them.
- A review record lists the hashes it approves. Changing one activity invalidates the
  approval of that activity only, not of the whole catalogue.

### 6. Shipped inside the app

- The catalogue is bundled with each app release, which records the catalogue's version
  and manifest. It works offline, and what ships is what the release gate examined.
- Every suggestion stored on the device records the activity identifier and the
  catalogue version it came from.
- A retired activity keeps its identifier and remains readable in a person's history; it
  is no longer suggested.
- Withdrawing an activity means releasing the app. Updating content without an app
  release is not part of the first version.

### 7. Usable without a model

The catalogue can be browsed by category by anyone, whatever they consented to. Whether
the app also selects an activity without a model, from the mood check-in and simple
rules, is decided with the question of where inference runs.

### 8. How it is written

The team drafts activities, with AI assistance, from published evidence on behavioural
activation, physical activity, social contact, sleep and time outdoors. Text is not
copied from proprietary instruments. A draft becomes an activity through a pull request,
schema validation, clinical review, and review of each language. The same mechanism,
with its own directory and records, is used for the crisis content of ADR-0004.

## Consequences

- **Positive:** the app can state exactly what it may suggest, and a clinician can read
  all of it.
- **Positive:** a model update cannot change what activities exist or how they are
  worded.
- **Positive:** stable identifiers let the app learn what helps each person across
  versions of the app and of the catalogue.
- **Positive:** exclusions are enforced in code, with a list the clinician controls.
- **Negative:** suggestions are limited to what was written. Someone whose situation the
  catalogue did not foresee gets a generic activity or none.
- **Negative:** every wording change, however small, needs a new review record for that
  activity. The review process must make small re-reviews quick, or the content will
  stop improving.
- **Negative:** writing, reviewing and translating content is continuing work, larger
  than the code that uses it.
- **Negative:** a harmful activity discovered after release stays on phones until the
  next app release is published and installed.
- **Negative:** the tag list is coarse. A situation that fits no tag is not excluded;
  the reason check and the gentle fallback are the remaining protections.
- **Negative:** sending the catalogue's descriptions with every request adds to the cost
  of each cloud call, and grows with the catalogue.
- **Follow-up:**
  - the file format and the schema, with the first drafts;
  - the tag list, with the clinical reviewer;
  - the clinical review process ADR: what a record contains, and how a small change is
    re-reviewed;
  - the licence of the content, which need not be the licence of the code;
  - content updates without an app release, including a fast way to withdraw an
    activity, to be reconsidered after the beta;
  - the language in which the clinician reviews, the others being reviewed against it.

## Validation

The AI spike uses a draft catalogue in this form and measures whether models choose
sensibly from it and respect exclusions. Before the first release, tests show that an
unknown identifier, an excluded activity and a suggestion during a crisis are each
refused, and the justification of ADR-0008 fails when an activity is edited after its
review.

Revisit if beta testers find the suggestions repetitive or beside the point, which would
argue for a larger catalogue before arguing for free generation, or if the cost of
re-reviewing changes blocks the content from improving.
