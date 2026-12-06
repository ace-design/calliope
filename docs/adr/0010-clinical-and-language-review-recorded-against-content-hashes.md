# ADR-0010: Clinical and language review, recorded against content hashes

- **Status:** Proposed
- **Date:** 2026-12-06
- **Deciders:** Sébastien Mosser
- **Clinical review:** this process has itself not been seen by a clinician. The first
  reviewer who joins is asked to read it, and it is revised with them.

## Context

Three accepted decisions rely on review by qualified people and leave its form open:

- [ADR-0004](0004-layered-safety-gate-and-designed-crisis-response.md): the crisis
  levels, the lexicons, the response and the thresholds are clinical content;
- [ADR-0009](0009-curated-activity-catalogue-the-model-selects.md): every activity, and
  the list of contraindication tags, is reviewed before it ships, and each language is
  reviewed by a native speaker;
- [ADR-0008](0008-jpipe-justifications-for-the-claims-calliope-makes.md): at each
  release the pipeline checks that a review record names the content hash of what ships.

The constraints are practical. There is no reviewer yet. A clinician is unlikely to use
git, to manage a signing key, or to have much time. The repository is public. Students
write the content, with AI assistance, and leave after a year. And ADR-0009 warned that
if a small correction costs a full review, the content stops improving.

## Decision drivers

1. A review covers exactly the content that ships, and nothing else.
2. The reviewer's effort goes into reading and judging, not into tools.
3. A record cannot be created or altered casually.
4. A small change is re-reviewed in proportion to its size.
5. The reviewer controls what is published about them.
6. The pipeline can check a record without human help.

## Options considered

### A. Approval of pull requests on GitHub

The clinician is made a required reviewer of the content directories. Enforced by the
platform at merge time. It requires the clinician to work in GitHub, on diffs of data
files; the approval covers a pull request, not a content hash; and it lives in GitHub's
records, not in the repository where the justification looks.

### B. Review records signed with the reviewer's own key

The strongest link between a person and a record. It asks a clinician to create,
protect and use a cryptographic key, which will not happen reliably.

### C. A review packet, a written confirmation, and a record committed by a custodian

The team generates a readable document of exactly what is to be reviewed. The reviewer
reads it and answers in writing. A designated person turns the answer into a record file
in the repository. The reviewer needs no tool beyond a document and email. The link
between the person and the record rests on the custodian and on the archived
confirmation.

### D. An external quality management or e-signature service

Built for regulated products, with audit trails. A cost and a platform that a project of
this size does not need yet, and a second place where the truth lives.

## Decision

We adopt option C.

### 1. What is reviewed, and by whom

| Content | Reviewer |
| --- | --- |
| Each activity; the list of contraindication tags | A clinician |
| Crisis content: level definitions, response wording, how often it may reappear, how long suggestions stay restricted | A clinician, and a second person with experience of crisis services |
| Detection lexicons; the safety labels of the evaluation set; the thresholds the gate must reach | A clinician |
| The rules given to the model about what it may say | A clinician |
| Each language of the above, against the reference language | A native speaker of that language |
| Each country's crisis resources: that they exist, are current and are reachable | A team member, by checking the source and recording the date |

**A clinician** here is a mental-health professional licensed in the country served, for
the first version in Canada, with experience relevant to low mood and distress. The
architect verifies the licence.

**A model is never a reviewer.** AI may help draft and translate; a person reviews.

**Author and reviewer are different people.** A reviewer may propose changes; the team
applies them and the result returns in the next packet.

### 2. The review packet

A tool generates, from a given commit, a document a clinician can read without any
knowledge of the repository: each item in full, in the reference language, with its
fields in plain words, its content hash, and for a changed item the differences from the
version last approved. The packet has an identifier derived from its content. The
reviewer reviews the packet, and only what is in it is covered.

### 3. The checklist

Each kind of content has a short checklist, written with the reviewer and versioned in
the repository: for an activity, for instance, whether it is safe for the people Calliope
is designed for, whether its contraindications are complete, whether it may be offered
at the "concern" level, and whether its wording promises or prescribes anything. The
checklist tells the reviewer what approval means, and tells everyone else what was
checked.

### 4. The decision and its confirmation

For each item the reviewer answers approved, changes requested, or rejected. Only
"approved" counts. The answer is confirmed in writing, naming the packet's identifier.
That confirmation is kept by the architect outside the repository.

### 5. The record

A record is a file in `content/reviews/` containing:

| Field | Content |
| --- | --- |
| Identifier and date | |
| Kind | Clinical, crisis-services, or language |
| Reviewer | As the reviewer chose to appear: by name and title, or by a role such as "licensed psychologist, Quebec" |
| Packet | Its identifier, and the commit it was generated from |
| Checklist | Its version |
| Items | The identifier and content hash of each approved item |
| Valid until | The date after which the approval lapses |
| Confirmation | A reference to the archived written confirmation |
| Notes | What the reviewer wants on record |

In the justification models, "the signed review record" means this: a record in that
directory, backed by an archived confirmation. It is not a cryptographic signature.

### 6. Who may add a record

Only the custodian, who is the architect, merges changes under `content/reviews/`; the
repository's protection rules enforce it. A record is never edited after it is merged. A
correction is a new record.

### 7. An approval lapses

An approval is valid for a period set with the reviewer, twelve months unless they choose
otherwise. Unchanged content is then presented again. A review is also brought forward
when a concern is reported about an item, when professional guidance changes, and when a
new country or a new group of users is added.

### 8. Small changes

- **Hashes ignore what cannot change meaning:** spacing, line breaks and the form of
  quotation marks are normalised before hashing.
- **Text in a language other than the reference language** is covered by the language
  hash only. A correction there needs the native speaker, not the clinician.
- **Any other change, however small, goes to the reviewer,** as a packet that shows only
  the differences. Changes are collected and sent in batches, on a rhythm agreed with the
  reviewer. Nobody on the team decides alone that a change is too small to matter.

### 9. Where review sits in the work

1. Authors write or change content in the drafts directory.
2. A packet is generated and sent.
3. Requested changes are applied; the items return in the next packet.
4. Approved items move into the shipped content, together with their record.
5. At release, the justification checks every shipped item against the records: the hash
   is listed, the decision is "approved", the record has not lapsed.

### 10. When something goes wrong after release

A concern reported about an item, by a user, a tester or a team member, is passed to the
reviewer. If the reviewer withdraws the approval, a record says so, and the item leaves
the next release. Until content can be updated without an app release (a follow-up of
ADR-0009), that is as fast as withdrawal gets.

## Consequences

- **Positive:** the reviewer reads a document and answers by email. No account, no key,
  no git.
- **Positive:** an approval is bound to a hash, so the pipeline can tell reviewed content
  from content changed since.
- **Positive:** records are plain files that anyone can read, and they say what was
  checked, against which checklist, and until when.
- **Positive:** corrections to a translation do not consume the clinician's time.
- **Negative:** the link between the reviewer and the record is the custodian's word and
  an archived message. Someone with the custodian's rights could forge a record. This is
  accepted for a beta, and would be strengthened before anything resembling
  certification.
- **Negative:** the custodian is one person, and the process stops when they are away.
- **Negative:** two reviewers are required for crisis content, when none has been found
  yet. This is the requirement most likely to delay the beta.
- **Negative:** a typo in the reference language still waits for the next batch.
- **Negative:** approvals lapse, so review is a recurring cost even when nothing changes.
- **Negative:** the packet generator must render exactly what is hashed. A flaw in it
  means the reviewer approved something other than what ships; it needs tests.
- **Follow-up:**
  - find the reviewers. Nothing reaches a user, beta testers included, before then;
  - a written agreement with each reviewer: the scope of what they review, how they are
    named, what they are not responsible for, and how they are compensated;
  - the checklists, written with the first reviewer;
  - the choice of the reference language;
  - the packet generator and the record schema, built with the first content;
  - where the confirmations are archived, and who else can reach them;
  - a way for users to report a concern about a suggestion.

## Validation

The first review is run as a rehearsal on a handful of draft activities: the reviewer is
asked how long it took and what was unclear in the packet and the checklist. Before the
first release, the rehearsal of ADR-0008 confirms that an item changed after review, a
lapsed record and a record that omits an item each stop the release.

Revisit if reviewers find the packets hard to use, if batches wait so long that content
stops improving, or if a regulator, a partner institution or an app store asks for
stronger proof of who approved what.
