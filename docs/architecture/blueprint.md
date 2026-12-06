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
        C[(Backup or sync storage)]
    end
    P --> A
    A --- K
    A -. opt-in .- H
    A --- N
    A -. consent .-> B
    B --> L
    A -. opt-in .-> C
```

Everything under *Optional services* is open. The app must remain useful if none of it
exists. If a cloud model is used, the app never calls the provider directly: an API key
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
| **Consent** | What the person has agreed to, per purpose (analysis, cloud processing, health data, sync). Every port that moves data checks it. |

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
- **Activity:** a catalogue item with a category, effort, duration, context needed
  (outdoors, with others, at home) and contraindications.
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

### Where inference runs (open, and the most consequential decision)

| | On-device | Cloud, through a backend | Hybrid |
| --- | --- | --- | --- |
| Privacy | Journal never leaves the phone | Text is sent to a provider; needs consent, a contract on retention and training, and a stated region | Sensitive steps local, the rest in the cloud |
| Quality | Limited by small models | Best available | Best where it is used |
| Cost | None per use | Per use, needs quotas | Reduced |
| Offline | Yes | No | Partly |
| Devices | Recent phones only | All | All, degraded on old ones |
| Complexity | Model delivery, updates, battery | Backend, accounts, billing | Both |

Working hypothesis: design for hybrid behind the ports of section 5, ship the first
version with a single adapter, and choose that adapter in an ADR after a spike that
measures on-device quality on realistic entries.

## 8. Open decisions

Each becomes an ADR. Ordered by how much they block.

| # | Decision | Why it matters | Depends on |
| --- | --- | --- | --- |
| 1 | App framework | Proposed in [ADR-0002](../adr/0002-flutter-as-app-framework.md) | |
| 2 | Where AI inference runs | Shapes privacy, cost, backend, offline behaviour | Spike on model quality |
| 3 | Storage and encryption at rest | Needed before any persistence code | 1 |
| 4 | Sync and backup | A lost phone must not mean a lost journal, yet a server holding journals is a liability. Options: none, export only, the person's own cloud, end-to-end encrypted backend | 3 |
| 5 | Accounts and identity | No account at all is possible if 2 is on-device and 4 is not a backend | 2, 4 |
| 6 | Crisis and safety handling | Required before any AI feature reaches a user | 2 |
| 7 | Activity catalogue | Who writes it, on what evidence, how it is reviewed and localised | |
| 8 | Backend platform | Only if 2, 4 or 5 need one | 2, 4, 5 |
| 9 | State management and app structure | First code decision | 1 |
| 10 | Business model | Cloud AI has a running cost; someone pays | 2 |
| 11 | Regulatory positioning | Wellbeing versus health claims; privacy law in the launch markets (GDPR, Quebec Law 25, PIPEDA, US state health-data laws); app store rules for health and AI apps | Launch markets |
| 12 | Languages at launch | Affects model choice, catalogue and crisis resources | |

## 9. Risks

| Risk | Consequence | Direction |
| --- | --- | --- |
| A suggestion is inappropriate for someone in distress | Harm to a person | Safety gate, curated catalogue, contraindications, human-written crisis path |
| Journal data leaks, from device, backend or provider | Severe and irreversible for the person | Local-first, encryption, minimal data sent, no content in logs |
| The app drifts into medical claims | Regulatory exposure, store rejection | Boundary of section 2 enforced in copy and in prompts |
| The AI is confidently wrong about how someone feels | Loss of trust | Show sources, allow correction, phrase as observation |
| Cloud AI cost grows with engagement | The most engaged users cost the most | Incremental analysis, quotas, on-device where possible |
| People stop journalling after two weeks | No data, no product | Product problem first: see the brainstorm |
| Dependence on one model provider | Price or policy change breaks the product | Ports of section 5 |

## 10. Suggested sequence

1. Settle the product scope of a first version from the [brainstorm](../product/brainstorm.md).
2. Run the Flutter spike and decide ADR-0002.
3. Run an AI spike on synthetic journal entries: on-device versus cloud quality for mood,
   themes and activity selection. Decide where inference runs.
4. Decide storage, sync and accounts together: they are one decision seen from three sides.
5. Write the safety ADR and the first catalogue before any AI feature is built.
6. Only then, structure the code.
