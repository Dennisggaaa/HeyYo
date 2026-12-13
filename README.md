# HeyYo Swing

Android hand-locomotion prototype built with Kotlin and OpenGL ES 3.0.

## Repository status

The GitHub repository has been initialized and the Android APK workflow is configured. **The project source archive has not yet been uploaded**, so no APK build has completed.

The workflow expects the compressed source snapshot to be stored as base64 chunks under `source/part-*.b64`. Once those files are committed, a push to `main` starts the Android build and publishes debug/release APKs as a GitHub Actions artifact.

## Local source snapshot

The source project is available as the archive attached in the ChatGPT conversation. It includes the Android app, 12 map definitions, LAN networking foundation, tests, documentation, and Gradle build files.

## Build status

No APK has been produced by GitHub Actions yet. The first CI attempt stopped during Android SDK setup because the runner's SDK manager could not resolve the legacy `tools` package. The workflow was adjusted to use the runner's preinstalled Android SDK directly; this adjustment has not yet been verified by a successful run.

The app remains a prototype. See `docs/QA_REPORT.md` in the source archive for implementation gaps and device-testing limitations.
