# Calliope

Calliope is a journalling app for Android and iPhone. People record moments of their
life; AI analyses the journal and proposes activities that may help them feel better.

## Current stage: requirements and decisions, no code

The repository holds documents only. Do not scaffold an app, add dependencies or write
application code until an ADR that selects the platform is **Accepted** and the user asks
for code.

## Where things live

| Path | Content |
| --- | --- |
| [docs/product/brainstorm.md](docs/product/brainstorm.md) | Feature ideas, not commitments. Anything here can be dropped. |
| [docs/architecture/blueprint.md](docs/architecture/blueprint.md) | The architecture as currently understood, and the list of decisions still open. |
| [docs/adr/](docs/adr/) | Architecture Decision Records, one file per decision. |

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
- **AI output about someone's emotional life can cause harm.** Any AI feature needs a
  stated answer to: what happens when the entry describes a crisis, and what happens when
  the model is wrong.
- **The journal must work without AI and without a network.** Writing is the core; the
  analysis is an addition.

## Branches

The global workflow applies. The repository has no `dev` branch yet: ask before creating
it, and do not commit to `main`.
