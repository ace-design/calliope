# Calliope: what the app could do

- **Status:** brainstorm, 2026-12-06. Ideas, not commitments.
- Each idea carries a tag: **[core]** without it there is no product, **[v1?]** candidate
  for a first version, **[later]** plausible afterwards, **[?]** needs discussion before
  it is even a candidate.

## The idea in one sentence

You write about your day; Calliope notices what tends to make you feel better or worse,
and proposes something small you can do about it.

## Who it is for

Decided on 2026-12-06: Calliope is designed for **people who feel low or stressed and
want to feel better**. They may write little; the value is in the suggestions, and the
safety requirements are the highest. **People who already journal** are the expected
early adopters: they will try a new journalling app and write enough for the analysis to
have material. Remembering one's life is a welcome side effect, not a goal.

## 1. Capturing moments

- **[core]** Free-text entry, fast to open, nothing required besides the text.
- **[core]** Edit, delete, search, browse by date.
- **[v1?]** Mood check-in in two taps, with or without text. On days when writing is too
  much, a check-in still feeds the loop.
- **[v1?]** Voice entry, transcribed. Lowers the effort a lot; transcription can run on
  the device.
- **[v1?]** Photos attached to an entry.
- **[v1?]** Prompts when the page is blank: "What took most of your energy today?"
- **[later]** Guided formats: gratitude, three good things, worry dump, weekly review.
- **[later]** Automatic context with consent: place, weather, calendar, music.
- **[later]** Quick capture from the lock screen, a widget or a watch.
- **[?]** Import from other journalling apps or from plain files.

## 2. Understanding the journal

- **[core]** Mood and emotion per entry, shown to the person and correctable. A wrong
  reading that cannot be fixed destroys trust.
- **[core]** Themes: the people, places and activities that recur.
- **[v1?]** Patterns stated as observations, with their evidence: "In the last month, the
  entries where you mention a walk are more positive than the others. Here they are."
- **[v1?]** Weekly reflection: a short summary of the week in the person's own words.
- **[later]** Mood over time, by weekday, by season.
- **[later]** Correlation with sleep, steps and time outdoors, from HealthKit or Health
  Connect.
- **[later]** Ask your journal: "When did I last feel this way, and what helped?"
- **[later]** Year in review; "on this day".
- **[?]** Recognising unhelpful thinking styles (all-or-nothing, catastrophising). Useful
  in cognitive behavioural approaches, and close to the line of the medical boundary.

## 3. Proposing activities

- **[core]** After an entry, or on request, one suggestion with its reason: "You wrote
  that you have not seen anyone this week. Last time you called Maya you wrote that it
  lifted your day. Call her?"
- **[core]** Small first. Five-minute activities by default; someone who feels low does
  not start with a ten-kilometre run.
- **[core]** Accept, postpone, or dismiss with a reason ("not today", "not for me").
  Dismissals teach the app as much as acceptances.
- **[core]** Afterwards, ask how it went. This closes the loop and is the data no other
  app has.
- **[v1?]** Categories drawn from what the evidence supports: movement, time outdoors,
  social contact, rest and sleep, creative activity, mindfulness and breathing, small
  accomplishments, acts of kindness.
- **[v1?]** Fit to context: time of day, weather, energy level stated in the entry.
- **[later]** "What works for me": a personal list of the activities that helped most.
- **[later]** Plan an activity in the calendar, with a reminder.
- **[later]** Activities built into the app: a breathing exercise, a guided reflection.
- **[later]** Local suggestions: a park nearby, an event this weekend.
- **[?]** Small programmes over several days ("a week of better evenings").

## 4. Keeping the habit, without manipulating

- **[v1?]** Gentle reminders at a time the person chooses.
- **[v1?]** A view of the journal that rewards looking back: calendar, timeline.
- **[?]** Streaks. They work, and they turn a missed day into a failure, which is the
  opposite of the purpose. Proposed position: no streaks, or forgiving ones.
- **Not doing:** notifications designed to bring people back for the app's benefit,
  social comparison, public feeds.

## 5. Privacy and control

- **[core]** App lock with biometrics or a code.
- **[core]** Export the whole journal in an open format. Delete everything.
- **[core]** A plain statement of what is analysed, where, and by whom, with a switch for
  each. The journal works with every switch off.
- **[v1?]** Private entries, excluded from any analysis.
- **[v1?]** "Why am I seeing this?" on every insight and suggestion.
- **[v1?]** Encrypted backup file with a recovery code, and restoring it on a new phone,
  Android or iPhone. Without it a lost phone is a lost journal.
- **[core]** No account and no sign-up to write a journal.

## 6. Safety

- **[core]** When an entry suggests a crisis, a response written by people: acknowledge,
  show local helplines, offer to contact someone trusted. No generated advice at that
  point.
- **[core]** "Get help now", reachable from every screen, whether or not anything was
  detected.
- **[core]** The app never contacts anyone on its own; every call or message is started
  by the person.
- **[core]** Clear statement, at onboarding and in context, of what Calliope is not.
- **[v1?]** A trusted contact the person chooses in advance.
- **[later]** Suggesting professional help when low mood persists over weeks, with care in
  the wording.
- **[?]** Minimum age, and what changes for younger users.

## 7. Further out

- **[later]** Share a selected summary with a therapist or coach, at the person's
  initiative.
- **[later]** A companion on the watch for check-ins and breathing.
- **[?]** A shared journal for couples or families.
- **[?]** A conversational mode, talking with Calliope about the day. Popular, and the
  feature with the highest risk of dependence and of crossing into therapy.

## A possible first version

The smallest thing that exercises the whole loop:

1. Write and browse text entries, with a mood check-in.
2. Mood and themes per entry, visible and correctable.
3. One suggested activity with its reason, from a small curated catalogue.
4. "How did it go?" afterwards.
5. App lock, export, delete, and the crisis response.

Everything else waits until this loop is shown to be worth repeating.

## Decisions from the session of 2026-12-06

These answer the questions the first draft ended with. They are product decisions; the
architectural decisions that follow from them are recorded as ADRs.

| # | Question | Decision |
| --- | --- | --- |
| 1 | Which audience first? | People who feel low or stressed. People who already journal are the early adopters. |
| 2 | Does the journal ever leave the phone? | Local by default. Cloud analysis and backup are opt-in, each with its own consent, each revocable. The journal works with everything off. Crisis detection has a floor that runs on the device and does not depend on any consent. |
| 3 | Business model? | Free closed beta with a usage quota per user. Designed for a free journal with a subscription for cloud AI. No advertising. Safety features are never paid. |
| 4 | Countries and languages? | Canada, in English and French, for the first version. More countries and languages soon after. Arabic comes early, including for users in Canada. |
| 5 | Clinical partner? | None yet. The activity catalogue and the crisis path are drafted from published evidence and marked unreviewed. Clinical review is a release gate: no user sees an AI suggestion before it has happened. |
| 6 | Research vehicle? | Not for the beta. Opt-in studies inside the app are expected later, so consent is recorded per purpose and outcomes are stored in a structured form from the start. Nothing measured on beta testers is published as research on participants. |
| 7 | Team? | An architect and a handful of students, with no mobile experience. Content is written by the team, assisted by Claude. Much of the code is written with an AI assistant, so readability and reviewability come first. Code quality is tracked with a static analysis platform; SonarQube is the candidate. |

### What these decisions add to the feature list

- **Languages.** The language of the interface and the language of an entry are separate:
  someone may use the app in French and write in Arabic, or mix languages within one
  entry. The analysis follows the entry.
- **Arabic.** Right-to-left layout on every screen, mixed-direction text in entries, and
  journals written in dialect, often in Latin characters. Safety detection is validated
  per language. The catalogue and the crisis wording get cultural review, not only
  translation.
- **Content written with AI assistance** goes through the same gate as the rest: clinical
  review for the catalogue and the crisis path, and review by a native speaker for each
  language.
- **Students come and go.** What the team knows has to live in the repository.

## Still open

1. Who will do the clinical review, and when is it scheduled relative to the beta?
2. How many beta testers, recruited how?
3. Which Arabic-speaking communities first? This selects the dialects to test.
   Nobody on the team reads Arabic: Arabic-speaking contributors, at least two, and a
   reviewer are needed before any Arabic content, lexicon or evaluation can be written.
   Until then the app is built ready for right-to-left, and Arabic is not enabled.
4. Minimum age: 14, so that teenagers can use it (ADR-0014, proposed). What changes for
   users aged 14 to 17 is still to be decided with the clinical reviewer.
5. Publisher: ideally the university. Its agreement is to be obtained.
