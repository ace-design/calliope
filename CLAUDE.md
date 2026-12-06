# Calliope

Calliope is a journalling app for Android and iPhone. People record moments of their
life; AI analyses the journal and proposes activities that may help them feel better.

## Current stage: requirements and decisions, no code

The repository holds documents only. Before application code, two experiments are run:
see [docs/spikes/](docs/spikes/README.md). Do not scaffold the app, add dependencies or
write application code until the user asks for it.

## Experiments are not product code

Code under `spikes/` is exempt from the usual quality control: no review, no pull
request gate, no SonarQube, no tests, no CHANGELOG. Do not apply those steps to it, and
do not polish it. Four rules still hold there: no secret, no real journal entry, a
spending limit before calling a paid service, and respect of licences. Nothing is copied
from `spikes/` into the app; what was learned is rewritten under the normal gate.

## Where things live

| Path | Content |
| --- | --- |
| [docs/product/brainstorm.md](docs/product/brainstorm.md) | Feature ideas, not commitments. Anything here can be dropped. |
| [docs/architecture/blueprint.md](docs/architecture/blueprint.md) | The architecture as currently understood, and the list of decisions still open. |
| [docs/adr/](docs/adr/) | Architecture Decision Records, one file per decision. |
| [docs/spikes/](docs/spikes/) | Plans and reports of experiments run before coding. |
| `spikes/<name>/` | Throwaway code of an experiment. Never part of the product. |
| `content/` | Planned: the activity catalogue and other reviewed content, as data. Drafts are kept apart and never shipped. |

ADRs record why a choice was made. Claims the product makes about itself and that must
keep holding ("the activities are reviewed", "privacy is ensured") are to be justified
with jPipe models checked in the pipeline; see
[ADR-0008](docs/adr/0008-jpipe-justifications-for-the-claims-calliope-makes.md). No model
is written before the evidence it names exists.

## Working with ADRs

- One decision per file, named `NNNN-short-title.md`, numbered in order, never renumbered.
- Start from [docs/adr/template.md](docs/adr/template.md) and add the record to the index
  in [docs/adr/README.md](docs/adr/README.md).
- Status is one of `Proposed`, `Accepted`, `Rejected`, `Superseded by ADR-NNNN`.
  Only the user moves an ADR to `Accepted`. Draft new ones as `Proposed`.
- An accepted ADR is not edited to change its decision. Write a new ADR that supersedes it.
- When a decision is made in conversation, capture it as an ADR in the same change, and
  update the blueprint so the two never disagree. The blueprint describes the current
  state; the ADRs explain why.
- Every ADR lists the options that were considered and why they lost. An ADR with a
  single option is not a decision record.

## Constraints that shape every decision

These come from the nature of the product and apply before any ADR is written.

- **A journal is among the most sensitive data a person owns.** Default to keeping it on
  the device, encrypted. Anything that sends journal text off the device needs an explicit
  decision in an ADR and explicit consent in the product.
- **Calliope is a wellbeing app, not a medical device.** It does not diagnose, treat or
  replace professional care. Wording, features and AI output all stay inside that line.
  ADR-0014 fixes the intended use, the claims never to make (say "reviewed by a licensed
  mental-health professional for safety", never "clinically validated" or "proven"), and
  the features that need a new ADR before being built. This applies to every text,
  including documents, talks and papers.
- **For people aged 14 and over.** Teenagers are intended users; children are not.
- **AI output about someone's emotional life can cause harm.** Any AI feature needs a
  stated answer to: what happens when the entry describes a crisis, and what happens when
  the model is wrong.
- **The journal must work without AI and without a network.** Writing is the core; the
  analysis is an addition.
- **Local by default.** Cloud analysis and backup are opt-in, per purpose, revocable.
  Crisis detection has a floor that runs on the device whatever the person consented to.
- **Clinical review is a release gate.** The activity catalogue and the crisis path stay
  marked unreviewed until a clinician has reviewed them; do not present drafts as
  validated. A model is never a reviewer: never create or edit a file under
  `content/reviews/`, and never move content out of a drafts directory. Only the
  architect does, from a reviewer's written confirmation.
- **English and French now, at parity, Arabic soon** (ADR-0013). No user-facing string is
  hard-coded, and no layout assumes left-to-right. Nobody on the team reads Arabic yet: do not write Arabic
  content, lexicons or evaluation data, with or without AI assistance, until Arabic
  speakers can review it.
- **The readers of this repository are students new to mobile development.** Prefer the
  plain, well-documented solution; explain a choice where a newcomer would wonder.

Product decisions are listed in
[docs/product/brainstorm.md](docs/product/brainstorm.md#decisions-from-the-session-of-2026-12-06).

## Branches

The global workflow applies: `main` holds released content and `dev` is the integration
branch.

**Until coding starts, documents are committed directly to `dev`** (decided by the user on
2026-12-06). From the first commit of application code, work goes on a branch cut from
`dev` and comes back through a pull request.

**Hotfixes are allowed in this project** (decided by the user on 2026-12-06, see
ADR-0011): `hotfix/X.Y.Z` is cut from `main`, comes back through one pull request into
`main`, is tagged by a person, and `main` is then merged back into `dev`. The architect
decides when a fix qualifies. Never start one unasked.

The repository is public: commit nothing private about a person, and no secret.
