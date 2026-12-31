# Roadmap

Functional development focuses exclusively on Android until the Android
implementation is complete and validated. iOS functional work remains deferred
to Phase 8. The first iteration supports walking only.

## Phase 0 — Native application scaffold

- [x] Create minimal Android and iOS applications.
- [x] Establish project documentation.
- [ ] Verify Android build and launch.
- [ ] Verify iOS build and launch.

Outstanding iOS validation does not block Android development.

## Phase 1 — Android activity lifecycle

- [ ] Implement activity state management.
- [ ] Support start, pause, resume, and stop.
- [ ] Prevent multiple simultaneous activities.
- [ ] Handle invalid and repeated activity commands safely.
- [ ] Implement active duration calculation.
- [ ] Exclude paused time from active duration.
- [ ] Preserve tracking state across UI configuration changes.
- [ ] Ensure duration calculations are independent of UI refresh intervals.
- [ ] Provide minimal application controls.
- [ ] Add automated tests for state transitions and duration.

## Phase 2 — Android GPS and background tracking

- [ ] Implement location permission handling.
- [ ] Implement GPS location tracking.
- [ ] Record ordered route points.
- [ ] Calculate walking distance.
- [ ] Handle inaccurate or invalid location updates.
- [ ] Prevent GPS drift from accumulating distance while stationary.
- [ ] Handle temporary GPS signal loss and recovery.
- [ ] Prevent distance accumulation while paused.
- [ ] Start a new route segment after resuming an activity.
- [ ] Support background tracking using native Android capabilities.
- [ ] Provide an ongoing tracking notification.
- [ ] Handle GPS unavailability and permission changes.
- [ ] Release location resources when tracking stops.
- [ ] Verify tracking with the screen locked.
- [ ] Verify tracking while the application UI is closed.

## Phase 3 — Active activity persistence and recovery

- [ ] Persist active activity state locally.
- [ ] Persist recorded route points incrementally.
- [ ] Preserve distance and duration information.
- [ ] Recover interrupted activities safely.
- [ ] Prevent duplicate sessions and records.
- [ ] Handle device restarts and interrupted activities safely.
- [ ] Prevent route connections across untracked periods.
- [ ] Handle incomplete or corrupted activity data safely.
- [ ] Verify paused activity recovery.
- [ ] Verify behavior after unexpected process termination.

## Phase 4 — Android widgets and lock screen

- [ ] Implement a home screen widget.
- [ ] Start a walk from the widget.
- [ ] Support pause, resume, and stop from the widget.
- [ ] Display current activity status.
- [ ] Display live distance and active duration.
- [ ] Add notification activity controls.
- [ ] Support lock screen monitoring and interaction where allowed.
- [ ] Handle missing permissions when starting from a widget.
- [ ] Support activity controls without opening the application wherever
  Android permits.
- [ ] Minimize unnecessary widget refreshes and battery consumption.
- [ ] Restore widget state after application or device restarts.
- [ ] Keep application, widget, and notification state synchronized.
- [ ] Validate the complete interaction flow on a physical device.

## Phase 5 — Local activity history

- [ ] Persist completed activities.
- [ ] Implement a minimal activity history screen.
- [ ] Implement a basic activity details screen.
- [ ] Display distance, duration, and activity timestamps.
- [ ] Allow users to delete individual recorded activities.
- [ ] Require confirmation before permanently deleting an activity.
- [ ] Verify history survives application and device restarts.

## Phase 6 — Maps and route visualization

- [ ] Evaluate lightweight Android map solutions.
- [ ] Display the active walking route.
- [ ] Display completed walking routes.
- [ ] Represent paused route segments correctly.
- [ ] Evaluate map-related privacy and network requirements.
- [ ] Avoid unnecessary map dependencies.

## Phase 7 — Android reliability and refinement

- [ ] Validate GPS accuracy against established tracking applications.
- [ ] Validate distance and duration accuracy.
- [ ] Test long-running walking activities.
- [ ] Test background execution and screen locking.
- [ ] Test interrupted tracking and recovery.
- [ ] Evaluate battery consumption.
- [ ] Test permission denial and revocation.
- [ ] Review accessibility.
- [ ] Review privacy and local data handling.
- [ ] Verify the complete walking experience on physical devices.

## Phase 8 — Native iOS implementation

- [ ] Implement equivalent core walking functionality using native iOS
  capabilities.
- [ ] Implement background location tracking.
- [ ] Implement local persistence and recovery.
- [ ] Implement WidgetKit and Live Activities where appropriate.
- [ ] Implement activity history and route visualization.
- [ ] Validate reliability and battery efficiency on physical devices.

This phase remains deferred until Android development is complete and
validated, unless explicitly requested otherwise.

## Explicit non-goals for the first iteration

- Running, cycling, or additional activity types.
- Accounts, authentication, backend services, or cloud synchronization.
- Social features, advanced statistics, or analytics.
- Health platform integrations, smartwatch support, or AI functionality.
- Cross-platform runtime code.
