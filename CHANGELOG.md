# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
While the version is `0.x` / pre-release, the public API may still change between releases.

## [Unreleased]

## [0.1.0-beta.11] - 2026-12-19

### Changed
- Ktor adapter: `ktor-server-core` (an `api` dependency) bumped from 3.5.1 to 3.5.2.
- README: note on overriding the Spring Boot-managed coroutines version when using the
  Spring adapters.

### Fixed
- Generated `@RequiredIf` / `@RequiredUnless` code no longer triggers a "Redundant call of
  conversion method" compiler warning in consumer builds when the referenced field is a
  `String`.

### Internal
- Build: `com.vanniktech.maven.publish` 0.30.0 → 0.37.0 (Central Portal is now the
  plugin default), Spotless 8.9.0, binary-compatibility-validator 0.18.1, JUnit 6.1.2,
  and removal of Gradle deprecations (`afterTask`, project dependency notation).
- CI: `actions/setup-java` v6, `actions/upload-artifact` v7, `github/codeql-action` 4.37.3.
- Test sources compile with zero warnings.

## [0.1.0-beta.10] - 2026-07-08

### Changed
- `kotlinx-coroutines-core` is now an `api` dependency of the engine and Ktor modules
  (was `implementation`), because their public API exposes `CoroutineDispatcher`. The
  published POMs now declare coroutines at `compile` scope, so consumers no longer need
  to add coroutines manually for generated validators to compile, and the version
  constraint is visible to dependency managers.

### Fixed
- `@IPv4`, `@IPv6`, and `@IP` no longer perform a blocking DNS lookup. Previously
  `InetAddress.getByName` was called before any syntactic check, so a hostname (or any
  non-literal input) triggered a ~80 ms blocking DNS resolution on the validation thread —
  a non-blocking violation and a mild abuse vector. Validation is now purely syntactic:
  IPv4 is parsed directly, and IPv6 is guarded so `getByName` only ever sees a colon-bearing
  literal (which can never resolve as a hostname). IPv4 parsing also rejects leading-zero
  octets to prevent octal-obfuscation bypasses (e.g. `0177.0.0.1`).

## [0.1.0-beta.9] - 2026-07-08

### Changed
- Maven Central is now the sole distribution channel. GitHub Packages publishing has
  been removed, and installation no longer requires a Personal Access Token — just
  `mavenCentral()`. See the updated Install section in the README.

## [0.1.0-beta.8] - 2026-07-07

### Added
- Publishing to Maven Central via the Central Portal (signed artifacts with sources
  and javadoc jars); GitHub Packages retained as a secondary target.
- `CHANGELOG.md`.
- Binary-compatibility validation (`apiCheck` / `apiDump`) with committed `*.api`
  files, run in CI so public API changes are caught in review.
- CI now builds and tests on both JDK 17 and JDK 21 (the supported floor and a
  current release). The compile/test JDK is selectable via `-PbuildJavaVersion`.

### Fixed
- Documentation drift: `@Url` / URL validation is described as using `java.net.URI`
  (the actual implementation) instead of `java.net.URL`.

## [0.1.0-beta.7] - 2026-07-07

### Changed
- The project-level `gradle.properties` (shared build settings) is now tracked in
  the repository; the machine-specific `gradle.properties.template` was removed.
  GitHub Packages credentials still belong in `~/.gradle/gradle.properties`.

## [0.1.0-beta.6] - 2026-07-06

### Security
- `@Valid(each = true)` now validates collection elements with bounded concurrency
  (`ValidationContext.maxElementConcurrency`, default 64) instead of spawning one
  coroutine per element, preventing resource exhaustion on large collections.
- `@MimeType` detects the file type from its content ("magic bytes") rather than the
  filename extension, so a mismatched extension can no longer spoof the type. Formats
  without a recognizable signature fall back to the OS content probe.

### Added
- `ValidationContext.maxElementConcurrency` and `withMaxElementConcurrency(...)`.
- `FileSignatures` runtime helper for content-based MIME detection.

## [0.1.0-beta.5] - 2026-07-06

### Changed
- Java baseline lowered from 21 to 17, so the library is usable by Java 17 / Spring
  Boot 3 consumers.
- URL validation switched from `java.net.URL` to `java.net.URI` for strict, JDK-consistent
  parsing (rejects spaces and other malformed input the older path accepted).

### Added
- Aggregated test-coverage reporting (`jacocoTestReport`) via the
  `jacoco-report-aggregation` plugin, produced in CI.

### Dependencies
- Spring Boot 4.1.0, Ktor 3.5.1, JUnit 6.1.1, MockK 1.14.11, Gradle wrapper 9.6.1.

## [0.1.0-beta.4] - 2026-07-06

### Changed
- Published version is single-sourced in `build.gradle.kts`, so CI and tag-triggered
  publishing no longer depend on an untracked file.
- A single shared `DefaultMessageProvider` instance is reused across validation
  contexts instead of reloading resource bundles per context.
- Generated validators use a sequential fast path when a class has only CPU-cheap
  built-in validators, and parallel (coroutine) validation only when custom, nested,
  or file validators are present.
- The processor's duplicated copy of `ValidationPatterns` was removed; generated code
  references the runtime constants directly.

## [0.1.0-beta.3] - 2026-04-25

- First published pre-release: compile-time (KSP) validator generation, 60+ built-in
  validators, nested/collection validation with precise error paths, coroutine-native
  execution, i18n, and Spring MVC / Spring WebFlux / Ktor adapters.

[Unreleased]: https://github.com/noovoweb/kotlin-validator/compare/v0.1.0-beta.11...HEAD
[0.1.0-beta.11]: https://github.com/noovoweb/kotlin-validator/compare/v0.1.0-beta.10...v0.1.0-beta.11
[0.1.0-beta.10]: https://github.com/noovoweb/kotlin-validator/compare/v0.1.0-beta.9...v0.1.0-beta.10
[0.1.0-beta.9]: https://github.com/noovoweb/kotlin-validator/compare/v0.1.0-beta.8...v0.1.0-beta.9
[0.1.0-beta.8]: https://github.com/noovoweb/kotlin-validator/compare/v0.1.0-beta.7...v0.1.0-beta.8
[0.1.0-beta.7]: https://github.com/noovoweb/kotlin-validator/compare/v0.1.0-beta.6...v0.1.0-beta.7
[0.1.0-beta.6]: https://github.com/noovoweb/kotlin-validator/compare/v0.1.0-beta.5...v0.1.0-beta.6
[0.1.0-beta.5]: https://github.com/noovoweb/kotlin-validator/compare/v0.1.0-beta.4...v0.1.0-beta.5
[0.1.0-beta.4]: https://github.com/noovoweb/kotlin-validator/compare/v0.1.0-beta.3...v0.1.0-beta.4
[0.1.0-beta.3]: https://github.com/noovoweb/kotlin-validator/releases/tag/v0.1.0-beta.3
