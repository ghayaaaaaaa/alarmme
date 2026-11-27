# AlarmMe

A Flutter alarm and routine-planning app for recurring reminders, sleep-aware routines, and focused task sessions.

## Features

- Create, edit, enable, disable, and snooze recurring alarms.
- Configure repeat days, ring duration, sound, vibration, and reminder reasons.
- Start a sleep routine or a focused task session.
- Review alarm history and a consistency summary.
- Store alarm and preference data locally on the device.
- Switch the interface language and theme from settings.

## Architecture

The Dart source is organized by feature with domain entities and use cases, repository interfaces and local implementations, application controllers, and presentation pages. Notification scheduling uses `flutter_local_notifications` with timezone support. The Android manifest declares the notification, boot, vibration, wake-lock, and exact-alarm permissions used by alarm scheduling.

## Run locally

Requirements: Flutter with a Dart SDK compatible with the constraint in `pubspec.yaml`.

```powershell
flutter pub get
flutter run
```

Android exact-alarm and notification behavior depends on device settings and runtime permissions. Review the platform permission flow on the target device before relying on alarms.

## Verification and licensing

No build or automated-test result is claimed for this portfolio release. The source and bundled sound assets are provided without a separate license file; no reuse license is granted by this repository.

## Source archive

Download the complete Flutter source package: [alarmme.zip](./alarmme.zip).
