# AGENTS.md

This file provides guidance to coding agents when working with code in this repository.

## What This Is

A generic Bolt for Java template app used to build Slack apps. See the [README](./README.md) for setup and the project structure.

## Before you finish

Run the lint and test steps for both build tools. CI runs the same on every PR, with Java 17 and 21:

```sh
gradle spotlessCheck
gradle test -x spotlessApply
mvn --batch-mode spotless:check
mvn --batch-mode test -Dspotless.apply.skip
```

Run `gradle spotlessApply` or `mvn spotless:apply` to fix formatting.

## Code Style

- Java is formatted with Palantir Java Format through Spotless. Markdown files are formatted by Spotless too.
- Listeners live in `src/main/java/listeners/`, one folder per Slack Platform feature. `Main.java` starts the app and stays thin, so listener logic goes in those folders.

## Repo Traps

- The app builds with Gradle and Maven. A dependency change goes in both `build.gradle` and `pom.xml`.
- `gradle test` and `mvn compile` reformat files on their own, because Spotless apply runs on compile. CI skips it, so check the diff after a local build.

