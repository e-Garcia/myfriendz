# MyFriendz — Compose Multiplatform Migration Plan

## Current State

### Architecture
- **Single module**: `app` (no multi-module setup)
- **Package**: `com.egarcia.myfriendz`
- **Pattern**: Clean Architecture (presentation → domain → data) with feature-based folder organization
- **UI**: XML layouts + Fragments + Navigation Component + SafeArgs + Data Binding
- **State**: StateFlow in ViewModels, sealed UI state classes
- **DI**: Hilt 2.58 (Application, Activity, Fragment injection)
- **Database**: Room 2.7.2, schema version 1, single entity `Friend`
- **Async**: Kotlin Coroutines, `viewModelScope`

### Data Model (Room, schema version 1)
- **Friend** (table `friends`): `uuid` (PK, auto-gen), `name`, `lastContacted` (LocalDate via TypeConverter), `frequency` (String), `phone`, `email`, `comments`
- **Tag** (table `tags`, added in local commit `7eebd7c`): `id` (PK), `name`, `color` (ARGB int)
- **FriendTag** (table `friend_tags`, added in local commit `7eebd7c`): junction table with foreign keys to Friend and Tag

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
- `androidx.room.*` (Room runtime, compiler, ktx)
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

### Local commits on `feat/contact-tags-filtering` (not on origin/master)
1. `7eebd7c` — Adds `Cadence` enum (WEEKLY, BIWEEKLY, MONTHLY, CUSTOM) and `CustomCadence` data class for reminder domain model. Pure Kotlin, no Android imports. **Include in migration.**
2. `151a76d` (WIP) — Adds Tag/FriendTag entities, TagDao, TagRepository/TagRepositoryImpl, TagUseCase/GetAllTags, and a 942-line phase-2 plan. Local-only feature work. **Include in migration.**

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
- `:shared/androidMain` — Android-specific code (Hilt setup, Room database, Android permissions)
- `:androidApp` — Android shell (Application, MainActivity, compose resources)

## Library Replacements

| Current (Android-only) | Replacement (common) | Notes |
|------------------------|---------------------|-------|
| AndroidX Navigation + SafeArgs | `navigation-compose` (Compose Multiplatform) | Compose-native, no SafeArgs needed |
| Data Binding | Compose declarative UI | No XML layouts needed |
| RecyclerView + ListAdapter | `LazyColumn` + `items()` | Compose-native list |
| Fragments | Compose `@Composable` functions | No Fragment lifecycle |
| Hilt (Android DI) | Koin (multiplatform DI) or constructor DI | Koin has MP support; or keep Hilt for androidApp only and use constructor DI in common |
| Room (Android) | SQLDelite (multiplatform) or keep Room for Android | Room for MP is experimental; SQLDelite is more mature for MP |
| libphonenumber (Android) | Kotlin port or common Kotlin impl | `phonenumbers` Kotlin wrapper exists |
| androidx.lifecycle.* | `kotlinx-coroutines` + `lifecycle-compose` (MP) | Compose Multiplatform lifecycle |
| androidx.core.ktx | Compose Multiplatform core | Part of the Compose MP SDK |
| androidx.appcompat, constraintlayout | Compose Multiplatform | Replaced by Compose |

### DI Strategy
- **Option A (recommended)**: Use Koin for commonMain (multiplatform-supported) + Hilt only in androidApp for Android-specific bindings (Room, Application context).
- **Option B**: Constructor DI in commonMain (no DI framework), Hilt only in androidApp.
- **Decision**: Koin is the better fit for multiplatform. See open decision #1.

### Database Strategy
- **Option A (recommended)**: Keep Room for Android target only (androidMain source set). commonMain uses repository interfaces.
- **Option B**: Migrate to SQLDelite for commonMain (true multiplatform database).
- **Decision**: Keep Room for Android first (less risk), migrate to SQLDelite in a later stage if iOS target is needed. See open decision #2.

## Data Preservation

### applicationId
- **Unchanged**: `com.egarcia.myfriendz`
- Existing installed APKs will update over the new APK without data loss.

### Signing
- **Unchanged**: Same debug/release signing keys.
- Fleet uses a shared debug keystore (AND-B7). The same keystore must be used for the migrated APK.

### Room Schema Migration
- Current schema: version 1, single `Friend` entity.
- Local commits added `Tag` and `FriendTag` entities (not on origin/master).
- **Migration path**: If the Room schema version stays at 1, Room will recreate the database on schema mismatch (data loss). To preserve data:
  1. Add `Tag` and `FriendTag` entities to the existing database (version 1 → version 2 migration).
  2. Write a Room migration from version 1 to version 2 that adds the new tables.
  3. If Tag/FriendTag data doesn't exist in production (not on origin/master), a simple `fallbackToDestructiveMigration()` may suffice for development, but a proper migration script is preferred.
- **Decision**: Keep schema version 1 for the first Compose migration (no new entities). Add Tag/FriendTag entities in a later stage with a proper migration (v1 → v2). See open decision #3.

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
- Android: `./gradlew assembleDebug`, unit tests, lintDebug.
- Desktop (when added): `./gradlew desktopJar`.
- iOS (when added): compile iOS target.

## Risks

1. **Hilt → Koin migration**: Hilt is deeply integrated (Application, Activity, Fragment injection points). Migrating all injection points to Koin is non-trivial. **Mitigation**: Keep Hilt in androidApp for Android-specific bindings, use Koin or constructor DI in commonMain.

2. **Navigation Component → Compose Navigation**: SafeArgs generates type-safe directions. Compose Navigation uses `NavHost` with composable lambdas — no generated code, but all navigation calls must be rewritten. **Mitigation**: Rewrite navigation screen by screen, test each screen before moving to the next.

3. **Data Binding → Compose**: All XML layouts (6 files) must be rewritten as Compose composables. Data Binding expressions (two-way binding, binding adapters) must be replaced with Compose state management. **Mitigation**: Rewrite screen by screen, starting with the simplest (AddFriend, EditFriend), then Details, then List.

4. **Room for multiplatform**: Room is Android-only. SQLDelite is the multiplatform alternative but has a different API. **Mitigation**: Keep Room in androidMain for the first stage. Migrate to SQLDelite when iOS target is added.

5. **Test coverage regression**: Current unit tests cover ViewModels but not UI. Compose UI tests are needed. **Mitigation**: Write Compose UI tests for each screen as it is migrated.

6. **Local commits on feature branch**: The Tag/FriendTag system and Cadence enum are local-only. They must be merged into origin/master before migration, or carried forward into the migration. **Mitigation**: Include local commits in the migration (they are legitimate feature work).

## Open Decisions for the Owner

1. **DI framework for commonMain**: Koin (multiplatform-supported) vs. constructor DI (no framework) vs. keep Hilt for Android-only? Recommended: Koin for commonMain, Hilt for androidApp Android-specific bindings.

2. **Database for multiplatform**: Keep Room in androidMain (Android-only) vs. migrate to SQLDelite (true multiplatform)? Recommended: Keep Room for first stage, migrate to SQLDelite when iOS target is added.

3. **Room schema migration for Tag/FriendTag**: Add Tag/FriendTag entities in the first Compose migration (requires v1→v2 migration) or wait until a later stage? Recommended: Add in a later stage after the Compose migration is stable.

4. **Cadence enum in Friend entity**: The current `Friend.frequency: String` is a raw string. The local commit adds a `Cadence` enum. Should the migration replace `frequency: String` with `cadence: Cadence` in the Friend entity (requires schema migration), or keep them separate? Recommended: Replace `frequency` with `cadence` in the same stage as the Compose migration (requires v1→v2 migration).

5. **Tag system scope**: The local Tag/FriendTag system adds tagging capability. Should this be included in the Compose migration (requires schema migration) or deferred to a later stage? Recommended: Include in the Compose migration if it is part of the product roadmap.

6. **iOS target timeline**: When is the iOS target needed? This affects the database and DI decisions. Recommended: Android first, iOS when requested.

7. **Desktop target timeline**: When is the desktop target needed? Recommended: Android first, desktop when requested.

## Migration Order (Recommended)

1. **Separate layers** — Ensure domain is clean, add test gaps (Stage 1).
2. **Create `:shared` + `:androidApp`** — Move domain, models, use cases, repositories to commonMain (Stage 2).
3. **Replace Android-only deps** — Hilt→Koin, Room→keep for Android, libphonenumber→Kotlin impl (Stage 3).
4. **Migrate screens to Compose** — Screen by screen: AddFriend, EditFriend, Details, List (Stage 4).
5. **Add iOS target** (Stage 5, when needed).
6. **Add desktop target** (Stage 6, when needed).

Each stage must build and ship a working Android APK. No stage ships a broken app.
