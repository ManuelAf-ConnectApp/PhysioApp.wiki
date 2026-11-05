> Technical and functional reference for this repository. The project is **pre-alpha**: do not use it with real patient data until testing, security review and each clinic's legal adaptation are complete.

Spanish version: [Wiki.md](Wiki.md).

## Contents

- [Purpose and scope](#purpose-and-scope)
- [Platforms and principles](#platforms-and-principles)
- [Functional flows](#functional-flows)
- [Architecture](#architecture)
- [Data model](#data-model)
- [Security and privacy](#security-and-privacy)
- [Getting started](#getting-started)
- [Quality, testing and CI](#quality-testing-and-ci)
- [Distribution](#distribution)
- [Limitations and pre-deployment work](#limitations-and-pre-deployment-work)
- [Contributing](#contributing)

## Purpose and scope

PhysioApp is an **offline-first** application for physiotherapists and physiotherapy clinics. On a tablet only, it manages local accounts, professionals, patients, clinical reports and payment receipts, with PDF export for reports and receipts.

There is no backend, synchronisation, cloud service, analytics, telemetry or Android `INTERNET` permission. One device can contain several accounts; every professional sees the patients on that device, while each report and receipt records its author and only that author can modify or void it.

Receipts are internal payment documents, **not tax invoices**. Tax adaptation, consent wording and data-protection obligations are the responsibility of the organisation deploying the application in a clinic.

## Platforms and principles

| Area | Current status |
|---|---|
| Android | Tablets only, `minSdk 26`, `targetSdk 36`; not offered for phones. |
| iPadOS | iPad only; deployment target 18.2. |
| Layout | Compose Multiplatform, adaptive to portrait, landscape, Split View and multi-window. |
| Languages | Spanish and English shared resources. |
| Persistence | SQLite through SQLDelight, encrypted with SQLCipher. |

The UI has Home, Profile and Settings, plus eight shortcuts to create and search patients, professionals, reports and receipts. Where appropriate, landscape shows list and detail side by side; portrait opens detail as its own screen.

## Functional flows

### Access and account

1. Registration asks for first name, last names, email and a password. Passwords require at least 12 characters with uppercase, lowercase, digit and symbol.
2. A recovery code is displayed once after registration. It is not copied to the clipboard and cannot be viewed later.
3. The first sign-in requires completing the professional record: Spanish ID, professional association and licence number.
4. Password recovery uses email, the one-time recovery code and a new password, then creates a different recovery code.
5. Five failed attempts lock access for five minutes. Sessions expire after five minutes of inactivity, including after an app restart.
6. Settings can change the password and regenerate the recovery code; five incorrect current passwords also trigger the lockout.

### Professionals and patients

- Professionals can be created, searched with one criterion, edited, archived or restored. They can only be permanently deleted if they have no account, reports or receipts.
- Patients accept Spanish ID, passport or another identity document. Search by document, full name or email ignores case and accents.
- Creating a patient requires consent signed by the patient or their legal representative. Signatures are retained as history and can be renewed without losing earlier ones.
- Archiving is the normal removal action; physical deletion is permitted only when no reports or receipts reference the record.

### Reports and receipts

| Item | Main rules |
|---|---|
| Clinical report | Random `INF-XXXXXXXX` code, an active patient selected from suggestions, and the signed-in professional as author. Only the author may edit or void it; earlier versions are retained and it is never deleted. |
| Receipt | Gapless yearly number, such as `2026-000001`. Stores issuer, patient, concept, amount in cents, payment state and optional payment method. Only the author can change its state or void it; it is neither edited nor deleted. |
| PDF | Any professional can export the current report or receipt. A warning appears before sharing or saving because the file leaves the app's protection. |
| Backup | Creates a `.physiobackup` file encrypted with an unstored password. Restore replaces all tablet data after credential checks and confirmation. |

## Architecture

The shared code uses **Kotlin Multiplatform**, modular Clean Architecture and MVI. The `verifyModuleBoundaries` task prevents modules from declaring dependencies across unauthorised layers at build time.

```mermaid
graph TD
  APP[":composeApp\nAndroid/iOS entry points and DI composition"] --> FEATURE[":feature:*\nMVI screens"]
  APP --> DATA[":data:*\nRepositories"]
  APP --> CORE[":core:*\nInfrastructure"]
  APP --> PRESENTATION[":presentation\nShell and navigation"]
  FEATURE --> DOMAIN[":domain:*\nModels, contracts and use cases"]
  FEATURE --> RES[":commonResources\nResources and theme"]
  PRESENTATION --> DOMAIN
  PRESENTATION --> RES
  DATA --> DOMAIN
  DATA --> CORE
```

| Layer or module | Responsibility |
|---|---|
| `:composeApp` | `MainActivity`, `MainViewController`, Koin composition and the database passphrase provider. It is the only root allowed to depend on every other layer. |
| `:presentation` | Main shell, bars, routes, navigation back stack and inactivity lock. |
| `:feature:*` | Self-contained MVI flows: splash, login, registration, onboarding, recovery, home, profile, settings, professionals, patients, reports, receipts and backup. |
| `:domain:*` | Models, repository contracts, validation and use cases. It does not depend on infrastructure. |
| `:data:*` | Repository implementations for authentication, professionals, patients, reports, receipts and backups. |
| `:core:database` | SQLDelight driver, SQLCipher, schema, backups and clock abstractions. |
| `:core:crypto` / `:core:storage` | Cryptographic primitives and KVault over Keystore/Keychain. |
| `:core:mvi`, `:core:pdf`, `:core:uitest` | MVI base, common PDF generator and UI-test support. |
| `:commonResources` | Theme, reusable components, adaptive layout, export, signature and English/Spanish texts. |
| `build-logic` | Gradle convention plugins and module-boundary validation. |

The dependency rules are intentionally strict: `domain` only depends on `domain`; `data` can use `domain` and `core`; a `feature` can use domain, resources, MVI and PDF; `presentation` uses domain and resources. The source of truth is [`ModuleBoundaries.kt`](build-logic/src/main/kotlin/physioapp/convention/ModuleBoundaries.kt).

### Stack

| Area | Current technology and version |
|---|---|
| Language and build | Kotlin 2.3.21, Gradle 9.6, Android Gradle Plugin 9.5.0, JDK 21 |
| UI and navigation | Compose Multiplatform 1.11.0, Material 3 1.10.0-alpha05, Navigation3 1.1.1 |
| State and DI | In-house MVI and Koin 4.2.1 |
| Data | SQLDelight 2.3.2 and SQLCipher 4.17.0 |
| Local security | JCA / CommonCrypto-Security APIs and KVault 1.12.0 |
| Quality | detekt 1.23.8 and Kover 0.9.9 |

Versions live in [`gradle/libs.versions.toml`](gradle/libs.versions.toml); the Gradle wrapper is pinned in [`gradle/wrapper/gradle-wrapper.properties`](gradle/wrapper/gradle-wrapper.properties).

## Data model

The v1 schema lives in [`core/database/src/commonMain/sqldelight/`](core/database/src/commonMain/sqldelight/). It uses text UUIDs, enabled foreign keys and monetary amounts in cents.

| Table | Purpose |
|---|---|
| `account` | Local credentials, lockout and professional-record link. |
| `professional` | Professional information, association, licence number and archive state. |
| `patient` | Patient record and archive state. |
| `patient_signature` | Consent, signer, PNG image and consent-text version. |
| `clinical_report` | Report header and status. |
| `clinical_report_version` | Immutable content history for each report. |
| `invoice_series` | Last issued number for each year. |
| `invoice` | Receipts, copied issuer/patient data, payment state and voiding. |

The [`1.db`](core/database/src/commonMain/sqldelight/databases/1.db) snapshot validates future migrations through `./gradlew verifySqlDelightMigration`. Once a version has been distributed, every schema change requires a compatible migration.

## Security and privacy

- The database is protected by SQLCipher with a random 256-bit passphrase. The key resides in Android Keystore or iOS Keychain; on iOS it is `WhenUnlockedThisDeviceOnly`.
- Passwords are normalised to Unicode NFC and derived using PBKDF2-HMAC-SHA256, 600,000 iterations and a random 16-byte salt. Comparisons are constant time.
- Recovery codes have 100 bits, are retained only as hashes and are one-time use.
- Android disables system backups and device-to-device transfer; iOS excludes the database from system backups and protects its files while the device is locked.
- App backups use a different password, PBKDF2-HMAC-SHA512 with 256,000 iterations and authenticated SQLCipher pages. The backup password is never retained.
- Android enables `FLAG_SECURE`; iPad shows a neutral cover when backgrounded, screen-recorded or mirrored. iOS does not allow apps to prevent screenshots.
- PNG signatures remain inside the encrypted database. PDFs are generated temporarily in private storage, deleted after their export lifecycle and are not password-protected.
- No logs contain personal or clinical data. Sensitive models and states hide such values in `toString()`.

The detailed policy and responsible-disclosure channel are in [SECURITY.md](SECURITY.md). Do not report vulnerabilities through public issues.

## Getting started

### Requirements

- Android Studio with the Kotlin Multiplatform plugin for Android development.
- Xcode for iPadOS. The first build downloads the `SQLCipher.swift` Swift package pinned in `Package.resolved`.
- JDK 21, resolved by the configured Gradle toolchain.

There are no API keys, backend URLs or telemetry DSNs to configure. The app version comes from `-PreleaseVersionName`, with initial value `1.0`.

```sh
git clone https://github.com/ManuelAf-ConnectApp/PhysioApp.git
cd PhysioApp

# Android
./gradlew :composeApp:assembleDebug

# Kotlin/Native framework for the Apple Silicon iPad simulator
./gradlew linkDebugFrameworkIosSimulatorArm64
```

For iPadOS, open `iosApp/iosApp.xcodeproj` in Xcode and run the `iosApp` scheme on an iPad simulator. An unsigned command-line build is:

```sh
xcodebuild -project iosApp/iosApp.xcodeproj -scheme iosApp -sdk iphonesimulator \
  -destination "generic/platform=iOS Simulator" ARCHS=arm64 CODE_SIGNING_ALLOWED=NO build
```

## Quality, testing and CI

| Command | Purpose |
|---|---|
| `./gradlew testAndroidHostTest testDebugUnitTest` | Unit, repository, schema and UI tests on JVM/Robolectric. |
| `./gradlew iosSimulatorArm64Test` | Shared and UI tests in the iOS simulator; requires macOS. |
| `./gradlew :core:database:connectedAndroidDeviceTest` | Android database-encryption tests; requires an emulator or device. |
| `./gradlew verifySqlDelightMigration` | Validates schema migrations. |
| `./gradlew build` | Compilation, Android lint, tests and module boundaries. |
| `./gradlew detekt` and `./gradlew -p build-logic detekt` | Static analysis for app and build logic. |
| `./gradlew koverHtmlReport` | Aggregated report at `build/reports/kover/html`. |

UI tests live in `commonTest`, end in `UiTest`, and run on both platforms through `:core:uitest`. They use the real Koin modules with fake repositories and test resources to remain independent of the active language.

GitHub Actions runs build, Android lint and tests, detekt, Kover and iOS-target compilation on every push and pull request. Its definition is [`.github/workflows/ci.yml`](.github/workflows/ci.yml).

## Distribution

A `vX.Y.Z` tag starts the release pipeline. The version name and version code are derived from that tag.

| Platform | Output | Required secrets |
|---|---|---|
| Android | Signed AAB published in the GitHub Release | `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD` |
| iOS | TestFlight-ready `.ipa` published in the GitHub Release | `IOS_CERTIFICATE_BASE64`, `IOS_CERTIFICATE_PASSWORD`, `IOS_PROVISIONING_PROFILE_BASE64`, `IOS_TEAM_ID` |

Secrets are validated before building. Never put them in Gradle files, source code or versioned documentation.

## Limitations and pre-deployment work

Before deploying the app, the clinic must:

1. Replace the sample consent with clinic-approved wording and update its version.
2. Confirm whether the internal receipt suits its tax workflow; otherwise adapt the solution or issue invoices elsewhere.
3. Configure its own distribution identifiers, team and certificates.
4. Agree where encrypted backups are stored and how their passwords are safeguarded.
5. Complete hands-on testing on Android tablets and iPads: authentication, expiry, signature, PDF, accessibility, backup and restore on another device.

Known limitations include: on-screen keyboard input does not count as activity for the lock; locking can discard unsaved forms; PDFs use standard Helvetica and may degrade characters beyond the western Latin alphabet; backups are manual and a restore replaces all data; iOS cannot prevent a manually taken screenshot.

The implementation plan with decisions D1–D21, phases and remaining work is in [`docs/00-auditoria-y-plan.md`](docs/00-auditoria-y-plan.md) (Spanish).

## Contributing

Before proposing changes, read [CONTRIBUTING.md](CONTRIBUTING.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) and [SECURITY.md](SECURITY.md). The essential rules are:

- Keep the app offline: do not add networking, cloud services, telemetry, analytics or logs containing personal or clinical data.
- Keep secrets in Keystore/Keychain and persistent data in encrypted `PhysioDatabase`.
- Do not weaken cryptography, authentication, password policy or uniform error responses without a reviewed decision.
- Add tests for every behaviour change, preferably in `commonTest`.
- Respect module boundaries and do not silence new detekt findings through baselines.
- Keep `README.md`, `README.es.md`, both Wiki files, the plan and `CHANGELOG.md` in sync whenever a change affects them.

The project is released under the [Apache License 2.0](LICENSE). Attribution and third-party licences are in [NOTICE](NOTICE) and [`docs/licencias-terceros.md`](docs/licencias-terceros.md).
