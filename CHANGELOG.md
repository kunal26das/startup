# Changelog

Migration instructions are in the [migration guide](docs/migration.md). Dependency coordinates are
in the [installation guide](README.md#installation).

## 5.0.0 — 2026-12-22

The public Kotlin and Swift APIs and startup behavior are unchanged from 4.0.5. This release drops
the `macosX64` target and requires Kotlin 2.5 or newer; see the
[migration guide](docs/migration.md#from-40x-to-500).

### Removed

- The `macosX64` target. Kotlin 2.5.0 no longer compiles for Intel macOS, so 5.0.0 publishes no
  artifact for it. Apple Silicon macOS (`macosArm64`) and the three iOS targets remain.

### Changed

- Build the library and sample with Kotlin 2.5.0 instead of 2.4.21. Kotlin 2.4 compilers reject
  the Kotlin/Native, Kotlin/JS, and Kotlin/Wasm libraries it produces with
  `Incompatible ABI version 2.5.0`. JVM target 11 and the Android requirements are unchanged.
- Update the Android Gradle Plugin from 9.4.1 to 9.5.3 and the Gradle wrapper from 9.8.2 to 9.9.4,
  including the upstream wrapper JAR.
- Update the pinned OpenSpec development tooling from 1.14.1 to 2.3.0, which needs Node.js 22.20.0
  or newer. This tooling is not part of the published artifacts.
- Update installation examples, the contributor setup guide, and the project website for this
  release.

## 4.0.5 — 2026-10-27

The public Kotlin and Swift APIs, startup behavior, and Android/JVM requirements are unchanged
from 4.0.4. No application API migration is required.

### Changed

- Update the Gradle wrapper from 9.8.1 to 9.8.2.
- Add reproducible OpenSpec workflows, project maintenance skills, and cross-platform checks for
  development tooling.
- Update the Python setup action used by the development-tooling checks.
- Update installation examples and the project website for this release.

## 4.0.4 — 2026-10-14

The public Kotlin and Swift APIs, startup behavior, and Android/JVM requirements are unchanged
from 4.0.3. No application API migration is required.

### Changed

- Build the library and sample with Kotlin 2.4.21 instead of 2.4.20.
- Update the Gradle wrapper from 9.8.0 to 9.8.1, including the upstream wrapper JAR.
- Update installation examples and the contributor setup guide for this release.

## 4.0.3 — 2026-10-09

The public Kotlin and Swift APIs, startup behavior, and consumer requirements are unchanged from
4.0.2. No application API migration is required.

### Changed

- Update the Gradle wrapper from 9.7.1 to 9.8.0, including the upstream wrapper JAR and Windows
  launcher updates.
- Update installation examples and the contributor setup guide for this release.
- Normalize the tracked Windows launcher's line endings to match `.gitattributes`, keeping fresh
  checkouts clean while preserving CRLF on disk.

### Fixed

- Let the Gradle daemon use any installed Java 21 distribution. Requiring a JetBrains runtime
  through stale download URLs prevented CI from using its installed Temurin JDK and failed before
  the build started.

## 4.0.2 — 2026-09-25

The public Kotlin and Swift APIs are unchanged from 4.0.1. The non-Android runtime changes which
eager components an install starts; see **Changed**.

### Changed

- Off Android, `Startup.install` starts the eager components of the manifest it is given, with
  their dependencies, instead of every eager registration installed so far. This matches Android
  and the documented contract. A later install no longer retries an eager component that an
  earlier install failed to create; include it in the manifest you install to start it again.

### Fixed

- Allow an initializer to call `Startup.install` from inside `create`, for example to install a
  feature's own manifest. Off Android this failed with `Cycle detected: X -> X` for a graph with
  no cycle.
- Name the component when its `create` throws a `StartupException` that names none, such as a
  `CoroutineInitializer` on JS or Wasm. The original exception is kept as the cause. Installs with
  a `WaveRunner` already reported these failures this way.
- Park Kotlin/Native threads that wait for the startup lock instead of spinning. A thread waiting
  for an install used most of a CPU core until the install finished; it now blocks on a recursive
  pthread mutex. The native artifacts add no dependency.
- Replace the sample framework's `export(project(":startup"))`, a dependency notation Gradle 10
  rejects, and add `.gitattributes` so `gradlew` and `gradlew.bat` keep their line endings.

## 4.0.1 — 2026-09-25

The public Kotlin and Swift APIs, startup behavior, and consumer requirements are unchanged from
4.0.0. No application API migration is required.

### Changed

- Update the Android Gradle Plugin from 9.4.0 to 9.4.1 for the library and sample builds.
- Update installation examples and the contributor setup guide for this release.

## 4.0.0 — 2026-09-17

The public Kotlin and Swift APIs and startup behavior are unchanged from 3.0.1.

### Changed

- Build the library and sample with Kotlin 2.4.20 instead of 2.4.10. JVM target 11 and the Android
  requirements remain unchanged.
- Add the project website and link the published developer wiki from the README. Document website
  maintenance and add HTML, asset, and JavaScript checks with GitHub Pages deployment.

### Fixed

- Install `platform-tools` explicitly during Android SDK setup in build and release CI, avoiding
  failures caused by the obsolete `tools` package.

## 3.0.1 — 2026-09-09

### Changed

- `StartupTask.invoke()` wraps ordinary initializer failures in `StartupException`, retaining the
  original throwable as `cause`. Existing `StartupException` instances pass through unchanged.
  Kotlin callers that handle task errors directly should inspect `cause`; Swift can now catch
  ordinary task failures without process termination.
- Runner documentation distinguishes dependency order from thread access: declaring an edge does
  not make engine lookups from worker threads safe.
- Reorganize the README around a complete quick start, with focused Android, Swift, runtime,
  migration, sample, and contributor guides.

### Fixed

- Record duplicate task invocations even when a runner catches the rejection, including concurrent
  duplicates while the original invocation is still running.
- Detect cycles entered through factories or `dependencies()` callbacks before recursive planning
  exhausts the stack. Preserve valid nested lookups, cycle paths across planning and creation, and
  cleanup for retry after failure.
- Refuse reentry into an enclosing initialization from a nested wave without attributing a false
  cycle to unrelated sibling tasks.
- Preserve original failure causes and component attribution when wrapping task failures for
  transport through a runner.
- Validate the Android requirements documented in README.md and CLAUDE.md against the library and
  AndroidX AARs, and declare those documents as inputs to `checkAndroidFloors`.

## 3.0.0

- Change `WaveRunner.run` from `List<() -> Unit>` to `List<StartupTask>`, exposing each task's
  component and a public constructor for runner tests.
- Enforce skipped-task and swallowed-failure checks, reject repeated invocation, and retain
  successful products from failed waves.
- Reject engine lookups made by wave tasks on worker threads instead of waiting indefinitely.
  Allow installing-thread reads of earlier-wave results and reject current-wave lookups.
- Add `initializeComponentOrNull` for runtime keys and nullable products; give typed null-product
  reads a named `StartupException`.
- Add the Kotlin `CoroutineInitializer` blocking bridge for Android, JVM, and native targets.
- Export fallible API calls to Swift with `@Throws(StartupException::class)`; Swift callers now
  need `try`.

## 2.1.0

- Require factories to construct exactly the class named by their registration key.
- Add `WaveRunner` and `Startup.install(context, manifest, runner)` for non-Android wave execution.

## 2.0.0

- Remove the eight APIs deprecated in 1.1.0: initializer state/order/manifest accessors, Android
  metadata and drift helpers, and the Objective-C class-object key overload. See the
  [replacement table](docs/migration.md#from-1x-to-200).

## 1.1.0

- Deprecate the eight APIs removed in 2.0.0, with warnings and migration alternatives.

## 1.0.0

- Introduce the multiplatform startup API, with AndroidX aliases on Android, a portable initializer
  manifest, and deterministic dependency planning for non-Android targets.
