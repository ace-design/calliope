# Architecture Decision Records

Each file in this directory records one architectural decision: the context, the options
considered, the choice and its consequences. The process is described in
[ADR-0001](0001-record-architecture-decisions.md); new records start from
[template.md](template.md).

## Index

| ADR | Title | Status |
| --- | --- | --- |
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | Accepted |
| [0002](0002-flutter-as-app-framework.md) | Flutter as the app framework | Accepted |
| [0003](0003-github-actions-for-ci-cd.md) | GitHub Actions for CI/CD | Accepted |
| [0004](0004-layered-safety-gate-and-designed-crisis-response.md) | A layered safety gate and a human-written crisis response | Accepted |
| [0005](0005-encrypted-sqlite-database-on-the-device.md) | An encrypted SQLite database on the device | Accepted |
| [0006](0006-encrypted-backup-file-owned-by-the-person.md) | An encrypted backup file that the person owns | Accepted |
| [0007](0007-no-account-and-a-pseudonymous-credential-for-cloud-features.md) | No account, and a pseudonymous credential for cloud features | Accepted |
| [0008](0008-jpipe-justifications-for-the-claims-calliope-makes.md) | jPipe justifications for the claims Calliope makes about itself | Accepted |
| [0009](0009-curated-activity-catalogue-the-model-selects.md) | A curated activity catalogue; the model selects, it does not invent | Accepted |
| [0010](0010-clinical-and-language-review-recorded-against-content-hashes.md) | Clinical and language review, recorded against content hashes | Accepted |
| [0011](0011-releases-start-from-a-tag-and-stop-at-the-testing-tracks.md) | Releases start from a human's tag and stop at the stores' testing tracks | Accepted |
| [0012](0012-sonarqube-cloud-on-top-of-the-dart-toolchain.md) | SonarQube Cloud as the quality gate, on top of Dart's own tools | Accepted |
| [0013](0013-localisation-languages-countries-and-text-direction.md) | Localisation: languages, countries and text direction are separate | Accepted |
| [0014](0014-a-general-wellbeing-app-under-quebec-privacy-law.md) | A general wellbeing app, held to Quebec's privacy law as the baseline | Accepted |

## Backlog

Decisions that are known to be needed and not yet written. The blueprint's
[open decisions](../architecture/blueprint.md#8-open-decisions) section gives the context
for each.

| Topic | Blocks |
| --- | --- |
| How much AI runs on the device, and which cloud model serves those who opt in | Everything in the AI pipeline, cost |
| Trusted contact | The crisis response offering it |
| What changes for users aged 14 to 17 | AI features for teenagers |
| Backend platform, logging and retention | Cloud AI |
| Backup file format | The backup feature |
| Catalogue file format, schema and contraindication tags | The first activity |
| Content updates without an app release | Fast withdrawal of an activity |
| Licence of the content | Publishing the catalogue |
| Reporting a concern about a suggestion | The beta |
| Agreement of the university to publish; person in charge of personal information; developer accounts | The beta |
| Privacy impact assessment, privacy policy and terms of use | The beta |
| Export format | The export feature |
| State management and app structure in Flutter | First line of app code |
| Usage metering and quotas | The closed beta |
