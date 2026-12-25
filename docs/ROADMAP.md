# MyFriendz — Compose Multiplatform Migration Roadmap

## Purpose

Migrate `myfriendz` from a native Android app (XML + Fragments + Navigation Component) to Kotlin Multiplatform with Compose Multiplatform. The Android target ships first; iOS and desktop targets are added later when needed.

## Stages

### Stage 0 — CI + schema baseline (NEW)
- Add CI configuration (`.github/workflows/` or equivalent). The worktree has no `.github` or `.forgejo` directories.
- Configure CI to run: `./gradlew assembleDebug`, unit tests, lintDebug on every push.
- Export the current v1 Room schema: set `exportSchema = true` in the `@Database` annotation, verify the exported JSON matches the current `Friend` entity.
- **Outcome**: CI pipeline green on origin/master; v1 schema file exported and verified.

### Stage 1 — Separate layers + replace `java.time`
- Ensure domain layer (UseCases, Repository interfaces) is clean and testable.
- Ensure ViewModels are platform-agnostic (no Android imports).
- Add unit tests for any gaps.
- Replace `java.time.LocalDate` with `kotlinx.datetime.LocalDate` in the files that will become shared:
  - `Friend.kt` (uses `java.time.LocalDate`)
  - `FriendUseCase.kt` (uses `java.time.LocalDate.now()`)
  - `Converters.kt` (TypeConverter uses `java.time.format.DateTimeFormatter`)
- The Converters.kt pattern (serialize to ISO-8601 string, deserialize back) remains the same — just use `kotlinx.datetime.format` instead of `java.time.format`. The stored string values in SQLite remain human-readable ISO-8601 dates regardless of which library produced them.
- **Outcome**: same `com.egarcia.myfriendz` package, same `applicationId`, same APK, but with clean layer separation and zero `java.time` imports in the future shared module.

### Stage 2 — Create `:shared` + `:androidApp` + keep Room 2.7.2 (multiplatform)
- Create `:shared` module with `commonMain` source set.
- Move platform-agnostic code (domain, data models, use cases, repositories) into `:shared`.
- Create `:androidApp` module as the Android shell (Application, MainActivity).
- Keep Room 2.7.2 (multiplatform — `room-runtime-iosarm64` and `room-runtime-jvm` confirmed in `group-index.xml`):
  - Define entities, DAOs, and schema in `commonMain` (shared across all targets).
  - Provide platform-specific `SQLiteDriver` in `androidMain` (`BundledSQLiteDriver` for Android/JVM).
  - Update version catalog (libs.versions.toml): add `room` dependencies (2.7.2).
  - Set `exportSchema = true` in `@Database` annotation.
  - Write and test a v1→v2 migration (if Tag/FriendTag entities are included).
  - Verify migration with `MigrationTestHelper` on the JVM before shipping.
- Keep existing XML screens and Fragments unchanged — UI migration is in Stage 3.
- Keep `applicationId` and signing unchanged.
- **Outcome**: `:shared` + `:androidApp` modules, Room 2.7.2 with schema export, working Android APK with XML UI, same data, same features.

### Stage 3 — Compose UI migration (screen by screen)
- Migrate FriendsList screen to Compose.
- Migrate FriendDetails screen to Compose.
- Migrate AddFriend screen to Compose.
- Migrate EditFriend screen to Compose.
- Replace RecyclerView/ListAdapter with Compose LazyColumn.
- Replace color-coded status logic with Compose theming.
- **Outcome**: All screens use Compose; no XML layouts remain.

### Stage 4 — Optional: Include local commits (owner decision)
- If the owner decides to bring in the local commits from `feat/contact-tags-filtering`:
  - Merge the local commits into origin/master (or carry them forward as new commits on the migration branch).
  - Add v1→v2 (or v2→v3) migration for Tag/FriendTag entities.
  - Write and test the migration with `MigrationTestHelper`.
  - Include Cadence enum in the Friend entity (replace `frequency: String` with `cadence: Cadence`).
- **Outcome**: Tag system and Cadence enum in production.

### Stage 5 — Add iOS target (optional, future)
- Create iOS module with Xcode project.
- Add CI job for iOS compile.
- Implement `expect`/`actual` for platform capabilities (MP-13).
- **Outcome**: iOS app compiles and runs.

### Stage 6 — Add desktop target (optional, future)
- Create desktop module with JVM target.
- Add CI job for desktop compile.
- **Outcome**: Desktop app compiles and runs.

## Milestones

| Milestone | Description |
|-----------|-------------|
| M0 | Plan complete, issues filed (this PR) |
| M1 | CI pipeline green, v1 schema exported (Stage 0) |
| M2 | Clean layers, no `java.time` in commonMain, all tests green (Stage 1) |
| M3 | `:shared` + `:androidApp` modules, Room 2.7.2 (multiplatform), Compose UI on Android, same APK (Stage 2) |
| M4 | All screens migrated to Compose, no XML remaining (Stage 3) |
| M5 | Tag/FriendTag + Cadence included (Stage 4, if owner opts in) |
| M6 | iOS target (when needed) |
| M7 | Desktop target (when needed) |

## Git State

- **Remote**: `origin` → `git@github.com:e-Garcia/myfriendz.git` (fetch and push).
- **Branch `feat/contact-tags-filtering`**: exists locally with 2 commits (`7eebd7c`, `151a76d`), has **never been pushed** to origin.
- The commits contain: (1) `Cadence.kt` (Cadence enum with validate/display helpers), (2) 12 files including Tag/FriendTag entities, TagDao, TagRepository, TagUseCase, plus project docs and a phase-2 plan.
- Whether to merge these local commits into origin/master (or discard them) is an owner decision.
