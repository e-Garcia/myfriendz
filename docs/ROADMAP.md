# MyFriendz — Compose Multiplatform Migration Roadmap

## Purpose

Migrate `myfriendz` from a native Android app (XML + Fragments + Navigation Component) to Kotlin Multiplatform with Compose Multiplatform. The Android target ships first; iOS and desktop targets are added later when needed.

## Stages

### Stage 0 — Analyse and plan (this plan)
- Read fleet standards (multiplatform.md, android.md, backlog.md, kanban-cards.md).
- Inventory current code, dependencies, data model, and tests.
- Define migration order and library replacements.
- **Outcome**: this plan, PR, and backlog issues.

### Stage 1 — Separate layers inside the Android module
- Ensure domain layer (UseCases, Repository interfaces) is clean and testable.
- Ensure ViewModels are platform-agnostic (no Android imports).
- Add unit tests for any gaps.
- **Outcome**: same `com.egarcia.myfriendz` package, same `applicationId`, same APK, but with clean layer separation.

### Stage 2 — Create `:shared` (commonMain) and `:androidApp`
- Create `:shared` module with `commonMain` source set.
- Move platform-agnostic code (domain, data models, use cases, repositories, navigation graph as Compose) into `:shared`.
- Create `:androidApp` module as the Android shell (Application, MainActivity, Compose UI).
- Replace Fragments + Navigation Component with Compose Navigation.
- Replace Data Binding with Compose UI.
- Keep `applicationId` and signing unchanged.
- **Outcome**: Android APK builds and runs with Compose UI, same data, same features.

### Stage 3 — Replace Android-only dependencies with common libraries
- Replace Hilt with Koin (or keep Hilt for Android, use constructor DI for common).
- Replace Room with SQLDelite or keep Room for Android (multiplatform Room is experimental).
- Replace libphonenumber with a common Kotlin implementation.
- Move all `java.*` and `android.*` imports out of `commonMain`.
- **Outcome**: `commonMain` has zero Android or Java imports.

### Stage 4 — Compose UI migration (screen by screen)
- Migrate FriendsList screen to Compose.
- Migrate FriendDetails screen to Compose.
- Migrate AddFriend screen to Compose.
- Migrate EditFriend screen to Compose.
- Replace RecyclerView/ListAdapter with Compose LazyColumn.
- Replace color-coded status logic with Compose theming.
- **Outcome**: All screens use Compose; no XML layouts remain.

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
| M1 | Clean layers, all tests green (Android APK unchanged) |
| M2 | `:shared` + `:androidApp` modules, Compose UI on Android, same APK |
| M3 | `commonMain` free of Android/Java imports |
| M4 | All screens migrated to Compose, no XML remaining |
| M5 | iOS target (when needed) |
| M6 | Desktop target (when needed) |
