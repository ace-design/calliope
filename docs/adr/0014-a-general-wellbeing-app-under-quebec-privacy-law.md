# ADR-0014: A general wellbeing app, held to Quebec's privacy law as the baseline

- **Status:** Proposed
- **Date:** 2026-12-06
- **Deciders:** Sébastien Mosser
- **Not legal advice.** This is an engineering team's reading of the rules, written to
  shape the product. It must be reviewed by a lawyer or a privacy office before anyone
  outside the team uses the app. Statements are marked **[checked]** when confirmed in
  an official or professional source on the date above, and **[to confirm]** when they
  come from memory or from a summary.

## Context

Calliope reads what people write about their emotional life and suggests activities. It
launches in Canada, in English and French, as a closed beta. Four bodies of rules bear
on it, and each could stop it:

- **medical device regulation,** if Calliope is taken to have a medical purpose;
- **privacy law,** since journal text is personal information of the most sensitive
  kind, and some of it goes to a cloud model for people who opt in;
- **app store policies,** which decide whether the app is distributed at all;
- **language law,** in Quebec.

What triggers medical device regulation is the intended use, and intended use is read
from what the software does and from how it is presented: its store page, its screens,
its publicity **[checked: Health Canada, Software as a Medical Device guidance; the
exact exclusion criteria of its section 2.2 are to confirm]**. A single sentence
promising to "treat anxiety" could move the product into a regime it cannot satisfy.

Earlier decisions already point one way: Calliope does not diagnose or treat, the AI
names no condition, the journal is local by default, and consent is asked per purpose.
This ADR states the position those decisions serve, and what it obliges.

## Decision drivers

1. People are not misled about what Calliope is.
2. The beta can start without a medical device licence.
3. The most sensitive data gets the strictest treatment that any launch market requires.
4. The stores accept the app.
5. The position is checkable in the product, not only stated in a document.
6. Adding a country does not reopen everything.

## Options considered

### A. A general wellbeing app, outside medical device regulation

Calliope supports wellbeing through journalling and everyday activities, and makes no
medical claim. No licence is required. The price is restraint: no claim of treating or
detecting anything, and no feature that amounts to one.

### B. A licensed medical device

Calliope could then claim to help with depression or anxiety. It would need a quality
management system, clinical evidence and a licence, in every market, before reaching a
user. Out of reach for this team, and not what the product sets out to be.

### C. Leave it undecided

Build first and see. The line is then crossed by accident, in a feature or in a sentence
of marketing, and discovered in a store rejection or a regulator's letter.

## Decision

We adopt option A, with Quebec's private-sector privacy law as the baseline for privacy.

### 1. The intended use

> Calliope helps people keep a private journal and suggests everyday activities that may
> support their wellbeing. It is not intended to diagnose, treat, cure, mitigate, monitor
> or prevent any disease, disorder or condition, and it does not replace professional
> care.

This statement is the reference for every text the project produces: screens, store
pages, the website, reviewed content, the instructions given to the model, talks and
papers.

### 2. What Calliope never says

- That it treats, cures, prevents or manages a condition, or names one as its target.
- That it detects, screens for, assesses or monitors a condition or a risk.
- That it is therapy, a therapist, or a substitute for one.
- That it is clinically proven, validated or effective.

Review by a clinician is described as what it is: **content reviewed by a licensed
mental-health professional for safety.** Not "clinically validated". The conclusions of
the justification models (ADR-0008) use that wording.

A list of forbidden terms, in each language, is checked by the pipeline against the
interface messages, the store texts and the reviewed content, and by the output check
against what the model writes.

### 3. What Calliope does not build without a new decision

Each of these would change the intended use. None is built unless an ADR supersedes this
one:

- questionnaires that score symptoms;
- any statement to the person about their likelihood of having a condition;
- showing the person a level of risk. The safety levels of ADR-0004 stay internal: the
  app offers help, it does not tell someone what state they are in;
- naming patterns of thought in clinical terms;
- advice about medication or treatment;
- features for people being treated for a diagnosed condition, as part of that
  treatment;
- sending anything to a clinician as part of care.

### 4. Privacy: the strictest launch rule applies to everyone

Quebec's Act respecting the protection of personal information in the private sector,
as amended by Law 25, is the most demanding privacy law among the launch markets. We
apply it to every user in Canada, together with the federal law, and do not vary the
product by province.

What it requires, and where the design answers it:

| Requirement | Status | Answer in the design |
| --- | --- | --- |
| A privacy impact assessment before personal information is communicated outside Quebec, proportionate to its sensitivity, and a written agreement with the recipient | **[checked]** | To do before any tester's entry reaches a cloud model. It covers the backend and the model provider |
| A designated person in charge of the protection of personal information, with public contact details | **[checked]** | To name. See rule 7 |
| Express consent for sensitive information, asked separately for each purpose, in plain language | **[to confirm]** | The consent module: one switch per purpose, off by default, revocable |
| The most protective settings by default | **[to confirm]** | Local by default |
| Rights of access, correction, deletion and portability | **[to confirm]** | Everything is on the device; export and "delete everything" exist; the backend holds a counter |
| A register of confidentiality incidents, and notification when there is a risk of serious harm | **[to confirm]** | To set up with the backend |
| Parental consent below the age of 14 | **[to confirm]** | Not applicable while rule 6 holds |

Three consequences for the engineering:

- **Journal text sent to the cloud is personal information even without a name.** The
  pseudonymous credential of ADR-0007 reduces the risk; it does not remove the
  obligations.
- **The privacy impact assessment is a document of this repository,** written before the
  beta and revised when a data flow changes. It becomes evidence for the claim "privacy
  is ensured".
- **The privacy policy describes what the app does, in both languages, and nothing
  else.** A change to a data flow and the change to the policy go in the same release.

### 5. App stores

| Rule | Status | Answer in the design |
| --- | --- | --- |
| Apple: disclose that personal data is shared with a third-party AI and obtain explicit permission first | **[checked: guideline 5.1.2(i), revised November 2025]** | The consent screen for cloud analysis names the provider and says what is sent, before anything is sent |
| Google: every app completes the health apps declaration; wellbeing apps count as health apps; a privacy policy and the required disclaimers appear in the app | **[checked]** | Declared as a wellbeing app with no medical functionality; the "what Calliope is not" statement is in the app |
| Both: privacy declarations on the store page match the app's behaviour | **[to confirm]** | Checked by the architect at each release (ADR-0011) |
| Both: closer review of apps touching health | **[to confirm]** | The intended use, the reviewed content and the crisis response are documented and can be shown to a reviewer |

### 6. Adults only, for now

The beta, and the app until an ADR decides otherwise, is for adults: people who have
reached the age of majority where they live. The store age rating and the terms say so,
and testers are recruited accordingly. Younger users raise questions of consent, of
content and of crisis handling that have not been studied.

### 7. Someone is answerable

Before the beta, the following are settled and written down: the legal entity that
publishes Calliope; the person in charge of personal information; who signs the
agreement with the model provider and with the reviewers; who owns the developer
accounts. Without a publisher, none of the obligations above has anyone to carry it.

### 8. Language

Quebec's Charter of the French language expects software offered there to be available
in French on equal terms **[to confirm: summaries by law firms, not the text of the
Charter]**. The parity rule of ADR-0013 is meant to satisfy it, and extends to the store
page, the privacy policy and the terms.

### 9. Other countries

Enabling a country (ADR-0013) includes a regulatory check recorded in an ADR or a note:
medical device rules, privacy law, rules on AI, consumer law. Known to matter and not
analysed here: in the European Union, the GDPR's treatment of data about health, the
Medical Device Regulation and the AI Act; in the United States, federal and state rules
on health data held by apps, and the regulator's position on general wellness products.

### 10. Not research

Calliope is not a research instrument during the beta. Nothing measured on testers is
published as research on participants. A study would need ethics approval first, and its
own consent (decided on 2026-12-06).

## Consequences

- **Positive:** the beta needs no medical device licence, provided the position is held.
- **Positive:** one privacy standard for everyone, and it is the standard the design
  already aimed at.
- **Positive:** the position is enforced in the pipeline and in the output check, not
  left to each author's memory.
- **Negative:** Calliope cannot say that it helps with depression or anxiety, even to
  people looking for exactly that, and even if it does help.
- **Negative:** several plausible features are closed, among them symptom questionnaires
  and the recognition of unhelpful thinking styles listed in the brainstorm.
- **Negative:** the wording "reviewed for safety" is weaker than what marketing would
  want, and has to be defended each time.
- **Negative:** a term list catches words, not meanings. A claim can be implied without
  any forbidden word; human review of public texts remains necessary.
- **Negative:** the line between wellbeing and medical purpose is a regulator's
  judgement. Crisis detection and mood analysis sit near it, and a regulator could read
  them differently than we do.
- **Negative:** the privacy impact assessment, the policy, the agreements and the
  incident register are real work with no code in it, and they gate the beta.
- **Negative:** adults only excludes people who might benefit.
- **Follow-up:**
  - a legal review of this ADR, the intended use, the privacy policy and the assessment,
    before the beta;
  - the points marked to confirm;
  - the publisher, the person in charge, and the developer accounts;
  - the privacy impact assessment, once the backend and the provider are chosen;
  - the privacy policy and the terms of use, in English and French;
  - the lists of forbidden terms, with the language owners;
  - the choice of a provider and a region that keep the assessment simple;
  - insurance, with the publisher;
  - an ADR on minors, if the audience is to be widened.

## Validation

A lawyer or a privacy office has read this ADR and the documents it calls for, and their
remarks are recorded. The stores accept the first submission without a question about
medical claims. The pipeline rejects a test message containing a forbidden term.

Revisit if a regulator, a store or the legal review reads the position differently, when
the first country outside Canada is enabled, or when someone proposes a feature from
rule 3.
