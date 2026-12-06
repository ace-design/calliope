# Spikes

A spike is a short experiment with a fixed budget, run to answer questions that cannot be
settled by reading or by discussion. Its product is an answer, written down. Its code is
thrown away.

| Spike | Answers | Feeds |
| --- | --- | --- |
| [Flutter spike](flutter-spike.md) | Can Flutter carry the app: text entry, encrypted storage, backup file, a model on the phone, the build and quality tooling? | ADR-0002, ADR-0005, ADR-0006, code quality ADR |
| [AI spike](ai-spike.md) | How well do an on-device model and a cloud model read journal entries, in each language? | ADR on where inference runs, ADR-0004, backend ADR |

A third spike, the AI spike repeated on Arabic entries, is planned for when Arabic
speakers have joined the project. Until then, Arabic is checked only mechanically.

The two are independent and can run in parallel. The Flutter spike asks whether a model
*runs* on a phone; the AI spike asks whether its answers are *good enough*. Only the two
together decide what runs on the device.

## Rules for experiments

Experiments are exempt from the quality control applied to the product.

**Not required:**

- code review, pull requests and the quality gate;
- tests, coverage, documentation of the code;
- conformance to the architecture and to accepted ADRs, when departing from them is the
  point of the experiment;
- a CHANGELOG entry.

**Still required, because the repository is public and the subject is sensitive:**

- no secret in the repository: API keys, signing material and tokens stay out;
- no real journal entry, from anyone, the team included. Only invented text;
- a spending limit, set before any paid service is called;
- respect of the licences of what is used.

**What makes it a spike:**

- **The questions and the pass criteria are written before starting,** and are not moved
  once results are in. A result that misses a criterion is a finding, not a failure to
  hide.
- **The budget is fixed.** When it is spent, the spike stops and reports what it has,
  including "not answered".
- **The code never becomes the product.** Nothing is copied from a spike into the app.
  What was learned is rewritten under the normal quality gate.
- **Experiment code lives in `spikes/<name>/`,** at the root of the repository, outside
  what the pipeline analyses, builds or releases.
- **Each spike ends with a report** in this directory, next to its plan, and with an
  update of the ADRs it feeds.

## Report template

```markdown
# <Name> spike: report

- **Dates:**            **People:**            **Budget spent:**
- **Setup:** devices, versions, models

## Answers

| # | Question | Criterion | Result | Met? |
| --- | --- | --- | --- | --- |

## What surprised us

## What we could not answer, and why

## Consequences for the ADRs

## What to keep in mind when writing the real code
```
