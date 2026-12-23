# Repository coding guidelines

- Preserve the native, minimal structure: Kotlin/Compose on Android and
  Swift/SwiftUI on iOS.
- Prefer standard platform APIs. Do not add dependencies without a clear need.
- Keep domain behavior separate from UI where it exists; avoid speculative
  abstractions and placeholder services.
- Keep data local. Do not introduce accounts, backend calls, analytics, or
  cloud storage.
- Implement only functionality in the current roadmap phase.
- Update shared documentation when an architectural or roadmap decision
  changes.
