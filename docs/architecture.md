# Architecture

Flowidgy consists of two independent native applications. They share product
principles and documentation, not application code.

## Platform applications

- **Android:** Kotlin, Jetpack Compose, and Gradle Kotlin DSL.
- **iOS:** Swift, SwiftUI, and Xcode.

Each app starts as a single placeholder screen. As functionality is added,
keep activity rules and calculations independent of presentation, and use
native platform APIs for location, background execution, widgets, and storage.
Add abstractions only when a concrete use case requires them.

## Data and privacy

Activity data is intended to remain on-device. There is no backend, account
system, analytics, or cloud synchronization. Location access should be limited
to what is necessary for an activity and should be clearly explained to users.

## Intended activity flow

The first functional milestone will validate starting, pausing, resuming, and
stopping background GPS activity tracking using home-screen widgets on both
platforms. The platform-specific location and widget integrations should
control the same small set of activity states. Details should follow platform
constraints rather than being hidden behind premature shared abstractions.

Maps, persistent history, route visualization, and broader widget or lock-screen
features are later work. None are part of the current application scaffold.
