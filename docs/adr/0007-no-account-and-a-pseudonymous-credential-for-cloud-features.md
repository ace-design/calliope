# ADR-0007: No account, and a pseudonymous credential for cloud features

- **Status:** Proposed
- **Date:** 2026-12-06
- **Deciders:** Sébastien Mosser

## Context

The local journal needs no identity: the data is on the phone, backup is a file the
person owns ([ADR-0006](0006-encrypted-backup-file-owned-by-the-person.md)), and there is
one device.

Opt-in cloud analysis does need the backend to know something about who is calling:

- the closed beta is limited to invited testers;
- usage is capped per user, since each analysis costs money;
- later, a subscription must unlock cloud AI for those who pay;
- the backend must not be usable as a free AI service by anyone who extracts its address
  from the app.

Journal text passes through that backend on its way to the model. Whatever identity is
attached to those requests is attached, in effect, to the most sensitive data the product
handles. The less the backend knows about who wrote an entry, the less a breach, a log or
a legal request can reveal.

## Decision drivers

1. The journal works with no account and no network.
2. The backend cannot tie journal text to a name or an email address.
3. Quotas and beta access can be enforced, and abuse limited.
4. A subscription can be added without redesign.
5. Little personal information to hold, secure and answer for.

## Options considered

### A. An account for everyone, at installation

Email and password, or a sign-in through Apple or Google. Familiar, and it makes support,
recovery and several devices straightforward. It collects personal information from
people who will never use a cloud feature, puts a network step before the first entry,
and attaches an identity to every request that carries journal text.

### B. An account only for those who opt in to cloud features

Same as A, limited to the people who need the backend. Better, but the identity is still
attached to journal text exactly where it matters.

### C. No account; a pseudonymous credential created at opt-in

When the person turns on cloud analysis, the app generates a random identifier and a key
pair on the device and registers them with the backend. Registration requires an
invitation code during the beta, and proof from the platform that the request comes from
a genuine copy of the app on a genuine device (App Attest on iOS, Play Integrity on
Android). The backend keeps a usage counter for that identifier and nothing about the
person. A subscription can later be verified from the store's purchase receipt, which
does not require an account of ours either.

### D. No identity at all

The backend accepts requests from any genuine copy of the app. Quotas cannot be attached
to anything stable, and the beta cannot be closed.

## Decision

We adopt option C.

1. **The journal never asks who you are.** No sign-up, no email, no network at first
   launch.
2. **A credential is created only when the person opts in to a cloud feature.** It is a
   random identifier and a key pair generated on the device; the private key stays in
   the platform keystore.
3. **Registration requires an invitation code** during the closed beta, and platform
   attestation. Codes are handed out without recording which code went to whom.
4. **The backend knows the identifier, its quota and its usage.** It holds no name, no
   email address and no device identifier beyond what attestation requires, and it does
   not log network addresses with requests that carry journal text.
5. **Revoking consent to cloud analysis deletes the credential,** on the device and on
   the backend.
6. **A new phone means a new credential.** The credential is not part of the backup.
7. **A subscription, when it comes, is proven by the store's purchase receipt** and
   attached to the credential.
8. **A research study, when it comes, gets its own identifier and its own consent,**
   unrelated to this credential.
9. **Testers are contacted outside the app,** through the channel they were recruited
   by. The app collects no contact details.

## Consequences

- **Positive:** the backend handles journal text without knowing whose it is. A breach
  or a log exposes text, not text with an identity.
- **Positive:** nothing changes for people who use only the local journal.
- **Positive:** very little personal information to store and to answer for.
- **Negative:** pseudonymous is not anonymous. An entry can identify its author by what
  it says, and the backend sees network addresses even if it does not record them. The
  privacy statement must not claim anonymity.
- **Negative:** no account recovery and no support lookup: we cannot find "your account",
  because there is none.
- **Negative:** changing phone resets the quota relationship, which a determined person
  can exploit by reinstalling. Attestation and invitation codes limit it; a small leak
  is accepted.
- **Negative:** attestation depends on Apple's and Google's services, behaves
  differently on each platform, and excludes devices without Google services.
- **Negative:** when a person asks what we hold about them, the honest answer is a
  counter we cannot link to them unless they show the identifier from their app.
- **Follow-up:** the backend ADR (what is logged, what is retained, the provider's
  terms); usage metering and quotas; the invitation process for the beta. If backup on a
  Calliope backend or use on several devices is adopted later, this decision is
  revisited: both need something closer to an account.

## Validation

Tests show that a request without a valid credential or attestation is refused, that a
credential over quota is refused for AI features and nothing else, and that backend logs
contain no journal text and no network address tied to it. This ADR supplies evidence for
the jPipe claim "privacy is ensured".

Revisit if support for testers proves unworkable without a way to identify them, or if a
feature that needs identity across devices is adopted.
