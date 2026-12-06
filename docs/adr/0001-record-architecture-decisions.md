# ADR-0001: Record architecture decisions

- **Status:** Accepted
- **Date:** 2026-12-06
- **Deciders:** Sébastien Mosser

## Context

Calliope starts with requirements and architecture before any code. Several early choices
(platform, where AI runs, how the journal is stored) are hard to reverse and depend on
each other. Without a record, the reasons behind them are lost, and they get reopened or
silently contradicted later. Part of the development is done with an AI coding assistant,
which starts each session without memory of earlier discussions and needs the reasoning
in the repository.

## Decision drivers

- The reasoning must survive, not only the outcome.
- Records must live with the code and be reviewed like code.
- Writing one must be cheap enough that it actually happens.

## Options considered

### Architecture Decision Records in the repository

One short Markdown file per decision, in `docs/adr/`, numbered, with a status. Versioned
and reviewed through pull requests. Readable by people and by the coding assistant. The
cost is the discipline of writing them.

### A single architecture document

One document that is edited as the architecture changes. It describes the current state
well and loses the history: rejected options and the reasons disappear at each edit.

### A wiki or external tool

Easy to edit and detached from the code: no review, no link between a change and the
decision that motivated it, and not visible to the coding assistant by default.

## Decision

We record architectural decisions as ADRs in `docs/adr/`, using
[template.md](template.md). A separate blueprint document describes the current
architecture; the ADRs explain why it is that way.

## Consequences

- **Positive:** each decision has a stable place, a status and its rejected alternatives.
- **Positive:** `CLAUDE.md` can point to the ADRs instead of restating decisions.
- **Negative:** two documents to keep consistent, the blueprint and the ADRs. A change to
  one that contradicts the other is a defect.
- **Follow-up:** an accepted ADR is not rewritten; a new ADR supersedes it.

## Validation

Revisit if ADRs stop being written, or if decisions are found in code or chat that have
no record.
