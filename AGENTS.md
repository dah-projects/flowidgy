# Development principles

- Build native apps: Kotlin and Jetpack Compose for Android; Swift and SwiftUI
  for iOS.
- Keep business logic independent of UI code, but add no architecture layers
  until the functionality needs them.
- Prefer platform APIs and the smallest practical dependency set.
- Keep user data on-device. Do not add a backend, accounts, analytics, or cloud
  services.
- Prioritize reliability, battery efficiency, privacy, and maintainability.
- Do not implement planned features ahead of their roadmap phase.
- Keep the Android and iOS apps independent; share documentation, not runtime
  code.

