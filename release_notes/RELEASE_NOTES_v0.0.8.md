# continuum-feature-cheminformatics v0.0.8

Built against `continuumPlatformVersion=0.0.23`.

## Highlights

- CONTNM-203: The worker now runs on Java 25. The worker image is built on `eclipse-temurin:25-jre` (was 21) and the modules are compiled for Java 25 through the platform's Gradle plugin (Spring Boot 4.2.0, Kotlin 2.4.21).
- CONTNM-203: The Gradle wrapper is 9.9.4 (was 8.14). Building the repository needs JDK 25.
- CONTNM-203: The CI workflow `generic-module-builder.yml` sets up JDK 25 in both jobs.
- CONTNM-216: **The worker now runs on protobuf-java 4.36.2** (was 3.25.8) through the platform 0.0.23 Gradle plugin; guava 33.x arrives transitively. No node code or build file changed.

## Upgrade notes

- Platform 0.0.23 needs JDK 25 and Gradle 9.x. A build still on Gradle 8.14 / JDK 21 cannot consume it and must stay on platform 0.0.22 or earlier.
- Migration checklist for a feature repository: JDK 25, Gradle 9.x wrapper, Kotlin 2.4.21, worker base image `eclipse-temurin:25-jre`, `setup-java` 25 in CI, `continuumPlatformVersion` 0.0.23.
- Worker images from this version need platform 0.0.23.
- protobuf-java: the repository has no own pin; the platform plugin supplies 4.36.2. Do not add a `protobuf-java.version` override, and rebuild the worker image with platform 0.0.23.

## Details

- `worker/build.gradle.kts`: `jibFromImage` is `eclipse-temurin:25-jre`.
- `README.md`, `CONTRIBUTING.md`, `AGENTS.md`: prerequisites name JDK 25 and Gradle 9.9.4.
- No node code changed.
