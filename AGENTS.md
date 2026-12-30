# Development principles

## Platform and scope

- Android is the only active development platform. Use Kotlin and Jetpack
  Compose; preserve the iOS scaffold without changing its code, configuration,
  or dependencies unless explicitly requested.
- Keep Android and iOS as independent native apps. Share documentation and
  product principles, never runtime code.
- Read relevant documentation and follow the current roadmap and assigned
  issue before making changes.
- Implement only what the issue requires and what the current roadmap phase
  allows. Do not add speculative or future functionality.
- If an issue is ambiguous or conflicts with existing documentation, prefer
  the smallest implementation that satisfies the stated requirements. Document
  assumptions in the pull request instead of silently expanding the scope.
- Keep pull requests small, focused, and independently reviewable. Avoid
  unrelated refactoring, formatting, and cleanup.

## Architecture and quality

- Prefer the simplest reliable implementation and readable, idiomatic Kotlin
  that follows repository conventions.
- Keep business rules and calculations independent of presentation, with a
  single authoritative source for tracking state.
- UI components, widgets, and notifications must observe and interact with the
  same authoritative tracking state. Do not duplicate business logic across
  interaction surfaces.
- Add architecture layers, abstractions, interfaces, modules, or design
  patterns only when a concrete need justifies them.
- Prefer a small number of cohesive files over excessive file fragmentation.
  Do not introduce generic or reusable solutions for a single concrete use
  case.
- Avoid unnecessary comments and boilerplate; explain non-obvious decisions.

## Dependencies, reliability, and privacy

- Prefer native Android APIs and official AndroidX libraries; keep external
  dependencies to a practical minimum. Explain the necessity of new
  dependencies in the pull request and avoid unrelated upgrades.
- Treat tracking reliability as core. Keep tracking independent of the UI
  lifecycle; account for background execution, screen locking, configuration
  changes, and process termination. Prevent duplicate sessions, avoid
  unnecessary location requests or polling, release unused resources, and
  respect Android background-execution restrictions.
- Use appropriate time sources for elapsed duration calculations. Do not rely
  on UI refresh intervals, polling frequency, or wall-clock changes for
  tracking accuracy.
- Keep activity and location data on-device. Do not add accounts, backend
  services, analytics, advertising, or cloud synchronization.
- Request only permissions required by implemented functionality. Do not log
  precise coordinates, recorded routes, or other sensitive user data; avoid
  unnecessary network access and consider backup behavior for sensitive data.

## Testing and documentation

- Add or update relevant automated tests for behavior changes, prioritizing
  tracking state transitions, distance, duration, and persistence.
- Run relevant existing tests and build checks when available. Do not claim
  checks passed if they could not run; document limitations and provide
  physical-device verification steps where applicable.
- Review relevant documentation in every pull request and keep it consistent
  with the implementation. Update `architecture.md` for architectural
  responsibilities, decisions, or data flows; `roadmap.md` for progress;
  `README.md` for setup, behavior, or supported functionality; and this file
  for development principles or repository-wide conventions.
- Clearly distinguish implemented from planned behavior. Mark roadmap work
  complete only when its acceptance criteria are met; do not claim physical
  device validation without performing it. If no documentation change is
  relevant, explain why in the pull request.
- Each pull request must summarize the changes, link the issue, explain
  relevant implementation decisions and new dependencies, identify
  documentation updates and checks with results, give manual verification
  steps when applicable, and note limitations or remaining work.
