# ADR-0008: jPipe justifications for the claims Calliope makes about itself

- **Status:** Accepted
- **Date:** 2026-12-06
- **Deciders:** Sébastien Mosser

## Context

Calliope tells the people who use it things that must be true every time a version
ships: the activities it suggests have been reviewed; the journal stays private; a crisis
is handled as designed. Earlier decisions turned several of these into release gates,
most of all the clinical review ([ADR-0004](0004-layered-safety-gate-and-designed-crisis-response.md)).

Such a claim is not established by one check. "The activities are reviewed" holds only if
a clinician approved this exact catalogue, each activity says when it must not be
suggested, and each language was reviewed. Some of that is checked by a machine, some by
a person who signs a record. And it can stop holding without anyone noticing: a
contributor edits one activity after the review, and the claim is false while every test
still passes.

ADRs do not cover this. An ADR records why a choice was made, once. Nothing re-reads it
at each release.

## Decision drivers

1. A release cannot ship while a claim it makes is unsupported.
2. What a claim rests on is written down and readable by a student, a reviewer or a
   clinician, not buried in pipeline configuration.
3. Evidence produced by people (a signed review) and by machines (a test result) are
   handled the same way.
4. When a claim fails, the failing part is named.
5. Little ceremony: a small team will not maintain a heavy assurance process.

## Options considered

### A. A checklist in the release pull request

A list of boxes ticked by the person releasing. Cheap and readable. Nothing verifies that
a ticked box is true, and it depends on someone's attention at the moment attention is
lowest.

### B. Pipeline checks alone

Each condition becomes a required job in GitHub Actions. Enforced, and it localises
failures. But the pipeline says only that jobs passed, not why those jobs are enough to
believe the claim; the argument lives in the head of whoever wrote the workflow. Evidence
from people fits poorly.

### C. A conventional assurance case (for instance in Goal Structuring Notation)

The established way to argue safety claims, with dedicated tools. Built for certification
of critical systems; heavy to write and usually disconnected from the pipeline, so it
drifts from the code.

### D. jPipe justification models, executed in the pipeline

Each claim is the conclusion of a justification model: a small text file stating the
conclusion, the reasoning steps, and the evidence each step rests on. The compiler checks
that the argument is well formed and draws it. `jpipe-runner` executes it: each element
is bound to a step that inspects the evidence, and the run gives a verdict, naming what
failed. The models are versioned with the code and reviewed like it.

jPipe is developed by the group the architect belongs to. Support is direct; the
dependency is on a small project.

## Decision

We justify the claims Calliope makes about itself with jPipe models, and the pipeline
runs them (option D).

### 1. What gets a justification

A claim gets a model when all three hold: Calliope states it to users or relies on it as
a release gate; it must hold again at every release; and it rests on evidence that can be
inspected. The first three are:

| Claim | Meaning to settle when the model is written |
| --- | --- |
| The activities are reviewed | Clinical approval of the exact catalogue; contraindications stated; each language reviewed |
| Privacy is ensured | Encrypted at rest; nothing leaves without consent; no journal content in operational data; revocation and deletion work; the provider neither keeps nor trains on entries |
| A crisis is handled safely | Detection meets its threshold in each enabled language; the response was clinically reviewed; each country's resources were verified recently |

A fourth model, the release, assembles them: a version can be offered to users when all
its claims hold. Code quality is not a claim of its own; the quality gate already
enforces it, and it enters the release model as one piece of evidence.

Design choices with nothing to inspect stay in ADRs.

### 2. A conclusion says no more than its evidence shows

"Privacy is ensured" is the name of the claim, not something any evidence can establish.
The conclusion written in the model is what the leaves actually support, and the same
wording is used wherever the app or its store page makes the claim.

### 3. How a model is written

- **Evidence names a thing that exists,** not a verdict: "the signed clinical review
  record of the activity catalogue", not "the catalogue was reviewed".
- **A strategy says what is compared with what.** It can fail.
- **One leg per independent condition,** each with its own intermediate conclusion, so
  that a failure names the condition.
- **Each file opens with a comment** citing the ADRs and product decisions it serves.
- **Evidence shared by two models carries the same label,** character for character:
  the compiler merges identical labels when models are assembled, and it is checked once.
- **A model is added together with the first evidence its leaves name.** No model points
  at things that do not exist yet.

An illustration, which the compiler accepts, of the shape intended. It is not the final
model:

```jd
/**
 * Claim argument: the activities Calliope suggests have been reviewed.
 * Rationale: ADR-0004, ADR-0008, and the product decision that clinical review is a
 * release gate.
 */
justification activities_reviewed {
  conclusion c is "The activities this release can suggest have been reviewed"
  strategy s_reviewed is "A catalogue is reviewed when a clinician approved its exact content, each activity says when it must not be suggested, and a native speaker approved each language"

  sub-conclusion sc_clinical is "A clinician approved the exact content of the shipped catalogue"
  strategy s_clinical is "Confront the content hash of the shipped catalogue with the hash named in the clinical review record"
  evidence e_catalogue is "The activity catalogue shipped in this release"
  evidence e_clinical is "The signed clinical review record of the activity catalogue"

  sub-conclusion sc_contra is "Every activity says when it must not be suggested"
  strategy s_contra is "Confront each activity of the shipped catalogue with the catalogue schema; none has an empty contraindication list"
  evidence e_schema is "The catalogue schema and its contraindication field"

  sub-conclusion sc_language is "A native speaker approved the catalogue in each language it ships in"
  strategy s_language is "Confront the languages of the shipped catalogue with the language review records; each language has a record naming the same content hash"
  evidence e_language is "The signed language review records of the activity catalogue"

  s_reviewed supports c
  sc_clinical supports s_reviewed
  sc_contra supports s_reviewed
  sc_language supports s_reviewed
  s_clinical supports sc_clinical
  e_catalogue supports s_clinical
  e_clinical supports s_clinical
  s_contra supports sc_contra
  e_catalogue supports s_contra
  e_schema supports s_contra
  s_language supports sc_language
  e_catalogue supports s_language
  e_language supports s_language
}
```

Editing one activity changes the catalogue's hash; the record no longer matches; the
clinical leg fails, and the release with it.

### 4. Evidence is tied to a version and to a date

- A review record names the content hash of what was reviewed. A review of another
  version supports nothing.
- Evidence that ages carries its date, and the step that reads it sets how old it may
  be: the verification of a helpline, the provider's terms.
- Records made by people are files in this repository. The repository is public, so a
  record shows about its reviewer only what the reviewer agreed to publish. What a
  record contains and how it is signed belong to the ADR on the clinical review process.

### 5. Where things live

| Path | Content |
| --- | --- |
| `justifications/` | One `.jd` file per claim, and `release.jd` that assembles them |
| `justifications/steps/` | The Python step libraries that inspect the evidence |
| `justifications/README.md` | The conventions of rule 3, as the project's own stated practice |

The step libraries are product code and follow the normal quality gate.

### 6. When the pipeline runs them

| Moment | What runs | Effect of a failure |
| --- | --- | --- |
| Pull request | The compiler's diagnostics on every model; the runner in dry-run mode, which checks that models and steps agree | Blocks the merge |
| `dev` | The full run | Reported, not blocking: it shows what the next release still lacks |
| Release tag | The full run, in strict mode | The release stops, and the report names the failing leg |

The diagram of each justification, coloured by the run, is published with the release. A
person can see what a claim rests on, and that it held for the version they installed.

The versions of the compiler and of the runner are pinned in the pipeline.

## Consequences

- **Positive:** "clinical review is a release gate" is enforced by the pipeline, not by
  memory.
- **Positive:** the argument behind each claim is a short text that a clinician can read
  and challenge.
- **Positive:** writing a model shows early what the architecture must provide: a
  versioned catalogue with a content hash, review records as files, one place where
  consent is checked, an evaluation set per language.
- **Positive:** publishing the diagrams makes the product's claims inspectable, which
  suits a product that asks for trust.
- **Negative:** a second language and toolchain in the repository, Python for the steps,
  next to Dart.
- **Negative:** a model can be well formed and still argue badly. The compiler does not
  judge whether the legs are sufficient; people do, in review.
- **Negative:** a step that inspects the wrong thing gives a false sense of safety. Steps
  need tests and review like any other code.
- **Negative:** labels carry meaning for the compiler. Rewording a shared label changes
  how models merge, so a wording change is reviewed as a change to the argument.
- **Negative:** some evidence lies outside the repository, such as a provider's contract.
  The model can point at a dated copy of its terms, not at the contract itself.
- **Negative:** a dependency on a tool with a small community. The models are plain text
  and the steps ordinary scripts, so the checks could be run without it if needed.
- **Follow-up:** the ADR on the clinical review process (content and signature of a
  record); the catalogue ADR (versioning and hash); the release process ADR (where the
  run sits, how the tools are installed); `justifications/README.md` when the first model
  is written.

## Validation

Before the first release, a rehearsal shows that the gate works: change one activity
after its review and confirm that the release run fails on the clinical leg and names it.
Do the same with an expired helpline verification.

Revisit if the models are not kept up to date, if their failures are routinely
overridden, or if the team finds that plain pipeline checks would serve as well.
