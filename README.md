# Flowidgy

Flowidgy is a lightweight, privacy-first, native walking tracker. Android is
the active development platform; iOS functional development will follow after
Android is complete and validated. The project is local-first: no accounts,
backend, analytics, or cloud services.

## Project layout

- `android/` — Kotlin, Jetpack Compose, and Gradle Kotlin DSL app.
- `ios/` — SwiftUI app and Xcode project.
- `docs/` — Shared architecture and development roadmap.

Both apps currently show a simple Flowidgy placeholder screen. Tracking,
widgets, maps, and persistence are intentionally not implemented yet. The
first functional phases target Android; iOS remains a scaffold.

## Run the apps

### Android

Open `android/` in Android Studio and run the `app` configuration on an
emulator or device. Alternatively, with Android SDK 36 installed, run:

```sh
cd android
./gradlew assembleDebug
```

### iOS

On macOS with Xcode installed, open `ios/Flowidgy.xcodeproj`, select the
`Flowidgy` scheme and an iOS simulator, then run.

## Development

Read [AGENTS.md](AGENTS.md), [.github/copilot-instructions.md](.github/copilot-instructions.md),
[docs/architecture.md](docs/architecture.md), and [docs/roadmap.md](docs/roadmap.md)
before making changes.

The initial app scaffolding could not be built in this environment: Gradle
could not resolve the Android Gradle plugin, and Xcode/SwiftUI are unavailable
on this Linux host. The iOS app must be built on macOS with Xcode. See the
roadmap for Android's phased functional development and the deferred iOS phase.
