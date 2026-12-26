# MyFriendz — Compose Multiplatform Migration Plan

## Current State

### Architecture
- **Single module**: `app` (no multi-module setup)
- **Package**: `com.egarcia.myfriendz`
- **Pattern**: Clean Architecture (presentation → domain → data) with feature-based folder organization
- **UI**: XML layouts + Fragments + Navigation Component + SafeArgs + Data Binding
- **State**: StateFlow in ViewModels, sealed UI state classes
- **DI**: Hilt 2.58 (Application, Activity, Fragment injection)
- **Database**: Room 2.7.2 (stable Android line), schema version 1, single entity `Friend`, `exportSchema = false`
- **Async**: Kotlin Coroutines, `viewModelScope`

### Data Model (Room, schema version 1)
- **Friend** (table `friends`): `uuid` (PK, auto-gen), `name`, `lastContacted` (LocalDate via TypeConverter), `frequency` (String), `phone`, `email`, `comments`
- **Cadence** enum (WEEKLY, BIWEEKLY, MONTHLY, CUSTOM) and `CustomCadence` data class exist on local commit `7eebd7c` of branch `feat/contact-tags-filtering`. **These commits do not exist on origin/master; they are local-only.**
- **Tag** and **FriendTag** entities exist on local commit `151a76d` of branch `feat/contact-tags-filtering`. **These commits do not exist on origin/master; they are local-only.**

### Screens (4 Fragments)
1. **FriendsListFragment** — starts destination, RecyclerView with color-coded last-contacted status
2. **FriendDetailsFragment** — shows friend details with call/email/edit actions
3. **AddFriendFragment** — add new friend form
4. **EditFriendFragment** — edit existing friend form

### Navigation
- `app/src/main/res/navigation/navigation.xml` — NavHostFragment in `activity_main.xml`
- SafeArgs plugin for type-safe navigation with integer arguments

### Dependencies (Android-only)
- `androidx.navigation.*` (Navigation Component, SafeArgs)
- `androidx.appcompat`, `androidx.constraintlayout`, `androidx.core.ktx`
- `androidx.lifecycle.viewmodel-ktx` (ViewModel, LiveData)
- `androidx.room.*` (Room runtime, compiler, ktx) — Room 2.7.2 (gradle/libs.versions.toml line 19)
- `com.google.dagger:hilt-*` (Hilt Android, compiler, testing)
- `androidx.preference.ktx`
- `androidx.legacy.support.v4`
- `androidx.espresso.core`, `androidx.junit` (testing)
- `io.mockk:mockk` (testing)
- `com.googlecode.libphonenumber` (phone number parsing)
- `junit:junit` (testing)
- `androidx.arch.core:core-testing` (testing)
- `org.jetbrains.kotlinx:kotlinx-coroutines-test` (testing)

### Tests
- Unit tests: JUnit 4 + MockK + coroutines-test for ViewModels (FriendsList, AddFriend, EditFriend, FriendsDetail)
- Instrumented test: `ExampleInstrumentedTest.kt` (placeholder)
- No UI tests (Espresso)

### Permissions
- None requested (no camera, location, contacts, notification permissions)

### Background Work
- None (no WorkManager, no services, no alarms, no BroadcastReceivers)

### Git remote (origin)
- `origin` → `git@github.com:e-Garcia/myfriendz.git` (fetch and push). The branch `feat/contact-tags-filtering` exists locally but has **never been pushed** to origin.

### Local commits on `feat/contact-tags-filtering` (not on origin/master)

Listed by: `git log --oneline origin/master..feat/contact-tags-filtering`

1. `7eebd7c` — Adds `Cadence` enum (WEEKLY, BIWEEKLY, MONTHLY, CUSTOM) and `CustomCadence` data class for reminder domain model. Pure Kotlin, no Android imports. **These commits do not exist on origin/master.**
2. `151a76d` (WIP) — 12 files, 1494 insertions: Tag/FriendTag entities, TagDao, TagRepository/TagRepositoryImpl, TagUseCase/GetAllTags, plus AGENTS.md, CLAUDE.md, .promptpilot files, and a 942-line phase-2 plan. Local-only feature work. **These commits do not exist on origin/master.**

### Existing product roadmap (from `docs/feature-roadmap.md`)
- Phase 0: Stabilize (done)
- Phase 1: Requirements/docs (done)
- Phase 2: Reminder domain model and due UI (Cadence + Tag work in local commits)
- Phase 3: Interaction history (planned)
- Phase 4: Android scheduled reminders + notifications (planned)
- Phase 5: External app communication (planned)
- Phase 6: Future in-app communication (planned)

## Target Layout (per multiplatform.md MP-10)

```
myfriendz/
├── build.gradle.kts          (root, plugins)
├── gradle/libs.versions.toml  (version catalog)
├── settings.gradle.kts        (include ':androidApp', ':shared')
├── shared/
│   └── build.gradle.kts       (commonMain, androidMain source sets)
│       └── src/commonMain/kotlin/com/egarcia/myfriendz/
│           ├── domain/         (UseCases, Repository interfaces, models)
│           ├── data/           (Repository implementations — platform-specific)
│           ├── ui/             (Compose composables, viewmodels)
│           └── navigation/     (Compose navigation graph)
└── androidApp/
    └── build.gradle.kts       (Android application plugin)
        └── src/main/
            └── java/.../MyFriendzApplication.kt  (HiltAndroidApp or Koin)
            └── java/.../MainActivity.kt          (Compose setContent)
```

### Source sets
- `:shared/commonMain` — domain layer, data models, use cases, repository interfaces, Compose UI, ViewModels
- `:shared/androidMain` — Android-specific code (Hilt setup, Room database builder, Android permissions)
- `:androidApp` — Android shell (Application, MainActivity, compose resources)

## Library Replacements

| Current (Android-only) | Replacement (common) | Notes |
|------------------------|---------------------|-------|
| AndroidX Navigation + SafeArgs | `navigation-compose` (Compose Multiplatform) | Compose-native, no SafeArgs needed |
| Data Binding | Compose declarative UI | No XML layouts needed |
| RecyclerView + ListAdapter | `LazyColumn` + `items()` | Compose-native list |
| Fragments | Compose `@Composable` functions | No Fragment lifecycle |
| Hilt (Android DI) | Koin (multiplatform DI) or constructor DI | Koin has MP support; or keep Hilt for androidApp only and use constructor DI in common |
|- **Room 2.7.2 (Android)** | **Room 2.7.2 (KMP)** — see Database Strategy below | Room 2.7.2 ships `room-runtime-iosarm64` and `room-runtime-jvm` (confirmed in `group-index.xml`). It supports Android, iOS arm64, and JVM targets. Room 3.x (stable 3.0.3+, Sept 2026) is a separate later upgrade with additional targets (JS/Wasm) and API changes (KSP-only, coroutine-only DAOs). See Database Strategy. |
| libphonenumber (Android) | Kotlin port or common Kotlin impl | `phonenumbers` Kotlin wrapper exists |
| androidx.lifecycle.* | `kotlinx-coroutines` + `lifecycle-compose` (MP) | Compose Multiplatform lifecycle |
| androidx.core.ktx | Compose Multiplatform core | Part of the Compose MP SDK |
| androidx.appcompat, constraintlayout | Compose Multiplatform | Replaced by Compose |

### DI Strategy
- **Option A (recommended)**: Use Koin for commonMain (multiplatform-supported) + Hilt only in androidApp for Android-specific bindings (Room, Application context).
- **Option B**: Constructor DI in commonMain (no DI framework), Hilt only in androidApp.
- **Decision**: Koin is the better fit for multiplatform. See open decision #1.

### Database Strategy
- **Room 2.7.2 (current, recommended for migration)**: The Android line (`androidx.room.*`). Room 2.7.2 ships `room-runtime-iosarm64` and `room-runtime-jvm` (confirmed in `group-index.xml` at `dl.google.com/android/maven2/androidx/room/group-index.xml`). It supports Android, iOS arm64, and JVM targets — making it a first-class multiplatform library. The `SQLiteDriver` API is available in 2.7.2. Use Room 2.x for the KMP migration.
- **Room 3.x (later upgrade, not required for KMP)**: The KMP-first line (`androidx.room3.*`). Stable as of 2026-09-09 (version 3.0.3). Adds JS/Wasm targets, KSP-only compilation, and coroutine-only DAOs. A separate future upgrade when these features are needed.
- **SQLDelight (alternative)**: A mature multiplatform database option with a different API. Use only if Room 2.7.2 does not meet a specific requirement.
- **Decision**: Keep Room 2.7.2 for the KMP migration (move to KMP setup). Define entities, DAOs, and schema in commonMain; provide platform-specific `SQLiteDriver` in `androidMain` source set. Room 3.x is a separate later upgrade with its own justification (JS/Wasm targets, KSP-only, coroutine-only DAOs).

#### Migration and Data Safety (critical — user's only copy of friends list)
- **Current state**: `@Database(entities = [Friend::class], version = 1, exportSchema = false)` (FriendDatabase.kt line 12). No schema export.
- **`fallbackToDestructiveMigration()` is NEVER acceptable** for this app. The documentation states: *"Setting this option in your app's database builder means that Room permanently deletes all data from the tables in the user's database when it needs to perform a migration and there's no defined migration path."* (developer.android.com/training/data-storage/room/migrating-db-versions)
- **Required approach**:
  1. Before any migration work: export the current v1 schema (`exportSchema = true` in `@Database` annotation) and verify the exported JSON matches the current Friend entity.
  2. Write and test a migration from v1 to v2 for every subsequent schema version (v1→v2, v2→v3, etc.).
  3. Use `MigrationTestHelper` (Room 3.x) or `MigrationTestHelper` (Room 2.x) to verify each migration on the JVM before shipping.
  4. For the Tag/FriendTag addition: a proper v1→v2 migration that creates the new tables without dropping Friend.

## Data Preservation

### applicationId
- **Unchanged**: `com.egarcia.myfriendz`
- Existing installed APKs will update over the new APK without data loss.

### Signing
- **Unchanged**: Same debug/release signing keys.
- Fleet uses a shared debug keystore (AND-B7). The same keystore must be used for the migrated APK.

### Room Schema Preservation (critical)
- **Current schema**: version 1, single `Friend` entity, `exportSchema = false`.
- **Action**: Set `exportSchema = true` in `@Database` annotation before any migration work. Export the v1 schema file. Write and test a v1→v2 migration that adds Tag and FriendTag tables (if included).
- **Tag/FriendTag note**: These entities exist only on local commits not on origin/master. Whether to include them in the first Compose migration is an owner decision (see Open Decisions #3).

## Test Strategy

### Unit Tests (commonMain)
- Test ViewModels with mocked repositories (MockK).
- Test UseCases with mocked repositories.
- Test domain models (Cadence, CustomCadence) without Android dependencies.
- Use `kotlinx-coroutines-test` with `StandardTestDispatcher`.

### UI Tests (androidMain)
- Compose UI tests using `runComposeUiTest` (desktop JVM target for CI).
- Test navigation between screens.
- Test state flow emission.

### Instrumented Tests (Android)
- Keep existing Espresso tests if needed (migrate to Compose testing).

### CI (per multiplatform.md MP-02)
- **Stage 0 (new)**: Add CI configuration with GitHub Actions (`.github/workflows/`). The repository has no CI yet. CI must verify: `./gradlew assembleDebug`, unit tests, lintDebug on every push.
- Android: `./gradlew assembleDebug`, unit tests, lintDebug.
- Desktop (when added): `./gradlew desktopJar`.
- iOS (when added): compile iOS target.

## Risks

1. **Hilt → Koin migration**: Hilt is deeply integrated (Application, Activity, Fragment injection points). Migrating all injection points to Koin is non-trivial. **Mitigation**: Keep Hilt in androidApp for Android-specific bindings, use Koin or constructor DI in commonMain.

2. **Navigation Component → Compose Navigation**: SafeArgs generates type-safe directions. Compose Navigation uses `NavHost` with composable lambdas — no generated code, but all navigation calls must be rewritten. **Mitigation**: Rewrite navigation screen by screen, test each screen before moving to the next.

3. **Data Binding → Compose**: All XML layouts (6 files) must be rewritten as Compose composables. Data Binding expressions (two-way binding, binding adapters) must be replaced with Compose state management. **Mitigation**: Rewrite screen by screen, starting with the simplest (AddFriend, EditFriend), then Details, then List.

4. **Room for multiplatform**: Room 2.7.2 ships `room-runtime-iosarm64` and `room-runtime-jvm` (confirmed in `group-index.xml`). It supports Android, iOS arm64, and JVM targets — making it a first-class multiplatform library. **Mitigation**: Keep Room 2.7.2 for the KMP migration. Define entities, DAOs, and schema in commonMain; provide the driver per platform (`BundledSQLiteDriver` or `AndroidSQLiteDriver` in androidMain, `NativeSQLiteDriver` or `BundledSQLiteDriver` in iosMain). Room 3.x is a separate later upgrade (JS/Wasm targets, KSP-only, coroutine-only DAOs) if needed in the future.

5. **`java.time` in commonMain**: The codebase uses `java.time.LocalDate` in Friend.kt, Converters.kt, and FriendUseCase.kt. `commonMain` cannot import `java.*` classes (iOS, JS, Wasm targets have no JVM). **Mitigation**: Replace `java.time.LocalDate` with `kotlinx.datetime.LocalDate` (from `kotlinx-datetime` library). The Converters.kt TypeConverter pattern (serialize to ISO-8601 string, deserialize back) remains the same — just use `kotlinx.datetime.format` instead of `java.time.format`. The stored string values in SQLite remain readable as ISO-8601 date strings regardless of which library produced them.

6. **Test coverage regression**: Current unit tests cover ViewModels but not UI. Compose UI tests are needed. **Mitigation**: Write Compose UI tests for each screen as it is migrated.

7. **Local commits on feature branch**: The Tag/FriendTag system and Cadence enum are local-only (on branch `feat/contact-tags-filtering` which is local only and not pushed). **Mitigation**: Whether to bring these commits into the migration is an owner decision (see Open Decisions #3). If included, they must be merged into origin/master first, or carried forward as new commits on the migration branch.

8. **No CI configured**: The repository has no CI yet. **Mitigation**: Add CI as the very first step (Stage 0).

## Open Decisions for the Owner

1. **DI framework for commonMain**: Koin (multiplatform-supported) vs. constructor DI (no framework) vs. keep Hilt for Android-only? Recommended: Koin for commonMain, Hilt for androidApp Android-specific bindings.

2. **Room version**: Keep Room 2.7.2 (multiplatform — ships `room-runtime-iosarm64` and `room-runtime-jvm` per `group-index.xml`) vs. migrate to Room 3.x (later upgrade, adds JS/Wasm, KSP-only, coroutine-only DAOs)? Recommended: Keep Room 2.7.2 for the KMP migration; Room 3.x is a separate later upgrade with its own justification.

3. **Room schema migration for Tag/FriendTag**: Add Tag/FriendTag entities in the first Compose migration (requires v1→v2 migration) or wait until a later stage? **Owner decision**: The Tag/FriendTag entities exist only on local commits (`7eebd7c`, `151a76d`) on branch `feat/contact-tags-filtering` which is local only and not pushed. The local branch contains Cadence enum, CustomCadence data class, Tag/FriendTag entities, TagDao, TagRepository/TagRepositoryImpl, TagUseCase/GetAllTags. On origin/master (the base of this worktree), only FriendRepository.kt and FriendUseCase.kt exist in the domain layer. **Decision required: bring these local commits into the migration (merge into origin/master first), or discard them entirely.**

4. **Cadence enum in Friend entity**: The current `Friend.frequency: String` is a raw string. The local commit adds a `Cadence` enum. Should the migration replace `frequency: String` with `cadence: Cadence` in the Friend entity (requires schema migration), or keep them separate? Recommended: Replace `frequency` with `cadence` in the same stage as the Compose migration (requires v1→v2 migration), if the owner decides to include the local commits.

5. **Tag system scope**: The local Tag/FriendTag system adds tagging capability. Should this be included in the Compose migration (requires schema migration) or deferred to a later stage? Recommended: Include in the Compose migration if the owner decides to bring in the local commits.

6. **iOS target timeline**: When is the iOS target needed? This affects the database and DI decisions. Recommended: Android first, iOS when requested.

7. **Desktop target timeline**: When is the desktop target needed? Recommended: Android first, desktop when requested.

8. **`java.time` replacement**: Replace `java.time.LocalDate` with `kotlinx.datetime.LocalDate` in commonMain. The stored ISO-8601 strings in SQLite remain human-readable regardless of which library produced them.

## Migration Order (Recommended)

1. **Stage 0 — CI + schema baseline**: Add CI configuration (GitHub Actions, `.github/workflows/`). Export the current v1 Room schema (`exportSchema = true`). Verify the exported schema matches the Friend entity. **Outcome: CI green on origin/master, v1 schema exported.**

2. **Stage 1 — Separate layers**: Ensure domain layer (UseCases, Repository interfaces) is clean and testable. Ensure ViewModels are platform-agnostic (no Android imports). Add unit tests for any gaps. Replace `java.time.LocalDate` with `kotlinx.datetime.LocalDate` in the files that will become shared (Friend.kt, FriendUseCase.kt, Converters.kt). **Outcome: same `com.egarcia.myfriendz` package, same `applicationId`, same APK, but with clean layer separation and no `java.time` in the future shared module.**

3. **Stage 2 — Create `:shared` + `:androidApp`**: Create `:shared` module with `commonMain` source set. Move platform-agnostic code (domain, data models, use cases, repositories) into `:shared`. Create `:androidApp` module as the Android shell (Application, MainActivity). Keep Room 2.7.2 (multiplatform — `room-runtime-iosarm64`, `room-runtime-jvm` confirmed). Define entities, DAOs, and schema in commonMain; provide the driver per platform (`BundledSQLiteDriver` or `AndroidSQLiteDriver` in androidMain). Keep existing XML screens and Fragments unchanged — UI migration is in Stage 3. **Outcome: `:shared` + `:androidApp` modules, Room 2.7.2 with schema export, schema unchanged at v1, XML UI preserved.**

4. **Stage 3 — Compose UI migration (screen by screen)**:
   1. Migrate FriendsList screen to Compose (RecyclerView → LazyColumn).
   2. Migrate FriendDetails screen to Compose.
   3. Migrate AddFriend screen to Compose.
   4. Migrate EditFriend screen to Compose.
   Replace Fragments + Navigation Component with Compose Navigation. Replace Data Binding with Compose UI. **Outcome: All screens use Compose; no XML layouts remain.**

5. **Stage 4 — Optional: Include local commits**: If the owner decides to bring in the Tag/FriendTag system and Cadence enum, add v1→v2 (or v2→v3) migration with proper `MigrationTestHelper` tests. **Outcome: Tag system and Cadence enum in production.**

6. **Stage 5 — Add iOS target** (optional, future)
7. **Stage 6 — Add desktop target** (optional, future)

Each stage must build and ship a working Android APK. No stage ships a broken app.
