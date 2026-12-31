# Architecture

## Current implementation

Flowidgy has two independent native application scaffolds: Android uses
Kotlin, Jetpack Compose, and Gradle Kotlin DSL; iOS uses SwiftUI and Xcode.
Both currently display a placeholder screen. Android is the active development
platform; functional iOS development is deferred until Android is complete and
validated. No tracking, persistence, maps, widgets, or feature services are
implemented in the scaffolds.

## Core principles

- Tracking must operate independently of the application UI lifecycle. Closing
  the UI must not intentionally end an active walk.
- Tracking state has one authoritative source. The application, widgets, and
  notifications interact with the same tracking functionality and stay
  synchronized.
- Business rules and calculations remain independent of presentation.
- Prefer native Android capabilities and add architecture layers only when
  concrete requirements justify them.
- Activity data remains local to the device; collect and retain only what the
  active functionality needs.

## Activity lifecycle

The intended core states are **Idle**, **Tracking**, and **Paused**:

| Command | Transition |
| --- | --- |
| Start | Idle → Tracking |
| Pause | Tracking → Paused |
| Resume | Paused → Tracking |
| Stop | Tracking or Paused → Idle |

Only one walk may be active at a time. Invalid or repeated commands must be
handled safely. Active duration excludes paused time, and movement during a
pause does not contribute to distance. Resuming starts a new route segment so
the route does not connect across a pause. Stopping finalizes the activity
consistently, including when stopping from Paused.

Activity commands must be handled consistently regardless of whether they
originate from the application, a widget, or a notification.

Concurrent or repeated commands must not create duplicate activities, duplicate
tracking resources, or inconsistent state.

Tracking state changes must be reflected across all interaction surfaces.

## Time and duration handling

Use a monotonic time source for active duration calculations. Use wall-clock
timestamps for recording when activities start and end.

Duration calculations must remain independent of UI refresh intervals, system
clock adjustments, and time zone changes.

Paused periods must be excluded from active duration. Timing must remain
accurate while the screen is locked or the application is in the background.

Account for monotonic time resets during device restarts when recovering
interrupted activities.

## Android background tracking

Use appropriate native location and foreground-service capabilities to
support walks when the app is backgrounded or the screen is locked, within
Android's permission and background-execution requirements. Provide a visible
tracking notification where required. Balance location accuracy and battery
use, avoid unnecessary updates while idle or paused, and handle unavailable
GPS or revoked permissions gracefully. Android cannot guarantee uninterrupted
tracking in every condition; the app must not promise otherwise.

### Resource management

Tracking resources should only remain active when required.

Stop unnecessary location updates while paused, release tracking resources
when an activity ends, and avoid continuous background execution when no
activity is active.

Widget and notification updates should minimize unnecessary processing and
battery consumption.

## GPS accuracy and route integrity

Prioritize realistic walking distance and route accuracy.

- Evaluate location accuracy before accepting route points.
- Reject invalid, outdated, or implausible location updates.
- Minimize distance accumulation caused by stationary GPS drift.
- Preserve the chronological order of accepted location points.
- Avoid connecting route segments across pauses, tracking interruptions, or
  significant GPS signal loss.
- Calculate distance using accepted location points within continuous route
  segments.
- Balance location accuracy, update frequency, and battery usage.

Avoid hardcoding filtering thresholds without practical validation.

## State persistence and recovery

Keep the concepts of current in-memory tracking state, persisted active
activity data, and completed activity history distinct. The intended design
supports incremental persistence of activity data, preserves recorded route
points, restores state consistently after unexpected process termination,
and prevents duplicate activities or records. Interrupted activities must be
handled safely: do not fabricate route segments or elapsed tracking time for
periods when tracking was unavailable. The persistence technology is not
selected in advance.

## Widgets and lock screen

Widgets and lock-screen use are core product requirements. Where Android
allows, users should be able to start, pause, resume, and stop a walk without
opening the app. The widget and notification should show tracking status,
distance, and elapsed active duration, and notification actions should control
the same activity. Keep these surfaces synchronized, and account for
permission flows and platform limitations.

## Activity data and privacy

The intended minimum activity data is a unique identifier, start and end
timestamps, active duration, total distance, ordered GPS route points, and
route-segment boundaries where needed. Keep this model minimal and sensitive
activity data on-device. Limit location access to what the active functionality
requires.

## Future iOS implementation

After Android development is complete and validated, iOS will implement the
same product behavior and development principles using native iOS capabilities.
Detailed iOS architecture is deferred; the two apps remain independent native
applications with no shared runtime code.
