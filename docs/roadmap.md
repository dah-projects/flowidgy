# Roadmap

The roadmap is phased to validate the core interaction before expanding the
product. Android and iOS remain separate native implementations.

## 0. Native app scaffold

- [x] Create minimal Android and iOS applications with a Flowidgy placeholder.
- [x] Document project principles, intended architecture, and planned phases.
- [ ] Build and run each app in its native development environment.

## 1. Widget-controlled background tracking

- Validate starting and controlling a GPS activity from a home-screen widget
  on Android and iOS.
- Support start, pause, resume, and stop with reliable activity state.
- Show live distance and duration during an activity.
- Verify background behavior, permission flows, and battery-conscious location
  updates on real devices.

## 2. Local activity history

- Persist completed activities on-device.
- Add a basic history view and verify data survives app restarts.

## 3. Route visualization

- Show a completed activity's route on a map using native platform APIs.
- Keep route data local and avoid unnecessary map or network dependencies.

## 4. Refinement

- Improve widget and lock-screen interactions within platform capabilities.
- Validate reliability, accessibility, privacy disclosures, and battery use.

No tracking, database, maps, widgets, or feature services are implemented in
the initial scaffold.
