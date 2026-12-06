# Calliope: what the app could do

- **Status:** brainstorm, 2026-12-06. Ideas, not commitments.
- Each idea carries a tag: **[core]** without it there is no product, **[v1?]** candidate
  for a first version, **[later]** plausible afterwards, **[?]** needs discussion before
  it is even a candidate.

## The idea in one sentence

You write about your day; Calliope notices what tends to make you feel better or worse,
and proposes something small you can do about it.

## Who it is for (to be decided)

Three plausible audiences, which pull the product in different directions:

- **People who already journal** and want more from it. They write a lot; the value is in
  the insights.
- **People who feel low or stressed** and want to feel better. They may write little; the
  value is in the suggestions, and the safety requirements are the highest.
- **People who want to remember their life.** The value is in the memories; wellbeing is
  secondary.

The stated purpose (propose activities to feel better) points to the second, with the
first as early adopters. Worth deciding on purpose.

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
- **[later]** Encrypted backup, and moving to a new phone.

## 6. Safety

- **[core]** When an entry suggests a crisis, a response written by people: acknowledge,
  show local helplines, offer to contact someone trusted. No generated advice at that
  point.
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

## Questions for the next session

1. Which audience comes first?
2. Is "the journal never leaves the phone" a promise of the product, or a setting?
3. Free, paid, or subscription? Cloud AI makes this an architectural question.
4. Which languages and which countries at launch? English and French from day one?
5. Is there a clinical or research partner to review the catalogue and the crisis path?
6. Is Calliope also a research vehicle (studies, publications)? That would add consent,
   ethics approval and data-collection requirements to the architecture.
7. Who is on the team, and with which skills? ADR-0002 depends on it.
