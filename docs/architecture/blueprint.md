# Calliope: architecture blueprint

- **Status:** first draft, 2026-12-06
- **Scope:** the architecture as currently understood. Decisions are recorded in
  [docs/adr/](../adr/README.md). Where this document says *open*, no decision exists yet,
  and what is written is a working hypothesis.

## 1. Purpose

Calliope lets a person journal moments of their life on their phone. It analyses the
journal with AI and proposes activities the person can do to feel better. The loop is:

```mermaid
flowchart LR
    W[Write a moment] --> U[Understand: mood, themes, patterns]
    U --> S[Suggest an activity]
    S --> D[Do it, or not]
    D --> R[Report how it went]
    R --> U
    D --> W
```

The last arrow back into *Understand* is what separates Calliope from a journal with a
chatbot attached: the app learns which activities help this person.

## 2. What the product is and is not

| Calliope is | Calliope is not |
| --- | --- |
| A private journal that works offline | A social network |
| A wellbeing companion that suggests everyday activities | A medical device, a diagnosis tool or a therapist |
| An observer of patterns the person can inspect and correct | An authority on how the person feels |

This boundary is architectural, not only a matter of wording: it determines the
regulatory regime, what the AI is allowed to say, and what app stores will accept.

### Product decisions the architecture rests on

Taken on 2026-12-06 and detailed in the
[brainstorm](../product/brainstorm.md#decisions-from-the-session-of-2026-12-06):

- Designed for people who feel low or stressed; safety is part of the first version.
- Local by default; cloud analysis and backup are opt-in, per purpose, revocable.
- Free closed beta with per-user quotas; later a free journal and a paid cloud AI.
- Canada, English and French first; Arabic early. Every screen supports right-to-left.
- Clinical review of the catalogue and the crisis path is a release gate.
- Not a research instrument for the beta; opt-in studies later.
- A small team of students without mobile experience, working with an AI assistant.
- For people aged 14 and over: teenagers are among the intended users, children are not.
- The university is the intended publisher.

## 3. Quality attributes, in priority order

1. **Privacy.** The journal stays under the person's control. Nothing leaves the device
   without consent that is specific and revocable.
2. **Safety.** AI output does not harm. Entries that describe a crisis get a designed
   response, not a generated one.
3. **Trust and transparency.** Every insight and suggestion can show what it is based on.
   The person can correct or delete anything the app has inferred.
4. **Availability of the core.** Writing, reading and searching work with no network and
   no AI.
5. **Cost control.** AI cost per active user is bounded and known.
6. **Changeability.** The AI provider and model can be replaced without touching the
   domain or the interface.
7. **Readability.** The team is small, changes every year and reviews code written with
   an AI assistant. Code that a newcomer cannot review is a defect, whoever wrote it.

When two of these conflict, the higher one wins. That ordering is itself a decision and
should be challenged now if it is wrong.

## 4. System context

```mermaid
flowchart TB
    P((Person))
    subgraph Phone
        A[Calliope app]
        K[(Platform keystore)]
        H[(Health data: HealthKit / Health Connect)]
        N[Notifications]
    end
    subgraph Optional services
        B[Calliope backend]
        L[AI model provider]
        C[(Storage chosen by the person)]
    end
    P --> A
    A --- K
    A -. opt-in .- H
    A --- N
    A -. consent .-> B
    B --> L
    A -. opt-in, encrypted file .-> C
```

The backend and the model provider are needed as soon as someone opts in to cloud
analysis; their technology is open. The app must remain useful if none of the optional
services is reachable or consented to. The backend meters usage per user from the first
day: the beta needs quotas, and the later subscription needs the same measure. If a cloud model is used, the app never calls the provider directly: an API key
shipped inside a mobile app can be extracted, so calls go through a backend that
authenticates the user, enforces quotas and holds the key.

## 5. Logical architecture

The app is layered so that the interface, the domain and the outside world can each
change alone. Dependencies point inwards: the domain knows nothing of Flutter, the
database or the AI provider.

```mermaid
flowchart TB
    subgraph Presentation
        UI[Screens and widgets]
        ST[State holders]
    end
    subgraph Domain
        J[Journal]
        I[Insights]
        AC[Activities]
        SA[Safety]
        CO[Consent]
    end
    subgraph Ports
        PR[JournalRepository]
        PA[AnalysisEngine]
        PS[SuggestionEngine]
        PH[SignalsSource]
        PY[SyncGateway]
    end
    subgraph Adapters
        DB[(Encrypted local database)]
        OD[On-device model]
        CL[Cloud model via backend]
        HK[Health and device signals]
        SY[Sync / backup]
    end
    UI --> ST --> Domain
    Domain --> Ports
    PR --> DB
    PA --> OD
    PA --> CL
    PS --> OD
    PS --> CL
    PH --> HK
    PY --> SY
```

### Domain modules

| Module | Responsibility |
| --- | --- |
| **Journal** | Entries, their media, tags, mood check-ins. Create, edit, search, export, delete. No dependency on AI. |
| **Insights** | What the app has inferred: mood per entry, themes, recurring patterns, summaries. Each insight keeps a link to the entries it comes from. |
| **Activities** | The catalogue of activities, the suggestions made, and their outcome (accepted, done, skipped, how the person felt afterwards). |
| **Safety** | Detects entries that need a designed response and decides what the AI may and may not produce. Sits in front of every AI output shown to the person. |
| **Consent** | What the person has agreed to, per purpose (cloud analysis, backup, health data, and later research studies). Each purpose is granted and revoked alone. Every port that moves data checks it. |

### Ports that matter most

- **`AnalysisEngine`** and **`SuggestionEngine`** are the seam for quality attribute 6.
  On-device, cloud and "no AI" are three adapters behind the same interface. This keeps
  the largest open decision from blocking the rest of the design.
- **`JournalRepository`** hides the database and its encryption.

## 6. Data

### Core entities (first cut)

```mermaid
erDiagram
    ENTRY ||--o{ ATTACHMENT : has
    ENTRY ||--o| MOOD_CHECKIN : "may carry"
    ENTRY ||--o{ INSIGHT_SOURCE : "is evidence for"
    INSIGHT ||--o{ INSIGHT_SOURCE : "is based on"
    INSIGHT ||--o{ SUGGESTION : motivates
    ACTIVITY ||--o{ SUGGESTION : "is proposed as"
    SUGGESTION ||--o| OUTCOME : "results in"
    CONSENT_RECORD }o--|| PURPOSE : covers
```

- **Entry:** text, timestamp, optional location, weather, tags, attachments.
- **Insight:** a derived statement with a kind (mood, theme, pattern, summary), a
  confidence, the model and version that produced it, and its source entries.
- **Activity:** a catalogue item with a stable identifier, a category, effort, duration,
  context needed (outdoors, with others, at home), contraindication tags and a content
  hash. It is data shipped with the app, not a row the app creates (ADR-0009).
- **Suggestion / Outcome:** one proposal of an activity at a moment, and what happened.

### Data classification

| Class | Examples | Rule |
| --- | --- | --- |
| Journal content | Entry text, photos, voice | Encrypted at rest, key in the platform keystore. Leaves the device only under explicit consent. |
| Derived data | Mood scores, themes, insights | Same sensitivity as the journal: it reveals the same things. Deleted when its sources are deleted. |
| Behavioural data | Suggestions accepted, activities done | On the device by default. |
| Operational data | Crash reports, usage counts | Never contains journal or derived content. |

Derived data is the class that gets forgotten: a mood history is as revealing as the text
it came from.

### Storage, backup and identity

- **On the device:** one SQLite database encrypted as a whole, its key in the platform
  keystore and bound to the device; media in separately encrypted files. Excluded from
  the operating system's backups (ADR-0005).
- **Backup:** opt-in, one encrypted file that the person stores where they choose,
  protected by a recovery code that only they hold. No server of ours holds a journal.
  No sync between devices (ADR-0006).
- **Identity:** none for the journal. Opting in to cloud analysis creates a pseudonymous
  credential, which lets the backend enforce quotas without knowing who is writing
  (ADR-0007).

## 7. The AI pipeline

```mermaid
flowchart LR
    E[New or edited entry] --> SG{Safety gate}
    SG -- crisis signals --> CR[Designed crisis response<br/>no generated advice]
    SG -- ok --> AN[Analysis<br/>mood, themes, entities]
    AN --> PT[Pattern detection<br/>across entries and signals]
    PT --> RK[Select and rank activities<br/>from the catalogue]
    RK --> OG{Output check}
    OG --> SH[Show suggestion with its reason]
    SH --> FB[Outcome feedback]
    FB --> RK
```

Design positions taken in this draft, each to be confirmed by an ADR:

- **Suggestions come from a curated catalogue; the model selects and personalises, it
  does not invent.** A catalogue can be reviewed against evidence (behavioural
  activation, physical activity, social contact, sleep hygiene, time outdoors) and
  checked for safety. Free generation cannot.
- **The safety gate runs before and after the model,** and does not rely on the model
  alone. The crisis response is written and reviewed by people, and localised, including
  the helplines shown.
- **The model output is structured** (mood, themes, chosen activity, reason, source
  entries), validated against a schema, and never shown raw.
- **Analysis is incremental.** A new entry is analysed alone; pattern detection works on
  stored insights and summaries, not by resending the whole journal. This bounds cost and
  the amount of text that leaves the device.
- **The AI never speaks in the first person as a therapist,** makes no diagnosis, and
  names no condition.
- **Help does not depend on detection.** A "Get help now" entry is always on screen, since
  any detector will miss some entries
  ([ADR-0004](../adr/0004-layered-safety-gate-and-designed-crisis-response.md)).
- **When the gate cannot run, no AI output is shown.**
- **The safety gate has a floor on the device.** Crisis detection must work for someone
  who has consented to nothing, so a local check always runs; the cloud model, when
  consented to, adds to it and never replaces it.
- **Analysis follows the language of the entry,** not the language of the interface, and
  must cope with entries that mix languages. Safety detection is validated separately in
  each supported language.

### Where inference runs (partly decided, and the most consequential decision)

| | On-device | Cloud, through a backend | Hybrid |
| --- | --- | --- | --- |
| Privacy | Journal never leaves the phone | Text is sent to a provider; needs consent, a contract on retention and training, and a stated region | Sensitive steps local, the rest in the cloud |
| Quality | Limited by small models | Best available | Best where it is used |
| Cost | None per use | Per use, needs quotas | Reduced |
| Offline | Yes | No | Partly |
| Devices | Recent phones only | All | All, degraded on old ones |
| Complexity | Model delivery, updates, battery | Backend, accounts, billing | Both |

The product decision "local by default, cloud opt-in" narrows this: journal text reaches
a cloud model only for people who have switched it on, and the safety floor is local in
every case. What remains open is how much analysis runs on the device for those who have
not opted in: none, a basic one, or a full one on capable phones. An ADR settles it after
a spike that measures on-device quality on realistic entries in English, French, mixed
language, and dialectal Arabic.

## 8. Open decisions

Each becomes an ADR. Ordered by how much they block.

| # | Decision | Why it matters | Depends on |
| --- | --- | --- | --- |
| 1 | App framework | Flutter ([ADR-0002](../adr/0002-flutter-as-app-framework.md)); to be confirmed by the spike it describes | |
| 2 | How much AI runs on the device, and which cloud model serves those who opt in | Shapes quality without consent, cost, offline behaviour | Spike on model quality |
| 3 | Storage and encryption at rest | Decided in [ADR-0005](../adr/0005-encrypted-sqlite-database-on-the-device.md): one SQLite database encrypted as a whole, key in the platform keystore | 1 |
| 4 | Sync and backup | Decided in [ADR-0006](../adr/0006-encrypted-backup-file-owned-by-the-person.md): an encrypted file the person stores where they choose; no sync, no server | 3 |
| 5 | Accounts and identity | Decided in [ADR-0007](../adr/0007-no-account-and-a-pseudonymous-credential-for-cloud-features.md): no account; a pseudonymous credential created when opting in to cloud features | 2, 4 |
| 6 | Crisis and safety handling | Decided in [ADR-0004](../adr/0004-layered-safety-gate-and-designed-crisis-response.md); its clinical content is still to be written and reviewed | 2 |
| 7 | Activity catalogue | Decided in [ADR-0009](../adr/0009-curated-activity-catalogue-the-model-selects.md): curated, stored as data, the model returns an identifier and a reason | |
| 8 | Backend platform, logging and retention | Needed for opt-in cloud analysis: what it runs on, what it logs, what it and the provider retain | 2, 5 |
| 9 | State management and app structure | First code decision | 1 |
| 10 | Usage metering and quotas | Needed for the free beta, reused by the subscription | 8 |
| 11 | Regulatory positioning | Proposed in [ADR-0014](../adr/0014-a-general-wellbeing-app-under-quebec-privacy-law.md): a general wellbeing app with a fixed intended use; Quebec's privacy law as the baseline; for people aged 14 and over; the university as intended publisher; legal review before the beta | |
| 12 | Localisation approach | Decided in [ADR-0013](../adr/0013-localisation-languages-countries-and-text-direction.md): interface language, country and entry language are separate; a language is enabled in two steps, journal then AI | 1 |
| 13 | Code quality tooling | Decided in [ADR-0012](../adr/0012-sonarqube-cloud-on-top-of-the-dart-toolchain.md): Dart's formatter, analyser and tests, then SonarQube Cloud as the gate on new code | 1 |
| 14 | Clinical review process | Decided in [ADR-0010](../adr/0010-clinical-and-language-review-recorded-against-content-hashes.md): review packets, written confirmation, records naming content hashes | 6, 7 |
| 15 | Release process | Decided in [ADR-0011](../adr/0011-releases-start-from-a-tag-and-stop-at-the-testing-tracks.md): a tag starts the pipeline, which delivers to the testing tracks; a person promotes; hotfixes are allowed | 1 |
| 16 | Justification of product claims with jPipe | Decided in [ADR-0008](../adr/0008-jpipe-justifications-for-the-claims-calliope-makes.md): three claims and a release model, run by the pipeline | 6, 14, 15 |

## 9. Risks

| Risk | Consequence | Direction |
| --- | --- | --- |
| A suggestion is inappropriate for someone in distress | Harm to a person | Safety gate, curated catalogue, contraindications, human-written crisis path |
| Journal data leaks, from device, backend or provider | Severe and irreversible for the person | Local-first, encryption, minimal data sent, no content in logs |
| The app drifts into medical claims | Regulatory exposure, store rejection | Intended use and forbidden terms of ADR-0014, checked in the pipeline and in the output check |
| The university does not agree to publish, or takes long to | No one can sign agreements or carry the privacy obligations; the beta waits | Approach its legal and privacy offices now |
| The AI is confidently wrong about how someone feels | Loss of trust | Show sources, allow correction, phrase as observation |
| Cloud AI cost grows with engagement | The most engaged users cost the most | Incremental analysis, quotas, on-device where possible |
| People stop journalling after two weeks | No data, no product | Product problem first: see the brainstorm |
| Dependence on one model provider | Price or policy change breaks the product | Ports of section 5 |
| No clinical reviewer is found | The beta cannot start | Start looking now; the gate is not negotiable. Crisis content needs a second reviewer with crisis-service experience |
| Students leave and knowledge goes with them | The project stalls every year | ADRs, this blueprint, `CLAUDE.md`, quality gate on every pull request |
| Nobody on the team reads Arabic | Arabic cannot be written, evaluated or reviewed, so it cannot ship | Recruit Arabic-speaking contributors and a reviewer before starting; keep every screen right-to-left ready meanwhile |
| Analysis and safety detection are weak in dialectal Arabic | Unsafe or useless for those users | Validate per language before enabling AI features in that language |

## 10. Sequence

1. Done: product scope, and ADR-0001 to ADR-0007.
2. Run the two [spikes](../spikes/README.md), in parallel: the Flutter spike and the AI
   spike. Their code is throwaway and exempt from the quality gate.
3. From their reports, decide where inference runs and which cloud model is used, then
   the backend.
4. In the meantime, write the ADRs that do not depend on them: activity catalogue,
   release process, code quality tooling, localisation, jPipe justifications.
5. Find the clinical reviewer; write and review the catalogue and the crisis content.
6. Only then, structure the code, under the normal quality gate.

## 11. Delivery: CI/CD, releases and justification

Requirement added on 2026-12-06: integration, delivery and releasing are automated. The
pipeline runs on GitHub Actions ([ADR-0003](../adr/0003-github-actions-for-ci-cd.md)).
The rest of this section states the shape and the constraints for the ADRs to come.

### Pipeline

```mermaid
flowchart LR
    PR[Pull request into dev] --> CI[Format, analyse, test<br/>quality gate]
    CI --> RV[Human review and merge]
    RV --> DV[dev: build both platforms<br/>internal test build]
    DV --> RB[release/X.Y.Z into main]
    RB --> TG[Tag pushed by a human]
    TG --> JG{Release justification holds?}
    JG -- no --> ST[Release stops, missing evidence listed]
    JG -- yes --> SG[Sign and build]
    SG --> BT[TestFlight and Play testing track]
    BT --> PM[Promotion to production<br/>by a human, in the stores]
```

Constraints already known:

- **The branching model is fixed:** work branches into `dev`, one release branch into
  `main`, a tag pushed by a human. Automation starts from that tag and never creates it.
- **A human promotes to production.** The pipeline delivers to the stores' testing tracks;
  store review and the final promotion stay manual. For this audience, an unattended
  production release is not wanted.
- **iOS builds need macOS runners** and Apple signing material; Android needs a keystore.
  Signing secrets live in the pipeline's secret store, never in the repository, and are
  not available to pull requests from forks.
- **The repository is public.** Everything in it is readable by anyone: the safety rules,
  the prompts, the catalogue and the review records. Nothing private about a reviewer or
  a tester is committed, and workflows assume that a pull request may be hostile.
- **The pipeline never handles real journal data.** Tests and AI evaluations run on
  synthetic entries.
- **Three things are released, on different rhythms:** the app, the backend, and the
  content (activity catalogue, crisis resources, prompts, translations). Content changes
  more often than code and carries the clinical review gate, so it is versioned on its
  own and its version is recorded in each app release.
- **A CHANGELOG** is kept from the first application code and describes what changes for
  users.
- **Draft content reaches team members only.** Development and internal builds may load
  drafts, marked on screen; a release build cannot
  ([ADR-0011](../adr/0011-releases-start-from-a-tag-and-stop-at-the-testing-tracks.md)).
- **Hotfixes are allowed.** An urgent fix can be cut from `main` as `hotfix/X.Y.Z`, go
  through the same gates as a release, and is merged back into `dev` afterwards.

### Where jPipe fits

ADRs and justification models answer different questions and both are kept.

| | ADR | jPipe justification |
| --- | --- | --- |
| Question | Why did we choose this? | What supports the claim that this holds, now? |
| Written | Once, when deciding | Once, then checked at every run |
| Changes when | A new decision supersedes it | The evidence changes or goes missing |
| Read by | People | People, and the pipeline |

jPipe is used to justify the claims the product makes about itself, such as "the
activities are reviewed" or "privacy is ensured". Each is the conclusion of a
justification model, and the pipeline checks at each release that its evidence is
present and current.

A claim as broad as "privacy is ensured" cannot rest on one piece of evidence. Its model
breaks it down until each leaf names something that exists and can be checked:

| Conclusion | Supported by | Evidence at the leaves |
| --- | --- | --- |
| **The activities are reviewed** | Every activity in the shipped catalogue has been clinically reviewed | A signed review record for the exact catalogue version |
| | Each activity states when it must not be suggested | A check of the catalogue's contraindication fields |
| | Each language has been reviewed by a native speaker | A review record per language and catalogue version |
| **Privacy is ensured** | The journal is encrypted at rest | Tests of the storage layer; key held in the platform keystore |
| | Nothing leaves the device without consent | Tests on the consent check of every port that moves data |
| | Operational data carries no journal content | Inspection of what logging and crash reporting send |
| | Consent can be revoked and data deleted | Tests of revocation and of deletion, derived data included |
| | The cloud provider neither keeps nor trains on entries | The contract terms in force, with their date |
| **A crisis is handled safely** | Detection works in each enabled language | Evaluation on the synthetic test set, above a stated threshold |
| | The response has been clinically reviewed | A signed review record for the crisis path version |
| | Resources are correct for each country | A dated verification of each helpline |
| **This release can be offered to users** | The three claims above hold | Their justifications, assembled |
| | The code passed the quality gate | Quality gate result for the release commit |

With this, "clinical review is a release gate" stops being a rule people must remember:
a release whose catalogue changed since the last signed review fails its justification
and does not ship. Some leaves are checked by a machine (tests, evaluations), others by
a person who signs a record; the model makes that difference visible, and the wording of
a claim must not promise more than its evidence shows.

The models also say what the architecture must make checkable: a versioned catalogue,
review records tied to a version, a single place where consent is checked, and an
evaluation set per language. These become requirements on the corresponding ADRs.

[ADR-0008](../adr/0008-jpipe-justifications-for-the-claims-calliope-makes.md)
sets the scope: three claims (activities reviewed, privacy, crisis handling) and a
release model that assembles them, with code quality as one piece of its evidence. It
also fixes how a model is written, where the files live and when the pipeline runs them.
Design decisions with no checkable evidence stay in ADRs.
