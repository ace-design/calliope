# Architecture Decision Records

Each file in this directory records one architectural decision: the context, the options
considered, the choice and its consequences. The process is described in
[ADR-0001](0001-record-architecture-decisions.md); new records start from
[template.md](template.md).

## Index

| ADR | Title | Status |
| --- | --- | --- |
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | Accepted |
| [0002](0002-flutter-as-app-framework.md) | Flutter as the app framework | Proposed |

## Backlog

Decisions that are known to be needed and not yet written. The blueprint's
[open decisions](../architecture/blueprint.md#8-open-decisions) section gives the context
for each.

| Topic | Blocks |
| --- | --- |
| Where AI inference runs (device, cloud, or both) | Everything in the AI pipeline, the privacy model, cost |
| Journal storage and encryption at rest | Any persistence code |
| Sync and backup model (none, user's own cloud, Calliope backend) | Account model, backend scope |
| Account and identity model | Backend, onboarding |
| Crisis and safety handling | Any AI feature shipping to users |
| Activity catalogue: curated, generated, or both | Suggestion feature |
| Backend platform, if a backend exists | Sync, cloud AI |
| State management and app structure in Flutter | First line of app code |
| Business model | AI cost envelope, feature gating |
